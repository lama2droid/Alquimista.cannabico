<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.1.2_Outdoor.md
  Capítulo    : 03 — Producción
  Sección     : 3.1.2 — Sistemas de Producción / Outdoor
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.1.2 — SISTEMAS DE PRODUCCIÓN: OUTDOOR                                   ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.1.2.1 | Introducción |
| 3.1.2.2 | Conceptos Fundamentales |
| 3.1.2.3 | Ingeniería del Sistema Outdoor |
| 3.1.2.4 | Equipamiento y Maquinaria |
| 3.1.2.5 | Automatización y Monitoreo en Campo |
| 3.1.2.6 | Variables Críticas |
| 3.1.2.7 | Trazabilidad Agrícola |
| 3.1.2.8 | Escalabilidad e Impacto Económico |
| 3.1.2.9 | Caso de Ingeniería: Latitudes 30–45° Sur |
| 3.1.2.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.1.2.1 Introducción

### Objetivo de la sección

Definir los criterios de diseño, ingeniería y operación para sistemas de producción a cielo abierto (*outdoor*) de *Cannabis sativa* L. orientados a la obtención de biomasa industrial y fitoterapéutica bajo estándares internacionales de calidad agrícola.

### Contexto

El cultivo a cielo abierto representa el sistema de menor costo de capital (CAPEX) y costo operativo (OPEX) por unidad de superficie. Sin embargo, carece del control microclimático y de la exclusión biológica del sistema indoor. A nivel global, la producción a gran escala de cáñamo industrial para fibra y grano, así como la biomasa de bajo costo para extracción de cannabinoides no psicoactivos (CBD, CBG), se realiza predominantemente bajo este esquema. El cumplimiento de las directrices GACP (Good Agricultural and Collection Practices) de la Organización Mundial de la Salud (OMS) y la FAO es obligatorio para asegurar la inocuidad y consistencia del material vegetal destinado a procesos de extracción médica.

---

## 3.1.2.2 Conceptos Fundamentales

### 3.1.2.2.1 Definición del Sistema Outdoor

Se define como **sistema de producción outdoor** a la metodología de cultivo donde el ciclo vegetativo y reproductivo se desarrolla expuesto a las condiciones climáticas ambientales directas, utilizando la radiación solar como única fuente de energía lumínica y el suelo natural o sustratos en contenedores a cielo abierto como soporte físico y nutricional.

### 3.1.2.2.2 Variantes del Cultivo Outdoor

1. **Plena Exposición Solar (Full Sun):** Sin barreras físicas a la radiación. Optimiza el índice de área foliar (LAI) y maximiza la integral de luz diaria (DLI) natural.
2. **Sistemas con Sombreo Parcial:** Uso de mallas de sombreo (monofilamento de polietileno con 30-50% de interceptación) para mitigar el estrés fotoinhibitorio y térmico en regiones de alta radiación estival (> 1.200 W/m²).
3. **Cultivo en Contenedores a Cielo Abierto:** Empleo de macetas de geotextil o bolsas plásticas dispuestas sobre el suelo con mulch, aislando el sistema radicular de patógenos del suelo nativo.

### 3.1.2.2.3 Radiación Solar, Latitud y Estacionalidad

El cultivo outdoor depende estrictamente del fotoperíodo natural. *Cannabis sativa* L., al ser una planta termofílica de día corto, requiere una planificación calendario basada en la latitud del sitio de cultivo:

- **DLI Natural (Daily Light Integral):** Expresa el número total de moles de fotones recibidos por metro cuadrado en un día (mol/m²/día). Los valores óptimos para un desarrollo outdoor exitoso superan los 25-30 mol/m²/día durante la etapa de crecimiento vegetativo.
- **Estacionalidad:** La siembra se planifica para coincidir con el solsticio de verano (máxima duración del día, fase vegetativa prolongada) y la cosecha con el equinoccio de otoño (inducción fotoperiódica natural por días de menos de 12-13 horas de luz).

---

## 3.1.2.3 Ingeniería del Sistema Outdoor

### 3.1.2.3.1 Subsistemas Outdoor

