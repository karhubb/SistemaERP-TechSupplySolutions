# Vista de Implementación: Componentes Físicos y Módulos de Código

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)

**Documento:** Vista de Implementación (`vista-implementacion.md`)

## 1. Propósito de la Vista de Implementación

La **Vista de Implementación** (o Vista de Desarrollo) describe cómo se organiza el código fuente en módulos, paquetes físicos, librerías y artefactos ejecutables dentro del repositorio. Garantiza la **separación estricta de responsabilidades** entre las cinco capas definidas para el ERP usando **React 18 + TypeScript** en el frontend y **Java + Spring Boot** en el backend.

## 2. Diagrama de Componentes Físicos de Software (PlantUML)

Muestra los artefactos ejecutables, librerías clave (`Spring Web`, `Spring Security`, `JasperReports`, `Spring Data JPA`, `SpringDoc OpenAPI`) y las interfaces entre el cliente web, el servidor JVM y la base de datos.

```
@startuml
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
    component "Servicios de Dominio\n(8 Módulos ERP)" as BIZ_SVC
    component "Core Reutilizable\n(Paginación, Búsqueda, Auditoría)" as BIZ_CORE
    component "Motor de Reportes PDF\n(JasperReports)" as BIZ_PDF
  }

  package "Capa Acceso a Datos - DAL (repository/)" {
    component "Repositorios Spring Data JPA" as DAL_REPO
    component "Gestor Transaccional (@Transactional) + Caché" as DAL_TX
  }

  package "Capa Persistencia (entity/ & migration/)" {
    component "Entidades JPA / Hibernate (3FN)" as ORM_ENT
    component "Migraciones SQL (Flyway)" as FLYWAY
  }
}

database "Supabase Cloud\n(PostgreSQL 14+ 3FN)" as PG
cloud "API Externa\nTransportista" as EXT_TRA

UI_MOD --> UI_SHARED
UI_PORTAL --> UI_SHARED
UI_MOD --> UI_HTTP
UI_PORTAL --> UI_HTTP

UI_HTTP ..> API_CTRL : HTTPS / JSON (REST)
API_CTRL --> API_SEC
API_CTRL --> BIZ_SVC
BIZ_SVC --> BIZ_CORE
BIZ_SVC --> BIZ_PDF
BIZ_SVC --> DAL_REPO
DAL_REPO --> DAL_TX
DAL_TX --> ORM_ENT
ORM_ENT ..> PG : JDBC / HikariCP
FLYWAY ..> PG : DDL / Seed
BIZ_SVC ..> EXT_TRA : RestTemplate / WebClient
@enduml

```

## 3. Diagrama de Módulos de Código y Regla de Dependencias (PlantUML)

Ilustra la regla de dependencia unidireccional entre los paquetes físicos de React y Java/Spring Boot: ninguna capa inferior conoce a una superior.

```
@startuml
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
  package "service/" as BE_SVC {}
  package "core/ (Reutilizables & Jasper)" as BE_CORE {}
  package "repository/ (DAL)" as BE_REPO {}
  package "entity/ (JPA 3FN)" as BE_ENT {}
}

FE_PAGES ..> FE_COMP
FE_PAGES ..> FE_API
FE_PAGES ..> FE_CTX
FE_API ..> BE_CTRL : Contrato OpenAPI (Swagger)

BE_CTRL ..> BE_DTO
BE_CTRL ..> BE_SVC
BE_CTRL ..> BE_SEC
BE_SVC ..> BE_REPO
BE_SVC ..> BE_CORE
BE_SVC ..> BE_DTO
BE_REPO ..> BE_ENT
@enduml

```

## 4. Organización Física del Repositorio (Monorepo)

```
techsupply-erp/
├── docker-compose.yml
├── README.md
├── docs/
│   ├── entrevistas.md
│   ├── procesos.md
│   ├── srs.md
│   ├── casos-de-uso.md
│   ├── vista-logica.md
│   ├── vista-procesos.md
│   ├── vista-implementacion.md
│   └── vista-despliegue.md
├── backend/
│   ├── Dockerfile
│   ├── pom.xml                           # Dependencias Maven (Spring Boot, JPA, JWT, JasperReports, Swagger)
│   └── src/
│       └── main/
│           ├── java/com/techsupply/erp/
│           │   ├── ErpApplication.java   # Clase principal Spring Boot
│           │   ├── config/               # CORS, OpenAPI/Swagger, CacheConfig
│           │   ├── security/             # JwtFilter, JwtProvider, SecurityConfig (RBAC)
│           │   ├── controller/           # Capa Servicios API REST (/api/v1/*)
│           │   ├── dto/                  # Contratos Request/Response (Records / DTOs)
│           │   ├── service/              # Capa Lógica de Negocio (8 módulos)
│           │   ├── core/                 # Componentes reutilizables (Paginación, Auditoría, JasperService)
│           │   ├── repository/           # Capa Acceso a Datos (Interfaces JpaRepository)
│           │   └── entity/               # Capa Persistencia (Entidades @Entity 3FN)
│           └── resources/
│               ├── application.yml       # Conexión JDBC a Supabase, puertos, JWT secret
│               ├── db/migration/         # Scripts Flyway (V1__schema.sql, V2__seed_data.sql)
│               └── reports/              # Plantillas .jrxml de JasperReports (OC, Facturas, Estados)
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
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
| **Lógica de Negocio** | `service/*`, `core/*`, `reports/*.jrxml` | Java 17+, JasperReports | `RF-COM-*`, `RF-INV-*`, `RF-VEN-*`, `RF-CON-*`, `RF-RHH-*` | 
| **Acceso a Datos (DAL)** | `repository/*` | Spring Data JPA (`@Transactional`), HikariCP | `RNF-02`, `RNF-04` | 
| **Persistencia** | `entity/*`, `db/migration/*` | Hibernate ORM, Flyway, Supabase (PostgreSQL 14+) | `RF-SEG-03`, `RNF-03`, `RNF-05` | 
