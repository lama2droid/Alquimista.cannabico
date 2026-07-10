<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.3_Ingenieria.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.3 — Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.3 — INGENIERÍA                                                          ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.3.1 | Diseño de la Topología de Red de Control |
| 6.3.2 | Esquemas de Lazo de Instrumentación y Canalizaciones |
| 6.3.3 | Arquitectura del Tablero de Control y Protecciones |
| 6.3.4 | Referencias |

---

## 6.3.1 Diseño de la Topología de Red de Control

La topología de red en Alquimista Cannábico se estructura en anillo lógico mediante switches industriales administrados con protocolo MRP (Media Redundancy Protocol). Esto permite que, ante el corte accidental de un cable de red PROFINET en la instalación, la comunicación de control continúe a través del camino alternativo en menos de $50\text{ ms}$, evitando la parada de bombas o descontrol de climatizadores.

---

## 6.3.2 Esquemas de Lazo de Instrumentación y Canalizaciones

Los esquemas de lazo se dibujan siguiendo la norma ISA-5.1. El tendido de cables de control analógicos de 4-20 mA debe realizarse mediante canalizaciones blindadas de acero galvanizado separadas de los cables de potencia eléctrica ($220/380\text{ V}$) por una distancia mínima de 30 cm para evitar inducciones de corrientes parásitas y ruido de alta frecuencia provocado por los drivers LED o variadores de frecuencia.

---

## 6.3.3 Arquitectura del Tablero de Control y Protecciones

El tablero del PLC debe diseñarse considerando:
- Alimentación estabilizada de $24\text{ VCC}$ provista de módulo de redundancia de fuentes de alimentación.
- Protección fusible independiente para cada canal de salida del PLC.
- Uso de relés de acoplamiento galvánico para aislar físicamente las salidas a relé/transistor del PLC de los circuitos de potencia de electroválvulas y motores.

---

## 6.3.4 Referencias

1. IEC 60364-4. *Low-voltage electrical installations — Protection for safety.* IEC.
2. ISA-5.1-2009. *Instrumentation Symbols and Identification.* ISA.
3. IEEE Standard 519. *IEEE Recommended Practice.*
4. TIA/EIA-568. *Commercial Building Telecommunications Cabling Standard.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.3 — INGENIERÍA
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.2 — Conceptos Fundamentales](./AC-TEM-001_CH06_6.2_Conceptos_Fundamentales.md)*  
*Siguiente sección: [§ 6.4 — Equipamiento](./AC-TEM-001_CH06_6.4_Equipamiento.md)*  
*Volver a: [Índice General](../README.md)*
