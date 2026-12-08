# Vista de Despliegue: Servidores, Infraestructura y Red

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)

**Documento:** Vista de Despliegue (`vista_despliegue.md`)

## 1. Propósito de la Vista de Despliegue

La **Vista de Despliegue** define la topología física y en la nube donde se ejecuta el Sistema ERP, detallando cómo se conectan las **tres sedes** de TechSupply Solutions (Oficina Administrativa Central, Almacén Logístico y Oficina Comercial) y los clientes externos hacia el servidor de estáticos, el servidor de aplicaciones y la base de datos administrada (**Supabase / PostgreSQL**), alineándose con los objetivos de disponibilidad, rendimiento, seguridad y escalabilidad.

## 2. Diagrama de Despliegue (PlantUML)

Refleja el flujo real de una aplicación SPA: los navegadores descargan los estáticos desde la CDN (`ART_FE`) y luego invocan directamente a la API REST (`ART_BE`) mediante HTTPS y JWT. Asimismo, refleja que el cumplimiento ante el SAT se realiza mediante exportación de archivos descargados por el Contador, sin integración directa vía API.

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

## 3. Especificación de Nodos y Protocolos

| Nodo / Entorno | Componente Desplegado | Protocolo de Comunicación | Responsabilidad Principal |
| ----- | ----- | ----- | ----- |
| **Estaciones de Sedes y Clientes** | React 18 SPA ejecutándose en navegador moderno | HTTPS (TLS 1.2+; preferir 1.3) | Renderizado de interfaz, portal de clientes, captura HID de código de barras y consumo directo de la API REST con JWT. |
| **CDN / Servidor Web** | `techsupply-frontend` (archivos estáticos) | HTTPS / Puerto 443 | Entrega inicial y caché de los archivos compilados de la SPA hacia las 3 sedes y clientes externos. |
| **Contenedor Backend (JVM)** | `techsupply-erp.jar` (Spring Boot 3) | HTTPS REST (JSON + JWT) | Autenticación, reglas de negocio, generación PDF (JasperReports), tareas `@Scheduled` con bloqueo distribuido (`ShedLock`) y Swagger. |
| **Supabase Cloud** | PostgreSQL 14+ Administrado | JDBC TLS con verificación de certificado (conexión directa o pooler de sesión compatible) | Persistencia relacional normalizada (3FN), transacciones ACID, bloqueo `FOR UPDATE` y respaldos automáticos. |

## 4. Cumplimiento de Requerimientos No Funcionales (RNF)

| Requerimiento | Objetivo | Cómo lo aborda el Despliegue |
| ----- | ----- | ----- |
| **RNF-01 (Disponibilidad)** | Meta arquitectónica: 99.5% uptime (máx. 1 h mantenimiento/mes) | Diseño en contenedores con *health checks* (`/actuator/health`) y reinicio automático sobre BD administrada en Supabase; el cumplimiento efectivo del SLA en producción dependerá del plan de hosting, réplicas y monitoreo contratados. |
| **RNF-02 (Rendimiento)** | Consultas < 2 s, reportes < 5 s | Pool de conexiones **HikariCP**, índices en tablas críticas (`sku`, `movimientos`), caché de catálogos y payloads JSON ligeros para el almacén. |
| **RNF-03 (Seguridad)** | Cifrado en tránsito y reposo + auditoría | TLS verificado en HTTPS y JDBC; cifrado en reposo sujeto a verificación del proveedor y plan, JWT con expiración y bitácora inmutable. |
| **RNF-04 (Escalabilidad)** | Soportar hasta 200 usuarios simultáneos | API REST *stateless* (JWT) que permite escalar réplicas del contenedor Spring Boot sin sesiones en memoria, combinada con **ShedLock** sobre PostgreSQL para coordinar tareas `@Scheduled` reduciendo ejecuciones simultáneas; idempotencia en BD. |
| **RNF-05 (Mantenibilidad)** | Infraestructura reproducible | Empaquetado en `Docker` (`docker-compose.yml`), migraciones automáticas con **Flyway** (`ddl-auto: validate`) y variables de entorno externalizadas. |

## 5. Condiciones de operación y aceptación

- Topología inicial: una instancia backend y BD administrada; réplicas y balanceador son opciones de evolución, no infraestructura contratada. El frontend se sirve desde Vercel o Nginx, alternativa pendiente de elección.
- Usar conexión directa o pooler de sesión compatible con JPA/Flyway; validar conectividad, certificados y límites. Dimensionar suma de pools de todas las réplicas y reservar conexiones para administración/migraciones.
- Las tareas pendientes e idempotencia residen en PostgreSQL; el worker recupera trabajos tras reinicios. ShedLock coordina tareas periódicas, no sustituye restricciones ni revalidación transaccional.
- Monitorear disponibilidad, latencia, errores, conexiones y antigüedad de trabajos pendientes; health checks sin exponer información sensible. Definir RPO/RTO y probar restauración antes de producción.
- RNF-01: medir uptime mensual incluyendo mantenimiento; 99.5% equivale a 3 h 36 min de indisponibilidad máxima en 30 días, con mantenimiento máximo de 1 h. RNF-02/04: probar 200 usuarios concurrentes con mezcla y volumen representativos desde las sedes; medir consultas <2 s y reportes <5 s. RNF-03: verificar TLS, cifrado en reposo, RBAC y auditoría. No se afirma cumplimiento sin resultados.
- No existe integración directa SAT ni timbrado fiscal en el alcance académico. Los PDF/CSV son reportes de apoyo, no comprobantes de presentación fiscal.
