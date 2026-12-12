---
titulo: "La llamada de punta a punta"
curso: "Cómo funciona un call center"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La llamada de punta a punta

*Héctor llama porque se quedó sin Internet y Patricia porque le robaron la tarjeta. Este capítulo sigue las dos llamadas segundo a segundo: por qué red llegan, quién contesta, cuánto esperan, qué ve el agente, cómo se cierran y qué queda guardado cuando cuelgan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html.

Lunes, 9:00 de la mañana. Héctor Salinas lleva veinte minutos sin Internet en la casa 118 de Las Acacias. Ya reinició el router dos veces y la luz roja sigue ahí. Toma el celular y marca el número que viene en su factura: **0800-555-0100**. Desde que aprieta el botón verde hasta que cuelga pasan unos seis minutos. Él escucha un menú, una música, una voz que se llama Lucía y una encuesta. Lo que no ve es que en esos seis minutos su llamada cruzó dos redes, pasó por una puerta de seguridad, fue clasificada por una central, consultada contra dos sistemas de Fibra Ejemplo, puesta en una fila, entregada a una persona elegida entre cuarenta y tres, grabada, anotada y convertida en una docena de números.

Domingo, 22:40. Patricia Rojas sale de un restaurante y se da cuenta de que no tiene la cartera. Adentro estaba su tarjeta de crédito terminada en **4417**. Marca el **0800-555-0200** de Banco Ejemplo. Su llamada recorre las mismas piezas, pero con otra urgencia, otro horario y otras preguntas.

Este capítulo sigue esas dos llamadas paso a paso. Cada paso tiene un sistema responsable y un tiempo medible, y esa es la idea que importa: una llamada es una secuencia de estados, y casi todo lo que se hace para mejorar un centro de contacto consiste en acortar o eliminar alguno de ellos.

*Diagrama: **La llamada de Héctor, de punta a punta.** Siete participantes de izquierda a derecha: Héctor con su celular, la red pública, la central de Contacto Uno (con su **SBC**, *Session Border Controller*, controlador de borde de sesión), el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva), el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas), Lucía con su escritorio y los sistemas de Fibra Ejemplo. El tiempo corre hacia abajo. Las flechas numeradas siguen la llamada: ① Héctor marca y la red entrega la llamada; ② la central la manda al IVR de Fibra Ejemplo; ③ y ④ el IVR busca su número y el estado de su zona; ⑤ le avisa de la falla y Héctor pide un agente; ⑥ la llamada espera en la cola; ⑦ el ACD se la da a Lucía y la ficha aparece, con el estado de la **ONT** (*Optical Network Terminal*, terminal óptico de red, el equipo de fibra que está dentro de la casa); ⑧ conversan; ⑨ Héctor cuelga y responde la encuesta; ⑩ Lucía tipifica y la llamada queda registrada. A la derecha, las fases con sus segundos.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-1))

## Del teléfono del cliente a la central del centro de contacto

Cuando Héctor marca el 0800-555-0100, su celular no sabe dónde está Contacto Uno. Ni siquiera sabe que existe. Lo único que sabe es que marcó un número que empieza con 0800, y eso para la red de su operador quiere decir: «este es un **número gratuito** (*toll-free number*), lo paga quien recibe la llamada, y hay que averiguar a dónde se entrega».

> **Imagínalo así.** Un número gratuito funciona como un apartado postal. Tú escribes «Apartado 100» en el sobre sin saber en qué edificio está la oficina que lo recibe, y el correo tiene un registro que dice a qué dirección real llevarlo. Si mañana la empresa se muda, cambia el registro, no el apartado. Por eso Fibra Ejemplo puede cambiar de centro de contacto sin cambiar el número que aparece en sus facturas.

