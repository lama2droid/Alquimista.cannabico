<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.5_Automatizacion.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.5.1 | Lógica de Transmisión Automática por OPC-UA |
| 7.5.2 | Control de Búfer Local en Pérdida de Conexión |
| 7.5.3 | Lazo de Comunicación en Tiempo Real SCADA-MES |
| 7.5.4 | Referencias |

---

## 7.5.1 Lógica de Transmisión Automática por OPC-UA

El servidor OPC-UA del PLC transmite de forma estructurada las variables de proceso al MES:

| Evento de Control | Variable de Control | Disparador (Trigger) | Registro Generado |
|---|---|---|---|
| **Riego Completado** | Volumen inyectado, pH, CE | Flanco de bajada de bomba de riego | Fila en base de datos de riego |
| **Cambio de Turno** | Temperatura promedio, HR promedio | Fin de fotoperíodo diario | Fila en base de datos de clima |

---

## 7.5.2 Control de Búfer Local en Pérdida de Conexión

Si el servidor central de base de datos no responde debido a fallas de red, el PLC almacena las lecturas de los sensores en un búfer de memoria cíclico local (*FIFO queue*). Al restablecerse la comunicación, el sistema sincroniza automáticamente las lecturas históricas pendientes de forma ordenada por timestamp, evitando la pérdida de registros del lote.

---

## 7.5.3 Lazo de Comunicación en Tiempo Real SCADA-MES

La comunicación en tiempo real utiliza sockets TCP persistentes para actualizar las HMI de las salas en menos de 500 ms con los cambios de estado de lotes autorizados por el departamento de Control de Calidad en la oficina central.

---

## 7.5.4 Referencias

1. ISA-95. *Enterprise-Control System Integration.* International Society of Automation.
2. OPC Unified Architecture (OPC UA) Specifications.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. ISO 27001:2013. *Information technology — Security.* ISO.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.5 — AUTOMATIZACIÓN
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.4 — Equipamiento](./AC-TEM-001_CH07_7.4_Equipamiento.md)*  
*Siguiente sección: [§ 7.6 — Variables Críticas](./AC-TEM-001_CH07_7.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
