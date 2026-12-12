---
titulo: "Omnicanalidad: chat, correo, WhatsApp y la misma historia"
curso: "Cómo funciona un call center"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/call-center/10-omnicanalidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Omnicanalidad: chat, correo, WhatsApp y la misma historia

*El lunes después del robo, Patricia escribe al banco por WhatsApp, sigue por el chat de la página y termina llamando. Si cada canal es una puerta distinta, cuenta su historia tres veces; si el centro de contacto es omnicanal, la cuenta una. Este capítulo muestra qué cambia en cada canal escrito, cómo un mismo distribuidor reparte llamadas, chats y correos, cuántos chats puede atender un agente y cómo viaja el contexto de un canal a otro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/10-omnicanalidad.html.

Lunes, 8:15. Patricia Rojas ya no tiene tarjeta de crédito: el domingo a la noche Gabriel la bloqueó y pidió una nueva. Ahora quiere saber cuándo llega y si se la pueden mandar a la oficina, porque de día no está en casa. No tiene ganas de llamar ni de esperar en la línea, así que abre WhatsApp y le escribe a Banco Ejemplo.

A las 12:30, desde la computadora del trabajo, sigue la conversación por el chat de la página del banco. A las 18:00, camino a casa, se da cuenta de que necesita pagar una factura hoy mismo y llama al 0800-555-0200. Tres canales, un mismo asunto, en el mismo día. En un centro de contacto, esa secuencia puede ser una sola conversación que avanza o tres conversaciones que empiezan de cero. La diferencia entre las dos es el tema de este capítulo.

## Multicanal y omnicanal: varias puertas frente a una sola historia

Durante décadas, el centro de contacto fue de voz. Después llegaron el correo, el chat de la página web, las redes sociales y las aplicaciones de mensajería, y cada uno se agregó a su manera: el correo lo atendía un equipo con su propia bandeja, el chat una herramienta comprada aparte, las redes sociales el área de marketing. A eso se le llama **multicanal** (*multichannel*): la empresa está en muchos canales, pero cada uno funciona como un mundo aparte, con su sistema, su equipo y su historial.

**Omnicanal** (*omnichannel*) es otra idea: todos los canales son puertas a **una misma historia del cliente**. Lo que el cliente dijo por WhatsApp lo ve el agente del chat; lo que se resolvió en el chat lo ve el agente que atiende la llamada; y un mismo sistema decide quién atiende cada contacto, sea del canal que sea.

> **Imagínalo así.** Piensa en una clínica. En la multicanal, cada consultorio tiene su propia carpeta del paciente: el cardiólogo no sabe lo que recetó el clínico y el paciente repite su historia en cada puerta. En la omnicanal hay una sola historia clínica que siguen todos: cada médico lee lo anterior antes de empezar, anota lo suyo y el siguiente lo encuentra. El paciente entra por la puerta que le queda más cerca, pero la historia es una sola. En el centro de contacto, los consultorios son los canales y la historia clínica es el registro de las interacciones del cliente.

El capítulo 35 de [Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) presenta la omnicanalidad desde la mesa de ayuda del operador, y el curso [Banca](https://aaramirez.github.io/banca/temario.html) (capítulo 11) y el de [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html), desde los canales del banco. Aquí se ve desde adentro del centro de contacto: qué piezas hacen falta para que la historia sea una sola.

*Diagrama: **Multicanal frente a omnicanal.** Dos mitades. A la izquierda, la multicanal: cuatro canales (voz, chat web, WhatsApp y correo), cada uno con su propia cola, su propio equipo y su propio historial; Patricia aparece tres veces, en tres historiales que no se tocan. A la derecha, la omnicanal: los mismos cuatro canales entran a un solo enrutador, que reparte a un solo grupo de agentes con una bandeja única, y todos leen y escriben en una sola historia del cliente; Patricia aparece una vez, con sus tres contactos en orden.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-1))

## Chat web, correo, redes sociales y WhatsApp: qué cambia en cada uno

Cada canal tiene su propio ritmo, sus propias expectativas y su propia tecnología. La primera distinción es entre canales **sincrónicos** (*synchronous*), donde las dos partes están presentes al mismo tiempo, como la llamada, y **asincrónicos** (*asynchronous*), donde cada uno contesta cuando puede, como el correo. Los canales de mensajería están en el medio: a veces la conversación va rápida y a veces el cliente contesta dos horas después.

