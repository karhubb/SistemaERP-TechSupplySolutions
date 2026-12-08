# Especificación de Casos de Uso (Vista +1)

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico

**Documento:** Catálogo, Especificación y Diagramas de Casos de Uso (`casos_de_uso.md`)

## 1. Propósito y Actores del Sistema

Este documento representa la **Vista de Casos de Uso (el "+1" del modelo arquitectónico 4+1)**, unificando los requerimientos del `srs.md`, las entrevistas (`entrevistas.md`) y los procesos (`procesos.md`). Se identifican **54 casos de uso** distribuidos en **8 módulos funcionales**.

### 1.1 Catálogo de Actores

| Actor | Tipo | Descripción | 
| ----- | ----- | ----- | 
| **Administrador del Sistema** | Humano (Interno) | Administra usuarios, roles (RBAC), bitácora de auditoría y catálogos base. | 
| **Gerente de Compras** | Humano (Interno) | Gestiona proveedores, requisiciones, órdenes de compra y devoluciones. | 
| **Encargado de Almacén** | Humano (Interno) | Opera recepciones, entradas, salidas, conteos cíclicos, ajustes y escaneo. | 
| **Vendedor / Ejecutivo Comercial** | Humano (Interno) | Atiende cotizaciones, órdenes de venta, clientes y seguimiento de pedidos. | 
| **Cliente (Portal Web)** | Humano (Externo) | Consulta catálogo/stock, realiza pedidos en línea, revisa historial y envíos. | 
| **Contador / Finanzas** | Humano (Interno) | Gestiona plan de cuentas, conciliación, estados financieros, presupuestos y SAT. | 
| **Gerente de RRHH** | Humano (Interno) | Administra expedientes, asistencia, vacaciones, nómina y costos de personal. | 
| **Empleado** | Humano (Interno) | Registra asistencia y solicita vacaciones. | 
| **Gerencia / Dirección** | Humano (Interno) | Supervisa dashboards en tiempo real, análisis ABC, rentabilidad y márgenes. | 
| **Planificador Temporal** | Disparador Interno | Ejecuta tareas programadas periódicas (umbrales de stock y alertas); no es un actor humano externo. | 
| **Lector de Códigos de Barras** | Dispositivo HID | Periférico operado por el almacenista en modo emulación de teclado. | 
| **Transportista (API Externa)** | Sistema Externo | Provee estatus y guías de rastreo de envíos. | 
| **SAT / Autoridad Fiscal** | Entidad Externa (Pasiva) | Destinatario final de los reportes fiscales exportados por el Contador. | 

## 2. Catálogo General de Casos de Uso por Módulo

### 2.1 Módulo 1: Seguridad y Control de Acceso

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-01** | Autenticar usuario (Inicio de sesión robusto JWT) | Todos los usuarios | `RF-SEG-01`, `RNF-03` | 
| **UC-02** | Gestionar usuarios | Administrador del Sistema | `RF-SEG-02` | 
| **UC-03** | Gestionar roles y permisos (RBAC) | Administrador del Sistema | `RF-SEG-02` | 
| **UC-04** | Consultar bitácora de auditoría de cambios | Administrador del Sistema | `RF-SEG-03` | 

### 2.2 Módulo 2: Gestión Maestra (Catálogos)

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-05** | Gestionar catálogo de productos (SKU único y categorización multinivel) | Administrador, Almacén | `RF-MAE-01` | 
| **UC-06** | Gestionar catálogo de proveedores | Gerente de Compras | `RF-MAE-02` | 
| **UC-07** | Gestionar catálogo de clientes | Vendedor | `RF-MAE-03` | 
| **UC-08** | Gestionar almacenes y sedes | Administrador, Almacén | `RF-MAE-05` | 
| **UC-09** | Gestionar rutas de entrega | Administrador, Almacén | `RF-MAE-06` | 

### 2.3 Módulo 3: Gestión de Compras

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-10** | Generar requisición de compra manual | Gerente de Compras | `RF-COM-01` | 
| **UC-11** | Generar requisición automática por umbral mínimo | Sistema / Temporizador | `RF-COM-02` | 
| **UC-12** | Aprobar requisición de compra (validando presupuesto) | Gerente de Compras | `RF-COM-03` | 
| **UC-13** | Generar orden de compra con trazabilidad | Gerente de Compras | `RF-COM-04` | 
| **UC-14** | Consultar histórico de precios y rendimiento de proveedor | Gerente de Compras | `RF-COM-04`, `RF-MAE-02` | 
| **UC-15** | Verificar y recibir bienes contra orden (cantidad, calidad, precio) | Encargado de Almacén | `RF-COM-05` | 
| **UC-16** | Gestionar devoluciones a proveedores | Almacén, Compras | `RF-COM-06` | 
| **UC-17** | Registrar cuenta por pagar automática | Contador / Sistema | `RF-COM-06` | 