El operador de Héctor consulta una base de datos de números de servicio, que dice qué operador tiene a cargo ese 0800 y a qué número real se traduce. Con esa respuesta, la llamada viaja por la red pública hasta el operador que tiene contratado Fibra Ejemplo para su línea gratuita, y ese operador la entrega a Contacto Uno por una **troncal** (*trunk*), la conexión por la que entran y salen las llamadas del centro. Hoy casi todas son **troncales SIP** (*SIP trunks*): la llamada viaja como datos por una conexión **IP** (*Internet Protocol*, protocolo de Internet: el sistema de direcciones y paquetes con que viajan los datos), con el protocolo **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, descrito en la **RFC** 3261, *Request for Comments*, petición de comentarios: así llama a sus normas el organismo que estandariza Internet) para armarla y cerrarla y **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real, [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550)) para llevar la voz. Cómo funcionan por dentro está en el capítulo [Voz sobre IP de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html).

Con la llamada viajan dos números que el centro de contacto usará durante todo el camino:

- El **número que llama**, que en el oficio se conoce como **ANI** (*Automatic Number Identification*, identificación automática del número) o *caller ID*. Es el celular de Héctor. Servirá para reconocerlo.
- El **número marcado**, conocido como **DNIS** (*Dialed Number Identification Service*, servicio de identificación del número marcado). Es el 0800-555-0100. Servirá para saber que la llamada es para Fibra Ejemplo y no para Banco Ejemplo, aunque las dos lleguen por las mismas troncales.

En el borde de Contacto Uno, la llamada pasa por el **SBC**, que comprueba que viene de un operador conocido y la deja entrar. Luego llega a la **central** (*PBX*), que mira el número marcado, consulta su **plan de marcación** (*dial plan*) y decide: el 0800-555-0100 va al IVR de Fibra Ejemplo. Todo esto tarda unos cuatro segundos, la mayor parte en la red pública. El capítulo [Central y troncales SIP](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) abre estas piezas.

La llamada de Patricia hace el mismo camino, con otro número marcado: el 0800-555-0200 la lleva al IVR de Banco Ejemplo.

### Práctica (en la terminal): Mira una llamada SIP de verdad en Wireshark

Vas a descargar una captura pública de ejemplo con dos llamadas de voz sobre IP y abrirla con **Wireshark**, el analizador de tráfico gratuito y de código abierto. No capturas nada de tu red ni llamas a nadie: solo miras una grabación de paquetes que el proyecto Wireshark publica para aprender. Instala Wireshark desde su sitio oficial si no lo tienes y descarga la captura:

```
# Windows (PowerShell)
curl.exe -L -o sip-rtp-g711.pcap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/sip-rtp-g711.pcap

# macOS y Linux
curl -L -o sip-rtp-g711.pcap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/sip-rtp-g711.pcap
```

1. Abre el archivo en Wireshark (*File* → *Open*).
2. Ve a *Telephony* → *VoIP Calls*. Verás dos llamadas en la lista, con su hora de inicio y de fin.
3. Selecciona la primera y aprieta *Flow Sequence*: es el diagrama de la llamada, con una línea de vida por equipo y una flecha por mensaje.
4. Vuelve a la lista y aprieta *Play Streams* para escuchar la voz que viaja en los paquetes.

**Qué observar:** la primera llamada empieza con un `INVITE` (la llamada que llega, el equivalente al momento en que la central recibe la de Héctor), sigue con `100 Trying` («la estoy procesando»), `200 OK` (contestó) y `ACK` (confirmado), luego unos nueve segundos de paquetes RTP en las dos direcciones, y termina con un `BYE` (colgó). Esos tres momentos, entrada, respuesta y fin, son los que la central anota en el registro de cada llamada, y de ellos salen casi todas las métricas. Esta captura viene de un generador de pruebas, que contesta sin hacer sonar: en una llamada real verías también un `180 Ringing` entre el `100` y el `200`. La primera llamada usa el **códec** (*codec*, codificador-decodificador: el programa que convierte la voz en números y de vuelta) **G.711**, la norma de la **UIT-T** (*ITU-T*, el sector de normalización de la Unión Internacional de Telecomunicaciones) para digitalizar la voz telefónica, en su variante **µ-law** (**PCMU**, *Pulse Code Modulation* µ-law, modulación por codificación de pulsos); la segunda llamada usa la variante **A-law** (**PCMA**, el mismo método con la ley A).