| Canal | Ritmo | Respuesta que espera el cliente | Cuántos a la vez por agente | Cómo se identifica al cliente |
|---|---|---|---|---|
| Voz | sincrónico | segundos | uno | número que llama, IVR (*Interactive Voice Response*, respuesta de voz interactiva) |
| Chat web | casi sincrónico | menos de un minuto | dos o tres | sesión en la web o en la app |
| WhatsApp y otras apps de mensajería | mixto | minutos | tres o más | número de teléfono verificado |
| Redes sociales | mixto, a veces público | una hora o menos | varios | usuario de la red, sin datos personales |
| Correo | asincrónico | horas o un día | uno por vez, pero muchos en la bandeja | dirección de correo |

**El chat web** (*web chat*) es la ventanita que aparece en la página o en la aplicación. Por dentro, el navegador del cliente abre una conexión que se mantiene abierta con la plataforma del centro de contacto, normalmente con **WebSocket**, un protocolo que permite que el servidor mande mensajes al navegador sin que el navegador los pida cada vez ([RFC 6455](https://www.rfc-editor.org/rfc/rfc6455), donde **RFC**, *Request for Comments*, solicitud de comentarios, son los documentos que publican las normas de Internet). Empieza con una petición **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto) común, con el encabezado `Upgrade: websocket`; si el servidor acepta, responde `101 Switching Protocols` y esa misma conexión queda abierta para los mensajes de ida y de vuelta. Cada mensaje del cliente viaja por esa conexión y aparece en la pantalla del agente; cada respuesta vuelve por el mismo camino. Si el cliente entró a la página con su usuario, el chat ya sabe quién es: es la mejor identificación de todos los canales.

*Diagrama: **Cómo se abre y se usa la conexión del chat.** Tres participantes con su línea de vida: el navegador de Patricia, la plataforma del centro de contacto y el agente; el tiempo corre hacia abajo. ① El navegador manda una petición HTTP con `Upgrade: websocket`. ② La plataforma responde `101 Switching Protocols` y la conexión queda abierta: termina la fase de abrir. ③ Patricia escribe un mensaje por esa conexión. ④ La plataforma se lo muestra al agente. ⑤ El agente responde. ⑥ La respuesta llega al navegador sin que este la pida. A la derecha, las dos fases: abrir con una petición normal y conversar por la conexión abierta.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-5))

### Práctica (en el navegador): Mira cómo viaja un mensaje de chat

Vas a abrir una página pública que mantiene una conexión WebSocket con un servidor de eco (devuelve lo que le mandas) y a mirar los mensajes en las herramientas de desarrollador (*DevTools*) del navegador. No hace falta registrarse y no se envía nada a nadie más que a ese servidor de prueba.

