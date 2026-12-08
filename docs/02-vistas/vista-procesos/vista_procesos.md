# Vista de Procesos: Interacción, Concurrencia y Sincronización

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)

**Documento:** Vista de Procesos (`vista-procesos.md`)

## 1. Propósito de la Vista de Procesos

La **Vista de Procesos** describe el comportamiento dinámico del sistema en tiempo de ejecución: cómo interactúan las capas en **Spring Boot 3**, cómo se sincronizan las transacciones **ACID** en **PostgreSQL (Supabase)** entre módulos (Compras, Inventario, Ventas, Contabilidad y RRHH) y cómo se resuelve la **concurrencia** reduciendo el riesgo de bloqueos muertos (*deadlocks*) ni operaciones paralelas dentro de una misma transacción JDBC ligada al hilo (`@Transactional`).

## 2. Diagramas de Secuencia (PlantUML)

### 2.1 Secuencia 1: Autenticación JWT y Control de Acceso (RBAC)

Muestra el flujo síncrono de inicio de sesión y la validación de permisos en cada petición protegida hacia la API REST.

```plantuml
@startuml seguridad-y-control-de-acceso
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Autenticación JWT y Autorización RBAC

actor "Usuario / Cliente" as U
participant "Frontend\n(React SPA)" as FE
participant "API REST\n(Spring Boot)" as API
participant "Servicio\nSeguridad" as SEC
database "Supabase\n(PostgreSQL)" as DB

U -> FE : Ingresa credenciales (usuario, password)
FE -> API : POST /api/v1/auth/login
activate API
API -> SEC : validarCredenciales(usuario, password)
activate SEC
SEC -> DB : consultarUsuarioYRoles(usuario)
DB --> SEC : hashPassword, roles[], permisos[]

SEC -> SEC : verificar hash y usuario activo
alt Credenciales válidas
  SEC -> SEC : generarTokenJWT(userId, roles, exp)
  SEC -> DB : registrarAccesoBitacora(LOGIN_OK)
  SEC --> API : 200 OK { access_token, rol }
  API --> FE : Token JWT + perfil
  FE --> U : Redirige a Dashboard según rol
else Credenciales inválidas
  SEC -> DB : registrarAccesoBitacora(LOGIN_FAIL)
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
API -> SEC : validarJWTyPermisoYPropiedad(JWT, "compras:aprobar")
alt Token válido y permiso concedido
  SEC --> API : Autorizado (userId, scope)
  API -> API : Ejecuta caso de uso en Capa Negocio
  API --> FE : 200 OK (Resultado)
else Token inválido o expirado
  API --> FE : 401 Unauthorized
else Permiso o propiedad del registro insuficiente
  API --> FE : 403 Forbidden
end
deactivate API
@enduml
```

### 2.2 Secuencia 2: Reabastecimiento Automático y Recepción Transaccional (Compras → Inventario → Contabilidad)

Muestra la detección periódica en segundo plano (evitando requisiciones duplicadas) y la sincronización **secuencial dentro de `@Transactional`** al recibir mercancía en el almacén, con idempotencia frente a reintentos de red.

