# Historias de arquitectura — Disponibilidad

## ASR-01 · Continuidad percibida de los journeys críticos `ENM`

**Como** cliente asegurado
**Cuando** ejecuto una operación de venta o de aviso de siniestro
**Dado que** la plataforma opera normalmente 24/7, pero puede contener fallas internas que las pruebas no detectaron
**Yo quiero** recibir siempre un resultado correcto, y que si ocurre una falla interna el sistema la detecte y la enmascare antes de responderme
**Para que** pueda confiar en la póliza que contrato y en el pago que se me ofrece
**Esto debe suceder** sin que se entregue ninguna respuesta incorrecta por cada 10.000 solicitudes atendidas

---

## ASR-02 · Continuidad ante pérdida de una zona de despliegue `ENM`

**Como** líder de operaciones (SRE)
**Cuando** se pierde la zona de disponibilidad donde se ejecutan instancias de los servicios críticos
**Dado que** la plataforma opera en contingencia por falla de zona
**Yo quiero** que el sistema detecte las instancias afectadas, las retire de la operación y redistribuya la carga hacia las instancias sanas
**Para que** una falla de infraestructura no se convierta en una interrupción del negocio
**Esto debe suceder** en máximo 30 segundos entre la detección y el retiro

---

## ASR-03 · Preservación del estado de transacciones de dinero `ENM`

**Como** responsable de cobros y pagos
**Cuando** se interrumpe abruptamente el procesamiento de un recaudo de prima o de un pago de indemnización ya confirmado
**Dado que** la plataforma opera en contingencia por una interrupción no planificada
**Yo quiero** que el sistema reconstruya el estado de la transacción al restablecerse y complete o revierta la operación sin aplicarla dos veces
**Para que** pueda responder ante el cliente, ante el regulador y ante la conciliación contable
**Esto debe suceder** sin perder ninguna transacción confirmada

---

## ASR-04 · Continuidad de la cotización ante caída de Open Finance `ENM`

**Como** socio de distribución
**Cuando** el proveedor de Open Finance deja de responder o supera su presupuesto de latencia
**Dado que** la plataforma opera degradada por una dependencia externa
**Yo quiero** que el sistema interrumpa la espera, complete la cotización con el perfil disponible en caché y deje constancia de que se emitió con datos degradados
**Para que** no pierda la venta dentro de mi propio canal
**Esto debe suceder** detectando la degradación en máximo 700 milisegundos

---

## ASR-05 · Despliegue sin indisponibilidad percibida `ENM`

**Como** equipo de desarrollo y operaciones
**Cuando** despliego una versión nueva de un servicio mientras hay tráfico productivo
**Dado que** la plataforma opera normalmente y se despliega varias veces al día
**Yo quiero** que el sistema continúe atendiendo solicitudes durante el despliegue y solo enrute tráfico a las instancias nuevas cuando confirmen estar sanas
**Para que** podamos llevar cambios a producción al ritmo que exige el negocio sin negociar la disponibilidad a cambio
**Esto debe suceder** sin rechazar ninguna solicitud sobre 10.000 durante la ventana de despliegue

---

## ASR-11 · Detección de un cálculo erróneo de prima `DET`

**Como** director comercial
**Cuando** el motor de cotización produce un valor de prima inconsistente
**Dado que** la plataforma opera normalmente en horario pico de cotización
**Yo quiero** que el sistema identifique que el resultado es erróneo antes de entregarlo al canal que lo solicitó
**Para que** no vendamos a un precio que no corresponde
**Esto debe suceder** detectando al menos el 99 % de los cálculos erróneos

---

## ASR-12 · Enmascaramiento del cálculo erróneo de prima `ENM`

**Como** cliente asegurado
**Cuando** solicito una cotización mientras uno de los componentes de cálculo está produciendo resultados incorrectos
**Dado que** la plataforma opera normalmente con una falla activa en un componente de cálculo
**Yo quiero** que el sistema resuelva cuál es el valor correcto y me responda con él, sin exponer el error ni interrumpir mi compra
**Para que** pueda completar la compra sin enterarme de que hubo un problema
**Esto debe suceder** añadiendo como máximo 300 milisegundos al journey

---

## ASR-13 · Detección de un componente que deja de responder `DET`

**Como** gerente de operaciones y siniestros
**Cuando** un componente crítico del journey de siniestros deja de responder por completo
**Dado que** la plataforma opera normalmente 24/7
**Yo quiero** que el sistema reconozca la ausencia del componente y lo retire de la operación redistribuyendo su carga
**Para que** el aviso de siniestro de un cliente no quede represado sin que nadie lo advierta
**Esto debe suceder** con como máximo 1 % de solicitudes en error durante la ventana de detección

---

## ASR-14 · Detección de degradación progresiva del tiempo de respuesta `DET`

**Como** líder de producto y crecimiento
**Cuando** un componente comienza a responder por encima de su presupuesto de latencia sin llegar a fallar
**Dado que** la plataforma opera normalmente bajo carga sostenida
**Yo quiero** que el sistema reconozca esa degradación como una falla y deje de enviarle trabajo
**Para que** la cotización embebida no pierda conversión por lentitud antes de que alguien lo advierta
**Esto debe suceder** en máximo 5 segundos, tras 3 mediciones consecutivas por encima de 120 milisegundos

