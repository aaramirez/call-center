---
titulo: "Qué es un call center y un contact center"
curso: "Cómo funciona un call center"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un call center y un contact center

*Detrás de «su llamada es muy importante para nosotros» hay personas, colas y una cadena de sistemas que decide quién te atiende y qué ve en su pantalla. Este capítulo dibuja el mapa completo y presenta a Contacto Uno, el centro de contacto que recorre todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html.

Es lunes, son las nueve de la mañana y en el piso de **Contacto Uno** suenan las llamadas sin parar. En una pared, una pantalla grande muestra dos filas de números. La primera dice «Fibra Ejemplo: 38 llamadas en curso, 6 esperando, la más antigua hace 12 segundos». La segunda dice «Banco Ejemplo: 9 en curso, ninguna esperando». Mónica, la supervisora de la cola de Fibra Ejemplo, mira la primera fila con atención: hace veinte minutos una cuadrilla de una obra municipal cortó un cable en el barrio Las Acacias y los teléfonos empezaron a sonar más que de costumbre.

Contacto Uno es un **centro de contacto** (*contact center*) inventado para este curso: una empresa de la región, con unos 180 puestos de trabajo, que atiende por teléfono y por escrito a los clientes de otras dos empresas. Una es **Fibra Ejemplo**, el operador de fibra hasta el hogar (**FTTH**, *Fiber To The Home*) que aparece en todos los cursos de telecomunicaciones de esta biblioteca. La otra es **Banco Ejemplo**, un banco mediano de la región. Cada una tiene su línea gratuita y su equipo de agentes, y comparten edificio, sistemas y técnicos.

Este capítulo dibuja el mapa de ese lugar: qué es un centro de contacto, para qué existe, qué tipos de trabajo hace, por qué una empresa lo tiene propio o lo contrata afuera, quién trabaja en él y qué sistemas lo sostienen. Al final conocerás a las dos personas cuyas llamadas seguiremos durante todo el curso.

## La analogía de la recepción de un hotel muy grande que atiende a toda hora

> **Imagínalo así.** Piensa en la recepción de un hotel enorme que nunca cierra. Los huéspedes llegan por varias puertas: la principal, la del estacionamiento, el teléfono de la habitación. En el mostrador, un conserje pregunta «¿en qué lo puedo ayudar?» y, según la respuesta, resuelve él mismo (la clave del Wi-Fi), lo manda a una fila (check-in) o llama a un especialista (el gerente, mantenimiento). Detrás del mostrador hay un tablero con las llaves, un sistema con la reserva de cada huésped y un jefe de turno que mira cuánta gente espera y decide si abre otra ventanilla. Por la mañana, alguien calculó cuántos recepcionistas poner en cada turno, porque sabe que a las doce salen todos y a las tres llegan los nuevos.

Un centro de contacto es esa recepción, pero para miles de clientes que no están en el edificio. Las puertas son el teléfono, el chat, el correo y las aplicaciones de mensajería. El conserje que pregunta primero es un menú automático. Las filas son colas de llamadas. El tablero de llaves es la ficha del cliente en la pantalla del agente. El jefe de turno es la supervisora que mira la pantalla de la pared. Y el que calculó los turnos es un analista con una fórmula que veremos más adelante.

La analogía también muestra lo que no se ve. El huésped solo ve al recepcionista, pero el recepcionista depende de que el sistema de reservas funcione, de que alguien haya puesto la cantidad justa de gente en el turno y de que los teléfonos internos conecten. En un centro de contacto pasa lo mismo: el cliente oye a una persona, y detrás de esa voz trabaja una cadena de sistemas.