```plantuml
@startuml reabastecimiento-automatico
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
database "Supabase\n(PostgreSQL ACID)" as DB

== Proceso en segundo plano: Detección de punto de reorden ==
CRON -> INV : ejecutarVerificacionUmbrales()
activate INV
INV -> DB : consultarSKUsBajoMinimoSinReqAbierta()
DB --> INV : listaSKUsCriticos[]
loop Por cada SKU sin requisición u OC pendiente
  INV -> COM : generarRequisicionAutomatica(sku, cantidadSugerida)
  activate COM
  COM -> DB : BEGIN; bloquear stock SKU/almacén
  COM -> DB : revalidar umbral y solicitudes/OC pendientes
  alt Sigue siendo necesario
    COM -> DB : INSERT RequisicionCompra + auditoría
  end
  COM -> DB : COMMIT
  deactivate COM
end
deactivate INV

== Aprobación y Emisión de Orden ==
GC -> COM : aprobarRequisicion(reqId)
activate COM
COM -> DB : BEGIN TRANSACTION (@Transactional)
COM -> DB : bloquear requisición y validar estado
COM -> PRE : validarYReservarPresupuesto(depto, monto)
PRE -> DB : bloquear fila presupuestaria y calcular disponible
alt Presupuesto suficiente
  PRE -> DB : UPDATE Presupuesto (comprometido += monto)
  PRE --> COM : Aprobado
  COM -> DB : UPDATE requisición (APROBADA) + auditoría
  COM -> DB : INSERT OrdenCompra (estado=EMITIDA) + auditoría
  COM -> DB : COMMIT
  COM --> GC : Orden de Compra generada
else Presupuesto insuficiente
  PRE --> COM : Rechazado por límite
  COM -> DB : ROLLBACK
  COM --> GC : 409 Conflict (Presupuesto excedido)
end
deactivate COM

== Sincronización Transaccional en Recepción (Secuencial en @Transactional) ==
ALM -> COM : confirmarRecepcion(ocId, items[], idempotencyKey)
activate COM
COM -> DB : BEGIN TRANSACTION (@Transactional)
COM -> DB : reclamar clave única (actor, operación, clave, hash)
alt Reintento idéntico ya confirmado
  COM -> DB : recuperar resultado; COMMIT
  COM --> ALM : resultado original
else Clave reutilizada con datos distintos
  COM -> DB : ROLLBACK
  COM --> ALM : 409 Conflict
else Nueva operación
COM -> DB : bloquear OC y partidas; validar pendientes
COM -> DB : registrar inspección por partida y discrepancias
alt Hay unidades aceptadas válidas
  COM -> DB : INSERT RecepcionBienes + DetalleRecepcion[]
  COM -> INV : sumarStockPorRecepcion(itemsAceptados[])
  INV -> DB : UPDATE StockAlmacen + INSERT MovimientoInventario (ENTRADA)
  COM -> CON : generarCxPyPoliza(recepcionId, montoAceptado)
  CON -> DB : INSERT CuentaPorPagar + AsientoContable + DetalleAsiento
  COM -> DB : UPDATE OrdenCompra (PARCIALMENTE_RECIBIDA / RECIBIDA)
  COM -> DB : convertir presupuesto comprometido en ejercido por monto aceptado
  COM -> DB : INSERT auditoría + guardar resultado idempotente
  COM -> DB : COMMIT
  COM --> ALM : 201 Created (Aceptadas y rechazadas registradas)
else Ninguna unidad aceptada
  COM -> DB : guardar rechazo/discrepancia + auditoría + resultado
  COM -> DB : COMMIT (sin stock ni CxP)
  COM --> ALM : 201 Created (Inspección registrada)
end
end
deactivate COM
@enduml
```

### 2.3 Secuencia 3: Pedido en Portal de Clientes, Reserva de Stock y Despacho/Facturación

Separa el flujo en **dos transacciones ACID independientes**:
1. **Confirmación de Pedido:** Calcula totales primero, bloquea de forma acotada y ordenada (`ORDER BY producto_id FOR UPDATE`) las filas de `stock_almacen` y de `cliente`, reserva existencias y compromete crédito. Responde `201 Created` sin esperar a PDFs ni APIs externas.
2. **Despacho en Almacén y Facturación:** Descuenta existencias físicas, libera la reserva, convierte el crédito comprometido en saldo por cobrar, genera factura/remisión y registra el asiento contable. La generación del PDF y el aviso asíncrono al transportista ocurren **después del `COMMIT`**.

