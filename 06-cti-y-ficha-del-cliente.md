---
titulo: "CTI y la ficha del cliente: la pantalla que se llena sola"
curso: "Cómo funciona un call center"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# CTI y la ficha del cliente: la pantalla que se llena sola

*Cuando el teléfono del agente suena, su pantalla ya sabe quién llama, por qué y qué le pasa a su servicio. Esa magia tiene nombre: integración de telefonía y computación. Este capítulo muestra cómo viaja el contexto con la llamada y qué pasa cuando no viaja.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html.

Domingo, 22:40. Patricia Rojas sale de un restaurante y descubre que le robaron la cartera. Con el celular que le quedó en el bolsillo llama al 0800-555-0200 de Banco Ejemplo. El **IVR** (*Interactive Voice Response*, respuesta de voz interactiva: el menú automático) la reconoce por su número, le pide su documento, lo valida y le ofrece bloquear la tarjeta sola, con el teclado. Ella, nerviosa, marca «hablar con un agente». Unos segundos después contesta Gabriel: «Señora Rojas, habla Gabriel. Vamos a bloquear su tarjeta terminada en 4417 ahora mismo».

Patricia no dijo su nombre, ni su documento, ni qué tarjeta quería bloquear. Gabriel ya lo sabía todo antes de decir una palabra. Entre la llamada que sonó en su diadema y la pantalla que se llenó con los datos de Patricia hay una pieza que casi nadie ve: la que une el teléfono con la computadora. Este capítulo la abre.

## La integración de telefonía y computación (CTI): que el sistema sepa quién llama

**Imagínalo así.** En la recepción de un hotel antiguo, el teléfono de la recepción tenía una lucecita por habitación. Cuando sonaba, el recepcionista miraba qué luz estaba encendida, buscaba en el libro de huéspedes quién estaba en la 214 y contestaba: «Buenas noches, señor Pérez». En un hotel moderno, el teléfono y la computadora de la recepción están conectados: cuando llaman desde la 214, la pantalla muestra sola el nombre del huésped, su fecha de salida y si pidió que lo despierten.

> **Imagínalo así.** El libro de huéspedes es el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente: la base de datos del cliente). La lucecita de la habitación es el número que llama. Y el cable invisible que hace que la computadora se entere de lo que pasa en el teléfono, y que el teléfono obedezca lo que se hace en la computadora, es la CTI. Sin ese cable, el recepcionista tiene que preguntar «¿de qué habitación me llama?» y buscar en el libro. Con el cable, empieza la conversación sabiendo con quién habla.

La **CTI** (*Computer Telephony Integration*, integración de telefonía y computación) es el conjunto de programas que conecta la plataforma de voz (la central del [capítulo 3](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) y el **ACD**, del [capítulo 5](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html): *Automatic Call Distributor*, el distribuidor automático de llamadas) con las aplicaciones que el agente usa en su computadora. Hace dos cosas, una en cada sentido:

- **Eventos** (*events*), de la voz hacia la computadora: «está sonando una llamada para el puesto 112», «el agente contestó», «el cliente quedó en espera», «la llamada se transfirió», «colgaron». Cada evento lleva datos: quién llama, a qué número llamó y lo que averiguó el IVR.
- **Comandos** (*commands*), de la computadora hacia la voz: contestar, poner en espera, transferir, conferenciar o colgar desde un botón de la pantalla, sin tocar un teléfono físico.

Los datos que viajan con cada llamada tienen nombres propios que vale la pena reconocer:

- **ANI** (*Automatic Number Identification*, identificación automática del número): el número desde el que llama el cliente. Es parecido al identificador de llamadas de un celular, pero viene de la red telefónica. En una llamada **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, el que abre y cierra las llamadas por Internet) viaja en las cabeceras del mensaje inicial (el protocolo SIP está explicado en [Cómo funciona un telco, cap. 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html)).
- **DNIS** (*Dialed Number Identification Service*, servicio de identificación del número marcado): el número al que llamó. Con él, la plataforma sabe si la llamada es para Fibra Ejemplo (0800-555-0100) o para Banco Ejemplo (0800-555-0200), aunque las dos lleguen por la misma troncal.
- **Datos adjuntos** (*attached data* o *call-attached data*): todo lo que el IVR y el ACD le pegaron a la llamada en el camino. El número de cliente encontrado, si la identidad quedó validada, la opción elegida en el menú, la falla masiva de la zona, la prioridad. En las redes SIP, una forma estándar de llevar estos datos de un equipo a otro es la cabecera *User-to-User* (**RFC** (*Request for Comments*, solicitud de comentarios: los documentos que publican las normas de Internet) 7433); dentro de una misma plataforma suelen viajar como variables de la llamada.

En las centrales de los años noventa, la CTI se hacía con normas como **CSTA** (*Computer Supported Telecommunications Applications*, aplicaciones de telecomunicaciones asistidas por computadora, la norma ECMA-269) o con interfaces del sistema operativo como **TAPI** (*Telephony Application Programming Interface*, interfaz de programación de telefonía) de Windows. Hoy casi todas las plataformas ofrecen lo mismo con tecnologías de la web: los eventos llegan al navegador del agente por un canal **WebSocket** (una conexión que queda abierta para que el servidor avise apenas pasa algo) y los comandos se mandan con **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) de tipo **REST** (*Representational State Transfer*, transferencia de estado representacional: un estilo de API que usa las mismas direcciones y mensajes de la web), las mismas que usan las aplicaciones de un celular. Amazon Connect, por ejemplo, publica una biblioteca abierta para que el CRM reciba esos eventos; Genesys, Twilio y Asterisk tienen las suyas.

*Diagrama: **Las piezas de la CTI.** A la izquierda, la plataforma de voz: la troncal por donde entra la llamada con su ANI y su DNIS, el IVR y el ACD. En el medio, el servidor CTI, que traduce lo que pasa en la voz a eventos y lo que hace el agente a comandos. A la derecha, el puesto del agente: el teléfono por software y el CRM en la misma pantalla. Las flechas rosadas que van hacia la derecha son eventos («suena», «contestó», «colgó»), con los datos adjuntos; las violetas que vuelven son comandos («contestar», «transferir»). Abajo, la base de clientes que el CRM consulta con el ANI o el número de cliente.* ([ver el diagrama](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-diagrama-1))

## La ficha emergente: los datos del cliente antes de decir «hola»

La **ficha emergente** (*screen pop*) es la ventana con los datos del cliente que se abre sola en la pantalla del agente cuando le suena la llamada. Es la parte más visible de la CTI y la que más tiempo ahorra.

Así se arma la ficha de Patricia, paso a paso:

1. **La llamada entra** por la troncal con su ANI (el celular de Patricia) y su DNIS (0800-555-0200).
2. **El IVR busca al cliente.** Con el ANI consulta la base del banco y encuentra a una clienta con ese celular registrado. Le pide el documento por teclado y lo compara. Como coinciden, adjunta a la llamada: número de cliente, «identidad validada por IVR: número y documento», motivo «bloqueo por robo o pérdida».
3. **El ACD elige agente** (capítulo 5): la llamada va a la cola del banco con prioridad alta, porque un bloqueo por robo no puede esperar, y Gabriel es el agente disponible.
4. **El servidor CTI avisa** al escritorio de Gabriel: «suena una llamada», con todos los datos adjuntos.
5. **El escritorio consulta el CRM** con el número de cliente y trae la ficha: nombre, productos, tarjetas, últimos contactos.
6. **La ficha aparece** en la pantalla de Gabriel, al mismo tiempo que suena el tono en su diadema. Gabriel contesta ya sabiendo con quién habla y por qué.

Todo eso ocurre en menos de un segundo. Si tarda más, la ficha llega cuando el agente ya está preguntando «¿con quién hablo?», y el ahorro se pierde. Por eso la consulta al CRM se hace con el dato más preciso que haya (el número de cliente que encontró el IVR, mejor que el ANI) y por eso las plataformas miden el tiempo entre el evento «suena» y la ficha en pantalla.

