<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.2.4_Agua.md
  Capítulo    : 03 — Producción
  Sección     : 3.2.4 — Infraestructura / Agua
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.2.4 — INFRAESTRUCTURA: AGUA                                             ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.2.4.1 | Calidad del Agua de Origen |
| 3.2.4.2 | Protocolos de Análisis y Muestreo |
| 3.2.4.3 | Diseño de la Línea de Tratamiento |
| 3.2.4.4 | Sistemas de Filtración Mecánica y GAC |
| 3.2.4.5 | Desmineralización por Ósmosis Inversa (RO) |
| 3.2.4.6 | Desinfección por Radiación Ultravioleta (UV) |
| 3.2.4.7 | Sistemas de Sanitización por Ozono (O₃) |
| 3.2.4.8 | Tanques y Almacenamiento Higiénico |
| 3.2.4.9 | Hidráulica y Red de Distribución |
| 3.2.4.10 | Selección de Bombas e Hidrodinámica |
| 3.2.4.11 | Válvulas y Actuadores |
| 3.2.4.12 | Instrumentación de Caudal (Caudalímetros) |
| 3.2.4.13 | Sensores Analíticos en Línea |
| 3.2.4.14 | Monitoreo y Sistemas SCADA de Agua |
| 3.2.4.15 | Referencias |
| — | Apéndice de diseño |

---

## 3.2.4.1 Calidad del Agua de Origen

La calidad del agua de alimentación condiciona de forma directa la estabilidad de la solución nutritiva y la salud radicular. A diferencia de cultivos hortícolas menos sensibles, la producción de cannabis medicinal requiere límites estrictos para evitar fitotoxicidades por acumulación de iones no asimilables (sodio, cloruros) y la presencia de metales pesados que la planta tiende a bioacumular.

### 3.2.4.1.1 Parámetros Físico-Químicos Críticos

- **Conductividad Eléctrica (CE):** Expresa la cantidad de sales disueltas. Un agua de origen con CE > 0,5 mS/cm reduce el espacio disponible para los nutrientes esenciales aportados en el fertirriego. El objetivo de CE para agua de origen es < 0,1 mS/cm (idealmente desmineralizada).
- **Alcalinidad (Carbonatos y Bicarbonatos):** Capacidad tampón del agua. Alcalinidades elevadas (> 100 mg/L de CaCO₃) dificultan el ajuste y mantenimiento del pH en el sustrato, forzando un consumo excesivo de ácido y acumulando fósforo o azufre indeseados.
- **Relación de Adsorción de Sodio (RAS):** Expresa la proporción relativa del ion sodio respecto al calcio y magnesio. Valores de RAS > 3,0 en sustratos orgánicos degradan la estructura del suelo y restringen la infiltración.

$$\text{RAS} = \frac{[\text{Na}^+]}{\sqrt{0.5 \times ([\text{Ca}^{2+}] + [\text{Mg}^{2+}])}}$$

Donde las concentraciones se expresan en miliequivalentes por litro (meq/L).

### 3.2.4.1.2 Tabla de Parámetros Recomendados para el Agua de Origen

| Parámetro | Unidad | Rango Aceptable (Suelo) | Límite Hidroponía | Límite Extracción Médica |
|---|:---:|:---:|:---:|:---:|
| **pH** | Escala | 6,0 – 7,5 | 5,5 – 6,5 | 5,0 – 7,0 |
| **CE** | mS/cm | < 0,5 | < 0,2 | < 0,05 |
| **Dureza Total** | mg/L CaCO₃| < 150 | < 50 | < 10 |
| **Bicarbonatos** | mg/L HCO₃⁻| < 120 | < 30 | < 5 |
| **Sodio (Na)** | mg/L | < 50 | < 15 | < 2 |
| **Cloruro (Cl)** | mg/L | < 70 | < 20 | < 2 |
| **Boro (B)** | mg/L | < 0,5 | < 0,2 | < 0,05 |
| **Metales Pesados**| mg/L | < 0,01 | < 0,001 | ND (No Detectable) |

---

## 3.2.4.2 Protocolos de Análisis y Muestreo

Los análisis físico-químicos y microbiológicos deben realizarse siguiendo métodos normalizados para asegurar la validez de los resultados:

- **Método de Referencia:** *Standard Methods for the Examination of Water and Wastewater* (APHA/AWWA/WEF).
- **Frecuencia de Muestreo:** Mensual en agua de pozo; trimestral en agua de red pública; diaria en agua tratada por ósmosis inversa.
- **Toma de Muestras:** Utilizar recipientes de polietileno estériles para análisis químico y frascos con tiosulfato de sodio para análisis microbiológico si el agua contiene cloro residual. Enjuagar tres veces el frasco con el agua a muestrear y transportar en refrigeración a 4°C hasta el laboratorio de análisis en un lapso inferior a 24 horas.

---

## 3.2.4.3 Diseño de la Línea de Tratamiento

