# Vista Lógica: Diagramas de Clases por Módulo y Dominio Global

**Proyecto:** Sistema ERP Integral — TechSupply Solutions

**Fase:** Fase 1 — Análisis y Diseño Arquitectónico (Modelo 4+1)

**Documento:** Vista Lógica (`vista_logica.md`)

## 1. Enfoque de Modelado

En la **Vista Lógica** del modelo 4+1, el punto de partida más práctico es el **Diagrama de Clases del Dominio**, ya que define las entidades, atributos, métodos y cardinalidades que posteriormente se traducen directamente a tablas en PostgreSQL y modelos/servicios en el backend.

Para mantener la legibilidad en **PlantText**, este documento divide la vista en:

1. **8 Diagramas de Clases por Módulo** (con detalle completo de atributos y métodos).

2. **1 Diagrama Global de Paquetes y Clases Núcleo** que muestra la integración transversal entre todos los módulos del ERP.

## 2. Diagramas de Clases por Módulo (PlantUML)

### 2.1 Módulo 1: Seguridad y Control de Acceso

```plantuml
@startuml seguridad-y-control-de-acceso
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 1: Seguridad y Control de Acceso

class Usuario {
  +id: UUID
  +username: String
  +email: String
  +passwordHash: String
  +activo: Boolean
  +ultimoAcceso: DateTime
  +autenticar(password: String): TokenJWT
  +cambiarPassword(nuevo: String): void
}

class Rol {
  +id: UUID
  +nombre: String
  +descripcion: String
  +asignarPermiso(permiso: Permiso): void
}

class Permiso {
  +id: UUID
  +modulo: String
  +accion: String
  +recurso: String
}

class BitacoraAuditoria {
  +id: UUID
  +entidad: String
  +entidadId: UUID
  +accion: String
  +valorAnterior: JSON
  +valorNuevo: JSON
  +fechaHora: DateTime
  +ipOrigen: String
  +registrarCambio(): void
}

class Empleado <<Referencia M7>> {
  +id: UUID
  +numeroEmpleado: String
  +nombreCompleto: String
  +sedeId: UUID
  +departamentoId: UUID
}

class Cliente <<Referencia M2>> {
  +id: UUID
  +rfc: String
  +razonSocial: String
  +email: String
}

Usuario "0..*" -- "1..*" Rol : posee >
Rol "0..*" -- "1..*" Permiso : contiene >
Usuario "0..1" -- "0..*" BitacoraAuditoria : genera >
Usuario "0..1" -- "0..1" Empleado : autentica >
Usuario "0..*" -- "0..1" Cliente : accede portal >
@enduml




```

### 2.2 Módulo 2: Gestión Maestra (Catálogos)

```plantuml
@startuml catalogos
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 2: Gestión Maestra (Catálogos)

class Producto {  
  +id: UUID
  +sku: String
  +codigoBarras: String
  +nombre: String
  +precioCompraBase: Decimal
  +precioVenta: Decimal
  +margenGanancia: Decimal
  +stockMinimo: Integer
  +diasObsolescencia: Integer
  +activo: Boolean
  +calcularMargen(): Decimal
}

class CategoriaProducto {
  +id: UUID
  +nombre: String
  +nivel: Integer
  +categoriaPadreId: UUID
}

class Proveedor {
  +id: UUID
  +rfc: String
  +razonSocial: String
  +contacto: String
  +telefono: String
  +email: String
  +calificacion: Decimal
  +tiempoEntregaPromDias: Integer
}

class Cliente {
  +id: UUID
  +rfc: String
  +razonSocial: String
  +email: String
  +direccionEntrega: String
  +limiteCredito: Decimal
  +saldoActual: Decimal
  +creditoComprometido: Decimal
  +consultarCreditoDisponible(): Decimal
  +diasCredito: Integer
  +tieneCreditoDisponible(monto: Decimal): Boolean
}

class Sede {
  +id: UUID
  +nombre: String
  +tipo: String
  +direccion: String
}

class Departamento {
  +id: UUID
  +nombre: String
  +sedeId: UUID
}

class Almacen {
  +id: UUID
  +codigo: String
  +nombre: String
  +sedeId: UUID
  +direccion: String
}

class RutaEntrega {
  +id: UUID
  +nombre: String
  +zona: String
  +tiempoEstimadoHrs: Integer
  +activa: Boolean
}

CategoriaProducto "0..*" --> "0..1" CategoriaProducto : subcategoría
Producto "0..*" --> "1" CategoriaProducto : pertenece a >
Producto "0..*" --> "1" Proveedor : proveedor principal >
Sede "1" -- "0..*" Almacen : aloja >
Sede "1" -- "0..*" Departamento : agrupa >
Almacen "1" -- "0..*" RutaEntrega : origina >
@enduml




```

### 2.3 Módulo 3: Gestión de Compras

