<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.7_Trazabilidad.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.7 — Trazabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.7 — TRAZABILIDAD                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.7.1 | Gestión de Cambios de Software (MOC) en TIA Portal |
| 6.7.2 | Calibración y Trazabilidad de Instrumentos de Campo |
| 6.7.3 | Referencias |

---

## 6.7.1 Gestión de Cambios de Software (MOC) en TIA Portal

El cumplimiento de las guías GAMP 5 exige la trazabilidad completa del código de programación del PLC para evitar modificaciones no autorizadas en los lazos de control críticos de temperatura y pH:

- **Firmas de Software:** Cada versión cargada en el PLC genera una firma checksum (SHA-256) única. Este identificador se registra en el libro de control de cambios de planta.
- **Auditoría de Accesos (Audit Trail):** El servidor SCADA registra de forma automática el usuario, la fecha y el bloque modificado en cada sesión de mantenimiento.

---

## 6.7.2 Calibración y Trazabilidad de Instrumentos de Campo

Los transmisores de pH y CE de fertirriego deben calibrarse de forma semanal utilizando soluciones patrón (buffers de pH 4,01, 7,01 y CE de 1,413 mS/cm). Los resultados de desvío e inclinación de la pendiente (*slope*) se guardan digitalmente y son requisito para la liberación de los lotes fertirrigados.

---

## 6.7.3 Referencias

1. ISPE (2008). *GAMP 5: A Risk-Based Approach to Compliant GxP Computerized Systems.* International Society for Pharmaceutical Engineering.
2. ISO 9001:2015. *Quality management systems — Requirements.* ISO.
3. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
4. IEC 61131-3:2013. *Programmable controllers.* IEC.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.7 — TRAZABILIDAD
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.6 — Variables Críticas](./AC-TEM-001_CH06_6.6_Variables_Criticas.md)*  
*Siguiente sección: [§ 6.8 — Escalabilidad](./AC-TEM-001_CH06_6.8_Escalabilidad.md)*  
*Volver a: [Índice General](../README.md)*
