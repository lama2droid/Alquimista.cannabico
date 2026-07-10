<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.2.5_Fertirriego.md
  Capítulo    : 03 — Producción
  Sección     : 3.2.5 — Infraestructura / Fertirriego
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.2.5 — INFRAESTRUCTURA: FERTIRRIEGO                                       ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.2.5.1 | Introducción y Alcance del Fertirriego |
| 3.2.5.2 | Métodos de Aplicación y Sustratos Hortícolas |
| 3.2.5.3 | Lógica de Sistemas Abiertos vs. Recirculantes |
| 3.2.5.4 | Preparación y Dinámica de Soluciones Nutritivas |
| 3.2.5.5 | Ingeniería del Equipamiento de Inyección y Dosificación |
| 3.2.5.6 | Estrategias de Riego y Lógica de Control |
| 3.2.5.7 | Variables Críticas y Puntos de Control |
| 3.2.5.8 | Trazabilidad del Riego y Nutrición |
| 3.2.5.9 | Caso de Referencia: Operación con Bluelab Pro Controller |
| 3.2.5.10 | Referencias |
| — | Apéndice de diseño |

---

## 3.2.5.1 Introducción y Alcance del Fertirriego

### Objetivo de la sección

Establecer las metodologías de cálculo, especificaciones de equipamiento y estrategias de control automático para la preparación y dosificación de soluciones fertilizadas en cultivos comerciales de *Cannabis sativa* L.

### Contexto

El fertirriego representa el acoplamiento directo entre el sistema hidráulico y la nutrición vegetal. En condiciones intensivas, la planta de cannabis requiere una disponibilidad mineral precisa que varía de forma dinámica semana a semana. El sistema de fertirriego debe asegurar que la CE, el pH, la temperatura y el volumen de la solución se mantengan dentro de rangos operativos estrictos para evitar desequilibrios osmóticos en la zona radicular.

---

## 3.2.5.2 Métodos de Aplicación y Sustratos Hortícolas

### 3.2.5.2.1 Métodos de Aplicación Comunes

- **Riego por Goteo Superficial (Drip Irrigation):** Empleo de estacas goteras individuales por contenedor. Es el método estándar para cultivo en sustrato de coco o lana de roca, permitiendo modular el volumen de agua de forma precisa por planta.
- **Flujo y Reflujo (Ebb and Flow / Inundación de Bandejas):** Adecuado para la etapa de propagación y fases vegetativas iniciales en bandejas de cultivo.
- **Sistemas NFT y DWC:** Sistemas puramente hidropónicos sin sustrato sólido, donde las raíces están en contacto directo con la solución nutritiva en flujo constante o aireada.

### 3.2.5.2.2 Propiedades de los Sustratos de Cultivo

| Sustrato | Retención de Agua (VWC) | Capacidad de Aireación | CIC (meq/100g) | Estabilidad de pH |
|---|:---:|:---:|:---:|:---:|
| **Lana de Roca (Rockwool)**| Media-Alta | Excelente (porosidad abierta)| 0 (Inerte) | Nula (sigue a la solución) |
| **Fibra de Coco** | Media | Media-Buena | 10 – 30 | Baja-Media (efecto tampón) |
| **Perlita expandida** | Muy Baja | Excelente | 0 | Inerte |

---

## 3.2.5.3 Lógica de Sistemas Abiertos vs. Recirculantes

- **Sistemas Abiertos (Drenaje a Pérdida - Run to Waste):** La solución nutritiva se aplica y el drenaje (típicamente del **20 al 30% del volumen aplicado**) se descarta o destina a otros fines. Esto previene la acumulación de sales no deseadas en el sustrato y simplifica el control microbiológico.
- **Sistemas Cerrados (Recirculantes):** El drenaje se recupera, se filtra mecánicamente, se desinfecta (mediante UV u ozono) y se re-equilibra en pH y CE antes de volver al cultivo. Minimiza el consumo hídrico y de fertilizantes en un 30-40%, pero exige un control microbiológico riguroso para evitar la dispersión de fitopatógenos como *Pythium*.

---

## 3.2.5.4 Preparación y Dinámica de Soluciones Nutritivas

### 3.2.5.4.1 Separación de Concentrados A y B

Los fertilizantes de alta concentración para cannabis se dividen obligatoriamente en dos depósitos de soluciones madre (Tanque A y Tanque B) para evitar la precipitación de compuestos insolubles:

- **Tanque A (Calcio y Hierro):** Contiene Nitrato de Calcio y Quelatos de Hierro.
- **Tanque B (Fósforo, Sulfatos y Magnesio):** Contiene Fosfato Monopotásico, Sulfato de Magnesio y microelementos quelados.

Si se mezclan Ca y SO₄ o PO₄ en altas concentraciones, precipitan en forma de Sulfato de Calcio (yeso) o Fosfato de Calcio, tapando los goteros e inutilizando la solución.

### 3.2.5.4.2 Agentes de Ajuste de pH

- **Ácido Fosfórico (H₃PO₄) / Ácido Nítrico (HNO₃):** Utilizados para bajar el pH de la solución. El ácido nítrico se prefiere en vegetativo (aporta N) y el fosfórico en floración (aporta P).
- **Hidróxido de Potasio (KOH):** Utilizado para elevar el pH de la solución de riego (aporta K).

