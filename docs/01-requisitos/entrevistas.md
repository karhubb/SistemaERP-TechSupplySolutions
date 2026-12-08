# Levantamiento de Requerimientos: Entrevistas con Stakeholders

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico

**Documento:** Registro de Entrevistas Semiestructuradas (`entrevistas.md`)

## 1. Protocolo y Metodología de Levantamiento

Para comprender el contexto operativo de **TechSupply Solutions** (distribuidora de componentes electrónicos y suministros de TI con 12 años de trayectoria, más de 80 colaboradores y presencia en tres sedes), el equipo de análisis diseñó **8 entrevistas semiestructuradas simuladas**, con una duración estimada de entre 45 y 60 minutos cada una.

> **Nota metodológica:** Las entrevistas fueron elaboradas a partir de la narrativa oficial del proyecto académico. Los nombres de los participantes, testimonios y detalles operativos complementarios corresponden a escenarios ficticios construidos para representar las necesidades de los stakeholders; las reglas de negocio derivadas se consideran propuestas de diseño sujetas a validación.

El guion base de cada sesión cubrió cuatro ejes:

1. **Contexto operativo (AS-IS):** Herramientas actuales, flujos manuales y puntos de fricción diarios.

2. **Impacto organizacional:** Errores recurrentes, cuellos de botella, retrabajo y brechas entre sedes.

3. **Expectativas de solución (TO-BE):** Capacidades esperadas del ERP y métricas de éxito.

4. **Trazabilidad:** Vinculación directa de cada hallazgo con los requerimientos del sistema (`RF-*` / `RNF-*`) y los casos de uso (`UC-*`).

## 2. Fichas de Entrevista por Área

### ENT-01 — Dirección General

* **Participante:** Lic. Valeria Castellanos — Directora General

* **Sede:** Oficina Administrativa Central

* **Propósito:** Alinear los objetivos estratégicos del ERP con las necesidades de visibilidad ejecutiva, control financiero y escalabilidad del negocio.

**Situación actual y problemáticas detectadas (AS-IS)**

* La dirección recibe consolidados operativos cada quince días en archivos de Excel armados manualmente por cada sede.

* No existe una fotografía instantánea del inventario valorizado ni de las ventas acumuladas del día.

* El crecimiento de 5 a más de 80 empleados agravó la desconexión entre la oficina comercial, el almacén logístico y el área administrativa.

* *"Para cuando me entregan el cierre quincenal, los datos ya perdieron vigencia; termino tomando decisiones de compra y crédito por intuición."*

**Expectativas y criterios de éxito (TO-BE)**

* Contar con tableros ejecutivos en tiempo real que muestren ventas, margen operativo, rotación de inventario y rentabilidad por cliente.

* Garantizar que toda operación quede auditada de principio a fin y cumpla sin contratiempos con las obligaciones fiscales (SAT, IVA y retenciones).

* Disponer de una plataforma extensible que acompañe el crecimiento de la empresa sin quedar obsoleta a corto plazo.

**Trazabilidad derivada:** `RF-REP-01`, `RF-REP-02`, `RF-REP-03`, `RF-REP-04`, `RF-SEG-03`, `RNF-01`, `RNF-04`, `RNF-05` | **Casos de uso:** `UC-51`, `UC-52`, `UC-53`, `UC-54`.

### ENT-02 — Gerencia de Abastecimiento y Compras

* **Participante:** Ing. Rodrigo Méndez — Gerente de Abastecimiento y Compras

* **Sede:** Oficina Administrativa Central

* **Propósito:** Mapear el ciclo completo de requisición, selección de proveedores, emisión de órdenes y recepción de mercancía.

**Situación actual y problemáticas detectadas (AS-IS)**

* Las solicitudes de reposición llegan por correo electrónico o notas impresas, lo que provoca extravíos y compras urgentes de último minuto.

* La evaluación de proveedores se realiza buscando manualmente en carpetas y hojas de cálculo pasadas sin un histórico confiable de precios o tiempos de entrega.

* Las órdenes de compra se redactan en plantillas de Word y su seguimiento depende de llamadas telefónicas.

* *"A veces compramos de más por miedo a quedarnos sin existencias clave, y terminamos inmovilizando capital en mercancía lenta."*

**Expectativas y criterios de éxito (TO-BE)**

* Generación automática de requisiciones cuando el stock caiga por debajo del umbral mínimo configurado.

* Catálogo centralizado de proveedores con historial de precios, desempeño y control presupuestario previo a la aprobación.

* Validación formal al recibir mercancía (cantidad, calidad y precio pactado contra orden) e integración directa con cuentas por pagar.

**Trazabilidad derivada:** `RF-COM-01`..`RF-COM-06`, `RF-MAE-02`, `RF-INV-04`, `RF-CON-04` | **Casos de uso:** `UC-06`, `UC-10`..`UC-17`.

### ENT-03 — Coordinación de Almacén y Logística

* **Participante:** Téc. Héctor Morales — Coordinador de Almacén y Logística

* **Sede:** Almacén Logístico

* **Propósito:** Identificar fallos en el control físico de existencias, codificación de productos y despacho de pedidos.

