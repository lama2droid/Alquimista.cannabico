<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.6_Variables_Criticas.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.6 — Variables Críticas
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.6 — VARIABLES CRÍTICAS                                                  ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.6.1 | Determinación de Variables Críticas de Software y Bases de Datos |
| 6.6.2 | Tabla de Variables Críticas de Sistemas |
| 6.6.3 | Métodos de Control Analítico |
| 6.6.4 | Referencias |

---

## 7.6.1 Determinación de Variables Críticas de Software y Bases de Datos

El mantenimiento de la integridad referencial y temporal del sistema de datos es mandatorio para cumplir con la regulación de liberación de lotes grado GMP.

---

## 7.6.2 Tabla de Variables Críticas de Sistemas

| Variable | Fase / Proceso | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **Latencia Query** | Base de Datos | $\le 100\text{ ms}$ | $> 500\text{ ms}$ | Lentitud en la lectura de terminales de mano |
| **Disponibilidad** | Servidor local | $\ge 99,9$ % | $< 99,0$ % | Parada de registros operativos, pérdida de trazabilidad |
| **Tiempo de Backup** | Respaldo diario | $< 30\text{ minutos}$ | $> 60\text{ minutos}$ | Sobrecarga de red durante horarios de operación |
| **Errores de API** | API REST | $0,0$ % | $> 0,1\text{ \%}$ | Fallas de sincronización MES-ERP o regulatorios |

---

## 7.6.3 Métodos de Control Analítico

- **Monitoreo de Salud de la CPU y Memoria de Servidores:** Herramientas automáticas de monitoreo (ej. Prometheus/Grafana) con alertas vía e-mail/SMS al departamento de TI ante sobrecargas del servidor de base de datos.
- **Auditoría Trimestral de Restauración de Backups:** Protocolo de validación semestral donde se restaura un backup aleatorio en un servidor de prueba para verificar la integridad de los datos restaurados.

---

## 7.6.4 Referencias

1. ISO 27001:2013. *Information technology — Security.* ISO.
2. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
3. FDA (2003). *Guidance for Industry: Part 11.* FDA.
4. Date, C.J. (2003). *An Introduction to Database Systems.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.6 — VARIABLES CRÍTICAS
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.5 — Automatización](./AC-TEM-001_CH07_7.5_Automatizacion.md)*  
*Siguiente sección: [§ 7.7 — Trazabilidad](./AC-TEM-001_CH07_7.7_Trazabilidad.md)*  
*Volver a: [Índice General](../README.md)*
