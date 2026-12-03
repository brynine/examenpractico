# ESTUDIO – PRUEBA DE SISTEMAS DISTRIBUIDOS

## 1. Fundamentos de Sistemas Distribuidos

| Concepto                       | Definición                                                                                                              |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Sistemas distribuidos (SD)** | Varias computadoras trabajan juntas como si fueran una misma.                                                           |
| **Nodo**                       | Una computadora o máquina que participa en el sistema.                                                                  |
| **Proceso**                    | Un programa que se está ejecutando.                                                                                     |
| **Middleware**                 | Software que facilita la comunicación entre diferentes componentes.                                                     |
| **Transparencia**              | Ocultar al usuario cómo está distribuido el sistema. Por ejemplo, consultar un servicio sin saber en qué servidor está. |
| **Interoperabilidad**          | Permitir que diferentes tecnologías trabajen juntas.                                                                    |
| **Replicación**                | Crear varias copias de un servicio o información.                                                                       |
| **Concurrencia**               | Varios usuarios utilizan un recurso al mismo tiempo. Por ejemplo, varios estudiantes matriculándose al mismo tiempo.    |
| **Tolerancia a fallos**        | El sistema sigue funcionando aunque algún componente falle.                                                             |
| **Escalabilidad**              | El sistema puede crecer sin perder efectividad.                                                                         |

## 2. Objetivos de los Sistemas Distribuidos

- **Acceso:** compartir información y recursos entre usuarios y aplicaciones.
- **Transparencia:** que el usuario no tenga que conocer cómo funciona la distribución.
- **Apertura:** utilizar estándares para que diferentes tecnologías puedan comunicarse.
- **Escalabilidad:** soportar el crecimiento de usuarios, recursos y ubicaciones.

### Tipos de escalabilidad

- **Tamaño:** aumentar usuarios y recursos.
- **Geográfica:** que funcione en varios países.
- **Administrativa:** trabajar entre organizaciones independientes. Por ejemplo, varias universidades comparten la misma plataforma.

### Tres formas de escalar

- **Ocultar latencias:** utilizar comunicación asíncrona para no esperar siempre respuestas.
- **Distribución:** dividir el trabajo entre diferentes componentes.
- **Replicación:** crear copias para repartir la carga y mejorar la disponibilidad.

## 3. Las 8 falacias de la computación distribuida

| Falacia                        | Problema                                                       | Solución                                                  |
| ------------------------------ | -------------------------------------------------------------- | --------------------------------------------------------- |
| La red es confiable            | La conexión puede fallar o perder mensajes.                    | Timeout, reintentos, idempotencia y Circuit Breaker.      |
| La latencia es cero            | Las comunicaciones tardan.                                     | Comunicación asíncrona, caché y menos llamadas remotas.   |
| El ancho de banda es infinito  | La red tiene capacidad limitada.                               | Comprimir datos y optimizar mensajes.                     |
| La red es segura               | Alguien puede interceptar la información.                      | Cifrado, autenticación y autorización.                    |
| La topología no cambia         | Los servidores pueden cambiar de dirección o desaparecer.      | Service Discovery y DNS.                                  |
| Existe un administrador        | Puede haber diferentes responsables administrando componentes. | Automatización y monitoreo.                               |
| El costo de transporte es cero | Transmitir información consume recursos.                       | Reducir mensajes y llamadas innecesarias.                 |
| La red es homogénea            | Los componentes utilizan diferentes tecnologías.               | Protocolos estándar, REST, JSON, gRPC y Protocol Buffers. |

### Cómo reconocer cada falacia

| Situación                                            | Falacia                         |
| ---------------------------------------------------- | ------------------------------- |
| Se perdió la conexión.                               | La red es confiable.            |
| El servicio tarda demasiado.                         | La latencia es cero.            |
| Se satura la red.                                    | El ancho de banda es infinito.  |
| Roban información.                                   | La red es segura.               |
| Cambian las IP de los servidores.                    | La topología no cambia.         |
| Hay muchos administradores independientes.           | Existe un administrador.        |
| Se consumen demasiados recursos transmitiendo datos. | El costo de transporte es cero. |
| Los servicios utilizan diferentes lenguajes.         | La red es homogénea.            |