1. Abre Chrome, Edge o Firefox y presiona F12 para abrir las DevTools. Ve a la pestaña **Red** (*Network*) y elige el filtro **WS**.
2. Con las DevTools abiertas, entra a [echo.websocket.org/.ws](https://echo.websocket.org/.ws). Verás aparecer una conexión en la lista.
3. Haz clic en esa conexión y abre la pestaña **Mensajes** (*Messages*).
4. En la página, escribe «Hola, soy una prueba» en el cuadro de texto y aprieta *Send Message*.

**Qué observar:** la conexión aparece una sola vez, con el código `101 Switching Protocols`, y se queda abierta. Cada mensaje que mandas aparece como una línea con flecha hacia arriba y la respuesta del servidor, casi al instante, con flecha hacia abajo, por la misma conexión. Así funciona el chat de un centro de contacto: una conexión que se mantiene abierta durante toda la conversación, por la que van y vienen los mensajes del cliente y del agente, sin volver a cargar la página.

**El correo** (*email*) es el canal asincrónico por excelencia. Los mensajes llegan por **SMTP** (*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo), el protocolo con que los servidores de correo se pasan los mensajes, a un buzón como `atencion@bancoejemplo.com`. La plataforma del centro de contacto lee ese buzón, convierte cada correo en un caso, lo clasifica (a veces con reglas por palabras, a veces con modelos de lenguaje) y lo pone en cola. El cliente no espera respuesta en segundos sino en horas, así que el correo se puede atender en los ratos tranquilos de la curva de llamadas del capítulo 8. Su dificultad es otra: el cliente escribe todo de una vez, a veces con adjuntos, y la respuesta tiene que resolver sin poder preguntar en el momento.

### Práctica (en la terminal): Mira a dónde llega el correo de un dominio

Cada dominio publica en el **DNS** (*Domain Name System*, sistema de nombres de dominio) a qué servidores hay que entregarle su correo: son sus registros **MX** (*mail exchanger*, intercambiador de correo). Así empieza el viaje de cualquier correo que un cliente manda a un centro de contacto. Vas a consultar los de un dominio público.

```
# Windows
nslookup -type=mx wikipedia.org

# macOS y Linux
dig mx wikipedia.org +short
```

1. Mira cuántos servidores aparecen y qué número de preferencia tiene cada uno.
2. Repite con el dominio de tu propia empresa o de tu proveedor de correo.

**Qué observar:** aparecen uno o más nombres de servidor con un número delante, la preferencia: el remitente prueba primero el de número más bajo y, si no responde, el siguiente. Si dos tienen el mismo número, el correo se reparte entre ellos. Muchas empresas tienen su correo en un proveedor de la nube, y su nombre aparece en el MX. El centro de contacto no recibe el correo directamente: lo lee de ese buzón y lo convierte en un caso de su cola.

*Diagrama: **El viaje de un correo hasta el centro de contacto.** Cuatro participantes con su línea de vida: el correo de Patricia, el DNS, el servidor de correo del banco con su buzón y la plataforma del centro de contacto. ① El servidor de Patricia pregunta al DNS por el registro MX de `bancoejemplo.com`. ② El DNS responde con el servidor del banco y su preferencia. ③ El servidor de Patricia entrega el mensaje por SMTP y recibe un «250 OK». ④ El mensaje queda en el buzón `atencion@bancoejemplo.com`. ⑤ La plataforma del centro de contacto lee el buzón. ⑥ Crea un caso, lo clasifica y lo pone en cola. A la derecha, las fases: buscar, entregar y convertir en caso.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-6))

**Las redes sociales** tienen dos caras. Los mensajes privados funcionan como cualquier mensajería. Pero los comentarios públicos («Banco Ejemplo, hace una hora que no me atienden») los ve todo el mundo, y la regla de oro es contestar rápido en público, sin datos personales, y pasar la conversación a un canal privado: «Te escribimos por mensaje privado para ayudarte». Las plataformas del centro de contacto se conectan a las redes por sus interfaces de programación y traen las menciones a la misma cola.

**WhatsApp y las otras aplicaciones de mensajería** son hoy el canal escrito que más crece en América Latina. La empresa no usa la aplicación del celular, sino la plataforma para empresas (WhatsApp Business Platform), a la que se conecta por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) directamente o a través de un proveedor. Tiene ventajas enormes: el número de teléfono del cliente ya viene verificado, la conversación queda en el celular del cliente, puede mandar fotos y documentos, y el cliente contesta cuando quiere sin perder el hilo. Y tiene reglas propias, que se ven al final del capítulo.

## La bandeja única y el enrutamiento universal: un mismo ACD para todos los canales

Para que la historia sea una sola, hacen falta dos piezas. La primera, del lado del agente: la **bandeja única** (*unified agent desktop*), una sola pantalla donde le llegan las llamadas, los chats, los mensajes y los correos, con la ficha del cliente y su historial de todos los canales al lado. Es el escritorio del agente del capítulo 6, ampliado a todos los canales.

La segunda, del lado del centro: el **enrutamiento universal** (*universal routing*), que significa que el mismo distribuidor, el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas) del capítulo 5, decide quién atiende cada contacto sin importar de qué canal viene. Una sola **cola universal** (*universal queue*) en lugar de una cola de voz, otra de chat y otra de correo. El ACD aplica las mismas ideas de siempre (habilidades, prioridades, desbordes) con dos agregados:

- **La capacidad del agente.** Una llamada ocupa al agente por completo; un chat, solo una parte; un correo, otra. Muchas plataformas lo expresan en **unidades de capacidad** (*capacity units*): por ejemplo, un agente tiene 100 unidades, una llamada usa 100, un chat 30 y un correo 50. Con dos chats abiertos (60 unidades), puede recibir un tercero, pero no una llamada.
- **El tipo de trabajo.** Las llamadas y los chats son de **tiempo real** (*real-time*): si nadie los atiende ya, el cliente se va. Los correos y muchos mensajes son **diferibles** (*deferrable*): pueden esperar minutos u horas. El ACD les da prioridad a los primeros y llena los huecos con los segundos. Algunos centros permiten incluso que una llamada **interrumpa** un correo a medio escribir, que queda guardado para después.

*Diagrama: **El enrutamiento universal en Contacto Uno.** De izquierda a derecha, en tres franjas. En la del cliente, cinco canales: teléfono, chat web, WhatsApp, redes sociales y correo. En la del centro de contacto, cada canal entra por su conector (la troncal **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) y el IVR para la voz, WebSocket para el chat, la API de la plataforma de mensajería, la API de la red social y el buzón de correo) y todos llegan al enrutador universal, el ACD, que reparte según habilidades, prioridad y capacidad libre de cada agente. A la derecha, la bandeja única del agente, que muestra a la vez una llamada o varios chats y correos. Debajo, en la franja de los sistemas del negocio, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y el registro de interacciones: una sola historia del cliente que el enrutador consulta y que cada agente lee y actualiza.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-2))

Esa historia única no vive en la plataforma de contacto sino, casi siempre, en el CRM, el sistema que guarda los datos y la relación de cada cliente, y que el curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html) explica a fondo. Cada interacción, del canal que sea, se registra allí con la misma clave: el identificador del cliente, más un identificador del caso cuando el asunto sigue abierto. Si los canales no comparten esa clave (si el chat guarda «visitante 8812» y la voz guarda el número de teléfono), no hay omnicanalidad posible, por más bandeja única que haya: el problema es de datos antes que de pantallas.

## Concurrencia: cuántos chats atiende un agente a la vez y qué pasa con la calidad

En la voz, un agente atiende una llamada. En el chat, puede atender varios a la vez, porque entre un mensaje y el siguiente del cliente hay segundos o minutos libres. A eso se le llama **concurrencia** (*concurrency*). Parece una ganancia gratis: si un agente atiende tres chats, hace falta un tercio de los agentes. No es así, por tres razones:

1. **Cada chat dura más.** Mientras el agente contesta en un chat, los otros esperan. Un chat que solo dura ocho minutos, con tres a la vez puede durar doce o más.
2. **El cliente espera más entre respuesta y respuesta.** Ese tiempo, que el cliente ve como «nadie me contesta», es lo que más baja la satisfacción en el chat.
3. **Los errores crecen.** Con cuatro conversaciones abiertas, mandar una respuesta al chat equivocado (con datos de otra persona) deja de ser raro. En un banco, eso es un incidente de seguridad.

Por eso los centros fijan un **máximo de concurrencia** por agente y por tipo de contacto: dos o tres chats para la mayoría, uno solo para los temas delicados (un fraude, un reclamo grave) y más en los canales de mensajería, donde el cliente contesta lento. La cuenta de cuántos agentes hacen falta usa la misma lógica de Erlang C del capítulo 8, pero sobre «lugares de chat» en vez de agentes, y con un tiempo de atención que crece con la concurrencia. Pruébalo.

> **Laboratorio interactivo: Concurrencia**
>
> Mueve cuántos chats atiende cada agente a la vez y mira, para la cola de chat del banco, cuánto dura cada chat, cuánto espera el cliente entre respuesta y respuesta, la satisfacción estimada y cuántos agentes hacen falta para responder el 80 % de los chats en menos de un minuto. Después cambia el volumen de chats y la duración base.
>
> Modelo de ejemplo: cada chat extra a la vez alarga un 25 % la duración de todos; el cliente espera unos 25 s entre respuestas con un solo chat y bastante más con varios; la satisfacción baja con esa espera. Los agentes salen de Erlang C sobre los «lugares de chat» (agentes × concurrencia), con objetivo de primera respuesta del 80 % en 60 s: es una aproximación.
>
> Se usa en la página: https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-lab-1

## Pasar de canal: del bot al humano, del chat a la llamada, con el contexto

Los clientes cambian de canal por muchas razones: el chat no resolvió, se les acabó el tiempo en la oficina, necesitan algo urgente, o el propio centro les propone pasar a una llamada porque el tema es complejo. El paso más frecuente de todos es del **bot** al humano: el asistente automático resuelve lo simple (cuándo llega la tarjeta, dónde está la sucursal) y pasa a una persona lo demás.