```plantuml
@startuml gestion_compras
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 3: Gestión de Compras

class RequisicionCompra {
  +id: UUID
  +folio: String
  +fecha: DateTime
  +origen: String
  +estado: String
  +departamentoId: UUID
  +sedeId: UUID
  +aprobar(usuarioId: UUID): void
  +rechazar(motivo: String): void
}

class DetalleRequisicion {
  +id: UUID
  +productoId: UUID
  +cantidadSolicitada: Integer
}

class OrdenCompra {
  +id: UUID
  +folio: String
  +fechaEmision: DateTime
  +fechaEntregaEsperada: Date
  +total: Decimal
  +estado: String
  +generarPDF(): Bytes
  +enviarProveedor(): void
}

class DetalleOrdenCompra {
  +id: UUID
  +productoId: UUID
  +cantidad: Integer
  +precioUnitario: Decimal
  +subtotal: Decimal
}

class RecepcionBienes {
  +id: UUID
  +documentoOrigenId: UUID
  +folio: String
  +fechaRecepcion: DateTime
  +estadoCalidad: String
  +observaciones: String
  +validarContraOrden(): Boolean
  +confirmarRecepcion(): void
}

class DevolucionProveedor {
  +id: UUID
  +documentoOrigenId: UUID
  +folio: String
  +fecha: DateTime
  +motivo: String
  +montoTotal: Decimal
}

class CuentaPorPagar {
  +id: UUID
  +monto: Decimal
  +saldoPendiente: Decimal
  +fechaVencimiento: Date
  +estado: String
  +registrarPago(monto: Decimal): void
}

class HistorialPrecioProveedor {
  +id: UUID
  +proveedorId: UUID
  +productoId: UUID
  +precio: Decimal
  +fechaVigencia: Date
}

RequisicionCompra "1" *-- "1..*" DetalleRequisicion
RequisicionCompra "1" --> "0..1" OrdenCompra : genera >
OrdenCompra "1" *-- "1..*" DetalleOrdenCompra
OrdenCompra "1" -- "0..*" RecepcionBienes : recibe >
class DetalleRecepcion {
  +id: UUID
  +detalleOrdenCompraId: UUID
  +cantidadRecibida: Integer
  +cantidadAceptada: Integer
  +cantidadRechazada: Integer
  +precioVerificado: Decimal
  +estadoCalidad: String
}

class DetalleDevolucion {
  +id: UUID
  +detalleRecepcionId: UUID
  +cantidad: Integer
  +monto: Decimal
}

RecepcionBienes "1" *-- "1..*" DetalleRecepcion
DetalleOrdenCompra "1" -- "0..*" DetalleRecepcion
RecepcionBienes "1" -- "0..*" DevolucionProveedor : origina >
DevolucionProveedor "1" *-- "1..*" DetalleDevolucion
DetalleRecepcion "1" -- "0..*" DetalleDevolucion
RecepcionBienes "1" --> "0..1" CuentaPorPagar : genera >
@enduml




```

### 2.4 Módulo 4: Gestión de Inventario

```plantuml
@startuml inventario
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 4: Gestión de Inventario

class StockAlmacen {
  +id: UUID
  +productoId: UUID
  +almacenId: UUID
  +cantidadFisica: Integer
  +cantidadReservada: Integer
  +ultimaActualizacion: DateTime
  +consultarDisponible(): Integer
  +reservar(cantidad: Integer): void
  +liberarReserva(cantidad: Integer): void
  +confirmarSalida(cantidad: Integer): void
}

class ReservaInventario {
  +id: UUID
  +stockAlmacenId: UUID
  +detalleOrdenVentaId: UUID
  +cantidad: Integer
  +estado: String
  +fechaReserva: DateTime
}

class MovimientoInventario {
  +id: UUID
  +tipo: String
  +cantidad: Integer
  +motivo: String
  +documentoOrigenId: UUID
  +fechaMovimiento: DateTime
  +usuarioId: UUID
  +registrar(): void
}

class ConteoCiclico {
  +id: UUID
  +almacenId: UUID
  +fechaProgramada: Date
  +estado: String
  +ejecutarConteo(): void
  +cerrar(): void
}

class DetalleConteo {
  +id: UUID
  +productoId: UUID
  +stockTeorico: Integer
  +stockFisico: Integer
  +diferencia: Integer
}

class AlertaStock {
  +id: UUID
  +productoId: UUID
  +almacenId: UUID
  +tipoAlerta: String
  +fechaGeneracion: DateTime
  +atendida: Boolean
}

class ClasificacionABC {
  +id: UUID
  +productoId: UUID
  +categoriaABC: String
  +valorConsumoAnual: Decimal
  +indiceRotacion: Decimal
  +recalcular(): void
}

StockAlmacen "1" -- "0..*" ReservaInventario : compromete >
StockAlmacen "1" -- "0..*" MovimientoInventario : registra >
ConteoCiclico "1" *-- "1..*" DetalleConteo
ConteoCiclico "1" --> "0..*" MovimientoInventario : genera ajuste >
StockAlmacen "1" -- "0..*" AlertaStock : dispara >
@enduml




```

### 2.5 Módulo 5: Gestión de Ventas y Portal de Clientes

