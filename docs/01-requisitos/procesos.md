# Documentación de Procesos Empresariales: AS-IS vs. TO-BE

> **Proyecto:** Sistema ERP Integral — TechSupply Solutions
> **Fase:** Fase 1 — Análisis y Diseño Arquitectónico

---

## 1. Propósito del Documento

Este documento contrasta la operación actual (**AS-IS**) de **TechSupply Solutions** frente a los flujos optimizados e integrados que habilitará el Sistema ERP (**TO-BE**). Se cubren los cinco procesos centrales del negocio:

1. Gestión de Compras  
2. Gestión de Inventario  
3. Gestión de Ventas y Pedidos  
4. Gestión Contable y Financiera  
5. Gestión de Recursos Humanos (Simplificado)  

Cada proceso incluye su descripción operativa, puntos de falla actuales, flujo objetivo con reglas de negocio, cuadro comparativo y su diagrama de actividades en **PlantUML** (con carriles por rol) listo para renderizar en **PlantText**.

---

## 2. Proceso 1: Gestión de Compras

### 2.1 Situación Actual (AS-IS)
1. El área solicitante detecta de forma empírica la falta de un componente y envía una requisición por correo electrónico o papel.
2. El Gerente de Compras busca manualmente en archivos locales y correos pasados qué proveedor ofrece el producto y a qué precio.
3. Se redacta la Orden de Compra (OC) de forma manual en un documento de Microsoft Word.
4. El seguimiento de entrega se realiza mediante llamadas telefónicas y correos aislados.
5. Al llegar la mercancía al almacén, se recibe sin contrastar formalmente precio ni calidad contra la OC original, y la factura se entrega después a Contabilidad en papel.

**Fallas críticas:** Extravío de solicitudes, sobrecompras por miedo al desabasto, falta de historial de precios y desconexión total con cuentas por pagar.

### 2.2 Flujo Deseado con ERP (TO-BE)
1. **Disparador:** El módulo de Inventario detecta que un SKU cayó por debajo del umbral mínimo y genera una **Requisición Automática** (`UC-11`), o bien un usuario crea una **Requisición Manual** (`UC-10`).
2. **Validación presupuestaria:** El Gerente de Compras revisa la requisición; el ERP valida automáticamente la disponibilidad en el presupuesto del departamento (`UC-43`) y permite aprobarla (`UC-12`).
3. **Selección y Orden de Compra:** Se consulta el catálogo centralizado de proveedores con su histórico de precios y rendimiento (`UC-14`) y se genera la **Orden de Compra** con folio y trazabilidad completa (`UC-13`).
4. **Recepción verificada:** Al arribar al Almacén Logístico, el almacenista verifica cantidad, calidad y precio contra la OC en el sistema (`UC-15`). Si hay discrepancias o daño, registra una **Devolución a Proveedor** (`UC-16`).
5. **Integración automática:** La recepción aprobada dispara dos acciones simultáneas sin recaptura:
   * Incrementa el stock en el **Inventario** (`UC-19`).
   * Registra la **Cuenta por Pagar** (`UC-17`) y genera el **Asiento Contable** automático (`UC-37`).

### 2.3 Diagrama de Flujo TO-BE (PlantUML)

![[proceso-to-be-compras.png]]


### 2.4 Comparativa de Mejora

| Criterio | Estado Actual (AS-IS) | Estado Deseado (TO-BE) |
| :--- | :--- | :--- |
| **Origen de requisición** | Correo electrónico o papel | Automática por punto de reorden o digital |
| **Selección de proveedor** | Búsqueda manual en archivos | Catálogo centralizado con histórico de precios |
| **Emisión de OC** | Mecanografiada en Word | Generación automática con trazabilidad |
| **Recepción e impacto** | Sin verificación formal ni enlace contable | Validada vs. OC; actualiza stock y CxP al instante |

---

## 3. Proceso 2: Gestión de Inventario

### 3.1 Situación Actual (AS-IS)
1. Cada proveedor o sede maneja códigos distintos para un mismo producto, generando duplicidad.
2. Los movimientos de entrada y salida se anotan en papeletas físicas que se capturan con retraso en hojas de Excel.
3. Los conteos físicos son irregulares y los ajustes de diferencias se realizan sin auditoría ni motivo registrado.
4. No existen alertas de stock obsoleto ni análisis de rotación o rentabilidad por línea de producto.

**Fallas críticas:** Desajustes constantes entre el sistema y el anaquel, ventas prometidas sin existencias y mercancía estancada.