## Bienvenida, menú e identificación

Lo primero que oye Héctor no es una persona, sino el **IVR**: el menú automático que contesta todas las llamadas. Su trabajo en estos segundos es triple: saludar y avisar que la llamada se graba, identificar al cliente y averiguar qué necesita.

El IVR de Fibra Ejemplo toma el número que llama y lo busca en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), donde está la ficha de cada cliente. Encuentra a Héctor Salinas, casa 118 de Las Acacias, manzana 8. Con ese dato hace una segunda consulta, esta vez al sistema que conoce el estado de la red, y la respuesta es que las manzanas 7 y 8 están sin servicio desde las 8:40 por un cable de distribución cortado.

Entonces, en lugar de recitar el menú completo, el IVR dice algo así: «Detectamos una falla que afecta el servicio en su zona desde las 8:40. Nuestro equipo ya está trabajando y estimamos restablecerlo antes de la una de la tarde. Si desea que le avisemos por mensaje de texto cuando el servicio vuelva, marque 1. Si necesita hablar con un agente, marque 0». Héctor quiere saber si tiene que estar en casa para la reparación, así que marca 0.

Patricia, el domingo, vive otra cosa. El IVR de Banco Ejemplo también reconoce su número, pero un banco no puede confiar solo en eso: un número se puede falsificar y un celular se puede robar. Le pide que marque su número de documento con el teclado. Con el número que llama y el documento coincidiendo, el IVR la da por identificada en un primer nivel y le ofrece lo que más piden a esa hora: «Para bloquear su tarjeta terminada en 4417, marque 1. Para hablar con un asesor, marque 0». El bloqueo automático está a una tecla, pero Patricia quiere saber si alguien ya usó la tarjeta, y marca 0.

Las dos decisiones son razonables y frecuentes. El IVR resolvió una parte: sabe quién llama, sabe por qué y le dio al cliente una salida sin agente. Lo que no logró resolver pasa a la siguiente pieza con todo lo que averiguó. El capítulo [IVR](https://aaramirez.github.io/call-center/04-ivr.html) entra en el diseño de estos menús, en cómo se identifica a un cliente y en cómo se mide si el IVR ayuda o estorba.

## La cola: esperar, el mensaje de espera y la posición

Cuando Héctor marca 0, el IVR entrega la llamada al **ACD**, junto con lo que sabe: quién es, qué cola corresponde (soporte de Fibra Ejemplo), que ya escuchó el aviso de falla masiva y que igual pidió un agente. Si hay un agente libre, el ACD se la da de inmediato. Si no, la pone en una **cola** (*queue*): una fila ordenada de llamadas que esperan.

A las 9:00 de un lunes con falla, no hay agentes libres. La cola de Fibra Ejemplo tiene dos llamadas antes que la de Héctor. Mientras espera, el ACD le reproduce lo que se configuró para esa cola:

- **Un mensaje de espera** (*queue announcement*): «Todos nuestros agentes están ocupados; su llamada será atendida en breve».
- **Música** (*music on hold*), para que el cliente sepa que la llamada sigue viva. El silencio hace colgar.
- **La posición o el tiempo estimado** (*position in queue*, *expected wait time*): «Usted es el número siete en la fila» o «el tiempo de espera estimado es menor a un minuto». Ayuda a decidir si esperar, pero un estimado que falla molesta más que no decir nada.
- **Una oferta de devolución de llamada** (*callback*): «Si prefiere que lo llamemos, marque 1 y conservará su lugar en la fila». La llamada se cuelga, pero el lugar se guarda en una **cola virtual** (*virtual queue*) y, cuando le toca, el sistema llama al cliente.

Algunos clientes no esperan y cuelgan antes de que los atiendan. A eso se le llama **abandono** (*abandonment*), y es una de las métricas más vigiladas: cada llamada abandonada es un cliente que no fue atendido y que probablemente vuelva a llamar más enojado.

Héctor entra a la cola a las 9:00:40 y espera 16 segundos. No es casualidad: Sergio, el analista de fuerza de trabajo, programó 43 agentes para la media hora de 9:00 a 9:30 justamente para que la espera media rondara los 15 segundos y el 80 % de las llamadas se contestara antes de los 20. Con un agente menos, la espera media habría subido a unos 24 segundos. Esa sensibilidad, en la que un agente cambia tanto, es el tema del capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html).

