### C-03 · Componente de Reportería

#### Propósito
Centralizar la generación de documentos formales en **PDF** (vía **JasperReports**) y exportación tabular en **CSV** a partir de plantillas `.jrxml` parametrizables.

#### Responsabilidades
- Cargar y cachear plantillas compiladas (`.jasper`) desde `resources/reports/`.
- Inyectar parámetros de filtro (`fechaInicio`, `fechaFin`, `sedeId`, `departamentoId`, `usuarioSolicitante`) y colecciones de datos (`JRBeanCollectionDataSource`).
- Exportar `byte[]` con *Content-Type* y *Content-Disposition*; medir la meta de `< 5 s` (`RNF-02`) para reportes bajo carga definida, incluyendo espera hasta disponibilidad cuando sean asíncronos.

**Fuera de alcance:** Cálculos transaccionales de negocio, mutaciones de estado en base de datos, almacenamiento en la nube de archivos temporales no requeridos.

#### Contrato Backend (Java 17+ / Spring Boot 3)

```java
package com.techsupply.erp.core.reports;

public enum ReportFormat { PDF, CSV }

public record ReportRequest(
    String templateName, // ej. "factura_academica", "estados_financieros", "reporte_sat"
    ReportFormat format,
    Map<String, Object> parameters,
    Collection<?> dataSource
) {}

public record GeneratedReport(
    String filename,
    String contentType,
    byte[] content
) {}

public interface ReportGeneratorPort {
    GeneratedReport generate(ReportRequest request);
}
```

#### Contrato Frontend (React 18 + TypeScript)

```typescript
export interface ExportReportOptions {
  endpoint: string;
  filename: string;
  format: 'PDF' | 'CSV';
  params?: Record<string, string | number>;
}

export interface UseReportDownloadResult {
  downloadReport: (opts: ExportReportOptions) => Promise<void>;
  isExporting: boolean;
}
export declare function useReportDownload(): UseReportDownloadResult;
```

#### Endpoints de la API

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/v1/reportes/compras/{ocId}/pdf` | Orden de compra foliada en PDF. |
| `GET` | `/api/v1/reportes/ventas/{facturaId}/pdf` | Factura académica en PDF (sin validez fiscal). |
| `GET` | `/api/v1/reportes/ventas/remisiones/{remisionId}/pdf` | Remisión en PDF. |
| `GET` | `/api/v1/reportes/financieros/pdf` | Balance General / Estado de Resultados. |
| `GET` | `/api/v1/reportes/fiscal-sat/export` | Reporte fiscal IVA/Retenciones (PDF o CSV). |
| `GET` | `/api/v1/reportes/parametrizable` | Reporte configurable por módulo y rango de fechas. |

#### Reglas, Pruebas y Trazabilidad
- **Reglas:** Autorizar la solicitud y materializar DTO/dataset en `@Transactional(readOnly = true)`; cerrar la transacción antes de compilar, llenar o exportar con JasperReports. Para documentos de despacho, registrar `TareaPersistente` en la transacción de negocio y generar el PDF después del commit, desde datos históricos persistidos. Plantillas, rutas de descarga y parámetros permitidos se seleccionan en servidor; no aceptar rutas arbitrarias. Limitar tamaño de dataset, proteger CSV contra fórmulas y verificar propiedad del documento. Si un PDF está pendiente, devolver 202 con estado consultable mediante la misma ruta de descarga; el cliente reintenta de forma acotada y no interpreta el 202 como un archivo. No prometer disponibilidad inmediata. Los reportes fiscales son insumos de apoyo, no CFDI ni declaraciones válidas.
- **Pruebas:** Unitarias (compilación de cada `.jrxml`, manejo de dataset vacío), Integración (respuesta HTTP `application/pdf` válida y `< 5 s`).
- **Trazabilidad:** `RF-COM-04`, `RF-VEN-04`, `RF-INV-06`, `RF-CON-05`, `RF-CON-06`, `RF-RHH-04`, `RF-REP-02..04`, `RNF-02`, `UC-13`, `UC-25`, `UC-26`, `UC-32`, `UC-41`, `UC-45`, `UC-50`, `UC-52..54`.