*Diagrama: **El mapa de Contacto Uno.** Cuatro franjas, de izquierda a derecha. Primero, los clientes con su teléfono o su chat. Luego, la red pública de los operadores, por donde llegan las llamadas a los números gratuitos. En el centro, Contacto Uno: la puerta de seguridad de la voz (**SBC**, *Session Border Controller*, controlador de borde de sesión), la central telefónica, el menú automático (**IVR**, *Interactive Voice Response*, respuesta de voz interactiva), el distribuidor de llamadas (**ACD**, *Automatic Call Distribution*, distribución automática de llamadas) y los agentes, con la grabación, la planificación de turnos (**WFM**, *Workforce Management*, gestión de la fuerza de trabajo) y los reportes alrededor. A la derecha, los sistemas de cada empresa cliente: la ficha y el estado del servicio de Fibra Ejemplo (con el de la **ONT**, *Optical Network Terminal*, terminal óptico de red, el equipo de fibra que está dentro de la casa), y la ficha y las tarjetas de Banco Ejemplo, a los que se llega por la integración de telefonía y computadora (**CTI**, *Computer Telephony Integration*). Cada capítulo del curso enciende una de estas cajas.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-1))

## Call center y contact center: de la voz a todos los canales

Las dos expresiones se usan casi como sinónimos, pero cuentan una historia.

Un **call center** (centro de llamadas) es un lugar organizado para atender o hacer llamadas telefónicas en volumen. Nació en los años sesenta y setenta, cuando las aerolíneas, los bancos y las compañías telefónicas descubrieron que era más barato concentrar a muchas personas con teléfono en una sala que tener a cada empleado contestando desde su escritorio. Al principio era literalmente un cuarto lleno de teléfonos con una persona que repartía las llamadas a mano. Con los años llegaron los menús automáticos, el reparto automático de llamadas y las pantallas con los datos del cliente.

Un **contact center** (centro de contacto) es el mismo lugar cuando ya no atiende solo la voz. Hoy un cliente puede escribir por el **chat** de la página web, por **WhatsApp**, por correo o por las redes sociales, y espera que le contesten con la misma calidad que por teléfono. Cada una de esas puertas se llama **canal** (*channel*). El centro de contacto los recibe todos, los reparte entre las mismas personas y guarda la historia en un mismo lugar.

|  | Call center | Contact center |
|---|---|---|
| Canales | Voz | Voz, chat, correo, mensajería, redes sociales, video |
| Cómo llega el trabajo | Llamadas que suenan | Llamadas y conversaciones escritas que esperan en una bandeja |
| Cuántas a la vez | Una llamada por agente | Una llamada, o varios chats por agente |
| Historia del cliente | La llamada y sus notas | Todas las conversaciones, en todos los canales |

La diferencia no es solo de nombre. Un chat no suena: espera. Un agente puede atender dos o tres chats a la vez pero solo una llamada. Un correo puede contestarse en una hora sin que nadie se enoje, y una llamada no puede esperar cinco minutos. Por eso un contact center necesita reglas distintas para cada canal y, a la vez, una sola historia del cliente. Cuando todos los canales comparten esa historia y el cliente puede pasar de uno a otro sin empezar de nuevo, se habla de **omnicanalidad** (*omnichannel*); el capítulo [Omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html) la trata a fondo.

En este curso se usa «centro de contacto» para el lugar y «call center» cuando la conversación es por teléfono. La voz sigue siendo el centro del curso, por dos razones: es el canal más caro (una persona dedicada a una sola conversación) y es al que el cliente recurre cuando el problema es urgente o cuando los otros canales fallaron. Nadie escribe un correo para bloquear una tarjeta robada a las once de la noche.

*Diagrama: **Del cuarto de teléfonos al centro de contacto.** Una línea de tiempo con cuatro etapas. En la primera, una operadora reparte llamadas a mano entre escritorios con teléfono. En la segunda llegan la central, el menú automático y el reparto automático: el call center clásico. En la tercera, la pantalla del agente se llena sola con la ficha del cliente y aparecen el correo y el chat. En la cuarta, todos los canales entran a una misma bandeja y la plataforma se alquila en la nube. Debajo de cada etapa, el canal que se suma.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-2))

## Entrante y saliente: atención, soporte, ventas, cobranza y retención

La primera pregunta para entender un centro de contacto es quién llama a quién.

