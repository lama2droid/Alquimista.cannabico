<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH09_9.3_Ingenieria.md
  Capítulo    : 09 — Casos de Ingeniería
  Sección     : 9.3 — Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 09 — CASOS DE INGENIERÍA                                            ║
║  § 9.3 — INGENIERÍA                                                          ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 9.3.1 | Cálculos Estructurales y Termodinámicos en Salas de Referencia |
| 9.3.2 | Balances de Masa Hídrica de Fertirriego |
| 9.3.3 | Dimensionamiento Hidráulico General |
| 9.3.4 | Referencias |

---

## 9.3.1 Cálculos Estructurales y Termodinámicos en Salas de Referencia

El cálculo de carga térmica de diseño para una sala de cultivo estándar se formula como:

$$Q_{sensible\_ilum} = P_{led} \times (1 - \eta_{led})$$

Donde:
- $P_{led}$ es la potencia eléctrica de la iluminación.
- $\eta_{led}$ es la eficiencia de conversión eléctrica a luz (típicamente 50% en LEDs Samsung/Osram de alta eficiencia, liberando el 50% restante como calor sensible convectivo y de conducción).

---

## 9.3.2 Balances de Masa Hídrica de Fertirriego

El caudal diario total de diseño para una sala de floración de 50 m² con una transpiración de 3 L/planta/día a una densidad de 6 plantas/m² es:

$$\text{Caudal Neto} = 50\text{ m}^2 \times 6\text{ plantas/m}^2 \times 3\text{ L/planta/día} = 900\text{ L/día}$$

Considerando un 20% de drenaje de seguridad:

$$\text{Caudal Riego} = \frac{900\text{ L/día}}{0,8} = 1.125\text{ L/día}$$

---

## 9.3.3 Dimensionamiento Hidráulico General

Las pérdidas de carga por fricción del colector se calculan para asegurar que la velocidad del agua sea $\le 1,5\text{ m/s}$, seleccionando una tubería de PP-R de diámetro interior mínimo de 25 mm para un caudal instantáneo de 1,8 m³/h a una presión de operación de goteros de 2,0 bar.

---

## 9.3.4 Referencias

1. Perry, R.H. and Green, D.W. (2007). *Perry's Chemical Engineers' Handbook.*
2. ASHRAE Handbook (2019). *HVAC Applications.*
3. Crane Co. (2013). *Flow of Fluids Through Valves, Fittings, and Pipe.*
4. Sonneveld, C. and Voogt, W. (2009). *Plant Nutrition of Greenhouse Crops.* Springer.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 9.3 — INGENIERÍA
  CHAPTER 09 — CASOS DE INGENIERÍA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 9.2 — Conceptos Fundamentales](./AC-TEM-001_CH09_9.2_Conceptos_Fundamentales.md)*  
*Siguiente sección: [§ 9.4 — Equipamiento](./AC-TEM-001_CH09_9.4_Equipamiento.md)*  
*Volver a: [Índice General](../README.md)*