### 2.4 Módulo 4: Gestión de Inventario

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-18** | Consultar disponibilidad de stock en tiempo real | Almacén, Vendedor | `RF-INV-01` | 
| **UC-19** | Registrar entrada de bienes en inventario | Encargado de Almacén | `RF-INV-02` | 
| **UC-20** | Registrar salida de bienes de inventario | Encargado de Almacén | `RF-INV-02` | 
| **UC-21** | Realizar ajustes de inventario auditados | Encargado de Almacén | `RF-INV-03` | 
| **UC-22** | Realizar conteos cíclicos de inventario | Encargado de Almacén | `RF-INV-03` | 
| **UC-23** | Escanear códigos de barras en almacén | Almacén, Lector | `RF-INV-05` | 
| **UC-24** | Generar alertas de stock bajo y stock obsoleto | Sistema, Almacén | `RF-INV-04` | 
| **UC-25** | Generar clasificación y análisis ABC de inventario | Almacén, Gerencia | `RF-INV-06`, `RF-REP-04` | 
| **UC-26** | Generar reporte de rotación de inventario | Almacén, Gerencia | `RF-INV-06` | 

### 2.5 Módulo 5: Gestión de Ventas y Portal de Clientes

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-27** | Realizar pedido en línea (Portal de clientes) | Cliente | `RF-VEN-01` | 
| **UC-28** | Gestionar cotizaciones | Vendedor | `RF-VEN-02` | 
| **UC-29** | Crear orden de venta | Vendedor | `RF-VEN-02` | 
| **UC-30** | Calcular impuestos, descuentos y comisiones automáticamente | Sistema | `RF-VEN-03` | 
| **UC-31** | Validar límite de crédito y gestión de cobranza | Vendedor, Contador | `RF-VEN-05` | 
| **UC-32** | Generar documentos de venta (orden, remisión, factura) | Vendedor | `RF-VEN-04` | 
| **UC-33** | Registrar pago de cliente (cuentas por cobrar) | Contador | `RF-VEN-05` | 
| **UC-34** | Consultar historial completo de cliente y crédito disponible | Cliente, Vendedor | `RF-VEN-05` | 
| **UC-35** | Gestionar y rastrear envíos con transportista | Cliente, Vendedor, Transportista | `RF-VEN-06` | 

### 2.6 Módulo 6: Gestión Contable y Financiera

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-36** | Gestionar plan de cuentas | Contador | `RF-CON-01` | 
| **UC-37** | Generar asientos contables automáticos desde operaciones | Sistema | `RF-CON-02` | 
| **UC-38** | Registrar asientos contables manuales | Contador | `RF-CON-01` | 
| **UC-39** | Consultar libro mayor general | Contador | `RF-CON-03` | 
| **UC-40** | Generar balance de prueba en tiempo real | Contador | `RF-CON-03` | 
| **UC-41** | Generar estados financieros (Resultados, Balance, Flujo de Caja) | Contador, Gerencia | `RF-CON-05` | 
| **UC-42** | Realizar conciliación operativa y contable | Contador | `RF-CON-05` | 
| **UC-43** | Gestionar control presupuestario por departamento | Contador, Gerencia | `RF-CON-04` | 
| **UC-44** | Auditar trazabilidad de documento fuente a asiento contable | Contador | `RF-CON-05` | 
| **UC-45** | Generar reportes fiscales (SAT, IVA y retenciones) | Contador, SAT | `RF-CON-06` | 

### 2.7 Módulo 7: Gestión de Recursos Humanos (Simplificado)

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-46** | Gestionar historial de empleados (contrato, puesto, salario) | Gerente de RRHH | `RF-RHH-01`, `RF-MAE-04` | 
| **UC-47** | Registrar y controlar asistencia | Empleado, RRHH | `RF-RHH-02` | 
| **UC-48** | Gestionar solicitudes y saldo de vacaciones | Empleado, RRHH | `RF-RHH-03` | 
| **UC-49** | Calcular y procesar nómina automática | RRHH, Contador | `RF-RHH-04` | 
| **UC-50** | Generar reportes de costos de personal por departamento | RRHH, Gerencia | `RF-RHH-04` | 