En el **servicio entrante** (*inbound*), el cliente llama o escribe. Es lo que hace Contacto Uno casi todo el día: alguien se quedó sin Internet, quiere saber cuánto debe, perdió una tarjeta o no entiende un cobro. El centro de contacto no decide cuándo llega el trabajo; solo puede prepararse para que haya gente cuando llegue. Por eso los números del servicio entrante giran alrededor de la espera: cuánto tardamos en contestar y cuántos clientes se cansan y cuelgan.

En el **servicio saliente** (*outbound*), el centro de contacto llama al cliente. Aquí el trabajo sí se puede programar: se arma una lista, se elige la hora y un sistema marca los números. El problema se invierte: ya no es la espera del cliente, sino el tiempo del agente que espera a que alguien conteste y la molestia del cliente que recibe una llamada que no pidió. El capítulo [Marcadores salientes](https://aaramirez.github.io/call-center/09-marcadores-salientes.html) cuenta cómo se equilibra eso y qué límites ponen los reguladores.

Dentro de cada sentido hay tipos de trabajo distintos, con objetivos distintos:

- **Atención al cliente** (*customer service*): consultas de facturas, planes, horarios, cambios de datos. Entrante. Se mide por la rapidez y por resolver a la primera.
- **Soporte técnico** (*technical support*): «no tengo Internet», «la tarjeta no pasa en el cajero». Entrante. Necesita consultar sistemas técnicos y a veces escalar a otra área.
- **Ventas** (*sales*): puede ser entrante (el cliente llama para contratar) o saliente (se le ofrece un plan mejor). Se mide por contratos cerrados.
- **Cobranza** (*collections*): saliente casi siempre. Recordar una deuda, acordar un pago. Tiene reglas estrictas de horario y de trato.
- **Retención** (*retention*): entrante cuando el cliente pide la baja y lo pasan a un equipo especial que intenta convencerlo; saliente cuando el sistema detecta que un cliente probablemente se va a ir y se le llama antes.
- **Avisos y encuestas**: salientes y muchas veces automáticos. «Su técnico llega mañana entre las 8 y las 12», «califique la atención que recibió».

*Diagrama: **Quién llama a quién.** A la izquierda, el servicio entrante: las flechas van del cliente al centro de contacto, y la pregunta clave es cuánto espera el cliente. A la derecha, el servicio saliente: las flechas van del centro al cliente, y la pregunta clave es cuánto espera el agente y cuánto molesta la llamada. En cada lado, cinco tipos de trabajo con una frase de ejemplo, entre ellas las dos llamadas del curso. Ventas y retención aparecen en los dos lados.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-3))

Contacto Uno hace los dos. Para Fibra Ejemplo atiende soporte y atención las 24 horas y, de lunes a sábado, hace llamadas salientes de cobranza temprana y de confirmación de visitas técnicas. Para Banco Ejemplo atiende tarjetas y cuentas todos los días a toda hora, y hace campañas salientes de venta de seguros y de aviso de movimientos sospechosos.

## Propio o tercerizado: el centro de contacto como servicio (BPO)

Una empresa puede tener su propio centro de contacto, con empleados propios, en un edificio propio y con sistemas propios. O puede contratar a otra empresa que lo haga por ella. A esto último se le llama **tercerización** (*outsourcing*) y, cuando lo que se contrata es un proceso de negocio completo, **BPO** (*Business Process Outsourcing*, tercerización de procesos de negocio). Contacto Uno es un BPO: Fibra Ejemplo y Banco Ejemplo le pagan para que atienda a sus clientes en su nombre.

Para el cliente que llama no debería notarse. Héctor marca el número de Fibra Ejemplo y lo atienden diciendo «Fibra Ejemplo, buenos días, habla Lucía». No sabe ni le importa que Lucía trabaje en otra empresa.

¿Por qué una empresa tercerizaría algo tan importante como hablar con sus clientes? Las razones típicas son estas:

- **Especialización.** Un BPO vive de esto: sabe reclutar, formar, planificar turnos y medir. Una empresa de telecomunicaciones o un banco tienen otro negocio principal.
- **Escala.** Un BPO que atiende a varias empresas reparte el costo de la plataforma, el edificio, los técnicos y los analistas entre todas.
- **Flexibilidad.** Si mañana hay una campaña o una falla masiva, el BPO puede mover agentes entre clientes o contratar temporales más rápido.
- **Costo variable.** Se paga por lo que se usa, y no hay que sostener una estructura fija en los meses tranquilos.

Y las razones para tenerlo propio:

- **Control** de la calidad, del trato y de la marca, sin intermediarios.
- **Conocimiento del negocio**: un agente propio conoce mejor los productos, los sistemas y la cultura de la empresa.
- **Datos sensibles**: un banco puede preferir que los datos de sus clientes no salgan de su edificio, aunque la ley permite tercerizar con contratos y controles.
- **Volumen grande y estable**: si hay trabajo suficiente todo el año, la estructura propia puede salir más barata.

Muchas empresas hacen las dos cosas: un centro propio para lo complejo o lo sensible y un BPO para el volumen, los picos o los horarios de noche.

### Cómo se cobra un BPO

Los contratos usan alguno de estos modelos, o una mezcla:

- **Por hora de agente** (*per agent hour*): se paga cada hora en que un agente está conectado para ese cliente. Al BPO le conviene tener gente de más; al cliente, de menos.
- **Por minuto atendido** (*per handled minute*): se paga cada minuto de conversación y de trabajo posterior. El riesgo de los minutos muertos queda del lado del BPO.
- **Por contacto o por transacción**: un precio por llamada atendida o por caso cerrado.
- **Por resultado**: un porcentaje de las ventas o de lo cobrado. Típico en ventas y cobranza.

Casi siempre el contrato agrega un **acuerdo de nivel de servicio** (*Service Level Agreement*, SLA), con metas como «contestar el 80 % de las llamadas en menos de 20 segundos», y multas o premios según se cumplan. Ese «80 en 20» aparecerá en casi todos los capítulos.

> **Laboratorio interactivo: ¿Propio o tercerizado?**
>
> Mueve las llamadas que recibe la empresa cada mes, lo que le cuesta un agente propio y lo que cobra el tercero por minuto atendido. Mira cuántos agentes necesitaría un centro propio (con margen para la hora pico y para cubrir todos los turnos), cuánto costaría cada opción y en qué volumen se cruzan las dos líneas. Las cifras son de ejemplo y no corresponden a ningún contrato real.
>
> Supuestos de ejemplo: cada llamada ocupa 320 segundos del agente (conversación, espera y trabajo posterior); un agente propio atiende 120 horas al mes de las 160 que se le pagan; como el centro se dimensiona para la hora pico y debe cubrir todos los turnos, el número de agentes se calcula con la carga media más un 30 % de margen; hay un supervisor cada 15 agentes, que cuesta 1,5 veces un agente; la plataforma, el edificio y la tecnología propios cuestan $15.000 fijos más $150 por puesto. El tercero cobra los mismos 320 segundos por llamada.
>
> Se usa en la página: https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-lab-2

## Las personas: agente, supervisor, analista de fuerza de trabajo, calidad y formación

Un centro de contacto es, ante todo, un lugar de personas. La tecnología existe para que trabajen mejor. En Contacto Uno, alrededor de cada cola hay un equipo con papeles bien definidos.

**El agente** (*agent*) es quien conversa con el cliente. En el oficio también se le dice asesor, ejecutivo o representante. Atiende llamadas o conversaciones escritas, consulta los sistemas, resuelve o escala y registra lo que pasó. **Lucía** es agente de la cola de Fibra Ejemplo: atiende fallas, facturas y cambios de plan, y conoce bien la pantalla donde aparece el estado del equipo de cada casa. **Gabriel** es agente de la cola de Banco Ejemplo y trabaja en el turno de noche: bloqueos de tarjetas, consultas de movimientos y reclamos.

