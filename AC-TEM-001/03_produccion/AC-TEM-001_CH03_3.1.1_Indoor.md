<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.1.1_Indoor.md
  Capítulo    : 03 — Producción
  Sección     : 3.1.1 — Sistemas de Producción / Indoor
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.1.1 — SISTEMAS DE PRODUCCIÓN: INDOOR                                   ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.1.1.1 | Introducción |
| 3.1.1.2 | Conceptos Fundamentales |
| 3.1.1.3 | Ingeniería del Sistema Indoor |
| 3.1.1.4 | Equipamiento |
| 3.1.1.5 | Automatización |
| 3.1.1.6 | Variables Críticas |
| 3.1.1.7 | Trazabilidad |
| 3.1.1.8 | Escalabilidad |
| 3.1.1.9 | Caso de Ingeniería |
| 3.1.1.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.1.1.1 Introducción

### Objetivo de la sección

Describir el sistema de producción indoor como modelo de cultivo controlado de *Cannabis sativa* L., definir sus parámetros de ingeniería fundamentales, y establecer los criterios técnicos que determinan su diseño, operación y escalamiento.

---

### Contexto

El cultivo indoor de cannabis medicinal es el sistema que ofrece mayor grado de control sobre las variables de proceso. Es también el sistema de mayor costo operativo por kilogramo producido, debido principalmente al consumo energético asociado a la iluminación artificial y a la climatización activa del espacio.

La decisión de implementar un sistema indoor no es una preferencia operativa. Es una decisión de ingeniería que implica compromisos definidos entre control del proceso, costo de operación, calidad del producto y capacidad de cumplimiento normativo.

En el contexto de la producción de cannabis medicinal bajo marcos regulatorios del tipo GMP o GACP, el sistema indoor es, en la mayoría de los casos, el único que permite cumplir con los requisitos de control ambiental, exclusión de contaminantes externos y trazabilidad exigidos por la normativa.

---

## 3.1.1.2 Conceptos Fundamentales

### 3.1.1.2.1 Definición

A los efectos de este manual, se define como **sistema de producción indoor** aquel en el que la totalidad del ciclo productivo —o de la etapa bajo análisis— se desarrolla en un espacio cerrado, con iluminación artificial, climatización activa, aislamiento del ambiente exterior y control total de las variables de proceso.

La condición determinante del sistema indoor no es la existencia de una estructura edilicia, sino el **grado de aislamiento del ambiente exterior** y el **origen artificial de la energía lumínica**.

### 3.1.1.2.2 Clasificación de espacios indoor

Los espacios de producción indoor se clasifican según su nivel de control ambiental y su propósito funcional:

| Clase | Denominación | Descripción |
|:---:|---|---|
| **A** | Sala experimental | Área de validación de genéticas y protocolos. Superficie < 20 m². Control manual con monitoreo digital. |
| **B** | Sala de producción estándar | Área de producción comercial con automatización parcial o total. Superficie 20–200 m². |
| **C** | Sala de producción de alta especificación | Área con requisitos GMP o equivalentes. Control de presión diferencial, flujo laminar o turbulento controlado, acceso restringido. |
| **D** | Unidad de producción modular | Contenedor o estructura prefabricada con sistema de producción integrado. Diseñada para replicación y transporte. |

### 3.1.1.2.3 Fotoperíodo y ciclo productivo

*Cannabis sativa* L. es una especie **fotoperiódica de día corto**. La transición de la fase vegetativa a la fase de floración está regulada por la duración del período de oscuridad continua percibido por la planta.

El control del fotoperíodo mediante iluminación artificial es el mecanismo por el cual el sistema indoor determina el ciclo productivo:

| Fase | Fotoperíodo convencional | Duración típica |
|---|:---:|:---:|
| Propagación / Enraizamiento | 18–24 h luz / 0–6 h oscuridad | 10–21 días |
| Fase vegetativa | 18 h luz / 6 h oscuridad | 14–42 días |
| Fase de floración | 12 h luz / 12 h oscuridad | 49–77 días |
| Semanas finales de maduración | 12 h luz / 12 h oscuridad | Incluidas en floración |