El diseño de la planta de tratamiento de agua sigue una arquitectura lógica secuencial orientada a proteger las etapas posteriores más costosas y asegurar la calidad del efluente:

```
  ┌────────────────────────────────────────────────────────────┐
  │              SECUENCIA LOGÍSTICA DE TRATAMIENTO            │
  │                                                            │
  │  [ Agua Bruta ] ──> Filtración de Sedimentos (50 μm)       │
  │                         │                                  │
  │                         ▼                                  │
  │                    Filtro de Carbón Activado (Cloro/COV)   │
  │                         │                                  │
  │                         ▼                                  │
  │                    Ósmosis Inversa (RO) ──> Permeado < 50ppm│
  │                         │                                  │
  │                         ▼                                  │
  │                    Desinfección UV (254 nm, >40 mJ/cm²)    │
  │                         │                                  │
  │                         ▼                                  │
  │                    Tanque de Almacenamiento Sanitizado     │
  └────────────────────────────────────────────────────────────┘
```

---

## 3.2.4.4 Sistemas de Filtración Mecánica y GAC

### 3.2.4.4.1 Filtración por Grava y Arena (Multimedia)

Se emplean filtros de lecho profundo para la remoción de sólidos suspendidos totales (SST). La tasa de filtración debe mantenerse entre 10 y 15 m/h. El lavado a contracorriente (*backwash*) se automatiza mediante sensores de presión diferencial configurados a $\Delta P \ge 0,5 \text{ bar}$.

### 3.2.4.4.2 Filtros de Carbón Activado Granular (GAC)

El carbón activado remueve cloro libre, cloraminas y compuestos orgánicos volátiles (COV). El cloro libre ataca químicamente las membranas de poliamida de la ósmosis inversa, causando degradación estructural y pérdida de retención de sales. El parámetro crítico de diseño es el **Tiempo de Contacto en Lecho Vacío (EBCT)**, que debe ser $\ge 5 \text{ minutos}$.

---

## 3.2.4.5 Desmineralización por Ósmosis Inversa (RO)

La ósmosis inversa es la tecnología de referencia para eliminar el 95-99% de las sales disueltas en el agua.

- **Principio de Operación:** Aplicación de presión superior a la presión osmótica sobre una membrana semipermeable de poliamida de flujo cruzado.
- **Relación de Recuperación (Recovery Ratio):** Proporción de agua purificada (permeado) respecto al agua de alimentación. Rango estándar para sistemas industriales pequeños: 50–75%.
- **Índice de Densidad de Silt (SDI):** El agua de alimentación a las membranas de RO debe tener un SDI < 5.0 para evitar el ensuciamiento coloidal acelerado.
- **Remineralización:** El agua permeada pura es altamente corrosiva (agresiva). Se realiza una dosificación controlada de calcio y magnesio en baja cantidad antes de su almacenamiento para estabilizar el pH a ~6.0.

---

## 3.2.4.6 Desinfección por Radiación Ultravioleta (UV)

El tratamiento UV inactiva microorganismos dañando sus ácidos nucleicos sin alterar las propiedades físico-químicas del agua:

- **Longitud de Onda Efectiva:** 254 nm.
- **Dosis UV Requerida:** Mínimo **40 mJ/cm²** en el punto de flujo máximo. Para patógenos específicos de plantas como *Fusarium oxysporum*, la dosis objetivo debe incrementarse a **100 mJ/cm²**.
- **Transmitancia UV (UVT):** El agua a desinfectar debe tener una UVT > 85% para asegurar la penetración de los fotones UV en la corriente de fluido.

---

## 3.2.4.7 Sistemas de Sanitización por Ozono (O₃)

El ozono es uno de los agentes oxidantes más potentes disponibles en ingeniería hidráulica ($E^\circ = 2.07\text{ V}$):

- **Dosificación en Tanques:** Concentración residual de ozono disuelto de **0,2 a 0,5 mg/L**.
- **Generación:** Generadores por descarga de corona de alta frecuencia alimentados con oxígeno puro seco.
- **Seguridad y Destrucción:** El aire de escape de los tanques ozonizados debe pasar por un destructor de ozono catalítico calentado para evitar concentraciones de O₃ en el ambiente de trabajo superiores a los límites de exposición ocupacional de OSHA (0,1 ppm).

---

## 3.2.4.8 Tanques y Almacenamiento Higiénico

El diseño de los depósitos de almacenamiento debe prevenir el desarrollo de biofilm y el estancamiento de fluidos:

- **Materiales de Construcción:** Polietileno de Alta Densidad (HDPE) virgen de grado alimenticio con aditivos de opacidad al 100% para evitar el paso de luz solar y el crecimiento de algas, o Acero Inoxidable AISI 316L con terminación interior pulido sanitario.
- **Geometría:** Tanques cilíndricos verticales con fondo cónico de 15–45° para facilitar el drenaje total durante los ciclos de sanitización.

---

## 3.2.4.9 Hidráulica y Red de Distribución

