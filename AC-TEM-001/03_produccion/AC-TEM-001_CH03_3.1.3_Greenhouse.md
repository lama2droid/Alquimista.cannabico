<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.1.3_Greenhouse.md
  Capítulo    : 03 — Producción
  Sección     : 3.1.3 — Sistemas de Producción / Greenhouse
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.1.3 — SISTEMAS DE PRODUCCIÓN: GREENHOUSE                                ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.1.3.1 | Introducción |
| 3.1.3.2 | Conceptos Fundamentales |
| 3.1.3.3 | Ingeniería del Greenhouse |
| 3.1.3.4 | Equipamiento Principal |
| 3.1.3.5 | Automatización y Control Ambiental |
| 3.1.3.6 | Variables Críticas |
| 3.1.3.7 | Trazabilidad |
| 3.1.3.8 | Escalabilidad modular |
| 3.1.3.9 | Caso de Ingeniería: Greenhouse de 1.000 m² |
| 3.1.3.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.1.3.1 Introducción

### Objetivo de la sección

Describir la ingeniería de invernaderos (*greenhouses*) de alta tecnología para la producción de *Cannabis sativa* L. grado médico, detallando los sistemas de control lumínico, climatización activa y las variables estructurales implicadas en el diseño.

### Contexto

El sistema de producción en invernadero representa un balance óptimo entre el control ambiental del sistema indoor y el bajo costo energético del cultivo outdoor. Al utilizar la luz solar directa, reduce el OPEX de iluminación eléctrica, mientras que el confinamiento estructural permite aislar el cultivo de vectores de plagas y contaminantes microbiológicos externos, satisfaciendo las exigencias de las guías GACP y EU-GMP.

---

## 3.1.3.2 Conceptos Fundamentales

### 3.1.3.2.1 Definición de Greenhouse Tecnificado

Se define como **greenhouse para cannabis medicinal** a una estructura cerrada y hermética provista de materiales translúcidos de cubierta, equipada con sistemas electromecánicos de control de fotoperíodo (sistemas de oscurecimiento o *blackout*), sistemas de climatización activa (calefacción, refrigeración y deshumidificación) e iluminación de soporte.

### 3.1.3.2.2 Clasificación Estructural

1. **Multitramo Capilla (Multi-span):** Estructuras modulares unidas por canaletas de drenaje. Maximizan el volumen de aire interior, mejorando la inercia térmica.
2. **Estructuras de Venlo (Vidrio):** Diseño clásico holandés con cerchas de acero galvanizado y techos de vidrio. Altura de canaleta > 6 m para optimizar el microclima.
3. **Greenhouse de Diente de Sierra (Gothic Arch):** Diseñados para optimizar la ventilación natural pasiva mediante aperturas cenitales continuas.

### 3.1.3.2.3 Transmisión Lumínica de Materiales de Cubierta

El material de cubierta condiciona la cantidad y calidad del espectro lumínico útil para la fotosíntesis:

| Material | Transmisión PAR (%) | Difusión de Luz | Vida Útil (años) | Observaciones |
|---|:---:|---|:---:|---|
| **Vidrio Float templado** | 90 – 92 % | Baja (salvo texturizado) | > 25 | Excelente transmisión, alta carga estructural |
| **Policarbonato Alveolar** | 80 – 85 % | Media (buen difusor) | 10 – 15 | Aislamiento térmico medio-alto (doble pared) |
| **Film Polietileno (PE) coextruido**| 85 – 90 % | Alta (con aditivos) | 3 – 4 | Bajo costo, susceptible a degradación UV |

---

## 3.1.3.3 Ingeniería del Greenhouse

### 3.1.3.3.1 Subsistemas de Invernadero

