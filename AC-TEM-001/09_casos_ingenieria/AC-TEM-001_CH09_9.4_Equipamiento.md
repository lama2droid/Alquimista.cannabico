<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH09_9.4_Equipamiento.md
  Capítulo    : 09 — Casos de Ingeniería
  Sección     : 9.4 — Equipamiento
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 09 — CASOS DE INGENIERÍA                                            ║
║  § 9.4 — EQUIPAMIENTO                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 9.4.1 | Especificación de Equipos Principales en Casos de Estudio |
| 9.4.2 | Chiller de Enfriamiento de Agua Central y Bombas |
| 9.4.3 | Subestación Eléctrica y Sistema BESS de Respaldo |
| 9.4.4 | Referencias |

---

## 9.4.1 Especificación de Equipos Principales en Casos de Estudio

Los equipos especificados en el diseño de los casos de estudio representan el estándar industrial requerido:

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **CHI-CEN-01** | Chiller Central Enfriador de Agua Modular | Capacidad frigorífica (kW), refrigerante R410A, COP $\ge 3,5$ |
| **SUB-ELE-01** | Transformador y Subestación de Media Tensión | Potencia nominal (kVA), tensión primaria/secundaria |
| **BESS-LI-01** | Banco de Baterías de Respaldo LiFePO4 | Capacidad (kWh), ciclos útil a 80% DoD, potencia nominal |
| **BOM-RI-01**  | Bomba Multietapa Vertical de Fertirriego | Caudal (m³/h), altura manométrica TDH (m), acero inox |

---

## 9.4.2 Chiller de Enfriamiento de Agua Central y Bombas

El chiller central (`CHI-CEN-01`) se calcula para alimentar las unidades manejadoras de aire (UMA) de las salas limpias y los intercambiadores de placas de las salas de floración, disipando un calor total de **$150\text{ kW}$** frigoríficos bajo condiciones extremas de verano.

---

## 9.4.3 Subestación Eléctrica y System BESS de Respaldo

- **Subestación Eléctrica (`SUB-ELE-01`):** Acometida trifásica de 13,2 kV escalada a un transformador de 250 kVA para alimentar la iluminación LED y los chillers.
- **Banco BESS (`BESS-LI-01`):** Almacenamiento con baterías de litio de 120 kWh de capacidad para asegurar el suministro eléctrico continuo a los sistemas de control y automatización y al riego por un lapso de 6 horas en caso de falla de la red.

---

## 9.4.4 Referencias

1. IEC 60364. *Low-voltage electrical installations.*
2. ASHRAE Handbook (2019). *HVAC Applications.*
3. Perry, R.H. and Green, D.W. (2007). *Perry's Chemical Engineers' Handbook.*
4. ISO 13485:2016. *Medical devices — Quality management systems.* ISO.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 9.4 — EQUIPAMIENTO
  CHAPTER 09 — CASOS DE INGENIERÍA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 9.3 — Ingeniería](./AC-TEM-001_CH09_9.3_Ingenieria.md)*  
*Siguiente sección: [§ 9.5 — Automatización](./AC-TEM-001_CH09_9.5_Automatizacion.md)*  
*Volver a: [Índice General](../README.md)*