**El supervisor** (*supervisor* o *team leader*) tiene a cargo un grupo de agentes, normalmente entre doce y veinte. Escucha llamadas, ayuda en los casos difíciles, autoriza excepciones y vigila en tiempo real que la cola no se desborde. **Mónica** supervisa la cola de Fibra Ejemplo en el turno de la mañana: es la que mira la pantalla de la pared y decide, por ejemplo, pedir que dos agentes de otra cola pasen a la suya.

**El analista de fuerza de trabajo** (*workforce management analyst*, WFM) responde la pregunta más cara del centro: cuántas personas tienen que estar conectadas cada media hora. Pronostica cuántas llamadas van a llegar, calcula cuántos agentes hacen falta, arma los turnos y, durante el día, ajusta cuando la realidad no sigue el plan. **Sergio** hace ese trabajo para las dos colas. El capítulo [Gestión de la fuerza de trabajo](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html) es el suyo.

**El analista de calidad** (*quality analyst*) escucha una muestra de las llamadas grabadas, las califica con una pauta y le devuelve a cada agente qué hizo bien y qué puede mejorar. **Paula** es la analista de calidad de Contacto Uno. El capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) muestra su trabajo.

**El formador** (*trainer*) prepara a los agentes nuevos y actualiza a los demás cuando cambia un producto, un proceso o un sistema. En un centro con mucha rotación, la formación nunca para.

Alrededor de ellos hay otros papeles: el **gerente de cuenta** (*account manager*), que es el puente con cada empresa cliente y responde por el SLA; el equipo de **reportes**, que arma los tableros; y el equipo de **tecnología**, que mantiene la central, las troncales, la grabación y las integraciones. **Julián** es el jefe de tecnología de Contacto Uno: cuando la voz se corta o la pantalla del agente no carga, lo llaman a él.

*Diagrama: **Quién es quién en Contacto Uno.** Arriba, el gerente de cuenta de cada empresa cliente. Debajo, dos colas, una por empresa, cada una con su supervisor y sus agentes: Mónica con Lucía y el resto del equipo de Fibra Ejemplo, y el supervisor de noche con Gabriel en la cola de Banco Ejemplo. A los costados, los equipos que sirven a las dos colas: fuerza de trabajo (Sergio), calidad (Paula), formación y tecnología (Julián). Las flechas dicen qué entrega cada equipo a las colas: turnos, notas de calidad, agentes formados y sistemas funcionando.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-4))

Una idea que conviene llevarse desde ya: el agente es la parte más costosa del centro. En la mayoría de los centros de contacto, los sueldos y cargas de los agentes son la mayor parte del costo total, muy por encima de la tecnología. Por eso casi todos los sistemas del curso tienen un fin parecido: que cada minuto del agente sirva para resolver algo, y que no se pierda buscando datos, esperando llamadas o repitiendo preguntas.

## El mapa de sistemas: central, IVR, ACD, CTI, CRM, grabación, WFM y reportes

Ahora las piezas. Cada una tiene su capítulo; aquí basta con saber qué hace y con quién habla. El orden sigue el camino de una llamada entrante.

**Las troncales** (*trunks*) son las líneas por las que entran y salen las llamadas desde la red pública. Antes eran circuitos físicos; hoy casi siempre son **troncales SIP** (*SIP trunks*, por el protocolo **SIP**, *Session Initiation Protocol*, protocolo de inicio de sesión), llamadas que viajan como datos por una conexión a Internet o por un enlace privado con el operador.

**El SBC** es la puerta de seguridad de la voz: está en el borde, entre la red del operador y la red del centro de contacto, y deja pasar solo las llamadas legítimas.

**La central telefónica** o **PBX** (*Private Branch Exchange*, central privada) recibe cada llamada y decide a dónde va según el número marcado. Tiene las extensiones de los agentes y las reglas de marcación. El capítulo [Central y troncales SIP](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) abre estas tres piezas.

