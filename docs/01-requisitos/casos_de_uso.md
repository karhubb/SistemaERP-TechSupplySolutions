# Especificación de Casos de Uso (Vista +1)

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico

**Documento:** Catálogo, Especificación y Diagramas de Casos de Uso (`casos-de-uso.md`)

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
| **Contador / Finanzas** | Humano (Interno) | Gestiona plan de cuentas, conciliación, estados financieros, presupuestos y reportes fiscales SAT. |
| **Gerente de RRHH** | Humano (Interno) | Administra expedientes, asistencia, vacaciones, nómina y costos de personal. |
| **Empleado** | Humano (Interno) | Registra asistencia y solicita vacaciones. |
| **Gerencia / Dirección** | Humano (Interno) | Supervisa dashboards en tiempo real, análisis ABC, rentabilidad y márgenes. |
| **Sistema (Planificador Temporal)** | Disparador Interno | Ejecuta tareas programadas periódicas (umbrales de stock, alertas y asientos automáticos). |
| **Lector de Códigos de Barras** | Dispositivo HID | Periférico operado por el almacenista en modo emulación de teclado. |
| **Transportista (API Externa)** | Sistema Externo | Provee estatus y guías de rastreo de envíos. |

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
| **UC-11** | Generar requisición automática por umbral mínimo | Sistema | `RF-COM-02` |
| **UC-12** | Aprobar requisición de compra (validando presupuesto) | Gerente de Compras | `RF-COM-03` |
| **UC-13** | Generar orden de compra con trazabilidad | Gerente de Compras | `RF-COM-04` |
| **UC-14** | Consultar histórico de precios y rendimiento de proveedor | Gerente de Compras | `RF-COM-04`, `RF-MAE-02` |
| **UC-15** | Verificar y recibir bienes contra orden (cantidad, calidad, precio) | Encargado de Almacén | `RF-COM-05` |
| **UC-16** | Gestionar devoluciones a proveedores | Almacén, Compras | `RF-COM-06` |
| **UC-17** | Registrar cuenta por pagar automática | Contador | `RF-COM-06` |

### 2.4 Módulo 4: Gestión de Inventario

| ID | Caso de Uso | Actor Principal | Requisito Asociado |
| ----- | ----- | ----- | ----- |
| **UC-18** | Consultar stock en tiempo real | Encargado de Almacén, Vendedor | `RF-INV-01` |
| **UC-19** | Registrar entrada de bienes en inventario | Encargado de Almacén | `RF-INV-02` |
| **UC-20** | Registrar salida de bienes de inventario | Encargado de Almacén | `RF-INV-02` |
| **UC-21** | Realizar ajustes de inventario auditados | Encargado de Almacén | `RF-INV-03` |
| **UC-22** | Realizar conteos cíclicos de inventario | Encargado de Almacén | `RF-INV-03` |
| **UC-23** | Escanear códigos de barras en almacén | Encargado de Almacén, Lector | `RF-INV-05` |
| **UC-24** | Generar alertas de stock bajo y stock obsoleto | Sistema, Encargado de Almacén | `RF-INV-04` |
| **UC-25** | Generar clasificación y análisis ABC de inventario | Encargado de Almacén, Gerencia | `RF-INV-06`, `RF-REP-04` |
| **UC-26** | Generar reporte de rotación de inventario | Encargado de Almacén, Gerencia | `RF-INV-06` |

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
| **UC-37** | Asientos contables automáticos | Sistema | `RF-CON-02` |
| **UC-38** | Registrar asientos contables manuales | Contador | `RF-CON-01` |
| **UC-39** | Consultar libro mayor general | Contador | `RF-CON-03` |
| **UC-40** | Generar balance de prueba en tiempo real | Contador | `RF-CON-03` |
| **UC-41** | Generar estados financieros (Resultados, Balance, Flujo de Caja) | Contador, Gerencia | `RF-CON-05` |
| **UC-42** | Realizar conciliación operativa y contable | Contador | `RF-CON-05` |
| **UC-43** | Control y validación presupuestaria | Contador, Gerencia | `RF-CON-04` |
| **UC-44** | Auditar trazabilidad de documento fuente a asiento contable | Contador | `RF-CON-05` |
| **UC-45** | Generar reportes fiscales (SAT, IVA y retenciones) | Contador | `RF-CON-06` |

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
  3. Dentro de una única transacción `@Transactional`, el sistema registra la recepción y su detalle (`DetalleRecepcion`), incrementa el inventario (`UC-19`), genera la Cuenta por Pagar (`UC-17`), crea el asiento contable vinculado (`UC-37`) y registra la auditoría (`UC-04`).
  4. El sistema actualiza el estado de la OC (`PARCIALMENTE_RECIBIDA` o `RECIBIDA`).
