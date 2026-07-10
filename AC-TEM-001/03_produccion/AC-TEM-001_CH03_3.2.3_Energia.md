<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH03_3.2.3_Energia.md
  Capítulo    : 03 — Producción
  Sección     : 3.2.3 — Infraestructura / Energía
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 03 — PRODUCCIÓN                                                     ║
║  § 3.2.3 — INFRAESTRUCTURA: ENERGÍA                                          ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 3.2.3.1 | Introducción |
| 3.2.3.2 | Consumo Energético en Cultivo Bajo Ambiente Controlado |
| 3.2.3.3 | Infraestructura Eléctrica y Distribución de Potencia |
| 3.2.3.4 | Criterios de Eficiencia Energética e Ingeniería de Reducción |
| 3.2.3.5 | Integración de Energías Renovables y Almacenamiento (BESS) |
| 3.2.3.6 | Sistemas de Monitoreo de Energía y Telemetría |
| 3.2.3.7 | Variables Críticas Eléctricas |
| 3.2.3.8 | Caso de Estudio: Auditoría Energética en Sala AC-REF-001 |
| 3.2.3.9 | Referencias |
| — | Apéndice de diseño |

---

## 3.2.3.1 Introducción

### Objetivo de la sección

Definir los requerimientos de potencia, criterios de diseño eléctrico y estrategias de eficiencia energética aplicables a instalaciones industriales de cultivo de cannabis medicinal.

### Contexto

El cultivo de cannabis en sistemas indoor y greenhouse tecnificados es una de las actividades agrícolas con mayor consumo de energía por unidad de superficie. La necesidad de mantener iluminación artificial de alta intensidad y un control higrométrico estricto exige una infraestructura eléctrica robusta, segura y eficiente para garantizar la rentabilidad operativa y la seguridad funcional de los procesos.

---

## 3.2.3.2 Consumo Energético en Cultivo Bajo Ambiente Controlado

El consumo total de energía eléctrica en una sala de producción típica indoor se distribuye de la siguiente manera:

```
  ┌────────────────────────────────────────────────────────────┐
  │         DISTRIBUCIÓN DEL CONSUMO ELÉCTRICO INDOOR          │
  │                                                            │
  │  [ Iluminación LED/HPS ] ──────────────────> 50 - 60 %     │
  │  [ Climatización HVAC-D ] ─────────────────> 30 - 40 %     │
  │  [ Sistemas de Agua y Bombas ] ────────────>  5 - 10 %     │
  │  [ Sistemas de Control y Monitoreo ] ──────>  1 -  2 %     │
  └────────────────────────────────────────────────────────────┘
```

### 3.2.3.2.1 Métricas de Eficiencia Energética

- **Demanda Específica de Potencia:** Medida en W/m² de área de dosel de cultivo. Rango típico indoor: 300–600 W/m².
- **Consumo Unitario por Producto:** Cantidad de energía consumida por gramo de flor seca comercializable producido (kWh/g). Benchmarks de eficiencia excelentes se sitúan por debajo de **1,5 – 2,5 kWh/g**.
- **Consumo Específico Industrial:** Medido en kWh por kilogramo de producto (kWh/kg). Rango típico de la industria: 2.000 a 6.000 kWh/kg.

---

## 3.2.3.3 Infraestructura Eléctrica y Distribución de Potencia

El diseño de la red eléctrica se basa en la norma **IEC 60364** (Instalaciones eléctricas en edificios) y comprende los siguientes subsistemas:

- **Tablero General de Baja Tensión (TGBT):** Centraliza la acometida eléctrica y distribuye la potencia hacia los tableros seccionales. Equipado con interruptores de caja moldeada y analizador de red inteligente en la cabecera.
- **Factor de Potencia (FP) y Corrección de Reactiva:** El uso masivo de balastos y drivers electrónicos genera reactiva de carácter capacitivo e inductivo. Se requiere la instalación de un **Banco Automático de Capacitores** para mantener el FP ≥ 0,95, previniendo penalizaciones por parte de la empresa distribuidora de energía.
- **Sistemas de Respaldo Crítico (Generadores y UPS):** Las interrupciones en el fotoperíodo durante floración o fallas en el control climático por más de 30 minutos pueden destruir lotes enteros de alta genética.
  - **UPS de Doble Conversión:** Protege los sistemas de automatización, PLCs, sensores y el SCADA, manteniendo la integridad de los datos.
  - **Grupo Electrógeno Diésel:** Dimensionado para soportar la carga del HVAC y el fertirriego esencial en caso de corte del suministro eléctrico de red.

---

## 3.2.3.4 Criterios de Eficiencia Energética e Ingeniería de Reducción

