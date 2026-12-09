### C-02 · Componente de Búsqueda Avanzada

#### Propósito
Unificar el filtrado dinámico, búsqueda por texto, ordenamiento multicampo y paginación sobre **Spring Data JPA** y **React** para garantizar consultas rápidas (`< 2 s`, `RNF-02`) sin duplicar SQL ni lógica de tablas. El tiempo indicado es una meta verificable, no una garantía del componente.

#### Responsabilidades
- Traducir parámetros de query (`q`, filtros por campo/rango, `page`, `size`, `sort`) en `Specification<T>` y `Pageable`.
- Aplicar límites máximos de tamaño de página (ej. `maxSize = 100`) para proteger la memoria y PostgreSQL.
- Cada recurso define una lista permitida de campos, operadores, tipos y ordenamientos; rechazar campos sensibles, filtros inválidos y tamaños fuera de rango. Usar parámetros JPA, limitar longitud de texto y número de filtros, y escapar comodines cuando se busquen literalmente.
- Combinar obligatoriamente los filtros de propiedad/sede del servidor con AND; nunca aceptar que el cliente los sustituya. Páginas desde cero, máximo 100 registros y orden estable con ID como desempate.
- Devolver un contrato paginado único (`PageResponse<D>`) hacia el frontend.

**Fuera de alcance:** Consultas analíticas agregadas complejas (corresponden a `M8 · Reportería BI`), lógica de negocio específica de cada entidad.

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.search;

public enum FilterOp { EQ, LIKE, GTE, LTE, IN, BETWEEN }

public record FilterCriterion(String field, FilterOp op, Object value) {}

public record PageResponse<D>(
    List<D> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    List<String> sort
) {}

public interface SearchService<E, D> {
    PageResponse<D> search(
        String queryText,
        List<FilterCriterion> filters,
        Pageable pageable,
        Specification<E> authorizedScope, // construido exclusivamente en servidor
        Function<E, D> mapper
    );
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface PageResponse<T> {
  content: T[];
  page: number;
  size: number;
  totalElements: number;
  totalPages: number;
  sort: string[];
}

export interface DataTableProps<T> {
  columns: ColumnDef<T>[];
  data: PageResponse<T>;
  loading: boolean;
  onSearchChange: (q: string) => void; // debounce 300ms
  onPageChange: (page: number, size: number) => void;
  onSortChange: (sort: { field: string; dir: 'asc' | 'desc' }[]) => void;
}
```

#### Endpoints de la API
Patrón transversal aplicado en listados (`GET /api/v1/productos`, `/proveedores`, `/clientes`, `/ordenes-compra`, `/ordenes-venta`, `/movimientos`, `/asientos`, `/auditoria`):
`GET /api/v1/<recurso>?q=<texto>&estado=<valor>&desde=2026-01-01&page=0&size=20&sort=fecha,desc`

#### Contextos de Reutilización, Pruebas y Trazabilidad
- **Contextos:** Catálogos maestros, búsqueda de SKU en almacén y portal, historial de órdenes/facturas, consulta de bitácora y libro mayor.
- **Pruebas:** Unitarias (`GenericSpecificationBuilder` con operadores `LIKE`/`BETWEEN`), Integración (paginación y ordenamiento sobre PostgreSQL real), Rendimiento (`< 2 s` con índices).
- **Trazabilidad:** `RF-MAE-01..03`, `RF-INV-01`, `RF-CON-03`, `RF-REP-02`, `RNF-02`, `UC-04`, `UC-18`, `UC-34`, `UC-39`, `UC-52`.