*Diagrama: **Lo que puede pasar en la cola.** La llamada entra a la cola desde el IVR, a la izquierda, y tiene cuatro salidas posibles. La más común: un agente queda libre y la llamada es atendida. Si el cliente se cansa, cuelga: es un abandono. Si acepta la devolución de llamada, sale de la línea pero conserva su lugar en una cola virtual, y el sistema lo llama cuando le toca. Si la espera supera un límite, la llamada se desborda a otra cola o a otro sitio. Debajo, lo que oye el cliente mientras tanto: el mensaje de espera, la música y la posición en la fila.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-2))

Patricia, el domingo a las 22:40, entra a una cola mucho más chica: la del banco recibe unas 60 llamadas por hora a esa hora y tiene 7 agentes. Espera 11 segundos.

## El agente contesta: la ficha aparece y la grabación arranca

A los 16 segundos, Lucía termina su llamada anterior y su trabajo posterior. Su estado en el sistema pasa a **disponible** (*available*). Antes se liberaron otros dos agentes y se llevaron las dos llamadas que esperaban delante. Lucía, que sabe de soporte de Fibra Ejemplo, termina su trabajo posterior a las 9:00:56, es la siguiente agente libre y el ACD le entrega la llamada de Héctor.

En el mismo instante pasan tres cosas:

1. **Suena el teléfono de Lucía**, que no es un aparato sino un **softphone** (teléfono por software) en su computadora, y oye en su diadema un tono corto. En muchos centros, antes de conectar al cliente se le susurra al agente un mensaje de uno o dos segundos (*whisper*): «Fibra Ejemplo, soporte, falla masiva». Así sabe de qué va la llamada antes de decir «hola».
2. **Aparece la ficha**. La **CTI** (*Computer Telephony Integration*, integración de telefonía y computación) avisa al escritorio de Lucía quién llama, y el escritorio abre la ficha de Héctor en el CRM: nombre, dirección, plan, facturas, contactos anteriores, y una línea que dice qué hizo en el IVR («escuchó el aviso de falla masiva; pidió agente»). Al lado, el estado de su equipo: la ONT de la casa 118 no responde desde las 8:40, igual que todas las de las manzanas 7 y 8. A esto se le llama **ficha emergente** (*screen pop*). El capítulo [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html) la explica.
3. **Arranca la grabación**. La voz de los dos lados empieza a guardarse, con la fecha, la hora, el número que llama, la cola y el nombre de la agente, para poder encontrarla después. El capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) cuenta cómo se usa.

Lucía contesta: «Fibra Ejemplo, buenos días, habla Lucía. Señor Salinas, veo que tenemos una falla en su zona, ¿en qué más lo puedo ayudar?». No le pidió el nombre ni la dirección: ya los tenía. Esos segundos que no se gastan en identificar al cliente son el primer ahorro visible de todo lo que pasó antes.

El sistema registra el estado de Lucía en cada momento, porque de esos estados salen las métricas del agente: **disponible**, **sonando** (*ringing*), **en conversación** (*talking*), **en espera** (*on hold*, el cliente escucha música mientras el agente consulta algo), **trabajo posterior** (*after-call work*) y **no disponible** (*not ready*), con un motivo como descanso, formación o reunión.

Con Patricia pasa lo mismo. A Gabriel le suena la llamada, la ficha se abre con su identidad ya validada por el IVR, sus tarjetas, sus últimos movimientos y la opción que eligió: «quiso bloquear la tarjeta 4417; pidió asesor». Gabriel empieza por lo urgente: «Señora Rojas, habla Gabriel. Vamos a bloquear su tarjeta terminada en 4417 ahora mismo».

