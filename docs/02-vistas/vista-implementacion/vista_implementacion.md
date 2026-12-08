# Vista de Implementación: Componentes Físicos y Módulos de Código

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)

**Documento:** Vista de Implementación (`vista_implementacion.md`)

## 1. Propósito de la Vista de Implementación

La **Vista de Implementación** (o Vista de Desarrollo) describe cómo se organiza el código fuente en módulos, paquetes físicos, librerías y artefactos ejecutables dentro del repositorio. Garantiza la **separación estricta de responsabilidades** entre las cinco capas definidas para el ERP usando **React 18 + TypeScript** en el frontend y **Java 17+ / Spring Boot 3** en el backend.

## 2. Diagrama de Componentes Físicos de Software (PlantUML)

Muestra los artefactos ejecutables, librerías clave (`Spring Web`, `Spring Security`, `JasperReports`, `Spring Data JPA`, `SpringDoc OpenAPI`), los **7 componentes reutilizables** de la capa de negocio y la ubicación correcta de las fronteras transaccionales (`@Transactional`) en la capa de servicios.

```plantuml
@startuml componentes-fisicos-software
left to right direction
skinparam shadowing false
skinparam roundcorner 8
skinparam componentStyle uml2

title Vista de Implementación - Componentes Físicos (React + Spring Boot)

package "frontend-erp (React 18 + TypeScript + Vite)" {
  component "Módulos UI\n(Compras, Inventario, Ventas, Contabilidad, RRHH, BI)" as UI_MOD
  component "Portal de Clientes Web" as UI_PORTAL
  component "Componentes UI Reutilizables\n(TablaPaginada, BuscadorSKU, Alertas)" as UI_SHARED
  component "Cliente HTTP (Axios) + AuthGuard JWT" as UI_HTTP
}

package "backend-erp (Java 17+ / Spring Boot 3 - Maven)" {
  package "Capa Servicios (controller/ & security/)" {
    component "REST Controllers + SpringDoc OpenAPI" as API_CTRL
    component "Spring Security + Filtro JWT / RBAC" as API_SEC
  }

  package "Capa Lógica de Negocio (service/ & core/)" {
    component "Servicios de Dominio (8 Módulos ERP)\n+ Fronteras @Transactional" as BIZ_SVC
    component "Core Reutilizable (7 Componentes)\n(Auth, Búsqueda/Paginación, Reportes, Auditoría,\nNotificaciones, Validación, CRUD Genérico)" as BIZ_CORE
    component "Worker de tareas persistentes + Scheduler / ShedLock" as JOBS
    component "Motor de Reportes PDF\n(JasperReports)" as BIZ_PDF
  }

  package "Capa Acceso a Datos - DAL (repository/)" {
    component "Repositorios Spring Data JPA\n+ Consultas / Bloqueos (FOR UPDATE)" as DAL_REPO
  }

  package "Capa Persistencia (entity/ & migration/)" {
    component "Entidades JPA / Hibernate (3FN)\n(ddl-auto: validate)" as ORM_ENT
    component "Migraciones SQL (Flyway)" as FLYWAY
  }
}

database "Supabase Cloud\n(PostgreSQL 14+ 3FN)" as PG
cloud "API Externa\nTransportista" as EXT_TRA

UI_MOD --> UI_SHARED
UI_PORTAL --> UI_SHARED
UI_MOD --> UI_HTTP
UI_PORTAL --> UI_HTTP

UI_HTTP ..> API_CTRL : HTTPS / JSON (REST + JWT)
API_SEC --> API_CTRL : filtra peticiones autorizadas
API_CTRL --> BIZ_SVC
BIZ_SVC --> BIZ_CORE
BIZ_SVC --> BIZ_PDF
BIZ_SVC --> DAL_REPO
DAL_REPO --> ORM_ENT
DAL_REPO ..> PG : Hibernate / JDBC / HikariCP (TLS)
FLYWAY ..> PG : DDL / Seed (V1, V2)
BIZ_SVC --> JOBS : registra tareas en transacción
JOBS --> DAL_REPO
JOBS ..> EXT_TRA : cliente HTTP (fuera de transacción)
@enduml
```

