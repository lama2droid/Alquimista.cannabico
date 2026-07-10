<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.2_Conceptos_Fundamentales.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.2 — Conceptos Fundamentales
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.2 — CONCEPTOS FUNDAMENTALES                                             ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.2.1 | Arquitectura de Base de Datos Relacionales (SQL) |
| 7.2.2 | Firma Digital e Inmutabilidad de Registros |
| 7.2.3 | Protocolo API REST e Interoperabilidad |
| 7.2.4 | Referencias |

---

## 7.2.1 Arquitectura de Base de Datos Relacionales (SQL)

La consistencia referencial de la información se modela en bases de datos relacionales SQL (ej. PostgreSQL). El modelo debe asegurar mediante restricciones de clave externa (*foreign keys*) que no puedan existir registros de cosechas desvinculados de un lote de cultivo previo, o aplicaciones de fitofármacos sin un operario registrado en el sistema.

---

## 7.2.2 Firma Digital e Inmutabilidad de Registros

- **Inmutabilidad (Audit Trail):** El sistema prohíbe el borrado físico (`DELETE`) de registros. Las modificaciones generan una nueva fila en una tabla espejo de auditoría con la firma criptográfica (SHA-256) del cambio anterior, creando una cadena inalterable.
- **Firma Electrónica:** Vinculación inequívoca del usuario mediante token digital de acceso único para la firma de liberaciones de lote.

---

## 7.2.3 Protocolo API REST e Interoperabilidad

La comunicación entre el MES de planta, el software ERP de logística y los servidores de los entes reguladores de control de estupefacientes se gestiona a través de una API REST protegida por cifrado SSL/TLS. Los intercambios de datos se estructuran en formato JSON estandarizado.

---

## 7.2.4 Referencias

1. Date, C.J. (2003). *An Introduction to Database Systems.* Addison-Wesley.
2. FDA (2003). *Guidance for Industry: Part 11.* FDA.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. ISO 27001:2013. *Information technology — Security techniques — Information security management systems.* ISO.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.2 — CONCEPTOS FUNDAMENTALES
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.1 — Introducción](./AC-TEM-001_CH07_7.1_Introduccion.md)*  
*Siguiente sección: [§ 7.3 — Ingeniería](./AC-TEM-001_CH07_7.3_Ingenieria.md)*  
*Volver a: [Índice General](../README.md)*
