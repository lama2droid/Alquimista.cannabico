<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH05_5.5_Automatizacion.md
  Capítulo    : 05 — Ingeniería e Infraestructura
  Sección     : 5.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 05 — INGENIERÍA E INFRAESTRUCTURA                                   ║
║  § 5.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 5.5.1 | Lógica del Building Management System (BMS) |
| 5.5.2 | Control de Presión en Cascada Automatizado |
| 5.5.3 | Enclavamientos de Seguridad y Monitoreo Ambiental |
| 5.5.4 | Referencias |

---

## 5.5.1 Lógica del Building Management System (BMS)

El BMS gestiona y centraliza los servicios de climatización y energía de la planta de producción in vitro y procesamiento:

| Variable | Sensor | Actuador | Nivel de Automatización |
|---|---|---|:---:|
| **Presión de Sala** | Transductor de presión diferencial | Damper motorizado / VFD ventilador | ✓ Avanzado |
| **Temperatura del Aire** | Sensor NTC de ducto | Válvula moduladora agua helada (Chiller) | ✓ Rutinario |
| **Iluminación Pasillos** | Detector de movimiento / Sensor óptico| Interruptores relés PLC | ✓ Rutinario |

---

## 5.5.2 Control de Presión en Cascada Automatizado

El BMS mantiene el perfil de presiones en cascada mediante un algoritmo PID que varía la frecuencia de giro del motor del extractor y del inyector de aire. Ante la apertura de una puerta de esclusa, el sistema compensa instantáneamente la caída de presión aumentando el caudal de inyección de aire para evitar flujos inversos de aire contaminante.

---

## 5.5.3 Enclavamientos de Seguridad y Monitoreo Ambiental

- **Lazo de Incendio:** Al activarse la alarma de incendio de planta, el BMS desconecta de forma inmediata los inyectores de aire de climatización y cierra los dampers cortafuegos en los conductos para evitar la dispersión de humo por las salas, al tiempo que libera las cerraduras electromagnéticas de las puertas de esclusas para permitir la evacuación segura del personal.

---

## 5.5.4 Referencias

1. ISO 16484-3. *Building automation and control systems (BACS).* ISO.
2. ISA-88: *Batch Control.*
3. European Commission (2022). *EU GMP Annex 1: Manufacture of Sterile Medicinal Products.*
4. NFPA 72: *National Fire Alarm and Signaling Code.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 5.5 — AUTOMATIZACIÓN
  CHAPTER 05 — INGENIERÍA E INFRAESTRUCTURA // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 5.4 — Equipamiento](./AC-TEM-001_CH05_5.4_Equipamiento.md)*  
*Siguiente sección: [§ 5.6 — Variables Críticas](./AC-TEM-001_CH05_5.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