* **Flujos Alternativos y Excepciones:**
  * **A1 (Recepción parcial):** Se aceptan las unidades recibidas y quedan pendientes las restantes.
  * **A2 (Discrepancia de precio o excedente):** Se bloquea la confirmación de las partidas afectadas y se notifica a Compras.
  * **A3 (Mercancía dañada/rechazada):** Se registra rechazo sin ingresar al inventario y, si aplica devolución posterior, se ejecuta `UC-16`.
  * **E1 (Fallo o reintento por red):** Rollback completo de la transacción e idempotencia para evitar movimientos o pólizas duplicadas.
* **Postcondiciones:** Stock, CxP, póliza contable y bitácora actualizados atómicamente.

### UC-13 / UC-15: Escenario Integrado de Emisión y Recepción de Compra

* **Actores:** Gerente de Compras, Encargado de Almacén, Sistema.
* **Precondiciones:** Requisición aprobada (`UC-12`) con presupuesto departamental disponible (`UC-43`).
* **Flujo Principal:**
  1. El Gerente de Compras consulta el histórico de precios del proveedor (`UC-14`) y emite la Orden de Compra foliada (`UC-13`).
  2. Al llegar el pedido al Almacén Logístico, el almacenista selecciona la OC y escanea los productos (`UC-23`).
  3. El sistema valida cantidad, estado de calidad y precio unitario contra la OC (`UC-15`).
  4. Al confirmar, el sistema incrementa automáticamente el inventario (`UC-19`), registra la Cuenta por Pagar (`UC-17`) y genera el asiento contable de partida doble (`UC-37`).
* **Flujo Alternativo (Discrepancia):** Si la cantidad o calidad no coincide, el almacenista registra una devolución parcial o total (`UC-16`) y notifica a Compras.
* **Postcondiciones:** Stock actualizado en tiempo real, CxP abierta y póliza contable vinculada al documento fuente.

### UC-29: Crear y Confirmar Orden de Venta (Con Reserva y Crédito)

* **Actores:** Vendedor / Cliente vía Portal (`UC-27`).
* **Precondiciones:** Usuario autenticado (`UC-01`), cliente registrado y productos vigentes (`UC-05`).
* **Flujo Principal:**
  1. El usuario selecciona productos y cantidades; el sistema calcula subtotal, IVA, descuentos y comisiones (`UC-30`).
  2. En una transacción ACID, el sistema bloquea las filas de `StockAlmacen` (`FOR UPDATE`), verifica disponibilidad (`físicas - comprometidas`) y bloquea/valida el crédito del cliente (`UC-31`).
  3. El sistema confirma la `OrdenVenta`, **reserva las existencias** (`cantidadReservada += cantidad`), compromete el crédito y registra auditoría (`UC-04`).
  4. Posteriormente, al despachar en almacén, se registra la salida física (`UC-20`), se libera la reserva, se emite remisión/factura (`UC-32`) y se genera la póliza (`UC-37`).
* **Flujos Alternativos y Excepciones:**
  * **A1 (Stock o crédito insuficiente):** Se rechaza la confirmación (`409 Conflict`) sin comprometer existencias ni crédito.
  * **E1 (Fallo transaccional):** Rollback completo de la reserva y de la orden.
* **Postcondiciones:** Orden confirmada con existencias reservadas hasta el despacho físico.

### UC-27 / UC-29 / UC-32: Escenario Integrado de Venta y Facturación

* **Actores:** Cliente (Portal Web), Vendedor, Sistema.
* **Precondiciones:** Usuario autenticado (`UC-01`), catálogo de productos con SKU vigente (`UC-05`).
* **Flujo Principal:**
  1. El Cliente (o Vendedor) selecciona productos y cantidades en el portal (`UC-27`) o módulo comercial (`UC-29`).
  2. El sistema verifica disponibilidad de inventario en tiempo real (`UC-18`) y saldo de línea de crédito (`UC-31`).
  3. El motor comercial calcula IVA, descuentos y comisiones (`UC-30`).
  4. El sistema confirma la orden, descuenta existencias (`UC-20`), genera orden de venta, remisión y factura PDF (`UC-32`) y crea el asiento contable automático (`UC-37`).