## Transferir, consultar a un supervisor o devolver la llamada

No todas las llamadas se resuelven con el primer agente. A veces hace falta otra persona, otra área u otro momento. Para eso la central y el ACD ofrecen varias herramientas.

**Poner en espera** (*hold*). El agente deja al cliente escuchando música mientras busca algo o consulta a alguien. Es lo más simple, y también lo que más molesta si se alarga: una espera de más de un minuto sin explicación se siente eterna.

**Consultar** (*consult*). Con el cliente en espera, el agente llama a otra persona, un supervisor o un especialista, habla con ella y vuelve con la respuesta. El cliente nunca habla con el tercero.

**Transferir sin aviso** (*blind transfer*, transferencia ciega). El agente pasa la llamada a otra cola o a otra extensión y se desconecta. Es rápido, pero si el que recibe no sabe de qué se trata, el cliente tiene que contar todo de nuevo.

**Transferir con aviso** (*warm transfer* o *attended transfer*, transferencia asistida). El agente primero habla con quien va a recibir la llamada, le explica el caso y recién entonces la pasa. Cuesta unos segundos más, pero el cliente no repite nada.

**Conferencia** (*conference*). El agente, el cliente y un tercero hablan a la vez. Sirve cuando el especialista necesita oír al cliente.

**Devolver la llamada** (*callback*). Si el caso no se puede resolver ahora, el agente agenda una llamada saliente para más tarde, que a la hora acordada lanza el marcador o el ACD y no el agente marcando a mano. Es una promesa, y una promesa incumplida se convierte en otra llamada, más enojada.

*Diagrama: **Cuatro formas de pasar una llamada.** Cuatro filas, cada una con tres participantes: el cliente, el primer agente y un segundo (un supervisor o un especialista). En la consulta, el cliente queda en espera mientras los dos agentes hablan, y el primero vuelve con la respuesta. En la transferencia sin aviso, la llamada salta al segundo y el primero se va: el segundo no sabe nada. En la transferencia con aviso, los dos agentes hablan primero y luego la llamada pasa con el contexto. En la conferencia, los tres hablan a la vez. A la derecha, cuántas veces tiene que contar su caso el cliente en cada forma.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-3))

Lucía usa la consulta. Héctor pregunta si tiene que quedarse en casa para la reparación. Lucía cree que no, porque el corte es en la calle, pero prefiere confirmarlo. Le dice «permítame un momento, voy a confirmarlo con mi supervisora», lo pone en espera y le escribe a Mónica por el chat interno del centro. Mónica revisa el aviso del incidente: la cuadrilla de Fibra Ejemplo ya está empalmando el cable en la calle y no necesita entrar a ninguna casa. Lucía vuelve a la línea a los 20 segundos: «Confirmado, señor Salinas, no necesita estar en casa; cuando termine la reparación el servicio vuelve solo. Si después de eso su equipo sigue en rojo, llámenos y le agendamos una visita». Si eso pasara, la visita la haría Jorge, uno de los técnicos de campo de Fibra Ejemplo.

