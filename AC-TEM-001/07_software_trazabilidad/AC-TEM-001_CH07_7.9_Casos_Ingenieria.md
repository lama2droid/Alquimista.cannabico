<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.9_Casos_Ingenieria.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.9 — Casos de Ingeniería
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.9 — CASOS DE INGENIERÍA                                                 ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.9.1 | AC-CASE-SOFT-01: Esquema SQL de Relación de Trazabilidad |
| 7.9.2 | Definición de Tablas DDL (Data Definition Language) |
| 7.9.3 | Consultas SQL de Trazabilidad Genealógica |
| 7.9.4 | Referencias |

---

## 7.9.1 AC-CASE-SOFT-01: Esquema SQL de Relación de Trazabilidad

**Objetivo:** Diseñar la estructura relacional de la base de datos SQL para registrar la genealogía desde la planta madre, pasando por los lotes de cultivo y finalizando en el lote de cosecha de inflorescencias.

---

## 7.9.2 Definición de Tablas DDL (Data Definition Language)

```sql
  CREATE TABLE tbl_plantas_madre (
      madre_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      codigo_genetica VARCHAR(10) NOT NULL,
      fecha_ingreso TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
      historial_sanitario_ok BOOLEAN DEFAULT TRUE
  );

  CREATE TABLE tbl_lotes_cultivo (
      lote_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      madre_id UUID REFERENCES tbl_plantas_madre(madre_id),
      cantidad_clones INT NOT NULL,
      fecha_inicio TIMESTAMP NOT NULL
  );

  CREATE TABLE tbl_lotes_cosecha (
      cosecha_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      lote_id UUID REFERENCES tbl_lotes_cultivo(lote_id),
      peso_fresco_g NUMERIC(8, 2) NOT NULL,
      peso_seco_g NUMERIC(8, 2) NOT NULL,
      fecha_cosecha TIMESTAMP NOT NULL
  );
```

---

## 7.9.3 Consultas SQL de Trazabilidad Genealógica

Para obtener el pedigrí completo y el ratio de merma de secado de un lote de cosecha:

```sql
  SELECT c.cosecha_id, c.peso_fresco_g, c.peso_seco_g, 
         (c.peso_fresco_g / c.peso_seco_g) as ratio_secado,
         lc.lote_id, pm.codigo_genetica
  FROM tbl_lotes_cosecha c
  JOIN tbl_lotes_cultivo lc ON c.lote_id = lc.lote_id
  JOIN tbl_plantas_madre pm ON lc.madre_id = pm.madre_id
  WHERE c.cosecha_id = 'c3b07384-d113-48cf-810b-8cf9d743f8b9';
```

---

## 7.9.4 Referencias

1. Date, C.J. (2003). *An Introduction to Database Systems.*
2. ISO 27001:2013. *Information technology — Security.* ISO.
3. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
4. FDA (2003). *Guidance for Industry: Part 11.* FDA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.9 — CASOS DE INGENIERÍA
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.8 — Escalabilidad](./AC-TEM-001_CH07_7.8_Escalabilidad.md)*  
*Siguiente sección: [§ 7.10 — Referencias](./AC-TEM-001_CH07_7.10_Referencias.md)*  
*Volver a: [Índice General](../README.md)*