```plantuml
@startuml pedido-reserva-facturacion
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Venta: Reserva Concurrencia, Despacho y Facturación

actor "Cliente\n(Portal Web)" as CLI
actor "Encargado\nAlmacén" as ALM
participant "API Ventas\n(Spring Boot)" as VEN
participant "Control\nInventario" as INV
participant "Gestión\nCrédito" as CRE
participant "Motor\nContable" as CON
participant "Generador\nJasperPDF" as PDF
participant "Cola / API\nTransportista" as TRA
database "Supabase\n(PostgreSQL)" as DB

== Transacción 1: Confirmación y Reserva ==
CLI -> VEN : Confirmar pedido (almacenId, items[], claveIdempotencia)
VEN -> VEN : obtener cliente autorizado del principal
activate VEN
VEN -> VEN : calcularSubtotal_IVA_Descuentos_Comision()
VEN -> DB : BEGIN TRANSACTION (@Transactional)
VEN -> DB : reclamar clave idempotente; devolver resultado previo si existe
VEN -> INV : bloquearYValidarStock(almacenId, items[])
activate INV
INV -> DB : SELECT * FROM stock_almacen\nWHERE almacen_id = :almacenId AND producto_id IN (:productos)\nORDER BY producto_id FOR UPDATE
DB --> INV : filas bloqueadas; comprobar que existen todos los SKU

alt Stock disponible >= cantidad solicitada
  INV --> VEN : Stock disponible
  VEN -> CRE : bloquearYValidarCredito(clienteId, total)
  CRE -> DB : SELECT * FROM cliente WHERE id = :clienteId FOR UPDATE
  alt Venta a crédito con disponible >= total
    CRE -> DB : UPDATE cliente SET credito_comprometido += total
    CRE --> VEN : Crédito comprometido
    VEN -> DB : INSERT OrdenVenta (CONFIRMADA) + DetalleOrdenVenta[]
    VEN -> INV : reservarExistencias(items[])
    INV -> DB : UPDATE stock_almacen (reservado += n) + INSERT ReservaInventario
    VEN -> DB : INSERT auditoría + guardar resultado idempotente
    VEN -> DB : COMMIT
    VEN --> CLI : 201 Created (Orden confirmada y stock reservado)
  else Límite de crédito excedido
    CRE --> VEN : Crédito insuficiente
    VEN -> DB : ROLLBACK
    VEN --> CLI : 409 Conflict (Crédito insuficiente)
  end
else Stock insuficiente
  INV --> VEN : Existencias insuficientes
  VEN -> DB : ROLLBACK
  VEN --> CLI : 409 Conflict (Existencias agotadas)
end
deactivate INV
deactivate VEN

== Transacción 2: Despacho en Almacén y Facturación ==
ALM -> VEN : Confirmar despacho de OrdenVenta (ordenId)
activate VEN
VEN -> DB : BEGIN TRANSACTION (@Transactional)
VEN -> DB : bloquear orden; validar CONFIRMADA / EN_PREPARACION
VEN -> DB : reclamar clave idempotente; verificar reservas activas
VEN -> INV : registrarSalidaFisicaYLiberarReserva(ordenId)
INV -> DB : UPDATE stock_almacen (fisica -= n, reservado -= n)\n+ UPDATE ReservaInventario (DESPACHADA)\n+ INSERT MovimientoInventario (SALIDA)
VEN -> DB : INSERT Remision + Factura
VEN -> CRE : convertirCreditoComprometidoASaldo(clienteId, total)
CRE -> DB : UPDATE cliente (comprometido -= total, saldo_actual += total)
VEN -> CON : generarPolizaVenta(facturaId, subtotal, iva)
CON -> DB : INSERT AsientoContable + DetalleAsiento[]
VEN -> DB : UPDATE OrdenVenta (DESPACHADA) + auditoría
VEN -> DB : INSERT tareas pendientes PDF/guía + resultado idempotente
VEN -> DB : COMMIT
VEN --> ALM : 200 OK (Despacho confirmado; documentos pendientes de render)
== Tareas Post-Commit recuperables ==
VEN -> DB : reclamar tareas pendientes con lease
VEN -> PDF : generarFacturaYRemisionPDF(facturaId)
PDF --> VEN : documentosPDF
VEN -> TRA : solicitar guía con referencia estable
VEN -> DB : persistir resultados o programar reintento
deactivate VEN
@enduml
```

### 2.4 Secuencia 4: Conteo Cíclico con Código de Barras y Ajuste Auditado

Muestra la interacción con el lector HID, validación de permisos para ajustar inventario, asiento contable automático cuando existe variación económica y registro en bitácora antes del `COMMIT`.

