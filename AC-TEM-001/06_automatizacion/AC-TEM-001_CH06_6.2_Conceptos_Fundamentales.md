<!--
  AC-TEM-001 — ALQUIMISTA CANNÁBICO
  TECHNICAL ENGINEERING MANUAL
  ─────────────────────────────────────────────────────────────────────────────
  Archivo     : AC-TEM-001_CH06_6.2_Conceptos_Fundamentales.md
  Capítulo    : 06 — Automatización Industrial
  Sección     : 6.2 — Conceptos Fundamentales
  Versión     : 1.0
  Estado      : En redacción
  Autor       : Equipo Técnico Editorial — Alquimista Cannábico
  ─────────────────────────────────────────────────────────────────────────────
-->

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL                                      ║
║  § 6.2 — CONCEPTOS FUNDAMENTALES                                             ║
║                                                                              ║
║  AC-TEM-001 // ALQUIMISTA CANNÁBICO // TECHNICAL ENGINEERING MANUAL         ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## Índice de la Sección

| Subsección | Título |
|:---:|---|
| 6.2.1 | Lógica de Control Lazo Cerrado y Control PID |
| 6.2.2 | Señales Digitales vs. Analógicas e Instrumentación |
| 6.2.3 | Redes y Protocolos de Comunicación Industrial |
| 6.2.4 | Referencias |

---

## 6.2.1 Lógica de Control Lazo Cerrado y Control PID

El control de lazo cerrado ajusta de forma continua la acción de un actuador basándose en la desviación (error) entre una variable medida y su punto de consigna (*setpoint*). El algoritmo Proporcional-Integral-Derivativo (PID) calcula la señal de control en base a tres términos:

$$u(t) = K_p \, e(t) + K_i \int_{0}^{t} e(\tau) \, d\tau + K_d \, \frac{de(t)}{dt}$$

- **Término Proporcional ($K_p$):** Proporcional al error instantáneo.
- **Término Integral ($K_i$):** Acumula el error histórico para eliminar el error en estado estacionario.
- **Término Derivativo ($K_d$):** Responde a la velocidad de cambio del error, previniendo sobreoscilaciones.

---

## 6.2.2 Señales Digitales vs. Analógicas e Instrumentación

- **Señales Digitales:** Estados lógicos ON/OFF (ej. final de carrera de persiana, encendido de bomba). Típicamente $24\text{ VCC}$.
- **Señales Analógicas:** Valores continuos de variables físicas. El estándar industrial es el lazo de corriente de **4 a 20 mA** debido a su alta inmunidad al ruido electromagnético en distancias largas y su capacidad de detectar fallas de cable roto (corriente $< 4\text{ mA}$).

---

## 6.2.3 Redes y Protocolos de Comunicación Industrial

El sistema de control distribuye la información mediante protocolos normalizados:
- **PROFINET:** Red basada en Ethernet industrial de alta velocidad para la comunicación determinista en tiempo real entre el PLC y la periferia distribuida o variadores.
- **Modbus RTU/TCP:** Protocolo simple y universal para integrar instrumentación de terceros (analizadores de red eléctrica, caudalímetros).
- **OPC-UA:** Estándar abierto y seguro para la transmisión de datos históricos del SCADA hacia bases de datos externas e integraciones IoT.

---

## 6.2.4 Referencias

1. Astrom, K.J. and Hagglund, T. (2006). *Advanced PID Control.* ISA.
2. Smith, C.L. (2009). *Practical Process Control.* Wiley.
3. IEC 61158: *Industrial communication networks.* IEC.
4. ISA-5.1. *Instrumentation Symbols.* ISA.

---

<div align="center">

```
─────────────────────────────────────────────────────────────────────────────
  § 6.2 — CONCEPTOS FUNDAMENTALES
  CHAPTER 06 — AUTOMATIZACIÓN INDUSTRIAL // AC-TEM-001 v1.0
  Estado: En redacción
─────────────────────────────────────────────────────────────────────────────
```

</div>

---

*Sección anterior: [§ 6.1 — Introducción](./AC-TEM-001_CH06_6.1_Introduccion.md)*  
*Siguiente sección: [§ 6.3 — Ingeniería](./AC-TEM-001_CH06_6.3_Ingenieria.md)*  
*Volver a: [Índice General](../README.md)*
