# Fase 2: Especificación de Componentes Reutilizables

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 2 — Identificación y Diseño de Componentes Reutilizables (Semana 4)

**Documento:** Catálogo y Contratos Técnicos de Componentes (`componentes_reutilizables.md`)

**Stack:** Java 17+ / Spring Boot 3 (`com.techsupply.erp`) + React 18 / TypeScript + PostgreSQL 14+ (Supabase Cloud)

## 1. Propósito y Matriz General de Reutilización

Este documento define el diseño técnico detallado de los **7 componentes transversales (`C-01` a `C-07`)** que consumen los 8 módulos funcionales del ERP. Cada componente incluye responsabilidades, límites explícitos, contratos tipados en **Java 17+** y **TypeScript**, endpoints REST, lineamientos de seguridad/transaccionalidad, estrategia de pruebas y trazabilidad.

Los fragmentos Java y TypeScript son contratos de diseño: cada tipo público Java se ubicará en su propio archivo con los imports correspondientes; las declaraciones TypeScript describen interfaces, no implementaciones ejecutables.

### 1.1 Diagrama de Dependencias Transversales (PlantUML)

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam roundcorner 8
skinparam componentStyle uml2

title Fase 2 - Arquitectura de los 7 Componentes Reutilizables

package "Módulos de Dominio (service/)" {
  [M1 Seguridad] as M1
  [M2 Maestra] as M2
  [M3 Compras] as M3
  [M4 Inventario] as M4
  [M5 Ventas & Portal] as M5
  [M6 Contabilidad] as M6
  [M7 RRHH] as M7
  [M8 Reportería BI] as M8
}

package "Core Reutilizable (security/ & core/)" {
  component "C-01 · Autenticación\n(JWT, BCrypt, RBAC)" as C01
  component "C-02 · Búsqueda Avanzada\n(Specification, Pageable)" as C02
  component "C-03 · Reportería\n(JasperReports PDF / CSV)" as C03
  component "C-04 · Auditoría\n(Bitácora Inmutable JSONB)" as C04
  component "C-05 · Notificaciones\n(Outbox: In-App, Email, SMS stub)" as C05
  component "C-06 · Validación\n(Reglas Centralizadas)" as C06
  component "C-07 · CRUD Genérico\n(Servicios y utilidades CRUD)" as C07
}

M1 --> C01
M1 --> C04
M2 --> C07
M2 --> C02
M3 --> C02
M3 --> C03
M3 --> C04
M3 --> C05
M3 --> C06
M4 --> C02
M4 --> C03
M4 --> C04
M4 --> C05
M4 --> C06
M5 --> C02
M5 --> C03
M5 --> C04
M5 --> C05
M5 --> C06
M6 --> C07
M6 --> C02
M6 --> C03
M6 --> C04
M6 --> C06
M7 --> C07
M7 --> C04
M7 --> C03
M7 --> C05
M7 --> C06
M8 --> C02
M8 --> C03

M1 --> C02
M1 --> C06
M1 --> C07
M2 --> C04
M2 --> C06
M7 --> C02

C07 ..> C02 : búsqueda autorizada
C07 ..> C06 : valida antes de guardar
C07 ..> C04 : registra cambios
C01 ..> C04 : registra eventos de seguridad
note right of C01
  Spring Security protege las peticiones
  de los ocho módulos.
end note
@enduml
```

### 1.2 Matriz de Consumo por Módulo

La matriz incluye consumo directo e indirecto; C-01 protege transversalmente las peticiones de todos los módulos. C-07 se limita a catálogos autorizados, incluso en Seguridad, Contabilidad y RRHH.

| Componente | M1 Seg | M2 Mae | M3 Com | M4 Inv | M5 Ven | M6 Con | M7 RRHH | M8 BI |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **C-01 · Autenticación** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **C-02 · Búsqueda Avanzada** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **C-03 · Reportería** | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **C-04 · Auditoría** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **C-05 · Notificaciones** | — | — | ✅ | ✅ | ✅ | — | ✅ | — |
| **C-06 · Validación** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **C-07 · CRUD Genérico** | ✅ | ✅ | — | — | — | ✅ | ✅ | — |

## 2. Especificación por Componente

Cada archivo individual es la fuente de referencia de su componente. Los criterios transversales de la sección 3 aplican a los siete.

- [C-01 · Componente de Autenticación](componentes-reutilizables/01-autenticacion.md)
- [C-02 · Componente de Búsqueda Avanzada](componentes-reutilizables/02-busqueda-avanzada.md)
- [C-03 · Componente de Reportería](componentes-reutilizables/03-reporteria.md)
- [C-04 · Componente de Auditoría](componentes-reutilizables/04-auditoria.md)
- [C-05 · Componente de Notificaciones](componentes-reutilizables/05-notificaciones.md)
- [C-06 · Componente de Validación](componentes-reutilizables/06-validacion.md)
- [C-07 · Componente CRUD](componentes-reutilizables/07-crud.md)

## 3. Criterios de aceptación transversales

- Meta académica de cobertura unitaria: al menos 70 %, medida con JaCoCo para Java; reportar cobertura frontend por separado. La cobertura no sustituye pruebas de integración.
- Probar PostgreSQL real (por ejemplo Testcontainers), concurrencia, rollback, restricciones únicas, autorización por propiedad, errores HTTP y recuperación de tareas.
- Medir RNF-02 y RNF-04 con dataset y carga documentados, hasta 200 usuarios concurrentes; no declarar cumplimiento antes de ejecutar pruebas.
- Conservar los identificadores RF/UC originales como referencias de diseño; verificar su correspondencia semántica con el SRS y los casos de uso finales antes de cerrar la trazabilidad.
- Decisiones de diseño documentadas en el SAD y ADR: JWT sin refresh, expiración de 15 minutos configurable, reintentos persistentes acotados y CRUD especializado para recursos sensibles. No se introducen módulos funcionales nuevos.