Gabriel no necesita transferir: bloquea la tarjeta desde su propia pantalla. Pero mientras revisa los movimientos de la tarjeta 4417, pone a Patricia en espera 15 segundos para mirar con calma: hay un intento de compra por internet a las 22:42, un minuto después del bloqueo, y fue rechazado. Le cuenta a Patricia que la compra no pasó porque la tarjeta ya estaba bloqueada, abre el pedido de una tarjeta nueva y le dice que el caso queda anotado para el área de fraudes. Lo que hace esa área está en el curso [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

## Cerrar: tipificar la llamada, el trabajo posterior y la encuesta

Héctor da las gracias y cuelga. Para él la llamada terminó. Para Lucía, no del todo.

Primero, Lucía **tipifica** la llamada (*call disposition* o *wrap-up code*): elige de una lista el motivo y el resultado. En este caso, «Sin servicio — falla masiva conocida — informado, sin visita». La tipificación parece un trámite, pero es la materia prima de muchos reportes: cuántas llamadas generó la falla, cuántas se resolvieron sin visita, qué temas crecen esta semana.

Después escribe una nota corta en la ficha y asocia la llamada al incidente masivo que abrió el centro de operaciones de Fibra Ejemplo. Así, cuando la falla se cierre, el sistema sabe que tiene que avisarle a Héctor, y si él vuelve a llamar, el próximo agente verá lo que ya se le dijo. Ese registro es un caso o un **ticket**; cómo se gestionan los tickets y la mesa de ayuda en un operador está en el capítulo [Atención al cliente de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html).

Todo este tiempo después de colgar se llama **trabajo posterior a la llamada** (*after-call work*, ACW). Lucía tarda 60 segundos: Héctor colgó a las 9:05:16 y ella termina a las 9:06:16. Mientras está en ese estado, el ACD no le entrega llamadas nuevas. Por eso el trabajo posterior es parte del tiempo que cuesta cada llamada, aunque el cliente ya no esté.

Esto permite entender el número más usado de un centro de contacto: el **tiempo medio de atención** (*Average Handle Time*, AHT). Es la suma de la conversación, las esperas dentro de la llamada y el trabajo posterior. En la cola de Fibra Ejemplo, el promedio es de 320 segundos: 240 de conversación, 20 de espera y 60 de trabajo posterior. La llamada de Héctor es exactamente así. En la cola del banco, el AHT promedio es de 240 segundos, y la de Patricia también: 165 de conversación, 15 de espera y 60 de trabajo posterior. El capítulo [Métricas](https://aaramirez.github.io/call-center/11-metricas.html) explica por qué este número se mira tanto y cómo se engaña cuando se mira solo.

Mientras Lucía tipifica, a Héctor lo pasan a una **encuesta posterior a la llamada** (*post-call survey*): dos preguntas grabadas que se responden con el teclado. «Del 1 al 5, ¿cuán satisfecho quedó con la atención?» y «¿Se resolvió el motivo de su llamada? Marque 1 para sí, 2 para no». Héctor marca 4 y 1. A Patricia, en cambio, el banco le manda la encuesta por mensaje de texto al día siguiente: a las once de la noche, después de un robo, nadie quiere quedarse en la línea para calificar.

Ya puedes recorrer la llamada de Héctor entera. Avanza paso a paso y mira qué sistema actúa en cada momento y cuántos segundos suma.

> **Laboratorio interactivo: Sigue la llamada**
>
> Avanza la llamada de Héctor paso a paso con los botones. En cada paso se enciende el sistema que actúa, el reloj avanza y la barra de abajo suma los segundos de ese tramo. Fíjate en qué tramos espera el cliente y en cuáles trabaja el agente.
>
> Se usa en la página: https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-lab-1

## Lo que queda: registros de la llamada, grabación, ticket y métricas

Cuando la llamada termina, quedan huellas en varios sistemas. Ninguna la ve Héctor, pero todas se usan.

**El registro de la llamada.** La central y el ACD guardan una fila por cada llamada, el **CDR** (*Call Detail Record*, registro detallado de llamada): número que llama, número marcado, hora de entrada, hora de respuesta, hora de fin, cola, agente, opción del IVR, tiempo en cola, tiempo de conversación, tiempo en espera, trabajo posterior, tipificación y si fue abandonada o transferida. Junto al CDR, muchos sistemas guardan el detalle de cada cambio de estado de la llamada y del agente. Es la fuente de casi todos los números del centro.

**La grabación.** Un archivo de audio con los datos para encontrarlo: fecha, hora, número, agente, cola, duración. Paula podrá elegirla para su muestra de calidad, y si Héctor reclama dentro de un mes que le dijeron otra cosa, se puede escuchar qué se dijo.

**El ticket y la ficha.** En el CRM de Fibra Ejemplo, la ficha de Héctor tiene un contacto nuevo, con su tipificación y la nota de Lucía, asociado al incidente masivo de la zona. En el de Banco Ejemplo, la ficha de Patricia muestra la tarjeta 4417 bloqueada, el pedido de reposición y el caso para el área de fraudes.

**Las métricas.** Con los registros de todas las llamadas, los reportes calculan cuántas se contestaron antes de 20 segundos, cuánto duraron en promedio, cuántas se abandonaron, cuántas se resolvieron al primer contacto. La pantalla de la pared de Mónica se actualiza cada pocos segundos con esos datos, y el sistema de Sergio guarda el historial para pronosticar el próximo lunes.

*Diagrama: **Lo que queda de una llamada.** En el centro, la llamada de Héctor. De ella salen cuatro flechas a cuatro depósitos. El registro de la llamada (CDR), con sus horas y tiempos, alimenta los reportes y el sistema de turnos. La grabación, con sus datos de búsqueda, alimenta la calidad y los reclamos. El ticket en el CRM, asociado al incidente, alimenta el historial del cliente y el aviso cuando vuelva el servicio. La tipificación alimenta los reportes de motivos. Debajo de cada depósito, quién lo usa: Mónica, Sergio, Paula y el próximo agente que atienda a Héctor.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-4))

