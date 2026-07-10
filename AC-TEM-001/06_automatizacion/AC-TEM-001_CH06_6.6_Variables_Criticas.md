<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.6_Variables_Criticas.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.6 — Variables Críticas
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.6 — VARIABLES CRÍTICAS                                                  ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.6.1 | Determinación de Variables Críticas de Control e Instrumentación |
| 6.6.2 | Tabla de Variables Críticas de Automatización |
| 6.6.3 | Métodos de Control Analítico |
| 6.6.4 | Referencias |

---

## 6.6.1 Determinación de Variables Críticas de Control e Instrumentación

El correcto funcionamiento de la planta automatizada depende de la estabilidad temporal del controlador y la integridad física de las redes de comunicación industrial.

---

## 6.6.2 Tabla de Variables Críticas de Automatización

| Variable | Fase / Proceso | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **Tiempo de Ciclo PLC** | Operación | $\le 10\text{ ms}$ | $> 25\text{ ms}$ | Retraso en la respuesta de lazos de control críticos |
| **Pérdida de Paquetes** | Red PROFINET | 0,0 % | $> 0,5\text{ \%}$ | Caída intermitente de periferias, error de lectura |
| **Tiempo de Barrido PID**| OB30 interrupción | $100\text{ ms}$ (fijo) | $\pm 10\text{ ms}$ | Desestabilización matemática del lazo de pH/T |
| **Corriente Lazo** | Sensores analógicos| $4,0$ a $20,0\text{ mA}$| $< 3,8\ /\ > 20,2\text{ mA}$| Sensor roto, cortocircuito, lectura errónea |

---

## 6.6.3 Métodos de Control Analítico

- **Monitoreo del Tiempo de Ciclo de la CPU:** Configuración de alarmas de *watchdog* (perro guardián) en TIA Portal para forzar la parada segura del PLC si el tiempo de ejecución supera los 50 ms.
- **Pruebas de Continuidad de Red (Ping y Jitter):** Análisis estadístico del tráfico PROFINET mediante software de diagnóstico de red industrial.

---

## 6.6.4 Referencias

1. Siemens AG (2020). *SIMATIC S7-1500 System Manual.*
2. IEC 61131-3:2013. *Programmable controllers.* IEC.
3. ISA-18.2. *Management of Alarm Systems.* ISA.
4. Astrom, K.J. and Hagglund, T. (2006). *Advanced PID Control.* ISA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.6 — VARIABLES CRÍTICAS
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.5 — Automatización](./AC-TEM-001_CH06_6.5_Automatizacion.md)*  
*Siguiente sección: [§ 6.7 — Trazabilidad](./AC-TEM-001_CH06_6.7_Trazabilidad.md)*  
*Volver a: [Índice General](../README.md)*