**Situación actual y problemáticas detectadas (AS-IS)**

* El control de entradas y salidas se apoya en papeletas manuales; los conteos físicos son esporádicos y los ajustes suelen hacerse sin respaldo documental.

* Un mismo componente electrónico llega a tener distintos códigos internos según el proveedor que lo surte.

* No hay visibilidad de mercancía obsoleta ni alertas tempranas de desabasto.

* *"Cuando ventas nos pide confirmar si hay piezas disponibles, tenemos que ir al pasillo a contar porque el Excel casi nunca coincide con el anaquel."*

**Expectativas y criterios de éxito (TO-BE)**

* Asignación de un código único por producto (SKU) con categorización multinivel (línea, proveedor, margen).

* Registro en tiempo real de entradas, salidas, ajustes y conteos cíclicos mediante lectura de códigos de barras.

* Reportes automáticos de rotación de inventario y clasificación ABC para priorizar el resurtido.

**Trazabilidad derivada:** `RF-INV-01`..`RF-INV-06`, `RF-MAE-01`, `RF-MAE-05`, `RF-MAE-06` | **Casos de uso:** `UC-05`, `UC-08`, `UC-09`, `UC-18`..`UC-26`.

### ENT-04 — Gerencia Comercial y Ventas

* **Participante:** Lic. Sofía Navarro — Gerente Comercial

* **Sede:** Oficina Comercial

* **Propósito:** Analizar el proceso de cotización, levantamiento de pedidos, facturación y seguimiento de crédito a clientes.

**Situación actual y problemáticas detectadas (AS-IS)**

* Los pedidos se capturan manualmente tras recibir correos o llamadas telefónicas.

* El equipo comercial promete fechas de entrega sin certeza del inventario real ni de la línea de crédito disponible del cliente.

* La emisión de facturas se delega a un sistema contable independiente, generando demoras en la entrega documental.

* *"Perdemos ventas recurrentes porque los clientes nos piden cotizar y hacer sus pedidos en línea sin depender del horario de oficina."*

**Expectativas y criterios de éxito (TO-BE)**

* Portal web de autoservicio para que los clientes consulten disponibilidad, precios y levanten pedidos en línea.

* Cálculo automatizado de impuestos, descuentos y comisiones de vendedores, con generación de orden de venta al confirmar y de remisión y factura al despachar.

* Validación automática de crédito disponible e integración con transportistas para rastrear envíos desde la misma plataforma.

**Trazabilidad derivada:** `RF-VEN-01`..`RF-VEN-06`, `RF-MAE-03` | **Casos de uso:** `UC-07`, `UC-27`..`UC-35`.

### ENT-05 — Contraloría y Finanzas

* **Participante:** C.P. Ernesto Domínguez — Contralor General

* **Sede:** Oficina Administrativa Central

* **Propósito:** Definir los requerimientos de automatización contable, conciliación, presupuestos y cumplimiento fiscal.

**Situación actual y problemáticas detectadas (AS-IS)**

* El software contable heredado no se comunica con las áreas de compras, almacén ni ventas; toda la póliza se recaptura días después.

* Conciliar facturas contra movimientos de almacén y pagos consume varias jornadas al cierre de cada quincena.

* No existe un mecanismo preventivo que frene compras fuera del presupuesto asignado por departamento.

* *"En una auditoría nos cuesta muchísimo reconstruir qué orden de compra o remisión originó un asiento específico."*

**Expectativas y criterios de éxito (TO-BE)**

* Generación automática de asientos contables de partida doble por cada transacción operativa, con trazabilidad directa al documento fuente.

* Balance de prueba en tiempo real y emisión automática de Estados de Resultados, Balance General y Flujo de Caja.

* Reportes fiscales automáticos para cumplimiento ante el SAT (IVA y retenciones) y control presupuestario integrado.

**Trazabilidad derivada:** `RF-CON-01`..`RF-CON-06`, `RNF-03` | **Casos de uso:** `UC-36`..`UC-45`.

### ENT-06 — Coordinación de Talento Humano (RRHH)

* **Participante:** Psic. Camila Herrera — Coordinadora de Talento Humano

* **Sede:** Oficina Administrativa Central

* **Propósito:** Establecer el alcance del módulo simplificado de recursos humanos y su enlace con contabilidad.

**Situación actual y problemáticas detectadas (AS-IS)**

* Los expedientes del personal (contratos, puestos y salarios) se resguardan en archiveros físicos y carpetas locales dispersas.

* El control de asistencias e incidencias de vacaciones se lleva en hojas de cálculo independientes.

* La nómina se calcula manualmente y sus totales se envían por correo a contabilidad para su registro.

* *"Cada quincena cruzamos tres archivos distintos para calcular faltas y vacaciones; cualquier error de dedo impacta directo en el pago."*

**Expectativas y criterios de éxito (TO-BE)**

* Expediente digital único por colaborador con historial contractual, puesto y salario.

* Registro centralizado de asistencia y flujo digital para solicitar y aprobar vacaciones.

* Cálculo automático de nómina integrado directamente con los asientos contables y reportes de costo de personal por departamento.

