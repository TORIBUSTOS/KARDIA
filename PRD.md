# KARDIA — PRD v1.1
**Módulo de Gestión de Egresos y Proyección de Cash Flow**
*TORO Holdings / SANARTE Medicina Prepaga*
*Clasificación: IP — Aplicación independiente de TAUROS*

---

## 1. Visión

Convertir el caos de pagos reactivos en un sistema de control proactivo de egresos. Que cualquier organización pueda saber no solo cuánto gastó, sino cuánto va a necesitar gastar y cuándo.

## 2. Misión

Dar visibilidad completa sobre egresos: cargar facturas reales desde ARCA, incorporar gastos no-factura (V2), y proyectar el flujo de caja futuro con base en reglas de vencimiento (V3).

## 3. Problema que resuelve

**Síntoma actual en SANARTE:**
- Facturas de prestadores/proveedores sin visibilidad centralizada
- Pagos reactivos: urgencia, llamados, presión
- Sin proyección de cuánto se necesita en los próximos 30/60/90 días
- Gastos no-factura no integrados al mismo flujo

**Lo que resuelve KARDIA:**
- Un único lugar donde vive toda la deuda de egresos
- Visibilidad por período, categoría, proveedor y estado de pago
- Proyección forward basada en fechas de vencimiento reales
- Base para decisiones de caja informadas

## 4. Usuarios

| Usuario | Rol | Uso principal |
|---|---|---|
| Dirección | Decisor | Dashboard de control, proyección de caja |
| Administración | Operador | Carga de facturas, registro de pagos |

## 5. Datos reales de referencia (Abril 2026 — SANARTE)

- **Total egresos:** $24.658.007
- **Facturas recibidas:** 39
- **Pendiente de pago:** $17.376.489 (31 facturas)
- **IVA del período:** $1.630.811
- **Concentración crítica:** 29/06/2026 — $10.789.251 en un solo día (prestadores con 60 días)

### Distribución por categoría
| Categoría | Facturas | Total |
|---|---|---|
| Prestador médico | 26 | $16.679.907 |
| Honorarios legales | 5 | $6.800.002 |
| Proveedor | 3 | $597.731 |
| Servicio | 2 | $300.978 |
| Honorarios técnicos | 1 | $180.537 |
| Sin categoría | 2 | $98.850 |

## 6. Roadmap

### V1 — Flujo de egresos facturados ← ESTADO ACTUAL
- Carga CSV/XLSX/ZIP de ARCA
- Categorización automática por nombre + manual
- Dashboard orientado a pagos: timeline de vencimientos, calendario, necesidad de caja
- Toggle de estado pagada/pendiente por factura
- Settings + Reglas de negocio configurables
- KPIs: pendiente total, vence este mes, vence en 60 días, IVA del período

### V2 — Costo total de operación
- Egresos no-factura: sueldos, cargas sociales, impuestos, alquileres
- Costo mensual real = facturas + egresos manuales
- Categorías configurables por organización
- Exportación PDF/CSV

### V3 — Motor de Proyección
- Proyección a 30/60/90 días
- Semáforo de liquidez
- Calendario de pagos forward
- Se activa con 2+ períodos cargados

### Futuro — Pesos atómicos de proveedores
- Criticidad operativa por proveedor (no por monto)
- Ejemplo: Decade es más crítico que Nigro aunque sea menor monto — es recurrente obligatorio
- Dimensiones: recurrencia, obligatoriedad, consecuencia de no pago, flexibilidad de timing

## 7. UI validada

Ver `docs/PROTOTYPE.html` — prototipo interactivo completo con datos reales de abril 2026.

Pantallas validadas:
- Dashboard (KPIs + alerta + timeline + calendario mini + necesidad de caja)
- Facturas (tabla completa con filtros + toggle de estado)
- Cargar período (upload zone + estado del último archivo)
- Proyección (bloqueada hasta 2 períodos)
- Configuración (General + Alertas + Reglas de negocio)

## 8. Reglas de diseño

1. Settings siempre presentes — mínimo de opciones manuales + Reglas de Negocio
2. Cero hardcoding de datos de organización
3. Frontend-first — UI validada antes de construir backend
4. Sin timelines de entrega

---
*v1.1 — Mayo 2026 | Claude (CTO, TORO Holdings)*