```plantuml
@startuml conteo-ciclico
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Conteo Cíclico con Código de Barras y Ajuste Contable

actor "Encargado\nAlmacén" as ALM
participant "Lector Código\nde Barras" as BAR
participant "UI Almacén" as UI
participant "API\nInventario" as INV
participant "Motor\nContable" as CON
participant "Bitácora\nAuditoría" as AUD
database "Supabase\n(PostgreSQL)" as DB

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
  UI -> INV : confirmarAjuste(conteoId, motivo)
  INV -> INV : validar permiso del principal autenticado
  INV -> DB : BEGIN TRANSACTION (@Transactional)
  INV -> DB : bloquear conteo y stock; verificar versión desde conteo
  INV -> DB : UPDATE StockAlmacen + INSERT MovimientoInventario (AJUSTE)
  INV -> DB : UPDATE ConteoCiclico (CERRADO)
  opt Ajuste con impacto financiero
    INV -> CON : generarPolizaAjusteInventario(diferenciaValorada)
    CON -> DB : INSERT DocumentoOrigen + AsientoContable + DetalleAsiento
  end
  INV -> AUD : registrarAuditoria(entidad="Stock", antes, despues, motivo)
  AUD -> DB : INSERT BitacoraAuditoria
  INV -> DB : COMMIT
  INV --> UI : 200 OK (Conteo cerrado, ajuste auditado y contabilizado)
else Sin diferencias
  INV -> DB : UPDATE ConteoCiclico (estado=CUADRADO)
  INV --> UI : 200 OK (Conteo cerrado sin ajustes)
end
deactivate INV
@enduml
```

### 2.5 Secuencia 5: Procesamiento de Nómina Integrada y Reporte Fiscal SAT

Muestra cómo RRHH consolida asistencias y vacaciones para generar la nómina, contabilizarla atómicamente y permitir al Contador exportar el reporte fiscal mensual.

```plantuml
@startuml procesamiento-nomina
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Nómina Integrada y Consolidación Fiscal

actor "Gerente\nRRHH" as RRHH
participant "API RRHH" as API_RH
participant "Motor\nContable" as CON
participant "Módulo\nFiscal SAT" as SAT
database "Supabase\n(PostgreSQL)" as DB

RRHH -> API_RH : Calcular nómina del periodo (inicio, fin)
activate API_RH
API_RH -> DB : consultarEmpleadosActivos()
API_RH -> DB : consultarAsistenciasYVacaciones(inicio, fin)
DB --> API_RH : incidencias[]

API_RH -> API_RH : calcularPercepcionesYDeducciones()
API_RH -> DB : BEGIN TRANSACTION (@Transactional)
API_RH -> DB : INSERT Nomina (BORRADOR) + DetalleNomina[]
API_RH -> DB : COMMIT
API_RH --> RRHH : Borrador para revisión
RRHH -> API_RH : Confirmar nómina revisada
API_RH -> DB : BEGIN; bloquear nómina y validar periodo/estado
API_RH -> DB : UPDATE Nomina (CONFIRMADA) + auditoría
API_RH -> CON : generarPolizaNomina(nominaId, totalPorDepto[])
activate CON
CON -> DB : INSERT AsientoContable (Gastos de Personal vs Obligaciones por pagar/Retenciones)
deactivate CON
API_RH -> DB : COMMIT
API_RH --> RRHH : 201 Created (Nómina procesada y contabilizada)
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

### 2.6 Secuencia 6: Gestión Maestra (SKU) con Componentes Reutilizables y Auditoría

Muestra el uso de los componentes transversales (**Buscador/Paginador Genérico** y **Bitácora de Auditoría**) al consultar y actualizar el catálogo de productos.

```plantuml
@startuml gestion-maestra
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Gestión Maestra con Componentes Reutilizables

actor "Administrador / Almacén" as ADM
participant "UI Catálogos\n(React)" as UI
participant "Controller\nMaestra" as CTRL
participant "Buscador y\nPaginador" as BUS
participant "Servicio\nProductos" as SVC
participant "Bitácora\nAuditoría" as AUD
database "Supabase\n(PostgreSQL)" as DB

== Consulta parametrizada ==
ADM -> UI : Busca productos (texto, línea, página)
UI -> CTRL : GET /api/v1/productos?q=...&page=0&size=20
CTRL -> BUS : ejecutarConsultaPaginada(filtros, pageable)
BUS -> DB : SELECT * FROM producto WHERE ... LIMIT 20
DB --> BUS : paginaProductos, totalElementos
BUS --> CTRL : PageResponse<ProductoDTO>
CTRL --> UI : 200 OK (Tabla paginada)

