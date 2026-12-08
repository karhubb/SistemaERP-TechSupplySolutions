# Vista de Procesos: Interacción, Concurrencia y Sincronización

**Proyecto:** Sistema ERP Integral — TechSupply Solutions  
**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)  
**Documento:** Vista de Procesos (`vista-procesos.md`)  

---

## 1. Propósito de la Vista de Procesos

La **Vista de Procesos** describe el comportamiento dinámico del sistema en tiempo de ejecución: cómo interactúan las capas y componentes, cómo se sincronizan las transacciones entre módulos (Compras, Inventario, Ventas, Contabilidad y RRHH) y cómo se resuelve la **concurrencia** (por ejemplo, evitar sobreventas cuando dos usuarios solicitan el mismo SKU simultáneamente).

---

## 2. Diagramas de Secuencia (PlantUML)

### 2.1 Secuencia 1: Autenticación JWT y Control de Acceso (RBAC)

Muestra el flujo síncrono de inicio de sesión y la validación de permisos en cada petición protegida hacia la API REST.

```plantuml
@startuml
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Autenticación JWT y Autorización RBAC

actor "Usuario / Cliente" as U
participant "Frontend\n(React SPA)" as FE
participant "API REST\n(FastAPI)" as API
participant "Servicio\nSeguridad" as SEC
database "PostgreSQL\n(DAL)" as DB

U -> FE : Ingresa credenciales (usuario, password)
FE -> API : POST /api/v1/auth/login
activate API
API -> SEC : validarCredenciales(usuario, password)
activate SEC
SEC -> DB : consultarUsuarioYRoles(usuario)
DB --> SEC : hashPassword, roles[], permisos[]

alt Credenciales válidas
  SEC -> SEC : verificarHash(password, hashPassword)
  SEC -> SEC : generarTokenJWT(userId, roles, exp)
  SEC -->> DB : registrarAccesoBitacora(LOGIN_OK)
  SEC --> API : 200 OK { access_token, rol }
  API --> FE : Token JWT + perfil
  FE --> U : Redirige a Dashboard según rol
else Credenciales inválidas
  SEC -->> DB : registrarAccesoBitacora(LOGIN_FAIL)
  SEC --> API : 401 Unauthorized
  API --> FE : Error de autenticación
  FE --> U : Muestra mensaje de error
end
deactivate SEC
deactivate API

== Petición a recurso protegido ==

U -> FE : Solicita operación (ej. Aprobar OC)
FE -> API : POST /api/v1/compras/aprobar\n[Authorization: Bearer JWT]
activate API
API -> SEC : validarJWTyPermiso(JWT, "compras:aprobar")
alt Token válido y permiso concedido
  SEC --> API : Autorizado (userId)
  API -> API : Ejecuta caso de uso en Capa Negocio
  API --> FE : 200 OK (Resultado)
else Token expirado o sin permiso
  SEC --> API : Denegado
  API --> FE : 403 Forbidden
end
deactivate API
@enduml
```

---

### 2.2 Secuencia 2: Reabastecimiento Automático y Recepción Transaccional (Compras → Inventario → Contabilidad)

Muestra la ejecución periódica en segundo plano para detectar stock bajo y la sincronización **ACID** al recibir mercancía en el almacén.

