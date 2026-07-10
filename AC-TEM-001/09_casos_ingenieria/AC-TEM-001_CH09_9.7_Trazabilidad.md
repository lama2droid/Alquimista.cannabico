<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH09_9.7_Trazabilidad.md
  Capítulo    : 09 — Casos de Ingeniería
  Sección     : 9.7 — Trazabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 09 — CASOS DE INGENIERÍA                                            ║
║  § 9.7 — TRAZABILIDAD                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 9.7.1 | Puntos de Registro en Casos de Estudio |
| 9.7.2 | Correlación de Variables SCADA y Rendimiento MES |
| 9.7.3 | Referencias |

---

## 9.7.1 Puntos de Registro en Casos de Estudio

La integración de datos de ingeniería requiere la correlación de eventos físicos y lecturas de telemetría de campo:

| Evento de Planta | Datos de Trazabilidad a Registrar |
|---|---|
| **Consumo Eléctrico Semanal**| Lectura acumulada de medidores Modbus, kWh totalizados |
| **Volumen de Agua Total** | Caudal electromagnético registrado en PLC, L inyectados |
| **Liberación de Lote** | Cruce de Batch Record con promedios climáticos históricos de SCADA |

---

## 9.7.2 Correlación de Variables SCADA y Rendimiento MES

Se establece un procedimiento automático de exportación de datos: al finalizar un ciclo de cultivo en el MES, el sistema genera un gráfico de correlación cruzada de VPD de sala frente al rendimiento real (g/m²). Esto permite afinar los setpoints de climatización para futuras campañas en base a la respuesta del clon seleccionado.

---

## 9.7.3 Referencias

1. ISO 9001:2015. *Quality management systems.* ISO.
2. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
3. Sonneveld, C. and Voogt, W. (2009). *Plant Nutrition of Greenhouse Crops.* Springer.
4. Mills, E. (2012). *The carbon footprint of indoor Cannabis production.* Energy Policy.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 9.7 — TRAZABILIDAD
  CHAPTER 09 — CASOS DE INGENIERÍA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 9.6 — Variables Críticas](./AC-TEM-001_CH09_9.6_Variables_Criticas.md)*  
*Siguiente sección: [§ 9.8 — Escalabilidad](./AC-TEM-001_CH09_9.8_Escalabilidad.md)*  
*Volver a: [Índice General](../README.md)*
