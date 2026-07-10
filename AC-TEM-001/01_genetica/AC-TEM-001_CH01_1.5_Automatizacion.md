<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH01_1.5_Automatizacion.md
  Capítulo    : 01 — Genética
  Sección     : 1.5 — Automatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 01 — GENÉTICA                                                       ║
║  § 1.5 — AUTOMATIZACIÓN                                                      ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 1.5.1 | Lógica de Automatización en Salas de Breeding |
| 1.5.2 | Control Fotoperiódico Redundante |
| 1.5.3 | Confinamiento por Presión de Aire y Filtración HEPA |
| 1.5.4 | Software de Registro de Genealogía y Pedigrí Digital |
| 1.5.5 | Referencias |

---

## 1.5.1 Lógica de Automatización en Salas de Breeding

El control de polinización es el desafío principal en la automatización de salas de crianza. El polen de cannabis es sumamente liviano (diámetro de 25–30 μm) y puede transportarse pasivamente a través de las corrientes de aire, contaminando salas vecinas destinadas a floración sin semilla (*sinsemilla*).

| Variable de Control | Sensor Asociado | Actuador | Nivel de Automatización |
|---|---|---|:---:|
| **Presión de Aire Cenital** | Transductor de presión diferencial | Variador de frecuencia en extractor | ✓ Avanzado |
| **Fotoperíodo de Breeding** | Sensor de luz óptico (LDR) | PLC - Relés de Iluminación | ✓ Rutinario |
| **Humedad del Aire (Polen)** | Sonda capacitiva T/HR | Humidificador ultrasónico / Deshum. | ✓ Rutinario |

---

## 1.5.2 Control Fotoperiódico Redundante

El lazo de control del fotoperíodo en la sala de breeding se gestiona mediante un PLC con redundancia lógica. Si un contactor o driver de iluminación se queda enclavado en estado "ON" durante la fase de oscuridad de floración, el sensor óptico de luz LDR detecta la luminosidad anómala y envía una alarma de desvío al SCADA principal, desconectando preventivamente la línea de potencia aguas arriba mediante un disyuntor motorizado de respaldo.

---

## 1.5.3 Confinamiento por Presión de Aire y Filtración HEPA

Para evitar la fuga de polen de la sala de polinización controlada hacia el resto de la instalación, la sala debe mantenerse bajo **presión negativa constante (-10 a -15 Pa)** respecto al pasillo de distribución. Todo el aire extraído de la sala de polinización debe pasar por una caja de filtros equipada con filtros **HEPA H14** (eficiencia de retención $\ge 99,995\%$ para partículas gruesas y finas como el polen de 25 μm) antes de ser descargado al exterior.

---

## 1.5.4 Software de Registro de Genealogía y Pedigrí Digital

Los cruzamientos y las selecciones de fenohunting se registran en una base de datos centralizada de genealogía. El sistema asigna un árbol genealógico digital interactivo a cada accesión, registrando:
- Parentales de origen (madre receptora de polen y padre/hembra revertida donante de polen).
- Fecha y método de reversión y polinización.
- Resultados analíticos del quimiotipo (HPLC) de la progenie asociada para calcular el índice de heredabilidad.

---

## 1.5.5 Referencias

1. de Meijer, E.P.M. et al. (2003). *The inheritance of chemical phenotype in Cannabis sativa L.* Genetics.
2. ISO 14644-3. *Cleanrooms and associated controlled environments — Part 3: Test methods.* ISO.
3. ISA-88. *Batch Control Systems.* International Society of Automation.
4. ASTM E2223. *Standard Practice for Project Definition (referencia general).* ASTM.
5. IRAM-SAGyP 15000. *Buenas Prácticas para Semillasetas.* Argentina.
6. Ram, H.Y.M. and Sett, R. (1982). *Induction of fertile male flowers in genetically female Cannabis sativa plants.* Theoretical and Applied Genetics.
7. Weiblen, G.D. et al. (2015). *Gene duplication and divergence affecting drug content in Cannabis sativa.* New Phytologist.
8. Chandra, S. et al. (2017). *Cannabis sativa L. - Botany and Biotechnology.* Springer.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 1.5 — AUTOMATIZACIÓN
  CHAPTER 01 — GENÉTICA // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 1.4 — Equipamiento](./AC-TEM-001_CH01_1.4_Equipamiento.md)*  
*Siguiente sección: [§ 1.6 — Variables Críticas](./AC-TEM-001_CH01_1.6_Variables_Criticas.md)*  
*Volver a: [Índice General](../README.md)*
