<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.2.2_Climatizacion.md
  Capítulo    : 03 — Producción
  Sección     : 3.2.2 — Infraestructura / Climatización
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.2.2 — INFRAESTRUCTURA: CLIMATIZACIÓN                                    ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.2.2.1 | Introducción |
| 3.2.2.2 | Psicrometría Aplicada e Interacciones Fisiológicas |
| 3.2.2.3 | Arquitecturas Termodinámicas y Sistemas HVAC |
| 3.2.2.4 | Criterios de Dimensionamiento Térmico e Hidrológico |
| 3.2.2.5 | Ingeniería del Control de Dióxido de Carbono (CO₂) |
| 3.2.2.6 | Filtración e Higiene de Aire |
| 3.2.2.7 | Estrategia de Control y Automatización (PID) |
| 3.2.2.8 | Variables Críticas |
| 3.2.2.9 | Caso de Aplicación: Sistema HVAC en Sala de Floración |
| 3.2.2.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.2.2.1 Introducción

### Objetivo de la sección

Definir los fundamentos psicrométricos, criterios de cálculo termodinámico y soluciones de ingeniería aplicables al diseño y control del sistema de calefacción, ventilación, aire acondicionado y deshumidificación (HVAC-D) en salas de cultivo de cannabis medicinal.

### Contexto

El microclima en una sala de producción indoor determina de forma directa la tasa de transpiración, la absorción mineral en las raíces, y la incidencia de patógenos fúngicos. El sistema HVAC-D debe ser capaz de remover las grandes cargas de calor sensible disipadas por la iluminación, así como el calor latente liberado por la transpiración del cultivo, manteniendo un ambiente homogéneo y controlado en régimen continuo 24/7.

---

## 3.2.2.2 Psicrometría Aplicada e Interacciones Fisiológicas

### 3.2.2.2.1 Carta Psicrométrica y Propiedades del Aire

El aire húmedo se analiza como una mezcla de aire seco y vapor de agua. Las propiedades clave de interés son:

- **Temperatura de Bulbo Seco (T):** Temperatura medida por un termómetro convencional (°C).
- **Humedad Relativa (HR):** Porcentaje de saturación de vapor de agua en el aire a una temperatura dada.
- **Temperatura de Punto de Rocío (Tdp):** Temperatura a la cual el vapor de agua comienza a condensarse sobre las superficies. En salas de cultivo, la temperatura de las paredes y del agua de riego debe mantenerse por encima del punto de rocío para evitar condensaciones bacterianas o fúngicas.

### 3.2.2.2.2 Déficit de Presión de Vapor (VPD)

El VPD es el indicador termodinámico directo de la fuerza impulsora de la transpiración vegetal. Expresa la diferencia entre la presión de vapor saturado en el interior de la hoja ($P_{sat}$) y la presión de vapor real en el aire circundante ($P_{actual}$).

Para calcular el VPD en kPa:

$$VPD = P_{sat} \times \left(1 - \frac{HR}{100}\right)$$

$$P_{sat} = 0.61078 \times e^{\left(\frac{17.27 \times T}{T + 237.3}\right)}$$

### 3.2.2.2.3 Balance Energético de la Planta: Calor Sensible vs. Latente

La transpiración convierte el calor sensible de la sala en calor latente mediante la evaporación del agua foliar. El modelo simplificado de transpiración vegetal de Penman-Monteith describe este comportamiento. Aproximadamente el 95-98% del agua absorbida por las raíces es transpirada al ambiente en forma de vapor. Esto significa que si se aplican 1.000 L de riego al día, el deshumidificador debe remover casi 1.000 L de vapor del aire diariamente.

---

## 3.2.2.3 Arquitecturas Termodinámicas y Sistemas HVAC

### Comparación de Sistemas HVAC

| Sistema | Control de HR Independiente | COP Típico | CAPEX | Respaldo y Mantenimiento |
|---|:---:|:---:|:---:|---|
| **VRF Multizonas** | Limitado (requiere deshumidificación externa)| 3,5 – 4,2 | Alto | Complejo, requiere personal certificado |
| **Climatizadores de Precisión (CRAC)**| Excelente (recalentamiento por gas caliente) | 2,8 – 3,5 | Muy Alto | Industrial, alta confiabilidad |
| **Chiller + Fan Coils** | Bueno (modulación de flujo de agua fría) | 3,0 – 3,8 | Alto | Modular, apto para gran escala |
| **Mini-Splits convencionales** | Deficiente | 2,5 – 3,0 | Bajo | Sencillo, no recomendado para fines GMP |

---

## 3.2.2.4 Criterios de Dimensionamiento Térmico e Hidrológico

El cálculo de carga térmica de diseño se formula como:

$$Q_{total} = Q_{sensible} + Q_{latente}$$

Donde:
- $Q_{sensible}$ incluye el calor disipado por iluminación LED/HPS ($W \times 3,412 = BTU/h$), motores, bombas y pérdidas de calor de la envolvente.
- $Q_{latente}$ es la carga de transpiración máxima de las plantas:

$$\text{Carga Latente (kW)} = \text{Transpiración Máxima (L/h)} \times 0.68$$

Se establece que el flujo de aire de recirculación debe ser de **60 a 120 Cambios de Aire por Hora (ACH)** en salas de floración plena para asegurar la homogeneidad microclimática y evitar estancamientos de aire estomáticos.

---

## 3.2.2.5 Ingeniería del Control de Dióxido de Carbono (CO₂)