---

## ASR-15 · Priorización de funcionalidades en operación degradada `ENM`

**Como** gerente de operaciones y siniestros
**Cuando** una falla parcial reduce a la mitad la capacidad de procesamiento disponible
**Dado que** la plataforma opera degradada por una falla parcial
**Yo quiero** que el sistema preserve la capacidad para venta y siniestros difiriendo las funciones no críticas
**Para que** la venta y el pago de siniestros sigan funcionando mientras se recupera la capacidad
**Esto debe suceder** atendiendo al menos el 95 % de los journeys críticos dentro de su compromiso, operando al 50 % de capacidad

---

## ASR-16 · Reintegración controlada de un componente reparado `REI`

**Como** equipo de desarrollo y operaciones
**Cuando** un componente retirado por falla se reinicia y queda listo para volver a la operación
**Dado que** la plataforma opera en modo de recuperación, con el componente en observación
**Yo quiero** que el sistema lo opere con tráfico espejo en un ambiente controlado y solo lo devuelva a producción cuando su comportamiento coincida con el de los componentes sanos
**Para que** no reintroduzcamos la misma falla que acabamos de retirar
**Esto debe suceder** en máximo 2 minutos

---

## ASR-17 · Resincronización del estado tras la reintegración `REI`

**Como** responsable de la operación de pólizas
**Cuando** un componente reintegrado debe ponerse al día con las operaciones ocurridas durante su ausencia
**Dado que** la plataforma opera en modo de recuperación con transferencia de estado
**Yo quiero** que el sistema le transfiera el estado pendiente y solo lo habilite para atender tráfico cuando esté sincronizado
**Para que** ninguna póliza quede con información desactualizada
**Esto debe suceder** sin perder ninguna operación

---

## ASR-18 · Absorción de un pico de eventos paramétricos `ENM`

**Como** gerente de siniestros
**Cuando** un evento climático dispara un volumen masivo de eventos que activan pólizas paramétricas
**Dado que** la plataforma opera en un pico extraordinario de 100 veces el volumen normal
**Yo quiero** que el sistema absorba el volumen aplicando contrapresión, sin descartar eventos ni interrumpir los journeys en línea
**Para que** podamos responder a todos los asegurados afectados y sostener la promesa del seguro paramétrico
**Esto debe suceder** procesando al menos 1.000.000 de eventos en máximo 10 minutos

---

## ASR-19 · Aviso de siniestro sin conectividad `ENM`

**Como** cliente asegurado desde la aplicación móvil
**Cuando** registro un aviso de siniestro con evidencia fotográfica y no tengo conexión a la red
**Dado que** la plataforma opera sin conectividad y con reconexión posterior
**Yo quiero** que el sistema conserve mi aviso y lo incorpore a la operación al restablecerse la conexión, sin perderlo ni duplicarlo
**Para que** no dependa de la red justo cuando más necesito el seguro
**Esto debe suceder** sincronizando el 100 % de los avisos en máximo 60 segundos tras la reconexión

---

## ASR-20 · Retiro preventivo de un componente con falla anticipada `PRE`

**Como** líder de operaciones (SRE)
**Cuando** el histórico de un componente presenta una secuencia de eventos asociada a fallas anteriores
**Dado que** la plataforma opera normalmente con vigilancia predictiva
**Yo quiero** que el sistema retire el componente y lo sustituya antes de que la falla se materialice frente a un usuario
**Para que** podamos resolverla en una ventana controlada y no durante la operación de un cliente
**Esto debe suceder** en máximo 30 segundos tras la alerta

---

## ASR-21 — Aseguradora / Suplantación / Detección

**Como** usuario de la aseguradora  
**Cuando** realizo una acción mediante una sesión autenticada que presenta un comportamiento asociado a un patrón de suplantación  
**Dado que** el sistema opera normalmente  
**Yo quiero** que Solventa identifique la sesión como potencialmente suplantada  
**Para que** se preserve la confidencialidad de la información sensible de los clientes y de la aseguradora  
**Esto debe suceder** en un tiempo máximo de **200 ms desde la acción sospechosa**

---

## ASR-22 — Aseguradora / Suplantación / Reacción

**Como** usuario de la aseguradora  
**Cuando** una sesión asociada a mi identidad ha sido identificada como potencialmente suplantada  
**Dado que** el sistema se encuentra atendiendo una amenaza detectada  
**Yo quiero** que Solventa restrinja las operaciones sensibles asociadas a la sesión  
**Para que** se preserve la confidencialidad de la información de los clientes y de la aseguradora  
**Esto debe suceder** en un tiempo máximo de **500 ms desde la detección**

---

