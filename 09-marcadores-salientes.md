---
titulo: "Marcadores salientes: llamar a los clientes sin abusar"
curso: "Cómo funciona un call center"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/call-center/09-marcadores-salientes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Marcadores salientes: llamar a los clientes sin abusar

*Hasta aquí el cliente llamaba. En las campañas salientes es al revés: el centro de contacto llama, y una máquina decide cuántos números marcar por cada agente libre. Este capítulo muestra cómo funcionan los marcadores, por qué a veces contestas y no hay nadie del otro lado, y qué reglas ponen los reguladores para que eso no se vuelva un abuso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/09-marcadores-salientes.html.

Miércoles, 18:10. En Contacto Uno, veinte agentes de la cola de Fibra Ejemplo terminaron de atender llamadas entrantes y pasan a una campaña distinta: llamar a los clientes que tienen la factura vencida antes de que el servicio se suspenda. Nadie marca a mano. En sus pantallas aparece, uno tras otro, el nombre del cliente que acaba de contestar, su deuda y un guion. Entre una conversación y la siguiente pasan unos pocos segundos.

Del otro lado de la línea, en una casa de Las Acacias, alguien contesta un número desconocido, dice «¿Hola?» y escucha silencio. Dos segundos después, un mensaje grabado: «Lo llamamos de parte de Fibra Ejemplo; por favor, comuníquese al 0800-555-0100». La llamada se corta. Esa persona acaba de recibir una **llamada abandonada por el marcador**, y es justo lo que este capítulo enseña a medir y a limitar.

## Para qué se llama: ventas, cobranza, retención, encuestas y avisos de servicio

Las llamadas que el centro de contacto hace hacia los clientes se llaman **salientes** (*outbound*), en contraste con las **entrantes** (*inbound*) de los capítulos anteriores. Contacto Uno hace varias clases de campañas salientes para sus dos clientes:

- **Cobranza** (*collections*). Para Fibra Ejemplo, recordar la factura vencida antes de la suspensión, la que vivió Marcos Ibáñez, de la casa 37, cuando su servicio quedó en 1 Mbps con el portal de pago. Para Banco Ejemplo, contactar a los clientes con cuotas atrasadas de la tarjeta.
- **Ventas** (*telesales*). Ofrecer el cambio de plan de 200 a 500 megas a los clientes que usan mucho su conexión, o una tarjeta nueva a los clientes del banco que cumplen ciertos requisitos.
- **Retención** (*retention*). Llamar al cliente que pidió la baja o que dejó de usar el servicio, con una oferta para que se quede.
- **Encuestas** (*surveys*). Preguntar cómo fue la atención o la visita técnica. Muchas son automáticas, sin agente.
- **Avisos de servicio**. Confirmar la visita de Jorge, el técnico, para mañana entre las 8:00 y las 12:00; avisar que la falla de la zona ya se reparó; o, en el banco, confirmar con el cliente una compra que el sistema antifraude marcó como sospechosa (el tema de [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html)).
- **Devoluciones de llamada**. Las que pidió el propio cliente desde la cola virtual del capítulo 5.

No todas son iguales a los ojos del cliente ni de la ley. Un aviso que el cliente pidió o espera (su visita técnica, su compra sospechosa) casi nunca molesta. Una llamada de ventas a alguien que nunca dio su número para eso es la que genera reclamos, y es la que las reglas de marcación regulan más.

> **Imagínalo así.** Imagina a un pescador en un muelle con dos manos libres para recoger peces y una sola caña. Pierde mucho tiempo esperando que algo pique. Si pone cinco cañas, casi siempre tendrá un pez para recoger, pero de vez en cuando pican tres a la vez y él solo puede atender dos: el tercero se escapa. Un marcador predictivo es ese pescador: tira más líneas que manos tiene, apostando a que no todas pican al mismo tiempo. Cuantas más cañas, menos espera él; pero más peces se escapan. Con las llamadas, el pez que se escapa es una persona que contestó y no encontró a nadie.

## Modos de marcación: vista previa, progresiva y predictiva

Un **marcador** (*dialer*) es el sistema que toma una lista de números, los marca por la troncal (capítulo 3) y entrega al agente las llamadas que contesta una persona. Hay tres modos principales, de menos a más agresivo:

