<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.9_Casos_Ingenieria.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.9 — Casos de Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.9 — CASOS DE INGENIERÍA                                                 ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.9.1 | AC-CASE-AUTO-01: Lazo de Control PID de Dosificación de Ácido |
| 6.9.2 | Algoritmo SCL de Dosificación Proporcional |
| 6.9.3 | Criterios de Sintonización del Lazo PID |
| 6.9.4 | Referencias |

---

## 6.9.1 AC-CASE-AUTO-01: Lazo de Control PID de Dosificación de Ácido

**Objetivo:** Desarrollar la lógica de control, el código en SCL y los parámetros de sintonización del lazo PID para la dosificación automática de ácido fosfórico al 10% mediante una bomba peristáltica dosificadora con el fin de estabilizar el pH de la solución de riego en **$6,0 \pm 0,1$** en la línea de fertirriego.

---

## 6.9.2 Algoritmo SCL de Dosificación Proporcional

El bloque de control del lazo se ejecuta en el bloque de interrupción cíclica `OB30`:

```scl
  // Lógica del cálculo del error de pH
  #rPHError := #rPHSetpoint - #rPHMeasured;

  // Lazo PID invertido (al inyectar ácido, el pH disminuye)
  #PID_PH(setpoint := #rPHSetpoint,
          process_value := #rPHMeasured,
          manual_mode := #bPHManual,
          gain := -1.2,                // Ganancia negativa
          integration_time := T#45s,   // Tiempo de acción integral
          derivative_time := T#5s,     // Tiempo derivativo
          output_value => #rOutputPeristaltic); // Frecuencia de inyección (Hz)
```

---

## 6.9.3 Criterios de Sintonización del Lazo PID

Debido al retardo de transporte (el tiempo que tarda la gota de ácido en recorrer la tubería desde el punto de inyección hasta el sensor de pH en bypass), se debe sintonizar el lazo con una ganancia proporcional baja ($K_p = -1,2$) y una constante de tiempo integral prolongada ($T_i = 45\text{ s}$). Esto evita la sobreoscilación (*hunting* de pH), estabilizando la lectura en un lapso inferior a 90 segundos.

---

## 6.9.4 Referencias

1. Astrom, K.J. and Hagglund, T. (2006). *Advanced PID Control.* ISA.
2. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
3. ISA-5.1. *Instrumentation Symbols.* ISA.
4. ISPE (2008). *GAMP 5: A Risk-Based Approach.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.9 — CASOS DE INGENIERÍA
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.8 — Escalabilidad](./AC-TEM-001_CH06_6.8_Escalabilidad.md)*  
*Siguiente sección: [§ 6.10 — Referencias](./AC-TEM-001_CH06_6.10_Referencias.md)*  
*Volver a: [Índice General](../README.md)*
