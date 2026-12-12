---
titulo: "Grabación y calidad: escuchar para mejorar"
curso: "Cómo funciona un call center"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Grabación y calidad: escuchar para mejorar

*«Esta llamada puede ser grabada con fines de calidad.» Detrás de esa frase hay un grabador que guarda miles de conversaciones al día, una analista que escucha algunas con una pauta en la mano y programas que transcriben todas las demás. Este capítulo cuenta para qué sirve cada cosa y qué no se debe grabar nunca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html.

Martes, 10:00. Paula, la analista de calidad de Contacto Uno, se pone los audífonos y abre la lista de llamadas del lunes de la cola de Fibra Ejemplo. Fueron miles. Ella va a escuchar unas veinte. Entre ellas está la de Héctor Salinas con Lucía, y otra, del mismo cuarto de hora, de una vecina de la manzana 7 que llamó por lo mismo y terminó la llamada sin saber cuándo volvería su Internet. Las dos tuvieron la misma falla, la misma espera y la misma ficha en pantalla. Una salió bien y la otra no. ¿Por qué?

Para contestar esa pregunta, el centro de contacto tiene tres herramientas: la **grabación**, que guarda lo que pasó; la **evaluación de calidad**, en la que una persona escucha con una pauta; y la **analítica**, que deja que una computadora escuche todas las llamadas que ninguna persona alcanzaría. Este capítulo recorre las tres y termina con lo que nunca debe quedar grabado.

## Grabar: voz, pantalla, consentimiento y cuánto tiempo se guarda

**Imagínalo así.** Un equipo de fútbol graba todos sus partidos. El entrenador no los vuelve a ver completos: elige algunas jugadas, las mira con los jugadores y les muestra qué salió bien y qué no. Si hay una discusión con el árbitro, el video decide. Y si un jugador repite el mismo error en diez partidos, el video lo muestra mejor que cualquier opinión.

> **Imagínalo así.** Las grabaciones de un centro de contacto sirven para lo mismo: para aprender (el entrenador es la analista de calidad), para resolver disputas («el agente me prometió un descuento») y para encontrar patrones que una sola llamada no muestra. Y como en el fútbol, grabar no sirve de nada si nadie mira.

### Qué se graba y cómo

La **grabación de llamadas** (*call recording*) guarda el audio de la conversación, desde que el agente contesta hasta que cuelga. Hay dos lugares típicos donde se hace la copia:

- **En la central o en la plataforma**: el mismo software que conecta la llamada guarda el audio. Es lo más común en las centrales de código abierto como Asterisk y en las plataformas en la nube.
- **En un grabador aparte**: la central o el **SBC** (*Session Border Controller*, controlador de borde de sesión, la puerta de seguridad de la voz del [capítulo 3](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html)) le manda una copia del audio a un sistema de grabación especializado. En redes **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, el que abre y cierra las llamadas por Internet) esto se llama **SIPREC**, el nombre del trabajo «SIP Recording» del IETF (el organismo que escribe las normas de Internet). El protocolo que salió de ese trabajo es el **Session Recording Protocol** (protocolo de grabación de sesiones, **RFC** (*Request for Comments*, solicitud de comentarios: los documentos que publican las normas de Internet) 7866): la central abre una sesión con el grabador, con un mensaje INVITE que lleva los datos de la llamada (quién, cuándo, qué agente), y le envía los dos lados de la conversación como dos flujos de audio **RTP** (*Real-time Transport Protocol*, protocolo de transporte de audio en tiempo real). Cuando la llamada termina, un mensaje BYE cierra la sesión y el grabador guarda el archivo.

