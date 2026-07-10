<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.3_Ingenieria.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.3 — Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.3 — INGENIERÍA                                                          ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.3.1 | Diseño de la Estructura de Base de Datos |
| 7.3.2 | Integración MES-SCADA y Adquisición de Datos |
| 7.3.3 | Protocolo de Respaldos y Recuperación ante Desastres (DRP) |
| 7.3.4 | Referencias |

---

## 7.3.1 Diseño de la Estructura de Base de Datos

El diseño del esquema de base de datos se orienta a capturar la genealogía física. El modelo de entidad-relación (ERD) debe contemplar la trazabilidad en cascada:

```
  [ LOTE DE GENÉTICA ] ──> Clave primaria única (UUID)
         │
         ▼ (1:N)
  [ LOTE DE CULTIVO ] ───> Relaciona variables climáticas promedio SCADA
         │
         ▼ (1:N)
  [ LOTE DE COSECHA ] ───> Peso fresco, peso seco, ID secadero
         │
         ▼ (1:N)
  [ LOTE DE EXTRACTO ] ──> Análisis analítico HPLC de potencia
```

---

## 7.3.2 Integración MES-SCADA y Adquisición de Datos

La adquisición de datos climáticos e hidráulicos en bypass se gestiona mediante un conector OPC-UA en el servidor MES, el cual suscribe de forma asíncrona a los tags de los PLCs de climatización e iluminación, insertando los promedios horarios en la base de datos SQL sin saturar la red con lecturas en milisegundos.

---

## 7.3.3 Protocolo de Respaldos y Recuperación ante Desastres (DRP)

Se establece un protocolo automático de backups:
- Backup incremental cada 1 hora en almacenamiento local NAS redundante (RAID 5).
- Backup completo diario encriptado (AES-256) subido a un bucket de almacenamiento seguro AWS S3 en una región geográfica diferente.

---

## 7.3.4 Referencias

1. Date, C.J. (2003). *An Introduction to Database Systems.*
2. ISO 27001:2013. *Information technology — Security techniques.* ISO.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. FDA (2003). *Guidance for Industry: Part 11.* FDA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.3 — INGENIERÍA
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.2 — Conceptos Fundamentales](./AC-TEM-001_CH07_7.2_Conceptos_Fundamentales.md)*  
*Siguiente sección: [§ 7.4 — Equipamiento](./AC-TEM-001_CH07_7.4_Equipamiento.md)*  
*Volver a: [Índice General](../README.md)*
