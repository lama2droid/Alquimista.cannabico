<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH07_7.4_Equipamiento.md
  Capítulo    : 07 — Software y Trazabilidad
  Sección     : 7.4 — Equipamiento
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD                                        ║
║  § 7.4 — EQUIPAMIENTO                                                        ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 7.4.1 | Equipamiento Informático y Servidores de Planta |
| 7.4.2 | Servidor Físico de Base de Datos y MES |
| 7.4.3 | Terminales de Mano y Lectoras de Códigos QR/RFID |
| 7.4.4 | Referencias |

---

## 7.4.1 Equipamiento Informático y Servidores de Planta

El almacenamiento local y la adquisición de datos exigen hardware dedicado de grado industrial con redundancia física:

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **SRV-DB-01** | Servidor de Base de Datos Local | Procesador multi-core, discos SSD en RAID 10, doble fuente |
| **SRV-NAS-01** | Servidor de Almacenamiento Local NAS | Capacidad de almacenamiento (TB), configuración RAID 5 |
| **TER-QR-01**  | Terminal Portátil de Mano (PDA) | Estanqueidad IP65, lector QR láser integrado, Wi-Fi 6 |
| **IMP-ETI-01** | Impresora Térmica de Etiquetas | Resolución (300 dpi), material (transferencia térmica) |

---

## 7.4.2 Servidor Físico de Base de Datos y MES

El servidor local (`SRV-DB-01`) se instala en el rack climatizado del área técnica. Equipado con fuentes de alimentación redundantes calientes y conectado a una UPS de doble conversión para evitar cortes en el almacenamiento de datos durante microcortes eléctricos de la red.

---

## 7.4.3 Terminales de Mano y Lectoras de Códigos QR/RFID

Los operarios utilizan PDAs industriales (`TER-QR-01`) para registrar los movimientos de plantas en el vivero y las salas de deshoje. Los dispositivos deben soportar caídas de 1,5 metros sobre hormigón y contar con desinfección química superficial mediante toallitas con alcohol isopropílico al 70%.

---

## 7.4.4 Referencias

1. ISO 27001:2013. *Information technology — Security.* ISO.
2. ISPE (2008). *GAMP 5: A Risk-Based Approach.*
3. FDA (2003). *Guidance for Industry: Part 11.* FDA.
4. TIA/EIA-568. *Commercial Building Cabling Standard.*

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 7.4 — EQUIPAMIENTO
  CHAPTER 07 — SOFTWARE Y TRAZABILIDAD // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 7.3 — Ingeniería](./AC-TEM-001_CH07_7.3_Ingenieria.md)*  
*Siguiente sección: [§ 7.5 — Automatización](./AC-TEM-001_CH07_7.5_Automatizacion.md)*  
*Volver a: [Índice General](../README.md)*