- **Materiales de Tuberías:** Se prefiere el uso de copolímero de polipropileno (PP-R) o PVDF termofusionado. Se excluyen los adhesivos base solvente debido al riesgo de lixiviación de COV.
- **Velocidad de Flujo:** Diseñada entre **1,0 y 1,5 m/s** en líneas principales. Velocidades < 0,5 m/s propician la formación de biofilm; velocidades > 2,0 m/s causan erosión por fricción y picos de sobrepresión por golpe de ariete.

---

## 3.2.4.10 Selección de Bombas e Hidrodinámica

El cálculo de la altura manométrica total (TDH) de la bomba se basa en la ecuación de conservación de la energía de Bernoulli y en la pérdida de carga calculada mediante la fórmula de Darcy-Weisbach:

$$h_f = f \times \frac{L}{D} \times \frac{v^2}{2g}$$

- **NPSH Disponible (NPSHa):** Se debe asegurar un margen mínimo de seguridad de 0,5 m sobre el NPSH requerido (NPSHr) de la bomba seleccionada para prevenir la cavitación física y la erosión del impulsor:

$$NPSHa > NPSHr + 0.5\text{ m}$$

- **Redundancia:** Instalación de dos bombas centrífugas en configuración paralela alterna (1W + 1S) para asegurar la continuidad del servicio ante fallas electromecánicas.

---

## 3.2.4.11 Válvulas y Actuadores

- **Válvulas Solenoides:** De tipo diafragma pilotado, normalmente cerradas (NC), con bobina de 24 VCA/VCC para integración directa con controladores de riego.
- **Válvulas de Retención (Antirretorno):** Instaladas a la salida de las bombas para prevenir el retorno de fluidos y amortiguar los golpes de ariete.

---

## 3.2.4.12 Instrumentación de Caudal (Caudalímetros)

Se emplean caudalímetros electromagnéticos en las líneas de fertirriego debido a que no presentan partes móviles obstruibles y ofrecen una precisión de $\pm 0,5\%$ de la lectura. Para su correcto funcionamiento hidrodinámico, deben respetarse las distancias de instalación en tramos rectos: mínimo 5 veces el diámetro de la tubería aguas arriba (5D) y 3 veces aguas abajo (3D).

---

## 3.2.4.13 Sensores Analíticos en Línea

- **Transmisores de pH:** Electrodos de vidrio de doble unión con compensación automática de temperatura (ATC) mediante sonda PT100/PT1000 integrada.
- **Transmisores de Conductividad (CE):** Celdas inductivas de 4 electrodos que mitigan los efectos de polarización y acumulación de incrustaciones orgánicas típicos en soluciones fertilizadas.

---

## 3.2.4.14 Monitoreo y Sistemas SCADA de Agua

El lazo de control SCADA del agua gestiona de forma centralizada:

1. **Control de Nivel de Depósitos:** Mediante sensores de presión hidrostática o sensores ultrasónicos continuos con alarmas de nivel crítico bajo y nivel alto.
2. **Registro de Consumo Hídrico:** Registro del caudal diario totalizado para el cálculo del KPI de eficiencia hídrica.
3. **Gestión de Alarmas:** Parada automática de bombas de riego ante lectura de pH anómalo (< 5,0 o > 7,0) o caída de presión de línea por rotura de tuberías.

---

## 3.2.4.15 Referencias

1. APHA/AWWA/WEF (2017). *Standard Methods for the Examination of Water and Wastewater.* 23rd Edition.
2. WHO (2011). *Guidelines for drinking-water quality.* World Health Organization.
3. AWWA (2016). *Water Treatment Plant Design.* McGraw-Hill.
4. ISO 15874-2:2013. *Plastics piping systems for hot and cold water installations — Polypropylene (PP).* ISO.
5. Crane Co. (2013). *Flow of Fluids Through Valves, Fittings, and Pipe.* Technical Paper No. 410.
6. ASTM D1125. *Standard Test Methods for Electrical Conductivity and Resistivity of Water.* ASTM International.
7. US EPA (2006). *Ultraviolet Disinfection Guidance Manual for the Final Long Term 2 Enhanced Surface Water Treatment Rule.*
8. Grodan Group (2020). *Water management in rockwool substrates for commercial crops.*

---

## Apéndice de Diseño — Sección 3.2.4

### Diagramas sugeridos

- **D-3.2.4-01:** Plano esquemático P&ID de la planta de tratamiento de agua completo, mostrando válvulas, sensores de CE/pH, desinfección UV, y lazo de recirculación del tanque.
- **D-3.2.4-02:** Curva de rendimiento de la bomba centrífuga principal interactuando con la curva de pérdida de carga estática e hidrodinámica del sistema de distribución.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.2.4 — INFRAESTRUCTURA: AGUA
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.2.3 — Energía](./AC-TEM-001_CH03_3.2.3_Energia.md)*  
*Siguiente sección: [§ 3.2.5 — Fertirriego](./AC-TEM-001_CH03_3.2.5_Fertirriego.md)*  
*Volver a: [Índice General](../README.md)*