== Actualización de SKU con auditoría ==
ADM -> UI : Modifica precioVenta o stockMinimo de SKU
UI -> CTRL : PUT /api/v1/productos/{id}
CTRL -> SVC : actualizarProducto(id, dto, principalAutenticado)
activate SVC
SVC -> DB : BEGIN TRANSACTION (@Transactional)
SVC -> DB : SELECT estadoAnterior FROM producto WHERE id = :id FOR UPDATE
SVC -> DB : UPDATE producto SET ... WHERE id = :id
SVC -> AUD : registrarCambio("Producto", id, antes, despues, usuarioId)
AUD -> DB : INSERT INTO bitacora_auditoria
SVC -> DB : COMMIT
SVC --> CTRL : Producto actualizado
deactivate SVC
CTRL --> UI : 200 OK
@enduml
```

### 2.7 Secuencia 7: Rechazo en Muelle vs. Devolución Posterior a Proveedor

Distingue el **rechazo en muelle** antes de aceptar la recepción (no genera entrada de stock ni CxP) de la **devolución posterior** sobre mercancía previamente aceptada (ejecutada secuencialmente dentro de `@Transactional`).

```plantuml
@startuml rechazo-devolucion
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Rechazo en Muelle vs. Devolución Posterior

actor "Almacenista /\nCompras" as USR
participant "API Compras\n(Spring Boot)" as COM
participant "Control\nInventario" as INV
participant "Motor\nContable" as CON
database "Supabase\n(PostgreSQL)" as DB

alt Escenario A: Rechazo en muelle (antes de aceptar recepción)
  USR -> COM : Registrar rechazo en inspección (ocId, itemsDañados[], motivo)
  activate COM
  COM -> DB : BEGIN TRANSACTION (@Transactional)
  COM -> DB : INSERT RecepcionBienes + DetalleRecepcion (rechazadas) + auditoría
  COM -> DB : COMMIT
  COM --> USR : 200 OK (Rechazo registrado; sin ingreso a stock ni CxP)
  deactivate COM

else Escenario B: Devolución posterior (mercancía ya aceptada en stock)
  USR -> COM : Registrar devolución a proveedor (recepcionId, items[], motivo)
  activate COM
  COM -> DB : BEGIN TRANSACTION (@Transactional)
  COM -> DB : bloquear detalles de recepción y validar saldo retornable
  COM -> INV : validarYDescontarStockDevuelto(items[])
  INV -> DB : bloquear stock por SKU/almacén en orden estable\n+ validar disponible y registrar salida
  COM -> DB : INSERT INTO devolucion_proveedor + detalle_devolucion
  COM -> CON : ajustarCxPYGenerarReversion(recepcionId, montoDevuelto)
  CON -> DB : bloquear CxP y ajustar saldo pendiente
  note over CON,DB : Si ya fue pagada, no confirmar hasta definir tratamiento financiero
  CON -> DB : INSERT asiento_contable (Reversión CxP vs Inventario)
  COM -> DB : INSERT auditoría + DocumentoOrigen; guardar resultado idempotente
  COM -> DB : COMMIT
  COM --> USR : 201 Created (Devolución registrada y contabilizada)
  deactivate COM
end
@enduml
```

### 2.8 Secuencia 8: Reportería BI en Tiempo Real y Exportación PDF (JasperReports)

Muestra cómo la Dirección General consulta tableros ejecutivos consolidados (< 5 s) y exporta reportes formales en PDF usando consultas de solo lectura (`@Transactional(readOnly = true)`).

```plantuml
@startuml reporteria-exportacion-pdf
skinparam shadowing false
skinparam roundcorner 8

title Vista de Procesos - Reportería BI y Exportación JasperReports

actor "Gerencia /\nDirección" as GER
participant "UI Dashboard\n(React)" as UI
participant "Controller BI\n(Spring Boot)" as CTRL
participant "Servicio\nReportería BI" as BI
participant "Motor\nJasperReports" as JASPER
database "Supabase\n(PostgreSQL)" as DB

GER -> UI : Abre Dashboard Ejecutivo (rango fechas, sede)
UI -> CTRL : GET /api/v1/reportes/dashboard?sedeId=...
activate CTRL
CTRL -> BI : obtenerIndicadoresTiempoReal(filtros)
activate BI
BI -> DB : SELECT ventasDia, ventasMes, margenOperativo
BI -> DB : SELECT valorInventario, alertasStockBajo
BI -> DB : SELECT clasificacionABC, rentabilidadClientes
DB --> BI : métricas consolidadas
BI --> CTRL : DashboardKPIDTO
deactivate BI
CTRL --> UI : 200 OK (< 2s / 5s)
deactivate CTRL
UI --> GER : Renderiza gráficas y KPIs