*Diagrama: **Cómo se arma la ficha emergente.** Cinco participantes: la clienta, el IVR, el ACD, el servidor CTI y el escritorio de Gabriel con el CRM; el tiempo corre hacia abajo. ① La llamada entra con el ANI y el DNIS. ② El IVR consulta la base con el ANI y valida el documento. ③ Adjunta a la llamada el número de cliente, la validación y el motivo. ④ El ACD elige a Gabriel. ⑤ El servidor CTI manda el evento «suena» con los datos adjuntos. ⑥ El escritorio pide la ficha al CRM con el número de cliente. ⑦ La ficha aparece mientras suena la diadema. A la derecha, el tiempo de cada fase: la ficha tiene que estar antes de que el agente conteste.* ([ver el diagrama](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-diagrama-2))

¿Y si el ANI no sirve? Pasa más de lo que se cree. El cliente llama desde el teléfono de otra persona, desde un número oculto o desde un teléfono fijo compartido por toda una familia. Para eso la ficha tiene tres estados que el agente debe distinguir de un vistazo:

- **Identificado y validado**: el IVR encontró al cliente y comprobó algo que solo él sabe (documento, clave, una pregunta). El agente puede ir al grano.
- **Identificado, sin validar**: el número coincide con un cliente, pero nadie comprobó que quien habla sea él. El agente ve la ficha, pero debe verificar antes de dar información o hacer cambios. Un número de teléfono **no es una prueba de identidad**: se puede falsificar, y el [capítulo 13](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html) cuenta cómo lo aprovechan los estafadores.
- **Sin identificar**: el agente busca a mano, con lo que le dicte el cliente.

La diferencia entre el primero y el segundo es la que más importa en un banco y la que más se olvida. Que la ficha de Patricia aparezca no autoriza a Gabriel a bloquear nada; que diga «identidad validada por IVR» sí, dentro de lo que las reglas del banco permitan con esa validación. Un bloqueo, que protege al cliente, suele pedir menos verificación que un cambio de dirección o un aumento de cupo, que podrían servirle a un estafador.

Compara las dos versiones de la misma llamada.

> **Laboratorio interactivo: Ficha emergente**
>
> Atiende la llamada de Patricia con y sin CTI. Enciende o apaga la ficha emergente, la validación de identidad en el IVR y el bloqueo integrado en la ficha, y mira qué pasos desaparecen, cuántos segundos tarda Gabriel en bloquear la tarjeta y cuántas horas de agente se ahorran en un mes.
>
> Tiempos de ejemplo de una llamada de bloqueo. Con 1.200 bloqueos al mes en la cola del banco, cada segundo ahorrado son unos 20 minutos de agente por mes; y cada segundo antes del bloqueo es un segundo menos para un uso indebido de la tarjeta.
>
> Se usa en la página: https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-lab-1

## El escritorio del agente: teléfono por software, CRM, guiones y base de conocimiento en una pantalla

La ficha es una parte de algo más grande: el **escritorio del agente** (*agent desktop*), todo lo que el agente ve y usa durante la llamada. En un centro de contacto ordenado, está en una sola pantalla, casi siempre dentro del navegador:

- **El teléfono por software** (*softphone*): los botones de contestar, espera, transferir, conferencia y colgar, el estado del agente (disponible, en pausa, en trabajo posterior) y un cronómetro de la llamada. Muchos funcionan con **WebRTC** (*Web Real-Time Communication*, comunicación en tiempo real por la web), la tecnología que permite que el navegador lleve la voz sin instalar nada.
- **El CRM**: la ficha, los productos, el historial de contactos y los casos abiertos. Salesforce, Microsoft Dynamics 365, Zendesk o HubSpot son ejemplos del mercado; el curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html) los explica a fondo.
- **El guion** (*script*): el texto o los pasos que el agente sigue en ciertas llamadas. Un buen guion no es un texto para leer de memoria, sino una guía que cambia según las respuestas del cliente: si dice que ya reinició el equipo, salta ese paso.
- **La base de conocimiento** (*knowledge base*): artículos con procedimientos, precios, coberturas y respuestas a las preguntas frecuentes. La mejor es la que aparece sola: si la llamada viene con el motivo «bloqueo por robo», el artículo del procedimiento de bloqueo se abre al lado de la ficha.
- **Los avisos**: fallas masivas, cambios de precios, campañas del día. Lo que todos los agentes deben saber antes de que el cliente lo cuente.