*Diagrama: **El intercambio de grabación entre la central y el grabador.** Dos participantes y el tiempo hacia abajo. ① La central o el SBC envía un INVITE con los metadatos de la llamada. ② El grabador responde 200 OK y la central confirma con ACK. ③ Durante la llamada, la central manda dos flujos de audio en paralelo, el del agente y el del cliente (flechas violetas). ④ Cuando la llamada termina, la central envía un BYE. ⑤ El grabador responde 200 OK y guarda el archivo con sus metadatos. A la derecha, las tres fases: abrir, durante la llamada y cerrar. La llamada del cliente no se toca: el grabador recibe una copia.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-6))

Un detalle técnico con muchas consecuencias: se graba en **dos canales** (estéreo), el agente por uno y el cliente por otro. Con un solo canal mezclado se puede escuchar la llamada, pero con dos se puede saber quién dijo qué, cuánto habló cada uno y cuándo se interrumpieron. Eso es lo que necesita la analítica de la última parte del capítulo.

Además de la voz, muchos centros graban **la pantalla** del agente (*screen recording*) durante la llamada y el trabajo posterior. Así la analista ve lo que el agente hizo, no solo lo que dijo: si buscó en la base de conocimiento, si tipificó bien, si tardó tres minutos en encontrar un dato que estaba en la ficha.

Cada grabación se guarda con sus **metadatos** (*metadata*): fecha, hora, número que llamó, cola, agente, duración, tipificación y el identificador de la llamada en el **CRM** (*Customer Relationship Management*, la base donde están los datos y el historial del cliente). Sin metadatos, encontrar una llamada entre millones sería imposible; con ellos, Paula puede pedir «las llamadas del lunes de la cola de Fibra Ejemplo, tipificadas como falla masiva, de más de cinco minutos».

### Cuánto pesa una grabación

La voz telefónica clásica usa el **códec** (*codec*, el programa que convierte la voz en datos y de vuelta) **G.711**, que necesita 64 kbit/s: 8 kilobytes por segundo. Una llamada de 260 segundos de conversación y espera, como el promedio de Fibra Ejemplo (el trabajo posterior no tiene audio), ocupa unos 2,1 megabytes por canal. Una hora de audio, unos 29 megabytes. Por eso los grabadores comprimen con códecs más eficientes, que ocupan entre cinco y diez veces menos, y por eso la grabación de pantalla, que es video, pesa mucho más que la voz. Con miles de llamadas al día y años de retención, el almacenamiento es una partida real del presupuesto.

### Consentimiento y retención

**Consentimiento**: casi todos los países exigen que el cliente sepa que lo graban. Por eso el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva: el menú automático) dice «esta llamada puede ser grabada» antes de pasar al agente. Las reglas cambian de país en país: en algunos basta con avisar; en otros hay que decir para qué se graba, o pedir que el cliente acepte, o darle la opción de no ser grabado. Cada empresa revisa las suyas con su equipo legal.

**Retención** (*retention*): cuánto tiempo se guarda cada grabación. También la fija la regulación, el contrato con cada empresa cliente y el uso. Una grabación para formar agentes sirve unos meses; una de una venta o de una autorización por teléfono puede tener que guardarse años, y en la banca los plazos suelen ser más largos. Lo importante es que haya un plazo y que se cumpla: las grabaciones que pasan su fecha se borran solas.

Mientras existen, las grabaciones son **datos personales**, a veces muy sensibles: la voz del cliente, su dirección, sus problemas de dinero. Se guardan **cifradas** (*encrypted*), solo las escucha quien tiene permiso y cada acceso queda en un **registro de auditoría** (*audit log*): quién escuchó qué grabación y cuándo. El curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) cuenta los principios y las leyes.

*Diagrama: **Cómo se graba una llamada.** A la izquierda, la llamada entra por el SBC a la central, que la conecta con el puesto del agente. La central manda una copia del audio al grabador con SIPREC, en dos canales: agente y cliente. Del puesto del agente sale, aparte, la grabación de pantalla. El **CTI** (*Computer Telephony Integration*, la integración que une el teléfono con la computadora) y el CRM aportan los metadatos (cola, agente, tipificación). Todo llega al almacenamiento cifrado, con su plazo de retención. A la derecha, quiénes la usan: calidad, que busca y evalúa; la analítica, que transcribe todo; y reclamos, que escucha una llamada puntual. Cada acceso queda en el registro de auditoría.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-1))