### 3.2 Flujo Deseado con ERP (TO-BE)
1. **Codificación única:** Todo artículo cuenta con un **SKU único** y categorización multinivel por línea, proveedor y margen de ganancia (`UC-05`).
2. **Operación con códigos de barras:** Cada entrada (`UC-19`) o salida (`UC-20`) se registra en tiempo real mediante lector de códigos de barras (`UC-23`), actualizando la disponibilidad al instante (`UC-18`).
3. **Control cíclico y ajustes auditados:** El almacenista ejecuta conteos cíclicos programados (`UC-22`). Si existen diferencias, el ERP exige un motivo y usuario autorizado para registrar el ajuste (`UC-21`), dejando rastro en la bitácora (`UC-04`).
4. **Monitoreo inteligente:** El sistema emite alertas automáticas de stock bajo y stock obsoleto (`UC-24`) y calcula en tiempo real la **Clasificación ABC** (`UC-25`) y rotación de inventario (`UC-26`).

### 3.3 Diagrama de Flujo TO-BE (PlantUML)

![[proceso-to-be-inventario.png]]
### 3.4 Comparativa de Mejora

| Criterio | Estado Actual (AS-IS) | Estado Deseado (TO-BE) |
| :--- | :--- | :--- |
| **Codificación** | Múltiples códigos por producto | SKU único centralizado y multinivel |
| **Trazabilidad** | Papeletas manuales sin historial | Movimientos en tiempo real con código de barras |
| **Conteos y ajustes** | Irregulares y sin respaldo | Conteos cíclicos y ajustes auditados por usuario |
| **Análisis** | Inexistente | Alertas automáticas, rotación y análisis ABC |

---

## 4. Proceso 3: Gestión de Ventas y Pedidos

### 4.1 Situación Actual (AS-IS)
1. El cliente llama por teléfono o envía un correo al ejecutivo comercial para solicitar cotización o pedido.
2. El vendedor llama al almacén para preguntar si hay existencias disponibles (información frecuentemente desactualizada).
3. El crédito del cliente se revisa consultando al área de cobranza mediante llamadas.
4. Una vez cerrado el pedido, las facturas se capturan manualmente en el software contable independiente y no existe seguimiento en línea del envío.

**Fallas críticas:** Pérdida de tiempo en confirmaciones, ventas sin stock, errores en precios/descuentos y mala experiencia del cliente.

### 4.2 Flujo Deseado con ERP (TO-BE)
1. **Cotización o Autoservicio:** El cliente ingresa al **Portal Web** para consultar precios, historial y levantar su pedido en línea (`UC-27`, `UC-34`), o el vendedor genera una cotización formal en el ERP (`UC-28`).
2. **Validación en tiempo real:** Al confirmar la **Orden de Venta** (`UC-29`), el ERP verifica automáticamente el stock real (`UC-18`) y valida que el cliente tenga crédito disponible (`UC-31`).
3. **Cálculo y Documentación:** El sistema calcula impuestos (IVA), descuentos autorizados y comisiones de venta (`UC-30`), emitiendo automáticamente la orden de venta, remisión y factura (`UC-32`).
4. **Despacho, Envío y Contabilidad:** Se descuenta el inventario (`UC-20`), se genera el asiento contable automático (`UC-37`) y se enlaza con el transportista para que cliente y vendedor rastreen el envío (`UC-35`). Cuando el cliente paga, se registra el abono en cuentas por cobrar (`UC-33`).

### 4.3 Diagrama de Flujo TO-BE (PlantUML)

![[proceso-to-be-ventas-pedidos.png]]

### 4.4 Comparativa de Mejora

| Criterio | Estado Actual (AS-IS) | Estado Deseado (TO-BE) |
| :--- | :--- | :--- |
| **Captura de pedidos** | Teléfono o correo electrónico | Portal de clientes en línea + módulo comercial |
| **Validación de stock y crédito** | Llamadas manuales a almacén y cobranza | Automática y en tiempo real al crear la orden |
| **Facturación y cálculos** | Sistema contable aparte y cálculo manual | Factura, impuestos, descuentos y comisiones automáticos |
| **Seguimiento de entregas** | Sin visibilidad para el cliente | Integración con transportista y consulta en portal |

---

## 5. Proceso 4: Gestión Contable y Financiera