## ASR-23 — Empleado aseguradora / Elevación de privilegios / Integridad
**Como** empleado del área de suscripción, cuando ejecuto una función protegida utilizando privilegios superiores a los asignados originalmente a mi rol \
**Dado que** el sistema opera normalmente y mi sesión está autenticada \
**Yo quiero** que el sistema detecte la operación y revoque inmediatamente mi acceso, impidiendo que pueda ejecutar una segunda operación \
**Para que** el incidente pueda contenerse y evitar que continúe afectándose la integridad de las funciones y de la información del sistema \
**Esto debe suceder** en el 100 % de los eventos materializados

---

## ASR-24 — Aseguradora / Elevación de privilegios / Reacción

**Como** usuario de la aseguradora  
**Cuando** el sistema identifica que una operación requiere privilegios superiores a los asignados a mi rol  
**Dado que** se ha detectado un evento de seguridad  
**Yo quiero** que Solventa mantenga únicamente los privilegios correspondientes a mi perfil autorizado y restrinja la operación  
**Para que** se preserve la integridad de las funciones administrativas y de la información del sistema  
**Esto debe suceder** en un tiempo máximo de **500 ms desde la detección**

---

## ASR-25 — Aseguradora / Alteración / Detección

**Como** usuario de la aseguradora  
**Cuando** se realiza una modificación sobre una prima, cobertura, regla de negocio o póliza  
**Dado que** el sistema opera normalmente  
**Yo quiero** que Solventa identifique si la información modificada corresponde a una operación válida y autorizada  
**Para que** se preserve la integridad de la información de negocio  
**Esto debe suceder** en un tiempo máximo de **200 ms desde que ocurre la alteración**

---

## ASR-26 — Aseguradora / Repudio / Integridad

**Como** usuario de la aseguradora  
**Cuando** realizo una operación sensible como aprobar una póliza, modificar una cotización o autorizar una indemnización  
**Dado que** el sistema opera normalmente  
**Yo quiero** que Solventa genere evidencia verificable de mi identidad y de la operación realizada  
**Para que** se garantice la integridad y trazabilidad de la acción  
**Esto debe suceder** en un tiempo máximo de **200 ms desde la operación**

---

## ASR-27 — Cliente asegurado / Suplantación / Detección

**Como** cliente asegurado  
**Cuando** realizo una acción mediante una sesión autenticada que presenta un comportamiento asociado a un patrón de suplantación  
**Dado que** el sistema opera normalmente  
**Yo quiero** que Solventa identifique la sesión como potencialmente suplantada  
**Para que** se preserve la confidencialidad de mis datos y de las operaciones asociadas a mi cuenta  
**Esto debe suceder** en un tiempo máximo de **200 ms desde la acción sospechosa**

---

## ASR-28 — Cliente asegurado / Suplantación / Reacción

**Como** cliente asegurado  
**Cuando** una sesión asociada a mi cuenta ha sido identificada como potencialmente suplantada  
**Dado que** el sistema se encuentra atendiendo una amenaza detectada  
**Yo quiero** que Solventa restrinja las operaciones sensibles asociadas a la sesión  
**Para que** se preserve la confidencialidad de mis datos y de mis operaciones  
**Esto debe suceder** en un tiempo máximo de **500 ms desde la detección**

---

## ASR-29 — Cliente asegurado / Alteración / Detección

**Como** cliente asegurado  
**Cuando** se realiza una modificación sobre la información de mi perfil, cotización o póliza  
**Dado que** el sistema opera normalmente  
**Yo quiero** que Solventa identifique si la información modificada corresponde a una operación válida y autorizada  
**Para que** se preserve la integridad de mis datos  
**Esto debe suceder** en un tiempo máximo de **200 ms desde que ocurre la alteración**

---

## ASR-30 — Cliente asegurado / Elevación de privilegios / Detección

**Como** cliente asegurado  
**Cuando** intento realizar una operación sobre una función protegida  
**Dado que** el sistema opera normalmente y mi sesión está autenticada  
**Yo quiero** que Solventa identifique si la operación corresponde a los privilegios asignados a mi rol  
**Para que** se preserve la integridad de las funciones y de la información del sistema  
**Esto debe suceder** en un tiempo máximo de **200 ms desde el intento de operación**

---

## ASR-31 — Empleado aseguradora / Divulgación de información / Confidencialidad
**Como** empleado del área de suscripción \
**Cuando** accedo a información sensible de un cliente que se encuentra fuera del alcance autorizado para mi rol \
**Dado que** el sistema opera normalmente y mi sesión está autenticada \
**Yo quiero** que el sistema detecte el acceso y lo revoque inmediatamente, impidiendo que pueda realizar una segunda consulta no autorizada \
**Para que** el incidente pueda contenerse y evitar que continúe la divulgación de información sensible de los clientes \
**Esto debe suceder** en el 100 % de los eventos materializados.

---

## ASR-32 — Cliente asegurado / Divulgación de información / Confidencialidad

**Como** cliente asegurado  
**Cuando** solicito consultar información sensible almacenada en Solventa  
**Dado que** el sistema opera normalmente y mi sesión está autenticada  
**Yo quiero** acceder únicamente a la información correspondiente a mi cuenta y a los recursos autorizados para mi perfil  
**Para que** se preserve la confidencialidad de mis datos  
**Esto debe suceder** en un tiempo máximo de **200 ms desde la solicitud**