## 4. Mecanismos de comunicación entre procesos

| Mecanismo      | ¿Qué hace?                                                                        | ¿Cuándo lo utilizaría?                                                                       |
| -------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Sockets**    | Permiten la comunicación directa entre dos procesos mediante IP y puerto.         | Cuando necesito comunicación de bajo nivel, juegos y sistemas que requieren control directo. |
| **TCP**        | Envía información mediante una conexión y garantiza la entrega ordenada.          | Cuando no puedo permitir perder información.                                                 |
| **UDP**        | Envía información sin establecer una conexión previa ni garantizar la entrega.    | En streaming, VoIP y juegos donde importa reducir la latencia.                               |
| **RPC**        | Permite ejecutar una función que se encuentra en otro servidor.                   | Cuando un servicio necesita solicitar una operación remota.                                  |
| **RMI**        | Permite llamar métodos de objetos que están en otra máquina.                      | Cuando necesito comunicación entre aplicaciones Java.                                        |
| **gRPC**       | Permite que los servicios se comuniquen mediante contratos y Protocol Buffers.    | En microservicios que necesitan comunicación eficiente.                                      |
| **REST**       | Permite comunicar aplicaciones mediante peticiones HTTP.                          | En APIs web y aplicaciones frontend.                                                         |
| **GraphQL**    | Permite solicitar exactamente los datos que necesita el cliente.                  | En aplicaciones que necesitan consultar información flexible.                                |
| **Kafka**      | Permite publicar y consumir eventos de forma asíncrona.                           | En procesamiento de muchos eventos y desacoplamiento.                                        |
| **RabbitMQ**   | Permite enviar mensajes mediante colas para que otros servicios los procesen.     | En procesamiento de tareas y mensajes entre servicios.                                       |
| **WebSockets** | Mantiene una conexión bidireccional para intercambiar información en tiempo real. | En chats, notificaciones y aplicaciones colaborativas.                                       |

### Diferencias importantes

- **REST:** sencillo y compatible para APIs.
- **gRPC:** eficiente para comunicación entre servicios con contratos definidos.
- **Kafka:** útil cuando no quieres que el emisor dependa de que el receptor esté disponible inmediatamente.
- **WebSockets:** útil cuando necesitas comunicación continua en tiempo real.

## 5. Tipos de comunicación

### Según la sincronización

**Comunicación síncrona:**

El emisor espera la respuesta para continuar.

Ejemplos:

- REST.
- RPC.
- gRPC unario.

**Comunicación asíncrona:**

El emisor envía el mensaje y continúa sin esperar la respuesta.

Ejemplos:

- Kafka.
- RabbitMQ.

### Según la persistencia

**Comunicación persistente:**

El mensaje se guarda hasta que pueda recibirlo el consumidor.

Ejemplos:

- Kafka.
- RabbitMQ.

**Comunicación transitoria:**

El mensaje no queda guardado para entregarse posteriormente cuando el receptor no está disponible.

Ejemplos:

- RPC síncrono.
- Sockets directos.

## 6. Requisitos y atributos de calidad

Hay dos conceptos importantes:

### Requisito funcional (RF)

Responde a la pregunta: ¿Qué debe hacer el sistema?

Ejemplos:

- Registrar pedidos.
- Procesar pagos.

### Requisito no funcional (RNF)

Responde a la pregunta: ¿Qué tan bien debe funcionar?

Ejemplo:

- Responder en menos de 2 segundos.

### Atributos de calidad

| Atributo              | Definición                                            |
| --------------------- | ----------------------------------------------------- |
| **Disponibilidad**    | Que el sistema esté funcionando cuando lo necesite.   |
| **Rendimiento**       | Que responda rápidamente.                             |
| **Escalabilidad**     | Que soporte el crecimiento.                           |
| **Seguridad**         | Que proteja la información.                           |
| **Mantenibilidad**    | Que sea fácil modificar y mantener.                   |
| **Interoperabilidad** | Que pueda trabajar con otras tecnologías.             |
| **Observabilidad**    | Poder conocer qué está sucediendo dentro del sistema. |

## 7. Estilos arquitectónicos