**Vista previa** (*preview dialing*). El marcador le muestra al agente la ficha del cliente: nombre, deuda, historial, notas de la última llamada. El agente la lee, decide y aprieta «llamar». Es lento, porque el agente mira la pantalla mientras suena el teléfono y espera a ver si contestan, pero es el modo adecuado cuando la conversación es delicada o compleja: un cliente grande, una cobranza difícil o una venta de un producto financiero.

**Progresiva** (*progressive dialing*). Cuando un agente queda libre, el marcador marca un número para él, uno solo. Si contesta una persona, la conecta con ese agente; si no, marca el siguiente. Nunca hay una persona sin agente del otro lado, porque cada llamada tiene su agente reservado. Pero el agente espera mientras suena, y en una lista donde contesta una de cada cuatro llamadas, eso es mucho tiempo mirando la pantalla.

**Predictiva** (*predictive dialing*). El marcador marca **más números que agentes libres**, calculando que la mayoría no contestará. Usa estadísticas de la propia campaña (qué parte de las llamadas contesta una persona, cuánto suena el teléfono antes de que contesten, cuánto dura cada conversación) para predecir cuándo se va a liberar cada agente y lanzar las llamadas un poco antes. Cuando la predicción acierta, el agente termina una conversación y en dos o tres segundos ya tiene a la siguiente persona en línea. Cuando falla, contestan más personas que agentes libres, y las que sobran quedan sin nadie del otro lado.

Entre los dos últimos hay un modo intermedio que algunos sistemas llaman **marcación de potencia** (*power dialing*): un número fijo de llamadas por agente libre (dos, por ejemplo), sin predicción. Es más simple que el predictivo y más agresivo que el progresivo.

*Diagrama: **Una hora de un agente en tres modos de marcación.** Tres barras, una por modo, con una lista donde contesta una persona de cada cuatro llamadas. Cada barra reparte la hora del agente entre hablar con un cliente, leer la ficha, atender una contestadora y esperar (mientras suena o sin llamadas). En vista previa, la conversación ocupa la mitad de la hora y la otra mitad se va en leer fichas y esperar. En la progresiva desaparece la lectura, pero queda casi un tercio de espera. En la predictiva, la conversación pasa de las tres cuartas partes; a la derecha, en rojo, el precio: personas que contestaron y no encontraron agente. Debajo de cada barra, los contactos por hora y las llamadas abandonadas. Son los valores de una hora simulada en el laboratorio de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-diagrama-1))

La diferencia en productividad es grande. En una lista de cobranza donde contesta una persona de cada cuatro llamadas, un agente en modo progresivo puede pasar un tercio de su hora o más esperando; en modo predictivo, puede hablar con clientes alrededor del 75 al 80 % del tiempo. Por eso las campañas grandes usan el predictivo, y por eso los reguladores lo vigilan.

## Detectar contestadoras y la llamada que nadie atiende

Cuando el marcador lanza una llamada, la gran mayoría no termina en una conversación. Puede pasar que el número no exista, que esté ocupado, que suene sin respuesta, que conteste un buzón de voz o una contestadora, o que conteste un fax o un equipo. La parte del marcador que reconoce cada caso se llama **análisis del progreso de la llamada** (*call progress analysis*, CPA).

Con las troncales SIP, buena parte de ese análisis viene en los propios mensajes de **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión), el protocolo que establece las llamadas de voz sobre **IP** (*Internet Protocol*, protocolo de Internet) y que se explica en [Cómo funciona un telco, cap. 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html). La red responde con códigos numéricos: `180 Ringing` (está sonando), `486 Busy Here` (ocupado), `404 Not Found` (el número no existe), `480 Temporarily Unavailable` (no disponible) y `200 OK` (alguien o algo contestó). En las redes más viejas, esos casos se reconocían escuchando los tonos: el de ocupado, el de llamada en curso y los **tonos de información especial** (*special information tones*, SIT), las tres notas ascendentes que preceden a «el número que usted marcó no existe».

El caso difícil es el `200 OK`: dice que contestaron, pero no quién. Para saber si es una persona o una máquina, muchos marcadores usan la **detección de contestadoras** (*answering machine detection*, AMD). Escucha el primer segundo o dos de audio y aplica una regla simple: una persona suele decir algo corto («¿Hola?») y quedarse en silencio esperando; una contestadora suele hablar de corrido varios segundos («Hola, en este momento no puedo atenderte; deja tu mensaje después del tono…») o hacer sonar un pitido. Los sistemas modernos agregan modelos entrenados con miles de grabaciones.