### 2.8 Módulo 8: Reportería e Inteligencia de Negocio

| ID | Caso de Uso | Actor Principal | Requisito Asociado | 
| ----- | ----- | ----- | ----- | 
| **UC-51** | Visualizar dashboards ejecutivos en tiempo real | Gerencia | `RF-REP-01` | 
| **UC-52** | Generar reportes parametrizables | Gerencia, Compras | `RF-REP-02`, `RF-REP-04` | 
| **UC-53** | Consultar rentabilidad por cliente | Gerencia, Vendedor | `RF-REP-03` | 
| **UC-54** | Consultar reporte de margen operativo | Gerencia, Contador | `RF-REP-03` | 

## 3. Especificación Detallada de Casos de Uso Críticos

### UC-15: Verificar y Recibir Bienes contra Orden de Compra (Detalle Individual)
* **Actores:** Encargado de Almacén (Principal), Gerente de Compras (Secundario).
* **Precondiciones:** Usuario autenticado (`UC-01`), Orden de Compra vigente con cantidades pendientes (`UC-13`).
* **Flujo Principal:**
  1. El almacenista selecciona la OC y escanea los productos recibidos (`UC-23`).
  2. El sistema valida cantidad recibida, inspección de calidad y precio unitario pactado contra la OC.
  3. Dentro de una única transacción `@Transactional`, el sistema registra la recepción y su detalle (`DetalleRecepcion`), incrementa el inventario (`UC-19`), genera la Cuenta por Pagar (`UC-17`), crea el asiento contable vinculado (`UC-37`) y registra la auditoría (`RF-SEG-03`).
  4. El sistema actualiza el estado de la OC (`PARCIALMENTE_RECIBIDA` o `RECIBIDA`).
* **Flujos Alternativos y Excepciones:**
  * **A1 (Recepción parcial):** Se aceptan las unidades recibidas y quedan pendientes las restantes.
  * **A2 (Discrepancia de precio o excedente):** Se bloquea la confirmación de las partidas afectadas y se notifica a Compras.
  * **A3 (Mercancía dañada/rechazada):** Se registra rechazo sin ingresar al inventario ; una devolución posterior solo aplica a unidades previamente aceptadas (`UC-16`).
  * **E1 (Fallo o reintento por red):** Rollback completo de la transacción e idempotencia para evitar movimientos o pólizas duplicadas.
* **Postcondiciones:** Stock, CxP, póliza contable y bitácora actualizados atómicamente.

### UC-13 / UC-15: Escenario Integrado de Emisión y Recepción de Compra

* **Actores:** Gerente de Compras, Encargado de Almacén.
* **Precondiciones:** Requisición aprobada y presupuesto comprometido.
* **Flujo Principal:**
  1. Compras consulta histórico y emite OC foliada (UC-14, UC-13).
  2. Almacén identifica partidas y verifica cantidad, calidad y precio (UC-15, UC-23).
  3. El servicio bloquea OC y partidas, verifica cantidades pendientes e idempotencia y registra detalle de recepción.
  4. En una única transacción registra stock, CxP, asiento y auditoría por unidades aceptadas y actualiza estado de OC.
* **Alternativas:** Recepción parcial conserva cantidades pendientes; rechazo no afecta stock ni CxP; discrepancias quedan pendientes de resolución. UC-16 corresponde a devoluciones posteriores de unidades aceptadas. Fallos revierten la transacción.
* **Postcondiciones:** Recepción trazable y efectos contables consistentes.

### UC-29: Crear y Confirmar Orden de Venta (Con Reserva y Crédito)
* **Actores:** Vendedor / Cliente vía Portal (`UC-27`).
* **Precondiciones:** Usuario autenticado (`UC-01`), cliente registrado y productos vigentes (`UC-05`).
* **Flujo Principal:**
  1. El usuario selecciona productos y cantidades; el sistema calcula subtotal, IVA, descuentos y comisiones (`UC-30`).
  2. En una transacción ACID, el sistema bloquea las filas de `StockAlmacen` (`FOR UPDATE`), verifica disponibilidad (`físicas - comprometidas`) y bloquea/valida el crédito del cliente (`UC-31`).
  3. El sistema confirma la `OrdenVenta`, **reserva las existencias** (`cantidadReservada += cantidad`), compromete el crédito y registra auditoría (`RF-SEG-03`).
  4. En una operación posterior e independiente, al despachar en almacén, se registra la salida física (`UC-20`), se libera la reserva, se emite remisión/factura (`UC-32`) y se genera la póliza (`UC-37`).
