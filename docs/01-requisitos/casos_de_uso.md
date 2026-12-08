# Especificación de Casos de Uso (Vista +1)

>**Proyecto:** Sistema ERP Integral — TechSupply Solutions  
>**Fase:** Fase 1 — Análisis y Diseño Arquitectónico  

---

## 1. Propósito y Actores del Sistema

Este documento representa la **Vista de Casos de Uso (el "+1" del modelo arquitectónico 4+1)**, unificando los requerimientos del `srs.md`, las entrevistas (`entrevistas.md`) y los procesos (`procesos.md`). Se identifican **54 casos de uso** distribuidos en **8 módulos funcionales**.

### 1.1 Catálogo de Actores

| Actor | Tipo | Descripción |
| :--- | :--- | :--- |
| **Administrador del Sistema** | Humano (Interno) | Administra usuarios, roles (RBAC), bitácora de auditoría y catálogos base. |
| **Gerente de Compras** | Humano (Interno) | Gestiona proveedores, requisiciones, órdenes de compra y devoluciones. |
| **Encargado de Almacén** | Humano (Interno) | Opera recepciones, entradas, salidas, conteos cíclicos, ajustes y escaneo. |
| **Vendedor / Ejecutivo Comercial** | Humano (Interno) | Atiende cotizaciones, órdenes de venta, clientes y seguimiento de pedidos. |
| **Cliente (Portal Web)** | Humano (Externo) | Consulta catálogo/stock, realiza pedidos en línea, revisa historial y envíos. |
| **Contador / Finanzas** | Humano (Interno) | Gestiona plan de cuentas, conciliación, estados financieros, presupuestos y SAT. |
| **Gerente de RRHH** | Humano (Interno) | Administra expedientes, asistencia, vacaciones, nómina y costos de personal. |
| **Empleado** | Humano (Interno) | Registra asistencia y solicita vacaciones. |
| **Gerencia / Dirección** | Humano (Interno) | Supervisa dashboards en tiempo real, análisis ABC, rentabilidad y márgenes. |
| **Sistema / Temporizador** | Sistema (Automático) | Ejecuta requisiciones por umbral mínimo, alertas de stock y asientos contables. |
| **Lector de Códigos de Barras** | Hardware | Captura identificadores SKU en operaciones físicas de almacén. |
| **Transportista (API Externa)** | Sistema Externo | Provee estatus y guías de rastreo de envíos. |
| **SAT / Autoridad Fiscal** | Entidad Externa | Destinatario de reportes fiscales de IVA y retenciones. |

---

## 2. Catálogo General de Casos de Uso por Módulo

### 2.1 Módulo 1: Seguridad y Control de Acceso

| ID | Caso de Uso | Actor Principal | Requisito Asociado |
| :--- | :--- | :--- | :--- |
| **UC-01** | Autenticar usuario (Inicio de sesión robusto JWT) | Todos los usuarios | `RF-SEG-01`, `RNF-03` |
| **UC-02** | Gestionar usuarios | Administrador del Sistema | `RF-SEG-02` |
| **UC-03** | Gestionar roles y permisos (RBAC) | Administrador del Sistema | `RF-SEG-02` |
| **UC-04** | Consultar bitácora de auditoría de cambios | Administrador del Sistema | `RF-SEG-03` |

### 2.2 Módulo 2: Gestión Maestra (Catálogos)

| ID | Caso de Uso | Actor Principal | Requisito Asociado |
| :--- | :--- | :--- | :--- |
| **UC-05** | Gestionar catálogo de productos (SKU único y categorización multinivel) | Administrador, Almacén | `RF-MAE-01` |
| **UC-06** | Gestionar catálogo de proveedores | Gerente de Compras | `RF-MAE-02` |
| **UC-07** | Gestionar catálogo de clientes | Vendedor | `RF-MAE-03` |
| **UC-08** | Gestionar almacenes y sedes | Administrador, Almacén | `RF-MAE-05` |
| **UC-09** | Gestionar rutas de entrega | Administrador, Almacén | `RF-MAE-06` |

### 2.3 Módulo 3: Gestión de Compras