La AMD tiene dos problemas que conviene entender:

1. **Tarda.** Para decidir necesita escuchar de uno a dos segundos. Durante ese tiempo, la persona que contestó oye silencio y a veces cuelga pensando que es una estafa.
2. **Se equivoca.** Si confunde a una persona con una contestadora (un **falso positivo**), la cuelga: la persona recibe una llamada muda. Si confunde una contestadora con una persona (un **falso negativo**), le pasa al agente un mensaje grabado y le hace perder unos segundos.

Por esas razones, algunos reguladores tratan con desconfianza la AMD y cuentan sus errores como llamadas abandonadas; muchos centros prefieren pasar todas las respuestas a un agente y que él marque «contestadora» con un botón.

*Diagrama: **Una llamada de un marcador predictivo, de la lista al agente.** Cinco participantes con su línea de vida: el marcador, la troncal SIP con la red, el teléfono del cliente, el detector de contestadoras y el ACD (*Automatic Call Distributor*, distribuidor automático de llamadas, capítulo 5) con los agentes; el tiempo corre hacia abajo. ① El marcador toma el siguiente número de la lista y lo marca con un INVITE, y el teléfono suena. ② La red responde 180: está sonando. Si en cambio responde 486 (ocupado) o 404 (no existe), o nadie contesta en 25 segundos, se anota el código de resultado y el número vuelve a la lista. ③ Si alguien o algo contesta, llega un 200 OK. ④ El audio de los primeros segundos pasa al detector. ⑤ Si decide «máquina», se deja un mensaje o se cuelga. ⑥ Si decide «persona», el ACD busca un agente: ⑦ si hay uno libre, conecta la llamada con la ficha en pantalla; ⑧ si no, en menos de dos segundos suena un mensaje grabado y la llamada cuenta como abandonada. A la derecha, las fases: marcar, clasificar y entregar.* ([ver el diagrama](https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-diagrama-2))

## Listas, intentos, horarios y la mejor hora para llamar

Una campaña empieza con una **lista** (*calling list*): los clientes a llamar, con sus números y los datos que necesita el agente. Para la campaña de cobranza preventiva, Fibra Ejemplo le entrega a Contacto Uno cada mañana un archivo con los clientes que tienen la factura vencida hace más de diez días; el marcador lo carga y, al final del día, devuelve otro archivo con el resultado de cada uno.

Ese resultado se registra con un **código de resultado** (*disposition code*): contacto con el titular, promesa de pago con fecha, ya pagó, número equivocado, no contesta, ocupado, contestadora, pidió no ser llamado. Los códigos alimentan dos decisiones del marcador: si el número vuelve a la lista y cuándo, y qué se reporta al cliente. Un buen conjunto de códigos es corto y no se presta a dudas; uno malo tiene treinta opciones y cada agente elige la que le queda más a mano.

Las **reglas de reintento** (*retry rules*) dicen qué hacer con cada resultado. Un ejemplo para la campaña de Fibra Ejemplo:

| Resultado | Qué hace el marcador |
|---|---|
| No contesta | Reintenta en 3 horas, en otra franja del día |
| Ocupado | Reintenta en 20 minutos |
| Contestadora | Reintenta mañana en otra franja; al tercer intento, deja un mensaje |
| Contacto, promesa de pago | Saca al cliente de la lista hasta la fecha prometida |
| Número equivocado | Lo saca y avisa a Fibra Ejemplo para corregir el dato |
| Pidió no ser llamado | Lo saca de esta y de todas las campañas, y lo agrega a la lista interna de no llamar |

Más intentos no siempre es mejor. Cada intento nuevo tiene menos probabilidad de éxito que el anterior (quien no contestó cuatro veces probablemente no va a contestar la quinta), y cada uno suma molestia y riesgo de reclamo. Por eso las campañas fijan un **máximo de intentos** por cliente y por día, y algunas leyes también.

La otra variable es **cuándo** llamar. Los datos de cualquier campaña muestran que la probabilidad de que conteste el titular cambia mucho con la hora: en una lista de clientes residenciales, a media mañana contesta poca gente y al final de la tarde, mucha más. Los marcadores modernos guardan, para cada cliente, a qué hora contestó otras veces, y lo llaman en su **mejor hora** (*best time to call*). Si la lista tiene clientes en zonas horarias distintas, el marcador usa la hora local del cliente, no la del centro de contacto.

