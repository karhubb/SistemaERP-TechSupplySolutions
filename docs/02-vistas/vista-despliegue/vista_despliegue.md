# Vista de Despliegue: Servidores, Infraestructura y Red

**Proyecto:** Sistema ERP Integral — TechSupply Solutions  
**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)  
**Documento:** Vista de Despliegue (`vista-despliegue.md`)  

---

## 1. Propósito de la Vista de Despliegue

La **Vista de Despliegue** define la topología física y en la nube donde se ejecuta el Sistema ERP, detallando cómo se conectan las **tres sedes** de TechSupply Solutions (Oficina Administrativa Central, Almacén Logístico y Oficina Comercial) y los clientes externos hacia los servidores de aplicación y la base de datos administrada (**Supabase / PostgreSQL**), cumpliendo los requerimientos no funcionales de disponibilidad, rendimiento, seguridad y escalabilidad.

---

## 2. Diagrama de Despliegue (PlantUML)

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam roundcorner 8

title Vista de Despliegue - Infraestructura Cloud y Sedes TechSupply Solutions

node "Oficina Administrativa Central" as SEDE_CENTRAL {
  artifact "Navegador Web (Admin, Compras, Contabilidad, RRHH)" as BR_CENTRAL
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

node "Servidor Web / CDN (Vercel o Nginx)" as WEB_SRV {
  artifact "techsupply-frontend (React 18 SPA)" as ART_FE
}

node "Servidor de Aplicaciones (Docker / Cloud PaaS)" as APP_SRV {
  node "JVM 17+ (Contenedor Spring Boot 3)" as JVM {
    artifact "techsupply-erp.jar (API REST, JWT, JasperReports, Swagger)" as ART_BE
  }
}

node "Supabase Cloud (PostgreSQL Administrado)" as SUPA {
  database "PostgreSQL 14+ (Esquema 3FN)" as PG_DB
  artifact "Respaldos Automáticos Diarios" as PG_BAK
}

cloud "API Externa Transportista" as EXT_TRA
cloud "Autoridad Fiscal (SAT)" as EXT_SAT

HW_BAR --> BR_ALM : Entrada USB / Bluetooth

BR_CENTRAL --> ART_FE : HTTPS (TLS 1.3)
BR_ALM --> ART_FE : HTTPS (TLS 1.3)
BR_COM --> ART_FE : HTTPS (TLS 1.3)
BR_CLI --> ART_FE : HTTPS (TLS 1.3)

ART_FE --> ART_BE : API REST / JSON sobre HTTPS (JWT)
ART_BE --> PG_DB : JDBC / HikariCP (SSL/TLS)
PG_DB ..> PG_BAK : Snapshot programado
ART_BE --> EXT_TRA : HTTPS REST (Consulta de guías)
ART_BE ..> EXT_SAT : Exportación de reportes fiscales
@enduml
```

---

## 3. Especificación de Nodos y Protocolos

| Nodo / Entorno | Componente Desplegado | Protocolo de Comunicación | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Estaciones de Sedes y Clientes** | React 18 SPA en navegador moderno | HTTPS (TLS 1.3) | Renderizado de interfaz, portal de clientes y captura de código de barras (HID). |
| **CDN / Servidor Web** | `techsupply-frontend` (archivos estáticos) | HTTPS / Puerto 443 | Distribución rápida de la aplicación React hacia las 3 sedes y clientes externos. |
| **Contenedor Backend (JVM)** | `techsupply-erp.jar` (Spring Boot 3) | HTTPS REST (JSON + JWT) | Autenticación, reglas de negocio, generación PDF (JasperReports) y Swagger. |
| **Supabase Cloud** | PostgreSQL 14+ Administrado | JDBC con SSL (Puerto 5432 / Pooler 6543) | Persistencia relacional normalizada (3FN), transacciones ACID y respaldos automáticos. |

---

## 4. Cumplimiento de Requerimientos No Funcionales (RNF)

| Requerimiento | Objetivo | Cómo lo resuelve el Despliegue |
| :--- | :--- | :--- |
| **RNF-01 (Disponibilidad)** | 99.5% uptime (máx. 1 h mantenimiento/mes) | Despliegue en contenedores con reinicio automático y base de datos administrada en Supabase con alta disponibilidad. |
| **RNF-02 (Rendimiento)** | Consultas < 2 s, reportes < 5 s | Pool de conexiones **HikariCP**, índices en tablas críticas (`sku`, `movimientos`), caché de catálogos y payloads JSON ligeros para el almacén. |
| **RNF-03 (Seguridad)** | Cifrado en tránsito y reposo + auditoría | Tráfico cifrado con **TLS 1.3** (HTTPS y JDBC SSL), cifrado en disco (**AES-256**) en Supabase, JWT con expiración y bitácora inmutable. |
| **RNF-04 (Escalabilidad)** | Soportar hasta 200 usuarios simultáneos | Arquitectura stateless (JWT) que permite escalar réplicas del contenedor Spring Boot sin sesiones en memoria. |
| **RNF-05 (Mantenibilidad)** | Infraestructura reproducible | Empaquetado en `Docker` (`docker-compose.yml`), migraciones automáticas con **Flyway** y cero administración manual de servidor de BD. |
