<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.2.1_Iluminacion.md
  Capítulo    : 03 — Producción
  Sección     : 3.2.1 — Infraestructura / Iluminación
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.2.1 — INFRAESTRUCTURA: ILUMINACIÓN                                     ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.2.1.1 | Introducción |
| 3.2.1.2 | Conceptos Fundamentales de Física de la Luz |
| 3.2.1.3 | Tecnologías de Iluminación Hortícola |
| 3.2.1.4 | Diseño y Dimensionamiento del Sistema |
| 3.2.1.5 | Gestión Espectral Avanzada |
| 3.2.1.6 | Sistemas de Control e Integración Automatizada |
| 3.2.1.7 | Equipamiento y Componentes Eléctricos |
| 3.2.1.8 | Variables Críticas y Curvas de Respuesta |
| 3.2.1.9 | Caso de Referencia: Instalación LED de 480W |
| 3.2.1.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.2.1.1 Introducción

### Objetivo de la sección

Establecer los principios físicos, criterios de ingeniería eléctrica y especificaciones técnicas para el diseño, control y optimización del sistema de iluminación artificial en instalaciones de producción controlada de *Cannabis sativa* L.

### Contexto

En el cultivo indoor y de invernadero tecnificado, la iluminación artificial es el principal motor de la producción de biomasa y de la síntesis de metabolitos secundarios. Debido a que las plantas requieren densidades de flujo de fotones muy elevadas en comparación con la iluminación residencial o comercial común, el sistema de iluminación define el perfil de consumo de potencia instalada, influye directamente sobre la carga térmica de climatización (HVAC) y condiciona la viabilidad económica y técnica del proyecto.

---

## 3.2.1.2 Conceptos Fundamentales de Física de la Luz

### 3.2.1.2.1 Espectro Electromagnético y Radiación Fotosintéticamente Activa (PAR)

Las plantas utilizan la radiación electromagnética en la banda de **400 a 700 nanómetros (nm)** para el proceso fotosintético. Esta banda se denomina **Radiación Fotosintéticamente Activa (PAR)**. Recientemente, se ha incorporado la banda ePAR (extended PAR) que abarca de 400 a 750 nm, reconociendo el rol fotosintético del rojo lejano (*far-red*).

```
   UV-B / UV-A ──> [ 280 - 400 nm ] (Fotomorfogénesis y estrés)
   PAR ──────────> [ 400 - 700 nm ] (Fotosíntesis clorofílica A y B)
   Far-Red (FR) ─> [ 700 - 800 nm ] (Efecto Emerson y fotoperíodo)
```

### 3.2.1.2.2 Métricas Lumínicas Hortícolas

Para el diseño de ingeniería no deben utilizarse unidades de luminotecnia humana (lúmenes o lux), ya que el ojo humano tiene una curva de sensibilidad diferente (centrada en el verde, 555 nm) a la de los pigmentos fotosintéticos vegetales (centrada en el azul y el rojo). Las unidades correctas son:

- **PPF (Photosynthetic Photon Flux):** Flujo de fotones fotosintéticos totales emitidos por una luminaria por segundo. Unidad: **micromoles por segundo (μmol/s)**.
- **PPFD (Photosynthetic Photon Flux Density):** Dosis instantánea de fotones incidentes sobre una superficie por segundo. Unidad: **micromoles por metro cuadrado por segundo (μmol/m²/s)**.
- **YPF (Yield Photon Flux):** Flujo de fotones ponderado según la curva de eficiencia cuántica relativa de McCree (1972). Unidad: **μmol/s**.
- **DLI (Daily Light Integral):** Integral diaria de luz. Cantidad total de fotones fotosintéticos recibidos por unidad de superficie en un día de 24 horas.

$$\text{DLI } (\text{mol/m}^2/\text{día}) = \text{PPFD } (\mu\text{mol/m}^2/\text{s}) \times \text{Fotoperíodo (horas)} \times 3600 \times 10^{-6}$$

$$\text{DLI } (\text{mol/m}^2/\text{día}) = \text{PPFD} \times \text{Fotoperíodo (h)} \times 0.0036$$

