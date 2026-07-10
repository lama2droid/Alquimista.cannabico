<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH09_9.6_Variables_Criticas.md
  Capítulo    : 09 — Casos de Ingeniería
  Sección     : 9.6 — Variables Críticas
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 09 — CASOS DE INGENIERÍA                                            ║
║  § 9.6 — VARIABLES CRÍTICAS                                                  ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 9.6.1 | Definición de Indicadores de Rendimiento de Planta (KPIs) |
| 9.6.2 | Tabla de Variables Críticas Operativas de Planta |
| 9.6.3 | Métodos de Control Analítico de KPIs |
| 9.6.4 | Referencias |

---

## 9.6.1 Definición de Indicadores de Rendimiento de Planta (KPIs)

El éxito operativo y la eficiencia en el uso de recursos de la facilidad comercial de referencia se evalúan mediante KPIs estandarizados:

---

## 9.6.2 Tabla de Variables Críticas Operativas de Planta

| Variable | Descripción / Fórmula | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **g/W (Eficiencia LED)** | Gramos secos obtenidos por watt eléctrico | $1,2$ a $1,5\text{ g/W}$ | $< 1,0\text{ g/W}$ | Baja conversión lumínica, OPEX alto |
| **L/g (Eficiencia de Agua)**| Litros totales consumidos por gramo de flor | $6,0$ a $8,0\text{ L/g}$ | $> 10,0\text{ L/g}$ | Desperdicio hídrico, fugas en riego |
| **kWh/kg (Gasto Energía)** | Consumo eléctrico total por kg de flor seca | $2.500$ a $3.500$ | $> 4.000$ | Ineficiencia en climatización HVAC |
| **% Merma Secado** | Relación de pérdida de peso fresco/seco | $78$ a $82\text{ \%}$ | $< 75\ /\ > 85\text{ \%}$| Secado incompleto / Flor sobresecada |

---

## 9.6.3 Métodos de Control Analítico de KPIs

- **Monitoreo Automático de g/W:** El SCADA integra los datos de potencia consumida por los analizadores de red de iluminación con la balanza del MES en la etapa de empaque seco, calculando el indicador de forma automática por lote.

---

## 9.6.4 Referencias

1. Mills, E. (2012). *The carbon footprint of indoor Cannabis production.* Energy Policy.
2. ISO 9001:2015. *Quality management systems.* ISO.
3. Sonneveld, C. and Voogt, W. (2009). *Plant Nutrition of Greenhouse Crops.* Springer.
4. Chandra, S. et al. (2017). *Cannabis sativa L. - Botany and Biotechnology.* Springer.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 9.6 — VARIABLES CRÍTICAS
  CHAPTER 09 — CASOS DE INGENIERÍA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 9.5 — Automatización](./AC-TEM-001_CH09_9.5_Automatizacion.md)*  
*Siguiente sección: [§ 9.7 — Trazabilidad](./AC-TEM-001_CH09_9.7_Trazabilidad.md)*  
*Volver a: [Índice General](../README.md)*
