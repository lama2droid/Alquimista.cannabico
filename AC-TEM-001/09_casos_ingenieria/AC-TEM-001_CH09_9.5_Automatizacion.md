<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH09_9.5_Automatizacion.md
  Capítulo    : 09 — Casos de Ingeniería
  Sección     : 9.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 09 — CASOS DE INGENIERÍA                                            ║
║  § 9.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 9.5.1 | Lógicas de Coordinación del Control de Planta |
| 9.5.2 | Integración del SCADA Climático con el MES de Trazabilidad |
| 9.5.3 | Enclavamientos Centrales del Sistema de Seguridad |
| 9.5.4 | Referencias |

---

## 9.5.1 Lógicas de Coordinación del Control de Planta

El sistema de control coordinado de la facilidad de referencia AC-REF-001 integra la climatización y el fertirriego bajo una plataforma jerárquica de automatización:

| Variable Coordinada | Sensor del Lazo | Actuador / Comando | Lógica de Integración |
|---|---|---|---|
| **Riego Dinámico por Radiación**| Piranómetro exterior | Electroválvula de fertirriego | Activa pulsos de riego al acumular $150\text{ J/cm}^2$ |
| **Recuperación de Agua Condensada**| Sensor de nivel de depósito UMA| Bomba de retorno a filtración | Retorna el agua de condensación a la ósmosis inversa |

---

## 9.5.2 Integración del SCADA Climático con el MES de Trazabilidad

Los datos históricos del clima (temperatura, HR y VPD promedio por hora de cada sala) se asocian digitalmente al lote en el MES. Esto permite al departamento de aseguramiento de calidad verificar retrospectivamente si el lote sufrió estrés térmico durante la fase de floración antes de autorizar su liberación a empaque.

---

## 9.5.3 Enclavamientos Centrales del Sistema de Seguridad

Se programa un lazo de enclavamiento de seguridad general en el PLC de seguridad: ante una falla de caudal de aire en los conductos de extracción de la sala de floración (confirmado por interruptores de flujo de aire), el PLC apaga automáticamente las luminarias LED de 480W para evitar el sobrecalentamiento local del dosel y mitigar el riesgo de incendio forestal o estructural.

---

## 9.5.4 Referencias

1. ISA-95. *Enterprise-Control System Integration.*
2. ISO 16484-3. *Building automation and control systems (BACS).* ISO.
3. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
4. ISPE (2008). *GAMP 5: A Risk-Based Approach.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 9.5 — AUTOMATIZACIÓN
  CHAPTER 09 — CASOS DE INGENIERÍA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 9.4 — Equipamiento](./AC-TEM-001_CH09_9.4_Equipamiento.md)*  
*Siguiente sección: [§ 9.6 — Variables Críticas](./AC-TEM-001_CH09_9.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
