---
titulo: "El IVR: el menú que contesta primero"
curso: "Cómo funciona un call center"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/call-center/04-ivr.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El IVR: el menú que contesta primero

*Antes que cualquier persona, a casi todas las llamadas las contesta un menú. Bien hecho, reconoce al cliente, le resuelve lo simple y le avisa de una falla antes de que la cuente; mal hecho, es un laberinto. Este capítulo muestra cómo funciona, cómo se diseña y cómo se mide.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/04-ivr.html.

A las 9:00:04 del lunes, la central de Contacto Uno entrega la llamada de Héctor al menú automático de Fibra Ejemplo. En los siguientes dos segundos, sin que Héctor haga nada, ese menú hace tres cosas: busca su número en la base de clientes, encuentra que vive en la casa 118 de Las Acacias y pregunta si hay alguna falla abierta en su zona. La respuesta es sí: un cable cortado desde las 8:40. Así que lo primero que oye Héctor después del saludo no es «para facturación, marque 1», sino «detectamos una falla que afecta el servicio en su zona».

Ese menú es el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva): el sistema que contesta las llamadas, habla con grabaciones o con voz sintética y entiende lo que el cliente marca en el teclado o lo que dice. Es la pieza del centro de contacto que más clientes tocan (casi todos pasan por ella) y la que más quejas recibe. Este capítulo explica cómo funciona, cómo se diseña un árbol de opciones que no desespere, qué se puede resolver sin un agente, cómo identifica al cliente, cómo consulta los sistemas de la empresa y cómo se mide si ayuda o estorba.

## La analogía del recepcionista que pregunta antes de pasar la llamada

> **Imagínalo así.** Piensa en el recepcionista de un consultorio médico grande. Cuando llamas, no te pasa con un médico cualquiera: primero pregunta tu nombre y busca tu ficha, después pregunta para qué llamas. Si es para confirmar una cita, lo resuelve él mismo en un minuto. Si es una urgencia, te pasa de inmediato. Si es una consulta con un especialista, te pasa con la secretaria de esa especialidad y le cuenta quién eres. Y si hoy el cardiólogo no vino, te lo dice antes de que expliques tu caso. Un buen recepcionista te ahorra tiempo; uno malo te hace repetir todo tres veces y te deja esperando con la persona equivocada.

El IVR es ese recepcionista, con cuatro trabajos:

1. **Saludar e informar**: decir con quién hablas, avisar que la llamada se graba y, cuando corresponde, dar un aviso importante.
2. **Identificar** al cliente: con el número desde el que llama, con su documento o con una clave.
3. **Resolver lo simple** sin agente: consultar un saldo, pedir una copia de la factura, bloquear una tarjeta. A esto se le llama **autoservicio** (*self-service*).
4. **Enrutar** lo demás: averiguar qué necesita el cliente y entregar la llamada a la cola correcta del **ACD** (*Automatic Call Distribution*, distribución automática de llamadas), con todo lo que averiguó.

Por dentro, un IVR es un programa que ejecuta un **flujo** (*call flow*): una secuencia de pasos como «reproducir este mensaje», «esperar un dígito», «consultar este sistema», «si la respuesta es tal, ir a este paso». Los primeros IVR se programaban en lenguajes propios de cada fabricante. Luego llegó **VoiceXML** (*Voice Extensible Markup Language*, lenguaje extensible de marcado para voz), un estándar del **W3C** (*World Wide Web Consortium*, el consorcio que define los estándares de la web) para escribir diálogos de voz con etiquetas, parecido a una página web que se escucha en lugar de verse. Hoy, en la mayoría de las plataformas del mercado, el flujo se arma en un editor gráfico, arrastrando cajas y uniéndolas con flechas, y por dentro se guarda en un formato propio de cada producto.

*Diagrama: **Lo que hace un IVR con una llamada.** De izquierda a derecha, los cuatro trabajos como una cadena: saludar, identificar, resolver y enrutar. Debajo de cada uno, cómo lo hace con la llamada de Héctor y con la de Patricia. Saludar: «Fibra Ejemplo, esta llamada se graba» y «Banco Ejemplo, por su seguridad esta llamada se graba». Identificar: el número de Héctor basta; Patricia además marca su documento. Resolver: Héctor podría pedir el aviso por mensaje de texto (**SMS**, *Short Message Service*, servicio de mensajes cortos); Patricia podría bloquear la tarjeta con una tecla. Enrutar: los dos piden agente y llegan a su cola con lo que el IVR ya sabe. Abajo, la salida a una persona, que siempre tiene que existir.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-1))