```
  ┌────────────────────────────────────────────────────────────┐
  │              SUBSISTEMAS DEL GREENHOUSE                    │
  │                                                            │
  │  ┌──────────────────┐    ┌──────────────────┐             │
  │  │  OSCURECIMIENTO  │    │  CLIMATIZACIÓN   │             │
  │  │  (Blackout Screen)│    │  (Fans, Pads)    │             │
  │  └────────┬─────────┘    └────────┬─────────┘             │
  │           │                       │                        │
  │           ▼                       ▼                        │
  │  ┌─────────────────────────────────────────┐              │
  │  │            ESPACIO DE CULTIVO           │              │
  │  │            (Bancos de Cultivo)          │              │
  │  └──────────────────┬──────────────────────┘              │
  │                     │                                      │
  │     ┌───────────────┼───────────────┐                     │
  │     ▼               ▼               ▼                     │
  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐            │
  │  │ILUMINACIÓN │  │DIFUSIÓN  │  │  INYECCIÓN   │            │
  │  │ DE SOPORTE │  │ DE CO₂   │  │  DE CALOR    │            │
  │  └──────────┘  └──────────┘  └──────────────┘            │
  └────────────────────────────────────────────────────────────┘
```

### 3.1.3.3.2 Criterio de Control del Fotoperíodo: Pantalla de Oscurecimiento

*Cannabis sativa* L. requiere 12 horas de oscuridad continua para florecer. En invernaderos, esto se logra mediante pantallas de oscurecimiento motorizadas fabricadas con textiles aluminizados multicapa que garantizan una opacidad del 99,9% (0 lux residuales). Las pantallas deben sellarse lateralmente con perfiles mecánicos para evitar filtraciones de luz (*light leaks*), las cuales inducen reversión sexual (hermafroditismo).

### 3.1.3.3.3 Criterios Termodinámicos y HVAC en Invernadero

- **Ventilación Pasiva Cenital y Lateral:** Regulada por motores reductores vinculados al controlador climático. La superficie de apertura debe ser del 15-25% del área del suelo.
- **Enfriamiento Evaporativo (Cooling Pad + Extractores):** Utiliza la energía latente de evaporación del agua para enfriar el aire entrante. Eficaz en climas secos, pero limitado en zonas con HR ambiental > 70%.
- **Deshumidificación Mecánica:** Elemento crítico para el control de la humedad durante la noche cuando las ventanas están cerradas y el sistema de calefacción está activo.

---

## 3.1.3.4 Equipamiento Principal

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **MOT-001** | Motorreductor para Ventilación Cenital | Torque (Nm), finales de carrera mecánicos / digitales |
| **BLA-001** | Pantalla de Oscurecimiento (Blackout) | Porcentaje de sombra (100% opaco), reflectancia térmica |
| **PAD-001** | Panel de Enfriamiento Evaporativo | Espesor (100–150 mm), caudal de agua, eficiencia de saturación |
| **LUM-HPS-01**| Luminaria HPS de Enriquecimiento (1000 W) | Flujo PPF (μmol/s), voltaje (400V), reflector de doble terminación |
| **DEH-002** | Deshumidificador Condensativo de Invernadero | Capacidad de extracción (L/h a 18°C/60% HR) |

---

## 3.1.3.5 Automatización y Control Ambiental

El invernadero requiere una arquitectura de control integrada de lazo cerrado (ej. sistemas **Priva Maximizer** o **Argus Titan**):

- **Sensores de Radiación Exterior e Interior (Solarímetros):** Miden el DLI acumulado para regular automáticamente el encendido de la iluminación de soporte y la apertura de las pantallas térmicas.
- **Control de Ventilación Dinámico:** Lógica predictiva basada en velocidad y dirección del viento (protección de ráfagas) y detección de lluvia.
- **Integración SCADA:** Estación central que registra las variables microclimáticas del invernadero de forma continua, generando informes de conformidad normativos.

---

## 3.1.3.6 Variables Críticas

| Variable | Fase | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **PPFD Mínimo Integrado** | Floración | > 600 μmol/m²/s | < 400 μmol/m²/s | Pérdida de densidad floral y síntesis de cannabinoides |
| **Temperatura del Aire** | Floración | 22 – 28 °C | < 15 °C / > 33 °C | Detención del desarrollo celular, estrés por calor |
| **Diferencial de Presión de Vapor (VPD)**| Floración | 0,9 – 1,3 kPa | < 0,5 kPa / > 1,8 kPa | VPD < 0,5 induce condensación foliar; VPD > 1,8 causa marchitamiento |
| **Filtración de Luz en Oscurecimiento**| Floración | 0,0 Lux | > 0,2 Lux | Reversión sexual, estrés fotoperiódico |

