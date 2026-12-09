### C-01 · Componente de Autenticación

#### Propósito
Centralizar identidad, emisión/validación de sesiones **JWT *stateless*** y control de acceso basado en roles (**RBAC**) y propiedad de registros. Ningún módulo implementa su propia lógica de login o verificación de contraseñas.

#### Responsabilidades
- Autenticar credenciales con hash seguro (`BCrypt`).
- Emitir y validar tokens **JWT** (firma, expiración, `userId`, `roles`, `permisos`, `clienteId`/`empleadoId`/`sedeId` cuando corresponda).
- Exponer el usuario autenticado actual a cualquier servicio de dominio.
- Aplicar autorización RBAC (`@PreAuthorize` / `AuthPort`) y devolver `401`/`403` estandarizado.
- Registrar accesos exitosos y fallidos en `C-04 · Auditoría`.

**Fuera de alcance:** Recuperación de contraseña por SMS/OAuth externo, reglas de negocio propias de cada módulo, almacenamiento de contraseñas en texto plano.

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.auth;

public enum Action { READ, CREATE, UPDATE, DELETE, APPROVE, EXPORT }

public record AuthenticatedUser(
    UUID id,
    String username,
    String email,
    UUID empleadoId,
    UUID clienteId,
    UUID sedeId,
    Set<String> roles,
    Set<String> permissions // ej. "compras:approve", "inventario:update"
) {}

public interface AuthPort {
    AuthenticatedUser currentUser();
    void requireRole(String role);
    void requirePermission(String resource, Action action);
    boolean can(String resource, Action action);
    void requireClienteAccess(UUID clienteId);
    void requireEmpleadoAccess(UUID empleadoId);
    void requireSedeAccess(UUID sedeId);
}
```

- `JwtAuthenticationFilter` valida `Authorization: Bearer <jwt>` en cada petición y carga `AuthenticatedUser` en el `SecurityContextHolder`.
- `requirePermission(...)` lanza `ForbiddenException("SIN_PERMISO")` mapeado a `403 Forbidden`.

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface SessionUser {
  id: string;
  username: string;
  email: string;
  clienteId?: string | null;
  empleadoId?: string | null;
  sedeId?: string | null;
  roles: string[];
  permissions: string[];
}

export interface AuthContextValue {
  user: SessionUser | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (username: string, password: string) => Promise<void>;
  logout: () => void;
  hasRole: (role: string) => boolean;
  hasPermission: (resource: string, action: string) => boolean;
}
```

- Un interceptor de **Axios** adjunta `Authorization: Bearer <jwt>` y redirige al login ante `401 Unauthorized`.
- `<ProtectedRoute requiredPermission="..." />` controla únicamente la navegación visual; el backend autoriza cada operación.
- Alcance académico: JWT de acceso con expiración configurable (propuesta: 15 minutos), sin refresh token. Logout elimina el token local en memoria; no revoca por sí solo un token emitido. En cada petición se verifica usuario activo y permisos vigentes en BD; los claims no sustituyen esa comprobación. Validar firma, algoritmo permitido, emisor, audiencia y expiración. 401 para autenticación ausente o inválida; 403 para identidad válida sin autorización. Los permisos de sede y propiedad se verifican según el recurso, sin confiar en identificadores del body. No registrar tokens ni credenciales.

#### Endpoints de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/v1/auth/login` | Valida credenciales y retorna `accessToken` + perfil. |
| `GET` | `/api/v1/auth/me` | Devuelve el `SessionUser` actual con roles y permisos. |

#### Modelo de Roles de TechSupply Solutions

| Rol | Alcance |
| :--- | :--- |
| `ADMIN` | Configuración total, usuarios, roles, bitácora y catálogos base. |
| `GERENCIA` | Lectura de dashboards ejecutivos, análisis ABC, rentabilidad y presupuestos. |
| `COMPRAS` | Proveedores, requisiciones, órdenes de compra y devoluciones. |
| `ALMACEN` | Recepciones, entradas/salidas, conteos cíclicos, ajustes y rutas. |
| `VENDEDOR` | Cotizaciones, órdenes de venta, clientes asignados y seguimiento. |
| `CONTADOR` | Plan de cuentas, pólizas, CxC/CxP, conciliación, presupuestos y SAT. |
| `RRHH` | Expedientes, asistencia, vacaciones, nómina y costos por departamento. |
| `CLIENTE` | Portal Web: catálogo, stock disponible, sus propios pedidos y guías. |

#### Seguridad, Pruebas y Trazabilidad
- **Seguridad:** El backend nunca confía en roles enviados en el body; valida la firma del JWT y verifica `clienteId` en servidor para aislar datos del Portal Web (`RF-SEG-02`).
- **Pruebas:** Unitarias (verificación `BCrypt`, matriz RBAC), Integración (token válido, expirado, firma alterada, `403`), Contrato (envelope de error `401`/`403`).
- **Trazabilidad:** `RF-SEG-01`, `RF-SEG-02`, `RF-SEG-03`, `RNF-03`, `UC-01`..`UC-04`.

