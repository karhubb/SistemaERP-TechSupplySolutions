# Especificación de Requerimientos de Software (SRS)

> **Proyecto:** Sistema ERP Integral — TechSupply Solutions
> **Fase:** Fase 1 — Análisis y Diseño Arquitectónico
**Estándar de referencia:** ISO/IEC/IEEE 29148 (estructura adaptada)  

---
## 1. Introducción

### 1.1 Propósito
Este documento especifica de forma formal y verificable los requerimientos funcionales (`RF-*`) y no funcionales (`RNF-*`) del **Sistema de Gestión Empresarial (ERP)** para **TechSupply Solutions**. Sirve como contrato técnico entre los stakeholders entrevistados (`entrevistas.md`), el modelado de procesos (`procesos.md`), la especificación de casos de uso (`casos-de-uso.md`) y el equipo de desarrollo.

---
### 1.2 Alcance del Sistema
El sistema integrará en una única plataforma web las operaciones de las tres sedes de TechSupply Solutions (Oficina Administrativa Central, Almacén Logístico y Oficina Comercial), cubriendo ocho módulos:
1. Seguridad y Control de Acceso
2. Gestión Maestra (Catálogos)
3. Gestión de Compras
4. Gestión de Inventario
5. Gestión de Ventas y Portal de Clientes
6. Gestión Contable y Financiera
7. Gestión de Recursos Humanos (Simplificado)
8. Reportería e Inteligencia de Negocio

---
### 1.3 Definiciones y Acrónimos
* **SKU (Stock Keeping Unit):** Código único identificador de cada producto en el catálogo e inventario.
* **RBAC (Role-Based Access Control):** Control de acceso basado en roles y permisos.
* **SAT:** Servicio de Administración Tributaria (cumplimiento fiscal de IVA y retenciones).
* **Análisis ABC:** Clasificación de inventario por valor de consumo o rotación (A: alto impacto, B: medio, C: bajo).
* **DAL (Data Access Layer):** Capa de acceso a datos encargada de repositorios y transacciones.
* 
---
## 2. Descripción General

### 2.1 Perspectiva del Producto y Arquitectura
El ERP se implementará bajo una **arquitectura en 5 capas** con separación estricta de responsabilidades:
* **Capa de Presentación:** Aplicación web SPA en React 18+ y TypeScript (dashboards, formularios, reportes y portal de clientes).
* **Capa de Servicios (API REST):** Endpoints documentados con Swagger/OpenAPI, autenticación JWT y autorización RBAC.
* **Capa de Lógica de Negocio:** Reglas de compras, ventas, inventario, contabilidad automática, RRHH y componentes reutilizables (búsqueda, paginación, generación de reportes PDF).
* **Capa de Acceso a Datos (DAL):** Repositorios, manejo transaccional ACID y caché de consultas frecuentes.
* **Capa de Persistencia:** Base de datos relacional normalizada en PostgreSQL 14+
---
### 2.2 Perfiles de Usuario
* **Administrador del Sistema:** Gestión de usuarios, roles, auditoría y catálogos base.
* **Gerente de Compras:** Requisiciones, proveedores, órdenes de compra y devoluciones.
* **Encargado de Almacén:** Recepción, entradas/salidas, conteos cíclicos, códigos de barras y rutas.
* **Vendedor / Ejecutivo Comercial:** Cotizaciones, órdenes de venta, clientes y seguimiento de envíos.
* **Cliente (Portal Web):** Consulta de catálogo/stock, pedidos en línea, historial y rastreo.
* **Contador / Finanzas:** Plan de cuentas, conciliación, estados financieros, presupuestos y reportes SAT.
* **Gerente de RRHH y Empleado:** Expedientes, asistencia, vacaciones y nómina.
* **Gerencia / Dirección:** Dashboards en tiempo real, análisis ABC, rentabilidad y márgenes.
--- 
### 2.3 Restricciones Técnicas
* El almacén logístico presenta latencia intermitente, por lo que las operaciones transaccionales deben ser ligeras y atómicas.
* El sistema debe garantizar integridad referencial estricta y trazabilidad desde cada documento fuente hasta su asiento contable.

---

## 3. Requerimientos Funcionales

