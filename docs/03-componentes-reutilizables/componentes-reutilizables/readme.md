# Componentes Reutilizables — TechSupply Solutions ERP

Documentación técnica de los componentes transversales de **TechSupply Solutions**, diseñados durante la **Fase 2** para estandarizar operaciones comunes, evitar duplicación de código y garantizar consistencia arquitectónica en los 8 módulos del dominio.

## Catálogo de Componentes

| ID | Componente | Responsabilidad Principal | Módulos Consumidores |
| :--- | :--- | :--- | :--- | :--- |
| **C-01** | **Autenticación y Control de Acceso** | Inicio de sesión (`BCrypt`), tokens JWT *stateless* (15 min) y autorización RBAC / propiedad en servidor. | Todos los módulos del ERP y Portal de Clientes |
| **C-02** | **Búsqueda Avanzada** | Filtrado dinámico con whitelist, alcance de servidor (`authorizedScope`), paginación y ordenamiento. | Todos los módulos del ERP |
| **C-03** | **Reportería y Exportación** | Generación de reportes parametrizables y exportación formal en PDF (**JasperReports**) y CSV. | Compras, Inventario, Ventas, Contabilidad, RRHH, Reportería BI |
| **C-04** | **Auditoría y Trazabilidad** | Registro inmutable *append-only* en JSONB (`valorAnterior` vs. `valorNuevo`), usuario, fecha e IP (`REQUIRES_NEW` para seguridad). | Seguridad, Maestra, Compras, Inventario, Ventas, Contabilidad, RRHH |
| **C-05** | **Notificaciones y Alertas** | Envío multicanal (In-App, Email SMTP, SMS stub) mediante patrón Outbox (`TareaPersistente` + `ShedLock`). | Compras, Inventario, Ventas, RRHH |
| **C-06** | **Validación Centralizada** | Reglas de negocio transversales: stock disponible, crédito, presupuesto, partida doble y formato de errores. | Seguridad, Maestra, Compras, Inventario, Ventas, Contabilidad, RRHH |
| **C-07** | **Operaciones CRUD Base**  | Abstracción genérica para catálogos base (alta, consulta, edición y baja lógica) integrada con validación y auditoría. | Seguridad, Maestra, Contabilidad, RRHH (catálogos autorizados) |

## Principios de Diseño

- **Desacoplamiento por Contratos:** Cada componente expone puertos/interfaces claras (`AuthPort`, `SearchService`, `ReportGeneratorPort`, `AuditLoggerPort`, `NotificationPort`, `BusinessValidator`, `CrudGenericoService`) para que los módulos dependan de abstracciones.
- **Composición Transversal:** Las escrituras pasan de forma coordinada por **Validación (C-06)** → **Servicio / CRUD (C-07)** → **Auditoría (C-04)** dentro de `@Transactional`, y las alertas se encolan vía **Outbox (C-05)** para ejecutarse post-commit.
- **Consistencia de Contratos:** Paginación (`PageResponse<D>`), filtrado y respuestas de error (`ApiErrorResponse`) siguen un formato único en toda la plataforma.

## Estructura de Referencia

```text
docs/
├── README.md
├── componentes-reutilizables.md
├── sad.md
└── razones-decisiones.md

backend/src/main/java/com/techsupply/erp/core/
├── auth/
├── search/
├── reports/
├── audit/
├── notifications/
├── validation/
└── crud/
```