```plantuml
@startuml gestion_ventas
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 5: Gestión de Ventas y Pedidos

class Cotizacion {
  +id: UUID
  +folio: String
  +fecha: DateTime
  +vigencia: Date
  +total: Decimal
  +estado: String
  +convertirAOrden(): OrdenVenta
}

class DetalleCotizacion {
  +id: UUID
  +productoId: UUID
  +cantidad: Integer
  +precioUnitario: Decimal
  +descuento: Decimal
}

class OrdenVenta {
  +id: UUID
  +folio: String
  +canal: String
  +fecha: DateTime
  +subtotal: Decimal
  +impuestosIVA: Decimal
  +descuentoTotal: Decimal
  +comisionVendedor: Decimal
  +total: Decimal
  +estado: String
  +confirmar(): void
  +calcularTotales(): void
}

class DetalleOrdenVenta {
  +id: UUID
  +productoId: UUID
  +cantidad: Integer
  +precioUnitario: Decimal
}

class Remision {
  +id: UUID
  +folio: String
  +fechaDespacho: DateTime
  +generarPDF(): Bytes
}

class Factura {
  +id: UUID
  +documentoOrigenId: UUID
  +folioFiscal: String
  +fechaEmision: DateTime
  +subtotal: Decimal
  +iva: Decimal
  +total: Decimal
  +estadoPago: String
  +generarPDF(): Bytes
}

class PagoCliente {
  +id: UUID
  +documentoOrigenId: UUID
  +fechaPago: DateTime
  +monto: Decimal
  +metodoPago: String
  +referencia: String
  +aplicarAFactura(): void
}

class EnvioTransportista {
  +id: UUID
  +numeroGuia: String
  +transportista: String
  +estatus: String
  +ultimaActualizacion: DateTime
  +consultarEstatusExterno(): String
}

Cotizacion "1" *-- "1..*" DetalleCotizacion
Cotizacion "0..1" --> "0..1" OrdenVenta : se convierte en >
OrdenVenta "1" *-- "1..*" DetalleOrdenVenta
OrdenVenta "1" --> "0..1" Remision : genera >
OrdenVenta "1" --> "0..1" Factura : genera >
Factura "1" -- "0..*" PagoCliente : recibe >
Remision "1" --> "0..1" EnvioTransportista : rastrea >
@enduml




```

### 2.6 Módulo 6: Gestión Contable y Financiera

```plantuml
@startuml gestion_contable_y_financiera
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 6: Gestión Contable y Financiera

class CuentaContable {
  +id: UUID
  +codigo: String
  +nombre: String
  +tipo: String
  +naturaleza: String
  +nivel: Integer
  +saldoActual: Decimal
  +obtenerSaldo(): Decimal
}

class DocumentoOrigen {
  +id: UUID
  +tipoDocumento: String
  +folioExterno: String
  +claveEvento: String
  +fechaEvento: DateTime
}

class AsientoContable {
  +id: UUID
  +numeroPoliza: String
  +fecha: DateTime
  +concepto: String
  +documentoOrigenId: UUID
  +esAutomatico: Boolean
  +validarPartidaDoble(): Boolean
}

class DetalleAsiento {
  +id: UUID
  +cuentaId: UUID
  +debe: Decimal
  +haber: Decimal
  +descripcion: String
}

class PresupuestoDepartamento {
  +id: UUID
  +departamentoId: UUID
  +periodo: String
  +montoAsignado: Decimal
  +montoComprometido: Decimal
  +montoEjercido: Decimal
  +validarDisponibilidad(monto: Decimal): Boolean
}

class ReporteFinanciero {
  +tipo: String
  +fechaInicio: Date
  +fechaFin: Date
  +generarBalancePrueba(): JSON
  +generarEstadoResultados(): JSON
  +generarBalanceGeneral(): JSON
  +generarFlujoCaja(): JSON
}

class ReporteFiscalSAT {
  +periodo: String
  +ivaTrasladado: Decimal
  +ivaAcreditable: Decimal
  +retenciones: Decimal
  +exportarDeclaracion(): Bytes
}

CuentaContable "0..*" --> "0..1" CuentaContable : cuenta padre
DocumentoOrigen "1" -- "0..*" AsientoContable : origina >
AsientoContable "1" *-- "2..*" DetalleAsiento
DetalleAsiento "0..*" --> "1" CuentaContable : afecta >
AsientoContable ..> ReporteFinanciero : alimenta >
AsientoContable ..> ReporteFiscalSAT : consolida >
@enduml




```

### 2.7 Módulo 7: Gestión de Recursos Humanos (Simplificado)

```plantuml
@startuml gestion_rrhh
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 7: Recursos Humanos

class Empleado {
  +id: UUID
  +numeroEmpleado: String
  +nombreCompleto: String
  +sedeId: UUID
  +departamentoId: UUID
  +fechaIngreso: Date
  +diasVacacionesDisponibles: Integer
}

class RegistroAsistencia {
  +id: UUID
  +fecha: Date
  +horaEntrada: Time
  +horaSalida: Time
  +tipoIncidencia: String
  +registrarMarca(): void
}

class SolicitudVacaciones {
  +id: UUID
  +fechaInicio: Date
  +fechaFin: Date
  +diasSolicitados: Integer
  +estado: String
  +aprobar(): void
  +rechazar(): void
}

class Nomina {
  +id: UUID
  +documentoOrigenId: UUID
  +periodoInicio: Date
  +periodoFin: Date
  +fechaPago: Date
  +totalPercepciones: Decimal
  +totalDeducciones: Decimal
  +estado: String
  +totalNeto: Decimal
  +calcularPeriodo(): void
  +confirmar(): void
}

class DetalleNomina {
  +id: UUID
  +empleadoId: UUID
  +sueldoBruto: Decimal
  +deducciones: Decimal
  +netoAPagar: Decimal
}

class HistorialLaboral {
  +id: UUID
  +puesto: String
  +tipoContrato: String
  +departamentoId: UUID
  +salarioBase: Decimal
  +fechaInicioVigencia: Date
  +fechaFinVigencia: Date
}

Empleado "1" *-- "1..*" HistorialLaboral : historial >
Empleado "1" -- "0..*" RegistroAsistencia : registra >
Empleado "1" -- "0..*" SolicitudVacaciones : solicita >
Nomina "1" *-- "1..*" DetalleNomina
Empleado "1" -- "0..*" DetalleNomina : percibe >
@enduml




```

