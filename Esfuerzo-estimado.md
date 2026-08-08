# Esfuerzo estimado

> **Plataforma Solventa** · MISW4202 Arquitecturas Ágiles de Software
> Entregable de la Semana 1 · Sprint 0 (Visión de Arquitectura)

---

## Base de cálculo

| Parámetro | Valor |
|---|---|
| Integrantes | 4 |
| Dedicación | 12 h/semana por integrante |
| Duración | 8 semanas |
| **Esfuerzo total** | **384 horas-hombre** (96 h por persona) |

Corresponde al esfuerzo de **diseñar y validar la arquitectura**, no de construir el producto completo.

Cada integrante mantiene un eje de trabajo estable durante las 8 semanas: las actividades se asignan por especialidad y todos participan en cada sprint.

---

## Ejes de trabajo

| Integrante | Eje de trabajo | Alcance principal |
|---|---|---|
| **Yoimar** | Servicios de negocio y resiliencia | Cotización, Suscripción, Perfilamiento; tácticas de detección y enmascaramiento de fallas |
| **Manfred** | Plataforma, integración y experimentación | API Gateway, simuladores de terceros, arneses de carga, caos y ataque; contenedores |
| **Jhon** | Requisitos de calidad y análisis | Escenarios e historias de arquitectura, STRIDE, diseño de experimentos y veredictos de hipótesis |
| **Martín** | Datos, trazabilidad y evidencia | Modelo de dominio e información, auditoría, observabilidad, métricas y evidencias |

---

## Cronograma

```mermaid
gantt
    title Plan de 8 semanas
    dateFormat  X
    axisFormat  %s
    section Diseño
    S0 · Visión de arquitectura        :done, s0, 0, 1
    S1 · Historias y repositorio       :s1, 1, 1
    S2 · Vistas y asincronía           :s2, 2, 2
    S4 · Seguridad (STRIDE y tácticas) :s4, 5, 2
    section Construcción y experimentación
    Andamiaje Flask y simuladores      :b1, 2, 2
    S3 · Experimento de disponibilidad :crit, b2, 4, 1
    S5 · Experimento de seguridad      :crit, b3, 7, 1
```

---

## Detalle de actividades

| Sprint | Semana | Actividad | Responsable | Horas |
|:---:|:---:|---|---|---:|
| S0 | 1 | Modelo de componentes y criterio de granularidad | Yoimar | 12 |
| S0 | 1 | Modelo de contexto y modelo de despliegue | Manfred | 12 |
| S0 | 1 | Problema, objetivos, riesgos y restricciones | Jhon | 12 |
| S0 | 1 | Modelo de dominio del problema y backlog inicial | Martín | 12 |
| S1 | 2 | Historias de arquitectura + refinamiento de fronteras de servicio | Yoimar | 12 |
| S1 | 2 | Historias de arquitectura + repositorio, estructura y docker-compose | Manfred | 12 |
| S1 | 2 | Historias de arquitectura + criterio de partición y priorización | Jhon | 12 |
| S1 | 2 | Historias de arquitectura + consolidación documental | Martín | 12 |
| S2 | 3 | Esqueleto Flask: Cotización y Suscripción | Yoimar | 12 |
| S2 | 3 | API Gateway y simuladores de terceros — primera parte | Manfred | 12 |
| S2 | 3 | Vista funcional | Jhon | 12 |
| S2 | 3 | Vista de información | Martín | 12 |
| S2 | 4 | Esqueleto Flask: Perfilamiento y publicación de eventos | Yoimar | 12 |
| S2 | 4 | Simuladores de terceros — segunda parte + vista de concurrencia | Manfred | 12 |
| S2 | 4 | Vista de despliegue + diseño del experimento | Jhon | 12 |
| S2 | 4 | Observabilidad base: logs, métricas y trazas | Martín | 12 |
| S3 | 5 | Circuit breaker, timeout, caché y degradación elegante | Yoimar | 12 |
| S3 | 5 | Arnés de carga y caos, y ejecución de escenarios | Manfred | 12 |
| S3 | 5 | Análisis de resultados y veredicto de hipótesis | Jhon | 12 |
| S3 | 5 | Captura de métricas y evidencias de ejecución | Martín | 12 |
| S4 | 6 | Identidad y consentimiento revocable | Yoimar | 12 |
| S4 | 6 | Control de fraude en el Gateway y autenticación por socio | Manfred | 12 |
| S4 | 6 | Análisis STRIDE para dos tipos de usuario | Jhon | 12 |
| S4 | 6 | Servicio de auditoría y trazabilidad | Martín | 12 |
| S4 | 7 | Tácticas de seguridad en la vista funcional | Yoimar | 12 |
| S4 | 7 | Tácticas en vistas de despliegue y concurrencia | Manfred | 12 |
| S4 | 7 | Historias de arquitectura de integridad y confidencialidad | Jhon | 12 |
| S4 | 7 | Tácticas en vista de información y consolidación | Martín | 12 |
| S5 | 8 | Revisión final de arquitectura y cierre documental | Yoimar | 12 |
| S5 | 8 | Arnés de ataque y ejecución del experimento | Manfred | 12 |
| S5 | 8 | Análisis de resultados y veredicto | Jhon | 12 |
| S5 | 8 | Verificación de revocación y captura de evidencias | Martín | 12 |
| | | **32 actividades · 4 integrantes · 8 semanas** | **Equipo** | **384** |

