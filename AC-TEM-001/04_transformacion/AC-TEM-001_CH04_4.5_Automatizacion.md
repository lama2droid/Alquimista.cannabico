<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH04_4.5_Automatizacion.md
  Capítulo    : 04 — Transformación y Procesamiento
  Sección     : 4.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 04 — TRANSFORMACIÓN Y PROCESAMIENTO                                 ║
║  § 4.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 4.5.1 | Lógica de Control Termodinámico en Destilación |
| 4.5.2 | Control de Vacío Profundo por Lazo PID |
| 4.5.3 | Lazo de Parada de Emergencia Antiexplosiva (ESD) |
| 4.5.4 | Referencias |

---

## 4.5.1 Lógica de Control Termodinámico en Destilación

La automatización en destilación molecular wiped film (`DST-FIL-01`) gestiona tres lazos críticos coordinados:

| Variable | Sensor | Actuador | Nivel de Automatización |
|---|---|---|:---:|
| **Temperatura del Evaporador** | Sonda PT100 encamisada | Válvula moduladora de aceite térmico | ✓ Rutinario |
| **Presión del Sistema (Vacío)** | Transductor capacitivo Pirani | Válvula dosificadora de gas de purga | ✓ Avanzado |
| **Velocidad de Alimentación** | Caudalímetro de engranajes | Motor paso a paso de bomba de alimentación | ✓ Intermedio |

---

## 4.5.2 Control de Vacío Profundo por Lazo PID

La destilación molecular eficaz requiere la operación a presiones de vacío de **$10^{-2}$ a $10^{-3}\text{ mbar}$**.
El control de la velocidad de giro de la bomba difusora de vacío y la inyección modulada de nitrógeno seco mediante un lazo PID evitan fluctuaciones en la evaporación flash del extracto, manteniendo la pureza del destilado dentro de una tolerancia de $\pm 1\%$.

---

## 4.5.3 Lazo de Parada de Emergencia Antiexplosiva (ESD)

Debido al uso de solventes inflamables (butano, etanol, pentano), la sala de procesamiento cuenta con detectores de vapores de hidrocarburos e infrarrojos de llama. El PLC de seguridad del sistema (SIL 2/3) ejecuta un lazo de parada de emergencia (ESD) que:
- Desenergiza los equipos de extracción y calefacción.
- Cierra las válvulas solenoides de alimentación de solvente.
- Activa el sistema de extracción forzada de aire a máxima velocidad.

---

## 4.5.4 Referencias

1. IEC 61511: *Functional safety - Safety instrumented systems for the process industry sector.*
2. NFPA 70: *National Electrical Code.*
3. ISA-88: *Batch Control.*
4. Perry, R.H. and Green, D.W. (2007). *Perry's Chemical Engineers' Handbook.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 4.5 — AUTOMATIZACIÓN
  CHAPTER 04 — TRANSFORMACIÓN Y PROCESAMIENTO // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 4.4 — Equipamiento](./AC-TEM-001_CH04_4.4_Equipamiento.md)*  
*Siguiente sección: [§ 4.6 — Variables Críticas](./AC-TEM-001_CH04_4.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