Cuando cada una de esas cosas es una aplicación distinta, con su propio usuario y su propia ventana, el agente pasa buena parte de la llamada saltando entre pantallas y copiando datos de una a otra. Es la **silla giratoria** (*swivel chair*), como se le dice a ese ir y venir. El **escritorio unificado** (*unified desktop*) junta todo en una pantalla que se arma según la llamada. Es una de las inversiones que más bajan el AHT sin bajar la calidad.

*Diagrama: **El escritorio de Lucía cuando suena la llamada de Héctor.** Una sola pantalla dividida en zonas. Arriba, la barra del teléfono por software: estado «en llamada», cronómetro y los botones de espera, transferir y colgar. A la izquierda, la ficha: Héctor Salinas, casa 118 de Las Acacias, manzana 8, identificado por su número. En el centro, el estado del servicio: la ONT sin señal desde las 8:40 y la falla masiva de las manzanas 7 y 8 asociada a su dirección. A la derecha, el guion para clientes afectados por una falla masiva y el artículo de la base de conocimiento. Abajo, el historial de contactos y el cuadro de tipificación que Lucía completará al cerrar.* ([ver el diagrama](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-diagrama-3))

## Consultar los sistemas del negocio: el estado del equipo del cliente en el operador, los movimientos de la tarjeta en el banco

La ficha del CRM dice quién es el cliente. Pero para resolver, el agente casi siempre necesita saber qué le está pasando **ahora**, y eso no está en el CRM: está en los sistemas que operan el servicio. El escritorio los consulta por medio de una **capa de integración** (*integration layer*), un conjunto de servicios que traduce las preguntas del escritorio («¿cómo está el equipo de este cliente?») a las preguntas que entiende cada sistema.

**En el operador**, la pantalla de Lucía junta datos de varios sistemas de Fibra Ejemplo:

- Del **inventario** y del **OSS** (*Operations Support Systems*, sistemas de soporte a la operación): en qué **OLT** (*Optical Line Terminal*, el equipo de la central que da fibra a un barrio), puerto y **NAP** (*Network Access Point*, la caja de fibra de la calle) está conectada la casa de Héctor. Para la casa 118 es la `OLT-NORTE-1`, puerto `0/5/1`, caja `NAP-ACA-08`.
- Del **NMS** (*Network Management System*, sistema de gestión de red): si hay una falla abierta que afecte a esa caja o a ese puerto. Hay una: el corte del cable de distribución de las manzanas 7 y 8.
- De la OLT o del **ACS** (*Auto Configuration Server*, servidor de autoconfiguración): el estado de la **ONT** (*Optical Network Terminal*, el aparato de fibra de la casa) de Héctor, si está en línea, cuánta luz recibe y desde cuándo está caída. La de Héctor está sin señal desde las 8:40.