> **Nota técnica:** Las variedades *autoflowering* (*Cannabis sativa* subsp. *ruderalis* o híbridos con ella) no responden al fotoperíodo para la inducción de floración. Su ciclo está determinado por la edad de la planta. Este factor altera el diseño del sistema de iluminación y el calendario de producción.

### 3.1.1.2.4 Densidad de Flujo de Fotones Fotosintéticos (PPFD)

La **PPFD** (Photosynthetic Photon Flux Density) es la variable que expresa la cantidad de fotones en el rango fotosintéticamente activo (400–700 nm) que incide sobre una superficie por unidad de tiempo.

```
Unidad: μmol/m²/s (micromoles de fotones por metro cuadrado por segundo)
```

La PPFD es el parámetro de diseño central del sistema de iluminación indoor. Los valores de referencia para *Cannabis sativa* L. en condiciones de producción optimizada son:

| Fase | PPFD de referencia |
|---|:---:|
| Enraizamiento / Clones | 150 – 300 μmol/m²/s |
| Vegetativo | 400 – 600 μmol/m²/s |
| Floración | 600 – 1.000 μmol/m²/s |
| Floración (alta intensidad / CO₂ suplementado) | 1.000 – 1.500 μmol/m²/s |

> **Referencia:** Chandra, S. et al. (2015). *Light dependence of photosynthesis in Cannabis sativa L.* Journal of Applied Research on Medicinal and Aromatic Plants.

---

## 3.1.1.3 Ingeniería del Sistema Indoor

### 3.1.1.3.1 Subsistemas que componen el sistema indoor

Un sistema de producción indoor es la integración de los siguientes subsistemas interdependientes. El fallo o suboptimización de cualquiera de ellos afecta el rendimiento global del sistema.

```
  ┌────────────────────────────────────────────────────────────┐
  │             SUBSISTEMAS DEL SISTEMA INDOOR                 │
  │                                                            │
  │  ┌──────────────────┐    ┌──────────────────┐             │
  │  │  ILUMINACIÓN     │    │  CLIMATIZACIÓN   │             │
  │  │  LED / HPS       │    │  HVAC / VRF      │             │
  │  └────────┬─────────┘    └────────┬─────────┘             │
  │           │                       │                        │
  │           ▼                       ▼                        │
  │  ┌─────────────────────────────────────────┐              │
  │  │           ESPACIO DE CULTIVO            │              │
  │  │           (Sala / Área de producción)   │              │
  │  └──────────────────┬──────────────────────┘              │
  │                     │                                      │
  │     ┌───────────────┼───────────────┐                     │
  │     ▼               ▼               ▼                     │
  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐            │
  │  │  AGUA &  │  │  CO₂     │  │  ESTRUCTURA  │            │
  │  │FERTIRRIEGO│  │ SUPL.    │  │  & LAYOUT    │            │
  │  └──────────┘  └──────────┘  └──────────────┘            │
  │                                                            │
  │  ════════════════════════════════════════════             │
  │  AUTOMATIZACIÓN · SENSORES · DATOS · TRAZABILIDAD         │
  └────────────────────────────────────────────────────────────┘
```

> **Nota para el diseñador:** Reemplazar por diagrama P&ID simplificado o diagrama de bloques en estilo industrial. Fondo blanco, líneas naranjas, tipografía técnica monoespaciada para códigos de equipo.

### 3.1.1.3.2 Layout del espacio de producción

El diseño del layout de una sala indoor debe satisfacer simultáneamente los siguientes criterios de ingeniería:

**Criterios de distribución lumínica:**
- La altura libre entre el plano del dosel vegetal y la luminaria debe ser suficiente para alcanzar el PPFD objetivo con la uniformidad requerida (coeficiente de uniformidad ≥ 0,75).
- Las luminarias deben disponerse de forma que la variación de PPFD entre el punto de máxima y mínima intensidad en el plano de cultivo no supere ± 15% respecto al valor promedio.

**Criterios de flujo de aire:**
- El sistema de climatización debe garantizar la homogeneidad de temperatura y humedad relativa en todo el volumen de la sala, evitando zonas de estancamiento. Velocidad de aire a nivel de dosel: 0,3 – 0,5 m/s.
- El flujo de aire debe diseñarse de forma que se minimice la condensación sobre superficies vegetales, factor crítico para el control de patógenos fúngicos.