Ahora mira las dos llamadas juntas, como estados que se suceden con sus tiempos. Cada estado se puede acortar o eliminar, y cada uno tiene un dueño.

*Diagrama: **Las dos llamadas como estados.** Dos pares de barras sobre un mismo eje de minutos, divididas en tramos de colores en el orden en que ocurren. La barra de arriba de cada par es lo que vive el cliente: red y central, IVR, cola, timbre, conversación, espera dentro de la llamada, conversación otra vez y, en el caso de Héctor, la encuesta. La de abajo es lo que ocupa al agente: empieza cuando suena su puesto y termina con el trabajo posterior, que el cliente no ve. La llamada de Héctor dura unos 5 minutos y 41 segundos del lado del cliente (entra a la cola a las 9:00:40, Lucía contesta a las 9:00:56 y Héctor cuelga a las 9:05:16), y la de Patricia algo menos de 4. A la izquierda, el AHT de cada agente: 320 y 240 segundos.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-5))

Fíjate dónde se va el tiempo en cada una. En la de Héctor, la conversación domina, pero el IVR se lleva más de medio minuto, y vale la pena: si el aviso de falla convence a uno de cada tres clientes de colgar sin pedir agente, ese medio minuto ahorra muchas llamadas completas. En la de Patricia, la identificación en el IVR es un tramo largo, pero hace que Gabriel no tenga que preguntar nada antes de bloquear. Prueba qué pasa si sacas piezas o si falta un agente.

> **Laboratorio interactivo: Línea de tiempo**
>
> Compara la llamada de Héctor del lunes a las nueve con la de Patricia del domingo a la noche. Quita el agente que falta, apaga el reconocimiento del número en el IVR o la ficha en pantalla, y mira cómo cambian los tramos, el tiempo total del cliente y el AHT que paga el centro.
>
> La espera en la cola y los agentes necesarios salen de Erlang C con las llamadas de esa media hora (420 por hora en Fibra Ejemplo, 60 por hora en el banco) y el AHT de la cola, suponiendo que el cambio afecta a todas sus llamadas. El capítulo 5 explica la fórmula.
>
> Se usa en la página: https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-lab-2

> **Un caso real.** Un centro de contacto de la región que atiende a un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) revisó los registros de un mes y encontró que el tramo más largo de las llamadas de soporte no era la conversación, sino los primeros 50 segundos con el agente: preguntar el nombre, el documento, la dirección, buscar al cliente y abrir el sistema de red en otra pantalla. El IVR ya pedía el documento, pero ese dato no llegaba al agente, porque la CTI no estaba integrada con el CRM del operador. Integrarla bajó el AHT en casi un minuto por llamada sin cambiar nada de lo que se conversaba. La lección: antes de pedir que los agentes hablen más rápido, conviene medir cuánto de cada llamada se va en buscar lo que el sistema ya sabía.