## 3. Diagrama de Módulos de Código y Regla de Dependencias (PlantUML)

Ilustra la regla de dependencia unidireccional entre los paquetes físicos de React y Java/Spring Boot: ninguna capa inferior conoce a una superior.

```plantuml
@startuml 02-modulos-codigo-por-capas
skinparam shadowing false
skinparam roundcorner 8
skinparam packageStyle folder

title Vista de Implementación - Módulos de Código por Capas

package "frontend/src" {
  package "pages/" as FE_PAGES {}
  package "components/" as FE_COMP {}
  package "api/" as FE_API {}
  package "context/ & hooks/" as FE_CTX {}
}

package "backend/src/main/java/com/techsupply/erp" {
  package "controller/" as BE_CTRL {}
  package "security/" as BE_SEC {}
  package "dto/" as BE_DTO {}
  package "service/ (8 módulos + @Transactional)" as BE_SVC {}
  package "core/ (7 Componentes Reutilizables)" as BE_CORE {}
  package "repository/ (DAL)" as BE_REPO {}
  package "entity/ (JPA 3FN)" as BE_ENT {}
}

FE_PAGES ..> FE_COMP
FE_PAGES ..> FE_API
FE_PAGES ..> FE_CTX
FE_API ..> BE_CTRL : Contrato OpenAPI (Swagger)

BE_CTRL ..> BE_DTO
BE_CTRL ..> BE_SVC
BE_SEC ..> BE_SVC : autenticación
BE_SVC ..> BE_REPO
BE_SVC ..> BE_CORE
BE_SVC ..> BE_DTO
BE_REPO ..> BE_ENT
@enduml
```

## 4. Organización Física del Repositorio (Monorepo)

```text
techsupply-erp/
├── .gitignore                            # Excluye .env, target/, node_modules/
├── .env.example                          # Plantilla de variables (DB_URL, DB_USERNAME, DB_PASSWORD, JWT_SECRET)
├── docker-compose.yml
├── README.md
├── docs/
│   ├── entrevistas.md
│   ├── procesos.md
│   ├── srs.md
│   ├── casos_de_uso.md
│   ├── vista_logica.md
│   ├── vista_procesos.md
│   ├── vista_implementacion.md
│   └── vista_despliegue.md
├── backend/
│   ├── Dockerfile
│   ├── pom.xml                           # Dependencias Maven (Spring Boot, JPA, JWT, JasperReports, Flyway, Swagger)
│   └── src/
│       ├── test/                         # Pruebas unitarias e integración PostgreSQL
│       └── main/
│           ├── java/com/techsupply/erp/
│           │   ├── ErpApplication.java   # Clase principal Spring Boot
│           │   ├── config/               # CORS, OpenAPI/Swagger, CacheConfig, ShedLockConfig
│           │   ├── security/             # JwtFilter, JwtProvider, SecurityConfig (RBAC)
│           │   ├── controller/           # Capa Servicios API REST (/api/v1/*)
│           │   ├── dto/                  # Contratos Request/Response (Records / DTOs)
│           │   ├── service/              # Capa Lógica de Negocio (@Transactional) por módulo:
│           │   │   ├── seguridad/
│           │   │   ├── maestra/
│           │   │   ├── compras/
│           │   │   ├── inventario/
│           │   │   ├── ventas/
│           │   │   ├── contabilidad/
│           │   │   ├── rrhh/
│           │   │   └── reportes/
│           │   ├── core/                 # 7 Componentes Reutilizables:
│           │   │   ├── AutenticacionComponent.java
│           │   │   ├── BuscadorPaginacionComponent.java
│           │   │   ├── ReportesJasperComponent.java
│           │   │   ├── AuditoriaComponent.java
│           │   │   ├── NotificacionesComponent.java
│           │   │   ├── ValidacionComponent.java
│           │   │   └── CrudGenericoService.java
│           │   ├── jobs/                 # Scheduler, worker, reintentos y recuperación
│           │   ├── repository/           # Capa Acceso a Datos (Interfaces JpaRepository)
│           │   └── entity/               # Capa Persistencia (Entidades @Entity 3FN)
│           └── resources/
│               ├── application.yml       # Usa ${DB_URL}, ${JWT_SECRET} y spring.jpa.hibernate.ddl-auto: validate
│               ├── db/migration/         # Scripts Flyway (V1__schema.sql, V2__seed_data.sql)
│               └── reports/              # Plantillas .jrxml de JasperReports (OC, Facturas, Estados)
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
    ├── tests/                            # Pruebas UI y contratos
    └── src/
        ├── api/                          # Cliente Axios + tipos TypeScript desde OpenAPI
        ├── context/                      # AuthContext (JWT y permisos en sesión)
        ├── components/                   # TablaPaginada, BuscadorSKU, Sidebar, TarjetasKPI
        └── pages/                        # Vistas por módulo y Portal de Clientes
```