* **Flujos Alternativos y Excepciones:**
  * **A1 (Stock o crédito insuficiente):** Se rechaza la confirmación (`409 Conflict`) sin comprometer existencias ni crédito.
  * **A2 (Cancelación previa al despacho):** Liberar reservas y crédito comprometido atómicamente.
  * **E1 (Fallo transaccional):** Rollback de la operación afectada.
* **Postcondiciones:** Orden confirmada con existencias reservadas hasta el despacho físico.

### UC-27 / UC-29 / UC-32: Escenario Integrado de Venta y Facturación

* **Actores:** Cliente, Vendedor, Encargado de Almacén, Transportista.
* **Precondiciones:** Usuario autenticado y autorizado, cliente registrado y productos vigentes.
* **Flujo Principal:**
  1. Seleccionar productos y calcular importe definitivo (UC-30).
  2. Bloquear filas de stock por SKU/almacén y cliente; validar disponibilidad y crédito (UC-18, UC-31).
  3. Confirmar orden, registrar reservas y comprometer crédito cuando corresponda; auditar y confirmar transacción (UC-29).
  4. Almacén prepara y confirma despacho en una segunda transacción: descontar físico, liberar reserva, emitir remisión y factura académica, convertir crédito comprometido en saldo por cobrar, generar asiento y auditoría (UC-20, UC-32, UC-37).
  5. Tras el commit, generar PDF y gestionar guía de envío (UC-35).
* **Alternativas:** Stock/crédito insuficiente impide confirmar; cancelación previa libera compromisos; fallos revierten la operación afectada; indisponibilidad del transportista deja integración pendiente de reintento.
* **Postcondiciones:** Orden confirmada con reserva hasta despacho; después, stock físico y contabilidad actualizados.

### UC-37 / UC-41 / UC-45: Contabilidad Automática, Estados Financieros y Cumplimiento SAT

* **Actores:** Sistema, Contador / Finanzas, Gerencia.

* **Precondiciones:** Plan de cuentas configurado (`UC-36`) y transacción operativa confirmada.

* **Flujo Principal:**

  1. Cada recepción de compra, factura de venta, ajuste de inventario o nómina dispara automáticamente la creación de su asiento contable balanceado (`UC-37`).

  2. El asiento queda vinculado mediante llave foránea al documento origen para auditoría (`UC-44`).

  3. El Contador consulta el Balance de Prueba en tiempo real (`UC-40`) y genera Estado de Resultados, Balance General y Flujo de Caja (`UC-41`).

  4. Al cierre del periodo, el sistema consolida IVA trasladado, IVA acreditable y retenciones para generar el reporte fiscal SAT (`UC-45`).

* **Postcondiciones:** Contabilidad cuadrada en tiempo real sin recaptura manual.

## 4. Diagramas de Casos de Uso por Módulo (PlantUML)

### 4.1 Módulo 1: Seguridad y Control de Acceso

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 1: Seguridad y Control de Acceso

actor "Administrador\ndel Sistema" as Admin
actor "Usuario Interno" as Usuario
actor "Cliente\n(Portal Web)" as Cliente

rectangle "Seguridad y Control de Acceso" {
  usecase "UC-01: Autenticar usuario\n(JWT)" as UC01
  usecase "UC-02: Gestionar usuarios" as UC02
  usecase "UC-03: Gestionar roles y\npermisos (RBAC)" as UC03
  usecase "UC-04: Consultar bitácora de\nauditoría de cambios" as UC04
}

Admin --> UC01
Admin --> UC02
Admin --> UC03
Admin --> UC04
Usuario --> UC01
Cliente --> UC01
UC02 ..> UC03 : <<include>>
@enduml