- **Variadores de Frecuencia (VFD):** La instalación de VFDs en los motores de las bombas de riego y en los extractores de aire de los climatizadores permite ajustar la velocidad de giro según la demanda del proceso, logrando ahorros energéticos de hasta un 30-50% en comparación con controles tipo ON/OFF.
- **Análisis de Costo Total de Propiedad (TCO) LED vs. HPS:** Aunque el CAPEX inicial de las luminarias LED es de 3 a 5 veces superior al de HPS, su menor consumo eléctrico (hasta un 40% menos) y su menor disipación térmica sensible reducen significativamente el OPEX de la instalación, amortizando la inversión en un período inferior a 24 meses.

---

## 3.2.3.5 Integración de Energías Renovables y Almacenamiento (BESS)

La integración de energía solar fotovoltaica mitiga el impacto de las tarifas eléctricas:

- **Dimensionamiento de Arreglos Fotovoltaicos:** Orientados a cubrir la demanda diurna de la planta.
- **Sistemas BESS (Battery Energy Storage Systems):** Empleo de bancos de baterías de Ion-Litio (LiFePO4) para almacenar el excedente de generación solar diurna y utilizarlo durante las horas de fotoperíodo nocturno del cultivo (las cuales suelen planificarse en horas de tarifas de red de valle nocturno).

---

## 3.2.3.6 Sistemas de Monitoreo de Energía y Telemetría

Se instalan medidores de energía multicanal montados en riel DIN en cada uno de los circuitos de potencia crítica (Iluminación, HVAC, Fertirriego). Estos dispositivos transmiten datos mediante protocolos industriales (Modbus RTU o OPC-UA) hacia el SCADA principal, generando KPIs como el **gCO₂ emitido por gramo de cannabinoides producidos**.

---

## 3.2.3.7 Variables Críticas Eléctricas

| Variable | Valor Operativo Nominal | Rango de Alarma | Impacto del Desvío |
|---|---|---|---|
| **Distorsión Armónica Total (THDv)**| < 5 % | > 8 % | Sobrecalentamiento de conductores, disparos erráticos |
| **Factor de Potencia (cos φ)** | ≥ 0,95 | < 0,90 | Penalización por reactiva, caída de tensión |
| **Tiempo de Transferencia del ATS** | < 15 segundos | > 30 segundos | Desconexión por bajo voltaje de controladores de ambiente |

---

## 3.2.3.8 Caso de Estudio: Auditoría Energética en Sala AC-REF-001

### Análisis Operativo de la Sala de Producción de Referencia

- **Potencia Instalada en Iluminación:** 12 luminarias LED de 480W = 5,76 kW.
- **Consumo Total de Sala en Operación:** ~8,5 kW promedio.
- **Energía Consumida por Ciclo de 10 Semanas:** ~14.280 kWh.
- **Rendimiento de Cosecha Seca:** 35 kg.
- **Consumo Específico Obtenido:** **0,41 kWh/g de flor seca**. Este valor representa un benchmark de alta eficiencia a nivel sudamericano debido a la optimización de los ciclos de HVAC.

---

## 3.2.3.9 Referencias

1. IEC 60364. *Low-voltage electrical installations.* International Electrotechnical Commission.
2. IEEE Standard 519. *IEEE Recommended Practice and Requirements for Harmonic Control in Electric Power Systems.*
3. Mills, E. (2012). *The carbon footprint of indoor Cannabis production.* Energy Policy, 46, 58-67.
4. Lawrence Berkeley National Laboratory (2018). *Energy use and efficiency in Cannabis cultivation.*
5. IEC 61643. *Low-voltage surge protective devices.* IEC.
6. ASTM E2223. *Standard Practice for Project Definition for Fractionation and Characterization of Solid Wastes.* ASTM.
7. IRAM 2001. *Reglamentación para la ejecución de instalaciones eléctricas en inmuebles.* Argentina.
8. Warren, G. (2015). *Grid stability and energy conservation in legal cannabis jurisdictions.* Journal of Cleaner Production.

---

## Apéndice de Diseño — Sección 3.2.3

### Diagramas sugeridos

- **D-3.2.3-01:** Diagrama unifilar eléctrico simplificado desde la acometida trifásica de media tensión, pasando por el transformador de distribución, el TGBT, y el tablero de distribución de la sala.
- **D-3.2.3-02:** Gráfico diario de carga eléctrica (perfil de demanda kW vs. hora del día) comparando el encendido secuencial de luminarias frente al encendido instantáneo para mitigar picos de demanda.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 3.2.3 — INFRAESTRUCTURA: ENERGÍA
  CHAPTER 03 — PRODUCCIÓN // AC-TEM-001 v1.0 // ALQUIMISTA CANNÁBICO
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 3.2.2 — Climatización](./AC-TEM-001_CH03_3.2.2_Climatizacion.md)*  
*Siguiente sección: [§ 3.2.4 — Agua](./AC-TEM-001_CH03_3.2.4_Agua.md)*  
*Volver a: [Índice General](../README.md)*
