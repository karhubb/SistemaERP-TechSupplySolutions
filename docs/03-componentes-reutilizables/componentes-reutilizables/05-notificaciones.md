### C-05 · Componente de Notificaciones

#### Propósito
Emitir alertas operativas multicanal (**In-App**, **Email** y **SMS** desacoplado) sin impactar el tiempo de respuesta ni la atomicidad de las transacciones de negocio.

#### Responsabilidades
- Recibir eventos de dominio emitidos por Compras, Inventario, Ventas y RRHH.
- Persistir alertas **In-App** en tabla `notificacion` para consulta en la interfaz web.
- Enviar correos vía SMTP (`JavaMailSender`) y mensajes SMS mediante un puerto desacoplado (`SmsGatewayPort`, simulado/stub en alcance académico).
- Registrar `TareaPersistente` dentro de la transacción de negocio, una por destinatario/canal/evento con clave única. Un worker coordinado mediante ShedLock reclama tareas con lease en una transacción corta, realiza el envío fuera de ella y registra resultado en otra transacción. Reintentos acotados con espera creciente y estado de fallo consultable; recuperar leases vencidos. Entrega al menos una vez: deduplicar In-App y usar claves de idempotencia del proveedor cuando existan; SMTP no garantiza exactamente una entrega. `AFTER_COMMIT` puede despertar al worker, pero no sustituye la persistencia. Para alertas de operaciones rechazadas, registrar una tarea independiente después del rollback cuando corresponda.

**Fuera de alcance:** Campañas masivas de marketing, chat en tiempo real entre usuarios, reintentos infinitos bloqueantes.

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.notifications;

public enum NotificationChannel { IN_APP, EMAIL, SMS }
public enum NotificationSeverity { INFO, WARNING, CRITICAL }

public record NotificationCommand(
    String claveEvento,
    UUID destinatarioUsuarioId,
    String emailDestino,
    String telefonoDestino,
    String titulo,
    String mensaje,
    NotificationSeverity severidad,
    String referenciaUrl,
    Set<NotificationChannel> channels
) {}

public interface NotificationPort {
    void enqueue(NotificationCommand command); // participa en la transacción de negocio
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface AppNotification {
  id: string;
  titulo: string;
  mensaje: string;
  severidad: 'INFO' | 'WARNING' | 'CRITICAL';
  referenciaUrl?: string;
  leida: boolean;
  fechaCreacion: string;
}

export interface UseNotificationsResult {
  notifications: AppNotification[];
  unreadCount: number;
  markAsRead: (id: string) => Promise<void>;
  markAllAsRead: () => Promise<void>;
}
```

#### Endpoints de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/v1/notificaciones/mias` | Lista las notificaciones In-App del usuario autenticado. |
| `PATCH` | `/api/v1/notificaciones/{id}/leer` | Marca una notificación como leída. |
| `PATCH` | `/api/v1/notificaciones/leer-todas` | Marca todas como leídas. |

Los endpoints de lectura y marcado verifican propiedad por usuario autenticado; los destinatarios se resuelven en servidor, las referencias son rutas internas permitidas y no se incluyen datos sensibles innecesarios.

#### Contextos de Reutilización, Pruebas y Trazabilidad
- **Contextos:** Alertas de stock bajo/obsoleto (`UC-24`), requisición automática generada (`UC-11`), discrepancias en recepción (`UC-15`), bloqueo por crédito (`UC-31`), cambio de estatus de envío (`UC-35`) y aprobación de vacaciones (`UC-48`).
- **Pruebas:** Unitarias (selección de estrategia por canal), Integración (si falla el servidor SMTP, la orden de compra/venta principal **no** hace rollback y se registra el fallo persistente y se programa un reintento; probar reinicio tras commit, lease vencido, rollback sin tarea y deduplicación).
- **Trazabilidad:** `RF-INV-04`, `RF-COM-02`, `RF-COM-05`, `RF-VEN-05`, `RF-VEN-06`, `RF-RHH-03`, `RNF-02`.