**Criterios de acceso y operación:**
- Los pasillos de trabajo deben tener un ancho mínimo de 0,8 m para operación individual y 1,2 m para operación con equipamiento de soporte.
- El layout debe considerar flujos diferenciados para: ingreso de insumos, egreso de cosecha, acceso técnico a equipamiento.

**Criterios de aislamiento y limpieza:**
- Las superficies interiores (paredes, piso, techo) deben ser de materiales que permitan limpieza y desinfección eficaz. Se prefieren superficies lisas, no porosas.
- El acceso a la sala debe contar con una antecámara (airlock o zona de transición) para prevenir el ingreso de contaminantes externos.

### 3.1.1.3.3 Carga térmica del sistema

La carga térmica de una sala indoor está dominada por el calor disipado por las luminarias. Este valor determina directamente el dimensionamiento del sistema de climatización.

Para luminarias LED de alta eficiencia (eficacia lumínica > 2,5 μmol/J):

```
Calor disipado por luminaria ≈ Potencia instalada (W) × (1 – eficiencia eléctrica a fotones)

Para LED de 480 W con eficacia de 2,7 μmol/J:
   Calor disipado ≈ 480 W × 0,55 ≈ 264 W térmicos por luminaria
```

> **Nota:** El coeficiente de conversión varía según el fabricante y el modelo. Los valores deben obtenerse de las especificaciones técnicas del equipo (datasheet).

La carga térmica total de la sala se calcula sumando:

| Fuente de calor | Contribución típica |
|---|:---:|
| Luminarias (mayor contribuyente) | 60 – 75 % |
| Equipamiento eléctrico (bombas, variadores, controladores) | 10 – 15 % |
| Plantas (proceso de transpiración) | 10 – 20 % |
| Transferencia a través de envolvente edilicia | Variable (depende del aislamiento) |

El sistema de climatización debe diseñarse para una carga térmica igual a la suma de todas las fuentes, con un factor de seguridad mínimo de 1,2 sobre la carga calculada.

---

## 3.1.1.4 Equipamiento

### 3.1.1.4.1 Equipamiento principal de una sala indoor

| Código de Equipo | Descripción | Parámetro Clave de Selección |
|:---:|---|---|
| **LUM-001** | Luminaria LED de cultivo | Eficacia (μmol/J), espectro, vida útil (h), certificación IP |
| **UMA-001** | Unidad manejadora de aire (UMA/AHU) | Capacidad frigorífica (kW), caudal de aire (m³/h), control de HR |
| **HUM-001** | Humidificador | Capacidad de evaporación (kg/h), tipo (ultrasónico / vapor) |
| **DES-001** | Deshumidificador | Capacidad de extracción (L/día), temperatura de operación |
| **EXT-001** | Extractor de aire | Caudal (m³/h), presión estática (Pa), control de velocidad variable |
| **FIL-001** | Filtro de carbón activado | Eficiencia de retención de COV, m³/h compatibles |
| **FER-001** | Sistema de fertirriego | Ver sección 3.2.5 |
| **MED-001** | Estación de medición ambiental | Temperatura, HR, CO₂, PPFD (ver sección 3.1.1.6) |
| **CTR-001** | Controlador ambiental / PLC | Ver sección 3.1.1.5 |

### 3.1.1.4.2 Luminarias LED para producción indoor

Las luminarias de tipo LED (Light Emitting Diode) son la tecnología de referencia actual para producción indoor de cannabis medicinal a escala comercial e industrial.

**Parámetros técnicos de selección:**

| Parámetro | Descripción | Valor de referencia |
|---|---|:---:|
| **Potencia nominal (W)** | Consumo eléctrico real en condiciones de operación | 480 – 1.000 W |
| **Eficacia lumínica (μmol/J)** | Fotones emitidos por julio de energía eléctrica | ≥ 2,5 μmol/J |
| **PPF (μmol/s)** | Flujo total de fotones fotosintéticos emitidos | ≥ 1.200 μmol/s |
| **Espectro** | Distribución de longitudes de onda emitidas | Full spectrum (380–780 nm) con énfasis en rojo/azul |
| **Temperatura de color (K)** | Solo como referencia visual, no es parámetro agronómico principal | 3.000 – 6.500 K |
| **Uniformidad (CV)** | Coeficiente de variación del PPFD en el plano de cultivo | CV ≤ 15 % |
| **Vida útil (h)** | Horas de operación hasta degradación al 70% del PPF inicial (L70) | ≥ 50.000 h |
| **Grado de protección (IP)** | Resistencia a ingreso de polvo y agua — norma IEC 60529 | ≥ IP65 |
| **Regulación de intensidad** | Control de PPFD por señal 0-10V o PWM | 0 – 100 % |

