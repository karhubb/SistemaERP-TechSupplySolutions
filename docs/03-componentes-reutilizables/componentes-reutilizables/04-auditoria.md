### C-04 · Componente de Auditoría

#### Propósito
Registrar de forma inmutable (*append-only*) quién, cuándo, desde dónde y qué valores cambiaron en operaciones críticas del ERP, garantizando trazabilidad operativa y fiscal.

#### Responsabilidades
- Persistir cambios de negocio en `bitacora_auditoria` dentro de la misma transacción de la operación auditada. Registrar LOGIN_FAIL y accesos denegados mediante servicio separado con `REQUIRES_NEW`, incluso si la operación se revierte. Los eventos de sistema admiten actor e IP nulos, con origen SYSTEM explícito.
- Serializar automáticamente `valorAnterior` y `valorNuevo` en formato **JSONB**.
- Capturar `usuarioId` e `ipOrigen` desde el contexto de la petición HTTP.
- Exponer consulta filtrable por entidad, rango de fechas y usuario (`UC-04`).

**Fuera de alcance:** Modificar o eliminar registros históricos de la bitácora, revertir automáticamente cambios de negocio (rollback manual).

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.audit;

public enum AuditAction {
    CREATE, UPDATE, DELETE, LOGIN_OK, LOGIN_FAIL, ACCESS_DENIED, AJUSTE_STOCK, CAMBIO_ESTADO
}

public interface AuditLoggerPort {
    void log(
        String entidad,
        UUID entidadId,
        AuditAction accion,
        Object valorAnterior,
        Object valorNuevo
    );
    void logSecurityEvent(AuditAction accion, String referenciaSegura);
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface AuditLogEntry {
  id: string;
  entidad: string;
  entidadId: string | null;
  accion: string;
  usuarioNombre: string | null;
  ipOrigen: string | null;
  fechaHora: string;
  valorAnterior: Record<string, unknown> | null;
  valorNuevo: Record<string, unknown> | null;
}
```

#### Endpoints de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/v1/auditoria` | Lista paginada y filtrable (solo rol `ADMIN` o consulta autorizada). |
| `GET` | `/api/v1/auditoria/{entidad}/{entidadId}` | Historial de cambios de un registro específico. |

#### Seguridad, Pruebas y Trazabilidad
- **Seguridad:** El repositorio de auditoría expone solo inserción y lectura autorizada. El rol de ejecución de PostgreSQL no es propietario de la tabla ni tiene UPDATE, DELETE o TRUNCATE; las migraciones usan otro rol. Aplicar lista permitida de atributos auditables, excluir contraseñas, hashes, tokens y datos personales innecesarios. La IP solo se obtiene de proxies confiables. La protección append-only se limita al rol de aplicación, no a administradores de BD.
- **Pruebas:** Unitarias (exclusión de campos sensibles al serializar JSON), Integración (si la operación principal hace `ROLLBACK`, la bitácora también se revierte; si hace `COMMIT`, queda persistida; comprobar además que LOGIN_FAIL y ACCESS_DENIED sobreviven al rollback mediante un servicio separado invocado por proxy).
- **Trazabilidad:** `RF-SEG-03`, `RF-INV-03`, `RF-CON-05`, `RNF-03`, `UC-04`, `UC-21`, `UC-44`.