### 3.1 Módulo 1: Seguridad y Control de Acceso

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-SEG-01** | Autenticación robusta | El sistema debe autenticar usuarios internos y clientes mediante credenciales cifradas y emisión de tokens JWT con expiración configurable. | Crítica | `ENT-07` / `UC-01` |
| **RF-SEG-02** | Control de acceso basado en roles (RBAC) | El sistema debe permitir crear usuarios y asignarles roles con permisos granulares por módulo y acción (lectura, escritura, aprobación). | Crítica | `ENT-07` / `UC-02`, `UC-03` |
| **RF-SEG-03** | Auditoría de cambios | El sistema debe registrar automáticamente en una bitácora inmutable el usuario, fecha/hora, entidad modificada y valores anterior/nuevo de toda operación crítica. | Crítica | `ENT-01`, `ENT-07` / `UC-04` |

### 3.2 Módulo 2: Gestión Maestra (Catálogos)

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-MAE-01** | Catálogo de productos (SKU) | El sistema debe gestionar productos con código único (SKU), código de barras, categorización multinivel (línea, proveedor, margen), stock mínimo y días de obsolescencia. | Crítica | `ENT-03` / `UC-05` |
| **RF-MAE-02** | Catálogo de proveedores | El sistema debe centralizar los datos fiscales, de contacto, condiciones comerciales e histórico de precios y rendimiento de cada proveedor. | Crítica | `ENT-02` / `UC-06` |
| **RF-MAE-03** | Catálogo de clientes | El sistema debe administrar clientes con datos fiscales, direcciones de entrega, límite de crédito autorizado y condiciones de pago. | Crítica | `ENT-04` / `UC-07` |
| **RF-MAE-04** | Catálogo de empleados | El sistema debe registrar colaboradores vinculados a su sede, departamento, puesto, contrato y salario base. | Media | `ENT-06` / `UC-46` |
| **RF-MAE-05** | Gestión de almacenes | El sistema debe administrar las sedes y ubicaciones físicas de almacenamiento para controlar el stock por almacén. | Alta | `ENT-03` / `UC-08` |
| **RF-MAE-06** | Rutas de entrega | El sistema debe permitir definir y administrar rutas logísticas de distribución para la asignación de envíos. | Media | `ENT-03` / `UC-09` |

### 3.3 Módulo 3: Gestión de Compras

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-COM-01** | Requisiciones manuales | El sistema debe permitir a usuarios autorizados crear solicitudes internas de compra indicando producto, cantidad, sede y justificación. | Alta | `ENT-02` / `UC-10` |
| **RF-COM-02** | Requisiciones automáticas | El sistema debe generar automáticamente una requisición de compra cuando el stock disponible de un SKU caiga por debajo de su umbral mínimo. | Crítica | `ENT-02` / `UC-11` |
| **RF-COM-03** | Aprobación y presupuesto | El sistema debe validar el presupuesto departamental disponible antes de aprobar una requisición o emitir una orden de compra. | Alta | `ENT-02`, `ENT-05` / `UC-12` |
| **RF-COM-04** | Órdenes de compra trazables | El sistema debe generar órdenes de compra foliadas a partir de requisiciones aprobadas, consultando el histórico de precios del proveedor. | Crítica | `ENT-02` / `UC-13`, `UC-14` |
| **RF-COM-05** | Recepción verificada | El sistema debe registrar la recepción de bienes verificando cantidad recibida, estado de calidad y precio unitario contra la orden de compra. | Crítica | `ENT-02` / `UC-15` |
| **RF-COM-06** | Devoluciones y Cuentas por Pagar | El sistema debe permitir registrar devoluciones a proveedores por rechazo y generar automáticamente la cuenta por pagar al confirmar la recepción. | Alta | `ENT-02` / `UC-16`, `UC-17` |

### 3.4 Módulo 4: Gestión de Inventario

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-INV-01** | Consulta en tiempo real | El sistema debe mostrar existencias disponibles, comprometidas y en tránsito en tiempo real por SKU y almacén. | Crítica | `ENT-03`, `ENT-04` / `UC-18` |
| **RF-INV-02** | Entradas y salidas | El sistema debe registrar todo movimiento de entrada (compra/devolución) o salida (venta/merma/devolución) actualizando el saldo al instante. | Crítica | `ENT-03` / `UC-19`, `UC-20` |
| **RF-INV-03** | Ajustes y conteos cíclicos | El sistema debe soportar conteos cíclicos programados y exigir justificación y autorización para cualquier ajuste de inventario. | Alta | `ENT-03` / `UC-21`, `UC-22` |
| **RF-INV-04** | Alertas de stock | El sistema debe emitir alertas automáticas ante niveles por debajo del mínimo configurado o mercancía sin rotación (stock obsoleto). | Alta | `ENT-02`, `ENT-03` / `UC-24` |
| **RF-INV-05** | Integración con código de barras | El sistema debe permitir la lectura de códigos de barras para agilizar recepciones, despachos y conteos físicos en almacén. | Alta | `ENT-03` / `UC-23` |
| **RF-INV-06** | Rotación y análisis ABC | El sistema debe calcular la clasificación ABC del inventario y generar reportes de índice de rotación por producto y categoría. | Alta | `ENT-03` / `UC-25`, `UC-26` |