> **Tecnología de referencia en operación AC:** Luminarias LED de 480 W con eficacia ≥ 2,7 μmol/J. Rendimiento promedio documentado: ~700 g/m² por ciclo en salas de producción estándar con CO₂ ambiente (400 – 800 ppm).

### 3.1.1.4.3 Criterios de descarte y reemplazo de luminarias

Las luminarias LED degradan su flujo de fotones a lo largo de su vida útil. El criterio de reemplazo debe basarse en medición periódica de PPFD, no en horas de operación exclusivamente.

**Criterio recomendado:** Reemplazar la luminaria cuando el PPFD medido a la distancia de trabajo especificada sea inferior al 80% del valor medido en la puesta en servicio, manteniendo la misma distancia de medición.

La medición de PPFD debe realizarse con un **quantum sensor calibrado** (quantum meter) con sensibilidad en el rango PAR (400–700 nm), conforme a los procedimientos de calibración del fabricante.

---

## 3.1.1.5 Automatización

### 3.1.1.5.1 Variables de proceso automatizables en sistema indoor

El sistema indoor es, por definición, el sistema con mayor potencial de automatización dentro de los modelos de producción de cannabis. La totalidad de las variables críticas de proceso son susceptibles de medición continua y control automático.

| Variable | Sensor típico | Actuador | Nivel de automatización |
|---|---|---|:---:|
| Temperatura del aire | PT100 / NTC / termistor | Compresor, resistencia, válvula de expansión | ✓ Rutinario |
| Humedad relativa (HR) | Sensor capacitivo | Humidificador, deshumidificador, ventilación | ✓ Rutinario |
| Concentración de CO₂ | Sensor NDIR (infrarrojo no dispersivo) | Válvula de dosificación de CO₂ | ✓ Rutinario |
| Fotoperíodo | Timer digital / controlador | Relé de iluminación, dimmer 0-10V | ✓ Rutinario |
| Intensidad lumínica (PPFD) | Quantum sensor (PAR) | Dimmer / regulador de potencia LED | ✓ Intermedio |
| pH de la solución nutritiva | Electrodo de pH | Dosificador ácido / base | ✓ Rutinario |
| CE de la solución nutritiva | Celda de conductividad | Dosificador de solución concentrada | ✓ Rutinario |
| Temperatura de la zona radicular | PT100 sumergible | Calentador de depósito / enfriador | ✓ Intermedio |
| Presión diferencial (salas GMP) | Transductor de presión | Variador de frecuencia en extractor | ✓ Avanzado |

### 3.1.1.5.2 Arquitectura de control en sala indoor

La arquitectura de control de una sala indoor puede organizarse en tres niveles de complejidad, según la escala y el grado de exigencia del sistema:

**Nivel 1 — Controlador ambiental independiente:**
Solución adecuada para salas experimentales o de pequeña escala (Clase A-B). Un controlador dedicado (como el Bluelab Pro Controller o equivalente) gestiona un conjunto limitado de variables de forma integrada —pH, CE, temperatura— con alarmas y registro básico.

- Ventaja: Implementación rápida, bajo costo inicial, operación intuitiva.
- Limitación: Capacidad de integración limitada, escalabilidad restringida, registro de datos propietario.

**Nivel 2 — PLC con HMI local:**
Solución adecuada para salas comerciales (Clase B-C). Un Controlador Lógico Programable (PLC) gestiona múltiples variables y actuadores de forma coordinada, con visualización local en pantalla HMI y capacidad de registro histórico.