```
  ┌────────────────────────────────────────────────────────────┐
  │              SUBSISTEMAS DEL CULTIVO OUTDOOR               │
  │                                                            │
  │  ┌──────────────────┐    ┌──────────────────┐             │
  │  │  SISTEMA DE      │    │  MANEJO DEL SUELO│             │
  │  │  RIEG/FERTIRRIEGO│    │  (CIC, Textura)  │             │
  │  └────────┬─────────┘    └────────┬─────────┘             │
  │           │                       │                        │
  │           ▼                       ▼                        │
  │  ┌─────────────────────────────────────────┐              │
  │  │           PARCELA DE PRODUCCIÓN         │              │
  │  │           (Exposición y drenaje)        │              │
  │  └──────────────────┬──────────────────────┘              │
  │                     │                                      │
  │     ┌───────────────┼───────────────┐                     │
  │     ▼               ▼               ▼                     │
  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐            │
  │  │  CONTROL  │  │  MIP     │  │  CORTAVIENTOS│            │
  │  │DE HELADAS │  │  BIOLÓGICO│  │  Y BARRERAS  │            │
  │  └──────────┘  └──────────┘  └──────────────┘            │
  └────────────────────────────────────────────────────────────┘
```

### 3.1.2.3.2 Criterios Edafoclimáticos y Suelo

El éxito del cultivo en suelo nativo está condicionado por las propiedades físico-químicas del perfil del suelo (primeros 40-60 cm):

- **Textura:** Suelos franco-arenosos o franco-limosos con buena estructura. Suelos arcillosos densos retienen agua en exceso, induciendo anoxia radicular y pudriciones por *Pythium* spp.
- **pH del Suelo:** Rango óptimo de 6,0 a 6,8. pH > 7,5 limita la absorción de microelementos (Fe, Zn, Mn). pH < 5,5 incrementa el riesgo de fitotoxicidad por aluminio y manganeso.
- **Capacidad de Intercambio Catiónico (CIC):** Valores > 15 meq/100g para asegurar la retención de nutrientes y evitar lixiviación.
- **Conductividad Eléctrica del Extracto de Saturación (CEe):** Debe ser < 1,5 mS/cm para evitar estrés osmótico.

---

## 3.1.2.4 Equipamiento y Maquinaria

### 3.1.2.4.1 Equipamiento Específico para Campo Abierto

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **TRA-001** | Tractor Agrícola de Media Potencia | Potencia (HP), trocha ajustable, tomas de fuerza |
| **BOM-002** | Motobomba Diésel / Eléctrica para Riego | Caudal (m³/h), altura manométrica (m), compatibilidad fertirriego |
| **FIL-002** | Estación de Filtración de Anillas / Arena | Capacidad de filtrado (mesh/micrones), autolimpieza neumática |
| **MUL-001** | Acolchadora / Tendendora de Mulch plástico | Ancho de trocha, tensión ajustable del film |
| **TRA-002** | Transplantadora Mecánica de Plantines | Capacidad de plantas/hora, espaciamiento entre líneas |

---

## 3.1.2.5 Automatización y Monitoreo en Campo

El control automático en campo se enfoca en el sistema de fertirriego y en la telemetría microclimática:

- **Válvulas Solenoides de Campo:** Controladas por telemetría de radiofrecuencia (LoRaWAN) conectada al controlador central de riego.
- **Sensores de Humedad de Suelo FDR (Frequency Domain Reflectometry):** Sondas multinivel para medir el Contenido Volumétrico de Agua (VWC) a 10, 30 y 60 cm de profundidad, optimizando los pulsos de riego.
- **Estación Meteorológica Local:** Monitoreo de radiación solar global (piranómetro), velocidad de viento (anemómetro), precipitaciones (pluviómetro) y temperatura/HR para el cálculo automático de la Evapotranspiración de Referencia (ET0).

---

## 3.1.2.6 Variables Críticas

| Variable | Fase | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **VWC (Humedad Suelo)** | Vegetativo | 65 – 85 % Capacidad Campo | < 50 % / > 95 % | Marchitamiento, cierre estomático / Asfixia radicular |
| **Temperatura del Aire** | Floración | 20 – 30 °C | < 10 °C / > 38 °C | Pérdida de biomasa, degradación acelerada de terpenos a > 32 °C |
| **Precipitaciones** | Cosecha (últimas semanas) | 0 mm | > 10 mm / evento | Riesgo severo de *Botrytis cinerea* y pudrición de inflorescencias |
| **Velocidad de Viento** | Todas | < 15 km/h | > 35 km/h | Rotura de ramas, desecación del envés foliar |

---

## 3.1.2.7 Trazabilidad Agrícola