*Diagrama: **El ciclo de una campaña saliente.** De izquierda a derecha: ① el cliente (Fibra Ejemplo o Banco Ejemplo) entrega la lista; ② se depura: se quitan los números de las listas de no llamar, los que no tienen consentimiento para ese tipo de llamada y los que ya se contactaron; ③ se define la estrategia: modo de marcación, ventana horaria, máximo de intentos y mejor hora; ④ el marcador llama; ⑤ cada llamada termina con un código de resultado; ⑥ las reglas de reintento devuelven los números pendientes a la lista y sacan a los que terminaron. Al final del día, ⑦ el informe vuelve al cliente. Una flecha punteada muestra que los que pidieron no ser llamados vuelven al paso 2 para todas las campañas futuras.* ([ver el diagrama](https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-diagrama-3))

## Llamadas abandonadas por el marcador: por qué molestan y cuánto se permite

Volvamos a la persona de Las Acacias que contestó y oyó silencio. Desde el lado del centro de contacto, fue un error de predicción: el marcador lanzó tres llamadas para dos agentes que estaban por liberarse, contestaron tres personas y una quedó sin agente. Desde el lado de la persona, fue algo peor: un número desconocido, silencio y un corte. Muchos lo viven como acoso, o temen que sea alguien comprobando si hay gente en casa.

A esa llamada se le dice **llamada abandonada** (*abandoned call*) y, cuando ni siquiera hay mensaje, **llamada muda** (*silent call*). La **tasa de abandono del marcador** es la parte de las llamadas contestadas por una persona que no se conectan con un agente a tiempo. Es la cifra que regulan muchos países, y conviene no confundirla con el abandono de las colas entrantes del capítulo 5, que es el cliente que cuelga mientras espera.

Dos ejemplos públicos muestran cómo se regula, y **cada país tiene sus propias reglas**: estos sirven para entender la lógica, no para aplicarlos en otro lugar.

- **Estados Unidos.** La **regla de ventas por telemercadeo** (*Telemarketing Sales Rule*, TSR) de la **FTC** (*Federal Trade Commission*, Comisión Federal de Comercio) considera abandonada una llamada que no se conecta con un representante en **dos segundos** desde que la persona termina de saludar. Ofrece un «puerto seguro» a quien cumpla todo esto: no abandonar más del **3 % de las llamadas contestadas por una persona**, medido en cada campaña o en cada período de 30 días; dejar sonar el teléfono al menos **15 segundos o cuatro timbres** antes de cortar una llamada no contestada; y, cuando no hay agente, reproducir en esos dos segundos un **mensaje grabado** con el nombre y el teléfono de la empresa.
- **Reino Unido.** **Ofcom** (*Office of Communications*, Oficina de Comunicaciones), el regulador de las comunicaciones, tiene una política contra el **uso indebido persistente** (*persistent misuse*) de las redes que pone un tope del **3 % de llamadas abandonadas** sobre las llamadas contestadas por personas, en cada campaña y en cada período de **24 horas**. Exige además un breve mensaje informativo con la identidad de quien llama, dejar sonar al menos **15 segundos**, no volver a llamar en **72 horas** a un número que recibió una llamada abandonada salvo que haya un agente garantizado, y estimar los errores de la AMD como abandonos.

En los dos casos el número es parecido, 3 %, pero el período de medición cambia todo: medir cada 24 horas obliga a vigilar el marcador todos los días; medir cada 30 días deja compensar un mal día con días buenos. Por eso un marcador predictivo serio tiene un **control de abandono** (*abandonment control*): mide en tiempo real la tasa de la campaña y baja la agresividad cuando se acerca al límite.

Mueve tú la agresividad del marcador y mira el equilibrio del pescador.

> **Laboratorio interactivo: Marcador predictivo**
>
> Elige el modo de marcación y, en el predictivo, mueve cuántas llamadas lanza el marcador por cada agente libre. Mira cuántos contactos logra cada agente por hora, cuánto tiempo espera y qué parte de las personas que contestaron quedó sin nadie del otro lado, comparada con el límite del 3 %. Activa la detección de contestadoras y mira qué gana y qué pierde.
>
> Simulación de una hora, segundo a segundo, con datos de ejemplo: el teléfono suena entre 6 y 25 segundos; un 20 % de las llamadas las contesta una contestadora; cada conversación dura en promedio 2 minutos y medio, más 30 segundos de trabajo posterior. La AMD tarda 2 segundos, descarta el 90 % de las contestadoras y cuelga por error al 4 % de las personas.
>
> Se usa en la página: https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-lab-1