## Menús por tonos (DTMF) y reconocimiento de voz

Un IVR entiende al cliente de dos formas: por las teclas que marca o por lo que dice.

### Los tonos del teclado

Cuando aprietas una tecla del teléfono durante una llamada, el teléfono no manda el número «1»: manda un sonido. Ese sonido es la suma de dos tonos puros, uno grave y uno agudo, elegidos de forma que nunca se confundan con la voz humana. El sistema se llama **DTMF** (*Dual-Tone Multi-Frequency*, multifrecuencia de doble tono), lo normaliza la **UIT-T** (*ITU-T*, el sector de normalización de la Unión Internacional de Telecomunicaciones) en la recomendación Q.23 y viene de los años sesenta, cuando reemplazó a los teléfonos de disco.

El teclado se organiza en una cuadrícula. Cada fila tiene su tono grave y cada columna su tono agudo:

|  | 1.209 Hz | 1.336 Hz | 1.477 Hz | 1.633 Hz |
|---|---|---|---|---|
| **697 Hz** | 1 | 2 | 3 | A |
| **770 Hz** | 4 | 5 | 6 | B |
| **852 Hz** | 7 | 8 | 9 | C |
| **941 Hz** | * | 0 | # | D |

El 5, por ejemplo, suena como 770 Hz y 1.336 Hz a la vez. La cuarta columna (A, B, C y D) existe en la norma pero casi ningún teléfono la trae. El IVR escucha la llamada, detecta qué par de tonos sonó y sabe qué tecla se apretó.

*Diagrama: **El teclado DTMF.** Una cuadrícula de cuatro filas y cuatro columnas. A la izquierda de cada fila, su frecuencia grave: 697, 770, 852 y 941 Hz. Arriba de cada columna, su frecuencia aguda: 1.209, 1.336, 1.477 y 1.633 Hz. Cada tecla está en el cruce de una fila y una columna, y su sonido es la suma de esas dos frecuencias. Resaltado, el 0 que marcan Héctor y Patricia para pedir una persona (941 + 1.336 Hz). A la derecha, por qué el 8 suena parecido: comparte la columna y cambia la fila. La cuarta columna aparece atenuada porque casi ningún teléfono la tiene.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-2))

En la telefonía clásica, esos tonos viajaban como cualquier sonido. En la voz sobre **IP** (*Internet Protocol*, protocolo de Internet: el sistema de direcciones y paquetes con que viajan los datos) aparece un problema: muchos **códecs** (*codecs*, codificadores-decodificadores: los programas que convierten la voz en números y de vuelta) comprimen la voz con trucos pensados para el habla, y un tono puro puede llegar deformado. Por eso, en las troncales **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) los dígitos suelen viajar aparte de la voz, como pequeños paquetes **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real) que dicen «se apretó el 5 durante 120 milisegundos», definidos en la **RFC** 4733 (*Request for Comments*, petición de comentarios: el nombre con que se publican las normas de Internet; reemplazó a la [RFC 2833](https://www.rfc-editor.org/rfc/rfc2833)). Otra forma, menos común, es mandarlos como mensajes de señalización SIP aparte. Si el operador manda los dígitos de una forma y la central espera otra, el IVR no oye las teclas: es una de las fallas clásicas cuando se conecta una troncal nueva.

*Diagrama: **Cómo viajan los dígitos como eventos.** Tres participantes: Héctor, la pasarela de voz de su operador y el IVR de Fibra Ejemplo. ① y ② Al armar la llamada, el operador manda el **INVITE** (el mensaje SIP que pide abrir la llamada) y ofrece los dígitos como eventos con el tipo 101; el IVR contesta **200 OK** («contestó») aceptando el mismo tipo. ③ La voz viaja aparte, en paquetes RTP de tipo 0. ④ Héctor aprieta la tecla 0. ⑤ El operador manda tres paquetes de evento con el número 0 y una duración que crece (160, 320, 480); el último lleva la marca de fin (el de fin se reenvía tres veces por seguridad). ⑥ El IVR entiende que se apretó el 0 y pide un agente. A la derecha, los campos de un evento. Abajo, qué pasa si los dos lados no se ponen de acuerdo en ① y ②.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-7))

### Práctica (en la terminal): Fabrica los tonos de una tecla