| Estilo                  | Definición                                                     | ¿Cuándo utilizarlo?                                                           |
| ----------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Cliente-servidor**    | Un cliente solicita servicios a un servidor.                   | Aplicaciones pequeñas o con necesidades centralizadas.                        |
| **N capas**             | Divide el sistema en presentación, negocio y datos.            | Sistemas empresariales que necesitan separar responsabilidades.               |
| **Microservicios**      | Divide el sistema en servicios independientes.                 | Sistemas grandes que necesitan escalar y desplegar partes independientemente. |
| **Orientada a eventos** | Los componentes se comunican mediante eventos.                 | Sistemas con muchas tareas asíncronas.                                        |
| **SOA**                 | Organiza funcionalidades en servicios reutilizables.           | Integración de sistemas empresariales.                                        |
| **Serverless**          | Ejecuta funciones sin administrar directamente los servidores. | Tareas que se ejecutan cuando ocurre un evento.                               |

## 8. Teorema CAP

Este concepto es importante para escenarios de bases de datos y disponibilidad.

- **Consistencia:** todos los nodos deben mostrar datos coherentes y actualizados.
- **Disponibilidad:** el sistema debe responder a las solicitudes.
- **Tolerancia a particiones:** el sistema debe soportar que se pierda la comunicación entre nodos.

## 9. Patrones de diseño y resiliencia

| Patrón                | Definición                                                                                    | Ejemplo                                                                             |
| --------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Circuit Breaker**   | Detiene temporalmente las llamadas a un servicio que está fallando.                           | Un servicio de pagos no responde.                                                   |
| **API Gateway**       | Centraliza las solicitudes externas.                                                          | Los clientes necesitan acceder a varios microservicios mediante una entrada única.  |
| **Saga**              | Coordina operaciones entre diferentes servicios y permite compensar las que ya se realizaron. | Un pedido reserva stock, pero el pago falla.                                        |
| **CQRS**              | Separa las operaciones de lectura y escritura.                                                | Hay muchas consultas y pocas escrituras, con necesidades diferentes de rendimiento. |
| **Service Discovery** | Permite encontrar servicios aunque cambien sus direcciones.                                   | Kubernetes reemplaza contenedores y cambian las IP.                                 |
| **Bulkhead**          | Separa los recursos para que un servicio no consuma los de los demás.                         | Un servicio lento agota todas las conexiones disponibles.                           |

### Patrones que no debo confundir

**Circuit Breaker:**

- **Cerrado:** las solicitudes pasan normalmente.
- **Abierto:** se detienen las llamadas al servicio que está fallando.
- **Semiabierto:** se permiten algunas solicitudes para comprobar si se recuperó.

## 10. Las cinco fases del diseño arquitectónico

1. **Entender al cliente:** identificar necesidades, requisitos, usuarios y problemas.
2. **Definir atributos de calidad:** determinar disponibilidad, rendimiento, seguridad, etc.
3. **Seleccionar estilo arquitectónico:** decidir si utilizar monolito, microservicios u otra arquitectura.
4. **Diseñar componentes y comunicación:** definir servicios, mecanismos de comunicación y patrones.
5. **Infraestructura y validación:** seleccionar dónde desplegar y comprobar que funcione correctamente.

## 11. Identificar el problema y pensar en la solución

| Problema                                                  | Solución                                |
| --------------------------------------------------------- | --------------------------------------- |
| Un servicio externo deja de responder.                    | Timeout + Circuit Breaker.              |
| Un servicio lento bloquea los demás.                      | Bulkhead + Circuit Breaker.             |
| Las direcciones IP cambian.                               | Service Discovery.                      |
| Hay demasiados usuarios.                                  | Escalabilidad horizontal y balanceador. |
| Un servidor se cae.                                       | Replicación y alta disponibilidad.      |
| Se necesita comunicación en tiempo real.                  | WebSockets.                             |
| Un servicio no debe esperar a otro.                       | Kafka o RabbitMQ.                       |
| Se necesita una respuesta inmediata.                      | REST o gRPC síncrono.                   |
| Dos servicios utilizan lenguajes diferentes.              | REST/JSON o gRPC/Protobuf.              |
| Se cobran dos veces los pedidos.                          | Idempotencia y consistencia.            |
| Una operación involucra varios servicios.                 | Saga.                                   |
| Hay muchas consultas y pocas escrituras.                  | CQRS.                                   |
| La red está saturada.                                     | Compresión y optimización de mensajes.  |
| Se necesita ocultar la ubicación de los servicios.        | Transparencia de ubicación.             |
| Los servicios deben tener una entrada única.              | API Gateway.                            |
| No se sabe por qué falla un componente.                   | Observabilidad y monitoreo.             |
| Se necesita probar la resistencia ante fallos.            | Chaos Engineering.                      |
| Se necesita comprobar el rendimiento con muchos usuarios. | Load Testing.                           |