## 5. Mapeo de Artefactos Técnicos a Requerimientos

| Capa Arquitectónica | Módulos / Artefactos Clave | Tecnología | Requerimiento Cubierto |
| ----- | ----- | ----- | ----- |
| **Presentación** | `frontend/src/pages/*`, `components/*` | React 18, TypeScript, Vite | `RF-REP-01`, `RF-VEN-01` |
| **Servicios (API REST)** | `controller/*`, `security/*`, `dto/*` | Spring Boot 3, Spring Security (JWT), SpringDoc OpenAPI | `RF-SEG-01`, `RF-SEG-02`, `RNF-05` |
| **Lógica de Negocio** | `service/*` (`@Transactional`), `core/*` (7 componentes), `reports/*.jrxml` | Java 17+, Spring Tx, JasperReports | `RF-COM-*`, `RF-INV-*`, `RF-VEN-*`, `RF-CON-*`, `RF-RHH-*` |
| **Acceso a Datos (DAL)** | `repository/*` | Spring Data JPA, HikariCP | `RNF-02`, `RNF-04` |
| **Persistencia** | `entity/*`, `db/migration/*` | Hibernate ORM (`ddl-auto: validate`), Flyway, Supabase (PostgreSQL 14+) | `RF-SEG-03`, `RNF-03`, `RNF-05` |

## 6. Contratos técnicos y verificación

Los siete componentes reutilizables son autenticación/RBAC (adaptador en security), búsqueda/paginación, reportes, auditoría, notificaciones, validación y CRUD genérico. El CRUD se limita a catálogos autorizados; nunca evita reglas de negocio ni auditoría. Los servicios coordinan transacciones; repositorios y auditoría participan en ellas. Evitar autoinvocación de métodos transaccionales y ejecución asíncrona dentro de la transacción.

Dependencias previstas adicionales: Actuator, Bean Validation, ShedLock con proveedor JDBC, cliente HTTP y herramientas de pruebas JUnit/Spring Boot Test. Flyway crea restricciones de dominio, tabla de locks, registros de idempotencia y tareas persistentes. Las tareas se ejecutan fuera de la transacción de negocio y se recuperan tras reinicio. No se requiere broker externo.

Configuración: DB_URL, DB_USERNAME, DB_PASSWORD y JWT_SECRET por entorno; secretos fuera de Git y frontend; ddl-auto=validate; CORS restringido a orígenes autorizados. HikariCP se dimensiona según el límite total de conexiones.

Pruebas previstas: dos pedidos concurrentes por el mismo stock/crédito, recepción repetida, rollback de asiento, cancelación repetida, ajuste con stock cambiado, autorización por propiedad, recuperación de tareas y nómina duplicada. Medir cobertura unitaria objetivo ≥70% y ejecutar pruebas de integración sobre PostgreSQL. El árbol es propuesto, no evidencia de código implementado.