Vas a generar con Python un archivo de audio con los tonos DTMF de «0800» y escucharlo. Así compruebas que cada tecla es la suma de dos frecuencias. Necesitas Python 3 (no hace falta instalar nada más). Guarda este programa como `dtmf.py`:

```
import math, struct, wave

FILAS = {"1": 697, "2": 697, "3": 697, "A": 697,
         "4": 770, "5": 770, "6": 770, "B": 770,
         "7": 852, "8": 852, "9": 852, "C": 852,
         "*": 941, "0": 941, "#": 941, "D": 941}
COLUMNAS = {"1": 1209, "4": 1209, "7": 1209, "*": 1209,
            "2": 1336, "5": 1336, "8": 1336, "0": 1336,
            "3": 1477, "6": 1477, "9": 1477, "#": 1477,
            "A": 1633, "B": 1633, "C": 1633, "D": 1633}
MUESTRAS = 8000          # muestras por segundo, como la telefonía
TECLAS = "0800"          # cambia aquí lo que quieres "marcar"

muestras = []
for tecla in TECLAS:
    f1, f2 = FILAS[tecla], COLUMNAS[tecla]
    print(f"tecla {tecla}: {f1} Hz + {f2} Hz")
    for n in range(int(MUESTRAS * 0.2)):      # 200 ms de tono
        t = n / MUESTRAS
        muestras.append(0.4 * math.sin(2 * math.pi * f1 * t) + 0.4 * math.sin(2 * math.pi * f2 * t))
    muestras += [0.0] * int(MUESTRAS * 0.1)   # 100 ms de silencio

with wave.open("dtmf.wav", "wb") as w:
    w.setnchannels(1); w.setsampwidth(2); w.setframerate(MUESTRAS)
    w.writeframes(b"".join(struct.pack("<h", int(x * 32767)) for x in muestras))
print("listo: dtmf.wav")
```

Después ejecútalo en la carpeta donde lo guardaste:

```
# Windows
python dtmf.py
start dtmf.wav

# macOS
python3 dtmf.py
open dtmf.wav

# Linux
python3 dtmf.py
xdg-open dtmf.wav
```

1. Mira lo que imprime: cada tecla con sus dos frecuencias.
2. Escucha el archivo: cuatro pitidos cortos.
3. Cambia `TECLAS = "0800"` por tu número de documento o por `"0"`, vuelve a ejecutarlo y escucha la diferencia.

**Qué observar:** el 0 y el 8 comparten la frecuencia aguda (1.336 Hz, la columna del medio) y se distinguen solo por la grave: 941 Hz el 0 y 852 Hz el 8. Por eso suenan parecidos pero no iguales. Es exactamente lo que el IVR tiene que separar. El archivo usa 8.000 muestras por segundo, la misma frecuencia de muestreo de la telefonía y del códec G.711.

### El reconocimiento de voz

La otra forma de entender al cliente es escucharlo. El **reconocimiento automático del habla** (*Automatic Speech Recognition*, ASR) convierte la voz en texto. Hay dos estilos:

- **Diálogo dirigido** (*directed dialog*): el IVR ofrece palabras concretas. «Diga "factura", "soporte" o "ventas".» El sistema solo tiene que distinguir entre unas pocas palabras, definidas en una **gramática** (*grammar*), la lista de lo que el IVR espera oír; el W3C tiene una norma para escribirlas, **SRGS** (*Speech Recognition Grammar Specification*, especificación de gramáticas de reconocimiento de voz). Es robusto y barato.
- **Lenguaje natural** (*natural language*): el IVR pregunta «¿en qué lo puedo ayudar?» y el cliente contesta como quiera: «me cobraron dos veces este mes». Además de convertir la voz en texto, hay que entender la intención, con **comprensión del lenguaje natural** (*Natural Language Understanding*, NLU). Es más cómodo para el cliente, pero falla más con ruido, acentos o frases largas, y cuesta más.

La voz que habla puede ser una grabación de un locutor o voz sintética, generada por **TTS** (*Text-to-Speech*, texto a voz). Las grabaciones suenan mejor, pero no sirven para datos que cambian: un saldo, una fecha, la hora estimada de reparación de una falla. Para eso se usa TTS, o grabaciones de números y palabras sueltas que se encadenan.

Una función que el cliente agradece es la **interrupción** (*barge-in*): poder apretar la tecla o decir la opción sin esperar a que termine el mensaje. Héctor, que ya llamó otras veces, puede marcar 0 apenas empieza el aviso.

