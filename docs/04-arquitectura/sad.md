# Documento de Arquitectura de Software (SAD)

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Versión:** 1.1 (Consolidado Fase 1 + Fase 2)

**Estándar:** Modelo Arquitectónico **4+1 de Kruchten** (estructura inspirada en RUP / IEEE, sin certificación de conformidad)

## 1. Introducción

### 1.1 Propósito
Este **Documento de Arquitectura de Software (SAD)** presenta una visión integral y unificada de la arquitectura del **Sistema ERP Integral para TechSupply Solutions**, consolidando las decisiones de análisis, diseño lógico, concurrencia, implementación, despliegue y componentes reutilizables de las Fases 1 y 2.

### 1.2 Alcance del Sistema y Delimitación Académica
TechSupply Solutions es una distribuidora de componentes electrónicos y suministros TI (12 años de operación, más de 80 colaboradores) con tres sedes físicas (**Oficina Administrativa Central**, **Almacén Logístico** y **Oficina Comercial**) más un **Portal Web** para clientes B2B.

El ERP centraliza **8 módulos funcionales** (`41` requerimientos funcionales, `5` no funcionales y `54` casos de uso):
1. **M1 · Seguridad y Control de Acceso** (`RF-SEG-01..03`)
2. **M2 · Gestión Maestra (Catálogos)** (`RF-MAE-01..06`)
3. **M3 · Gestión de Compras** (`RF-COM-01..06`)
4. **M4 · Gestión de Inventario** (`RF-INV-01..06`)
5. **M5 · Gestión de Ventas y Portal de Clientes** (`RF-VEN-01..06`)
6. **M6 · Gestión Contable y Financiera** (`RF-CON-01..06`)
7. **M7 · Gestión de Recursos Humanos (Simplificado)** (`RF-RHH-01..04`)
8. **M8 · Reportería e Inteligencia de Negocio** (`RF-REP-01..04`)

**Delimitación académica:** La facturación académica genera PDF sin validez fiscal y los reportes fiscales (`RF-CON-06`) generan PDF/CSV de apoyo para la preparación de obligaciones fiscales por el Contador (sin timbrado PAC ni consumo de web services fiscales en tiempo real). El módulo de RRHH cubre expedientes con historial laboral, asistencia, vacaciones, nómina automática y costos por departamento, dejando fuera dispersión bancaria y cálculo de finiquitos complejos.

### 1.3 Documentos de Referencia
- `entrevistas.md` — 8 entrevistas simuladas a stakeholders (`ENT-01` a `ENT-08`).
- `procesos.md` — Flujos AS-IS vs. TO-BE y diagramas de actividad.
- `srs.md` — Especificación de Requerimientos (`41` RF y `5` RNF).
- `casos_de_uso.md` — Catálogo completo de `54` casos de uso (`UC-01` a `UC-54`).
- `vista_logica.md`, `vista_procesos.md`, `vista_implementacion.md`, `vista_despliegue.md` — Vistas 4+1 detalladas.
- `componentes_reutilizables.md` — Especificación de los 7 componentes transversales (`C-01` a `C-07`).

- `razones_decisiones.md` — Registro de decisiones arquitectónicas (ADR-001 a ADR-012).

## 2. Representación Arquitectónica (Modelo 4+1)

| Vista | Enfoque Principal | Artefactos Representativos |
| :--- | :--- | :--- |
| **Vista de Casos de Uso (+1)** | Actores y escenarios críticos que guían la arquitectura | Actores y mecanismos de interacción, 54 UCs y flujos clave (`UC-01`, `UC-15`, `UC-29`, `UC-37`, `UC-49`). |
| **Vista Lógica** | Descomposición modular, entidades de dominio y 3FN | 8 diagramas de clases por módulo, diagrama global de clases y paquetes. |
| **Vista de Procesos** | Concurrencia, sincronización ACID y asincronía | 8 diagramas de secuencia, bloqueo `FOR UPDATE`, separación reserva/despacho y Outbox. |
| **Vista de Implementación** | Organización de código en 5 capas y componentes reutilizables | Monorepo (`frontend/` React + `backend/` Spring Boot 3), `core/` (`C-01..C-07`) y Flyway. |
| **Vista de Despliegue** | Topología física, red, hosting y BD administrada | 3 sedes + Portal Web: navegador → hosting estático (SPA) y navegador → API JVM → Supabase PostgreSQL 14+. |

## 3. Metas y Restricciones Arquitectónicas