### 5.1 Situación Actual (AS-IS)
1. El sistema contable trabaja completamente aislado de compras, inventario y ventas.
2. El contador debe conciliar manualmente facturas, recibos y movimientos de almacén al cierre de cada quincena.
3. Los estados financieros llegan con semanas de retraso a la Dirección General.
4. No existe control presupuestario en tiempo real ni trazabilidad directa desde un asiento contable hacia su documento operativo origen.

**Fallas críticas:** Conciliaciones lentas, errores de recaptura, auditorías complejas y riesgo de incumplimiento fiscal.

### 5.2 Flujo Deseado con ERP (TO-BE)
1. **Automatización contable:** Cada operación aprobada en Compras, Ventas, Inventario o Nómina dispara automáticamente su **Asiento Contable** bajo el Plan de Cuentas institucional (`UC-36`, `UC-37`).
2. **Conciliación y Presupuesto:** El sistema mantiene conciliados los auxiliares contra el Libro Mayor (`UC-39`, `UC-42`) y bloquea o alerta gastos que excedan el presupuesto departamental (`UC-43`).
3. **Reportes en tiempo real:** El contador y la dirección consultan el **Balance de Prueba** (`UC-40`) y generan automáticamente Estados de Resultados, Balance General y Flujo de Caja (`UC-41`).
4. **Auditoría y Cumplimiento Fiscal:** Cualquier asiento permite navegar hasta el documento fuente (`UC-44`), y el ERP genera automáticamente los reportes fiscales requeridos por el **SAT** (IVA y retenciones) (`UC-45`).

### 5.3 Diagrama de Flujo TO-BE (PlantUML)

![[proceso-to-be-gestion-contable.png]]

### 5.4 Comparativa de Mejora

| Criterio | Estado Actual (AS-IS) | Estado Deseado (TO-BE) |
| :--- | :--- | :--- |
| **Registro de pólizas** | Manual y días después de la operación | Automático en tiempo real por evento operativo |
| **Conciliación** | Manual y tediosa cada quincena | Continua y vinculada al documento fuente |
| **Reportes financieros** | Quincenales y desactualizados | Balance de prueba y estados financieros al instante |
| **Cumplimiento fiscal** | Cálculo manual de impuestos | Reportes SAT, IVA y retenciones automatizados |

---

## 6. Proceso 5: Gestión de Recursos Humanos (Simplificado)

### 6.1 Situación Actual (AS-IS)
1. Los expedientes de los más de 80 colaboradores se guardan en carpetas físicas y archivos dispersos.
2. La asistencia y las vacaciones se controlan en hojas de cálculo separadas sin validación automática de saldos.
3. La nómina se calcula manualmente en Excel y sus montos globales se envían por correo a Contabilidad para su captura.

**Fallas críticas:** Errores de cálculo en incidencias, retrabajo quincenal y ausencia de reportes de costo laboral por departamento.

### 6.2 Flujo Deseado con ERP (TO-BE)
1. **Expediente único:** RRHH centraliza datos personales, contrato, puesto, departamento y salario de cada empleado (`UC-46`).
2. **Asistencia y Vacaciones:** El empleado registra su asistencia (`UC-47`) y solicita vacaciones (`UC-48`); el sistema valida saldo disponible y notifica a su responsable.
3. **Nómina integrada:** Al cierre de periodo, el ERP calcula automáticamente la nómina considerando asistencias, faltas y vacaciones (`UC-49`), generando de forma automática el asiento contable correspondiente (`UC-37`) y el reporte de costos por departamento (`UC-50`).

### 6.3 Diagrama de Flujo TO-BE (PlantUML)

![[proceso-to-be-rhh.png]]

### 6.4 Comparativa de Mejora

| Criterio | Estado Actual (AS-IS) | Estado Deseado (TO-BE) |
| :--- | :--- | :--- |
| **Expedientes** | Carpetas físicas y archivos aislados | Historial digital centralizado |
| **Asistencia y vacaciones** | Hojas de cálculo independientes | Control unificado con validación de saldos |
| **Nómina y contabilidad** | Cálculo en Excel y envío por correo | Cálculo automático con asiento contable directo |
| **Costos laborales** | Sin desglose por área | Reporte automático de costos por departamento |

---

## 7. Visión Global Integrada (Flujo End-to-End en el ERP)

A diferencia del esquema fragmentado actual, el ERP conecta todos los procesos sobre una única base de datos relacional normalizada, garantizando que cada movimiento operativo alimente automáticamente al inventario, la contabilidad y los tableros de dirección:

![[proceso-to-be-flujo-transversal.png]]