### Práctica (en la terminal): Mira los dígitos dentro de una llamada SIP

Vas a abrir una captura pública de ejemplo, publicada por el proyecto Wireshark, de una llamada SIP en la que alguien marca dígitos, y ver cómo viajan como mensajes aparte de la voz ([RFC 2833](https://www.rfc-editor.org/rfc/rfc2833), el antecesor de la [RFC 4733](https://www.rfc-editor.org/rfc/rfc4733)). No llamas a nadie: solo miras paquetes grabados. Necesitas Wireshark.

```
# Windows (PowerShell)
curl.exe -L -o SIP_DTMF2.cap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/SIP_DTMF2.cap

# macOS y Linux
curl -L -o SIP_DTMF2.cap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/SIP_DTMF2.cap
```

1. Abre el archivo en Wireshark y escribe `rtpevent` en la barra de filtro.
2. Haz clic en uno de los paquetes y despliega *[RFC 2833](https://www.rfc-editor.org/rfc/rfc2833) RTP Event*: verás el campo *Event ID* con el dígito y la duración.
3. Ve a *Telephony* → *VoIP Calls*, elige la llamada que se completó y aprieta *Flow Sequence*.

**Qué observar:** los dígitos no viajan como sonido sino como paquetes pequeños, con un número de evento (del 0 al 9; el 10 es el asterisco y el 11 la almohadilla) y una duración que crece mientras la tecla sigue apretada. En esta captura se marcan, en orden, el 6, 7, 8, 9, 1, 2 y 3. En el diagrama de la llamada también verás que la central de la captura recibe la llamada y abre otra hacia el teléfono de destino: es el trabajo de la central del capítulo anterior. La captura incluye antes un intento rechazado con `603 Decline`.

## Diseñar el árbol: pocas opciones, lo frecuente primero y siempre una salida a un agente

El conjunto de menús de un IVR se dibuja como un árbol: el menú principal arriba, y cada opción abre un submenú o termina en un destino. Diseñarlo bien es más difícil de lo que parece, porque el cliente no ve el árbol: lo escucha, una opción por vez, y tiene que recordar las anteriores mientras oye las siguientes.

Las reglas que más se repiten en las guías de diseño son estas:

- **Pocas opciones por menú.** Entre tres y cinco. Con siete, el cliente olvida la primera cuando oye la última y vuelve a escuchar el menú.
- **Lo frecuente primero.** Si el 38 % de las llamadas de Fibra Ejemplo son por falta de servicio, esa opción va en el 1. Cada posición más abajo le cuesta unos segundos a cada cliente que la elige.
- **Pocos niveles.** Dos niveles, como mucho tres. Cada nivel es otra ronda de escuchar y elegir.
- **La acción antes del número.** «Para soporte técnico, marque 1» se entiende mejor que «marque 1 para soporte técnico»: el cliente decide cuando oye el tema, no antes.
- **Siempre una salida a una persona.** Una tecla (en muchos países, el 0) para hablar con un agente, en todos los menús. Un IVR sin salida es una trampa y genera clientes furiosos.
- **No preguntar lo que ya se sabe.** Si el IVR reconoció el número, no debe pedir el documento para una consulta simple. Y lo que el cliente marcó debe llegar al agente.
- **Mensajes cortos y sin publicidad al inicio.** Cada segundo de promoción antes del menú lo pagan todos los que llaman, y casi nadie lo escucha.
- **Repetir y volver.** Una tecla para repetir el menú (a menudo el asterisco) y otra para volver al anterior.

*Diagrama: **Dos árboles para la misma empresa.** A la izquierda, un árbol mal diseñado para Fibra Ejemplo: un mensaje promocional, siete opciones en el primer nivel en orden alfabético, «sin servicio» en el sexto lugar y escondido en un submenú técnico, y sin salida a un agente. A la derecha, el árbol bien diseñado: aviso de falla solo si hay una en la zona, cuatro opciones con «sin servicio» en el 1, un submenú corto para lo menos frecuente y el 0 para un agente en todos los niveles. Debajo de cada árbol, cuántos segundos tarda en promedio un cliente en llegar a su destino.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-3))

Armar un árbol es una cuestión de cuentas: cuántos clientes eligen cada opción y cuántos segundos les cuesta llegar. Pruébalo con los motivos de llamada de Fibra Ejemplo y de Banco Ejemplo.

> **Laboratorio interactivo: Arma un IVR**
>
> Elige la empresa, ordena las opciones del menú principal con las flechas, manda las menos frecuentes a un submenú y decide si el IVR reconoce el número, si pone publicidad al inicio y si ofrece el 0 para un agente. Después elige un motivo y haz la llamada simulada: mira cuántos pasos y segundos tarda cada motivo y el promedio de todos.
>
> Supuestos: saludo de 6 s; la publicidad, si se activa, dura 15 s; cada opción del menú se anuncia en 3,5 s y el cliente marca al oír la suya; el aviso del 0 dura 2,5 s; entrar a un submenú suma 2 s. Sin reconocer el número, Fibra Ejemplo pide el número de cliente (15 s); el banco siempre pide el documento (12 s) y, sin reconocer el número, también una clave (12 s más). Con más de cinco opciones, cada opción de más hace que un 6 % de los clientes elija mal y vuelva a escuchar el menú. Los porcentajes de motivos son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/call-center/04-ivr.html#04-lab-1

## Autoservicio: saldo, estado del servicio, segunda vía de factura y bloqueo de tarjeta sin agente

El autoservicio es la parte del IVR que resuelve sin agente. Bien elegido, le ahorra la espera al cliente y un agente al centro. Lo típico es esto:

**En el operador**, consultar el saldo y la fecha de vencimiento, pedir que la factura llegue por correo o por mensaje (lo que en el oficio se llama una **segunda vía** de la factura), reportar un pago, conocer el estado del servicio y de una falla, reiniciar el equipo de la casa a distancia, o agendar una visita técnica en un horario libre.

**En el banco**, consultar saldos y últimos movimientos, bloquear una tarjeta perdida o robada, activar una tarjeta nueva, cambiar la clave telefónica o avisar de un viaje.

Cada una de esas opciones es, por dentro, una consulta o una orden a un sistema del negocio. El IVR no sabe el saldo: lo pregunta al sistema de facturación. No bloquea la tarjeta: se lo pide al sistema que administra las tarjetas, que en muchos bancos es de un **procesador de tarjetas** externo (el curso [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html) lo explica). Esas preguntas viajan casi siempre como llamadas a una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones), un servicio web que recibe un pedido con datos («bloquear la tarjeta terminada en 4417 de la clienta con tal documento») y devuelve una respuesta («bloqueada a las 22:41:05, número de operación tal»).