Con eso, Lucía no tiene que pedirle a Héctor que reinicie el router ni que mire las luces: ya sabe que el problema está en la calle y no en su casa, que hay una cuadrilla trabajando y que no hace falta mandar un técnico. Cada uno de esos sistemas tiene su curso: [OSS](https://aaramirez.github.io/oss/temario.html), [NMS](https://aaramirez.github.io/nms/temario.html), [ONT](https://aaramirez.github.io/ont/temario.html) y [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html). Aquí importa solo que el escritorio los consulta y muestra el resultado en un lenguaje que entiende cualquier agente: «sin señal por falla masiva», no «LOS en 0/5/1».

**En el banco**, la pantalla de Gabriel consulta:

- El **core bancario** (el sistema central de cuentas del banco): las cuentas y el estado de Patricia como clienta.
- El **procesador de tarjetas** (*card processor*): las tarjetas de Patricia, su estado, los últimos movimientos y la orden de bloqueo, que es el comando que importa esta noche ([Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html)).
- El sistema **antifraude**: si en los últimos minutos hubo intentos de compra sospechosos con esa tarjeta ([Antifraude](https://aaramirez.github.io/antifraude/temario.html)).

Las consultas tienen tres cuidados técnicos. **Tiempo**: si el sistema de la red tarda diez segundos en contestar, la ficha debe mostrar lo que tiene y avisar «estado del equipo: consultando», no quedarse en blanco. **Fallas**: si un sistema está caído, la pantalla debe decirlo, para que el agente no concluya que «el equipo está bien» porque no ve nada. **Mínimo necesario**: el agente ve lo que necesita para su tarea y nada más. Gabriel ve los últimos cuatro dígitos de la tarjeta, no el número completo; Lucía ve la potencia de la ONT, no el historial de navegación de nadie. El curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) cuenta por qué.

*Diagrama: **El escritorio y los sistemas del negocio.** En el centro, el escritorio del agente; debajo, la capa de integración, que recibe sus preguntas por API y las reparte. A la izquierda, los sistemas de Fibra Ejemplo: CRM, inventario y OSS (dónde está conectada la casa), NMS (fallas abiertas) y ACS u OLT (estado de la ONT). A la derecha, los de Banco Ejemplo: CRM, core bancario, procesador de tarjetas (estado y bloqueo) y antifraude. Las flechas son consultas de solo lectura, salvo dos que cambian algo y están marcadas: crear el caso en el CRM y bloquear la tarjeta. Cada sistema sigue siendo de su empresa; Contacto Uno solo accede a lo que el contrato le permite.* ([ver el diagrama](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-diagrama-4))

### Práctica (en la terminal): Consulta una ficha de cliente por API

Vas a hacer lo mismo que hace el escritorio cuando arma la ficha: pedirle datos a un servicio por una API y medir cuánto tarda. Usarás JSONPlaceholder, un servicio público y gratuito de datos inventados que existe para practicar; no necesitas registro y solo lees.

```
# Windows (PowerShell)
curl.exe -s "https://jsonplaceholder.typicode.com/users?email=Sincere@april.biz"
curl.exe -s "https://jsonplaceholder.typicode.com/users/1/todos?completed=false"
curl.exe -s -o NUL -w "%{time_total}" "https://jsonplaceholder.typicode.com/users?email=Sincere@april.biz"

# macOS y Linux
curl -s "https://jsonplaceholder.typicode.com/users?email=Sincere@april.biz"
curl -s "https://jsonplaceholder.typicode.com/users/1/todos?completed=false"
curl -s -o /dev/null -w "%{time_total}\n" "https://jsonplaceholder.typicode.com/users?email=Sincere@april.biz"
```

1. El primer comando busca a un «cliente» por su correo, como el escritorio busca por el número que llama. Mira qué campos trae y fíjate en el `id`.
2. El segundo usa ese `id` para traer sus tareas pendientes, como el escritorio trae los casos abiertos de un cliente.
3. El tercero no muestra los datos: solo cuántos segundos tardó la consulta completa. Córrelo tres o cuatro veces.

**Qué observar:** la respuesta es texto en formato **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), campos con nombre y valor, que es lo que el escritorio recibe y convierte en una ficha bonita. Fíjate en que la segunda consulta depende de un dato de la primera: así se encadenan las consultas de la ficha, y cada eslabón suma tiempo. Desde una conexión doméstica, cada consulta suele tardar entre 0,1 y 0,6 segundos; si la ficha necesitara cinco consultas seguidas, ya pasaría del segundo y llegaría tarde. Por eso las plataformas hacen las consultas en paralelo y empiezan a buscar apenas el IVR identifica al cliente, antes de que el ACD elija agente.

## Transferir con contexto: que el cliente no repita nada

Pocas cosas molestan más a un cliente que contar su problema dos veces. Y pocas cosas son más comunes: una encuesta tras otra muestra que tener que repetirse es de lo que más enoja a quien llama a un centro de contacto. Pasa en las **transferencias** (*transfers*), cuando el primer agente no puede resolver y pasa la llamada a otro.

Hay dos formas de transferir:

- **Transferencia ciega** (*blind transfer*, también llamada directa o en frío): el agente manda la llamada a otra cola o a otra persona y cuelga. El cliente vuelve a esperar y el siguiente agente lo recibe sin saber nada, salvo lo que viaje en los datos de la llamada.
- **Transferencia consultada** (*warm transfer* o *consultative transfer*, en caliente): el agente deja al cliente en espera, habla primero con el especialista, le cuenta el caso y, cuando el otro acepta, une la llamada o se la pasa. Cuesta más tiempo al primer agente, pero el cliente no empieza de cero.

Con CTI, las dos pueden llevar **contexto**: los datos adjuntos de la llamada se actualizan durante la conversación (identidad validada, motivo, notas del agente, lo que se revisó) y viajan con la llamada a la siguiente pantalla. El especialista recibe una ficha emergente que ya dice lo que el primer agente sabía.

Imagina una variante de la llamada de Héctor. Lucía le confirma la falla y que no necesita quedarse en casa, pero esta vez Héctor quiere algo más: que le descuenten de la factura las horas sin servicio. Lucía no puede aplicar ajustes de facturación; eso lo hace el equipo de facturación de Fibra Ejemplo. Si lo transfiere a ciegas y sin contexto, el especialista empieza: «¿Me dice su número de documento? ¿En qué lo puedo ayudar? ¿Desde cuándo está sin servicio?». Si lo transfiere con contexto, la ficha del especialista ya dice: «Héctor Salinas, identificado. Sin servicio desde las 8:40 por la falla masiva de las manzanas 7 y 8. Pide un ajuste por las horas sin servicio. Nota de Lucía: cliente informado de la falla, sin visita técnica». Y el especialista empieza: «Señor Salinas, ya veo lo de la falla. Revisemos el ajuste».

*Diagrama: **Transferencia ciega y transferencia consultada con contexto.** Dos columnas. A la izquierda, la ciega: ① Lucía manda la llamada a la cola de facturación y cuelga; ② Héctor vuelve a esperar; ③ el especialista contesta sin datos y ④ pregunta otra vez documento, motivo y desde cuándo. A la derecha, la consultada con contexto: ① Lucía actualiza los datos de la llamada con el motivo y su nota; ② deja a Héctor en espera y llama al especialista; ③ el especialista ve la ficha con el contexto y acepta; ④ Lucía une la llamada y se despide; ⑤ el especialista retoma donde quedó. Abajo de cada columna, cuántas preguntas repite el cliente y cuántos segundos se suman.* ([ver el diagrama](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-diagrama-5))

Hay un costo escondido en las transferencias, aunque lleven contexto: cada una es un **segundo contacto** dentro de la misma llamada, con su espera y su **AHT** (*Average Handle Time*, tiempo medio de atención). Por eso los centros miden la tasa de transferencia y buscan que el primer agente pueda resolver más cosas, con más habilidades o con permisos para acciones simples. El [capítulo 11](https://aaramirez.github.io/call-center/11-metricas.html) cuenta cómo se mide la resolución al primer contacto.

> **Laboratorio interactivo: Transferencia con contexto**
>
> En la variante en que Héctor pide un ajuste, pasa su llamada de Lucía al especialista de facturación. Elige si la transferencia es ciega o consultada y qué datos viajan con ella, y mira qué preguntas tiene que repetir el especialista, cuántos segundos más pasa Héctor en la línea y cuánto esfuerzo le cuesta.
>
> Tiempos de ejemplo. La espera en la cola de facturación (45 s) y la consulta de Lucía con el especialista (25 s) cambian según la hora; lo que no cambia es que cada dato que no viaja se vuelve una pregunta.
>
> Se usa en la página: https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html#06-lab-2

## Tipificación y registro de la llamada en el CRM

Cuando la llamada termina, falta el último trabajo: dejar escrito qué pasó. Se hace en los segundos de **trabajo posterior a la llamada** (*after-call work*, ACW), los 60 que suma cada llamada de Fibra Ejemplo a su AHT de 320 segundos.

La parte central es la **tipificación** (*call disposition* o *wrap-up code*): elegir de una lista cerrada el motivo de la llamada y su resultado. La lista suele ser un árbol de tres o cuatro niveles:

| Llamada | Motivo | Submotivo | Detalle | Resultado |
|---|---|---|---|---|
| Héctor | Soporte técnico | Sin servicio | Falla masiva | Informado, sin visita |
| Patricia | Tarjetas | Bloqueo | Robo | Tarjeta bloqueada; reposición solicitada |

¿Por qué una lista cerrada y no un texto libre? Porque la tipificación es la materia prima de casi todas las decisiones del centro de contacto: cuántas llamadas de cada motivo llegan (lo que pronostica Sergio en el [capítulo 8](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html)), qué motivos crecen (lo que vigila Paula en el capítulo 7), qué se podría resolver en el IVR (capítulo 4) y qué le cuesta a cada empresa cliente cada tipo de problema. Un texto libre no se puede contar; un código, sí. El texto libre va aparte, en la **nota** del agente, para el que lea el caso después.

La tipificación tiene dos problemas conocidos. El primero es el **árbol demasiado grande**: con 200 códigos, el agente elige el primero que se parece, o el que está más arriba, y los datos dejan de servir. El segundo es el **apuro**: si el trabajo posterior se mide y presiona, el agente tipifica cualquier cosa para volver a estar disponible. Se combaten con árboles cortos, revisados cada cierto tiempo, y con la ayuda del propio sistema: el motivo que eligió el cliente en el IVR viene marcado de antemano, y el agente solo lo corrige si hace falta. Algunas plataformas ya proponen la tipificación y un resumen de la llamada con inteligencia artificial, a partir de la transcripción; el agente lo revisa y lo confirma.

Además del código, el CRM guarda el **registro de la interacción**: quién llamó, cuándo, por qué canal, qué agente atendió, cuánto duró, la grabación asociada (capítulo 7) y, si hace falta seguimiento, un **caso** o **ticket**. El caso de Héctor queda vinculado a la falla masiva: cuando la cuadrilla repare el cable, todos los casos vinculados se pueden cerrar juntos y avisar a cada cliente. Cómo funcionan los tickets y la mesa de ayuda del lado del operador está en [Cómo funciona un telco, cap. 35](https://aaramirez.github.io/telco/35-atencion-al-cliente.html).

> **Un caso real.** Un centro de contacto de la región que atendía a un banco tenía la ficha emergente funcionando, pero sus agentes seguían pidiendo el documento a cada cliente. Al revisar las grabaciones descubrieron por qué: la ficha mostraba al cliente encontrado por el número que llamaba, sin decir si el IVR lo había validado, y los agentes, con razón, no se fiaban. Bastó con agregar un sello visible («validado por IVR: documento y clave» o «solo número, sin validar») y con escribir en el procedimiento qué podía hacer el agente en cada caso. El tiempo de identificación de los clientes validados bajó a la mitad, y las verificaciones de los no validados se volvieron más cuidadosas.

> **En la práctica.** Si eres agente o supervisas agentes, revisa tres cosas de tu ficha emergente. ¿Dice claramente si el cliente está validado o solo identificado por su número? ¿Muestra el motivo que eligió el cliente en el IVR, para no volver a preguntarlo? ¿Avisa cuando un sistema no respondió, en lugar de mostrar campos vacíos que parecen datos? Y antes de transferir, pregúntate: ¿lo que sé de este cliente va a llegar a la pantalla del siguiente, o se queda en mi cabeza?

Gabriel bloqueó la tarjeta de Patricia en poco más de medio minuto, revisó con ella los últimos movimientos, pidió la reposición y dejó el caso anotado para el área de fraudes. Lucía, del otro lado del edificio, cerró la llamada de Héctor con su tipificación y su nota. Las dos conversaciones quedaron grabadas. Quién las escucha después, con qué pauta y para qué, es el tema del [capítulo 7](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html).

### Pruébate

- **¿Qué diferencia hay entre un evento y un comando en la CTI?**
  Respuesta: El evento va de la plataforma de voz a la computadora y avisa lo que pasó (suena, contestó, colgó), con sus datos; el comando va de la computadora a la voz y ordena algo (contestar, transferir, colgar).
- **¿Qué son el ANI y el DNIS, y para qué sirve cada uno?**
  Respuesta: El ANI es el número desde el que llama el cliente y sirve para buscarlo; el DNIS es el número que marcó y sirve para saber a qué empresa o servicio llamó.
- **La ficha de un cliente aparece porque su número coincide con la base. ¿Puede el agente darle información sensible sin preguntar nada?**
  Respuesta: No. Que el número coincida identifica, pero no valida: el número se puede falsificar o usar otra persona. El agente debe verificar la identidad, salvo que el IVR ya la haya validado y la ficha lo diga.
- **¿Qué gana el cliente con una transferencia consultada frente a una ciega?**
  Respuesta: No vuelve a esperar en una cola ni repite su historia: el especialista ya sabe el caso cuando toma la llamada.
- **¿Por qué la tipificación se hace con una lista cerrada de códigos y no solo con texto libre?**
  Respuesta: Porque los códigos se pueden contar y comparar: de ellos salen los pronósticos, los motivos que crecen y lo que se podría resolver en el IVR. El texto libre va aparte, en la nota.
- **¿Por qué la ficha de Gabriel muestra solo los últimos cuatro dígitos de la tarjeta?**
  Respuesta: Porque el agente ve solo lo necesario para su tarea; el número completo no le hace falta para bloquear y exponerlo aumenta el riesgo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es WebRTC y qué hace falta, además del navegador, para que una llamada por WebRTC llegue a un teléfono común?
   Pista: busca «WebRTC gateway SIP».
2. ¿Qué es STIR/SHAKEN y cómo intenta impedir que se falsifique el número que llama?
   Pista: busca «STIR SHAKEN [RFC 8224](https://www.rfc-editor.org/rfc/rfc8224) identidad del llamante».
3. ¿Qué son SSE (*Server-Sent Events*) y el *long polling*, y cuándo se usan en lugar de un WebSocket?
   Pista: busca «SSE long polling WebSocket comparación».
4. ¿Qué es el CTI de primera parte (*first-party*) y el de tercera parte (*third-party*)?
   Pista: busca «first-party third-party call control CSTA».
5. ¿Qué es un middleware o bus de integración (ESB) y por qué muchas empresas lo ponen entre el escritorio y sus sistemas?
   Pista: busca «enterprise service bus integración de sistemas».

### Para saber más

- [Integración de telefonía y computación (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Computer_telephony_integration) · lectura
- [RFC 7433: transporte de datos de usuario a usuario en SIP (inglés)](https://www.rfc-editor.org/rfc/rfc7433) · norma
- [ECMA-269: la norma CSTA de control de llamadas (inglés)](https://ecma-international.org/publications-and-standards/standards/ecma-269/) · norma
- [Atributos de contacto en Amazon Connect: los datos que viajan con la llamada (inglés)](https://docs.aws.amazon.com/connect/latest/adminguide/what-is-a-contact-attribute.html) · referencia
- [Sistemas CRM: el curso completo](https://aaramirez.github.io/sistemas-crm/temario.html) · curso
