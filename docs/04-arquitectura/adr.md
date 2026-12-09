# Registro de Decisiones Arquitectónicas (ADR)

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Formato:** `Estado → Contexto → Decisión → Alternativas descartadas → Consecuencias (+ / −)`

Cada decisión queda versionada en Git (en la carpeta de documentación del repositorio) para justificar el diseño técnico y operativo ante la evaluación.

### ADR-001 — Backend en Java 17+ con Spring Boot 3, Spring Security y JPA
**Estado:** aceptada  
**Contexto:** El ERP requiere tipado fuerte para lógica financiera, manejo transaccional ACID entre múltiples módulos, control de acceso RBAC y generación de documentación OpenAPI a partir del código.  
**Decisión:** Utilizar **Java 17+ con Spring Boot 3** (Maven), Spring Web, Spring Security (JWT + BCrypt), Spring Data JPA / Hibernate (`ddl-auto: validate`), Flyway y SpringDoc OpenAPI (Swagger).  
**Alternativas descartadas:** Python/FastAPI y Node.js; se prioriza el ecosistema transaccional y de seguridad de Spring.  
**Consecuencias:**
- `(+)` Ecosistema empresarial maduro para `@Transactional`, validaciones (`jakarta.validation`) y cálculo monetario exacto con `BigDecimal`.
- `(+)` Contrato OpenAPI/Swagger generado directamente desde los controladores y DTOs.
- `(−)` Mayor consumo base de RAM en contenedor JVM frente a runtimes ligeros, sujeto a mediciones y dimensionamiento del contenedor.
- `(−)` Requiere disciplina de capas para no filtrar entidades JPA hacia los controladores.

### ADR-002 — Arquitectura en 5 Capas Unidireccional (Monolito Modular)
**Estado:** aceptada  
**Contexto:** TechSupply Solutions opera con ~80 colaboradores (meta de hasta 200 usuarios concurrentes) y procesos altamente acoplados en datos (una recepción afecta Compras, Inventario, CxP y Contabilidad en el mismo evento).  
**Decisión:** Organizar el sistema como un **monolito modular en 5 capas** (Presentación, Servicios REST, Lógica de Negocio, Acceso a Datos y Persistencia) con subpaquetes por dominio (`service/*`) y 7 componentes transversales en `core/`.  
**Alternativas descartadas:** Microservicios con bases de datos independientes y coordinación distribuida; se priorizan transacciones locales y menor complejidad operativa.  
**Consecuencias:**
- `(+)` Transacciones ACID locales simples sin complejidad de Sagas ni consistencia eventual contable.
- `(+)` Alta velocidad de desarrollo para el MVP manteniendo separación estricta de responsabilidades.
- `(−)` Todo el backend se despliega y escala como una sola unidad.
- **Regla:** Ninguna capa inferior puede depender de una superior; las fronteras transaccionales se establecen en `service/`, con operaciones JDBC secuenciales dentro de cada transacción de negocio.