Eso tiene dos consecuencias prácticas. La primera: el autoservicio solo es tan bueno como sus integraciones. Si el sistema de facturación tarda ocho segundos en contestar, el cliente oye ocho segundos de silencio. Por eso los flujos ponen un **tiempo de espera máximo** (*timeout*): si el sistema no contesta en dos o tres segundos, el IVR sigue sin ese dato, por ejemplo pasando al menú normal. La segunda: el autoservicio tiene que terminar con una confirmación clara («su tarjeta terminada en 4417 quedó bloqueada; el número de operación es…»), porque el cliente que cuelga con dudas vuelve a llamar.

Patricia tuvo el bloqueo a una tecla: el IVR la había identificado y la tarjeta 4417 era la única de crédito a su nombre. Eligió hablar con alguien, y es una decisión que el diseño tiene que respetar: el autoservicio se ofrece, no se impone. Lo que sí podría haber hecho el IVR es bloquear primero y ofrecer después el agente («su tarjeta quedó bloqueada; si desea revisar sus movimientos con un asesor, marque 0»), y muchos bancos lo hacen así porque cada segundo con la tarjeta activa es un riesgo.

## Identificar al cliente: número que llama, documento, clave y biometría de voz

Antes de dar un saldo o bloquear una tarjeta, el IVR tiene que saber con quién habla, y con cuánta seguridad. Hay varias formas, de menos a más confiables:

- **El número que llama**, que el centro recibe como **ANI** (*Automatic Number Identification*, identificación automática del número). Si coincide con el registrado en la ficha, es una buena pista. Pero el número se puede falsificar, y un celular robado llama con el número de su dueño.
- **Algo que el cliente sabe y marca**: el número de documento, de cliente o de cuenta. Mejor, pero muchas veces otras personas también lo saben.
- **Una clave telefónica** (*Personal Identification Number*, PIN, número de identificación personal): un número secreto que el cliente eligió para el canal telefónico.
- **Un código de un solo uso** (*One-Time Password*, OTP): el IVR manda un código por mensaje de texto o a la aplicación del banco y el cliente lo marca. Comprueba que tiene en la mano su celular registrado.
- **La biometría de voz** (*voice biometrics*): el sistema compara la voz del cliente con una huella de voz que grabó antes. Puede ser activa (el cliente repite una frase) o pasiva (el sistema analiza la voz mientras habla). Hoy tiene un límite serio: las voces clonadas con inteligencia artificial pueden engañar a sistemas que no se diseñaron para detectarlas. El capítulo [Seguridad y continuidad](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html) vuelve sobre esto.

