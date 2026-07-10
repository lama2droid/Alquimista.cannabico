<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.8_Escalabilidad.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.8 — Escalabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.8 — ESCALABILIDAD                                                       ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.8.1 | Redes de E/S Distribuidas y Descentralizadas |
| 6.8.2 | Modulación y Flexibilidad del Software PLC |
| 6.8.3 | Referencias |

---

## 6.8.1 Redes de E/S Distribuidas y Descentralizadas

El crecimiento de la instalación agrícola o industrial se basa en la descentralización de señales. En lugar de tender cañerías eléctricas analógicas hasta la CPU principal del PLC, se instalan racks periféricos de Siemens **ET 200SP** en cada nueva sala o nave. La comunicación de todas las señales analógicas y digitales de la nueva sala se realiza por medio de un único cable de red PROFINET en anillo, minimizando costos de instalación y flexibilizando las modificaciones físicas.

---

## 6.8.2 Modulación y Flexibilidad del Software PLC

El software del PLC se programa utilizando **Bloques de Función (FB)** parametrizados e independientes para cada unidad de equipo (ej. un FB genérico para control de bomba, otro FB para válvula solenoide, y otro FB para lazo PID). Añadir una nueva válvula al sistema de fertirriego no requiere reescribir código; simplemente se crea una nueva instancia del FB asociándole los tags de E/S de la nueva dirección física.

---

## 6.8.3 Referencias

1. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
2. IEC 61158: *Industrial communication networks.* IEC.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. ISO 9001:2015. *Quality management systems.* ISO.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.8 — ESCALABILIDAD
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.7 — Trazabilidad](./AC-TEM-001_CH06_6.7_Trazabilidad.md)*  
*Siguiente sección: [§ 6.9 — Casos de Ingeniería](./AC-TEM-001_CH06_6.9_Casos_Ingenieria.md)*  
*Volver a: [Índice General](../README.md)*