**El IVR** es el menú que contesta primero: «para soporte técnico, marque 1». Identifica al cliente, resuelve lo simple y averigua qué necesita lo demás. Capítulo [IVR](https://aaramirez.github.io/call-center/04-ivr.html).

**El ACD** pone las llamadas en colas y elige qué agente atiende cada una, según quién está libre, quién sabe de qué y quién lleva más tiempo esperando. Capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html).

**La CTI** conecta el teléfono con la computadora del agente: cuando suena la llamada, le dice al sistema quién llama, y el sistema abre la ficha del cliente en la pantalla. **El CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) es donde vive esa ficha: datos, productos, historial de contactos y casos abiertos. En un BPO, el CRM suele ser de la empresa cliente, y Contacto Uno se conecta a él. Capítulo [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html).

**La grabación** (*call recording*) guarda la voz y a veces la pantalla de cada llamada, para la calidad, los reclamos y las obligaciones legales. Capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html).

**El WFM** es el sistema del analista: guarda el historial de llamadas, pronostica, calcula agentes, arma turnos y mide si cada agente está conectado cuando debe. Capítulo [Gestión de la fuerza de trabajo](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html).

**El marcador** (*dialer*) hace las llamadas salientes de las campañas. Capítulo [Marcadores salientes](https://aaramirez.github.io/call-center/09-marcadores-salientes.html).

**Los reportes y tableros** (*reporting* y *dashboards*) juntan los datos de todas las piezas: cuántas llamadas, cuánto esperaron, cuánto duraron, cuántas se resolvieron. La pantalla de la pared de Mónica es un tablero en tiempo real. Capítulo [Métricas](https://aaramirez.github.io/call-center/11-metricas.html).

Todas esas piezas pueden estar en una sala de servidores del propio centro o alquilarse como una plataforma en la nube. Los productos del mercado las agrupan de formas distintas: hay centrales de código abierto como Asterisk o FreeSWITCH a las que se les suman piezas, y plataformas que traen casi todo junto, como Genesys Cloud, Amazon Connect, Twilio Flex o NICE CXone. Aparecen en el curso solo como ejemplos públicos del mercado. El capítulo [El contact center en la nube](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html) compara las opciones.

Pasa el cursor por cada pieza (o tócala en el celular) y fíjate en las flechas: cada sistema recibe un dato de otro y le entrega algo a un tercero.

> **Laboratorio interactivo: Mapa de sistemas**
>
> Elige una pieza del centro de contacto, con el cursor, con un toque o con los botones. Mira qué hace, qué dato recibe, a quién se lo entrega y qué hace en la llamada de Héctor. Las líneas que se encienden son sus conexiones.
>
> Las conexiones están simplificadas: en un centro real hay más integraciones, pero el camino principal es este.
>
> Se usa en la página: https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-lab-1

### Práctica (en el navegador): Las puertas de tu operador y de tu banco

Vas a hacer el inventario de los canales de atención que publican dos empresas reales: tu operador de telecomunicaciones (o cualquier operador de tu país) y tu banco (o cualquier banco). Solo necesitas el navegador y sus páginas públicas de contacto. No llames ni escribas a nadie: solo mira.

1. Busca en el sitio de cada empresa la página «Contacto», «Atención al cliente» o «Ayuda».
2. Anota en una tabla cada canal que ofrece: teléfono (fíjate si es un número gratuito, un número corto o uno común), WhatsApp, chat web, correo, redes sociales, aplicación, oficinas.
3. Para cada canal, anota el horario y para qué temas dice que sirve. Fíjate si alguno es solo para emergencias, como el bloqueo de tarjetas.
4. Busca si hay líneas distintas para ventas, soporte, cobranza o clientes empresa.

**Qué observar:** casi seguro el banco tiene una línea que atiende a toda hora para bloqueos y fraudes, y el operador una línea de soporte técnico separada de la de ventas. Cada línea distinta suele ser una cola distinta en el ACD, a veces con agentes distintos o en otro centro de contacto. Si una empresa ofrece cinco canales pero solo el teléfono atiende de noche, ya sabes por dónde entra lo urgente. Lo que encuentres depende del país y de la empresa.

## Por qué sirve igual para un operador y para un banco, y qué cambia

Las piezas son las mismas. Un banco y un operador usan la misma central, el mismo tipo de IVR, el mismo ACD, la misma grabación y el mismo cálculo de agentes. Lo que cambia es lo que viaja por esas piezas.

**En el operador**, la llamada típica es técnica y llega en oleadas. Cuando se corta un cable, cientos de clientes de una misma zona llaman en pocos minutos. Lo que más ayuda es que el centro de contacto sepa de la falla antes de que el cliente la cuente, y que el agente vea en su pantalla el estado del equipo de la casa: si la red ve la ONT, si tiene luz, cuándo se cayó. Las preguntas de identidad son simples, porque el riesgo de que alguien se haga pasar por el cliente para saber si tiene Internet es bajo.

**En el banco**, la llamada típica toca dinero y la identidad lo es todo. Antes de bloquear una tarjeta o dar un saldo, el banco tiene que estar seguro de que habla con su cliente: número registrado, documento, clave, a veces la voz. Las grabaciones contienen datos financieros y hay reglas estrictas sobre cómo se guardan, y si se cobra por teléfono, la norma de la industria de tarjetas, **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago), obliga a proteger el número de la tarjeta. El banco atiende de noche no por comodidad, sino porque un robo no espera al lunes.

*Diagrama: **Mismas piezas, otra carga.** Una tabla con dos columnas, Fibra Ejemplo y Banco Ejemplo, y una fila por tema: horario, de dónde vienen los picos, cuánto pesa la identificación, qué sistema del negocio consulta el agente, qué datos sensibles hay en la grabación y qué norma pesa más. En el medio, la columna de las piezas compartidas: central, IVR, ACD, CTI, grabación y WFM son las mismas para las dos colas.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-5))