La clave del diseño es que **cada operación pide el nivel que necesita**. Consultar el estado de una falla en el barrio no necesita más que el número que llama. Bloquear una tarjeta es una operación que protege al cliente: si un estafador la bloquea, el daño es una molestia, no un robo, así que muchos bancos la permiten con una identificación básica. Desbloquearla, cambiar la dirección de envío de una tarjeta nueva o hacer una transferencia sí exigen un nivel alto. Pedir el nivel máximo para todo frustra a los clientes; pedir el mínimo para todo abre la puerta a los estafadores.

*Diagrama: **Escalones de identificación.** Una escalera de cuatro peldaños. Abajo, el número que llama; luego, número más documento; luego, más clave telefónica o código de un solo uso; arriba, más biometría de voz o una verificación con un agente. Al lado de cada peldaño, qué operaciones habilita: consultar el estado de una falla; ver el saldo y bloquear una tarjeta; ver movimientos detallados y activar una tarjeta; desbloquear, cambiar datos y hacer transferencias. Héctor se queda en el primer peldaño; Patricia sube al segundo, que alcanza para bloquear.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-4))

Lo que el IVR averiguó no se pierde. Cuando la llamada pasa al agente, viaja con ella el resultado: «identificada con número y documento». Así Gabriel no vuelve a preguntar lo mismo y sabe que, si Patricia quisiera algo de un nivel más alto, tendría que pedirle un dato más.

## El IVR que consulta sistemas: avisar de una falla masiva antes de que el cliente la cuente

La llamada de Héctor muestra el IVR más útil que puede tener un operador: el que sabe de la falla antes de que el cliente la cuente.

Funciona así. A las 8:40 la red de Fibra Ejemplo detecta que dejaron de responder todas las **ONT** (*Optical Network Terminal*, terminal óptico de red, el equipo de fibra que está dentro de cada casa) de las manzanas 7 y 8 de Las Acacias. El centro de operaciones abre un **incidente masivo** con la zona afectada y una hora estimada de reparación. Ese incidente queda en un sistema que el IVR puede consultar. Desde ese momento, cada llamada que entra pasa por estos pasos:

1. El IVR toma el número que llama y pregunta al **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente, donde vive la ficha) de quién es y dónde vive.
2. Con la dirección, pregunta al sistema de incidentes si hay una falla abierta en esa zona.
3. Si la hay, arma el mensaje con los datos del incidente: desde qué hora, qué se sabe y cuándo se estima volver. La parte fija es una grabación y la hora, TTS.
4. Ofrece las salidas: recibir un aviso por mensaje cuando vuelva el servicio, o hablar con un agente.
5. Si el cliente pide el aviso, el IVR lo registra en el incidente y se despide. Si pide un agente, pasa la llamada con una marca: «escuchó el aviso de falla».

Todo eso tarda unos dos segundos antes del mensaje, si los sistemas contestan rápido. Si no, el tiempo de espera máximo manda la llamada al menú normal: es mejor un menú genérico que un silencio.

*Diagrama: **El aviso de falla, paso a paso.** Cinco participantes: Héctor, el IVR, el CRM, el sistema de incidentes y el ACD. ① La llamada llega con el número de Héctor. ② El IVR pregunta al CRM y recibe «casa 118, manzana 8». ③ Pregunta al sistema de incidentes y recibe «falla desde las 8:40, reparación estimada antes de las 13:00». ④ Le da el aviso a Héctor con las dos salidas. ⑤ Si marca 1, el IVR lo anota para el aviso por SMS y se despide: la llamada se resolvió sin agente. ⑥ Si marca 0, como hizo Héctor, la llamada pasa al ACD con la marca «escuchó el aviso». A la derecha, cuánto tarda cada fase y el tiempo de espera máximo si un sistema no contesta.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-5))