```

### 4.2 Módulo 2: Gestión Maestra (Catálogos)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B}

title Módulo 2: Gestión Maestra (Catálogos)

actor "Administrador\ndel Sistema" as Admin
actor "Gerente de\nCompras" as Compras
actor "Encargado de\nAlmacén" as Almacen
actor "Vendedor" as Vendedor

rectangle "Gestión Maestra" {
  usecase "UC-05: Gestionar catálogo de\nproductos (SKU único)" as UC05
  usecase "UC-06: Gestionar catálogo de\nproveedores" as UC06
  usecase "UC-07: Gestionar catálogo de\nclientes" as UC07
  usecase "UC-08: Gestionar almacenes\ny sedes" as UC08
  usecase "UC-09: Gestionar rutas de\nentrega" as UC09
}

Admin --> UC05
Admin --> UC08
Admin --> UC09
Compras --> UC06
Almacen --> UC05
Almacen --> UC08
Almacen --> UC09
Vendedor --> UC07
@enduml

```

### 4.3 Módulo 3: Gestión de Compras

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 3: Gestión de Compras

actor "Gerente de\nCompras" as Compras
actor "Encargado de\nAlmacén" as Almacen
actor "Sistema /\nTemporizador" as Sistema <<Automático>>
actor "Contador" as Contador

rectangle "Gestión de Compras" {
  usecase "UC-10: Generar requisición manual" as UC10
  usecase "UC-11: Generar requisición automática" as UC11
  usecase "UC-12: Aprobar requisición" as UC12
  usecase "UC-13: Generar orden de compra" as UC13
  usecase "UC-14: Consultar histórico de proveedores" as UC14
  usecase "UC-15: Verificar y recibir bienes" as UC15
  usecase "UC-16: Gestionar devoluciones" as UC16
  usecase "UC-17: Registrar cuenta por pagar" as UC17
  usecase "UC-43: Validar presupuesto" as UC43
}

Compras --> UC10
Compras --> UC12
Compras --> UC13
Compras --> UC14
Compras --> UC16
Almacen --> UC15
Almacen --> UC16
Sistema --> UC11
Contador --> UC17

UC13 ..> UC14 : <<include>>
UC12 ..> UC43 : <<include>>
UC15 ..> UC17 : <<include>>
@enduml

```

### 4.4 Módulo 4: Gestión de Inventario

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 4: Gestión de Inventario

actor "Encargado de\nAlmacén" as Almacen
actor "Vendedor" as Vendedor
actor "Gerencia" as Gerencia
actor "Lector Códigos\nde Barras" as Scanner <<Hardware>>
actor "Sistema" as Sistema <<Automático>>

rectangle "Gestión de Inventario" {
  usecase "UC-18: Consultar stock en tiempo real" as UC18
  usecase "UC-19: Registrar entrada de bienes" as UC19
  usecase "UC-20: Registrar salida de bienes" as UC20
  usecase "UC-21: Realizar ajustes auditados" as UC21
  usecase "UC-22: Realizar conteos cíclicos" as UC22
  usecase "UC-23: Escanear códigos de barras" as UC23
  usecase "UC-24: Alertas de stock bajo/obsoleto" as UC24
  usecase "UC-25: Análisis ABC de inventario" as UC25
  usecase "UC-26: Reporte de rotación" as UC26
}

Almacen --> UC18
Almacen --> UC19
Almacen --> UC20
Almacen --> UC21
Almacen --> UC22
Almacen --> UC23
Almacen --> UC24
Almacen --> UC25
Almacen --> UC26
Vendedor --> UC18
Gerencia --> UC25
Gerencia --> UC26
Scanner --> UC23
Sistema --> UC24

UC23 ..> UC19 : <<extend>>
UC23 ..> UC20 : <<extend>>
UC23 ..> UC22 : <<extend>>
UC21 ..> UC22 : <<extend>>
@enduml

```

### 4.5 Módulo 5: Gestión de Ventas y Portal de Clientes

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 5: Gestión de Ventas y Portal de Clientes

actor "Cliente\n(Portal Web)" as Cliente
actor "Vendedor" as Vendedor
actor "Contador" as Contador
actor "Transportista" as Transportista <<Externo>>

rectangle "Gestión de Ventas y Pedidos" {
  usecase "UC-18: Verificar stock en tiempo real" as UC18
  usecase "UC-27: Realizar pedido en línea" as UC27
  usecase "UC-28: Gestionar cotizaciones" as UC28
  usecase "UC-29: Crear orden de venta" as UC29
  usecase "UC-30: Calcular impuestos y comisiones" as UC30
  usecase "UC-31: Validar crédito y cobranza" as UC31
  usecase "UC-32: Generar orden, remisión y factura" as UC32
  usecase "UC-33: Registrar pago de cliente" as UC33
  usecase "UC-34: Consultar historial de cliente" as UC34
  usecase "UC-35: Rastrear envíos" as UC35
}