> **En la práctica.** Si trabajas en un área que no es el centro de contacto, la próxima vez que llames a una empresa cuenta los estados: cuánto tardó en contestar el menú, cuántas opciones escuchaste, cuánto esperaste, si el agente ya sabía quién eras y cuántas veces te pusieron en espera. Es la misma cuenta que hacen los analistas con los registros. Y si tu área diseña un proceso que termina en «el cliente llama al centro de contacto», pregúntate qué datos necesita el agente para resolver sin repreguntar, y cómo llegan a su pantalla.

La idea con la que cierra este capítulo es la que vas a ver aplicada en todos los demás: **una llamada es una secuencia de estados con tiempos medibles; mejorar la atención es acortar o eliminar estados.**

### Pruébate

- **¿Qué son el ANI y el DNIS, y para qué usa cada uno el centro de contacto?**
  Respuesta: El ANI es el número que llama: sirve para reconocer al cliente. El DNIS es el número marcado: sirve para saber a qué empresa o servicio va la llamada cuando varias llegan por las mismas troncales.
- **¿Qué cuatro cosas pueden pasarle a una llamada que espera en la cola?**
  Respuesta: Que la atienda un agente, que el cliente cuelgue (abandono), que el cliente acepte la devolución de llamada y conserve su lugar en una cola virtual, o que se desborde a otra cola o a otro sitio.
- **¿Qué tres cosas pasan en el instante en que el ACD entrega la llamada al agente?**
  Respuesta: Suena el softphone del agente (a veces con un mensaje susurrado), la CTI abre la ficha del cliente en su pantalla y arranca la grabación.
- **¿En qué se diferencia una transferencia sin aviso de una con aviso?**
  Respuesta: En la transferencia sin aviso la llamada salta al otro agente sin explicación y el cliente suele repetir su caso; en la transferencia con aviso el primer agente explica el caso antes de pasar la llamada.
- **¿De qué se compone el AHT y cuánto vale en la llamada de Héctor?**
  Respuesta: De la conversación, las esperas dentro de la llamada y el trabajo posterior. En la de Héctor: 240 + 20 + 60 = 320 segundos.
- **¿Por qué el trabajo posterior cuenta en el costo de la llamada aunque el cliente ya colgó?**
  Respuesta: Porque mientras el agente tipifica y anota, el ACD no le entrega llamadas nuevas: ese tiempo ocupa al agente igual que la conversación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se gestiona en tu país la base de datos de números gratuitos y quién decide qué operador atiende cada 0800?
   Pista: busca el plan nacional de numeración de tu regulador de telecomunicaciones.
2. ¿Por qué el número que llama (caller ID) se puede falsificar y qué es STIR/SHAKEN?
   Pista: busca «caller ID spoofing STIR SHAKEN».
3. ¿Qué diferencia hay entre las variantes µ-law y A-law del códec G.711 y por qué cada región del mundo usa una?
   Pista: busca «G.711 mu-law A-law regiones».
4. ¿Qué es la escala CSAT y en qué se diferencia de preguntar por la resolución?
   Pista: busca «customer satisfaction score CSAT vs first contact resolution».
5. ¿Cuánto tiempo deben guardarse las grabaciones de llamadas de un banco en tu país?
   Pista: busca la norma del supervisor bancario sobre conservación de registros.

### Para saber más

- [Voz sobre IP: SIP, RTP y la telefonía del operador, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
- [Atención al cliente: canales, tickets y mesa de ayuda, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Capturas de ejemplo de Wireshark, con llamadas SIP y RTP (inglés)](https://wiki.wireshark.org/SampleCaptures) · herramienta
- [Wireshark: el diálogo VoIP Calls (inglés)](https://www.wireshark.org/docs/wsug_html_chunked/ChTelVoipCalls.html) · referencia
- [RFC 3261: SIP, Session Initiation Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc3261) · norma