El enriquecimiento de CO₂ acelera la fotosíntesis cuando el PPFD supera los 600 μmol/m²/s.

- **Dosificación:** Uso de cilindros de CO₂ líquido comprimido equipados con electroválvulas solenoides.
- **Rango Operativo:** 800 a 1.200 ppm en horas de luz.
- **Sensores NDIR (Infrarrojo No Dispersivo):** Sensores de CO₂ distribuidos a la altura del dosel. Se requiere calibración periódica para evitar lecturas falsas.
- **Seguridad Industrial:** El CO₂ es un asfixiante simple. Se deben colocar sensores de seguridad con alarmas visuales y sonoras configuradas a 5.000 ppm (límite de exposición de corto plazo) y 40.000 ppm (IDLH), con enclavamiento para activar la ventilación de emergencia.

---

## 3.2.2.6 Filtración e Higiene de Aire

Para evitar la contaminación biológica por esporas de *Botrytis* o *Oídio* en instalaciones de grado médico, el flujo de aire exterior de renovación debe pasar por tres etapas de filtración:

1. **Pre-filtración:** Filtros plizados G4 o M5 para retener polvo grueso.
2. **Filtración Media:** Filtros F7 o F9.
3. **Filtración Absoluta:** Filtros HEPA H13 o H14 (eficiencia ≥ 99,97% para partículas de 0,3 μm).
4. **Presión Diferencial:** Mantener la sala de floración bajo presión positiva (+10 a +15 Pa) respecto a las áreas comunes para evitar el ingreso no deseado de esporas de hongos del exterior.

---

## 3.2.2.7 Estrategia de Control y Automatización (PID)

El control de temperatura y HR requiere controladores electrónicos con algoritmos Proporcional-Integral-Derivativo (PID). Debido a que la refrigeración (enfriamiento) y la deshumidificación compiten en el serpentín frío del evaporador, la automatización debe gestionar el deshumidificador y el aire acondicionado de forma coordinada, evitando ciclos de encendido y apagado simultáneos (*hunting*).

---

## 3.2.2.8 Variables Críticas

| Variable | Rango Operativo (Floración) | Rango de Alarma | Impacto del Desvío |
|---|:---:|:---:|---|
| **Temperatura Bulbo Seco** | 22 – 25 °C | < 18 °C / > 28 °C | Pérdida de terpenos, reducción fotosintética |
| **Humedad Relativa** | 40 – 50 % | < 30 % / > 60 % | HR > 60% incrementa exponencialmente el riesgo de *Botrytis* |
| **Diferencial de Presión**| +12 Pa | < +5 Pa | Filtración de contaminantes biológicos externos |
| **Monóxido de Carbono (CO)**| 0 ppm | > 5 ppm | Presencia de combustión incompleta en generadores |

---

## 3.2.2.9 Caso de Aplicación: Sistema HVAC en Sala de Floración

### Datos de Operación AC-REF-HVAC-01

- **Área de Cultivo:** Sala de floración de 50 m².
- **Iluminación Instalada:** 12 luminarias LED de 480W (5,76 kW eléctricos).
- **Carga Térmica Sensible Estimada:** 4,8 kW (luminarias) + 0,5 kW (bombas/paredes) = 5,3 kW.
- **Transpiración Máxima Estimada:** 150 L/día (6,25 L/h). Carga latente: 4,25 kW.
- **Equipamiento HVAC Seleccionado:** Sistema de precisión CRAC de 12 kW térmicos de capacidad de refrigeración, con función de recalentamiento electrónico y control PID de VPD.

---

## 3.2.2.10 Referencias

1. ASHRAE Handbook (2020). *HVAC Systems and Equipment — Chapter 3: Air-Conditioning and Dehumidifying Equipment.*
2. Monteith, J.L. (1965). *Evaporation and environment.* Symposia of the Society for Experimental Biology.
3. Boulard, T. et al. (2002). *Greenhouse microclimate and its engineering control.* Agricultural and Forest Meteorology.
4. ISO 14644-1:2015. *Cleanrooms and associated controlled environments — Part 1: Classification of air cleanliness by particle concentration.* ISO.
5. OSHA Standard 1910.1000. *Air Contaminants Table Z-1.* Occupational Safety and Health Administration.
6. ASTM F2066. *Standard Specification for Commercial Cookers, Griddles, and Broilers (referencia general de estanqueidad de juntas).* ASTM.
7. IRAM-AAERA 30124. *Instalaciones de acondicionamiento de aire.* Argentina.
8. Bernstein, N. et al. (2019). *Impact of environmental factors on yield and quality of medical cannabis.* Industrial Crops and Products.

---

## Apéndice de Diseño — Sección 3.2.2

### Diagramas sugeridos

- **D-3.2.2-01:** Diagrama esquemático del circuito de aire de recirculación de la sala, mostrando los filtros HEPA, el serpentín del evaporador de precisión, y la inyección de CO₂.
- **D-3.2.2-02:** Diagrama de bloques de la lógica del algoritmo PID para el control de VPD interactuando con aire acondicionado y deshumidificador mecánico.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.2.2 — INFRAESTRUCTURA: CLIMATIZACIÓN
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.2.1 — Iluminación](./AC-TEM-001_CH03_3.2.1_Iluminacion.md)*  
*Siguiente sección: [§ 3.2.3 — Energía](./AC-TEM-001_CH03_3.2.3_Energia.md)*  
*Volver a: [Índice General](../README.md)*