### ADR-003 — Supabase exclusivamente como PostgreSQL 14+ Administrado (vía JDBC / HikariCP)
**Estado:** aceptada  
**Contexto:** Se necesita una base de datos PostgreSQL en la nube con opciones de respaldo según el plan contratado, sin administrar directamente servidores de BD, pero respetando la arquitectura en 5 capas.  
**Decisión:** Utilizar **Supabase Cloud únicamente como PostgreSQL administrado** conectado desde Spring Boot mediante JDBC/HikariCP con SSL y migraciones **Flyway**. El frontend React no consume PostgREST ni Supabase Auth directamente.  
**Alternativas descartadas:** Acceso directo desde React mediante PostgREST y Supabase Auth; se preserva la intermediación del backend.  
**Consecuencias:**
- `(+)` Menor carga de administración de infraestructura y alta portabilidad hacia instalaciones compatibles con PostgreSQL.
- `(+)` Reglas de negocio, RBAC y auditoría centralizados en la API Spring Boot.
- `(−)` Todo el tráfico pasa por el backend, lo que exige dimensionar bien el pool HikariCP.
- **Regla:** Las credenciales de BD (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`) viven en variables de entorno, nunca en el repositorio.
- `(−)` Los respaldos y la recuperación dependen del plan contratado; deben verificarse antes del despliegue.

### ADR-004 — Frontend SPA en React 18 + TypeScript consumiendo API REST directa
**Estado:** aceptada  
**Contexto:** El sistema atiende 3 sedes con flujos distintos (Almacén con lector HID de códigos de barras, Contabilidad con tablas densas) más un Portal Web externo para clientes B2B.  
**Decisión:** Construir una **SPA en React 18 + TypeScript** (Vite + Axios) desplegada en hosting estático (Vercel o Nginx) que consume directamente la API REST de Spring Boot con JWT.  
**Alternativas descartadas:** Renderizado de vistas en servidor con Thymeleaf/JSP; se prioriza la reutilización de componentes de interfaz.  
**Consecuencias:**
- `(+)` Experiencia ágil sin recargas de página y componentes UI reutilizables (`DataTable`, `NotificationBell`, `useCrudResource`).
- `(+)` El hosting estático absorbe el tráfico de archivos estáticos sin cargar el servidor JVM.
- `(−)` Requiere configurar CORS explícitamente y duplicar validaciones visuales en cliente sin confiar en ellas en servidor.

### ADR-005 — Autenticación JWT *Stateless* (15 min) con Verificación Activa en BD
**Estado:** aceptada  
**Contexto:** Se requiere escalabilidad horizontal sin sesiones en memoria (`RNF-04`) y cumplimiento estricto de RBAC (`RF-SEG-01/02`), evitando que un usuario desactivado siga operando.  
**Decisión:** Emitir tokens **JWT** con expiración corta (15 min, sin refresh token en alcance académico), firmados mediante el componente de emisión JWT integrado con Spring Security, validando en cada petición que el usuario siga activo y con permisos vigentes en PostgreSQL.  
**Alternativas descartadas:** Sesiones HTTP en memoria y JWT sin consulta de permisos vigentes.  
**Consecuencias:**
- `(+)` Backend *stateless* listo para múltiples réplicas y verificación de usuarios activos y permisos vigentes en cada petición.
- `(+)` El backend verifica propiedad de registros (`clienteId`, `sedeId`, `empleadoId`) desde servidor.
- `(−)` Una consulta de seguridad por petición. La implementación inicial no utiliza caché de permisos; cualquier optimización futura deberá respetar la política de revocación.

### ADR-006 — Bloqueo Pesimista Ordenado (`ORDER BY producto_id FOR UPDATE`) y Reserva vs. Despacho
**Estado:** aceptada  
**Contexto:** Portal Web y Oficina Comercial pueden solicitar el mismo SKU simultáneamente (`H-03`), y descontar inventario físico al confirmar la orden distorsiona los conteos físicos antes del despacho (`H-02`).  
**Decisión:** Separar la venta en dos transacciones: **T1 (Confirmación)** bloquea `stock_almacen` con `ORDER BY producto_id FOR UPDATE` y `cliente` para reservar `cantidad_reservada` y comprometer crédito; **T2 (Despacho)** descuenta `cantidad_fisica`, libera la reserva, emite factura/remisión y registra el asiento contable.  
**Alternativas descartadas:** Bloqueo optimista como estrategia principal y descuento físico al confirmar; se prioriza la revalidación bajo bloqueo y la reserva previa al despacho.  
**Consecuencias:**
- `(+)` Previene sobreventas mediante bloqueo y revalidación transaccional de existencias; reduce el riesgo de interbloqueos mediante un orden consistente de adquisición de bloqueos.
- `(+)` Permite cancelar órdenes no despachadas liberando reservas de inventario y crédito sin reversas de facturación.
- `(+)` Mantiene consistentes las existencias físicas, reservadas y disponibles al confirmar cada transacción.
- `(−)` Requiere manejar dos columnas de inventario (`cantidad_fisica`, `cantidad_reservada`) y dos de saldo en cliente (`saldo_actual`, `credito_comprometido`).
- `(−)` La contención puede generar esperas; se requieren reintentos transaccionales acotados ante interbloqueos.
- **Regla:** Bloquear únicamente las filas afectadas, revalidar stock y crédito dentro de T1 y bloquear la orden y sus reservas en T2. Mantener un orden consistente entre servicios.

### ADR-007 — Patrón Outbox (`TareaPersistente` + `ShedLock`) y JasperReports Post-Commit
**Estado:** aceptada  
**Contexto:** Enviar correos SMTP, consultar transportistas o generar PDFs con JasperReports dentro de una transacción `@Transactional` retiene bloqueos en PostgreSQL y provoca rollbacks si falla un servicio externo (`H-20`). Asimismo, `@Scheduled` en múltiples réplicas duplicaría tareas (`H-34`).  
**Decisión:** Persistir `TareaPersistente` dentro de la transacción de negocio y procesarla fuera de ella mediante un *worker* coordinado con **ShedLock** sobre PostgreSQL. Las consultas de reportería cierran `@Transactional(readOnly = true)` antes de invocar JasperReports.  
**Alternativas descartadas:** Envíos síncronos dentro de la transacción y `@Async` exclusivamente en memoria.  
**Consecuencias:**
- `(+)` Fallos de SMTP o API externa no revierten ventas ni recepciones, y se reintentan de forma acotada.
- `(+)` ShedLock coordina el planificador entre réplicas. El procesamiento al menos una vez requiere reclamación de tareas, claves de idempotencia y deduplicación; pueden ocurrir envíos repetidos.
- `(−)` Agrega las tablas `tarea_persistente` y `shedlock` al esquema de migración Flyway.
- **Regla:** Registrar tareas con clave única en la transacción de negocio, reclamarlas con vigencia limitada y ejecutar efectos externos después del commit. Materializar los DTO de reportería antes de cerrar la transacción de lectura.

### ADR-008 — Trazabilidad Contable Polimórfica (`DocumentoOrigen`), `NUMERIC` y Bitácora *Append-Only*
**Estado:** aceptada  
**Contexto:** Un asiento contable puede originarse en Compras, Inventario, Ventas o Nómina (`H-06`), requiere exactitud decimal y la bitácora debe conservar intentos fallidos de acceso (`LOGIN_FAIL` / `ACCESS_DENIED`).  
**Decisión:** Vincular `asiento_contable` a una entidad puente `documento_origen(tipo_documento, documento_id, folio)`, usar `NUMERIC(14,2)` en PostgreSQL, y registrar `bitacora_auditoria` (JSONB) dentro de la transacción principal para mutaciones de negocio, y mediante `REQUIRES_NEW` para eventos de seguridad rechazados. La persistencia de estos eventos depende de la disponibilidad de la BD.  
**Alternativas descartadas:** Múltiples FK opcionales, importes de punto flotante y bitácoras exclusivamente en archivos planos.  
**Consecuencias:**
- `(+)` Referencia contable común sin múltiples llaves foráneas opcionales y precisión decimal mediante `NUMERIC(14,2)` y `BigDecimal`, con reglas explícitas de escala y redondeo.
- `(+)` El rol de aplicación en PostgreSQL no tiene permisos `UPDATE`/`DELETE` sobre `bitacora_auditoria`.
- `(−)` La referencia polimórfica de `documento_origen` se valida desde la capa de servicio.
- `(−)` Excluir contraseñas, tokens y otros datos sensibles de la bitácora.

### ADR-009 — Reportería: Dashboards React y Reportería Formal con JasperReports para PDF/CSV
**Estado:** aceptada  
**Contexto:** `M8` requiere tableros ejecutivos con meta de respuesta de consultas (`< 2 s`) y documentos corporativos/fiscales formales (`< 5 s`) para OC, remisiones, facturas, estados financieros y reportes SAT.  
**Decisión:** Construir los dashboards interactivos directamente en **React** alimentados por endpoints agregados (`@Transactional(readOnly = true)`), y usar **JasperReports** (`.jrxml`) exclusivamente para exportación formal PDF y CSV.  
**Alternativas descartadas:** Una herramienta BI externa con acceso directo a la BD y generación manual de PDF.  
**Consecuencias:**
- `(+)` Respeta el control RBAC y alcance por sede/usuario en una sola API sin exponer credenciales de BD a herramientas BI externas.
- `(+)` Facilita la generación de reportes formales PDF sin mantener dos sistemas de autenticación distintos.
- `(−)` Requiere diseñar las plantillas `.jrxml` y los endpoints de KPI en el backend.
- **Regla:** Las metas de respuesta se verifican mediante pruebas; la frecuencia de actualización del dashboard es independiente del tiempo de respuesta. No se presupone actualización continua.

### ADR-010 — GitHub Flow + Conventional Commits
**Estado:** aceptada  
**Contexto:** Equipo pequeño con desarrollo incremental en sprints cortos según el calendario acordado por el equipo, donde se requiere mantener `main` estable y trazabilidad clara de cambios.  
**Decisión:** Usar **GitHub Flow**: rama `main` protegida, ramas cortas `feat/*`, `fix/*`, `docs/*`, `chore/*` integradas vía Pull Request, y mensajes siguiendo **Conventional Commits** (`feat(ventas): ...`, `fix(inventario): ...`).  
**Alternativas descartadas:** Git Flow con ramas permanentes; se priorizan ramas breves y revisión por PR.  
**Consecuencias:**
- `(+)` Historial limpio, legible y fácil de vincular a requerimientos e incidencias.
- `(+)` Reduce el riesgo de conflictos masivos y la sobrecarga de ramas permanentes como en Git Flow completo.
- `(−)` Exige mantener Pull Requests pequeños y revisados antes de hacer merge.
- **Regla:** Verificar la protección de `main` y ejecutar las comprobaciones aplicables antes del merge.

### ADR-011 — Documentación como Código (Markdown + PlantUML + OpenAPI)
**Estado:** aceptada  
**Contexto:** El proyecto exige mantener sincronizados SRS, SAD, vistas 4+1, diagramas UML, especificaciones de componentes y contratos REST conforme avanza la Fase 2 y 3.  
**Decisión:** Versionar toda la documentación en **Markdown** dentro de `docs/`, modelar todos los diagramas UML en **PlantUML** renderizable a PNG, y generar el contrato REST vivo con **SpringDoc OpenAPI**.  
**Alternativas descartadas:** Documentación exclusivamente en archivos binarios y contratos REST mantenidos manualmente.  
**Consecuencias:**
- `(+)` Documentación revisable en Pull Requests y libre de herramientas propietarias.
- `(+)` Diagramas reproducibles y contratos OpenAPI generados desde el código, cuya consistencia se verifica mediante revisiones y pruebas.
- `(−)` El equipo debe cuidar la sintaxis de PlantUML antes de hacer commit.
- **Regla:** Revisar la correspondencia entre fuentes PlantUML, imágenes generadas y contratos OpenAPI antes del merge.

### ADR-012 — Alcance Académico: SAT por Exportación Manual y RRHH Simplificado
**Estado:** aceptada  
**Contexto:** El timbrado CFDI en vivo con un PAC del SAT y la dispersión bancaria de nómina exceden el tiempo y credenciales de un proyecto académico.  
**Decisión:** Limitar el alcance fiscal (`RF-CON-06`) a facturas académicas en PDF sin validez fiscal y reportes consolidados IVA/ISR en PDF/CSV de apoyo para la preparación de obligaciones fiscales por el Contador, sin integración directa con PAC o SAT. RRHH comprende historial laboral, asistencia, vacaciones y cálculo de nómina en borrador; la confirmación autorizada genera la obligación y su póliza contable una sola vez. El pago es independiente y la dispersión bancaria queda fuera del alcance.  
**Alternativas descartadas:** Integración fiscal real con PAC/SAT y dispersión bancaria; se limita el alcance académico.  
**Consecuencias:**
- `(+)` Favorece la coherencia entre narrativa, diagramas y alcance implementable en Fase 2/3.
- `(−)` Queda documentado como extensión futura para un entorno productivo real.