* **Flujo de Excepción:** Si el stock es insuficiente o el cliente excede su límite de crédito, el sistema bloquea la confirmación y muestra el motivo específico.
* **Postcondiciones:** Stock descontado, factura emitida y guía de envío lista para seguimiento (`UC-35`).

### UC-37 / UC-41 / UC-45: Contabilidad Automática, Estados Financieros y Cumplimiento SAT

* **Actores:** Sistema, Contador / Finanzas, Gerencia.
* **Precondiciones:** Plan de cuentas configurado (`UC-36`) y transacción operativa confirmada.
* **Flujo Principal:**
  1. Cada recepción de compra, factura de venta, ajuste de inventario o nómina dispara automáticamente la creación de su asiento contable balanceado (`UC-37`).
  2. El asiento queda vinculado mediante llave foránea al documento origen para auditoría (`UC-44`).
  3. El Contador consulta el Balance de Prueba en tiempo real (`UC-40`) y genera Estado de Resultados, Balance General y Flujo de Caja (`UC-41`).
  4. Al cierre del periodo, el sistema consolida IVA trasladado, IVA acreditable y retenciones para exportar el reporte fiscal SAT (`UC-45`).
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
  BorderColor #1E293B
}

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
actor "Sistema" as Sistema <<Automático>>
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
  usecase "UC-43: Control y validación presupuestaria" as UC43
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

UC12 ..> UC43 : <<include>>
UC16 ..> UC15 : <<extend>>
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
  usecase "UC-18: Consultar stock en tiempo real" as UC18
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

rectangle "Gestión Contable y Financiera" {
  usecase "UC-36: Gestionar plan de cuentas" as UC36
  usecase "UC-37: Asientos contables automáticos" as UC37
  usecase "UC-38: Asientos contables manuales" as UC38
  usecase "UC-39: Consultar libro mayor" as UC39
  usecase "UC-40: Balance de prueba en tiempo real" as UC40
  usecase "UC-41: Estados financieros" as UC41
  usecase "UC-42: Conciliación operativa-contable" as UC42
  usecase "UC-43: Control y validación presupuestaria" as UC43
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
  usecase "UC-37: Asientos contables automáticos" as UC37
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
actor "Gerente de\nCompras" as Compras
actor "Vendedor" as Vendedor
actor "Contador" as Contador
actor "Encargado de\nAlmacén" as Almacen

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

### 4.9 Diagrama general de casos de uso (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam roundcorner 10
skinparam nodesep 12
skinparam ranksep 35
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
  FontSize 11
}
skinparam actor {
  BackgroundColor #E2E8F0
  BorderColor #1E293B
  FontSize 11
}

title Diagrama General de Casos de Uso — ERP TechSupply Solutions (54 UCs)

actor "Administrador\ndel Sistema" as Admin
actor "Usuario Interno" as Usuario
actor "Cliente\n(Portal Web)" as Cliente
actor "Gerente de\nCompras" as Compras
actor "Encargado de\nAlmacén" as Almacen
actor "Vendedor" as Vendedor
actor "Contador" as Contador
actor "Gerente de\nRRHH" as RRHH
actor "Empleado" as Empleado
actor "Gerencia" as Gerencia
actor "Sistema" as Sistema <<Automático>>
actor "Lector Códigos\nde Barras" as Scanner <<Hardware>>
actor "Transportista" as Transportista <<Externo>>

