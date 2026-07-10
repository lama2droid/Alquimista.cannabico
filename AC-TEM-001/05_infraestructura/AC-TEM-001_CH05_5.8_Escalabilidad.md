<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH05_5.8_Escalabilidad.md
  Capítulo    : 05 — Ingeniería e Infraestructura
  Sección     : 5.8 — Escalabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 05 — INGENIERÍA E INFRAESTRUCTURA                                   ║
║  § 5.8 — ESCALABILIDAD                                                       ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 5.8.1 | Criterios de Expansión Modular Arquitectónica |
| 5.8.2 | Escalabilidad de Servicios Mecánicos Centrales |
| 5.8.3 | Referencias |

---

## 5.8.1 Criterios de Expansión Modular Arquitectónica

Para que una planta sea escalable sin interrumpir la operación de las salas limpias existentes, se debe diseñar bajo una topología de "espina dorsal" o pasillo técnico de distribución central. Las naves de procesamiento adicionales se acoplan lateralmente compartiendo el pasillo técnico de acometida de servicios.

---

## 5.8.2 Escalabilidad de Servicios Mecánicos Centrales

- **Sistemas de Frío/Calor Centrales (Chillers):** Se prefiere el uso de chillers modulares en paralelo. Aumentar la demanda frigorífica implica añadir módulos de enfriador a la bancada central, sin modificar las bombas primarias ni el tendido principal de cañerías de agua fría.
- **Aire de Recirculación Modular:** Cada sala limpia debe contar con su propia Unidad Manejadora de Aire (UMA) independiente conectada al circuito de agua fría central, evitando que fallas en una sala afecten el microclima de las demás.

---

## 5.8.3 Referencias

1. ASHRAE Handbook (2019). *HVAC Applications.*
2. ISO 14644-1. *Cleanrooms and associated controlled environments.* ISO.
3. European Commission (2022). *EU GMP Annex 1: Manufacture of Sterile Medicinal Products.*
4. Perry, R.H. and Green, D.W. (2007). *Perry's Chemical Engineers' Handbook.* McGraw-Hill.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 5.8 — ESCALABILIDAD
  CHAPTER 05 — INGENIERÍA E INFRAESTRUCTURA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 5.7 — Trazabilidad](./AC-TEM-001_CH05_5.7_Trazabilidad.md)*  
*Siguiente sección: [§ 5.9 — Casos de Ingeniería](./AC-TEM-001_CH05_5.9_Casos_Ingenieria.md)*  
*Volver a: [Índice General](../README.md)*