---

# 12. Preguntas de análisis para el examen

## Pregunta 1. Un servicio deja de responder

### Enunciado

Una plataforma de comercio electrónico depende de un servicio externo de pagos. Durante las horas de mayor demanda, este servicio tarda 20 segundos en responder. Como consecuencia, las solicitudes quedan esperando y los usuarios no pueden completar sus compras.

**Preguntas del ingeniero:**

a) ¿Qué problema identificas en este escenario?

b) ¿Qué implementarías para evitar que el problema afecte al resto del sistema y por qué?

### Respuesta

Yo implementaría un Timeout y el patrón Circuit Breaker en el servicio de pagos.

Primero establecería un tiempo máximo de espera para evitar que las solicitudes queden bloqueadas durante mucho tiempo. Además, utilizaría Circuit Breaker para detectar cuando el servicio de pagos está fallando y detener temporalmente las llamadas hacia él.

De esta manera evitaría que el problema se propague al resto del sistema. Como alternativa, podría mostrar un mensaje al usuario indicando que el pago no está disponible temporalmente, sin confirmar una compra que todavía no se ha pagado.

La ventaja es que el sistema puede seguir funcionando aunque el servicio externo tenga problemas.

Como desventaja, algunas compras tendrán que esperar hasta que el servicio se recupere.

## Pregunta 2. Los servicios tienen direcciones IP diferentes constantemente

### Enunciado

Una empresa utiliza Kubernetes para administrar sus microservicios. Cuando aumenta el tráfico, Kubernetes crea nuevas instancias y reemplaza algunas que fallan. Sin embargo, las aplicaciones dejan de comunicarse porque las direcciones IP de los servicios cambian.

**Preguntas del ingeniero:**

a) ¿Qué falacia está presente?

b) ¿Qué solución implementarías?

### Respuesta

La falacia presente es que la topología de la red no cambia.

La decisión de utilizar direcciones IP fijas es incorrecta porque los contenedores pueden ser reemplazados y recibir nuevas direcciones cuando Kubernetes escala o recupera los servicios.

Para solucionarlo implementaría Service Discovery utilizando los servicios y DNS de Kubernetes. Así, los componentes podrían comunicarse mediante nombres estables en lugar de utilizar directamente las direcciones IP.

Esto permitiría agregar o reemplazar instancias sin tener que modificar el código de las aplicaciones.

## Pregunta 3. Diferentes tecnologías no pueden comunicarse

### Enunciado

Una empresa tiene tres servicios:

- Pedidos desarrollado en Python.
- Pagos desarrollado en Java.
- Inventario desarrollado en JavaScript.

Cada servicio utiliza formatos diferentes para enviar información y no pueden entender los mensajes que reciben.

**Preguntas del ingeniero:**

a) ¿Qué problema identificas?

b) ¿Qué mecanismo utilizarías para permitir la comunicación?

c) ¿Por qué elegirías ese mecanismo?

### Respuesta

La falacia presente es que la red es homogénea, porque estamos suponiendo que todos los servicios utilizan las mismas tecnologías y pueden comunicarse sin problemas.

Para solucionarlo establecería reglas comunes de comunicación utilizando REST con JSON o gRPC con Protocol Buffers.

Elegiría REST con JSON si necesito una comunicación sencilla y compatible entre los diferentes servicios. También podría utilizar gRPC si necesito una comunicación interna más rápida y con reglas de mensajes bien definidas.

La ventaja sería que los servicios podrían comunicarse independientemente del lenguaje utilizado.

Como desventaja, tendríamos que mantener los formatos y las reglas de comunicación para que todos los servicios los respeten.

## Pregunta 4. Un servicio depende de otro para completar una operación