Lo que define un buen cambio de canal es que **el contexto viaje con el cliente**. Eso es lo mismo que el capítulo 6 llamó transferir con contexto, ahora entre canales:

- **Quién es**, ya verificado. Si Patricia se autenticó en WhatsApp con un código, el agente del chat no tiene por qué pedirle de nuevo todos los datos (aunque puede pedir una verificación más liviana, según el riesgo de lo que vaya a hacer).
- **Qué quiere**, con el resumen de lo que ya se habló, no la transcripción entera.
- **Qué se hizo**, el caso abierto con su número, su estado y los compromisos tomados («la tarjeta se envía a la oficina»).

Así fue el lunes de Patricia en un centro omnicanal:

1. **8:15, WhatsApp.** El bot del banco la reconoce por su número, le manda un código de verificación y encuentra el caso de reposición abierto el domingo por Gabriel: la tarjeta sale hoy y llega en tres a cinco días hábiles a su casa. Patricia pide que la manden a la oficina. El bot no puede cambiar la dirección de envío y pasa la conversación a la cola de mensajería, con el resumen. Un agente confirma la nueva dirección con una pregunta de seguridad y la actualiza.
2. **12:30, chat web.** Patricia entra a la banca por internet con su usuario y abre el chat: quiere confirmar que la oficina queda bien escrita. El agente que la atiende ve en la bandeja única la conversación de la mañana y el caso. Confirma en treinta segundos.
3. **18:00, llamada.** Patricia necesita pagar una factura hoy. Llama al 0800-555-0200; el IVR la identifica, ve que tiene un caso abierto de reposición y la manda a la cola de tarjetas con la marca «caso abierto». Gabriel, que empieza su turno de noche, ve el historial completo y le ofrece activar una tarjeta virtual en la app mientras llega la física.

*Diagrama: **Tres canales, un caso.** Seis participantes con su línea de vida: Patricia, el bot de WhatsApp, el agente de mensajería, el agente del chat web, el IVR con Gabriel, y el CRM con el caso. ① Patricia escribe por WhatsApp; el bot la verifica con un código y lee el caso abierto en el CRM. ② El bot pasa la conversación al agente con el resumen; el agente cambia la dirección y lo anota en el caso. ③ A las 12:30, Patricia abre el chat web ya autenticada; el agente lee el historial del caso y confirma. ④ A las 18:00 llama; el IVR la identifica, encuentra el caso y la enruta a la cola de tarjetas. ⑤ Gabriel lee todo y le ofrece la tarjeta virtual; el caso suma el tercer contacto. Las flechas hacia el CRM son el contexto que viaja: punteadas cuando se lee y continuas cuando se escribe.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-3))

En un centro multicanal, la misma historia tiene tres comienzos: en el chat, Patricia vuelve a explicar que le robaron la tarjeta y que pidió el envío a la oficina; en la llamada, lo explica por tercera vez, se autentica de nuevo con todas las preguntas y el agente no sabe si el cambio de dirección se hizo. Míralo en el laboratorio.

> **Laboratorio interactivo: Una historia, tres canales**
>
> Sigue a Patricia en su lunes: empieza en WhatsApp, sigue por el chat web y termina llamando. Avanza paso a paso y mira qué ve el agente en cada canal, con bandeja única y sin ella. Cuenta las preguntas que se repiten, las veces que se autentica y los minutos que pierde.
>
> Recorrido de ejemplo. Las preguntas en naranja son las que Patricia ya había contestado en un contacto anterior. Los minutos son los que pasa Patricia en cada contacto.
>
> Se usa en la página: https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-lab-2

## Plantillas, tiempos de respuesta y ventanas de conversación en las apps de mensajería

Cada canal escrito tiene sus propias reglas de tiempo. En el chat web, el cliente está mirando la pantalla: la primera respuesta debe llegar en menos de un minuto y cada respuesta siguiente en pocos segundos. En el correo, el compromiso es en horas, y muchos centros prometen responder en el mismo día hábil. En las redes sociales, la expectativa ronda la hora. Estos compromisos se miden con un nivel de servicio propio de cada canal, igual que el 80/20 de la voz: por ejemplo, el 80 % de los chats con primera respuesta en 60 segundos o el 90 % de los correos respondidos en 8 horas hábiles. El capítulo 11 trata las métricas de cada uno.