Para ver esas diferencias en acción, el curso sigue dos llamadas.

**La llamada del operador.** Héctor Salinas vive en la casa 118 de Las Acacias, en la manzana 8, y es cliente de Fibra Ejemplo. El lunes a las 8:40 una cuadrilla de una obra municipal corta un cable de distribución y deja sin servicio a las manzanas 7 y 8. A las 9:00, Héctor llama al **0800-555-0100**. El menú automático lo reconoce por su número, consulta el estado del servicio y le avisa que hay una falla en su zona. Él igual pide hablar con alguien, y lo atiende Lucía, con su ficha en pantalla y el estado de su ONT.

**La llamada del banco.** Patricia Rojas es clienta de Banco Ejemplo. Un domingo a las 22:40, al salir de un restaurante, le roban la cartera. Llama al **0800-555-0200** para bloquear su tarjeta de crédito terminada en **4417**. El menú la identifica por su número y su documento y le ofrece el bloqueo automático, pero ella prefiere hablar con una persona: la atiende Gabriel.

Las dos llamadas pasan por las mismas piezas. Una entra un lunes por la mañana, a la hora de más trabajo de la semana, en medio de una falla: a esa hora, la cola de Fibra Ejemplo recibe unas 420 llamadas por hora y Sergio programó 43 agentes conectados para contestar el 80 % en 20 segundos. La otra entra un domingo por la noche, cuando la cola del banco recibe unas 60 llamadas por hora y bastan 7 agentes. El capítulo siguiente sigue las dos de punta a punta, y el capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html) explica de dónde salen esos 43 y esos 7.

> **Un caso real.** Un operador FTTH de la región tercerizó su soporte técnico en un BPO y, durante el primer año, midió el contrato solo por el nivel de servicio: contestar el 80 % de las llamadas en 20 segundos. El BPO cumplía todos los meses, pero las llamadas repetidas crecían, porque los agentes no tenían acceso al estado de los equipos de los clientes y terminaban agendando visitas que no hacían falta. La solución no fue cambiar de BPO, sino darle a su escritorio una consulta de solo lectura al sistema de red y agregar al contrato una meta de resolución en el primer contacto. La lección: el BPO hace lo que el contrato mide y lo que sus sistemas le dejan ver.