### 3.1 Decisiones Tecnológicas Fijas
- **Frontend:** React 18 + TypeScript (Vite, Axios, React Router). Desplegado como SPA mediante hosting estático (Vercel o Nginx).
- **Backend:** Java 17+ / Spring Boot 3 (Maven), Spring Web, Spring Security (JWT *stateless* + BCrypt), Spring Data JPA / Hibernate (`ddl-auto: validate`), Flyway, SpringDoc OpenAPI, JasperReports y ShedLock.
- **Base de Datos:** PostgreSQL 14+ administrado en **Supabase Cloud** (esquema normalizado en **3FN**), consumido exclusivamente desde el backend vía **JDBC / HikariCP con SSL** para preservar el aislamiento de la arquitectura en 5 capas.

### 3.2 Principios y Restricciones
1. **Arquitectura en 5 capas unidireccional:** Presentación → Servicios API REST (`controller/`) → Lógica de Negocio (`service/` + `core/`) → Acceso a Datos (`repository/`) → Persistencia (`entity/` + PostgreSQL). Ninguna capa inferior conoce a una superior.
2. **Integridad ACID secuencial:** Las fronteras `@Transactional` residen exclusivamente en la capa de servicios (`service/`). Todas las operaciones JDBC dentro de una misma transacción se ejecutan secuencialmente en el hilo de Spring.
3. **Precisión financiera:** Todos los importes monetarios usan `NUMERIC` en PostgreSQL y `BigDecimal` en Java (nunca tipos flotantes).
4. **Seguridad por defecto:** Autorización RBAC + verificación de propiedad (`clienteId`, `sedeId`, `empleadoId`) siempre en servidor; bitácora inmutable *append-only* (`bitacora_auditoria`).

## 4. Vista de Casos de Uso (+1)

### 4.1 Actores del Sistema
- **Internos:** Administrador del Sistema, Gerente de Compras, Encargado de Almacén, Vendedor / Ejecutivo Comercial, Contador / Finanzas, Gerente de RRHH, Empleado, Gerencia / Dirección.
- **Externos:** Cliente (Portal Web) y Transportista (API externa, cuando exista integración).
- **Dispositivo de entrada:** Lector de códigos de barras HID.
- **Mecanismo interno:** Planificador temporal coordinado mediante ShedLock; no constituye un actor externo UML.

### 4.2 Casos de Uso Arquitectónicamente Significativos
1. **`UC-01 / UC-02 / UC-03 / UC-04` (Seguridad y Auditoría):** Autenticación JWT, RBAC granular y registro inmutable en `bitacora_auditoria` (incluyendo eventos `LOGIN_FAIL` y `ACCESS_DENIED` con `REQUIRES_NEW`).
2. **`UC-11 / UC-12 / UC-13 / UC-15` (Ciclo de Compras ACID):** Requisición automática sin duplicados por SKU, bloqueo preventivo de presupuesto departamental y recepción (total o parcial) que actualiza atómicamente `DetalleRecepcion`, `StockAlmacen`, `CuentaPorPagar` y `AsientoContable` con `idempotencyKey`.
3. **`UC-27 / UC-29 / UC-31 / UC-32` (Venta, Concurrencia y Despacho):** Dos transacciones separadas: (T1) cálculo de totales + bloqueo `FOR UPDATE` ordenado + reserva de existencias + compromiso de crédito; (T2) salida física en almacén + liberación de reserva + factura/remisión + asiento contable, con PDF JasperReports y aviso al transportista **post-commit**.
4. **`UC-37 / UC-42 / UC-45` (Contabilidad Automática y Fiscal):** Pólizas automáticas balanceadas (`sum(debe) == sum(haber)`) vinculadas a `DocumentoOrigen` polimórfico, conciliación operativa-contable y exportación de reportes SAT/IVA.

5. **`UC-49` (Cálculo y confirmación de nómina):** El cálculo genera una nómina en estado BORRADOR. La confirmación autorizada registra la obligación y su asiento en una transacción atómica, con protección contra contabilizaciones duplicadas. El pago es independiente.

## 5. Vista Lógica

### 5.1 Organización de Paquetes del Dominio (PlantUML)