```plantuml
@startuml
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Abastecimiento Automático y Recepción ACID

participant "Temporizador\n(Scheduler)" as CRON
participant "Control\nInventario" as INV
participant "Motor\nCompras" as COM
participant "Control\nPresupuesto" as PRE
actor "Gerente\nCompras" as GC
actor "Encargado\nAlmacén" as ALM
participant "Motor\nContable" as CON
database "PostgreSQL\n(ACID)" as DB

== Proceso en segundo plano: Detección de punto de reorden ==
CRON -> INV : ejecutarVerificacionUmbrales()
activate INV
INV -> DB : consultarSKUsBajoMinimo()
DB --> INV : listaSKUsCriticos[]
loop Por cada SKU bajo umbral mínimo
  INV -> COM : generarRequisicionAutomatica(sku, cantidadSugerida)
  activate COM
  COM -> DB : INSERT RequisicionCompra (estado=PENDIENTE)
  deactivate COM
end
deactivate INV

== Aprobación y Emisión de Orden ==
GC -> COM : aprobarRequisicion(reqId)
activate COM
COM -> PRE : validarDisponibilidad(depto, monto)
alt Presupuesto suficiente
  PRE --> COM : Aprobado
  COM -> DB : INSERT OrdenCompra (estado=EMITIDA)
  COM --> GC : Orden de Compra generada
else Presupuesto insuficiente
  PRE --> COM : Rechazado por límite
  COM --> GC : Alerta de presupuesto excedido
end
deactivate COM

== Sincronización Transaccional en Recepción ==
ALM -> COM : confirmarRecepcion(ocId, itemsVerificados)
activate COM
COM -> DB : BEGIN TRANSACTION
alt Cantidad, calidad y precio coinciden
  COM -> DB : INSERT RecepcionBienes
  par Actualización paralela de módulos
    COM -> INV : sumarStockPorRecepcion(items)
    INV -> DB : UPDATE StockAlmacen + INSERT MovimientoInventario
  and
    COM -> CON : generarCxPyPoliza(recepcionId, monto)
    CON -> DB : INSERT CuentaPorPagar + AsientoContable
  end
  COM -> DB : COMMIT TRANSACTION
  COM --> ALM : Recepción confirmada (Stock y CxP actualizados)
else Discrepancia detectada
  COM -> DB : ROLLBACK / Registrar Devolución (UC-16)
  COM --> ALM : Solicita devolución a proveedor
end
deactivate COM
@enduml
```

---

### 2.3 Secuencia 3: Pedido en Portal de Clientes con Control de Concurrencia y Crédito

Detalla cómo el sistema evita condiciones de carrera (**sobreventa**) usando bloqueo transaccional en PostgreSQL (`SELECT FOR UPDATE`) cuando múltiples clientes compran el mismo SKU al mismo tiempo.

```plantuml
@startuml
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Venta en Línea, Concurrencia de Stock y Facturación

actor "Cliente\n(Portal Web)" as CLI
participant "API Ventas" as VEN
participant "Control\nInventario" as INV
participant "Gestión\nCrédito" as CRE
participant "Motor\nContable" as CON
participant "Generador\nPDF" as PDF
participant "API\nTransportista" as TRA
database "PostgreSQL" as DB

CLI -> VEN : Confirmar pedido en línea (clienteId, items[])
activate VEN
VEN -> DB : BEGIN TRANSACTION

VEN -> INV : reservarStockConBloqueo(items[])
activate INV
INV -> DB : SELECT * FROM stock_almacen FOR UPDATE
DB --> INV : registros bloqueados (consistencia)

alt Stock suficiente para todos los SKU
  INV --> VEN : Stock reservado
  VEN -> CRE : validarCreditoDisponible(clienteId, total)
  alt Crédito suficiente o pago contado
    CRE --> VEN : Crédito aprobado
    VEN -> VEN : calcularIVA_Descuentos_Comision()
    VEN -> DB : INSERT OrdenVenta, Remision, Factura
    
    par Sincronización operativa y contable
      VEN -> INV : confirmarDescuentoStock(items[])
      INV -> DB : UPDATE StockAlmacen + INSERT MovimientoInventario
    and
      VEN -> CON : generarPolizaVenta(facturaId, subtotal, iva)
      CON -> DB : INSERT AsientoContable + DetalleAsiento
    and
      VEN -> PDF : generarFacturaYRemisionPDF(facturaId)
      PDF --> VEN : documentosPDF
    end
    
    VEN -> DB : COMMIT TRANSACTION
    
    VEN -->> TRA : solicitarGuiaEnvio(remisionId, ruta) [Asíncrono]
    TRA -->> VEN : numeroGuia, estatus=EN_PREPARACION
    VEN --> CLI : 201 Created (Pedido confirmado + Factura PDF + Guía)
  else Límite de crédito excedido
    VEN -> DB : ROLLBACK
    VEN --> CLI : 409 Conflict (Crédito insuficiente)
  end
else Stock insuficiente (otro cliente compró antes)
  INV --> VEN : Stock insuficiente
  VEN -> DB : ROLLBACK
  VEN --> CLI : 409 Conflict (Existencias agotadas)
end
deactivate INV
deactivate VEN
@enduml
```

---

### 2.4 Secuencia 4: Conteo Cíclico con Código de Barras y Ajuste Auditado

Muestra la interacción entre hardware de almacén, validación de diferencias y registro en la bitácora de auditoría.