> **En la práctica.** Si trabajas en un operador o en un banco, probablemente nunca entres al piso del centro de contacto, pero tus decisiones llegan hasta él. Un cambio de precio, una campaña de marketing, una migración de sistemas o un mantenimiento de red se convierten en llamadas. La pregunta útil antes de cada uno es: ¿quién avisa al centro de contacto, con cuánta anticipación y con qué guion? Un aviso a tiempo a Sergio y a Mónica vale más que diez agentes extra improvisados.

La idea con la que cierra este capítulo es la que ordena todo el curso: **un centro de contacto es una cadena de sistemas alrededor de personas; cada sistema existe para que el agente correcto atienda con la información correcta.**

### Pruébate

- **¿Qué diferencia a un call center de un contact center?**
  Respuesta: El call center atiende y hace llamadas de voz; el contact center suma los canales escritos (chat, correo, mensajería, redes sociales) y guarda la historia del cliente de todos los canales en un mismo lugar.
- **¿Qué cambia entre el servicio entrante y el saliente en lo que se mide?**
  Respuesta: En el entrante el cliente decide cuándo llega el trabajo y se mide la espera del cliente; en el saliente el centro decide cuándo llama y se mide la espera del agente y la molestia del cliente.
- **¿Qué es un BPO y por qué una empresa lo contrataría?**
  Respuesta: Una empresa que hace un proceso de negocio completo por otra, como atender a sus clientes. Se contrata por especialización, escala, flexibilidad ante picos y costo variable.
- **Nombra tres modelos de cobro de un BPO.**
  Respuesta: Por hora de agente conectado, por minuto atendido, por contacto o transacción y por resultado.
- **¿Qué hace el ACD y en qué se diferencia del IVR?**
  Respuesta: El IVR contesta primero, identifica y pregunta qué necesita el cliente; el ACD pone la llamada en una cola y elige qué agente la atiende.
- **¿Por qué la identificación pesa más en el banco que en el operador?**
  Respuesta: Porque en el banco la llamada toca dinero y datos financieros: un estafador que se haga pasar por el cliente puede causar un daño grande, y las normas exigen comprobar la identidad antes de actuar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué problema técnico resolvió SABRE en los años sesenta para las reservas de las aerolíneas?
   Pista: busca «SABRE airline reservation system history».
2. ¿Qué países de la región se han vuelto exportadores de servicios de centro de contacto y qué los hace atractivos para empresas de otros países?
   Pista: busca «nearshore contact center América Latina».
3. ¿Qué es la rotación de personal (*attrition*) en un centro de contacto y cuánto suele ser en el sector?
   Pista: busca «contact center agent attrition rate benchmark».
4. ¿Qué normas de calidad específicas para centros de contacto existen, como COPC o la ISO 18295?
   Pista: busca «ISO 18295 customer contact centres».
5. ¿Qué obliga la ley de protección al consumidor de tu país sobre los canales y horarios de atención de bancos y operadores?
   Pista: busca el reglamento de atención al usuario del regulador de telecomunicaciones o de bancos de tu país.

### Para saber más

- [Atención al cliente: canales, tickets y mesa de ayuda, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Centro de llamadas (Wikipedia)](https://es.wikipedia.org/wiki/Centro_de_llamadas) · lectura
- [Qué es Amazon Connect, un ejemplo de plataforma de centro de contacto en la nube (inglés)](https://docs.aws.amazon.com/connect/latest/adminguide/what-is-amazon-connect.html) · referencia
- [Documentación de Asterisk, una central de código abierto (inglés)](https://docs.asterisk.org/) · referencia
- [Cómo funciona un banco: temario](https://aaramirez.github.io/banca/temario.html) · lectura