- Arquitectura de referencia: PLC Siemens S7-1200 / S7-1500 + HMI Siemens KTP / TP.
- Ventaja: Alta capacidad de integración, lógica de control personalizable, comunicación industrial (Modbus, PROFIBUS, PROFINET, OPC-UA).
- Limitación: Mayor inversión inicial, requiere ingeniería de programación.

**Nivel 3 — SCADA distribuido:**
Solución adecuada para unidades de producción de múltiples salas o plantas (Clase C + escalas industriales). El sistema SCADA provee supervisión centralizada, alarmas, tendencias históricas, gestión de usuarios y capacidad de integración con sistemas ERP o MES.

- Ventaja: Visibilidad total del proceso, soporte para múltiples sitios, generación automática de reportes.
- Limitación: Mayor complejidad de implementación y mantenimiento.

### 3.1.1.5.3 IoT industrial en sala indoor

La implementación de sensores conectados mediante protocolos IoT (MQTT, HTTP/REST sobre TCP/IP) permite la captura de datos en tiempo real hacia plataformas de visualización y almacenamiento en la nube o servidores locales.

Las ventajas del enfoque IoT en sala indoor incluyen:
- Monitoreo remoto desde dispositivos móviles o PC.
- Generación de dashboards operativos con variables en tiempo real.
- Almacenamiento histórico de series de tiempo para análisis de tendencias.
- Alertas automáticas ante desvíos de proceso (push notification, email, SMS).

> **Nota de implementación:** La integración IoT no reemplaza el sistema de control local (PLC o controlador dedicado). El IoT opera como capa de monitoreo y visualización superpuesta al sistema de control de proceso. La lógica de control debe residir siempre en el dispositivo de campo (PLC, controlador), y no depender de la conectividad de red para su funcionamiento.

---

## 3.1.1.6 Variables Críticas

### 3.1.1.6.1 Tabla de variables críticas — sistema indoor

Las siguientes variables son las que determinan de forma directa el rendimiento y la calidad del producto en un sistema indoor. Para cada variable se indica el rango operativo de referencia, el rango de alarma y el impacto de la desviación.

| Variable | Fase | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **Temperatura del aire (°C)** | Vegetativo | 22 – 26 °C | < 18 / > 30 °C | Estrés térmico, reducción de tasa fotosintética, incremento de susceptibilidad a patógenos |
| **Temperatura del aire (°C)** | Floración — día | 22 – 26 °C | < 18 / > 28 °C | A > 28 °C: degradación de terpenos, reducción de potencia de cannabinoides |
| **Temperatura del aire (°C)** | Floración — noche | 18 – 22 °C | < 15 / > 25 °C | Diferencial día/noche recomendado: 4–6 °C. Favorece síntesis de antocianinas en variedades susceptibles |
| **Humedad relativa (%)** | Propagación | 70 – 80 % | < 60 / > 90 % | HR < 60 %: estrés hídrico en clones sin raíz. HR > 90 %: condensación, riesgo de *Botrytis* |
| **Humedad relativa (%)** | Vegetativo | 50 – 70 % | < 40 / > 80 % | HR elevada favorece desarrollo de hongos. HR baja incrementa transpiración y demanda hídrica |
| **Humedad relativa (%)** | Floración | 40 – 55 % | < 35 / > 65 % | HR > 60 % en floración: riesgo crítico de *Botrytis cinerea* en inflorescencias |
| **CO₂ (ppm)** | Vegetativo / Floración | 400 – 800 ppm | < 300 / > 1.500 ppm | < 300 ppm: limitación fotosintética. Con suplementación: hasta 1.200–1.500 ppm incrementa rendimiento |
| **PPFD (μmol/m²/s)** | Floración | 600 – 1.000 | < 400 / > 1.500 | < 400: suboptimización de fotosíntesis. > 1.500 sin CO₂ adicional: fotoinhibición posible |
| **DLI (mol/m²/día)** | Floración | 35 – 55 | < 25 / > 65 | DLI = PPFD × horas × 0,0036. Variable integradora de la dosis lumínica diaria |
| **pH — solución nutritiva** | Todas | 5,8 – 6,2 | < 5,5 / > 6,8 | pH fuera de rango: precipitación de nutrientes, deficiencias por insolubilidad, toxicidades |
| **CE — solución nutritiva (mS/cm)** | Vegetativo | 1,0 – 1,6 | < 0,8 / > 2,0 | CE elevada: estrés osmótico. CE baja: déficit nutricional |
| **CE — solución nutritiva (mS/cm)** | Floración | 1,6 – 2,4 | < 1,2 / > 3,0 | Incremento progresivo hacia semana 4–5 de floración. Reducción en las últimas semanas (flushing) |
| **VPD — Déficit de presión de vapor (kPa)** | Floración | 0,8 – 1,2 kPa | < 0,4 / > 1,6 kPa | VPD es función de temperatura y HR. Variable unificadora del estrés hídrico estomático |