```plantuml
@startuml paquetes_de_dominio
left to right direction
skinparam shadowing false
skinparam roundcorner 8
skinparam packageStyle folder

title Diagrama de Paquetes - Dependencias entre Módulos del Dominio

package "Seguridad" as P_SEG
package "Gestión Maestra" as P_MAE
package "Componentes Reutilizables\n(Búsqueda, Paginación, PDF, Auditoría)" as P_CORE
package "Inventario" as P_INV
package "Compras" as P_COM
package "Ventas y Portal" as P_VEN
package "Recursos Humanos" as P_RHH
package "Contabilidad y Finanzas" as P_CON
package "Reportería BI" as P_REP

P_COM ..> P_MAE : <<use>>
P_COM ..> P_INV : <<use>>
P_COM ..> P_CON : <<use>>
P_COM ..> P_CORE : <<use>>

P_INV ..> P_MAE : <<use>>
P_INV ..> P_CON : <<use>>
P_INV ..> P_CORE : <<use>>

P_VEN ..> P_MAE : <<use>>
P_VEN ..> P_INV : <<use>>
P_VEN ..> P_CON : <<use>>
P_VEN ..> P_CORE : <<use>>

P_RHH ..> P_MAE : <<use>>
P_RHH ..> P_CON : <<use>>
P_RHH ..> P_CORE : <<use>>

P_CON ..> P_CORE : <<use>>

P_REP ..> P_COM : <<use>>
P_REP ..> P_INV : <<use>>
P_REP ..> P_VEN : <<use>>
P_REP ..> P_CON : <<use>>
P_REP ..> P_RHH : <<use>>
P_REP ..> P_CORE : <<use>>

P_SEG ..> P_CORE : <<use>>
@enduml
```

### 5.2 Entidades Núcleo y Decisiones de Normalización (3FN)
El modelo lógico busca la normalización en 3FN; el inventario definitivo de clases y entidades se mantiene en `vista_logica.md`. Destacan las decisiones estructurales clave:
- **Estructura Organizacional:** `Sede` agrupa `Almacen` y `Departamento` (vinculando empleados y presupuestos).
- **Inventario Desglosado:** `StockAlmacen` mantiene `cantidadFisica` y `cantidadReservada` (disponible = física − reservada), respaldado por `ReservaInventario` por cada `DetalleOrdenVenta` y `MovimientoInventario` auditable.
- **Trazabilidad Polimórfica Contable:** `AsientoContable` referencia a `DocumentoOrigen` (tabla puente con `tipoDocumento`, `documentoId` y `folio`), evitando llaves foráneas nulas múltiples hacia `RecepcionBienes`, `Factura`, `MovimientoInventario` o `Nomina`.
- **Crédito de Clientes:** `Cliente` distingue `limiteCredito`, `saldoActual` (facturado) y `creditoComprometido` (órdenes confirmadas aún no facturadas).
- **Recursos Humanos Histórico:** `Empleado` delega puesto, salario base y vigencia a `HistorialLaboral` para preservar trazabilidad de nóminas pasadas.
- **Outbox de Tareas Asíncronas:** `TareaPersistente` (y `ShedLock`) soportan el envío confiable de notificaciones (`C-05`) y generación asíncrona de documentos (`C-03`).

## 6. Vista de Procesos

### 6.1 Mecanismos de Concurrencia y Sincronización
1. **Bloqueo Pesimista Determinístico (`FOR UPDATE`):** Al confirmar órdenes de venta (`UC-29`), las filas de `stock_almacen` se bloquean con `WHERE almacen_id = :almacenId AND producto_id IN (:productos) ORDER BY producto_id FOR UPDATE` para impedir sobreventas y reducir el riesgo de *deadlocks*, seguido del bloqueo de `cliente`.
2. **Separación Confirmación vs. Despacho:** La confirmación de venta solo reserva inventario y compromete crédito; el descuento físico y la factura ocurren cuando Almacén confirma el despacho.
3. **Idempotencia en Red:** Recepciones de compra y confirmaciones de venta reciben `idempotencyKey` para tolerar reintentos por latencia intermitente desde el Almacén Logístico (`ENT-07`).
4. **Patrón Outbox Post-Commit:** Las notificaciones (`C-05`) y reportes pesados (`C-03`) se registran en `tarea_persistente` dentro de la transacción y son procesados por un *worker* coordinado con **ShedLock** fuera de la transacción principal.

### 6.2 Flujo Arquitectónico de Venta Concurrente (PlantUML)

Secuencia resumida de la venta a crédito. La especificación detallada de `vista_procesos.md` rige la autorización, idempotencia, bloqueos, validación de estados, auditoría y rollback. Se aplica un orden común de bloqueos y reintentos acotados ante interbloqueos.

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