### 3.2.1.2.3 Curva de Respuesta a la Luz (LRC) y Fotosíntesis

La tasa fotosintética neta varía en función del PPFD disponible:

- **Punto de Compensación Lumínica (LCP):** Nivel de PPFD donde la fotosíntesis iguala a la respiración celular (tasa fotosintética neta = 0). Típicamente entre 20–40 μmol/m²/s.
- **Punto de Saturación Lumínica (LSP):** Nivel de PPFD a partir del cual incrementos de luz no se traducen en incrementos de tasa fotosintética. En cannabis, sin enriquecimiento de CO₂, la saturación ocurre a ~1.000 μmol/m²/s; con CO₂ suplementado (1.200 ppm), la saturación se desplaza a ~1.500 μmol/m²/s.

### 3.2.1.2.4 Fotomorfogénesis y el Sistema Fitocromo

La morfología vegetal está regulada por la relación espectral entre el rojo (R: 660 nm) y el rojo lejano (FR: 730 nm):

- **Fitocromo Pr (Red absorbing):** Inactivo. Absorbe a 660 nm y se convierte a Pfr.
- **Fitocromo Pfr (Far-red absorbing):** Activo. Absorbe a 730 nm y se convierte a Pr.
- **Control del Fotoperíodo:** La degradación del Pfr en oscuridad regula la inducción de la floración. La interrupción del período nocturno con luz azul o roja reinicia el reloj de oscuridad.

---

## 3.2.1.3 Tecnologías de Iluminación Hortícola

### Comparación Técnica de Tecnologías

| Parámetro | Sodio Alta Presión (HPS) | Halogenuro Metálico Cerámico (CMH/LEC) | Diodo Emisor de Luz (LED) |
|---|---|---|---|
| **Eficacia Eléctrica (μmol/J)**| 1,7 – 1,9 | 1,9 – 2,1 | 2,7 – 3,5 |
| **Espectro** | Centrado en amarillo-rojo | Espectro completo (buen azul/rojo) | Altamente configurable |
| **Vida Útil L70 (horas)** | 10.000 – 15.000 | 15.000 – 20.000 | 50.000 – 80.000 |
| **Calor Disipado en Sala** | Alto (radiación IR directa) | Medio-Alto | Medio-Bajo (disipación convectiva posterior) |
| **Inversión Inicial (CAPEX)** | Bajo | Medio | Alto |

---

## 3.2.1.4 Diseño y Dimensionamiento del Sistema

### 3.2.1.4.1 Criterio de Uniformidad Lumínica

La uniformidad del dosel vegetal requiere que la distribución de la PPFD sea lo más homogénea posible para evitar diferencias de crecimiento entre plantas de la misma sala:

$$\text{Coeficiente de Uniformidad (CU)} = \frac{\text{PPFD Mínima}}{\text{PPFD Promedio}} \ge 0.75$$

### 3.2.1.4.2 Mapeo de PPFD en Cuadrícula

Se establece como protocolo obligatorio la medición sistemática de PPFD en una cuadrícula de control de 0,5 m × 0,5 m a la altura del dosel proyectado. El mapa de calor resultante se integra en la documentación del lote.

---

## 3.2.1.5 Gestión Espectral Avanzada

- **Efecto de la Luz Azul (400-500 nm):** Estimula la apertura estomática, regula el crecimiento apical reduciendo el estiramiento internodal (morfología compacta).
- **Efecto de la Luz Roja (600-700 nm):** Máxima absorción por parte de las clorofilas A y B, siendo el principal motor de la fotosíntesis.
- **Rol del UV-B (280-315 nm):** Actúa como estresor controlado. Incrementa la síntesis de cannabinoides (THC) y terpenos como mecanismo fotoprotector.

---

## 3.2.1.6 Sistemas de Control e Integración Automatizada

El control del sistema de iluminación se gestiona en tres capas:

1. **Lazo Horario de Fotoperíodo:** Controlado por PLC central mediante lógica de reloj en tiempo real (RTC) con redundancia física de contactores de potencia.
2. **Dimmerización Dinámica (0-10 V / PWM):** Regulación fina del PPFD en función de la altura del dosel y del estadio del ciclo productivo.
3. **Lazo de Emergencia HVAC:** Desconexión automática de la iluminación si el sensor de temperatura de sala supera un límite de seguridad estricto (ej. 32°C) debido a fallas en el HVAC.

---

## 3.2.1.7 Equipamiento y Componentes Eléctricos

- **Drivers LED:** Deben contar con corrección del factor de potencia (FP ≥ 0,95) y distorsión armónica total THD ≤ 15% para evitar sobrecargas en el neutro.
- **Tablero de Distribución de Iluminación:** Diseñado con interruptores termomagnéticos curvas C o D para soportar la corriente de arranque (*inrush current*) de los drivers LED y disyuntores diferenciales de clase superinmunizada (Clase A o B).

---

## 3.2.1.8 Variables Críticas

| Variable | Fase | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **DLI Mínimo** | Floración | 30 – 40 mol/m²/día | < 25 mol/m²/día | Disminución del rendimiento floral y densidad de calyx |
| **Fotoperíodo** | Floración | 12 h Luz / 12 h Osc. | > 12 h 15 min Luz | Reversión vegetativa, estrés cromosómico, hermafroditismo |
| **Corriente de Arranque** | Encendido | < 50 A (por rama) | > 80 A | Disparo por sobrecorriente de protecciones eléctricas |

---

## 3.2.1.9 Caso de Referencia: Instalación LED de 480W

### Parámetros de Diseño de la Sala Automatizada de Alquimista Cannábico

- **Equipamiento:** Luminarias LED de 480W con chips Samsung LM301H y rojos Osram.
- **Eficacia Real Medida:** 2,8 μmol/J.
- **PPFD Promedio en Floración (a 45 cm):** 850 μmol/m²/s.
- **Rendimiento Promedio Documentado:** ~700 g/m² por ciclo, logrando una eficiencia de conversión de biomasa de ~1,45 g/W.

---

## 3.2.1.10 Referencias

1. McCree, K.J. (1972). *The action spectrum, absorptance and quantum yield of photosynthesis in crop plants.* Agricultural Meteorology, 9, 191-216.
2. Chandra, S. et al. (2008). *Photosynthetic response of Cannabis sativa L. to variations in photosynthetic photon flux density, temperature and CO2 concentration.* Physiology and Molecular Biology of Plants.
3. Rodriguez-Morrison, V. et al. (2021). *Cannabis Yield and Cannabinoid Profile Under High-Intensity Light.* Frontiers in Plant Science.
4. Bugbee, B. (2016). *Toward an understanding of photomorphogenesis and photosynthesis under LEDs.* HortScience.
5. IEC 60529:1989. *Degrees of protection provided by enclosures (IP Code).* IEC.
6. IEEE Standard 519-2014. *IEEE Recommended Practice and Requirements for Harmonic Control in Electric Power Systems.* IEEE.
7. IRAM 2001 (Argentina) / NFPA 70 (NEC - EE.UU.). *Códigos de Seguridad Eléctrica.*
8. Saloner, A. and Bernstein, N. (2021). *Light intensity effects on development and cannabinoid content of medical cannabis.* Industrial Crops and Products.

---

## Apéndice de Diseño — Sección 3.2.1

### Diagramas sugeridos

- **D-3.2.1-01:** Esquema eléctrico de conexiones de un tablero de iluminación para sala LED con protecciones térmicas, contactores, y relé de acoplamiento a PLC.
- **D-3.2.1-02:** Gráfico espectral comparativo de la emisión de una luminaria LED de espectro completo frente al espectro de absorción de la Clorofila A y B.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.2.1 — INFRAESTRUCTURA: ILUMINACIÓN
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.1.4 — Cultivo Extensivo](./AC-TEM-001_CH03_3.1.4_Cultivo_Extensivo.md)*  
*Siguiente sección: [§ 3.2.2 — Climatización](./AC-TEM-001_CH03_3.2.2_Climatizacion.md)*  
*Volver a: [Índice General](../README.md)*