El beneficio se mide en llamadas. Un cliente que recibe el aviso y cuelga satisfecho es una llamada que no ocupa a un agente. Y el agente que atiende a los que igual piden hablar empieza la conversación sabiendo qué pasa, como Lucía con Héctor. En una falla chica como la de las manzanas 7 y 8, con una docena de clientes afectados, la diferencia apenas se nota en la cola. En una falla grande, que deja sin servicio a miles, la diferencia entre tener el aviso y no tenerlo puede ser el doble de agentes. Pruébalo.

> **Laboratorio interactivo: Aviso de falla masiva**
>
> Elige qué se cae en la red de Fibra Ejemplo, cuántos de los clientes afectados llaman en la primera hora y si el IVR da el aviso. Mira cuántas llamadas por hora entran, cuántas se resuelven en el IVR, cuántas llegan a la cola y cuántos agentes harían falta para atenderlas al 80/20.
>
> Supuestos: sin ninguna falla, a la cola de Fibra Ejemplo llegarían unas 419 llamadas por hora el lunes a las 9:00; con el cable cortado de las manzanas 7 y 8 son las 420 del curso, y hay 43 agentes programados. El IVR reconoce el número del 90 % de quienes llaman; solo a ellos puede darles el aviso. El SMS suma 10 puntos a los que cuelgan. Los agentes necesarios salen de Erlang C con un AHT de 320 s y el objetivo de 80 % en 20 s.
>
> Se usa en la página: https://aaramirez.github.io/call-center/04-ivr.html#04-lab-2

## Medir el IVR: contención, abandono en el menú y salida a agente

Un IVR se mide con pocos números, y cada uno engaña si se mira solo.

**La contención** (*containment rate*) es el porcentaje de llamadas que terminan en el IVR sin pasar a un agente. Es el número que más se celebra, porque cada llamada contenida ahorra un agente. Pero esconde una trampa: un cliente que se cansa del menú y cuelga también cuenta como contenido. Por eso se distingue entre la **contención real**, cuando el cliente completó una operación de autoservicio (escuchó su saldo, bloqueó su tarjeta, pidió el aviso), y la **falsa contención**, cuando simplemente colgó.

**El abandono en el menú** (*IVR abandonment*) cuenta a los que cuelgan dentro del IVR sin completar nada. Se mira por punto del árbol: si muchos cuelgan en el mismo menú, ese menú está mal hecho.

**La salida a agente** (*opt-out* o *zero-out*) cuenta a los que piden un agente, y en qué momento. Si muchos marcan 0 apenas empieza el menú, el menú no ofrece lo que buscan o la gente ya aprendió que no sirve.

**El tiempo en el IVR** es cuánto tarda en promedio un cliente en llegar a su destino o terminar su operación.

**La llamada repetida** (*repeat call*) es la prueba de fuego: si el cliente vuelve a llamar en las siguientes 24 o 48 horas por lo mismo, la contención de la primera llamada fue falsa.