**Garantías transversales:** La FK contable hacia `DocumentoOrigen` no demuestra por sí sola la existencia del documento operativo si se usa una referencia polimórfica; el servicio debe validar dicha relación conforme al modelo lógico definitivo. Los importes requieren reglas explícitas de escala y redondeo. El Outbox admite procesamiento al menos una vez, con reclamación, lease, idempotencia y reintentos acotados; ShedLock no garantiza ausencia de efectos externos duplicados.

## 7. Vista de Implementación

### 7.1 Estructura Física en 5 Capas y Componentes Reutilizables

```text
techsupply-erp/
├── .env.example / .gitignore       # Variables externalizadas (DB_URL, JWT_SECRET)
├── docker-compose.yml
├── backend/                        # Java 17+ / Spring Boot 3 (Maven)
│   ├── src/main/java/com/techsupply/erp/
│   │   ├── config/                 # CORS, OpenAPI/Swagger, ShedLock
│   │   ├── security/               # JwtFilter, JwtProvider, SecurityConfig (C-01)
│   │   ├── controller/             # Capa Servicios REST (/api/v1/*)
│   │   ├── dto/                    # Contratos Request/Response
│   │   ├── service/                # Capa Lógica de Negocio (@Transactional) - 8 módulos
│   │   ├── core/                   # 7 Componentes Reutilizables (C-01..C-07)
│   │   ├── repository/             # Capa Acceso a Datos (JpaRepository + Specification)
│   │   └── entity/                 # Capa Persistencia (@Entity 3FN)
│   ├── src/main/resources/
│   │   ├── application.yml         # ddl-auto: validate + JDBC HikariCP
│   │   ├── db/migration/           # Flyway (V1__schema.sql, V2__seed_data.sql)
│   │   └── reports/                # Plantillas JasperReports (.jrxml)
│   └── src/test/java/com/techsupply/erp/ # Pruebas unitarias e integración
└── frontend/                       # React 18 + TypeScript + Vite
    └── src/
        ├── api/                    # Cliente Axios + interceptores JWT
        ├── context/                # AuthContext (C-01)
        ├── hooks/                  # useCrudResource (C-07), useReportDownload (C-03)
        ├── components/             # DataTable (C-02), NotificationBell (C-05), AuditModal (C-04)
        └── pages/                  # Vistas de los 8 módulos + Portal de Clientes
```

### 7.2 Catálogo de los 7 Componentes Reutilizables (`C-01` a `C-07`)
1. **`C-01 · Autenticación`:** JWT *stateless* (15 min, sin refresh token en el alcance académico), `BCrypt`, verificación de usuario activo y permisos vigentes en BD por petición, sin caché de permisos en la implementación inicial. `AuthPort` (`requirePermission`, `requireClienteAccess`, `requireSedeAccess`, `requireEmpleadoAccess`) aplica autorización por recurso en servidor.
2. **`C-02 · Búsqueda Avanzada`:** `JpaSpecificationExecutor` con whitelist de campos, `authorizedScope` inyectado por el servidor, paginación `PageResponse<D>` y `<DataTable />`.
3. **`C-03 · Reportería`:** JasperReports (`.jrxml` → PDF/CSV) ejecutado tras cerrar `@Transactional(readOnly = true)` o vía `TareaPersistente` post-commit.
4. **`C-04 · Auditoría`:** Registro *append-only* en `bitacora_auditoria` (JSONB) dentro de la transacción de negocio, y `REQUIRES_NEW` para eventos `LOGIN_FAIL` / `ACCESS_DENIED`.
5. **`C-05 · Notificaciones`:** Patrón Outbox (`TareaPersistente` + `ShedLock` + reintentos acotados) para canales In-App, Email (SMTP) y SMS (stub académico).
6. **`C-06 · Validación`:** `BusinessValidator` centralizado (RFC, stock disponible, crédito, presupuesto, partida doble, periodo abierto) y `@RestControllerAdvice` con `ApiErrorResponse` uniforme.
7. **`C-07 · CRUD Genérico`:** `CrudGenericoService` con borrado lógico (`activo = false`) y *hooks* para catálogos base; los módulos transaccionales y entidades sensibles usan servicios especializados.

## 8. Vista de Despliegue

### 8.1 Topología de Infraestructura (PlantUML)