### 3.1.1.6.2 VPD — Déficit de Presión de Vapor

El **VPD** (Vapor Pressure Deficit) es la diferencia entre la presión de vapor del agua en el aire saturado a una temperatura dada y la presión de vapor real del aire. Es la variable que mejor describe el potencial de transpiración de la planta en un momento determinado.

```
VPD (kPa) = Presión de vapor de saturación (kPa) − Presión de vapor actual (kPa)

Presión de vapor de saturación = 0,6108 × e^(17,27 × T / (T + 237,3))   [T en °C]
Presión de vapor actual = HR (%) / 100 × Presión de vapor de saturación
```

El manejo del VPD como variable de control (en lugar de HR exclusivamente) permite optimizar la tasa de transpiración y el transporte de nutrientes, al tiempo que reduce el riesgo de patógenos fúngicos.

> **Referencia:** Boulard, T.; Baille, A. (1993). *A simple greenhouse climate control model.* Agricultural and Forest Meteorology, 65(3-4), 145–157.

---

## 3.1.1.7 Trazabilidad

### 3.1.1.7.1 Puntos de registro en sistema indoor

En un sistema indoor, los siguientes eventos deben generar un registro de trazabilidad verificable:

| Evento | Datos mínimos a registrar |
|---|---|
| **Ingreso de material vegetal** | Identificador de lote, genotipo, cantidad de unidades, fecha, operador |
| **Inicio de cada fase** | ID de lote, fecha, sala, operador, parámetros de inicio de fase |
| **Aplicación de insumos** | Producto, dosis, lote del insumo, fecha, operador, método de aplicación |
| **Desvío de proceso** | Variable desviada, valor registrado, valor especificado, duración del desvío, acción correctiva |
| **Medición de variables de proceso** | Temperatura, HR, CO₂, pH, CE: valor, fecha/hora, equipo de medición, ID de calibración |
| **Cosecha** | ID de lote, fecha, sala, peso fresco, operador |
| **Ingreso a clasificación / procesamiento** | ID de lote, fecha, destino, peso, condiciones de traslado |

### 3.1.1.7.2 Identificación física del material vegetal

Cada unidad de material vegetal (planta, bandeja, módulo) dentro de la sala indoor debe tener asignado un **identificador único** físico, vinculado al registro digital del lote.

Métodos de identificación compatibles con el entorno de sala indoor:

| Método | Ventajas | Limitaciones |
|---|---|---|
| Etiqueta con código QR impresa en material resistente a humedad | Bajo costo, lectura universal | Requiere escaneo manual |
| Etiqueta con código de barras (RFID no recomendado en zonas húmedas) | Lectura rápida | Requiere superficie plana |
| Numeración alfanumérica en etiqueta plástica | Simple, sin tecnología | Requiere transcripción manual |

---

## 3.1.1.8 Escalabilidad

### 3.1.1.8.1 Módulo mínimo replicable

El criterio de diseño para escalabilidad en sistemas indoor es la definición de un **módulo mínimo replicable**: la unidad de producción más pequeña que contiene todos los subsistemas necesarios para operar de forma autónoma y que puede replicarse para aumentar la capacidad productiva sin modificar la lógica de proceso.

Un módulo típico para producción indoor se compone de:
- 1 sala de producción (área 20–50 m²)
- 1 zona de antecámara / transición
- Conexiones independizadas a los sistemas centrales de agua, electricidad y climatización

La escalabilidad se logra replicando el módulo, no rediseñando el sistema.

### 3.1.1.8.2 Limitaciones de escalabilidad del sistema indoor

El sistema indoor tiene limitaciones de escalabilidad intrínsecas que deben reconocerse en el diseño:

| Limitación | Descripción |
|---|---|
| **Costo energético creciente** | El consumo de electricidad por m² es constante. A mayor escala, el costo energético absoluto es mayor que en sistemas de producción con luz natural. |
| **Inversión en infraestructura** | El costo de construcción por m² de un sistema indoor es significativamente mayor que un greenhouse equivalente. |
| **Superficie máxima práctica** | Salas de producción indoor superiores a 500–1.000 m² presentan dificultades de homogeneidad ambiental y complejidad de mantenimiento. La alternativa a esa escala es el greenhouse. |

> **Conclusión de diseño:** Para escalas superiores a 500 m² de producción bajo control ambiental, el análisis técnico-económico debe evaluar la transición a greenhouse con climatización activa (ver sección 3.1.3). El sistema indoor puro se justifica técnicamente cuando los requisitos de control ambiental, exclusión de patógenos externos o cumplimiento normativo no pueden satisfacerse en otro sistema.

---

## 3.1.1.9 Caso de Ingeniería

### AC-REF-001 — Sala Automatizada de Producción Indoor

**Referencia interna:** AC-REF-001  
**Escala:** Nivel 2 — Sala Comercial  
**Sistema:** Indoor — Cultivo en contenedor  
**Estado:** Operativo

---

La sala de producción de referencia de Alquimista Cannábico opera bajo las siguientes condiciones de diseño y parámetros operativos documentados:

**Equipamiento de iluminación:**

| Parámetro | Valor |
|---|---|
| Tipo de luminaria | LED de espectro completo |
| Potencia por unidad | 480 W |
| PPFD estimada a 45 cm de distancia | 900 – 1.100 μmol/m²/s |
| Fotoperíodo — vegetativo | 18 h luz / 6 h oscuridad |
| Fotoperíodo — floración | 12 h luz / 12 h oscuridad |

**Sistema de control ambiental:**

| Parámetro | Valor |
|---|---|
| Controlador | Bluelab Pro Controller |
| Variables monitoreadas | pH, CE, temperatura de solución nutritiva |
| Sistema de monitoreo ambiental | IoT con registro continuo |
| Visualización | Dashboard operativo |

**Resultados productivos documentados:**

| Métrica | Valor |
|---|---|
| Rendimiento promedio por ciclo | ~700 g/m² (flor seca) |
| Sistema de cultivo | Contenedor — sustrato orgánico / coco |
| Ciclos anuales completados | Variable según genotipo |

**Observaciones técnicas:**

El rendimiento de ~700 g/m² se obtuvo bajo condiciones de manejo agronómico intensivo, con genéticas seleccionadas, iluminación LED de 480 W y control ambiental activo. Este valor no debe utilizarse como referencia genérica para el sistema indoor, sino como benchmark de la operación específica bajo las condiciones descritas.

Los datos de esta operación se utilizan en este manual para:
1. Ilustrar el impacto de la iluminación y el control ambiental sobre el rendimiento.
2. Establecer puntos de comparación entre escalas y sistemas de producción.
3. Validar los parámetros operativos descritos en las secciones de variables críticas.

---

## 3.1.1.10 Referencias

| Referencia | Descripción |
|---|---|
| Chandra, S. et al. (2015) | *Light dependence of photosynthesis in Cannabis sativa L.* Journal of Applied Research on Medicinal and Aromatic Plants, 2(2), 39–47. |
| Potter, D.J. (2014) | *The propagation, characterisation and optimisation of Cannabis sativa L. as a phytopharmaceutical.* Tesis doctoral. King's College London. |
| Boulard, T.; Baille, A. (1993) | *A simple greenhouse climate control model.* Agricultural and Forest Meteorology, 65(3-4), 145–157. |
| ASHRAE 62.1 (2022) | *Ventilation and Acceptable Indoor Air Quality.* American Society of Heating, Refrigerating and Air-Conditioning Engineers. |
| IEC 60529 (2013) | *Degrees of protection provided by enclosures (IP Code).* International Electrotechnical Commission. |
| ISA-5.1-2009 | *Instrumentation Symbols and Identification.* International Society of Automation. |
| WHO GACP (2003) | *Good Agricultural and Collection Practices for Medicinal Plants.* World Health Organization. |
| EU GMP Annex 1 (2022) | *Manufacture of Sterile Medicinal Products.* European Commission. |
| Rodriguez-Morrison, V. et al. (2021) | *Cannabis inflorescence yield and potency are significantly affected by long-term high intensity light.* PLOS ONE, 16(11). |
| Pennisi, G. et al. (2019) | *Optimal lighting intensity and quality for indoor cultivation of Cannabis sativa.* Industrial Crops and Products, 155, 112831. |