### Enunciado

Los servicios Pedidos y Notificaciones de una tienda virtual se comunican mediante llamadas REST síncronas.

Cuando un cliente realiza un pedido, Pedidos llama a Notificaciones para enviar un correo electrónico. Si Notificaciones está caído, el pedido no termina de registrarse.

El equipo propone reemplazar REST por Kafka.

**Preguntas del ingeniero:**

a) ¿Por qué la comunicación actual representa un problema?

b) ¿Qué ventajas tendría utilizar Kafka?

c) ¿Qué desventajas introduciría esta decisión?

### Respuesta

Considero que la comunicación REST síncrona está generando una dependencia innecesaria entre los dos servicios, porque Pedidos necesita esperar a que Notificaciones responda para terminar su operación.

Cambiaría esta comunicación por una arquitectura basada en eventos utilizando Kafka. Cuando se registre un pedido, Pedidos publicaría un evento y continuaría con su operación sin esperar a Notificaciones.

Después, Notificaciones consumiría ese evento cuando estuviera disponible.

La ventaja es que, si Notificaciones deja de funcionar, los mensajes pueden permanecer guardados hasta que el servicio se recupere, evitando que se pierdan las solicitudes.

Como desventaja, aumentaría la complejidad del sistema y las notificaciones podrían llegar con retraso. Además, necesitaríamos controlar los mensajes que no se procesen correctamente y evitar procesar dos veces el mismo evento.

## Pregunta 5. Selección del mecanismo de comunicación

### Enunciado

Una empresa está desarrollando una plataforma con dos necesidades:

- Los servicios internos deben comunicarse rápidamente para consultar información de otros servicios.
- Los clientes necesitan recibir notificaciones inmediatamente cuando cambia el estado de un pedido, sin tener que actualizar constantemente la página.

**Preguntas del ingeniero:**

a) ¿Qué mecanismos de comunicación seleccionarías?

b) Justifica por qué no utilizarías el mismo mecanismo para ambas necesidades.

### Respuesta

Para la comunicación interna utilizaría gRPC porque permite que los servicios intercambien información mediante reglas bien definidas y ofrece una comunicación eficiente.

Para las notificaciones a los clientes utilizaría WebSockets porque permiten mantener una conexión abierta entre el servidor y el navegador. De esta manera, el servidor puede enviar actualizaciones inmediatamente sin que el usuario tenga que realizar nuevas solicitudes.

No utilizaría el mismo mecanismo para todo porque las necesidades son diferentes: en un caso necesito consultar información entre servicios y en el otro necesito enviar actualizaciones en tiempo real.

## Pregunta 6. Un monolito ya no soporta el crecimiento

### Enunciado

Una empresa tiene una plataforma de comercio electrónico que funciona en un único servidor. Actualmente utiliza el 90 % de su capacidad en las horas de mayor demanda y el número de usuarios aumenta cada mes.

La empresa considera dos opciones:

- Aumentar la capacidad del servidor.
- Dividir la aplicación en varios servicios independientes.

**Preguntas del ingeniero:**

a) ¿Qué atributo de calidad está siendo afectado?

b) ¿Qué estrategia utilizarías a corto y largo plazo?

c) Justifica tus decisiones.

### Respuesta

El principal problema está relacionado con la escalabilidad, porque la aplicación no está soportando adecuadamente el crecimiento de usuarios.

A corto plazo aumentaría los recursos del servidor, como CPU y memoria, para mejorar su capacidad sin realizar cambios importantes en la aplicación. Esto sería más rápido de implementar, pero tiene un límite porque seguimos dependiendo de un único servidor.

A largo plazo evaluaría dividir la aplicación en servicios independientes y desplegar varias instancias detrás de un balanceador de carga. Así podríamos distribuir las solicitudes y aumentar la capacidad agregando nuevos servidores.

Esta segunda opción ofrece mayores posibilidades de crecimiento y disponibilidad, aunque requiere más cambios en la aplicación y aumenta la complejidad de administración.

## Pregunta 7. Un sistema necesita realizar una compra en varios servicios

### Enunciado

En una tienda virtual, para completar una compra se realizan las siguientes operaciones:

1. Se crea el pedido.
2. Se reserva el producto.
3. Se procesa el pago.
4. Se asigna un repartidor.

El problema es que, cuando el pago falla, el producto queda reservado y el pedido continúa apareciendo como pendiente.

**Preguntas del ingeniero:**

a) ¿Qué patrón utilizarías?

b) ¿Cómo solucionarías el problema?

c) ¿Por qué no utilizarías una única transacción tradicional para todo?

### Respuesta

Implementaría el patrón Saga porque necesitamos coordinar una compra que involucra varios servicios independientes.

Cada servicio realizaría su propia operación. Si el pago falla después de reservar el producto, se ejecutaría una operación compensatoria para liberar el inventario y cancelar el pedido.

De esta manera evitamos que queden operaciones incompletas y conseguimos que el sistema llegue a un estado coherente.

No utilizaría una única transacción tradicional porque cada servicio administra sus propios datos y no existe una sola base de datos compartida para controlar toda la compra.

La ventaja es que cada servicio mantiene su independencia. La desventaja es que necesitamos controlar correctamente los pasos y las operaciones para corregir los fallos.

## Pregunta 8. Réplicas que muestran información diferente

### Enunciado

Una plataforma almacena la información de sus productos en tres servidores diferentes. Cuando se modifica el precio de un producto, el cambio tarda algunos segundos en aparecer en todas las réplicas.

Mientras tanto, algunos clientes consultan el precio anterior.

**Preguntas del ingeniero:**

a) ¿Qué problema identificas?

b) ¿Qué ventajas tiene la replicación?

c) ¿Cómo gestionarías las diferencias entre las réplicas?

### Respuesta

El problema está relacionado con la replicación y la consistencia de los datos. Tenemos varias copias de la misma información, pero no todas reciben las actualizaciones al mismo tiempo.

La ventaja de utilizar réplicas es que podemos repartir las consultas entre varios servidores y mejorar la disponibilidad.

Para gestionar el problema utilizaría un mecanismo de sincronización que garantice que las actualizaciones se propaguen correctamente. En los datos donde es importante mostrar siempre el valor actualizado, priorizaría una lectura consistente y esperaría la confirmación de la actualización antes de mostrarla como completada.

Esto mejora la coherencia de la información, aunque puede aumentar el tiempo de respuesta.

---

# 13. Pregunta de examen: elaboración de un ADR

## Enunciado

Los servicios Pedidos y Envíos de TiendaYa hoy se comunican con una llamada REST síncrona, y el equipo decidió reemplazarla por eventos publicados en Kafka para no depender de que Envíos esté disponible en ese instante.

Redacta un ADR breve con solo tres campos:

- Contexto.
- Decisión.
- Consecuencias (al menos una consecuencia positiva y una negativa).

### Respuesta

**Contexto:**

Actualmente, los servicios Pedidos y Envíos se comunican mediante llamadas REST síncronas. Esto genera una dependencia entre ambos servicios, porque Pedidos debe esperar a que Envíos esté disponible para completar la operación.

**Decisión:**

Decidimos utilizar Kafka para comunicar los servicios mediante eventos. Cuando se registre un pedido, Pedidos publicará un evento que posteriormente será recibido y procesado por Envíos.

**Consecuencias:**

- **Positiva:** los servicios estarán menos relacionados y Pedidos podrá continuar funcionando aunque Envíos no esté disponible en ese momento. Los eventos podrán permanecer guardados hasta que Envíos pueda procesarlos.
- **Negativa:** aumentará la complejidad del sistema y la información podría tardar en actualizarse debido a la consistencia eventual.

---

# 14. Recomendación para responder preguntas de análisis

Cuando el ingeniero presente un escenario, sigue este orden:

1. **Identificar el problema:** explicar qué está fallando.
2. **Relacionarlo con un concepto:** reconocer si se trata de una falacia, atributo de calidad, mecanismo de comunicación o patrón.
3. **Proponer una solución:** indicar qué implementarías.
4. **Justificar la decisión:** explicar por qué esa solución resuelve el problema.
5. **Mencionar una ventaja y una desventaja:** demostrar que comprendes las consecuencias de tu decisión.

La respuesta debe demostrar que comprendes el problema y no solamente que memorizaste el nombre de una tecnología o patrón.