## Listas de no llamar, consentimiento y horarios permitidos

Además del abandono, las reglas de marcación suelen cubrir tres cosas: a quién se puede llamar, a qué hora y cuántas veces. También aquí cada país tiene las suyas; estos son ejemplos públicos.

**Listas de no llamar** (*do-not-call lists*). Son registros públicos donde las personas inscriben su número para no recibir llamadas de ventas. Quien hace telemercadeo debe descargar la lista y quitar esos números antes de llamar.

- En Estados Unidos, el **Registro Nacional de No Llamar** (*National Do Not Call Registry*), que administra la FTC: la TSR obliga a actualizar las listas de llamadas quitando los números registrados **al menos cada 31 días**.
- En el Reino Unido, el **TPS** (*Telephone Preference Service*, servicio de preferencias telefónicas).
- En América Latina hay registros parecidos: el **Registro Nacional «No Llame»** de Argentina (Ley 26.951) o, en México, el **REPEP** (Registro Público de Consumidores) de la **Profeco** (Procuraduría Federal del Consumidor) para la publicidad en general y el **REUS** (Registro de Usuarios) de la **Condusef** (Comisión Nacional para la Protección y Defensa de los Usuarios de Servicios Financieros) para las instituciones financieras.

Además de los registros públicos, cada empresa debe llevar su **lista interna de no llamar**: el cliente que le dijo a Gabriel o a Lucía «no me llamen más para ofrecerme cosas» tiene que salir de todas las campañas de venta, no solo de la de esa tarde.

**Consentimiento** (*consent*). Muchas leyes distinguen entre una llamada de una persona y una llamada con mensaje grabado o hecha con un sistema automático, y piden para la segunda un consentimiento previo y expreso del cliente. Los registros de no llamar suelen aplicar a las ventas, no a la cobranza ni a los avisos que el cliente pidió; la cobranza tiene sus propias reglas. La lección práctica es que el centro de contacto debe saber, para cada número, **para qué tipo de llamada dio permiso el cliente**, y guardar la prueba (la grabación, el formulario, la fecha). Ese registro es un dato personal más, con todo lo que trata el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

**Horarios y frecuencia.** Dos ejemplos que muestran lo distinto que puede ser:

- En Estados Unidos, la TSR prohíbe las llamadas de telemercadeo **antes de las 8:00 y después de las 21:00**, hora local de quien recibe la llamada. Para la cobranza de deudas de consumo, la **Regulación F** de la **CFPB** (*Consumer Financial Protection Bureau*, Oficina de Protección Financiera del Consumidor) presume que el cobrador cumple si no llama **más de siete veces en siete días** por una misma deuda, ni dentro de los siete días siguientes a haber hablado con la persona.
- En Colombia, la **Ley 2300 de 2023** fija para la cobranza de las entidades vigiladas por la Superintendencia Financiera y de quienes cobran por ellas un horario de **lunes a viernes de 7:00 a 19:00 y sábados de 8:00 a 15:00**, sin contactos los domingos ni los festivos; **una vez establecido un contacto directo con el consumidor, no más de uno en el mismo día ni por varios canales en la misma semana** (art. 3); y solo por los canales que el consumidor autorizó. El art. 5 extiende límites parecidos a las llamadas y los mensajes de texto (**SMS**, *Short Message Service*, servicio de mensajes cortos) comerciales o publicitarios.

Así, una misma campaña de cobranza del sábado a las 16:00 está permitida en un país y prohibida en otro. Por eso las reglas se cargan en el marcador por campaña y por país, y no se dejan a la memoria de nadie.

*Diagrama: **Tres ejemplos públicos de reglas de marcación.** Una tabla con tres columnas: Estados Unidos (TSR de la FTC y Regulación F), Reino Unido (Ofcom) y Colombia (Ley 2300 de 2023, para la cobranza). Las filas comparan el límite de llamadas abandonadas (3 % por campaña o por 30 días; 3 % por campaña en 24 horas; la ley no lo regula), el mensaje cuando no hay agente, el tiempo mínimo de timbre, la lista de no llamar (registro nacional actualizado cada 31 días; TPS; canales autorizados por el consumidor), los horarios (8:00 a 21:00 hora local; lo fijan otras normas; lunes a viernes de 7:00 a 19:00 y sábados de 8:00 a 15:00) y la frecuencia (siete llamadas en siete días para la cobranza; 72 horas tras una llamada abandonada; un contacto por día). Una nota al pie recuerda que son ejemplos y que cada país tiene sus reglas.* ([ver el diagrama](https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-diagrama-4))