### 2.8 Módulo 8: Reportería e Inteligencia de Negocio

```plantuml
@startuml reporteria_inteligencia_negocio
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 8

title Vista Lógica - Módulo 8: Reportería e Inteligencia de Negocio

class ServicioReporteriaBI {
  +generarDashboardEjecutivo(sedeId: UUID): DashboardKPI
  +ejecutarReporteParametrizable(filtros: FiltroReporte): DatosReporte
  +calcularRentabilidadPorCliente(periodo: String): List
  +calcularMargenOperativo(lineaId: UUID): Decimal
}

class FiltroReporte {
  +fechaInicio: Date
  +fechaFin: Date
  +sedeId: UUID
  +departamento: String
  +categoriaId: UUID
}

class DashboardKPI {
  +ventasDia: Decimal
  +ventasMes: Decimal
  +valorInventario: Decimal
  +alertasStockBajo: Integer
  +margenPromedio: Decimal
}

class ExportadorDocumentos {
  +exportarPDF(datos: DatosReporte): Bytes
  +exportarCSV(datos: DatosReporte): Bytes
}

ServicioReporteriaBI ..> FiltroReporte : usa
ServicioReporteriaBI ..> DashboardKPI : construye
ServicioReporteriaBI ..> ExportadorDocumentos : delega
@enduml




```

## 3. Diagrama Global Integrado (54 Clases Completas)

Generado a partir de los ocho modelos individuales para mantener sus atributos y relaciones sincronizados.

