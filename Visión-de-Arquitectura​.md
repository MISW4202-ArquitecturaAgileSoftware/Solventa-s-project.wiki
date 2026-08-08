# Solventa

## Problema a resolver

Solventa surge en 2026 como una aseguradora digital construida desde cero, con una propuesta de valor centrada en cotizar, suscribir, emitir y pagar siniestros de manera casi inmediata, integrada dentro del canal de un tercero. Esa capacidad se apoya en información que proviene de terceros: Open Finance, fuentes de Open Data, verificación KYC/AML y pasarelas de pago.

El eje del diseño es el desarrollo de un orquestador de integraciones capaz de sostener un presupuesto de latencia bajo y una alta disponibilidad mensual. Cada dependencia externa introduce comportamientos y tiempos de respuesta que Solventa no gobierna directamente, de modo que la arquitectura debe absorber esa variabilidad y mantener el nivel de servicio comprometido.

A la vez, el orquestador maneja datos financieros y personales de alta sensibilidad, lo que exige gestionar consentimiento revocable y trazabilidad regulatoria conforme a las leyes vigentes de cada país donde Solventa ejecuta operaciones comerciales.

---

## Objetivos de los Stakeholders

1. Que el cliente obtenga una cotización antes de que pierda interés dentro del flujo de compra de un tercero, incluso cuando una fuente externa se demora.

2. Que un socio pueda lanzar una campaña y multiplicar el tráfico sin que el sistema se caiga ni haya que reconstruirlo, y que agregar un país no implique reescribir el núcleo.

3. Que la caída de un módulo no crítico no detenga ni la venta ni el pago de siniestros, y que un proveedor externo caído no bloquee el negocio.

4. Que la información financiera y personal esté protegida, que el consentimiento sea revocable de verdad, y que cada decisión de precio pueda reconstruirse ante actuaría o el regulador.

5. Que lanzar un ramo nuevo, ajustar una fórmula de rating o absorber un cambio regulatorio sea un cambio acotado y no un proyecto.

6. Que un socio nuevo se integre en días, que una fuente de datos nueva se incorpore detrás de un adaptador, y que la API pueda evolucionar sin romper a quienes ya la consumen.

---

## Riesgos identificados

### Disponibilidad

- Caída de una instancia de un microservicio crítico.
- Caída de una zona de disponibilidad.
- Caída completa de una región.
- Caída de Open Finance, KYC, pagos u otro tercero.
- Falla de base de datos.
- Despliegue defectuoso.
- Sobrecarga o ataque que agote recursos.
- Pérdida de mensajes o transacciones.

### Seguridad

- Acceso no autorizado a datos financieros.
- Exposición de PII.
- Robo de información durante comunicaciones.
- Compromiso de información almacenada.
- Uso de Open Finance sin consentimiento válido.
- Credenciales/API keys comprometidas.
- Ataques contra las APIs.
- Imposibilidad de reconstruir una decisión.
- Fraude en siniestros/pagos.

---

## Restricciones

### Restricciones de Negocio

- La arquitectura debe ser diseñada y validada en un plazo máximo de 8 semanas.
- El proyecto será realizado por un equipo reducido y fijo de 4–5 personas.
- Se cuenta con un presupuesto de operación acotado, por lo que el costo de infraestructura debe ser controlado.
- La plataforma depende de múltiples proveedores externos, cuya disponibilidad no está bajo el control de Solventa.
- La arquitectura debe poder adaptarse a una regulación de Finanzas Abiertas en evolución.
- La solución debe considerar la futura expansión regional del negocio y su facilidad de modificación debe permitir que el sistema se adapte a las regulaciones de la región objetivo.

### Restricciones de Tecnología

- Los experimentos de arquitectura deben desarrollarse utilizando Python y Flask.
- La solución debe adoptar un estilo arquitectónico de microservicios.
- Se propone utilizar tecnologías open source para persistencia, por ejemplo, PostgreSQL.
- Se propone utilizar un mecanismo de mensajería/eventos open source.
- Los servicios deben poder empaquetarse y desplegarse mediante contenedores Docker.
- La arquitectura seguirá un enfoque cloud-first, con capacidad de despliegue multi-zona y eventualmente multi-región.
- El proyecto es greenfield, por lo que no existen sistemas legados que condicionen el diseño.
