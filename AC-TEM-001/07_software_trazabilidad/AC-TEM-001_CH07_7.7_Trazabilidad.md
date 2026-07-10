<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.7_Trazabilidad.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.7 — Trazabilidad
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.7 — TRAZABILIDAD                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.7.1 | Criterios de Seguridad de la Información (21 CFR Part 11) |
| 7.7.2 | Control de Accesos y Firmas Criptográficas |
| 7.7.3 | Referencias |

---

## 7.7.1 Criterios de Seguridad de la Información (21 CFR Part 11)

La validez jurídica de los registros digitales se basa en el cumplimiento de la regulación **21 CFR Part 11**:

- **Registros Cerrados:** Los datos almacenados en el servidor local deben estar encriptados para evitar alteraciones directas desde el sistema operativo sin pasar por la aplicación MES.
- **Audit Trail Automatizado:** Toda creación, modificación o descarte de datos genera una entrada automática de auditoría indicando: usuario, timestamp exacto, valor antiguo, y valor nuevo.

---

## 7.7.2 Control de Accesos y Firmas Criptográficas

- **Autenticación Multifactor (MFA):** Requisito para todos los usuarios con permisos de modificación.
- **Firmas Digitales SHA-256:** Cada firma de liberación de lote por parte del departamento de control de calidad se sella criptográficamente combinando las credenciales del usuario, el ID del lote y el checksum de los datos asociados.

---

## 7.7.3 Referencias

1. FDA (2003). *Guidance for Industry: Part 11, Electronic Records; Electronic Signatures.* FDA.
2. ISO 27001:2013. *Information technology — Security techniques.* ISO.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. Date, C.J. (2003). *An Introduction to Database Systems.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.7 — TRAZABILIDAD
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.6 — Variables Críticas](./AC-TEM-001_CH07_7.6_Variables_Criticas.md)*  
*Siguiente sección: [§ 7.8 — Escalabilidad](./AC-TEM-001_CH07_7.8_Escalabilidad.md)*  
*Volver a: [Índice General](../README.md)*
