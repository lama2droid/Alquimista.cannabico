<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.8_Escalabilidad.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.8 — Escalabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.8 — ESCALABILIDAD                                                       ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.8.1 | Arquitectura de Microservicios |
| 7.8.2 | Escalabilidad de Bases de Datos NoSQL y Cloud |
| 7.8.3 | Referencias |

---

## 7.8.1 Arquitectura de Microservicios

A medida que Alquimista Cannábico expande su capacidad o abre nuevas sucursales de cultivo, el monolito de software MES se divide en microservicios independientes montados en contenedores (ej. Docker/Kubernetes):
- Servicio de Identificación de Lotes.
- Servicio de Integración SCADA.
- Servicio de Reportes Analíticos.
Esto permite escalar la capacidad de cómputo de cada servicio de forma individual según el uso de la planta.

---

## 7.8.2 Escalabilidad de Bases de Datos NoSQL y Cloud

Para almacenar las grandes series de tiempo de telemetría de sensores SCADA (lecturas de T, HR, luz cada 10 segundos de cientos de sensores), se implementa una base de datos NoSQL híbrida optimizada para series temporales (ej. InfluxDB o AWS Timestream), aliviando de esta carga a la base de datos relacional PostgreSQL de trazabilidad.

---

## 7.8.3 Referencias

1. Date, C.J. (2003). *An Introduction to Database Systems.*
2. ISO 27001:2013. *Information technology — Security techniques.* ISO.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. FDA (2003). *Guidance for Industry: Part 11.* FDA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.8 — ESCALABILIDAD
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.7 — Trazabilidad](./AC-TEM-001_CH07_7.7_Trazabilidad.md)*  
*Siguiente sección: [§ 7.9 — Casos de Ingeniería](./AC-TEM-001_CH07_7.9_Casos_Ingenieria.md)*  
*Volver a: [Índice General](../README.md)*