```plantuml
@startuml diagrama_global_clases
skinparam classAttributeIconSize 0
skinparam packageStyle folder
title Vista Lógica Global - TechSupply Solutions
package "1. Seguridad" {
  class Usuario {
    +id: UUID
    +username: String
    +email: String
    +passwordHash: String
    +activo: Boolean
    +ultimoAcceso: DateTime
    +autenticar(password: String): TokenJWT
    +cambiarPassword(nuevo: String): void
  }

  class Rol {
    +id: UUID
    +nombre: String
    +descripcion: String
    +asignarPermiso(permiso: Permiso): void
  }

  class Permiso {
    +id: UUID
    +modulo: String
    +accion: String
    +recurso: String
  }

  class BitacoraAuditoria {
    +id: UUID
    +entidad: String
    +entidadId: UUID
    +accion: String
    +valorAnterior: JSON
    +valorNuevo: JSON
    +fechaHora: DateTime
    +ipOrigen: String
    +registrarCambio(): void
  }
}

package "2. Gestión Maestra" {
  class Producto {
    +id: UUID
    +sku: String
    +codigoBarras: String
    +nombre: String
    +precioCompraBase: Decimal
    +precioVenta: Decimal
    +margenGanancia: Decimal
    +stockMinimo: Integer
    +diasObsolescencia: Integer
    +activo: Boolean
    +calcularMargen(): Decimal
  }

  class CategoriaProducto {
    +id: UUID
    +nombre: String
    +nivel: Integer
    +categoriaPadreId: UUID
  }

  class Proveedor {
    +id: UUID
    +rfc: String
    +razonSocial: String
    +contacto: String
    +telefono: String
    +email: String
    +calificacion: Decimal
    +tiempoEntregaPromDias: Integer
  }

  class Cliente {
    +id: UUID
    +rfc: String
    +razonSocial: String
    +email: String
    +direccionEntrega: String
    +limiteCredito: Decimal
    +saldoActual: Decimal
    +creditoComprometido: Decimal
    +consultarCreditoDisponible(): Decimal
    +diasCredito: Integer
    +tieneCreditoDisponible(monto: Decimal): Boolean
  }

  class Sede {
    +id: UUID
    +nombre: String
    +tipo: String
    +direccion: String
  }

  class Departamento {
    +id: UUID
    +nombre: String
    +sedeId: UUID
  }

  class Almacen {
    +id: UUID
    +codigo: String
    +nombre: String
    +sedeId: UUID
    +direccion: String
  }

  class RutaEntrega {
    +id: UUID
    +nombre: String
    +zona: String
    +tiempoEstimadoHrs: Integer
    +activa: Boolean
  }
}

package "3. Compras" {
  class RequisicionCompra {
    +id: UUID
    +folio: String
    +fecha: DateTime
    +origen: String
    +estado: String
    +departamentoId: UUID
    +sedeId: UUID
    +aprobar(usuarioId: UUID): void
    +rechazar(motivo: String): void
  }

  class DetalleRequisicion {
    +id: UUID
    +productoId: UUID
    +cantidadSolicitada: Integer
  }

  class OrdenCompra {
    +id: UUID
    +folio: String
    +fechaEmision: DateTime
    +fechaEntregaEsperada: Date
    +total: Decimal
    +estado: String
    +generarPDF(): Bytes
    +enviarProveedor(): void
  }

  class DetalleOrdenCompra {
    +id: UUID
    +productoId: UUID
    +cantidad: Integer
    +precioUnitario: Decimal
    +subtotal: Decimal
  }

  class RecepcionBienes {
    +id: UUID
    +documentoOrigenId: UUID
    +folio: String
    +fechaRecepcion: DateTime
    +estadoCalidad: String
    +observaciones: String
    +validarContraOrden(): Boolean
    +confirmarRecepcion(): void
  }

  class DevolucionProveedor {
    +id: UUID
    +documentoOrigenId: UUID
    +folio: String
    +fecha: DateTime
    +motivo: String
    +montoTotal: Decimal
  }

  class CuentaPorPagar {
    +id: UUID
    +monto: Decimal
    +saldoPendiente: Decimal
    +fechaVencimiento: Date
    +estado: String
    +registrarPago(monto: Decimal): void
  }

  class HistorialPrecioProveedor {
    +id: UUID
    +proveedorId: UUID
    +productoId: UUID
    +precio: Decimal
    +fechaVigencia: Date
  }

  class DetalleRecepcion {
    +id: UUID
    +detalleOrdenCompraId: UUID
    +cantidadRecibida: Integer
    +cantidadAceptada: Integer
    +cantidadRechazada: Integer
    +precioVerificado: Decimal
    +estadoCalidad: String
  }

  class DetalleDevolucion {
    +id: UUID
    +detalleRecepcionId: UUID
    +cantidad: Integer
    +monto: Decimal
  }
}

package "4. Inventario" {
  class StockAlmacen {
    +id: UUID
    +productoId: UUID
    +almacenId: UUID
    +cantidadFisica: Integer
    +cantidadReservada: Integer
    +ultimaActualizacion: DateTime
    +consultarDisponible(): Integer
    +reservar(cantidad: Integer): void
    +liberarReserva(cantidad: Integer): void
    +confirmarSalida(cantidad: Integer): void
  }

  class ReservaInventario {
    +id: UUID
    +stockAlmacenId: UUID
    +detalleOrdenVentaId: UUID
    +cantidad: Integer
    +estado: String
    +fechaReserva: DateTime
  }

  class MovimientoInventario {
    +id: UUID
    +tipo: String
    +cantidad: Integer
    +motivo: String
    +documentoOrigenId: UUID
    +fechaMovimiento: DateTime
    +usuarioId: UUID
    +registrar(): void
  }

  class ConteoCiclico {
    +id: UUID
    +almacenId: UUID
    +fechaProgramada: Date
    +estado: String
    +ejecutarConteo(): void
    +cerrar(): void
  }

  class DetalleConteo {
    +id: UUID
    +productoId: UUID
    +stockTeorico: Integer
    +stockFisico: Integer
    +diferencia: Integer
  }

  class AlertaStock {
    +id: UUID
    +productoId: UUID
    +almacenId: UUID
    +tipoAlerta: String
    +fechaGeneracion: DateTime
    +atendida: Boolean
  }

  class ClasificacionABC {
    +id: UUID
    +productoId: UUID
    +categoriaABC: String
    +valorConsumoAnual: Decimal
    +indiceRotacion: Decimal
    +recalcular(): void
  }
}

package "5. Ventas" {
  class Cotizacion {
    +id: UUID
    +folio: String
    +fecha: DateTime
    +vigencia: Date
    +total: Decimal
    +estado: String
    +convertirAOrden(): OrdenVenta
  }

  class DetalleCotizacion {
    +id: UUID
    +productoId: UUID
    +cantidad: Integer
    +precioUnitario: Decimal
    +descuento: Decimal
  }

  class OrdenVenta {
    +id: UUID
    +folio: String
    +canal: String
    +fecha: DateTime
    +subtotal: Decimal
    +impuestosIVA: Decimal
    +descuentoTotal: Decimal
    +comisionVendedor: Decimal
    +total: Decimal
    +estado: String
    +confirmar(): void
    +calcularTotales(): void
  }

  class DetalleOrdenVenta {
    +id: UUID
    +productoId: UUID
    +cantidad: Integer
    +precioUnitario: Decimal
  }

  class Remision {
    +id: UUID
    +folio: String
    +fechaDespacho: DateTime
    +generarPDF(): Bytes
  }

  class Factura {
    +id: UUID
    +documentoOrigenId: UUID
    +folioFiscal: String
    +fechaEmision: DateTime
    +subtotal: Decimal
    +iva: Decimal
    +total: Decimal
    +estadoPago: String
    +generarPDF(): Bytes
  }

  class PagoCliente {
    +id: UUID
    +documentoOrigenId: UUID
    +fechaPago: DateTime
    +monto: Decimal
    +metodoPago: String
    +referencia: String
    +aplicarAFactura(): void
  }

  class EnvioTransportista {
    +id: UUID
    +numeroGuia: String
    +transportista: String
    +estatus: String
    +ultimaActualizacion: DateTime
    +consultarEstatusExterno(): String
  }
}

package "6. Contabilidad" {
  class CuentaContable {
    +id: UUID
    +codigo: String
    +nombre: String
    +tipo: String
    +naturaleza: String
    +nivel: Integer
    +saldoActual: Decimal
    +obtenerSaldo(): Decimal
  }

  class DocumentoOrigen {
    +id: UUID
    +tipoDocumento: String
    +folioExterno: String
    +claveEvento: String
    +fechaEvento: DateTime
  }

  class AsientoContable {
    +id: UUID
    +numeroPoliza: String
    +fecha: DateTime
    +concepto: String
    +documentoOrigenId: UUID
    +esAutomatico: Boolean
    +validarPartidaDoble(): Boolean
  }

  class DetalleAsiento {
    +id: UUID
    +cuentaId: UUID
    +debe: Decimal
    +haber: Decimal
    +descripcion: String
  }

  class PresupuestoDepartamento {
    +id: UUID
    +departamentoId: UUID
    +periodo: String
    +montoAsignado: Decimal
    +montoComprometido: Decimal
    +montoEjercido: Decimal
    +validarDisponibilidad(monto: Decimal): Boolean
  }

  class ReporteFinanciero {
    +tipo: String
    +fechaInicio: Date
    +fechaFin: Date
    +generarBalancePrueba(): JSON
    +generarEstadoResultados(): JSON
    +generarBalanceGeneral(): JSON
    +generarFlujoCaja(): JSON
  }

  class ReporteFiscalSAT {
    +periodo: String
    +ivaTrasladado: Decimal
    +ivaAcreditable: Decimal
    +retenciones: Decimal
    +exportarDeclaracion(): Bytes
  }
}

package "7. RRHH" {
  class Empleado {
    +id: UUID
    +numeroEmpleado: String
    +nombreCompleto: String
    +sedeId: UUID
    +departamentoId: UUID
    +fechaIngreso: Date
    +diasVacacionesDisponibles: Integer
  }

  class RegistroAsistencia {
    +id: UUID
    +fecha: Date
    +horaEntrada: Time
    +horaSalida: Time
    +tipoIncidencia: String
    +registrarMarca(): void
  }

  class SolicitudVacaciones {
    +id: UUID
    +fechaInicio: Date
    +fechaFin: Date
    +diasSolicitados: Integer
    +estado: String
    +aprobar(): void
    +rechazar(): void
  }

  class Nomina {
    +id: UUID
    +documentoOrigenId: UUID
    +periodoInicio: Date
    +periodoFin: Date
    +fechaPago: Date
    +totalPercepciones: Decimal
    +totalDeducciones: Decimal
    +estado: String
    +totalNeto: Decimal
    +calcularPeriodo(): void
    +confirmar(): void
  }

  class DetalleNomina {
    +id: UUID
    +empleadoId: UUID
    +sueldoBruto: Decimal
    +deducciones: Decimal
    +netoAPagar: Decimal
  }

  class HistorialLaboral {
    +id: UUID
    +puesto: String
    +tipoContrato: String
    +departamentoId: UUID
    +salarioBase: Decimal
    +fechaInicioVigencia: Date
    +fechaFinVigencia: Date
  }
}

package "8. Reportería BI" {
  class ServicioReporteriaBI {
    +generarDashboardEjecutivo(sedeId: UUID): DashboardKPI
    +ejecutarReporteParametrizable(filtros: FiltroReporte): DatosReporte
    +calcularRentabilidadPorCliente(periodo: String): List
    +calcularMargenOperativo(lineaId: UUID): Decimal
  }

  class FiltroReporte {
    +fechaInicio: Date
    +fechaFin: Date
    +sedeId: UUID
    +departamento: String
    +categoriaId: UUID
  }

  class DashboardKPI {
    +ventasDia: Decimal
    +ventasMes: Decimal
    +valorInventario: Decimal
    +alertasStockBajo: Integer
    +margenPromedio: Decimal
  }

  class ExportadorDocumentos {
    +exportarPDF(datos: DatosReporte): Bytes
    +exportarCSV(datos: DatosReporte): Bytes
  }
}

Usuario "0..*" -- "1..*" Rol : posee >
Rol "0..*" -- "1..*" Permiso : contiene >
Usuario "0..1" -- "0..*" BitacoraAuditoria : genera >
Usuario "0..1" -- "0..1" Empleado : autentica >
Usuario "0..*" -- "0..1" Cliente : accede portal >
CategoriaProducto "0..*" --> "0..1" CategoriaProducto : subcategoría
Producto "0..*" --> "1" CategoriaProducto : pertenece a >
Producto "0..*" --> "1" Proveedor : proveedor principal >
Sede "1" -- "0..*" Almacen : aloja >
Sede "1" -- "0..*" Departamento : agrupa >
Almacen "1" -- "0..*" RutaEntrega : origina >
RequisicionCompra "1" *-- "1..*" DetalleRequisicion
RequisicionCompra "1" --> "0..1" OrdenCompra : genera >
OrdenCompra "1" *-- "1..*" DetalleOrdenCompra
OrdenCompra "1" -- "0..*" RecepcionBienes : recibe >
RecepcionBienes "1" *-- "1..*" DetalleRecepcion
DetalleOrdenCompra "1" -- "0..*" DetalleRecepcion
RecepcionBienes "1" -- "0..*" DevolucionProveedor : origina >
DevolucionProveedor "1" *-- "1..*" DetalleDevolucion
DetalleRecepcion "1" -- "0..*" DetalleDevolucion
RecepcionBienes "1" --> "0..1" CuentaPorPagar : genera >
StockAlmacen "1" -- "0..*" ReservaInventario : compromete >
StockAlmacen "1" -- "0..*" MovimientoInventario : registra >
ConteoCiclico "1" *-- "1..*" DetalleConteo
ConteoCiclico "1" --> "0..*" MovimientoInventario : genera ajuste >
StockAlmacen "1" -- "0..*" AlertaStock : dispara >
Cotizacion "1" *-- "1..*" DetalleCotizacion
Cotizacion "0..1" --> "0..1" OrdenVenta : se convierte en >
OrdenVenta "1" *-- "1..*" DetalleOrdenVenta
OrdenVenta "1" --> "0..1" Remision : genera >
OrdenVenta "1" --> "0..1" Factura : genera >
Factura "1" -- "0..*" PagoCliente : recibe >
Remision "1" --> "0..1" EnvioTransportista : rastrea >
CuentaContable "0..*" --> "0..1" CuentaContable : cuenta padre
DocumentoOrigen "1" -- "0..*" AsientoContable : origina >
AsientoContable "1" *-- "2..*" DetalleAsiento
DetalleAsiento "0..*" --> "1" CuentaContable : afecta >
AsientoContable ..> ReporteFinanciero : alimenta >
AsientoContable ..> ReporteFiscalSAT : consolida >
Empleado "1" *-- "1..*" HistorialLaboral : historial >
Empleado "1" -- "0..*" RegistroAsistencia : registra >
Empleado "1" -- "0..*" SolicitudVacaciones : solicita >
Nomina "1" *-- "1..*" DetalleNomina
Empleado "1" -- "0..*" DetalleNomina : percibe >
ServicioReporteriaBI ..> FiltroReporte : usa
ServicioReporteriaBI ..> DashboardKPI : construye
ServicioReporteriaBI ..> ExportadorDocumentos : delega
OrdenCompra "0..*" --> "1" Proveedor
HistorialPrecioProveedor "0..*" --> "1" Proveedor
HistorialPrecioProveedor "0..*" --> "1" Producto
RequisicionCompra "0..*" --> "1" Departamento
RequisicionCompra "0..*" --> "1" Sede
PresupuestoDepartamento "0..*" --> "1" Departamento
Empleado "0..*" --> "1" Departamento
Empleado "0..*" --> "1" Sede
HistorialLaboral "0..*" --> "1" Departamento
RequisicionCompra ..> PresupuestoDepartamento : valida
StockAlmacen "0..*" --> "1" Producto
StockAlmacen "0..*" --> "1" Almacen
ReservaInventario "0..*" --> "1" DetalleOrdenVenta
ClasificacionABC --> Producto
OrdenVenta "0..*" --> "1" Cliente
Remision --> RutaEntrega
ServicioReporteriaBI ..> OrdenVenta
ServicioReporteriaBI ..> StockAlmacen
ServicioReporteriaBI ..> AsientoContable
RecepcionBienes "0..1" --> "0..1" DocumentoOrigen : origen contable
DevolucionProveedor "0..1" --> "0..1" DocumentoOrigen : origen contable
Factura "0..1" --> "0..1" DocumentoOrigen : origen contable
PagoCliente "0..1" --> "0..1" DocumentoOrigen : origen contable
MovimientoInventario "0..1" --> "0..1" DocumentoOrigen : origen contable
Nomina "0..1" --> "0..1" DocumentoOrigen : origen contable
@enduml

```

