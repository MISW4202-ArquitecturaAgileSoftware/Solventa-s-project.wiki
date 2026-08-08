# Problema a resolver

> [!IMPORTANT]
> **Solventa** surge en 2026 como una aseguradora digital construida desde cero, con una propuesta de valor centrada en **cotizar, suscribir, emitir y pagar siniestros de manera casi inmediata**, integrada dentro del canal de un tercero.

Esta capacidad se apoya en información proveniente de terceros:

- **Open Finance**
- **Open Data**
- **Verificación KYC/AML**
- **Pasarelas de pago**

---

## Reto arquitectónico

El eje del diseño es el desarrollo de un **orquestador de integraciones** capaz de sostener:

- un **presupuesto de latencia bajo**;
- una **alta disponibilidad mensual**.

Cada dependencia externa introduce comportamientos y tiempos de respuesta que Solventa no gobierna directamente.

> [!WARNING]
> La arquitectura debe ser capaz de **absorber la variabilidad de los proveedores externos** y mantener el nivel de servicio comprometido.

---

## Seguridad y cumplimiento

A la vez, el orquestador maneja **datos financieros y personales de alta sensibilidad**, lo que exige:

- gestionar **consentimiento revocable**;
- mantener **trazabilidad regulatoria**;
- cumplir con las leyes vigentes de cada país donde Solventa ejecuta operaciones comerciales.

> [!NOTE]
> El problema arquitectónico combina dos retos principales: mantener la continuidad del servicio frente a dependencias externas y proteger información sensible bajo requisitos regulatorios.