## La pauta de calidad: saludo, identificación, solución, cierre y errores críticos

Escuchar una llamada y decir «estuvo bien» no sirve para mejorar: dos personas escuchan cosas distintas, y el agente no sabe qué hacer distinto. Por eso la evaluación se hace con una **pauta de calidad** (*quality form* o *scorecard*), una lista de puntos que la llamada debe cumplir, cada uno con su peso.

La pauta que usa Contacto Uno en la cola de Fibra Ejemplo tiene siete puntos:

| Punto | Qué se espera | Peso |
|---|---|---|
| Saludo y presentación | Saluda, dice la empresa y su nombre | 10 |
| Identificación y verificación | Identifica al cliente y verifica antes de dar o pedir datos de la cuenta | 15 |
| Diagnóstico | Usa lo que muestra la pantalla (falla masiva, estado de la **ONT**, *Optical Network Terminal*, terminal de red óptica: el aparato de fibra de la casa) y no pide pasos inútiles | 20 |
| Solución y procedimiento | Resuelve o deriva según el procedimiento; ofrece lo que corresponde | 25 |
| Información clara | Explica qué pasa, el plazo y los próximos pasos sin vaguedades | 15 |
| Cierre | Resume, pregunta si hay algo más y se despide | 10 |
| Tono y empatía | Trato amable, escucha, no interrumpe | 5 |

Cada punto se marca como «cumple», «cumple en parte» o «no cumple», y la nota es la suma ponderada. Pero hay faltas que no se compensan con lo demás: son los **errores críticos** (*critical errors*), que dejan la llamada en cero aunque el resto haya sido perfecto. En la cola del operador, por ejemplo, dar o pedir datos de la cuenta sin verificar la identidad, dar información falsa o maltratar al cliente. En la cola del banco, la lista es más larga y más estricta: no verificar antes de un cambio, no ofrecer el bloqueo ante un robo, pedir datos que el banco nunca pide (como la clave completa).

Una buena pauta tiene pocos puntos, escritos de forma que se puedan observar («dice su nombre», no «es profesional»), con pesos que reflejan lo que le importa al cliente y a la empresa: en Fibra Ejemplo pesa más resolver bien que saludar bonito.

Ponla a prueba con la llamada de la vecina de Héctor.

> **Laboratorio interactivo: Evalúa una llamada**
>
> Lee la transcripción de la llamada de una clienta de la manzana 7 y califícala con la pauta: marca cada punto y decide si hubo un error crítico. Después compara tu nota con las de Paula, Mónica y la auditora de Fibra Ejemplo, y mira en qué puntos no coinciden.
>
> C = cumple (todo el peso), P = cumple en parte (la mitad), N = no cumple (cero). Un error crítico deja la nota en cero. La transcripción es simulada.
>
> Se usa en la página: https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-lab-1

## Monitoreo en vivo: escuchar, susurrar al agente e intervenir

La grabación muestra lo que ya pasó. A veces la supervisora necesita estar **en** la llamada mientras ocurre: con un agente nuevo, con un cliente muy enojado o con una venta grande. Para eso las plataformas tienen tres modos de **monitoreo en vivo** (*live monitoring*):

- **Escuchar** (*silent monitoring* o *listen*): la supervisora oye a los dos, y ninguno la oye a ella. Sirve para evaluar en el momento o para decidir si hace falta entrar.
- **Susurrar** (*whisper* o *coach*): la supervisora le habla solo al agente; el cliente no la oye. «Ofrécele el aviso por **SMS**» (*Short Message Service*, servicio de mensajes cortos), «no le prometas una hora». Es la herramienta típica de las primeras semanas de un agente.
- **Intervenir** (*barge-in*): la supervisora entra a la conversación y los tres se oyen. Se usa cuando el agente no puede seguir o cuando el cliente pide hablar con un superior.