### 3.1 Restricciones de integridad

- SKU único; stock único por producto y almacén; 0 ≤ reservado ≤ físico. Disponible = físico − reservado; tránsito se deriva de cantidades pendientes de OC.
- Crédito disponible = límite − saldo pendiente − crédito comprometido. Las reservas se vinculan a partidas de venta.
- Cantidades recibidas = aceptadas + rechazadas al cerrar la inspección; no aceptar más que el pendiente ni devolver más que lo aceptado menos devoluciones previas. CxP solo para recepciones aceptadas.
- DocumentoOrigen tiene claveEvento única; cada evento automático se vincula mediante FK al documento operativo correspondiente, en la misma transacción. Para ajustes se usa MovimientoInventario; los asientos manuales tienen origen de tipo MANUAL. Evitar duplicidad de pólizas mediante unicidad por evento y tipo de asiento.
- Usuario de portal asociado a un cliente; varias cuentas por empresa permitidas. Usuario interno asociado a empleado cuando corresponda; verificar propiedad en servidor.
- Importes Decimal se implementan con BigDecimal/NUMERIC. Historial laboral sin periodos superpuestos. Auditoría automática permite usuario nulo y registra origen del sistema sin secretos.

## 4. Diagramas de Paquetes (Organización Modular y Capas)

