### C-07 · Componente CRUD

#### Propósito
Acelerar el desarrollo de catálogos y entidades administrativas eliminando código repetitivo, integrando de forma automática búsqueda paginada (`C-02`), validaciones (`C-06`), auditoría (`C-04`) y desactivación lógica.

#### Responsabilidades
- Proveer operaciones estándar: listar paginado, consultar por ID, crear, actualizar y desactivar (`activo = false`).
- Exponer *hooks* (`beforeCreate`, `beforeUpdate`, `afterSave`) para reglas particulares de cada catálogo (ej. validar SKU único).
- Mapear entidades JPA hacia DTOs sin exponer entidades directamente en los controladores.

**Fuera de alcance:** Flujos transaccionales complejos multi-entidad (como recepción de compras, despacho de ventas, conteos cíclicos o cálculo de nómina).

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.crud;

public interface SoftDeletable {
    void setActivo(boolean activo);
    boolean isActivo();
}

public abstract class CrudGenericoService<E extends SoftDeletable, ID, ReqDTO, ResDTO> {
    public abstract PageResponse<ResDTO> findAll(Specification<E> spec, Pageable pageable);
    public abstract ResDTO findById(ID id);
    public abstract ResDTO create(ReqDTO dto);
    public abstract ResDTO update(ID id, ReqDTO dto);
    public abstract void deactivate(ID id);

    protected void beforeCreate(ReqDTO dto, E entity) {}
    protected void beforeUpdate(ID id, ReqDTO dto, E entity) {}
    protected void beforeDeactivate(ID id, E entity) {}
    protected void afterSave(E entity) {}
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface UseCrudResourceResult<T, Req> {
  pageData: PageResponse<T> | null;
  loading: boolean;
  error: string | null;
  fetchAll: (params?: Record<string, unknown>) => Promise<void>;
  createOne: (payload: Req) => Promise<T>;
  updateOne: (id: string, payload: Req) => Promise<T>;
  deactivateOne: (id: string) => Promise<void>;
}

export declare function useCrudResource<T, Req>(basePath: string): UseCrudResourceResult<T, Req>;
```

#### Endpoints de la API
Aplicado en catálogos base (`/api/v1/productos`, `/categorias`, `/proveedores`, `/clientes`, `/sedes`, `/departamentos`, `/almacenes`, `/rutas`, `/roles`, `/cuentas-contables`, `/empleados`):
- `GET /api/v1/<recurso>` (paginado + filtros)
- `GET /api/v1/<recurso>/{id}`
- `POST /api/v1/<recurso>`
- `PUT /api/v1/<recurso>/{id}`
- `DELETE /api/v1/<recurso>/{id}` (borrado lógico `activo = false`)

Los métodos abstractos representan el contrato; las implementaciones concretas de escritura usan `@Transactional` en servicios Spring invocados mediante proxy. Aplicar C-01 por recurso y registro, C-02 con alcance obligatorio, DTO de campos permitidos, C-06 y C-04 en la misma transacción. Bloquear o versionar registros ante modificaciones concurrentes y validar referencias antes de desactivar. Roles, cuentas contables, empleados y clientes requieren servicios especializados que pueden reutilizar utilidades del CRUD, pero no exponer cambios arbitrarios de permisos, saldos, crédito comprometido, historial laboral o cuentas con movimientos. No aplicar CRUD a órdenes, movimientos, asientos ni nóminas. Los hooks no ejecutan efectos externos dentro de la transacción.

#### Pruebas y Trazabilidad
- **Pruebas:** Unitarias (hooks `beforeCreate`/`beforeUpdate`, borrado lógico en lugar de físico), Integración (ciclo completo `POST -> GET -> PUT -> DELETE lógico` con registro automático en `C-04 · Auditoría`).
- **Trazabilidad:** `RF-SEG-02`, `RF-MAE-01..06`, `RF-CON-01`, `RF-RHH-01`, `RNF-05`, `UC-02`, `UC-03`, `UC-05`..`UC-09`, `UC-36`, `UC-46`.
