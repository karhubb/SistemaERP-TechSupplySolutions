### C-06 · Componente de Validación

#### Propósito
Centralizar reglas de integridad estructural y reglas de negocio transversales para que tanto el Portal Web como las pantallas internas apliquen criterios idénticos y devuelvan mensajes de error consistentes.

#### Responsabilidades
- Validar formatos de entrada (`RFC`, `SKU`, `email`, montos `>= 0`, fechas coherentes).
- Proveer validadores de dominio reutilizables:
  - Disponibilidad real de stock (`cantidadFisica - cantidadReservada >= solicitada`).
  - Límite de crédito (`limiteCredito - (saldoActual + creditoComprometido) >= monto`).
  - Techo presupuestal por departamento/periodo.
  - Cuadre contable de partida doble (`sum(debe) == sum(haber)` y `periodo.estado == ABIERTO`).
- Estandarizar respuestas de error HTTP (`400`, `409 Conflict`, `422 Unprocessable Entity`) mediante `@RestControllerAdvice`.

**Fuera de alcance:** Autenticación/RBAC (`C-01`), persistencia directa sin pasar por servicios de dominio.

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.validation;

public record FieldViolation(String field, String message) {}

public record ApiErrorResponse(
    Instant timestamp,
    int status,
    String code,       // ej. "STOCK_INSUFICIENTE", "CREDITO_EXCEDIDO", "PARTIDA_DESCUADRADA"
    String message,
    List<FieldViolation> errors
) {}

public interface BusinessValidator {
    void validateRfcFormat(String rfc);
    void validateStockAvailable(int fisica, int reservada, int requested, String sku);
    void validateCreditLimit(BigDecimal limite, BigDecimal saldo, BigDecimal comprometido, BigDecimal nuevoMonto);
    void validateDoubleEntryBalance(BigDecimal totalDebe, BigDecimal totalHaber);
    void validatePositiveAmount(BigDecimal amount, String fieldName);
    void validateNonNegativeAmount(BigDecimal amount, String fieldName);
    void validatePositiveQuantity(int quantity);
    void validateBudgetAvailable(BigDecimal asignado, BigDecimal comprometido, BigDecimal ejercido, BigDecimal solicitado);
    void validateAccountingPeriodOpen(boolean abierto);
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface ApiErrorResponse {
  timestamp: string;
  status: number;
  code: string;
  message: string;
  errors: { field: string; message: string }[];
}

export const isValidRfc = (rfc: string): boolean =>
  /^[A-ZÑ&]{3,4}\d{6}[A-Z0-9]{3}$/i.test(rfc.trim());

export declare function extractApiErrorMessage(err: unknown): string;
```

La validación RFC comprueba formato, no existencia fiscal. Bean Validation y validación de DTO preceden a la transacción; stock, crédito, presupuesto y periodo se revalidan dentro de ella tras bloquear los registros correspondientes. Presupuesto disponible = asignado − comprometido − ejercido, sin doble conteo. Usar BigDecimal.compareTo, escala y redondeo definidos por dominio; cantidades solicitadas estrictamente positivas, montos no negativos cuando proceda. Los validadores no adquieren bloqueos ni persisten datos.

#### Pruebas y Trazabilidad
- **Pruebas:** Unitarias (RFC válidos/inválidos, partida doble descuadrada por 0.01, crédito en el límite exacto, stock disponible vs. comprometido), Contrato (formato único de `ApiErrorResponse` en `400`/`409`/`422`).
- **Trazabilidad:** `RF-MAE-01..03`, `RF-COM-03`, `RF-COM-05`, `RF-INV-01`, `RF-VEN-05`, `RF-CON-01`, `RF-CON-04`, `UC-12`, `UC-15`, `UC-29`, `UC-31`, `UC-38`, `UC-43`.