### 3.5 Módulo 5: Gestión de Ventas y Portal de Clientes

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-VEN-01** | Portal de clientes | El sistema debe proveer un portal web donde los clientes consulten catálogo, precios, disponibilidad y realicen pedidos en línea. | Alta | `ENT-04`, `ENT-08` / `UC-27` |
| **RF-VEN-02** | Cotizaciones y órdenes de venta | El sistema debe gestionar cotizaciones convertibles en órdenes de venta, validando disponibilidad de stock y precios vigentes en tiempo real. | Crítica | `ENT-04` / `UC-28`, `UC-29` |
| **RF-VEN-03** | Cálculo fiscal y comercial | El sistema debe calcular automáticamente impuestos (IVA), descuentos autorizados y comisiones por vendedor en cada operación. | Crítica | `ENT-04` / `UC-30` |
| **RF-VEN-04** | Documentación automática | El sistema debe generar automáticamente la orden de venta, remisión de entrega y factura digital descargable en PDF. | Crítica | `ENT-04` / `UC-32` |
| **RF-VEN-05** | Crédito, cobranza e historial | El sistema debe validar el límite de crédito antes de confirmar ventas, registrar pagos recibidos y mostrar el historial completo del cliente. | Crítica | `ENT-04`, `ENT-08` / `UC-31`, `UC-33`, `UC-34` |
| **RF-VEN-06** | Seguimiento de envíos | El sistema debe integrarse con el servicio de transportista (o simulador de guías) para consultar el estatus de entrega en tiempo real. | Media | `ENT-04`, `ENT-08` / `UC-35` |

### 3.6 Módulo 6: Gestión Contable y Financiera

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-CON-01** | Plan de cuentas y pólizas manuales | El sistema debe administrar un plan de cuentas jerárquico y permitir el registro de asientos contables manuales balanceados. | Alta | `ENT-05` / `UC-36`, `UC-38` |
| **RF-CON-02** | Asientos contables automáticos | El sistema debe generar automáticamente asientos de partida doble a partir de recepciones de compra, facturación de ventas, ajustes de inventario y nómina. | Crítica | `ENT-05` / `UC-37` |
| **RF-CON-03** | Mayor general y balance de prueba | El sistema debe actualizar en tiempo real el libro mayor y generar el balance de prueba al instante sin procesos de cierre manual. | Alta | `ENT-05` / `UC-39`, `UC-40` |
| **RF-CON-04** | Control presupuestario | El sistema debe asignar presupuestos por departamento y validar su disponibilidad en compras y gastos operativos. | Alta | `ENT-02`, `ENT-05` / `UC-43` |
| **RF-CON-05** | Conciliación, auditoría y estados financieros | El sistema debe generar automáticamente Estado de Resultados, Balance General y Flujo de Caja, permitiendo auditar desde el asiento hasta el documento fuente. | Crítica | `ENT-05` / `UC-41`, `UC-42`, `UC-44` |
| **RF-CON-06** | Cumplimiento fiscal (SAT) | El sistema debe generar reportes fiscales automáticos de IVA trasladado, IVA acreditable y retenciones para cumplimiento ante el SAT. | Crítica | `ENT-05` / `UC-45` |

### 3.7 Módulo 7: Gestión de Recursos Humanos (Simplificado)

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-RHH-01** | Historial de empleados | El sistema debe almacenar datos personales, contrato, puesto, departamento y salario de cada colaborador. | Media | `ENT-06` / `UC-46` |
| **RF-RHH-02** | Control de asistencia | El sistema debe permitir registrar entradas, salidas e incidencias de asistencia del personal. | Media | `ENT-06` / `UC-47` |
| **RF-RHH-03** | Gestión de vacaciones | El sistema debe administrar solicitudes, aprobaciones y saldo de días de vacaciones por empleado. | Media | `ENT-06` / `UC-48` |
| **RF-RHH-04** | Nómina y costos por departamento | El sistema debe calcular automáticamente la nómina del periodo, generar su asiento contable y emitir reportes de costos de personal por departamento. | Alta | `ENT-06` / `UC-49`, `UC-50` |

### 3.8 Módulo 8: Reportería e Inteligencia de Negocio