---

## 3.2.5.5 Ingeniería del Equipamiento de Inyección y Dosificación

- **Inyectores Venturi Proporcionales:** Funcionan por efecto de caída de presión hidrodinámica (Ecuación de Bernoulli), absorbiendo de forma pasiva la solución madre de los tanques A y B.
- **Dosificación Automatizada por Bomba Peristáltica:** Controlada por un PLC o microcontrolador dedicado que ajusta la tasa de inyección de las soluciones madre en función de las lecturas en tiempo real de los sensores de pH y CE colocados en la tubería de salida.

---

## 3.2.5.6 Estrategias de Riego y Lógica de Control

La automatización del fertirriego se rige por estrategias temporales y de sensores de sustrato:

- **Fase P1 (Ramp-up / Acumulación de Humedad):** Se inicia a las 2 horas de encendida la iluminación. Consiste en pulsos cortos de riego para saturar el sustrato de forma progresiva hasta alcanzar la Capacidad de Campo.
- **Fase P2 (Mantención y Drenaje):** Riegos espaciados para mantener el contenido volumétrico de agua (VWC) y forzar el drenaje deseado para lavar las sales del sustrato.
- **Fase P3 (Secado - Dry Back):** Se detiene el riego de 2 a 4 horas antes del apagado de luces, permitiendo que el sustrato se seque de forma controlada durante la noche, favoreciendo la oxigenación de las raíces.

---

## 3.2.5.7 Variables Críticas y Puntos de Control

| Variable | Fase | Rango Operativo | Rango de Alarma | Impacto del Desvío |
|---|---|:---:|:---:|---|
| **CE de Entrada** | Floración | 1,8 – 2,4 mS/cm | < 1,2 / > 3,0 mS/cm | Deficiencias nutricionales / Quemadura osmótica radicular |
| **pH de Entrada** | Todas | 5,8 – 6,2 | < 5,4 / > 6,6 | Precipitación de iones, bloqueo de microelementos |
| **Temperatura Solución** | Todas | 18 – 21 °C | < 16 °C / > 24 °C | < 16°C limita absorción P; > 24°C propicia el desarrollo de *Pythium* |
| **Porcentaje de Drenaje** | Floración | 20 – 30 % | < 15 % / > 40 % | Acumulación de sales en sustrato / Desperdicio de nutrientes |

---

## 3.2.5.8 Trazabilidad del Riego y Nutrición

El sistema SCADA debe registrar de forma automática para cada lote:

- Volumen acumulado de riego aplicado por día.
- Historial de pH y CE de la solución inyectada.
- Historial de pH y CE del drenaje recolectado.
- Lote de fertilizantes de origen utilizado en la preparación de las soluciones madre A y B.

---

## 3.2.5.9 Caso de Referencia: Operación con Bluelab Pro Controller

En la sala automatizada de referencia de Alquimista Cannábico se utiliza el **Bluelab Pro Controller** integrado con bombas dosificadoras de pH y nutrientes en línea:

- **Lógica de Control:** Inyección de soluciones A y B en base a un setpoint de CE de 2,0 mS/cm y pH de 6,0.
- **Resultados:** Estabilidad analítica comprobada con desvíos máximos de $\pm 0,05$ unidades de pH y $\pm 0,1\text{ mS/cm}$ de CE a lo largo de ciclos productivos completos de floración.

---

## 3.2.5.10 Referencias

1. Sonneveld, C. and Voogt, W. (2009). *Plant Nutrition of Greenhouse Crops.* Springer.
2. Resh, H.M. (2013). *Hydroponic Food Production.* CRC Press.
3. Bugbee, B. (2004). *Nutrient, hormone, and drug uptake in hydroponic systems.* Acta Horticulturae.
4. Grodan Group (2021). *Steering of root zone environment for high yield Cannabis cultivation.*
5. ISO 16484-3:2005. *Building automation and control systems (BACS) — Part 3: Functions.* ISO.
6. ASTM D5907. *Standard Test Methods for Filterable Matter (Total Dissolved Solids) and Nonfilterable Matter (Total Suspended Solids) in Water.* ASTM.
7. Bluelab Corporation (2020). *Instruction Manual for Bluelab Pro Controller.*
8. Saloner, A. et al. (2020). *Response of medical Cannabis to nitrogen, phosphorus, and potassium nutrition.* Industrial Crops and Products.

---

## Apéndice de Diseño — Sección 3.2.5

### Diagramas sugeridos

- **D-3.2.5-01:** Plano de bloques del sistema de dosificación en bypass, mostrando la bomba de presurización, el colector con sensores de pH/CE y la inyección por bombas peristánticas.
- **D-3.2.5-02:** Gráfico de evolución de VWC y CE de sustrato durante un día completo de cultivo, ilustrando el dry-back nocturno y los pulsos de fertirriego diurnos.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.2.5 — INFRAESTRUCTURA: FERTIRRIEGO
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.2.4 — Agua](./AC-TEM-001_CH03_3.2.4_Agua.md)*  
*Siguiente sección: [§ 3.3 — Material Vegetal](./AC-TEM-001_CH03_3.3_Material_Vegetal.md)*  
*Volver a: [Índice General](../README.md)*
