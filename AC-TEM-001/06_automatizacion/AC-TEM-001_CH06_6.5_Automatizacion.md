<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.5_Automatizacion.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.5.1 | Lógicas de Programación del Controlador (LAD y SCL) |
| 6.5.2 | Algoritmo de Histeresis y PID de Temperatura de Sala |
| 6.5.3 | Gestión de Alarmas e Interfaz HMI/SCADA |
| 6.5.4 | Referencias |

---

## 6.5.1 Lógicas de Programación del Controlador (LAD y SCL)

La programación en el PLC Siemens se realiza siguiendo la norma **IEC 61131-3** combinando dos lenguajes principales:
- **Diagrama de Contactos (LAD / Ladder):** Utilizado para la lógica de interbloqueos, seguridades de motores y activación secuencial de electroválvulas de riego.
- **Texto Estructurado (SCL / Structured Control Language):** Utilizado para algoritmos de cálculo matemático, escalado de señales analógicas y el lazo del algoritmo PID de dosificación de ácido.

---

## 6.5.2 Algoritmo de Histeresis y PID de Temperatura de Sala

El control térmico de precisión se implementa en SCL en el bloque de organización cíclica `OB30` (interrupción de tiempo de 100 ms) para asegurar la precisión temporal:

```scl
  // Escalado de señal analógica de temperatura (4-20 mA)
  #rTempCurrent := SCALE_ANALOG(in_raw := #iTempRaw, in_min := 0.0, in_max := 50.0);

  // Lazo PID de control del flujo de agua helada
  #PID_Temp(setpoint := #rTempSetpoint,
            process_value := #rTempCurrent,
            manual_mode := #bTempManual,
            output_value => #rOutputChiller);
```

---

## 6.5.3 Gestión de Alarmas e Interfaz HMI/SCADA

El software SCADA (WinCC Professional) debe clasificar las alarmas según el estándar ISA-18.2:
- **Prioridad 1 (Crítica):** Desvío de pH de riego o falla de extracción de aire. Requiere parada automática y alerta al operador.
- **Prioridad 2 (Advertencia):** Desvío menor de T o HR.
- **Prioridad 3 (Mensaje):** Eventos normales de proceso (ej. fin de ciclo de riego).

---

## 6.5.4 Referencias

1. ISA-18.2-2016. *Management of Alarm Systems for the Process Industries.* International Society of Automation.
2. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
3. IEC 61131-3:2013. *Programmable controllers.* IEC.
4. Astrom, K.J. and Hagglund, T. (2006). *Advanced PID Control.* ISA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.5 — AUTOMATIZACIÓN
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.4 — Equipamiento](./AC-TEM-001_CH06_6.4_Equipamiento.md)*  
*Siguiente sección: [§ 6.6 — Variables Críticas](./AC-TEM-001_CH06_6.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