Detrás de los tres modos hay lo mismo: la central arma una pequeña **conferencia** (*conference*) y decide, para cada participante, a quién oye y quién lo oye a él. En Asterisk, por ejemplo, esto lo hace una aplicación llamada `ChanSpy`, con opciones para cada modo; en las plataformas en la nube, son botones en la pantalla de la supervisora, junto al tablero de la cola.

Muchos centros también ofrecen la **escucha de pantalla en vivo**: la supervisora ve en su monitor la pantalla del agente mientras atiende. Con agentes que trabajan desde casa ([capítulo 12](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html)), estos modos son casi la única forma de acompañarlos.

*Diagrama: **Escuchar, susurrar e intervenir.** Tres paneles, uno por modo, con los mismos tres participantes: el cliente, el agente y la supervisora. Las flechas dicen quién oye a quién. Al escuchar, la supervisora recibe la voz de los dos y no envía nada. Al susurrar, su voz llega solo al agente. Al intervenir, los tres se oyen entre sí. Debajo de cada panel, cuándo se usa.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-2))

## Calibración: que dos evaluadores califiquen igual la misma llamada

Si Paula le pone 80 a una llamada y Mónica le pone 50 a la misma, el problema no es del agente: es de la evaluación. Un agente que recibe notas distintas según quién lo escuche deja de confiar en el sistema, y con razón. Por eso los equipos de calidad hacen **calibración** (*calibration*): sesiones en las que varios evaluadores califican la misma llamada por separado, comparan sus notas y discuten las diferencias hasta acordar un criterio.

Una sesión típica funciona así:

1. Se eligen dos o tres llamadas, a propósito difíciles o con puntos discutibles.
2. Cada evaluador las califica solo, con la pauta, sin hablar con los demás.
3. Se comparan las notas punto por punto. Las diferencias de más de unos pocos puntos se discuten.
4. Se escribe lo que se acordó: «mencionar una deuda antes de verificar al cliente es error crítico», «“seguramente hoy” no es un plazo». Esos acuerdos se agregan a la guía de la pauta.

En los centros tercerizados como Contacto Uno se suma un participante: el área de calidad de la **empresa cliente**. Fibra Ejemplo y Banco Ejemplo tienen sus propios auditores, que escuchan una muestra de las llamadas y califican con la misma pauta. Si las notas de Contacto Uno y las de la empresa cliente se separan mucho, el contrato lo nota: muchas veces una parte del pago depende de la calidad.

La calibración se mide. Una forma simple es el **porcentaje de acuerdo**: en cuántos puntos de la pauta coinciden los evaluadores. Otra es la **diferencia de nota** entre cada evaluador y el promedio del grupo; muchos centros buscan que no pase de cinco puntos sobre cien. Si un evaluador está siempre por encima o por debajo de los demás, no es que sea bueno o malo: es que tiene su propio criterio, y la calibración está para alinearlo.

## Retroalimentación y formación del agente

La evaluación no termina en una nota: termina en una conversación. La **retroalimentación** (*feedback*) es la reunión, de quince o veinte minutos, en la que la analista o la supervisora escucha con el agente una o dos de sus llamadas y conversan sobre lo que salió bien y lo que se puede hacer distinto.

Una buena retroalimentación tiene una forma conocida: empieza por algo concreto que el agente hizo bien, escucha juntos el momento a mejorar (no lo describe de memoria), pregunta antes de explicar («¿qué crees que necesitaba la clienta en ese momento?»), acuerda **una** cosa para practicar, no diez, y vuelve a mirarla en las próximas evaluaciones. Paula suele cerrar con la misma pregunta: «¿qué necesitas para que esto te salga más fácil?». A veces la respuesta no es del agente: es un artículo de la base de conocimiento que no se encuentra, un guion confuso o un sistema lento.