### Práctica (en la terminal): Mira las quejas públicas contra llamadas no deseadas

La FTC publica las quejas que recibe su Registro de No Llamar a través de una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por donde un programa pide datos a otro) abierta. Con la clave de demostración `DEMO_KEY` se puede consultar sin registrarse (tiene un límite de consultas por hora). Vas a traer las 50 quejas más recientes y contar cuántas son por mensajes grabados y a qué hora ocurrieron. Los datos traen números de teléfono de empresas denunciadas: no llames a ninguno.

```
# Windows (PowerShell)
$r = Invoke-RestMethod "https://api.ftc.gov/v0/dnc-complaints?api_key=DEMO_KEY&items_per_page=50"
$r.data.attributes | Group-Object recorded-message-or-robocall | Select-Object Name, Count
$r.data.attributes | Group-Object { ($_.'violation-date' -split ' ')[1] -replace ':.*' } | Sort-Object Name | Select-Object Name, Count

# macOS y Linux
curl -s "https://api.ftc.gov/v0/dnc-complaints?api_key=DEMO_KEY&items_per_page=50" -o quejas.json
python3 -c "import json,collections;d=json.load(open('quejas.json'))['data'];print(collections.Counter(x['attributes']['recorded-message-or-robocall'] for x in d))"
python3 -c "import json,collections;d=json.load(open('quejas.json'))['data'];print(sorted(collections.Counter(x['attributes']['violation-date'][11:13] for x in d).items()))"
```

1. Mira el primer resultado: cuántas quejas tienen `Y` (mensaje grabado o llamada automática) y cuántas `N`.
2. Mira el segundo: a qué horas ocurrieron las llamadas denunciadas.
3. Repite la consulta otro día y compara.

**Qué observar:** en las muestras recientes, la mayoría de las quejas suele ser por mensajes grabados o llamadas automáticas, que son justamente las que más regula la ley. En las horas aparecen las franjas de 8:00 a 21:00 y algunas fuera de ellas; las que salen como `00` pueden ser quejas sin hora registrada, no llamadas a medianoche. En el primer resultado, además de `Y` y `N`, el campo `recorded-message-or-robocall` puede venir vacío: aparecerá como un grupo sin nombre. Los datos son de Estados Unidos y los cargan las propias personas, así que pueden traer errores: son una ventana a cómo se ve el problema desde el regulador, no una estadística exacta.

Ahora arma tú una campaña de cobranza y mira qué pasa cuando las reglas se olvidan.

> **Laboratorio interactivo: Campaña de cobranza**
>
> Arma la campaña de cobranza preventiva de Fibra Ejemplo para 2.000 clientes con la factura vencida: la ventana horaria, si se llama el sábado o el domingo, el máximo de intentos y si se depura la lista de no llamar. Mira cuántos clientes se contactan, cuántas promesas de pago se logran y cuántos reclamos genera, y comprueba si la campaña cumpliría las reglas de ejemplo de cada país.
>
> Modelo de ejemplo con 2.000 clientes y una semana de campaña. La probabilidad de contactar al titular en cada intento depende de la franja (gráfica) y baja un 15 % con cada intento fallido; el 40 % de los contactos termina en promesa de pago. En la gráfica, las barras rojas son horas dentro de la ventana pero fuera de las 8:00 a 21:00. Un 8 % de la lista está en registros de no llamar o pidió no ser llamado. En Colombia, el SMS de aviso va antes del contacto, así que solo hay combinación de canales tras el contacto si hay al menos una llamada posterior a la primera: con SMS y 2 o más intentos se marca ✗, porque una vez hay contacto directo la ley limita los canales; la regla exacta depende de cada caso. Las reglas por país son un resumen de ejemplos públicos del capítulo, no una asesoría legal.
>
> Se usa en la página: https://aaramirez.github.io/call-center/09-marcadores-salientes.html#09-lab-2

### Práctica (en el navegador): Lee las reglas de marcación en la fuente