*Diagrama: **El embudo del IVR en una hora.** De arriba hacia abajo, una barra por etapa, más angosta cada vez. Entran 100 llamadas. Se resuelven en autoservicio y no vuelven a llamar: contención real. Cuelgan en el menú sin completar nada: abandono, que parece contención. Vuelven a llamar al día siguiente: falsa contención. Pasan a un agente: salida a agente, que se divide en quienes eligieron una opción y quienes marcaron 0 de entrada. Cada barra tiene su porcentaje y el nombre de la métrica que la mide.* ([ver el diagrama](https://aaramirez.github.io/call-center/04-ivr.html#04-diagrama-6))

Los centros que miden bien su IVR hacen **análisis de recorridos** (*path analysis*): siguen en los registros el camino exacto de cada llamada por el árbol (qué opciones eligió, dónde dudó, dónde colgó) y ajustan el diseño con eso, no con la intuición. Los datos salen de los mismos registros de la llamada que vimos en el capítulo anterior.

## Bots de voz con IA, en una línea

Los IVR más nuevos reemplazan el menú por un **bot de voz** (*voicebot*) con inteligencia artificial que conversa con el cliente en lenguaje natural, entiende pedidos complejos y resuelve más casos sin agente; cómo se diseñan, cómo se conectan a los sistemas y dónde fallan está en el curso [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un IVR con un menú de seis opciones y un mensaje promocional de quince segundos antes del menú. Cada vez que había una falla grande, la cola se desbordaba y la mitad de las llamadas eran de clientes de la zona afectada que solo querían saber qué pasaba. El operador hizo dos cambios: quitó la promoción y conectó el IVR al sistema de incidentes de la red para dar el aviso a los clientes de la zona, con la opción de recibir un mensaje cuando volviera el servicio. En la siguiente falla grande, más de la mitad de las llamadas de la zona terminaron en el aviso, y la cola de soporte siguió atendiendo a los demás clientes. La lección: la mejor opción de un IVR es la que el cliente no tiene que elegir, porque el sistema ya sabe por qué llama.

> **En la práctica.** Si tu área cambia algo que los clientes notan (un precio, un horario, una forma de pago, una promoción), pide que el IVR lo sepa el mismo día: un aviso corto al inicio para los clientes afectados ahorra cientos de llamadas. Y si te piden un mensaje para el IVR, escríbelo para el oído: frases cortas, la acción antes del número y nada de siglas. Léelo en voz alta antes de mandarlo.

La idea con la que cierra este capítulo es la que distingue un buen IVR de un laberinto: **el mejor IVR resuelve lo simple, identifica al cliente y pasa a una persona lo demás, sin perderse en el camino.**

### Pruébate

- **¿Cuáles son los cuatro trabajos de un IVR?**
  Respuesta: Saludar e informar, identificar al cliente, resolver lo simple con autoservicio y enrutar lo demás a la cola correcta con lo que averiguó.
- **¿Qué dos frecuencias suenan cuando se aprieta el 0 y por qué se usan dos?**
  Respuesta: 941 Hz y 1.336 Hz. Se usan dos tonos a la vez para que la combinación nunca se confunda con la voz humana.
- **¿Por qué en las troncales SIP los dígitos suelen viajar como mensajes aparte de la voz?**
  Respuesta: Porque los códecs que comprimen la voz pueden deformar los tonos puros; mandar el dígito como evento ([RFC 4733](https://www.rfc-editor.org/rfc/rfc4733)) asegura que llegue bien.
- **Nombra cuatro reglas para diseñar un buen árbol de IVR.**
  Respuesta: Pocas opciones por menú (tres a cinco), lo frecuente primero, pocos niveles, la acción antes del número, siempre una salida a un agente, no preguntar lo que ya se sabe y no poner publicidad al inicio.
- **¿Por qué muchos bancos permiten bloquear una tarjeta con una identificación básica pero piden más para desbloquearla?**
  Respuesta: Porque bloquear protege al cliente: si lo hace un estafador, el daño es una molestia. Desbloquear o cambiar datos puede facilitar un robo, así que exige un nivel alto.
- **¿Qué diferencia hay entre contención real y falsa contención?**
  Respuesta: En la contención real el cliente completó una operación en el IVR y no vuelve a llamar; en la falsa, colgó sin resolver o vuelve a llamar por lo mismo, aunque el reporte la cuente como contenida.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo detecta un IVR qué par de frecuencias sonó, y qué es el algoritmo de Goertzel?
   Pista: busca «Goertzel algorithm DTMF detection».
2. ¿Por qué los teléfonos de disco usaban pulsos y cómo convivieron con los de tonos durante décadas?
   Pista: busca «pulse dialing vs tone dialing historia».
3. ¿Qué dice la regulación de tu país sobre el tiempo máximo que un cliente puede estar en un menú antes de poder hablar con una persona?
   Pista: busca la norma de atención al usuario de tu regulador de telecomunicaciones o del supervisor bancario.
4. ¿Qué técnicas se usan para detectar voces sintéticas o clonadas en una llamada (*liveness detection*)?
   Pista: busca «voice biometrics deepfake detection liveness».
5. ¿Qué es la accesibilidad en un IVR y qué necesita una persona sorda o con dificultades de habla para usar el canal telefónico?
   Pista: busca «servicio de relevo telefónico» o «telephone relay service».

### Para saber más

- [Respuesta de voz interactiva (Wikipedia)](https://es.wikipedia.org/wiki/Respuesta_de_voz_interactiva) · lectura
- [Marcación por tonos (Wikipedia)](https://es.wikipedia.org/wiki/Marcaci%C3%B3n_por_tonos) · lectura
- [UIT-T Q.23: las frecuencias del teclado DTMF (inglés)](https://www.itu.int/rec/T-REC-Q.23) · norma
- [RFC 4733: los dígitos DTMF en paquetes RTP (inglés)](https://www.rfc-editor.org/rfc/rfc4733) · norma
- [VoiceXML 2.0, el estándar del W3C para diálogos de voz (inglés)](https://www.w3.org/TR/voicexml20/) · norma
- [Atención al cliente: canales, tickets y mesa de ayuda, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