---

## Apéndice de Diseño — Sección 3.1.1

> Esta sección contiene instrucciones exclusivas para el equipo de diseño editorial. No forma parte del contenido técnico del manual.

### Diagramas sugeridos

| N° | Descripción | Tipo |
|:---:|---|---|
| D-3.1.1-01 | Diagrama de bloques de subsistemas del sistema indoor | Diagrama de bloques técnico |
| D-3.1.1-02 | Layout típico de sala de producción indoor (vista en planta) | Plano esquemático |
| D-3.1.1-03 | Curva de PPFD vs. distancia para luminaria LED 480 W | Gráfico de línea |
| D-3.1.1-04 | Diagrama de flujo de aire en sala con climatización lateral / superior | Diagrama de fluido |
| D-3.1.1-05 | Curva de VPD en función de temperatura y HR | Mapa de calor (heatmap) |
| D-3.1.1-06 | Arquitectura de control de tres niveles (controlador / PLC / SCADA) | Diagrama de arquitectura de sistemas |
| D-3.1.1-07 | Ciclo productivo indoor con fotoperíodos y duraciones de fase | Diagrama de Gantt técnico |

### Fotografías sugeridas

| N° | Descripción | Observaciones |
|:---:|---|---|
| F-3.1.1-01 | Vista general de sala indoor en fase de floración | Luminarias encendidas, dosel uniforme |
| F-3.1.1-02 | Detalle de luminaria LED 480 W montada en sala | Con dimensiones de referencia |
| F-3.1.1-03 | Controlador Bluelab Pro instalado en panel | Con conexiones visibles |
| F-3.1.1-04 | Medición de PPFD con quantum meter sobre el dosel | En condición de operación real |
| F-3.1.1-05 | Antecámara de ingreso a sala de producción | Con elementos de higiene (calzado, indumentaria) |
| F-3.1.1-06 | Dashboard operativo en pantalla — variables en tiempo real | Sin datos sensibles de producción |

### Tablas sugeridas (para versión impresa)

| N° | Descripción |
|:---:|---|
| T-3.1.1-01 | Especificaciones técnicas comparativas de luminarias LED del mercado |
| T-3.1.1-02 | Valores de VPD para diferentes combinaciones de temperatura y HR |
| T-3.1.1-03 | Carga térmica estimada por m² según potencia de iluminación instalada |
| T-3.1.1-04 | Checklist de puesta en marcha de sala indoor |

### Notas para el diseñador

- Los diagramas ASCII incluidos en el documento son placeholders. Deben reemplazarse por gráficos vectoriales producidos en Illustrator, Inkscape o equivalente.
- La paleta cromática de los diagramas es: fondo blanco (#FFFFFF), líneas y marcos naranjas (#E06000 o similar), texto negro (#1A1A1A), grises de soporte (#AAAAAA).
- Los diagramas de flujo de proceso deben seguir la simbología ISA-5.1.
- Los cuadros de datos técnicos (tablas de variables críticas) deben tipografiarse con fuente monoespaciada en los valores numéricos.
- El encabezado de sección con el marco tipo ╔══╗ debe conservarse en la versión impresa como elemento gráfico. Adaptar a diseño editorial conservando la estructura.
- Los cuadros de **Nota para el diseñador** son instrucciones internas; no deben aparecer en la versión publicada.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.1.1 — SISTEMAS DE PRODUCCIÓN: INDOOR
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [CHAPTER 00 — Filosofía](../00_filosofia/AC-TEM-001_CH00_Filosofia.md)*  
*Siguiente sección: [§ 3.1.2 — Outdoor](./AC-TEM-001_CH03_3.1.2_Outdoor.md)*  
*Volver a: [Índice General](../README.md)*