### 4.1 Paquetes por Capas Arquitectónicas

```plantuml
@startuml capas_arquitectonicas
skinparam shadowing false
skinparam roundcorner 8
skinparam packageStyle folder

title Diagrama de Paquetes - Arquitectura en 5 Capas

package "Capa de Presentación (React 18 + TS)" <<layer>> {
  package "UI.Dashboards"
  package "UI.FormulariosOperativos"
  package "UI.PortalClientes"
  package "UI.Reportes"
}

package "Capa de Servicios (API REST - Spring Boot 3)" <<layer>> {
  package "API.AuthJWT"
  package "API.RestControllers"
  package "API.SpringSecurity"
  package "API.OpenAPISwagger"
}

package "Capa de Lógica de Negocio" <<layer>> {
  package "Dominio.Seguridad"
  package "Dominio.Maestra"
  package "Dominio.Compras"
  package "Dominio.Inventario"
  package "Dominio.Ventas"
  package "Dominio.Contabilidad"
  package "Dominio.RRHH"
  package "Dominio.ReporteriaBI"
  package "Core.ComponentesReutilizables" <<shared>>
}

package "Capa de Acceso a Datos (DAL)" <<layer>> {
  package "DAL.RepositoriosJPA"
  package "DAL.TransaccionesACID"
  package "DAL.CacheConsultas"
}

package "Capa de Persistencia" <<layer>> {
  package "DB.PostgreSQL_Esquema3FN"
}

"Capa de Presentación (React 18 + TS)" ..> "Capa de Servicios (API REST - Spring Boot 3)" : <<use>> HTTPS / JSON
"Capa de Servicios (API REST - Spring Boot 3)" ..> "Capa de Lógica de Negocio" : <<use>>
"Capa de Lógica de Negocio" ..> "Capa de Acceso a Datos (DAL)" : <<use>>
"Capa de Acceso a Datos (DAL)" ..> "Capa de Persistencia" : <<access>> SQL
@enduml


```