Vas a comparar las reglas de dos países leyendo los textos oficiales, que son públicos.

1. Abre la sección 310.4 de la [Telemarketing Sales Rule en el eCFR](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-310/section-310.4) y busca (con Ctrl+F) «three (3) percent», «two (2) seconds» y «8:00 a.m.».
2. Abre la [Ley 2300 de 2023 en el normograma del MinTIC de Colombia](https://normograma.mintic.gov.co/mintic/compilacion/docs/ley_2300_2023.htm) y busca el artículo 3.
3. Anota, para cada país, el horario permitido, si regula la tasa de abandono y si limita cuántas veces se puede contactar a una persona.

**Qué observar:** la norma de Estados Unidos se ocupa sobre todo del telemercadeo y del marcador (el abandono, el mensaje, la lista de no llamar); la colombiana, de la cobranza (los horarios, la frecuencia y los canales autorizados). Son dos enfoques del mismo problema. Si trabajas en otro país, busca el equivalente de tu regulador de telecomunicaciones o de protección al consumidor: casi siempre existe, aunque con otros números.

## Mensajes automáticos de voz y SMS como alternativa

No toda llamada saliente necesita un agente. Para los avisos simples, el centro de contacto usa **mensajes automáticos**:

- **IVR saliente** (*outbound IVR*). El sistema llama y reproduce un mensaje, con opciones: «Su visita técnica es mañana entre las 8:00 y las 12:00; marque 1 para confirmar, 2 para cambiar la fecha». Si el cliente marca 2, la llamada pasa a un agente. Es el mismo IVR del capítulo 4, pero llamando.
- **Mensajes de texto** (SMS). Para un recordatorio de pago o la confirmación de una compra, un SMS molesta menos que una llamada, llega aunque el cliente esté en una reunión y queda escrito. Los envíos masivos de empresas a personas se llaman **A2P** (*application-to-person*, de aplicación a persona) y tienen sus propias reglas y tarifas en cada país.
- **Mensajería** como WhatsApp, con mensajes de plantilla aprobados, que el capítulo 10 trata en detalle.

Estas alternativas tienen dos ventajas: cuestan mucho menos por contacto y no generan llamadas abandonadas. Pero también están reguladas, a menudo con más rigor que las llamadas con agente: en varios países, una llamada con voz grabada o un SMS de ventas exige un consentimiento previo y expreso del cliente. Y tienen un riesgo propio: los estafadores usan los mismos canales (el SMS que imita al banco, la llamada grabada que pide «marque 1»), así que los clientes desconfían. Por eso conviene que el mensaje se identifique con claridad, nunca pida datos sensibles y muestre un número de identificación de llamada real que el cliente pueda devolver, como el 0800 de la empresa.

En la práctica, las campañas maduras combinan canales: un aviso tres días antes del vencimiento, un SMS al día siguiente del vencimiento, una llamada con agente si no hubo pago a los diez días, un IVR saliente para confirmar la promesa de pago. Combinar canales depende del país: en Colombia, por ejemplo, una vez que hubo contacto directo la Ley 2300 limita usar varios canales en la misma semana. Cada canal se usa para lo que hace mejor y el marcador decide, cliente por cliente, cuál toca.

> **Un caso real.** Un operador de la región encargó a un centro de contacto tercerizado una campaña de ventas con marcador predictivo y le pidió «la máxima productividad». El centro subió la agresividad hasta que cada agente hablaba casi todo el tiempo. En dos semanas llegaron los reclamos: clientes que recibían llamadas mudas varias veces al día, un mensaje en redes sociales que se volvió viral y una consulta del regulador. Al revisar, la tasa de abandono diaria había llegado al 9 %. La corrección fue configurar el control de abandono con un tope del 2,5 %, por debajo del límite, quitar a los clientes que habían recibido una llamada abandonada de la lista por tres días y medir el éxito de la campaña por ventas por hora, no por contactos por hora. Las ventas casi no bajaron.

> **En la práctica.** Si trabajas en ventas, cobranza o marketing de un operador o de un banco, estas son las preguntas que conviene hacerle al centro de contacto antes de lanzar una campaña: ¿en qué modo va a marcar y con qué control de abandono?, ¿cómo se depura la lista contra los registros de no llamar y la lista interna?, ¿qué consentimiento tiene cada número para este tipo de llamada?, ¿cuál es la ventana horaria y el máximo de intentos según las reglas del país?, ¿qué número se muestra al cliente y qué pasa si devuelve la llamada? Y, al final, pide el informe con la tasa de abandono diaria, no solo con los contactos logrados.

Lo que te llevas de este capítulo cabe en una frase: **un marcador equilibra el tiempo ocioso del agente con la molestia del cliente**. Más agresividad es más conversaciones por hora, pero también más personas que contestan y no encuentran a nadie. Ese equilibrio tiene un límite que pone el regulador de cada país, junto con las listas de no llamar, los horarios y la frecuencia; el marcador se configura para respetarlo, no para acercarse a él.

### Pruébate

- **¿Qué diferencia hay entre la marcación progresiva y la predictiva?**
  Respuesta: La progresiva marca un número por cada agente libre, así que nunca hay una persona sin agente, pero el agente espera mientras suena. La predictiva marca más números que agentes libres, calculando que la mayoría no contestará: el agente casi no espera, pero a veces contestan más personas que agentes libres.
- **¿Qué es una llamada abandonada por el marcador y en qué se diferencia del abandono de una cola entrante?**
  Respuesta: Es una llamada que contestó una persona y que no se conectó con un agente a tiempo (en la regla de la FTC, en dos segundos). En la cola entrante, el que abandona es el cliente que cuelga mientras espera; aquí es el centro de contacto el que deja al cliente sin nadie.
- **¿Por qué la detección de contestadoras puede generar llamadas mudas?**
  Respuesta: Porque tarda de uno a dos segundos en decidir, durante los cuales la persona oye silencio, y porque a veces confunde a una persona con una contestadora y la cuelga.
- **La FTC y Ofcom usan un límite del 3 %. ¿Qué cambia entre las dos reglas?**
  Respuesta: El período de medición: en Estados Unidos, por campaña o por 30 días; en el Reino Unido, por campaña en cada período de 24 horas, lo que no permite compensar un mal día con días buenos. Ofcom además pide no volver a llamar en 72 horas a quien recibió una llamada abandonada sin un agente garantizado.
- **Una campaña de cobranza quiere llamar un sábado a las 16:00. ¿Por qué no se puede responder si está permitido sin saber el país?**
  Respuesta: Porque cada país tiene sus reglas. Por ejemplo, en Colombia la Ley 2300 permite la cobranza los sábados solo de 8:00 a 15:00; en Estados Unidos, el telemercadeo se permite de 8:00 a 21:00 hora local.
- **¿Para qué sirve un código de resultado en una campaña?**
  Respuesta: Para registrar cómo terminó cada llamada (contacto, promesa, no contesta, número equivocado, no llamar) y decidir con eso si el número vuelve a la lista, cuándo, y qué se informa al cliente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es STIR/SHAKEN y cómo ayuda a que el teléfono muestre si el número que llama fue verificado?
   Pista: busca «STIR SHAKEN [RFC 8588](https://www.rfc-editor.org/rfc/rfc8588) identificación de llamada».
2. ¿Qué es la suplantación del número de origen (*spoofing*) y por qué es tan fácil con la voz sobre IP?
3. ¿Qué regula la ley TCPA de Estados Unidos sobre las llamadas a celulares hechas con sistemas automáticos?
   Pista: busca «Telephone Consumer Protection Act autodialer consent».
4. ¿Qué norma o registro de no llamar existe en tu país y quién lo administra?
5. ¿Cómo se calcula el error de un detector de contestadoras y qué son la precisión y la sensibilidad?
   Pista: busca «precisión y exhaustividad clasificador».

### Para saber más

- [Telemarketing Sales Rule, sección 310.4, en el eCFR (inglés)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-310/section-310.4) · norma
- [Regulación F, sección 1006.14, de la CFPB (inglés)](https://www.consumerfinance.gov/rules-policy/regulations/1006/14/) · norma
- [Ley 2300 de 2023 de Colombia, en el normograma del MinTIC](https://normograma.mintic.gov.co/mintic/compilacion/docs/ley_2300_2023.htm) · norma
- [National Do Not Call Registry (inglés)](https://www.donotcall.gov/) · referencia
- [Registro Nacional «No Llame», en Argentina.gob.ar](https://www.argentina.gob.ar/justicia/derechofacil/leysimple/registro-no-llame) · referencia
- [Predictive dialer, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Predictive_dialer) · lectura