Las aplicaciones de mensajería agregan reglas que no pone el centro de contacto sino la plataforma. En la plataforma para empresas de WhatsApp, las más importantes son:

- **La ventana de atención al cliente** (*customer service window*). Cuando el cliente le escribe a la empresa, se abre una ventana de **24 horas**. Dentro de ella, la empresa puede contestar con mensajes libres, como en cualquier chat. Cada mensaje nuevo del cliente reinicia el reloj.
- **Las plantillas** (*message templates*). Fuera de esa ventana, la empresa solo puede escribir con mensajes de plantilla aprobados previamente por la plataforma, que se clasifican en tres categorías: **marketing** (promociones), **utilidad** (avisos de una transacción o de un servicio, como «su tarjeta fue enviada») y **autenticación** (códigos de verificación).
- **El consentimiento.** Para escribirle primero a un cliente, la empresa necesita su permiso para recibir mensajes por ese canal, y el cliente puede bloquear o reportar a la empresa, lo que baja su calidad en la plataforma.
- **El precio.** Desde julio de 2025, la plataforma cobra por mensaje de plantilla entregado, con precios distintos por categoría y por país; las condiciones cambian, así que se consultan en la página de precios de la plataforma.

*Diagrama: **La ventana de 24 horas de WhatsApp.** Tres participantes: Patricia, la plataforma de mensajería y el centro de contacto del banco; el tiempo corre hacia abajo. ① El lunes a las 8:15 Patricia escribe y se abre la ventana de atención. ② Dentro de ella, el bot y el agente responden con mensajes libres. ③ A las 8:40 Patricia escribe de nuevo y el reloj vuelve a 24 horas. ④ El martes a las 8:40 la ventana se cierra. ⑤ El miércoles, el banco quiere avisarle que la tarjeta llega al día siguiente: fuera de la ventana, solo puede usar una plantilla aprobada de la categoría utilidad. ⑥ Patricia contesta «¡Gracias!» y se abre una ventana nueva. A la derecha, la barra de la ventana: en el color del canal mientras está abierta y, en naranja, el tramo en que solo se pueden mandar plantillas.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-4))

Para el centro de contacto, estas reglas tienen consecuencias concretas. Si un agente deja pendiente una conversación de WhatsApp para «contestar mañana» y la ventana se cierra, ya no puede escribir libremente: tiene que usar una plantilla. Por eso las plataformas muestran en la bandeja cuánto le queda a cada ventana y priorizan las que están por vencer. Y los avisos salientes del capítulo 9 por mensajería no se improvisan: se diseñan como plantillas, se aprueban con anticipación y se mandan solo a quien dio permiso.

## Los bots y el diseño conversacional, en una línea

Los bots que atienden la primera parte de una conversación escrita, y cada vez más también la de voz, se diseñan con las técnicas del curso [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html): intenciones, flujos, modelos de lenguaje y el traspaso a una persona. Para el centro de contacto, lo que importa es que el bot sea un canal más dentro de la misma historia: que identifique al cliente, que lea y escriba en el mismo caso, y que pase a un humano con el resumen cuando no puede resolver.

> **Un caso real.** Un banco mediano de la región abrió WhatsApp como canal de atención y lo puso a cargo de un equipo separado, con una herramienta propia, sin conexión con el CRM ni con la cola de voz. En pocos meses, WhatsApp recibía más contactos que el chat web, pero las encuestas mostraban algo raro: los clientes que empezaban por WhatsApp terminaban llamando más que los demás. Al revisar las conversaciones vieron por qué: el equipo de WhatsApp no podía ver ni tocar los casos, así que muchas conversaciones terminaban en «llame al 0800», y el agente de voz empezaba de cero. Unificaron los canales en una sola plataforma, con el mismo identificador de cliente y de caso, y dejaron que el bot de WhatsApp leyera el estado de los casos abiertos. Las llamadas de seguimiento bajaron de forma notable en el semestre siguiente.