Ese es el otro uso de la calidad: **mejorar el proceso**, no solo a las personas. Si cinco agentes distintos le piden a los clientes que reinicien el equipo durante una falla masiva, el problema no son los cinco agentes; es que el guion no dice lo contrario, o que la falla no se ve bien en la pantalla. Por eso los hallazgos de calidad van a tres destinos: al agente (retroalimentación), al equipo de **formación** (*training*), que ajusta los cursos de los agentes nuevos y prepara repasos para todos, y a los dueños de los procesos y sistemas (guiones, base de conocimiento, IVR, escritorio).

¿Cuántas llamadas se evalúan? Lo común son entre cuatro y diez por agente al mes. Con un agente que atiende unas 60 llamadas al día, más de mil al mes, eso es menos del 1 % de lo que hace. Alcanza para acompañar al agente, pero no para saber qué pasa en todo el centro. Para eso está la analítica.

*Diagrama: **El ciclo de la calidad.** Seis pasos en círculo. ① Grabar todas las llamadas. ② Elegir una muestra por agente, más las llamadas que marca la analítica. ③ Evaluar con la pauta. ④ Calibrar entre evaluadores y con la empresa cliente. ⑤ Dar retroalimentación al agente y acordar una cosa para practicar. ⑥ Formar y ajustar el proceso: cursos, guiones, base de conocimiento e IVR. Del paso 6 se vuelve al 1: las próximas grabaciones muestran si el cambio funcionó. En el centro, la analítica de voz, que alimenta los pasos 2 y 6 con datos de todas las llamadas.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-3))

## Analítica de voz y texto: transcribir, buscar palabras y medir emociones en todas las llamadas

La **analítica de voz** (*speech analytics*) es el conjunto de programas que convierten las grabaciones en datos. Hace con todas las llamadas lo que la analista no alcanza a hacer con ninguna: escucharlas. Funciona como una cadena:

1. **Transcribir**: un sistema de **reconocimiento automático del habla** (*Automatic Speech Recognition*, ASR) convierte el audio en texto. Hoy se hace con modelos de inteligencia artificial que funcionan bien con voz telefónica, aunque se equivocan más con nombres propios, números, acentos marcados y ruido de fondo.
2. **Separar quién habla**: con la grabación en dos canales es directo; con un canal, hay que adivinarlo (*diarization*, diarización). Saber quién dijo qué permite medir cuánto habló cada uno, los **silencios** largos (el agente buscando algo) y las **interrupciones** (los dos hablando a la vez).
3. **Buscar y clasificar**: palabras y frases («cancelar», «dar de baja», «reclamo», «no reconozco esta compra»), temas (falla, factura, cambio de plan) y el cumplimiento de frases obligatorias (el aviso legal, la verificación de identidad).
4. **Medir emociones** (*sentiment analysis*, análisis de sentimiento): si el tono y las palabras del cliente son positivos o negativos, y si mejoran o empeoran durante la llamada.
5. **Mostrar**: tableros con tendencias por cola, por motivo y por agente, y alertas cuando algo crece.

Lo mismo se hace con los canales escritos (chat, correo, WhatsApp, [capítulo 10](https://aaramirez.github.io/call-center/10-omnicanalidad.html)), donde se salta el primer paso porque el texto ya está escrito. Por eso se habla de **analítica de interacciones**, de voz y de texto.

Con la analítica, Paula ya no elige al azar qué llamadas escuchar: elige las que la analítica marca (clientes muy molestos, silencios largos, la palabra «baja», llamadas sin el aviso de grabación). Y puede responder preguntas que antes eran imposibles: ¿cuántos clientes de Fibra Ejemplo mencionaron «cancelar» este mes, y en qué barrios? ¿Cuántas llamadas del banco hablan de compras no reconocidas, y desde cuándo crecen?

Plataformas como NICE, Verint, Genesys o Amazon Connect (con su módulo Contact Lens) ofrecen estas funciones como ejemplos del mercado; también hay modelos abiertos de transcripción que una empresa puede correr en sus propios servidores.

*Diagrama: **La cadena de la analítica de voz.** De izquierda a derecha: la grabación en dos canales entra al reconocimiento del habla, que la convierte en texto con marcas de tiempo; la separación por hablante dice qué dijo el agente y qué dijo el cliente; la clasificación busca palabras, temas y frases obligatorias; el análisis de sentimiento mide el tono; y el tablero muestra las tendencias por cola y por motivo. Debajo de cada paso, un ejemplo con la llamada de la vecina de Héctor: «sigue la luz roja», cliente, tema falla masiva, tono negativo al final, alerta por plazo no informado.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-4))