**Trazabilidad derivada:** `RF-RHH-01`..`RF-RHH-04`, `RF-MAE-04` | **Casos de uso:** `UC-46`..`UC-50`.

### ENT-07 — Infraestructura y Soporte TI

* **Participante:** Ing. Fernando Ríos — Líder de Infraestructura y Soporte TI

* **Sede:** Oficina Administrativa Central (con soporte a las tres sedes)

* **Propósito:** Recabar restricciones no funcionales de seguridad, rendimiento, disponibilidad y arquitectura.

**Situación actual y problemáticas detectadas (AS-IS)**

* Las tres sedes operan con enlaces de red distintos y en el almacén logístico se presentan picos de latencia intermitente.

* No existe un control unificado de permisos: varios colaboradores comparten archivos en carpetas de red sin registro de quién modificó qué dato.

* El equipo de TI es reducido y no tiene capacidad para administrar granjas de servidores complejos en sitio.

* *"Necesitamos una arquitectura limpia, con autenticación segura, roles bien separados y tiempos de respuesta ágiles para que la gente no regrese al Excel."*

**Expectativas y criterios de éxito (TO-BE)**

* Control de acceso basado en roles (RBAC), autenticación robusta (JWT), cifrado en tránsito y en reposo, y bitácora completa de auditoría.

* Disponibilidad mínima del 99.5%, consultas operativas menores a 2 segundos, reportes en menos de 5 segundos y soporte para crecer hasta 200 usuarios concurrentes.

* Código modular, documentado y basado en separación de responsabilidades para facilitar mantenimiento futuro.

**Trazabilidad derivada:** `RF-SEG-01`..`RF-SEG-03`, `RNF-01`..`RNF-05` | **Casos de uso:** `UC-01`..`UC-04`.

### ENT-08 — Cliente Mayorista (Muestra Externa)

* **Participante:** Ing. Mariana Solís — Gerente de Compras en *ElectroRedes del Golfo S.A. de C.V.*

* **Sede:** Entrevista remota (Cliente recurrente)

* **Propósito:** Validar la experiencia esperada en el portal de autoservicio para clientes.

**Situación actual y problemáticas detectadas (AS-IS)**

* Para confirmar existencias y precios vigentes debe llamar o escribir al ejecutivo comercial y esperar horas por una respuesta.

* No conoce el estatus real de sus envíos ni el saldo exacto de su línea de crédito hasta que recibe una llamada de cobranza.

* *"Compramos componentes electrónicos cada semana; nos ahorraría muchísimo tiempo entrar a un portal, ver el stock real, repetir nuestro pedido y descargar la factura."*

**Expectativas y criterios de éxito (TO-BE)**

* Acceso web para consultar catálogo actualizado, precios personalizados y disponibilidad en tiempo real.

* Captura directa de pedidos en línea, consulta de historial de pagos/crédito y seguimiento de envíos con guía de transportista.

**Trazabilidad derivada:** `RF-VEN-01`, `RF-VEN-02`, `RF-VEN-05`, `RF-VEN-06` | **Casos de uso:** `UC-27`, `UC-29`, `UC-34`, `UC-35`.

## 3. Matriz Consolidada de Hallazgos y Trazabilidad

| ID Entrevista | Stakeholder              | Área / Sede                      | Dolor Principal (AS-IS)                                            | Módulos Impactados             | Prioridad |
| ------------- | ------------------------ | -------------------------------- | ------------------------------------------------------------------ | ------------------------------ | --------- |
| **ENT-01**    | Lic. Valeria Castellanos | Dirección General (Central)      | Falta de visibilidad en tiempo real y reportes quincenales tardíos | Reportería, Contabilidad       | Crítica   |
| **ENT-02**    | Ing. Rodrigo Méndez      | Compras (Central)                | Requisiciones en papel/correo y compras sin punto de reorden       | Compras, Maestra, Contabilidad | Crítica   |
| **ENT-03**    | Téc. Héctor Morales      | Almacén y Logística (Almacén)    | Papeletas manuales, códigos duplicados y desajustes de stock       | Inventario, Maestra            | Crítica   |
| **ENT-04**    | Lic. Sofía Navarro       | Ventas (Comercial)               | Ventas sin validación de stock/crédito y facturación aislada       | Ventas, Maestra                | Crítica   |
| **ENT-05**    | C.P. Ernesto Domínguez   | Contraloría (Central)            | Contabilidad desacoplada y conciliación manual quincenal           | Contabilidad, Presupuestos     | Alta      |
| **ENT-06**    | Psic. Camila Herrera     | Talento Humano (Central)         | Nómina manual en Excel y expedientes físicos dispersos             | Recursos Humanos, Contabilidad | Media     |
| **ENT-07**    | Ing. Fernando Ríos       | TI (Central / Multisite)         | Sin control de acceso unificado ni bitácora de auditoría           | Seguridad, Arquitectura        | Crítica   |
| **ENT-08**    | Ing. Mariana Solís       | Cliente Externo (*ElectroRedes*) | Dependencia telefónica para cotizar, pedir y rastrear envíos       | Ventas (Portal Clientes)       | Alta      |