== Exportación de reporte formal ==
GER -> UI : Clic en "Exportar PDF"
UI -> CTRL : GET /api/v1/reportes/rentabilidad/pdf
CTRL -> BI : obtenerDatosRentabilidad(filtros)
BI -> DB : SELECT rentabilidad por cliente y línea
DB --> BI : dataset[]
CTRL -> JASPER : compilarYLlenarReporte("rentabilidad.jrxml", dataset)
activate JASPER
JASPER --> CTRL : archivoBytes (application/pdf)
deactivate JASPER
CTRL --> UI : 200 OK (Descarga PDF)
@enduml
```

## 3. Estrategia de Sincronización y Concurrencia

| Mecanismo | Aplicación en el ERP | Beneficio Técnico |
| ----- | ----- | ----- |
| **Transacciones ACID secuenciales (`@Transactional`)** | Recepción de compras, confirmación/despacho de ventas, devoluciones y nómina | Todas las escrituras en BD comparten una única conexión y transacción en el hilo de Spring; si algo falla, se hace `ROLLBACK` total. |
| **Bloqueo pesimista acotado y ordenado (`FOR UPDATE`)** | Reserva de `StockAlmacen` (`ORDER BY producto_id`) y validación de crédito en `Cliente` | Reduce condiciones de carrera, sobreventas y riesgo de *deadlocks* entre el Portal Web y la Oficina Comercial. |
| **Separación Confirmación vs. Despacho** | Transacción 1 reserva stock y compromete crédito; Transacción 2 descuenta físico, factura y contabiliza | Mantiene consistencia exacta entre existencias físicas, comprometidas y saldo contable. |
| **Idempotencia y Post-Commit** | `idempotencyKey` en recepciones/ventas; JasperPDF y API Transportista fuera de la transacción | Tolerancia a reintentos por latencia de red sin duplicar pólizas ni retener bloqueos en PostgreSQL. |
| **Registro en Bitácora** | Ajustes de inventario, cambios de precios, permisos y accesos | Trazabilidad completa exigida para auditoría interna y fiscal. |

## 4. Reglas de ejecución y recuperación

- Los participantes de negocio representan servicios invocados por controladores autenticados; el acceso a BD se muestra abreviado y se realiza mediante repositorios DAL. BEGIN/COMMIT son fronteras conceptuales gestionadas por Spring, no SQL manual en los controladores.
- Toda escritura crítica incluye auditoría y, cuando corresponda, DocumentoOrigen y asiento balanceado antes del commit. Ante cualquier fallo se revierte la transacción completa; configurar rollback para excepciones comprobadas cuando proceda.
- Los bloqueos siguen un orden común por operación (documento existente, stock ordenado por almacén/SKU, cliente o presupuesto y obligaciones); las operaciones concurrentes deben respetar el mismo orden para recursos compartidos. Los deadlocks residuales requieren rollback y reintento acotado de la operación completa con la misma clave.
- Idempotencia: restricción única por actor, operación y clave; comparar hash de solicitud, devolver resultado confirmado o rechazar reutilización distinta. La clave y resultado se guardan en la misma transacción. ShedLock coordina el scheduler, pero la revalidación y restricciones de BD protegen la integridad.
- Cancelación antes de despacho: bloquear orden, verificar estado, bloquear stock y cliente, liberar reservas y crédito comprometido, cambiar estado a CANCELADA y auditar en una sola transacción. Reintentos no vuelven a liberar.
- Las ventas de contado y devoluciones ya pagadas quedan pendientes de validación de negocio; no se les aplica automáticamente el flujo de crédito.
- Conteo: si cambió el stock desde la lectura física, solicitar reconteo o conciliación antes de ajustar; no permitir físico inferior a reservado sin resolución autorizada.
- Tareas post-commit: tabla técnica persistente de trabajos con clave única, estado, intentos, próxima ejecución y lease; reclamar en transacción corta, ejecutar fuera de ella, guardar resultado en otra transacción. Si el proveedor no ofrece idempotencia, reconciliar antes de repetir una solicitud de resultado incierto.
- Reportes: usar dataset consistente de solo lectura (snapshot cuando se requiera), cerrar transacción antes de renderizar PDF; medir tiempos de extremo a extremo.
- Nómina: validar unicidad del periodo y revalidar incidencias al confirmar; el pago es independiente del reconocimiento de la obligación.