```plantuml
@startuml
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Conteo Cíclico con Código de Barras

actor "Encargado\nAlmacén" as ALM
participant "Lector Código\nde Barras" as BAR
participant "UI Almacén" as UI
participant "API\nInventario" as INV
participant "Bitácora\nAuditoría" as AUD
database "PostgreSQL" as DB

ALM -> UI : Iniciar conteo cíclico (almacenId)
loop Por cada producto en anaquel
  ALM -> BAR : Escanear etiqueta SKU
  BAR -> UI : Envía código de barras (HID)
  UI -> INV : buscarSKU(codigoBarras)
  INV -> DB : SELECT Producto y StockTeorico
  DB --> INV : datosSKU, stockTeorico
  INV --> UI : Muestra producto para conteo
  ALM -> UI : Ingresa cantidad física contada
end

ALM -> UI : Finalizar conteo cíclico
UI -> INV : cerrarConteo(detallesConteo[])
activate INV
INV -> INV : compararFisicoVsTeorico()

alt Existen diferencias
  INV --> UI : Solicita motivo de ajuste obligatorio
  ALM -> UI : Ingresa justificación
  UI -> INV : confirmarAjuste(motivo, usuarioId)
  INV -> DB : BEGIN TRANSACTION
  INV -> DB : UPDATE StockAlmacen + INSERT MovimientoInventario (AJUSTE)
  INV -> AUD : registrarAuditoria(entidad="Stock", antes, despues, motivo)
  AUD -> DB : INSERT BitacoraAuditoria
  INV -> DB : COMMIT
  INV --> UI : Conteo cerrado y ajuste auditado
else Sin diferencias
  INV -> DB : UPDATE ConteoCiclico (estado=CUADRADO)
  INV --> UI : Conteo cerrado sin ajustes
end
deactivate INV
@enduml
```

---

### 2.5 Secuencia 5: Procesamiento de Nómina Integrada y Reporte Fiscal SAT

Muestra cómo RRHH consolida asistencias y vacaciones para generar la nómina y sincronizarla con Contabilidad.

```plantuml
@startuml
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Nómina Integrada y Consolidación Fiscal

actor "Gerente\nRRHH" as RRHH
participant "API RRHH" as API_RH
participant "Motor\nContable" as CON
participant "Módulo\nFiscal SAT" as SAT
database "PostgreSQL" as DB

RRHH -> API_RH : Calcular nómina del periodo (inicio, fin)
activate API_RH
API_RH -> DB : consultarEmpleadosActivos()
API_RH -> DB : consultarAsistenciasYVacaciones(inicio, fin)
DB --> API_RH : incidencias[]

API_RH -> API_RH : calcularPercepcionesYDeducciones()
API_RH -> DB : BEGIN TRANSACTION
API_RH -> DB : INSERT Nomina + DetalleNomina[]
API_RH -> CON : generarPolizaNomina(nominaId, totalPorDepto[])
activate CON
CON -> DB : INSERT AsientoContable (Gastos de Personal vs Bancos/Retenciones)
deactivate CON
API_RH -> DB : COMMIT
API_RH --> RRHH : Nómina procesada y contabilizada
deactivate API_RH

== Cierre de periodo fiscal ==
actor "Contador" as CONT
CONT -> SAT : generarReporteFiscalMensual(mes, anio)
activate SAT
SAT -> DB : consolidarAsientosIVA_y_Retenciones(mes, anio)
DB --> SAT : ivaTrasladado, ivaAcreditable, retencionesISR
SAT --> CONT : Reporte SAT listo para descarga (PDF / CSV)
deactivate SAT
@enduml
```

---

## 3. Estrategia de Sincronización y Concurrencia

| Mecanismo | Aplicación en el ERP | Beneficio Técnico |
| :--- | :--- | :--- |
| **Transacciones ACID** | Recepción de compras, facturación de ventas y nómina | Garantiza que nunca exista inventario actualizado sin su póliza contable (o viceversa). |
| **Bloqueo pesimista (`FOR UPDATE`)** | Reserva y descuento de `StockAlmacen` en ventas | Evita condiciones de carrera y sobreventas entre el Portal Web y la Oficina Comercial. |
| **Ejecución asíncrona / Cron** | Alertas de stock bajo/obsoleto, clasificación ABC y consulta a API de transportistas | Evita bloquear la respuesta al usuario (< 2 s) ante latencia externa o cálculos masivos. |
| **Registro en Bitácora** | Ajustes de inventario, cambios de precios, permisos y login | Trazabilidad completa exigida para auditoría interna y fiscal. |
