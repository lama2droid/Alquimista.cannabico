<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.4_Equipamiento.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.4 — Equipamiento
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.4 — EQUIPAMIENTO                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.4.1 | Especificación de Equipamiento de Control Industrial |
| 6.4.2 | Controladores PLC Siemens S7-1500 |
| 6.4.3 | Paneles HMI Confort y Módulos de E/S Periféricos |
| 6.4.4 | Referencias |

---

## 6.4.1 Especificación de Equipamiento de Control Industrial

La fiabilidad operativa exige el uso exclusivo de componentes industriales probados y con soporte a largo plazo:

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **PLC-CPU-01** | Autómata Programable Siemens S7-1500 | Memoria de trabajo, puertos PROFINET (PN/DP), modularidad |
| **HMI-PAN-01** | Panel de Operador Táctil Confort TP700 | Pantalla TFT de 7", comunicación industrial PROFINET |
| **ET-REM-01**  | Periferia Descentralizada ET 200SP | Protocolo PROFINET, densidad de canales de E/S, borne a tornillo |
| **SWI-IND-01** | Switch Industrial Administrado | Puertos RJ45/Fibra, soporte de MRP, montaje riel DIN |

---

## 6.4.2 Controladores PLC Siemens S7-1500

El PLC Siemens S7-1500 (`PLC-CPU-01`) actúa como el cerebro de automatización de la planta. Con capacidad para procesar instrucciones en microsegundos, gestiona los algoritmos de control de clima e irrigación de múltiples salas de cultivo y procesamiento de forma coordinada, registrando diagnósticos de hardware internos automáticamente.

---

## 6.4.3 Paneles HMI Confort y Módulos de E/S Periféricos

- **Panel HMI (`HMI-PAN-01`):** Permite a los operadores ajustar consignas de pH, ver alarmas activas y forzar el funcionamiento manual de bombas de forma local en la sala.
- **ET 200SP Periferia Descentralizada (`ET-REM-01`):** Montada en armarios secundarios en cada sala de cultivo para conectar los sensores locales de T/HR, CE y goteros de riego, reduciendo la cantidad de cableado directo hacia el tablero eléctrico central.

---

## 6.4.4 Referencias

1. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
2. IEC 61131-3:2013. *Programmable controllers.* IEC.
3. ISA-5.1. *Instrumentation Symbols.* ISA.
4. ISO 13485:2016. *Medical devices — Quality management systems.* ISO.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.4 — EQUIPAMIENTO
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.3 — Ingeniería](./AC-TEM-001_CH06_6.3_Ingenieria.md)*  
*Siguiente sección: [§ 6.5 — Automatización](./AC-TEM-001_CH06_6.5_Automatizacion.md)*  
*Volver a: [Índice General](../README.md)*