Cliente --> UC27
Cliente --> UC34
Cliente --> UC35
Vendedor --> UC28
Vendedor --> UC29
Vendedor --> UC31
Vendedor --> UC32
Vendedor --> UC34
Vendedor --> UC35
Contador --> UC31
Contador --> UC33
Transportista --> UC35

UC27 ..> UC18 : <<include>>
UC27 ..> UC29 : <<include>>
UC28 ..> UC18 : <<include>>
UC29 ..> UC18 : <<include>>
UC29 ..> UC30 : <<include>>
UC29 ..> UC31 : <<include>>
@enduml

```

### 4.6 Módulo 6: Gestión Contable y Financiera

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 6: Gestión Contable y Financiera

actor "Contador" as Contador
actor "Gerencia" as Gerencia
actor "Sistema" as Sistema <<Automático>>
actor "SAT" as SAT <<Externo>>

rectangle "Gestión Contable y Financiera" {
  usecase "UC-36: Gestionar plan de cuentas" as UC36
  usecase "UC-37: Asientos contables automáticos" as UC37
  usecase "UC-38: Asientos contables manuales" as UC38
  usecase "UC-39: Consultar libro mayor" as UC39
  usecase "UC-40: Balance de prueba en tiempo real" as UC40
  usecase "UC-41: Estados financieros" as UC41
  usecase "UC-42: Conciliación operativa-contable" as UC42
  usecase "UC-43: Control presupuestario" as UC43
  usecase "UC-44: Auditar trazabilidad contable" as UC44
  usecase "UC-45: Reportes fiscales SAT/IVA" as UC45
}

Contador --> UC36
Contador --> UC38
Contador --> UC39
Contador --> UC40
Contador --> UC41
Contador --> UC42
Contador --> UC43
Contador --> UC44
Contador --> UC45
Gerencia --> UC41
Gerencia --> UC43
Sistema --> UC37
SAT --> UC45


@enduml

```

### 4.7 Módulo 7: Gestión de Recursos Humanos

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 7: Gestión de Recursos Humanos

actor "Gerente de RRHH" as RRHH
actor "Empleado" as Empleado
actor "Contador" as Contador
actor "Gerencia" as Gerencia

rectangle "Gestión de Recursos Humanos" {
  usecase "UC-46: Gestionar historial de empleados" as UC46
  usecase "UC-47: Control de asistencia" as UC47
  usecase "UC-48: Solicitudes y saldo de vacaciones" as UC48
  usecase "UC-49: Calcular nómina automática" as UC49
  usecase "UC-50: Costos de personal por departamento" as UC50
  usecase "UC-37: Asiento contable de nómina" as UC37
}

RRHH --> UC46
RRHH --> UC47
RRHH --> UC48
RRHH --> UC49
RRHH --> UC50
Empleado --> UC47
Empleado --> UC48
Contador --> UC49
Gerencia --> UC50

UC49 ..> UC37 : <<include>>
@enduml

```

### 4.8 Módulo 8: Reportería e Inteligencia de Negocio

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
}

title Módulo 8: Reportería e Inteligencia de Negocio

actor "Gerencia" as Gerencia
actor "Gerente de Compras" as Compras
actor "Vendedor" as Vendedor
actor "Contador" as Contador
actor "Almacén" as Almacen

rectangle "Reportería e Inteligencia de Negocio" {
  usecase "UC-51: Dashboards en tiempo real" as UC51
  usecase "UC-52: Reportes parametrizables" as UC52
  usecase "UC-53: Rentabilidad por cliente" as UC53
  usecase "UC-54: Reporte de margen operativo" as UC54
  usecase "UC-25: Análisis ABC de inventario" as UC25
}

Gerencia --> UC51
Gerencia --> UC52
Gerencia --> UC53
Gerencia --> UC54
Gerencia --> UC25
Compras --> UC52
Vendedor --> UC53
Contador --> UC54
Almacen --> UC25
@enduml

```
## Reglas de ejecución complementarias

UC-49 distingue cálculo en borrador y confirmación autorizada, que genera el asiento una sola vez. UC-15 y UC-29 usan idempotencia persistente. UC-29 describe ventas a crédito; contado pendiente de validación. PDF y guía se procesan mediante tareas persistentes después del commit.