> **Laboratorio interactivo: Analítica de voz**
>
> Elige una palabra («cancelar», «reclamo», «no reconozco», «sin servicio» y otras) y mira cuántas veces aparece cada día en un mes de llamadas simuladas de las dos colas. Compara la última semana con la anterior, encuentra los picos y lee fragmentos de las transcripciones donde aparece.
>
> Datos simulados de un mes de 30 días que empieza un lunes; el día 8 es el lunes de la falla de Las Acacias. Las transcripciones automáticas tienen errores: por eso se buscan también variantes de cada palabra y se leen tendencias, no llamadas sueltas.
>
> Se usa en la página: https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-lab-2

### Práctica (en el navegador): Transcribe tu propia voz

Vas a probar el reconocimiento automático del habla con una demostración pública y gratuita de Google, sin registro. Necesitas Chrome (o un navegador basado en Chromium) y un micrófono; el navegador te pedirá permiso para usarlo.

1. Abre `https://www.google.com/intl/es/chrome/demos/speech.html` y elige «Español» y tu país en las listas.
2. Aprieta el micrófono y di, con voz normal: «Buenos días, vivo en Las Acacias, manzana siete, y no tengo Internet desde las ocho y cuarenta. Quiero cancelar el servicio si no lo arreglan hoy».
3. Repite la frase hablando más rápido, con ruido de fondo (una radio, una canción) y, si puedes, imitando la voz de alguien con otro acento.
4. Prueba también números: «mi tarjeta termina en cuatro cuatro uno siete».

**Qué observar:** el texto aparece casi mientras hablas, y casi todas las palabras comunes salen bien. Los errores se concentran donde el capítulo dijo: nombres propios («Las Acacias» puede salir como «las acacias» o algo parecido), números (a veces escribe «4417», a veces «cuatro cuatro uno siete») y frases dichas con ruido o muy rápido. Ahora imagina buscar «cancelar» en miles de transcripciones con esos errores: por eso la analítica busca también variantes («dar de baja», «cancelación») y por eso sus resultados se miran como tendencias, no como verdades exactas de cada llamada. Fíjate también en que esta demostración manda tu audio a los servidores de Google: un centro de contacto debe saber dónde se procesan las grabaciones de sus clientes.

## Pausar la grabación cuando se dicta una tarjeta y otros cuidados

Grabar todo tiene una excepción importante: los datos de las tarjetas de pago. Si un cliente de Fibra Ejemplo paga su factura por teléfono y dicta el número completo de su tarjeta, la fecha de vencimiento y el código de seguridad de tres dígitos, y todo eso queda en una grabación, esa grabación se vuelve un botín. Cualquiera con acceso a ella podría usar la tarjeta.

Las reglas de la industria de tarjetas lo prohíben. La norma **PCI DSS** (*Payment Card Industry Data Security Standard*, norma de seguridad de datos de la industria de tarjetas de pago), que publica el consejo creado por las grandes marcas de tarjetas, dice que el código de seguridad no se puede guardar después de autorizar el pago, ni siquiera cifrado, y eso incluye las grabaciones. Toda empresa que acepta tarjetas debe cumplirla. Hay tres formas de lograrlo:

- **Pausar a mano** (*pause and resume*): el agente aprieta «pausar grabación» antes de pedir la tarjeta y «reanudar» después. Es simple, pero depende de que el agente no se olvide, y los olvidos pasan.
- **Pausar automáticamente**: el escritorio pausa la grabación solo cuando el agente abre la pantalla de pago y la reanuda al cerrarla. Elimina el olvido, pero el agente sigue oyendo los números.
- **Capturar por tonos con enmascaramiento** (*DTMF masking*): el cliente teclea los números en su teléfono en lugar de dictarlos. Un sistema intermedio captura los tonos (los mismos **DTMF**, *Dual-Tone Multi-Frequency*, tonos de doble frecuencia, que usa el IVR del [capítulo 4](https://aaramirez.github.io/call-center/04-ivr.html)), se los manda directo al procesador de pagos y, hacia el agente y hacia el grabador, los reemplaza por un tono plano igual para todas las teclas. El agente ve en su pantalla «tarjeta recibida» y «pago aprobado», pero nunca oye ni ve los números. Es la opción más segura, porque saca al agente y a la grabación del alcance de los datos de la tarjeta.

La llamada de Patricia es un buen ejemplo de lo contrario: para **bloquear** una tarjeta no hace falta el número completo. Gabriel ve en su ficha las tarjetas de Patricia y le confirma la que termina en 4417. Si algún día un agente le pidiera el número completo o el código de seguridad para «verificar», eso sería un error crítico, y una señal de alerta: es exactamente lo que piden los estafadores, como cuenta el [capítulo 13](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html).

*Diagrama: **Un pago por teléfono con enmascaramiento de tonos.** Cinco participantes: el cliente, el sistema de enmascaramiento, el agente, el grabador y el procesador de pagos; el tiempo corre hacia abajo. ① El agente abre la pantalla de pago y el escritorio avisa al sistema de enmascaramiento. ② El cliente teclea los números de su tarjeta. ③ El sistema manda los dígitos directo al procesador de pagos. ④ Hacia el agente y el grabador, cada tecla suena como el mismo tono plano. ⑤ El procesador aprueba el pago. ⑥ El agente ve «pago aprobado» y sigue la conversación. A la derecha, qué quedó en la grabación: la conversación, con los tonos planos y sin un solo dígito de la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html#07-diagrama-5))

Hay otros cuidados con las grabaciones que el capítulo 13 desarrolla: no dejar en la grabación las claves que el cliente dice en voz alta, ocultar datos sensibles en las transcripciones de la analítica (muchas plataformas reemplazan solas los números de tarjeta y de documento por asteriscos) y limitar quién puede descargar una grabación.

> **Un caso real.** Un centro de contacto de la región cobraba facturas por teléfono con pausa manual de la grabación. En una revisión de cumplimiento, el equipo de calidad usó la analítica de voz para buscar secuencias de dieciséis números dichos en voz alta en un mes de grabaciones. Encontró cientos: agentes que olvidaban pausar o que reanudaban antes de tiempo. El centro borró esos fragmentos, cambió a la captura por tonos con enmascaramiento y dejó la búsqueda de números como una alerta permanente de la analítica. Lo que una muestra de veinte llamadas por agente nunca habría encontrado, lo encontró escuchar todas.

> **En la práctica.** Cuando escuches tus propias llamadas en una retroalimentación, pide escuchar también una que te haya salido bien: se aprende tanto de lo que funciona como de lo que no. Si eres evaluador, antes de poner un error crítico, pregúntate si la pauta lo define así o si es tu criterio; si dudas, llévalo a la próxima calibración. Y si en una grabación oyes un número de tarjeta completo, avísalo: no es un problema del agente, es un agujero del proceso.

Paula terminó la mañana con dos hallazgos. La llamada de Lucía con Héctor fue un buen ejemplo para mostrar en la próxima formación: usó la pantalla, confirmó con su supervisora lo que no sabía y no pidió reinicios inútiles. La de la vecina de la manzana 7 tuvo el error contrario, y la analítica mostró que no fue la única: ese lunes, decenas de llamadas de la zona incluyeron «apague y prenda el equipo» durante la falla masiva. El guion de fallas masivas ya está en revisión.

### Pruébate

- **¿Por qué conviene grabar en dos canales y no en uno mezclado?**
  Respuesta: Porque con dos canales se sabe quién dijo qué: se mide cuánto habló cada uno, los silencios y las interrupciones, y la analítica clasifica mejor lo que dijo el cliente y lo que dijo el agente.
- **¿Qué es un error crítico en una pauta de calidad?**
  Respuesta: Una falta grave que deja la nota de la llamada en cero aunque el resto esté bien, como dar datos de la cuenta sin verificar la identidad o maltratar al cliente.
- **¿Qué diferencia hay entre escuchar, susurrar e intervenir?**
  Respuesta: Al escuchar, la supervisora oye a los dos y nadie la oye; al susurrar, solo el agente la oye; al intervenir, los tres se oyen.
- **Dos evaluadores califican la misma llamada con 80 y 50 puntos. ¿Qué indica y qué se hace?**
  Respuesta: Que la evaluación no está calibrada: cada uno aplica su propio criterio. Se hace una sesión de calibración, se discuten las diferencias punto por punto y se escriben los acuerdos en la guía de la pauta.
- **¿Por qué la analítica de voz no reemplaza a la evaluación con pauta?**
  Respuesta: Porque mide patrones en todas las llamadas, pero no da retroalimentación ni entiende el contexto como una persona; las dos se complementan: la analítica dice qué llamadas escuchar y qué crece, la evaluación acompaña al agente.
- **¿Por qué la captura por tonos con enmascaramiento es más segura que pausar la grabación?**
  Respuesta: Porque ni el agente ni la grabación reciben los números de la tarjeta: los tonos van directo al procesador de pagos. Con la pausa, el agente igual oye los datos y la pausa depende de que nadie se olvide.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la tasa de error de palabras (WER) y cómo se usa para comparar sistemas de reconocimiento del habla?
   Pista: busca «word error rate WER reconocimiento de voz».
2. ¿Qué es el kappa de Cohen y por qué es mejor que el porcentaje de acuerdo para medir si dos evaluadores coinciden?
   Pista: busca «kappa de Cohen acuerdo entre evaluadores».
3. ¿Cuántas llamadas hay que evaluar para que la nota de calidad de un agente sea confiable, y qué dice la estadística sobre el tamaño de muestra?
   Pista: busca «tamaño de muestra proporción margen de error».
4. ¿Qué son los códecs Opus y G.729, y por qué ocupan menos que G.711?
   Pista: busca «códec de voz compresión Opus G.729 kbit/s».
5. ¿Qué dice la ley de tu país sobre grabar llamadas: basta con avisar o hay que pedir consentimiento?
   Pista: busca la ley de protección de datos de tu país y «grabación de llamadas».

### Para saber más

- [RFC 7866: SIPREC, el protocolo de grabación sobre SIP (inglés)](https://www.rfc-editor.org/rfc/rfc7866) · norma
- [PCI Security Standards Council: la norma PCI DSS y sus guías (inglés)](https://www.pcisecuritystandards.org/) · norma
- [ChanSpy en Asterisk: escuchar, susurrar e intervenir (inglés)](https://docs.asterisk.org/Asterisk_22_Documentation/API_Documentation/Dialplan_Applications/ChanSpy/) · referencia
- [Reconocimiento del habla (Wikipedia)](https://es.wikipedia.org/wiki/Reconocimiento_del_habla) · lectura
- [Protección de datos: el curso completo](https://aaramirez.github.io/proteccion-de-datos/temario.html) · curso