rectangle "Sistema ERP Integral — TechSupply Solutions" {

  package "M1: Seguridad y Control de Acceso" {
    usecase "UC-01: Autenticar usuario (JWT)" as UC01
    usecase "UC-02: Gestionar usuarios" as UC02
    usecase "UC-03: Gestionar roles y permisos (RBAC)" as UC03
    usecase "UC-04: Consultar bitácora de auditoría" as UC04
  }

  package "M2: Gestión Maestra (Catálogos)" {
    usecase "UC-05: Gestionar catálogo de productos (SKU)" as UC05
    usecase "UC-06: Gestionar catálogo de proveedores" as UC06
    usecase "UC-07: Gestionar catálogo de clientes" as UC07
    usecase "UC-08: Gestionar almacenes y sedes" as UC08
    usecase "UC-09: Gestionar rutas de entrega" as UC09
  }

  package "M3: Gestión de Compras" {
    usecase "UC-10: Generar requisición manual" as UC10
    usecase "UC-11: Generar requisición automática" as UC11
    usecase "UC-12: Aprobar requisición" as UC12
    usecase "UC-13: Generar orden de compra" as UC13
    usecase "UC-14: Consultar histórico de proveedores" as UC14
    usecase "UC-15: Verificar y recibir bienes" as UC15
    usecase "UC-16: Gestionar devoluciones" as UC16
    usecase "UC-17: Registrar cuenta por pagar" as UC17
  }

  package "M4: Gestión de Inventario" {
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

  package "M5: Gestión de Ventas y Portal" {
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

  package "M6: Gestión Contable y Financiera" {
    usecase "UC-36: Gestionar plan de cuentas" as UC36
    usecase "UC-37: Asientos contables automáticos" as UC37
    usecase "UC-38: Asientos contables manuales" as UC38
    usecase "UC-39: Consultar libro mayor" as UC39
    usecase "UC-40: Balance de prueba en tiempo real" as UC40
    usecase "UC-41: Estados financieros" as UC41
    usecase "UC-42: Conciliación operativa-contable" as UC42
    usecase "UC-43: Control y validación presupuestaria" as UC43
    usecase "UC-44: Auditar trazabilidad contable" as UC44
    usecase "UC-45: Reportes fiscales SAT/IVA" as UC45
  }

  package "M7: Gestión de Recursos Humanos" {
    usecase "UC-46: Gestionar historial de empleados" as UC46
    usecase "UC-47: Control de asistencia" as UC47
    usecase "UC-48: Solicitudes y saldo de vacaciones" as UC48
    usecase "UC-49: Calcular nómina automática" as UC49
    usecase "UC-50: Costos de personal por departamento" as UC50
  }

  package "M8: Reportería e Inteligencia de Negocio" {
    usecase "UC-51: Dashboards en tiempo real" as UC51
    usecase "UC-52: Reportes parametrizables" as UC52
    usecase "UC-53: Rentabilidad por cliente" as UC53
    usecase "UC-54: Reporte de margen operativo" as UC54
  }
}

' --- Módulo 1 ---
Admin --> UC01
Admin --> UC02
Admin --> UC03
Admin --> UC04
Usuario --> UC01
Cliente --> UC01

' --- Módulo 2 ---
Admin --> UC05
Admin --> UC08
Admin --> UC09
Compras --> UC06
Almacen --> UC05
Almacen --> UC08
Almacen --> UC09
Vendedor --> UC07

' --- Módulo 3 ---
Compras --> UC10
Compras --> UC12
Compras --> UC13
Compras --> UC14
Compras --> UC16
Almacen --> UC15
Almacen --> UC16
Sistema --> UC11
Contador --> UC17

' --- Módulo 4 ---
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

' --- Módulo 5 ---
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

' --- Módulo 6 ---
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

' --- Módulo 7 ---
RRHH --> UC46
RRHH --> UC47
RRHH --> UC48
RRHH --> UC49
RRHH --> UC50
Empleado --> UC47
Empleado --> UC48
Contador --> UC49
Gerencia --> UC50

' --- Módulo 8 ---
Gerencia --> UC51
Gerencia --> UC52
Gerencia --> UC53
Gerencia --> UC54
Compras --> UC52
Vendedor --> UC53
Contador --> UC54

' --- Relaciones <<include>> y <<extend>> ---
UC12 ..> UC43 : <<include>>
UC16 ..> UC15 : <<extend>>
UC23 ..> UC19 : <<extend>>
UC23 ..> UC20 : <<extend>>
UC23 ..> UC22 : <<extend>>
UC21 ..> UC22 : <<extend>>
UC27 ..> UC18 : <<include>>
UC27 ..> UC29 : <<include>>
UC28 ..> UC18 : <<include>>
UC29 ..> UC18 : <<include>>
UC29 ..> UC30 : <<include>>
UC29 ..> UC31 : <<include>>
UC49 ..> UC37 : <<include>>
@enduml
```