| ID | Caso de Uso | Actor Principal | Requisito Asociado |
| :--- | :--- | :--- | :--- |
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
| :--- | :--- | :--- | :--- |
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
| :--- | :--- | :--- | :--- |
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
| :--- | :--- | :--- | :--- |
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
| :--- | :--- | :--- | :--- |
| **UC-46** | Gestionar historial de empleados (contrato, puesto, salario) | Gerente de RRHH | `RF-RHH-01`, `RF-MAE-04` |
| **UC-47** | Registrar y controlar asistencia | Empleado, RRHH | `RF-RHH-02` |
| **UC-48** | Gestionar solicitudes y saldo de vacaciones | Empleado, RRHH | `RF-RHH-03` |
| **UC-49** | Calcular y procesar nómina automática | RRHH, Contador | `RF-RHH-04` |
| **UC-50** | Generar reportes de costos de personal por departamento | RRHH, Gerencia | `RF-RHH-04` |

### 2.8 Módulo 8: Reportería e Inteligencia de Negocio

| ID | Caso de Uso | Actor Principal | Requisito Asociado |
| :--- | :--- | :--- | :--- |
| **UC-51** | Visualizar dashboards ejecutivos en tiempo real | Gerencia | `RF-REP-01` |
| **UC-52** | Generar reportes parametrizables | Gerencia, Compras | `RF-REP-02`, `RF-REP-04` |
| **UC-53** | Consultar rentabilidad por cliente | Gerencia, Vendedor | `RF-REP-03` |
| **UC-54** | Consultar reporte de margen operativo | Gerencia, Contador | `RF-REP-03` |

---

## 3. Especificación Detallada de Casos de Uso Críticos

### UC-13 / UC-15: Emisión y Recepción Verificada de Orden de Compra
* **Actores:** Gerente de Compras, Encargado de Almacén, Sistema.
* **Precondiciones:** Requisición aprobada (`UC-12`) con presupuesto departamental disponible (`UC-43`).
* **Flujo Principal:**
  1. El Gerente de Compras consulta el histórico de precios del proveedor (`UC-14`) y emite la Orden de Compra foliada (`UC-13`).
  2. Al llegar el pedido al Almacén Logístico, el almacenista selecciona la OC y escanea los productos (`UC-23`).
  3. El sistema valida cantidad, estado de calidad y precio unitario contra la OC (`UC-15`).
  4. Al confirmar, el sistema incrementa automáticamente el inventario (`UC-19`), registra la Cuenta por Pagar (`UC-17`) y genera el asiento contable de partida doble (`UC-37`).
* **Flujo Alternativo (Discrepancia):** Si la cantidad o calidad no coincide, el almacenista registra una devolución parcial o total (`UC-16`) y notifica a Compras.
* **Postcondiciones:** Stock actualizado en tiempo real, CxP abierta y póliza contable vinculada al documento fuente.

### UC-27 / UC-29 / UC-32: Pedido en Línea, Orden de Venta y Facturación Automática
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
  4. Al cierre del periodo, el sistema consolida IVA trasladado, IVA acreditable y retenciones para generar el reporte fiscal SAT (`UC-45`).
* **Postcondiciones:** Contabilidad cuadrada en tiempo real sin recaptura manual.

---

## 4. Diagramas de Casos de Uso por Módulo (PlantUML)

### 4.1 Módulo 1: Seguridad y Control de Acceso

![[Diseño de Software/Proyecto2/casos-de-uso-por-modulo/casos-de-uso-seguridad-y-control-de-acceso.png]]

### 4.2 Módulo 2: Gestión Maestra (Catálogos)

![[Diseño de Software/Proyecto2/casos-de-uso-por-modulo/casos-de-uso-catalogos.png]]

### 4.3 Módulo 3: Gestión de Compras

![[Diseño de Software/Proyecto2/casos-de-uso-por-modulo/casos-de-uso-compras.png]]

### 4.4 Módulo 4: Gestión de Inventario

![[Diseño de Software/Proyecto2/casos-de-uso-por-modulo/casos-de-uso-inventario.png]]

### 4.5 Módulo 5: Gestión de Ventas y Portal de Clientes

![[casos-de-uso-ventas-pedidos.png]]

### 4.6 Módulo 6: Gestión Contable y Financiera

![[casos-de-uso-gestion-contable.png]]

### 4.7 Módulo 7: Gestión de Recursos Humanos

![[casos-de-uso-rrhh.png]]

### 4.8 Módulo 8: Reportería e Inteligencia de Negocio

![[casos-de-uso-reporteria-inteligencia-de-negocio.png]]