```plantuml
@startuml diagrama-de-despliegue
left to right direction
skinparam shadowing false
skinparam roundcorner 8

title Vista de Despliegue - Infraestructura Cloud y Sedes TechSupply Solutions

node "Oficina Administrativa Central" as SEDE_CENTRAL {
  artifact "Navegador Web\n(Admin, Compras, Contabilidad, RRHH)" as BR_CENTRAL
}

node "Almacén Logístico" as SEDE_ALM {
  artifact "Navegador / Terminal Almacén" as BR_ALM
  artifact "Lector Código de Barras (HID)" as HW_BAR
}

node "Oficina Comercial" as SEDE_COM {
  artifact "Navegador Web (Vendedores)" as BR_COM
}

node "Clientes Externos (Internet)" as CLI_EXT {
  artifact "Navegador Web (Portal Clientes)" as BR_CLI
}

node "CDN / Servidor Estáticos (Vercel o Nginx)" as WEB_SRV {
  artifact "techsupply-frontend (React 18 SPA)" as ART_FE
}

node "Servidor de Aplicaciones (Docker / Cloud PaaS)" as APP_SRV {
  node "JVM 17+ (Contenedor Spring Boot 3)" as JVM {
    artifact "techsupply-erp.jar\n(API REST, JWT, JasperReports, ShedLock)" as ART_BE
  }
}

node "Supabase Cloud (PostgreSQL Administrado)" as SUPA {
  database "PostgreSQL 14+ (Esquema 3FN)" as PG_DB
  artifact "Respaldos según plan y política validada" as PG_BAK
}

cloud "API Externa Transportista" as EXT_TRA
cloud "Portal SAT\n(Presentación Manual)" as EXT_SAT

HW_BAR --> BR_ALM : Entrada USB / Bluetooth

BR_CENTRAL --> ART_FE : Carga SPA (HTTPS)
BR_ALM --> ART_FE : Carga SPA (HTTPS)
BR_COM --> ART_FE : Carga SPA (HTTPS)
BR_CLI --> ART_FE : Carga SPA (HTTPS)

BR_CENTRAL --> ART_BE : API REST / JSON (HTTPS + JWT)
BR_ALM --> ART_BE : API REST / JSON (HTTPS + JWT)
BR_COM --> ART_BE : API REST / JSON (HTTPS + JWT)
BR_CLI --> ART_BE : API REST / JSON (HTTPS + JWT)

ART_BE --> PG_DB : JDBC / HikariCP (SSL/TLS)
PG_DB ..> PG_BAK : Respaldo según política
ART_BE --> EXT_TRA : HTTPS REST (Solicitud/consulta de guías; worker recuperable)
BR_CENTRAL ..> EXT_SAT : Acceso manual; reportes como insumo (sin afirmar formato fiscal aceptado)
@enduml
```

## 9. Requisitos de Calidad, Rendimiento y Pruebas

Las siguientes metas son criterios de aceptación, no resultados de pruebas ni garantías verificadas del proveedor.

| Atributo / RNF | Meta Arquitectónica | Estrategia de Cumplimiento y Verificación |
| :--- | :--- | :--- |
| **RNF-01 (Disponibilidad)** | Meta: 99.5 % uptime; mantenimiento programado máximo 1 h mensual | Contenedores Docker con `/actuator/health`, reinicio automático y BD administrada; verificar SLA, frecuencia de respaldos según plan y restauración. Medir disponibilidad y documentar tratamiento del mantenimiento. |
| **RNF-02 (Rendimiento)** | Consultas `< 2 s`, reportes `< 5 s` | Pool **HikariCP**, índices en `sku`, `movimientos` y `bitacora`, paginación acotada (`maxSize=100`) y pruebas de carga con dataset, concurrencia, red y volumen de reportes documentados. |
| **RNF-03 (Seguridad)** | Cifrado en tránsito y reposo según SRS + RBAC + Auditoría | HTTPS/JDBC SSL (TLS 1.3 preferido, respetando mínimo SRS; verificar AES-256 en reposo), JWT sin confiar en claims de cliente, rol de BD sin `UPDATE`/`DELETE` sobre bitácora y `.env` externalizado. |
| **RNF-04 (Escalabilidad)** | Hasta 200 usuarios simultáneos | Backend *stateless* escalable horizontalmente + **ShedLock** sobre PostgreSQL para coordinar tareas `@Scheduled`; validar capacidad con pruebas de carga de 200 usuarios. |
| **RNF-05 (Mantenibilidad)** | Código modular y esquema reproducible | Arquitectura en 5 capas, 7 componentes reutilizables, **Flyway** (`V1__schema.sql`), cobertura unitaria objetivo ≥ 70 % (**JaCoCo**) e integración con **Testcontainers**. |