La trazabilidad en campo debe cumplir con las pautas de las Buenas Prácticas Agrícolas (GACP):

- **Zonificación Georeferenciada:** División de la finca en parcelas mediante polígonos GPS con IDs únicos (`PAR-001`, `PAR-002`).
- **Bitácora de Aplicaciones:** Registro sistemático de agroquímicos y bioinsumos: principio activo, dosis, lote del proveedor, número de operario y período de carencia.
- **Registro de Maquinaria:** Trazabilidad del uso de tractores y herramientas para prevenir contaminación cruzada de hidrocarburos.

---

## 3.1.2.8 Escalabilidad e Impacto Económico

### Comparación de Sistemas de Producción

| Parámetro | Indoor | Greenhouse | Outdoor |
|---|---|---|---|
| **CAPEX Inicial ($/m²)** | Alto (500–1500) | Medio (150–400) | Bajo (10–30) |
| **OPEX Operativo ($/kg)** | Alto (300–800) | Medio (80–250) | Bajo (15–50) |
| **Control Microclimático** | Completo | Parcial / Activo | Nulo |
| **Rendimiento Promedio** | ~700 g/m²/ciclo | 300–500 g/m²/ciclo | 1.000–3.000 kg/ha/año |
| **Uso Principal** | Flor Medicinal Premium | Flor/Extractos Medios | Extracción Industrial / Cáñamo |

---

## 3.1.2.9 Caso de Ingeniería

### AC-CASE-OUT-01: Diseño de Cultivo Outdoor de Cáñamo para Biomasa en Latitud 34° Sur

- **Ubicación:** Región pampeana húmeda, Argentina (Latitud 34°12'S).
- **Superficie de Trabajo:** 20 Hectáreas.
- **Diseño del Cultivo:** Plantación en surcos espaciados a 1,2 m, con cobertura plástica de mulch negro y riego por goteo con goteros autocompensados de 1,6 L/h espaciados a 30 cm.
- **Densidad de Plantación:** 12.500 plantas/ha (distancia entre plantas: 0,66 m).
- **Resultados de Diseño:** Producción estimada de 18.000 kg de biomasa seca floral por temporada. Eficiencia en el consumo de agua optimizada en un 35% mediante el control del riego basado en la sonda FDR.

---

## 3.1.2.10 Referencias

1. FAO (2018). *Good Agricultural Practices for Family Forestry and Agriculture.* Food and Agriculture Organization of the United Nations.
2. OMS (2003). *WHO guidelines on good agricultural and collection practices (GACP) for medicinal plants.* Organización Mundial de la Salud.
3. Small, E. (2015). *Evolution and Classification of Cannabis sativa in Relation to Human Utilization.* Botanical Review, 81(3), 189-294.
4. Chandra, S. et al. (2017). *Cannabis sativa L. - Botany and Biotechnology.* Springer.
5. European Industrial Hemp Association (EIHA). *Hemp Cultivation Guidelines.* 2021.
6. ASTM D2974. *Standard Test Methods for Moisture, Ash, and Organic Matter of Peat and Other Organic Soils.* ASTM International.
7. ISO 11048:1995. *Soil quality — Determination of water-soluble and acid-soluble sulfate.* ISO.
8. USDA (2020). *Hemp Production Program - Establishment of a Domestic Hemp Production Program.* United States Department of Agriculture.

---

## Apéndice de Diseño — Sección 3.1.2

### Diagramas sugeridos

- **D-3.1.2-01:** Layout general de parcela de cultivo outdoor con orientación de líneas (Norte-Sur) y disposición del sistema de riego principal y secundario.
- **D-3.1.2-02:** Detalle transversal de camellón de cultivo (suelo, mulch, cinta de goteo, sistema radicular, y sonda FDR multinivel).

### Notas para el diseñador

- Dibujar los diagramas con estética monocromática con detalles en naranja (#E06000).
- Usar tipografía monoespaciada para las etiquetas de los equipos agrícolas y las cotas de distancia.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.1.2 — SISTEMAS DE PRODUCCIÓN: OUTDOOR
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.1.1 — Indoor](./AC-TEM-001_CH03_3.1.1_Indoor.md)*  
*Siguiente sección: [§ 3.1.3 — Greenhouse](./AC-TEM-001_CH03_3.1.3_Greenhouse.md)*  
*Volver a: [Índice General](../README.md)*
