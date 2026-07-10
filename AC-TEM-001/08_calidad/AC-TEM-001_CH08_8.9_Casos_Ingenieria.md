<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH08_8.9_Casos_Ingenieria.md
  Capítulo    : 08 — Calidad
  Sección     : 8.9 — Casos de Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 08 — CALIDAD                                                        ║
║  § 8.9 — CASOS DE INGENIERÍA                                                 ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 8.9.1 | AC-CASE-QUAL-01: Gestión de Desvío por Falla de Climatización |
| 8.9.2 | Flujo de Análisis de Desvío e Impacto en Lote |
| 8.9.3 | Plan de Acción Correctiva y Preventiva (CAPA) |
| 8.9.4 | Referencias |

---

## 8.9.1 AC-CASE-QUAL-01: Gestión de Desvío por Falla de Climatización

**Objetivo:** Desarrollar el protocolo sistemático de aseguramiento de calidad (QA) y el flujo de trabajo de no conformidad tras detectarse una falla mecánica en el climatizador de la sala de floración `AC-REF-001` que causó un aumento de temperatura a **33 °C durante 4 horas** continuas en la semana 7 de floración.

---

## 8.9.2 Flujo de Análisis de Desvío e Impacto en Lote

1. **Apertura de No Conformidad:** El sistema SCADA registra el desvío y QA abre el registro único `NCR-2026-089`.
2. **Evaluación de Impacto Fitoquímico (Riesgo):** La temperatura de 33 °C excede el límite crítico superior ($28$ °C).
   - **Riesgo:** Pérdida y evaporación de monoterpenos volátiles (mirceno, limoneno).
   - **Medidas:** Se retiene el lote y se extrae una muestra foliar representativa inmediata para análisis por HPLC (cannabinoides) y GC-MS (terpenos).

---

## 8.9.3 Plan de Acción Correctiva y Preventiva (CAPA)

- **Acción Correctiva:** El análisis GC-MS confirma una merma del 12% en el contenido de mirceno foliar en comparación con el promedio histórico, pero el perfil de cannabinoides THCA/CBDA permanece dentro de la tolerancia de diseño. Se autoriza la liberación del lote con la anotación correspondiente de desvío en el Batch Record para su posterior extracción industrial (no apto para Flor Premium).
- **Acción Preventiva:** Programación en el BMS de un enclavamiento automático que envíe alertas preventivas vía SMS al técnico de mantenimiento si la temperatura supera los 27 °C por más de 15 minutos continuos, previniendo fallas mecánicas catastróficas.

---

## 8.9.4 Referencias

1. ICH (2005). *ICH Guideline Q9: Quality Risk Management.*
2. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
3. European Commission (2022). *EU GMP Annex 15: Qualification and Validation.*
4. FDA (2006). *Guidance for Industry: Quality Systems Approach to CGMP Regulations.* FDA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 8.9 — CASOS DE INGENIERÍA
  CHAPTER 08 — CALIDAD // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 8.8 — Escalabilidad](./AC-TEM-001_CH08_8.8_Escalabilidad.md)*  
*Siguiente sección: [§ 8.10 — Referencias](./AC-TEM-001_CH08_8.10_Referencias.md)*  
*Volver a: [Índice General](../README.md)*