### 4.2 Dependencias entre Paquetes del Dominio

```plantuml
@startuml paquetes_de_dominio
left to right direction
skinparam shadowing false
skinparam roundcorner 8
skinparam packageStyle folder

title Diagrama de Paquetes - Dependencias entre Módulos del Dominio

package "Seguridad" as P_SEG
package "Gestión Maestra" as P_MAE
package "Componentes Reutilizables\n(Búsqueda, Paginación, PDF, Auditoría)" as P_CORE
package "Inventario" as P_INV
package "Compras" as P_COM
package "Ventas y Portal" as P_VEN
package "Recursos Humanos" as P_RHH
package "Contabilidad y Finanzas" as P_CON
package "Reportería BI" as P_REP

P_COM ..> P_MAE : <<use>>
P_COM ..> P_INV : <<use>>
P_COM ..> P_CON : <<use>>
P_COM ..> P_CORE : <<use>>

P_INV ..> P_MAE : <<use>>
P_INV ..> P_CON : <<use>>
P_INV ..> P_CORE : <<use>>

P_VEN ..> P_MAE : <<use>>
P_VEN ..> P_INV : <<use>>
P_VEN ..> P_CON : <<use>>
P_VEN ..> P_CORE : <<use>>

P_RHH ..> P_MAE : <<use>>
P_RHH ..> P_CON : <<use>>
P_RHH ..> P_CORE : <<use>>

P_CON ..> P_CORE : <<use>>

P_REP ..> P_COM : <<use>>
P_REP ..> P_INV : <<use>>
P_REP ..> P_VEN : <<use>>
P_REP ..> P_CON : <<use>>
P_REP ..> P_RHH : <<use>>
P_REP ..> P_CORE : <<use>>

P_SEG ..> P_CORE : <<use>>
@enduml


```

## 5. Diagrama de Componentes de Dominio

Este diagrama muestra los **componentes lógicos del dominio** junto con sus **interfaces provistas y requeridas**, destacando los **componentes reutilizables** transversales exigidos en los objetivos técnicos del proyecto:

```plantuml
@startuml componentes_de_dominio
left to right direction
skinparam shadowing false
skinparam roundcorner 8
skinparam componentStyle uml2

title Vista Lógica - Diagrama de Componentes de Dominio

package "Componentes de Dominio (Núcleo ERP)" {
  component "Seguridad y RBAC" as C_SEG
  component "Gestión Maestra" as C_MAE
  component "Motor de Compras" as C_COM
  component "Control de Inventario" as C_INV
  component "Ventas y Portal Web" as C_VEN
  component "Motor Contable y Fiscal" as C_CON
  component "Gestión de RRHH" as C_RHH
  component "Reportería y BI" as C_REP
}

package "Componentes Reutilizables (Transversales)" {
  component "Buscador y Paginador Genérico" as R_BUS
  component "Generador de Reportes PDF" as R_PDF
  component "Auditoría de Cambios" as R_AUD
  component "Motor de Alertas y Eventos" as R_ALE
}

interface "IAuthRBAC" as I_SEG
interface "ICatalogosMaestros" as I_MAE
interface "IControlStock" as I_INV
interface "IAsientosContables" as I_CON
interface "IBusquedaPaginada" as I_BUS
interface "IExportadorPDF" as I_PDF
interface "IBitacoraAuditoria" as I_AUD
interface "INotificadorAlertas" as I_ALE

' Interfaces provistas
C_SEG -up- I_SEG
C_MAE -up- I_MAE
C_INV -up- I_INV
C_CON -up- I_CON
R_BUS -up- I_BUS
R_PDF -up- I_PDF
R_AUD -up- I_AUD
R_ALE -up- I_ALE

' Dependencias entre componentes de dominio
C_COM ..> I_MAE : requiere
C_COM ..> I_INV : actualiza stock
C_COM ..> I_CON : genera CxP / póliza

C_INV ..> I_MAE : requiere SKU
C_INV ..> I_CON : contabiliza ajustes valorizados
C_INV ..> I_ALE : dispara alertas

C_VEN ..> I_MAE : requiere cliente/precio
C_VEN ..> I_INV : valida/descuenta stock
C_VEN ..> I_CON : genera factura / póliza

C_RHH ..> I_MAE : requiere empleado
C_RHH ..> I_CON : póliza de nómina

C_REP ..> I_INV : lee ABC/rotación
C_REP ..> I_CON : lee estados financieros

' Uso de componentes reutilizables
C_COM ..> I_BUS
C_COM ..> I_PDF
C_COM ..> I_AUD

C_VEN ..> I_BUS
C_VEN ..> I_PDF
C_VEN ..> I_AUD

C_INV ..> I_BUS
C_INV ..> I_AUD

C_CON ..> I_PDF
C_CON ..> I_AUD

C_REP ..> I_PDF
C_REP ..> I_BUS
@enduml
```

Autenticación/RBAC es el séptimo componente reutilizable junto con búsqueda/paginación, PDF, auditoría, notificaciones, validación y CRUD genérico. Las fronteras transaccionales pertenecen a servicios de negocio.