> **En la práctica.** Si tu área decide abrir un canal nuevo (un número de WhatsApp para cobranza, un chat en la app, una cuenta en una red social), las preguntas que conviene hacer antes son: ¿quién lo atiende y con qué herramienta?, ¿entra a la misma cola y a la misma bandeja que los demás canales?, ¿con qué dato se identifica al cliente y cómo se une con su ficha?, ¿qué compromiso de respuesta se le promete al cliente y quién lo mide?, ¿qué pasa si el cliente quiere pasar a una llamada? Un canal que se abre sin esas respuestas no agrega una puerta: agrega un laberinto.

Lo que te llevas de este capítulo cabe en una frase: **el canal es la puerta, no la historia**. La conversación pertenece al cliente y viaja con él, de WhatsApp al chat y del chat a la llamada. Para que eso pase hacen falta un enrutador universal que reparta todos los canales con las mismas reglas, una bandeja única para el agente y, sobre todo, un mismo identificador del cliente y del caso en todos los sistemas.

### Pruébate

- **¿Qué diferencia hay entre un centro multicanal y uno omnicanal?**
  Respuesta: En el multicanal la empresa está en muchos canales, pero cada uno tiene su sistema, su equipo y su historial; en el omnicanal todos los canales son puertas a una misma historia del cliente y un mismo enrutador reparte los contactos de todos.
- **¿Por qué un correo puede esperar y un chat no, y cómo lo aprovecha el enrutamiento universal?**
  Respuesta: El chat es de tiempo real: el cliente está mirando la pantalla y se va si nadie contesta. El correo es diferible: el cliente espera la respuesta en horas. El enrutador da prioridad a la voz y al chat, y llena los huecos de los agentes con correos.
- **Si un agente tiene 100 unidades de capacidad, una llamada usa 100 y un chat 30, ¿cuántos chats puede tener abiertos y puede recibir una llamada con uno abierto?**
  Respuesta: Hasta tres chats (90 unidades). Con un solo chat abierto ya no le cabe una llamada de 100 unidades.
- **¿Por qué con tres chats a la vez no hacen falta exactamente un tercio de los agentes?**
  Respuesta: Porque cada chat dura más (el agente reparte su atención), así que la ganancia es menor que tres a uno; además sube la espera del cliente entre respuestas y el riesgo de errores.
- **¿Qué tres cosas debe llevar el contexto cuando un cliente cambia de canal?**
  Respuesta: Quién es, ya verificado; qué quiere, con un resumen de lo hablado; y qué se hizo, con el caso abierto, su estado y los compromisos.
- **¿Qué puede mandar una empresa por WhatsApp fuera de la ventana de 24 horas?**
  Respuesta: Solo mensajes de plantilla aprobados previamente, de marketing, utilidad o autenticación, y a clientes que dieron su permiso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mantiene viva una conexión WebSocket cuando hay proxies o balanceadores en el camino que cierran las conexiones inactivas, y para qué sirven los mensajes ping y pong?
   Pista: busca «WebSocket ping pong keepalive idle timeout».
2. ¿Cómo comprueba un servidor de correo que un mensaje que dice venir de un banco viene de verdad de ese banco?
   Pista: busca «SPF, DKIM y DMARC».
3. ¿Qué es el cifrado de extremo a extremo de las aplicaciones de mensajería y qué cambia cuando del otro lado hay una empresa que usa un proveedor?
   Pista: busca «WhatsApp Business cifrado extremo a extremo proveedor».
4. ¿Qué es RCS y por qué se lo presenta como el sucesor del SMS?
   Pista: busca «RCS Business Messaging GSMA».
5. ¿Cómo se identifica a un mismo cliente que escribe desde un número, un correo y un usuario de red social distintos?
   Pista: busca «resolución de identidad del cliente CRM».

### Para saber más

- [Precios y ventana de atención de la plataforma para empresas de WhatsApp (Meta, inglés)](https://developers.facebook.com/docs/whatsapp/pricing) · referencia
- [Pautas de las plantillas de mensajes de WhatsApp (Meta, inglés)](https://developers.facebook.com/docs/whatsapp/message-templates/guidelines) · referencia
- [La API de WebSockets, en MDN](https://developer.mozilla.org/es/docs/Web/API/WebSockets_API) · lectura
- [RFC 6455: The WebSocket Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc6455) · norma
- [Atención al cliente, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Sistemas CRM: tabla de contenido](https://aaramirez.github.io/sistemas-crm/temario.html) · curso