---

## 3.1.3.7 Trazabilidad

En sistemas de invernadero tecnificado, la trazabilidad se vincula al banco de cultivo y al lote:

- **Bancos Móviles (Rolling Benches):** Cada banco cuenta con un identificador físico con código QR (`BAN-01-A`). El movimiento del material vegetal a lo largo de las salas se registra escaneando la ubicación del banco.
- **Monitoreo de Lotes:** Registro digital automatizado de las condiciones microclimáticas promedio asociadas al ciclo de vida del lote para el dosier de calidad GMP.

---

## 3.1.3.8 Escalabilidad modular

La escalabilidad de invernaderos se fundamenta en la réplica de tramos de nave estándar (típicamente naves de 9,6 m de ancho × 50 m de largo = 480 m²). Un colector central de fertirriego y un controlador climático distribuido permiten acoplar nuevas naves sin interrumpir la lógica operativa de las existentes.

---

## 3.1.3.9 Caso de Ingeniería

### AC-CASE-GH-01: Diseño de Invernadero Multitramo de 1.000 m² para Cannabis Grado Médico

- **Dimensiones:** Dos naves unidas de 10 m de ancho × 50 m de largo. Altura a la canaleta: 5,5 m.
- **Material de Cubierta:** Policarbonato alveolar de 8 mm en paredes laterales y vidrio templado difuso en el techo.
- **Iluminación de Soporte:** 80 luminarias LED de 600 W (Top Lighting) para asegurar un PPFD mínimo de 450 μmol/m²/s durante los días nublados de invierno.
- **Sistema de Oscurecimiento:** Doble pantalla motorizada (Blackout + Térmica) con tiempo de despliegue < 3 minutos.
- **Lógica de Climatización:** Control centralizado Argus para gestionar las ventanas cenitales basándose en el sensor de viento exterior, manteniendo un VPD objetivo de 1,1 kPa durante la fase de floración plena.

---

## 3.1.3.10 Referencias

1. Bakker, J.C. et al. (1995). *Greenhouse Climate Control: An Integrated Approach.* Wageningen Academic Publishers.
2. Hanan, J.J. (1998). *Greenhouses: Advanced Technology for Agriculture.* CRC Press.
3. Rodriguez-Morrison, V. et al. (2021). *Yield and Potency of Cannabis sativa L. in Greenhouse Environments under Supplemental Lighting.* Industrial Crops and Products, 168.
4. Ridder Group (2019). *Horticultural Drive Systems and Screens Installation Manual.*
5. ASHRAE Handbook (2019). *HVAC Applications — Chapter 24: Environmental Control for Animals and Plants.*
6. ISO 29463:2011. *High-efficiency filters and filter media for removing particles from air.* ISO.
7. ASTM E1399/E1399M. *Standard Test Method for Cyclic Movement and Measuring the Minimum and Maximum Joint Widths of Architectural Joint Systems.* ASTM International.
8. GACP guidelines - WHO (2003).

---

## Apéndice de Diseño — Sección 3.1.3

### Diagramas sugeridos

- **D-3.1.3-01:** Vista en corte transversal de un invernadero tipo Venlo de alta tecnología, mostrando la disposición de las ventanas cenitales, la pantalla de oscurecimiento, las luminarias LED de soporte y los ventiladores de recirculación.
- **D-3.1.3-02:** Flujograma de control ambiental en lazo cerrado para la apertura de ventanas pasivas en base a temperatura, HR y alertas de viento/lluvia.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.1.3 — SISTEMAS DE PRODUCCIÓN: GREENHOUSE
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.1.2 — Outdoor](./AC-TEM-001_CH03_3.1.2_Outdoor.md)*  
*Siguiente sección: [§ 3.1.4 — Cultivo Extensivo](./AC-TEM-001_CH03_3.1.4_Cultivo_Extensivo.md)*  
*Volver a: [Índice General](../README.md)*
