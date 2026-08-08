# Backlog inicial de ASR


---

## Glosario de abreviaturas

| Atributo de calidad |
|---|
| **DIS** — Disponibilidad |
| **SEG** — Seguridad | 
---

## 1. Backlog inicial de 10 ASR

### 1.1 Escenario de calidad

| ASR | AC | Nombre | Fuente | Estímulo | Ambiente | Artefacto | Respuesta | Medida |
|:---:|:---:|---|---|---|---|---|---|---|
| **ASR-01** | DIS | Disponibilidad de journeys críticos | Cliente asegurado | Solicita utilizar un journey crítico | Operación normal 24/7 | Journeys de venta y siniestros | Mantener disponibles los journeys críticos | Disponibilidad mensual **≥ 99,97 %** |
| **ASR-02** | DIS | Recuperación ante falla de zona | Infraestructura cloud | Falla una zona de disponibilidad | Operación con falla de zona | Servicios críticos | Recuperar o continuar la operación desde infraestructura disponible | **RTO ≤ 10 minutos** |
| **ASR-03** | DIS | Preservación de datos ante falla de zona | Infraestructura cloud | Falla una zona de disponibilidad | Operación con falla de zona | Datos de los servicios críticos | Preservar el estado reciente de los datos | **RPO ≤ 30 segundos** |
| **ASR-04** | DIS | Continuidad ante caída de Open Finance | Open Finance | Open Finance deja de estar disponible | Journey de venta | Perfilamiento y venta | Continuar el journey utilizando perfil en caché o degradación controlada | Disponibilidad del journey **≥ 99,9 %** |
| **ASR-05** | DIS | Despliegues sin interrupción | Equipo Dev/SRE | Realiza un despliegue | Producción; varios despliegues al día | Servicios desplegados | Mantener el servicio disponible durante el despliegue | **Cero downtime** |
| **ASR-06** | SEG | Revocación de consentimiento de Open Finance | Cliente asegurado | Revoca su consentimiento | Operación normal | Gestión de consentimiento y acceso a Open Finance | Suspender el acceso derivado del consentimiento revocado | Revocación efectiva en **≤ 5 minutos** |
| **ASR-07** | SEG | Trazabilidad de decisiones de suscripción | Actuaría | Solicita justificar un precio o decisión | Auditoría de una decisión | Decisión de suscripción | Reconstruir la decisión con sus datos, reglas y evidencia asociada | **100 %** de las decisiones de suscripción trazables y reconstruibles |
| **ASR-08** | SEG | Detección y bloqueo de ataques a APIs | Actor malicioso | Ataca una API | Operación en línea | APIs de Solventa | Detectar y bloquear el patrón anómalo | Detección y bloqueo en **≤ 1 segundo** |
| **ASR-09** | SEG | Protección de datos sensibles en tránsito | Componente que transmite información | Transmite datos personales o financieros sensibles | Operación normal | Comunicación de datos sensibles | Proteger la comunicación mediante cifrado | **Cifrado en tránsito** |
| **ASR-10** | SEG | Autorización por alcance para socios | Socio de distribución | Consume una API de Solventa | Operación normal | APIs para socios | Permitir únicamente operaciones incluidas en el alcance autorizado y rechazar las demás | **Autorización por alcance verificable** |

### 1.2 Historia y significancia arquitectónica

| ASR | AC | Historia | Significancia arquitectónica |
|:---:|:---:|---|---|
| **ASR-01** | DIS | Como cliente asegurado, quiero poder utilizar los journeys críticos de venta y siniestros de manera continua para realizar mis operaciones cuando las necesite. | Condiciona la redundancia, tolerancia a fallos, monitoreo y estrategia de recuperación de los servicios críticos. |
| **ASR-02** | DIS | Como responsable de operaciones, quiero que los servicios críticos se recuperen cuando falle una zona de disponibilidad para restablecer la operación en el tiempo requerido. | Obliga a definir redundancia entre zonas, mecanismos de failover y automatización de recuperación. |
| **ASR-03** | DIS | Como responsable de operaciones, quiero limitar la pérdida de información cuando falle una zona de disponibilidad para preservar el estado reciente del sistema. | Impacta directamente la estrategia de replicación, persistencia y recuperación de datos. |
| **ASR-04** | DIS | Como socio de distribución, quiero que la venta continúe cuando Open Finance no esté disponible para evitar interrumpir el journey del cliente. | Exige aislamiento frente a terceros y decisiones como timeout, circuit breaker, caché y degradación controlada. |
| **ASR-05** | DIS | Como equipo de desarrollo y operaciones, quiero desplegar nuevas versiones sin interrumpir el servicio para realizar despliegues frecuentes. | Condiciona la estrategia de despliegue, versionamiento, health checks y reversión. |
| **ASR-06** | SEG | Como cliente asegurado, quiero que al revocar mi consentimiento de Open Finance se suspenda oportunamente el acceso a mis datos. | Influye en identidad, autorización, propagación de permisos, auditoría y manejo de consentimiento. |
| **ASR-07** | SEG | Como responsable de cumplimiento, quiero poder reconstruir una decisión de suscripción cuando se solicite su justificación para demostrar cómo fue tomada. | Obliga a conservar evidencia, versiones de reglas, linaje de datos y registros de auditoría. |
| **ASR-08** | SEG | Como CISO, quiero que un ataque contra las APIs sea detectado y bloqueado oportunamente para proteger la plataforma. | Condiciona controles perimetrales, detección de anomalías, rate limiting, observabilidad y continuidad ante ataques. |
| **ASR-09** | SEG | Como CISO, quiero que los datos sensibles estén protegidos cuando sean transmitidos entre sistemas para evitar su exposición durante la comunicación. | Determina protocolos seguros, gestión de certificados y protección de comunicaciones entre clientes, servicios y terceros. |
| **ASR-10** | SEG | Como CISO, quiero que cuando un socio consuma las APIs solo pueda realizar las operaciones correspondientes al alcance autorizado de sus credenciales. | Impacta el modelo de autorización, aislamiento entre socios, diseño del API Gateway y administración de credenciales. |

---
## 2. Principio de trabajo

La trazabilidad esperada durante el proyecto debería mantenerse de la siguiente manera:

```mermaid
flowchart LR
    A[Caso Solventa] --> B[Escenario de calidad]
    B --> C[ASR]
    C --> D[Decisión arquitectónica]
    D --> E[Experimento]
    E --> F[Evidencia]
```

Por ejemplo:

```mermaid
flowchart LR
    A[Caída de Open Finance] --> B[ASR-04]
    B --> C["Timeout + Circuit Breaker + Caché"]
    C --> D[Experimento Flask/Python]
    D --> E[Simular caída del proveedor]
    E --> F[Medir continuidad del journey]
```
---

## 3. Conclusión

Los diez ASR propuestos cumplen con los criterios utilizados para considerar una historia de arquitectura bien formada:

1. son trazables al caso Solventa;
2. están relacionados directamente con los atributos de **Seguridad** y **Disponibilidad**;
3. son arquitectónicamente significativos;
4. mantienen un estímulo suficientemente específico;
5. contienen una respuesta observable o medible;
6. pueden convertirse en hipótesis para experimentos posteriores.

Estos ASR constituyen una primera versión del **backlog de arquitectura** y pueden documentarse como issues en GitHub, Jira, Azure DevOps o la herramienta seleccionada por el equipo.

---

**Fuente base:** Caso Solventa MISW4202 - Arquitecturas Ágiles de Software (2026).