| ID | Requerimiento | Descripción | Prioridad | Trazabilidad |
| :--- | :--- | :--- | :---: | :--- |
| **RF-REP-01** | Dashboards en tiempo real | El sistema debe presentar tableros ejecutivos interactivos con indicadores clave de ventas, inventario, finanzas y alertas operativas. | Crítica | `ENT-01` / `UC-51` |
| **RF-REP-02** | Reportes parametrizables | El sistema debe permitir filtrar y exportar reportes por rango de fechas, sede, departamento, producto o cliente. | Alta | `ENT-01` / `UC-52` |
| **RF-REP-03** | Rentabilidad y margen operativo | El sistema debe calcular reportes de rentabilidad por cliente y margen operativo por línea de producto. | Alta | `ENT-01` / `UC-53`, `UC-54` |
| **RF-REP-04** | Reportes de desempeño comercial | El sistema debe ofrecer métricas de ventas por vendedor, cumplimiento de pedidos y análisis ABC integrado. | Media | `ENT-01`, `ENT-04` / `UC-25`, `UC-52` |

---

## 4. Requerimientos No Funcionales

| ID | Categoría | Especificación Verificable | Trazabilidad |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Disponibilidad | El sistema debe garantizar un **99.5% de uptime**, con ventanas de mantenimiento programado que no excedan 1 hora mensual. | `ENT-01`, `ENT-07` |
| **RNF-02** | Rendimiento | Las consultas operativas estándar (catálogos, stock, pedidos) deben responder en **< 2 segundos**, y la generación de reportes complejos en **< 5 segundos**. | `ENT-07` |
| **RNF-03** | Seguridad | Autenticación mediante JWT, contraseñas con hash seguro, cifrado TLS en tránsito, cifrado de datos sensibles en reposo, RBAC estricto y cumplimiento fiscal vigente. | `ENT-05`, `ENT-07` |
| **RNF-04** | Escalabilidad | La arquitectura debe soportar el crecimiento desde los ~80 colaboradores actuales hasta **200 usuarios concurrentes** sin degradación de tiempos de respuesta. | `ENT-01`, `ENT-07` |
| **RNF-05** | Mantenibilidad y Arquitectura | Diseño basado en el **modelo de 4+1 vistas**, separación estricta en 5 capas, componentes reutilizables, documentación OpenAPI/Swagger y base de datos relacional normalizada (3FN). | `ENT-01`, `ENT-07` |

---

## 5. Requerimientos de Interfaces Externas

* **Interfaz de Usuario:** Aplicación web responsiva accesible desde navegadores modernos en escritorio (oficinas) y tabletas/terminales (almacén).
* **Interfaz de Hardware:** Compatibilidad con lectores de códigos de barras USB/Bluetooth en modo emulación de teclado (`HID`) para captura directa de SKU.
* **Interfaces de Software y Reportes:**
  * API REST JSON documentada bajo estándar **OpenAPI 3.0 (Swagger)**.
  * Generador de documentos PDF (**ReportLab** o **JasperReports**) para órdenes de compra, remisiones, facturas y estados financieros.
  * Conector desacoplado (adaptador) para consulta de guías con **Transportistas** y exportación fiscal compatible con lineamientos del **SAT**.

---

## 6. Matriz de Trazabilidad Global

| Módulo | Requerimientos (`RF-*`) | Entrevistas Origen | Casos de Uso Asociados |
| :--- | :--- | :--- | :--- |
| Seguridad | `RF-SEG-01` .. `RF-SEG-03` | `ENT-01`, `ENT-07` | `UC-01` .. `UC-04` |
| Gestión Maestra | `RF-MAE-01` .. `RF-MAE-06` | `ENT-02`, `ENT-03`, `ENT-04`, `ENT-06` | `UC-05` .. `UC-09`, `UC-46` |
| Compras | `RF-COM-01` .. `RF-COM-06` | `ENT-02`, `ENT-05` | `UC-10` .. `UC-17` |
| Inventario | `RF-INV-01` .. `RF-INV-06` | `ENT-02`, `ENT-03`, `ENT-04` | `UC-18` .. `UC-26` |
| Ventas y Portal | `RF-VEN-01` .. `RF-VEN-06` | `ENT-04`, `ENT-08` | `UC-27` .. `UC-35` |
| Contabilidad | `RF-CON-01` .. `RF-CON-06` | `ENT-02`, `ENT-05` | `UC-36` .. `UC-45` |
| Recursos Humanos | `RF-RHH-01` .. `RF-RHH-04` | `ENT-06` | `UC-46` .. `UC-50` |
| Reportería y BI | `RF-REP-01` .. `RF-REP-04` | `ENT-01`, `ENT-04` | `UC-51` .. `UC-54` |