---

## Resumen por sprint

| Sprint / entregable | Semanas | Diseño | Construcción | Horas |
|---|:---:|---:|---:|---:|
| S0 · Visión de arquitectura | 1 | 48 | 0 | 48 |
| S1 · Historias y repositorio | 2 | 36 | 12 | 48 |
| S2 · Vistas y asincronía | 3–4 | 48 | 48 | 96 |
| S3 · Experimento de disponibilidad | 5 | 12 | 36 | 48 |
| S4 · Seguridad (STRIDE y tácticas) | 6–7 | 48 | 48 | 96 |
| S5 · Experimento de seguridad | 8 | 24 | 24 | 48 |
| **TOTAL** | **8** | **216 (56 %)** | **168 (44 %)** | **384** |

## Resumen por integrante

| Integrante | Eje de trabajo | Semanas | h/semana | Horas |
|---|---|:---:|:---:|---:|
| Yoimar | Servicios de negocio y resiliencia | 8 | 12 | 96 |
| Manfred | Plataforma, integración y experimentación | 8 | 12 | 96 |
| Jhon | Requisitos de calidad y análisis | 8 | 12 | 96 |
| Martín | Datos, trazabilidad y evidencia | 8 | 12 | 96 |
| **TOTAL** | **4 ejes** | **8** | **48** | **384** |

---

## Notas

**Participación continua.** Los cuatro integrantes aportan 12 h en cada una de las 8 semanas, lo que satisface el criterio de participación de todo el equipo que la rúbrica evalúa en las semanas 5 y 8.

**Especialización por eje.** Cada integrante conserva el mismo eje durante todo el proyecto, lo que reduce el costo de contexto y da continuidad técnica: quien construye una pieza en S2 es quien la endurece en S4 y la mide en S5.

**Diseño repartido por vista, no por servicio.** Las cuatro vistas de arquitectura se distribuyen entre los cuatro ejes para que todos conozcan el diseño completo y no solo su componente.

**Punto de atención.** Los simuladores de terceros ocupan las semanas 3 y 4 del eje de plataforma. Sin capacidad de inducir degradación y caída a voluntad, no hay experimento en la semana 5.

**Sin holgura.** Las 384 horas están asignadas al 100 %. Si una hipótesis se refuta en S3 —resultado esperado del proceso adaptativo, no una anomalía— el tiempo de replanteamiento sale de reducir el alcance de S4.

---

<sub>Documento vivo. Cualquier cambio en la dedicación semanal o en el alcance de un sprint debe reflejarse aquí y en el documento de Visión de Arquitectura.</sub>
