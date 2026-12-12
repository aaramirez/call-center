---
titulo: "El contact center en la nube"
curso: "Cómo funciona un call center"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El contact center en la nube

*Hoy un centro de contacto puede alquilar toda su plataforma por agente y por mes: la central, el IVR, el ACD, la grabación y los reportes viven en el centro de datos de otro y los agentes entran desde el navegador. Este capítulo explica qué cambia, cuánto cuesta, cómo se conecta con los sistemas del negocio, qué pasa con la voz cuando el agente trabaja desde casa y cómo se migra sin dejar de atender.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html.

Julián, el jefe de tecnología de Contacto Uno, tiene una reunión con la gerencia el viernes. El contrato de mantenimiento de la plataforma vence el año que viene, los servidores tienen seis años y Banco Ejemplo pidió algo nuevo: que sus agentes nocturnos (veinte entre todos los turnos de la noche, unos siete a la vez) puedan trabajar desde casa. Julián tiene que llevar una recomendación con tres caminos: renovar todo en la sala de servidores propia, llevar los mismos equipos a un centro de datos de terceros o alquilar la plataforma completa en la nube.

Para Lucía y para Gabriel, el cambio debería ser invisible: la llamada tiene que sonar, la ficha tiene que aparecer y la voz tiene que oírse clara. Para Héctor y para Patricia, también. Pero detrás de esa pantalla cambia quién compra los servidores, quién actualiza el software, cómo se paga, por dónde viaja la voz y qué pasa si se corta Internet. Este capítulo recorre esas decisiones.

> **Imagínalo así.** Piensa en tener auto propio o usar un servicio de alquiler por días. Con el auto propio pagas mucho al principio, te ocupas del seguro, el mantenimiento y las reparaciones, y el auto está ahí aunque no lo uses. Con el alquiler pagas por día de uso, alguien más se ocupa del taller y puedes pedir una camioneta grande para las vacaciones. Pero en los dos casos **el que maneja eres tú**: el alquiler no elige la ruta ni llega a tiempo por ti. En un centro de contacto, la plataforma es el auto; las colas, los menús y las personas son el manejo.

## Local, alojado o en la nube (CCaaS): quién opera qué

Hay tres formas de tener la plataforma de un centro de contacto, y la diferencia está en **quién es dueño y quién opera cada capa**.

**Local** (*on-premises*): los servidores de la central, el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva), el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas), la grabación y los reportes están en una sala del propio centro. El centro compra el hardware y las licencias, contrata el mantenimiento, instala las actualizaciones, cuida la energía y el aire acondicionado, y tiene técnicos propios para todo eso. Es el modelo clásico, y el que permite controlar cada detalle.

**Alojado** (*hosted*): el software es el mismo y sigue siendo del centro, pero los servidores están en un **centro de datos** (*data center*) de terceros, que pone el edificio, la energía, la refrigeración y la conectividad. Alguien más cuida los fierros; el centro de contacto sigue instalando y actualizando su software. Una variante es que un proveedor opere esa plataforma dedicada a un solo cliente y la cobre por mes.

**En la nube** (*Contact Center as a Service*, CCaaS, centro de contacto como servicio): el centro de contacto no tiene servidores ni instala software. Alquila el servicio completo a un proveedor que lo opera para miles de clientes a la vez en su propia infraestructura, y los agentes entran con el navegador. El proveedor actualiza la plataforma todas las semanas, sin pedir permiso, y cobra por agente y por uso.

Lo que nunca se delega es lo que el patrón de este capítulo llama la operación: **los flujos del IVR, las colas, las habilidades, los guiones, los turnos y las personas**. En los tres modelos, alguien de Contacto Uno decide que Héctor oiga el aviso de falla masiva antes del menú y que Patricia pase directo a la cola de tarjetas robadas.

*Diagrama: **Quién opera qué en cada modelo.** Tres columnas: local, alojado y en la nube. Siete filas, de abajo hacia arriba: edificio y energía, servidores y red, sistema operativo y base de datos, software de la plataforma (central, IVR, ACD, grabación), actualizaciones y seguridad de la plataforma, flujos y colas, y personas. Cada celda tiene el color de quién se ocupa: el centro de contacto o el proveedor. En la columna local, todo es del centro. En la alojada, el proveedor toma las dos filas de abajo. En la nube, el proveedor toma las cinco filas de abajo, y las dos de arriba siguen siendo del centro en los tres casos.* ([ver el diagrama](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-diagrama-1))

## Pago por agente y por minuto: el costo frente a la central propia

La forma de pagar es la diferencia que más se nota en finanzas. Con la central propia, el gasto grande viene al principio: servidores, licencias, instalación. Se llama **inversión de capital** (*Capital Expenditure*, CAPEX) y se amortiza en varios años. Después vienen el mantenimiento anual (que suele rondar una quinta parte del valor de los equipos y las licencias), los técnicos y, cada cinco a siete años, la renovación del hardware.

En la nube casi todo es **gasto operativo** (*Operating Expenditure*, OPEX), que se paga mes a mes. Los modelos de cobro más comunes del mercado son:

- **Por agente nombrado** (*named user*): un precio mensual por cada persona que tiene usuario, se conecte o no.
- **Por agente concurrente** (*concurrent user*): por el máximo de agentes conectados a la vez.
- **Por uso**: por minuto de llamada, por mensaje o por hora conectada.
- **Por paquete de funciones**: el precio sube si se agregan la grabación de pantalla, la gestión de la fuerza de trabajo (**WFM**, *Workforce Management*, planificar cuántos agentes hacen falta y en qué horarios), la analítica de voz o las funciones de **IA** (*Artificial Intelligence*, inteligencia artificial: programas que reconocen voz y texto y sugieren respuestas).

En los dos modelos se paga aparte el **transporte de la voz**: las troncales y los minutos hacia la red telefónica (capítulo 3), que a veces vende el propio proveedor de la nube y a veces un operador.

¿Qué conviene? Depende de tres cosas:

1. **El tamaño y la estabilidad.** Un centro grande y estable, con técnicos que ya tiene, puede amortizar su central y pagar menos en cinco años. Un centro chico, o uno que crece rápido, suele pagar menos en la nube.
2. **Los picos.** Si Contacto Uno toma una campaña de tres meses con 50 agentes extra, con la central propia tiene que comprar licencias para el pico y pagarlas todo el año; en la nube, las paga los tres meses.
3. **El horizonte.** En un año, la nube casi siempre es más barata, porque no hay inversión inicial. En siete, la central propia se recupera, salvo que haya que renovarla en el camino.

Lo que la cuenta suele olvidar es lo que no se va con la nube: alguien sigue diseñando flujos, administrando usuarios, mirando reportes y hablando con el proveedor. Julián puede necesitar menos técnicos de servidores, pero necesita más gente que sepa configurar la plataforma y conectarla con los sistemas de cada cliente.

> **Laboratorio interactivo: Central propia o nube**
>
> Mueve los puestos, los años, el crecimiento anual y el precio mensual por agente en la nube, y activa o no un pico de temporada. Mira el costo acumulado de cada opción año por año, en qué año se cruzan las curvas y cuánto cuesta cada puesto por mes. Prueba con 30 puestos y con 300.
>
> Números de ejemplo, en miles de una moneda cualquiera. Central propia: 80 de equipos fijos, 1,2 de licencias por puesto, 20 % anual de mantenimiento sobre equipos y licencias, 2 técnicos de 36 al año y renovación del hardware al quinto año. Nube: 30 de implementación, el precio mensual por agente y 1 administrador de 36 al año. Las troncales y los minutos se pagan igual en las dos y no están en la cuenta.
>
> Se usa en la página: https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-lab-1

## Plataformas del mercado como ejemplos públicos (Genesys Cloud, Amazon Connect, Twilio Flex y similares)

Las plataformas CCaaS se parecen en lo que hacen y se diferencian en cómo se arman. Como ejemplos públicos del mercado, sin que ninguno sea «el que usa» Contacto Uno ni ningún cliente del curso:

- **Suites completas**, como Genesys Cloud o NICE CXone: traen voz, canales escritos, IVR, ACD, grabación, calidad, WFM y analítica en un mismo producto, con una consola donde se arman los flujos arrastrando bloques.
- **Plataformas de una nube pública**, como Amazon Connect, que vive dentro de Amazon Web Services: se cobra por minuto y por función, y se integra con los otros servicios de esa nube (bases de datos, funciones que corren código, reconocimiento de voz).
- **Plataformas programables**, como Twilio Flex: dan las piezas (números, llamadas, mensajes) por medio de interfaces de programación, y el escritorio del agente se puede modificar con código. Exigen más desarrollo y dan más libertad.
- **Plataformas de código abierto** que un centro puede montar en su propia nube, como las construidas sobre Asterisk o FreeSWITCH (capítulo 3), que no se alquilan pero se pueden operar como servicio interno.

Todas tienen algo en común: el agente trabaja en el navegador, y la voz llega a ese navegador con **WebRTC** (*Web Real-Time Communication*, comunicación web en tiempo real), un conjunto de normas del **W3C** (*World Wide Web Consortium*, el consorcio que publica las normas de la web) y del **IETF** (*Internet Engineering Task Force*, el grupo que publica las normas de Internet) que permite que una página web envíe y reciba audio y video sin instalar nada. Por dentro, la voz sigue viajando en paquetes **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real), como en cualquier llamada por Internet; la señalización y el transporte de la voz están explicados en [Cómo funciona un telco, cap. 22](https://aaramirez.github.io/telco/22-voz-sobre-ip.html).

Al elegir, Julián compara cosas que no salen en la publicidad: en qué región del mundo está el centro de datos (por la latencia y por las leyes de datos de cada país), si la plataforma puede conectarse con las troncales del operador local, cuánto tiempo guarda las grabaciones y en qué formato las devuelve si se van, y qué tan fácil es sacar los datos para los reportes propios.

## Integrar con el CRM y los sistemas del negocio por APIs

La plataforma sola no sabe quién es Héctor ni si su barrio tiene una falla. Esa información está en los sistemas de Fibra Ejemplo: el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema que vigila la red y el que guarda el estado de cada **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa). Para que el IVR avise de la falla y la ficha aparezca en la pantalla de Lucía (capítulos 4 y 6), la plataforma tiene que **preguntarle** a esos sistemas.

En la nube eso se hace con **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): puertas que un sistema publica para que otros le hagan preguntas o le pidan acciones con un formato fijo. Casi siempre son **API REST** (*Representational State Transfer*, transferencia de estado representacional, un estilo de API basado en pedidos web): pedidos por **HTTPS** (*Hypertext Transfer Protocol Secure*, protocolo seguro de transferencia de hipertexto, el de las páginas con candado) a una dirección, con la respuesta en **JSON** (*JavaScript Object Notation*), un formato de texto con pares de nombre y valor que leen igual una persona y un programa.

Hay dos direcciones de integración:

- **La plataforma pregunta** (*pull*): cuando entra la llamada de Héctor, un paso del flujo del IVR llama a la API de Fibra Ejemplo con el número que llama y recibe, por ejemplo, `{"cliente":"Héctor Salinas","casa":118,"zona":"Las Acacias manzana 8","falla_masiva":true}`.
- **La plataforma avisa** (*push*): cuando la llamada termina o cambia de estado, la plataforma manda un **webhook**, un mensaje automático a una dirección del otro sistema, para que el CRM registre la interacción y abra o actualice el ticket.

*Diagrama: **La llamada de Héctor en una plataforma en la nube, con sus API.** Cinco participantes: Héctor, la plataforma en la nube (IVR y ACD), la API de Fibra Ejemplo, el CRM y el escritorio de Lucía. ① Entra la llamada al 0800-555-0100. ② El flujo del IVR pide a la API los datos del número que llama. ③ La API responde con el cliente y la falla masiva de su zona. ④ El IVR le avisa a Héctor; él pide un agente. ⑤ El ACD asigna la llamada a Lucía y su escritorio abre la ficha con los mismos datos. ⑥ Al cortar, la plataforma manda un webhook al CRM con la tipificación. A la derecha, las fases: identificar (cientos de milisegundos), atender (minutos) y registrar (segundos).* ([ver el diagrama](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-diagrama-2))

En Banco Ejemplo pasa lo mismo, con más cuidado. Cuando Patricia llama, la plataforma consulta la API del banco para saber si su número está registrado; la autenticación y el bloqueo de la tarjeta los hace el sistema del banco, no la plataforma, y las respuestas no traen el número completo de la tarjeta, solo los últimos cuatro dígitos (4417). Las integraciones de Banco Ejemplo pasan por una **puerta de enlace de API** (*API gateway*) que controla quién pregunta, cuántas veces y qué datos devuelve. El capítulo 13 explica por qué.

Las integraciones son el trabajo que más se subestima al pasar a la nube. La plataforma trae conectores listos para los CRM más comunes del mercado; lo que nunca trae listo es la conexión con el sistema propio de cada cliente. El curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html) explica el CRM por dentro.

## Agentes desde casa: calidad de la voz, conexión y supervisión remota

La nube hizo fácil algo que antes era difícil: que un agente trabaje desde su casa. Solo necesita una computadora, un navegador, una diadema y una conexión a Internet. Gabriel podría atender la cola nocturna de Banco Ejemplo desde su sala. Pero ahora la voz de Patricia viaja por la red del operador de Patricia, por Internet, por la plataforma en la nube, otra vez por Internet y por la red de la casa de Gabriel, incluido su Wi-Fi. Tres cosas de ese camino deciden si la llamada se oye bien.

**Latencia** (*latency*): cuánto tarda la voz en llegar de una boca a un oído. La recomendación **UIT-T G.114** de la Unión Internacional de Telecomunicaciones dice que, para la mayoría de las conversaciones, el retardo en una sola dirección debería quedar por debajo de **150 milisegundos**; por encima de unos 400 ms, la conversación se vuelve difícil para casi cualquier uso. Con mucha latencia no se oye mal, pero la gente se pisa: los dos empiezan a hablar a la vez, se callan, vuelven a empezar.

**Variación del retardo** (*jitter*): la voz viaja en paquetes de 20 ms, y no todos tardan lo mismo. Si uno llega antes y otro después, el teléfono tiene que esperar a los rezagados con un **búfer de compensación** (*jitter buffer*), que agrega retardo. Si un paquete llega después de que el búfer lo dio por perdido, se descarta. Guías públicas de proveedores del mercado recomiendan mantener el jitter por debajo de **30 ms**.

**Pérdida de paquetes** (*packet loss*): paquetes que nunca llegan, por un Wi-Fi saturado, una red congestionada o un cable en mal estado. Cada paquete perdido es un trocito de voz que falta. Los teléfonos rellenan los huecos chicos con un **ocultamiento de pérdida** (*Packet Loss Concealment*, PLC), que repite o estira el sonido anterior, pero por encima del **1 %** de pérdida la voz se empieza a oír entrecortada o «robótica».

¿Cómo se juntan los tres en una sola nota? Con el **modelo E** de la recomendación **UIT-T G.107**, que calcula un **factor R** de 0 a 100 a partir del retardo, la pérdida y el **códec** (*codec*, de «codificador-decodificador»: el método que convierte la voz en datos y los datos otra vez en voz), y lo traduce a la **nota media de opinión** (*Mean Opinion Score*, MOS), la escala de 1 a 5 que usarían personas reales para calificar la llamada. Una llamada con MOS de 4 o más se oye muy bien; por debajo de 3,6, muchos usuarios ya están insatisfechos.

*Diagrama: **Por dónde viaja la voz de un agente en casa.** De izquierda a derecha: la diadema y la computadora de Gabriel con el navegador, el Wi-Fi y el router de su casa, la red de su operador, Internet, la plataforma en la nube y, al otro lado, la red telefónica hasta el celular de Patricia. Debajo de cada tramo, qué problema suele aparecer ahí: el Wi-Fi compartido con otros aparatos agrega jitter y pérdida, el router se llena cuando alguien descarga algo (latencia bajo carga), la distancia hasta la región de la nube agrega latencia. Abajo, una regla con los valores de referencia: menos de 150 ms de latencia en una dirección (UIT-T G.114), menos de 30 ms de jitter y menos de 1 % de pérdida.* ([ver el diagrama](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-diagrama-3))

En la práctica, los centros que trabajan con agentes en casa ponen reglas: cable de red en lugar de Wi-Fi siempre que se pueda, una velocidad mínima de subida y no solo de bajada, la plataforma en la región más cercana, la computadora sin otras descargas pesadas mientras atiende y una prueba de conexión antes de cada turno. La voz por **G.711**, el códec clásico de 64 kbit/s, ocupa cerca de 90 kbit/s por sentido con las cabeceras de los paquetes; cualquier conexión de fibra lo aguanta de sobra. El problema casi nunca es la velocidad, sino la estabilidad.

**La supervisión** también cambia. Mónica ya no puede caminar por la sala y ver quién levanta la mano. La reemplazan las herramientas de la plataforma: el tablero con el estado de cada agente, la escucha y el susurro remotos (capítulo 7), el chat interno con el equipo y, sobre todo, los datos de calidad de cada llamada, que la plataforma guarda por agente: latencia, jitter y pérdida. Cuando un cliente se queja de que «no se oía», Julián puede ver si el problema estaba en la casa del agente, en la nube o en la red del cliente.

> **Laboratorio interactivo: Agente en casa**
>
> Mueve la latencia, el jitter y la pérdida de la conexión del agente y elige el códec. Mira cómo llegan los paquetes de un segundo de voz (a tiempo, tarde o perdidos), el factor R y la nota MOS que calcula el modelo E, y cuánto tarda en llegar la respuesta del cliente. Aprieta «Escuchar» para oír una voz sintética con los cortes que produce esa conexión.
>
> El cálculo usa una versión simplificada del modelo E (UIT-T G.107): el retardo efectivo suma la latencia, un búfer de compensación del doble del jitter y el retardo del códec, y la pérdida usa los valores de G.113 para cada códec. La voz es sintética (no es una grabación) y se arma con paquetes de 20 ms.
>
> Se usa en la página: https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-lab-2

### Práctica (en la terminal): Mide la latencia y el jitter de tu conexión

Vas a mandar 30 mensajes de prueba a un servidor público de Cloudflare (`1.1.1.1`) y medir cuánto tardan en ir y volver y cuánto varía ese tiempo. Es una prueba liviana y de solo lectura. Hazla dos veces: una con tu computadora conectada por cable o cerca del router, y otra lejos del router, por Wi-Fi.

```
# Windows
ping -n 30 1.1.1.1
$t = Test-Connection 1.1.1.1 -Count 30 | ForEach-Object { if ($null -ne $_.Latency) { $_.Latency } else { $_.ResponseTime } }
$d = for ($i = 1; $i -lt $t.Count; $i++) { [math]::Abs($t[$i] - $t[$i-1]) }
"latencia media: {0:N1} ms, jitter medio: {1:N1} ms" -f ($t | Measure-Object -Average).Average, ($d | Measure-Object -Average).Average

# macOS y Linux
ping -c 30 1.1.1.1
```

1. `ping` es la medición que tienes que leer: anota el tiempo mínimo, el promedio y el máximo de ida y vuelta, y si se perdió algún paquete (la última línea del resultado).
2. En Windows, las otras tres líneas son opcionales: ejecútalas en orden, en la misma ventana de PowerShell, porque cada una usa lo que guardó la anterior. Calculan el jitter como el promedio de la diferencia entre una respuesta y la siguiente. En macOS y Linux, mira el último número de la línea final (`mdev` o `stddev`), que mide cuánto se alejan los tiempos del promedio.
3. Repite lejos del router y, si puedes, mientras alguien de la casa mira un video.

**Qué observar:** `ping` mide ida y vuelta, así que la latencia de una sola dirección es más o menos la mitad del promedio. Con fibra y cable, lo normal es ver pocos milisegundos de jitter y cero pérdidas; lejos del router o con la red cargada, el jitter y el máximo suben, y puede aparecer algún paquete perdido. El servidor de la plataforma de un centro de contacto puede estar más lejos que `1.1.1.1`, que responde desde un punto cercano a ti, así que la latencia hacia la nube real será mayor.

### Práctica (en el navegador): La prueba de un agente antes de su turno

Abre la prueba de velocidad pública de Cloudflare en `https://speed.cloudflare.com/`, que no pide registro. Déjala terminar.

1. Anota la velocidad de bajada y de subida, la latencia y el jitter.
2. Busca la latencia medida durante la descarga y la subida (*loaded latency*) y compárala con la latencia en reposo.
3. Si la página muestra la medición de pérdida de paquetes, anótala.

**Qué observar:** para la voz importan más la latencia, el jitter y la pérdida que la velocidad. Si la latencia sube mucho cuando la conexión está ocupada, el router está acumulando paquetes en sus colas: una llamada de un agente en casa sufrirá cada vez que alguien de la familia descargue algo. Los resultados cambian según la hora, la red y el país.

## Migrar sin dejar de atender: números, flujos, grabaciones e historiales

Cambiar de plataforma es como cambiar el motor de un avión en vuelo: el centro de contacto no puede cerrar una semana. Héctor y Patricia van a seguir llamando al mismo número. Por eso una migración bien hecha avanza por etapas.

1. **Inventario.** Antes de mover nada, Julián lista todo lo que la plataforma actual hace, también lo que nadie recuerda: cada número y a qué cola llega, cada menú del IVR con sus horarios y feriados, cada habilidad y regla del ACD, cada integración, cada reporte que alguien mira cada lunes.
2. **Rehacer los flujos.** Los flujos no se copian de una plataforma a otra: cada una tiene su forma de armarlos. Se reconstruyen y se prueban con llamadas de prueba, incluidos los casos raros (la llamada de las 23:59 de un feriado, el cliente sin número registrado).
3. **Piloto.** Se pasa una cola chica primero, por ejemplo un grupo de agentes de la cola nocturna del banco, mientras el resto sigue en la plataforma vieja. Los dos sistemas conviven unas semanas.
4. **Mover los números.** Los números gratuitos se apuntan a la plataforma nueva con el operador que los presta, o se **portan** al nuevo proveedor. Se planifica para una hora de poco tráfico y con un plan para volver atrás. Durante el cambio, el desborde entre las dos plataformas evita que una llamada caiga en el vacío.
5. **Las grabaciones y los historiales.** Las grabaciones viejas no desaparecen con la plataforma: hay que guardarlas el tiempo que pide cada regla (de calidad, del cliente o de la ley), en un archivo donde se puedan buscar, con sus datos (fecha, agente, cliente, cola). Lo mismo con los registros de las llamadas, que alimentan los reportes históricos del capítulo 11: si no se migran, el reporte de «este mes contra el mismo mes del año pasado» queda roto.
6. **Apagar.** La plataforma vieja se apaga solo cuando nada depende de ella, y después de comprobar que el archivo de grabaciones responde.

*Diagrama: **La migración por etapas.** Una línea de tiempo de izquierda a derecha con seis etapas: inventario, flujos rehechos y probados, piloto con una cola chica, convivencia de las dos plataformas, cambio de los números y apagado de la plataforma vieja. Debajo, dos barras que muestran qué parte de las llamadas atiende cada plataforma: la vieja empieza con todo y termina en cero; la nueva crece desde el piloto. Una franja marca los días en que las dos funcionan a la vez, con el desborde entre ellas. Al final, el archivo de grabaciones y registros que queda después del apagado.* ([ver el diagrama](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html#12-diagrama-4))

> **Un caso real.** Un centro de contacto de la región que atendía a un operador de fibra y a una empresa de servicios migró a una plataforma en la nube en tres meses. El piloto salió bien y el día del cambio de números también. El problema apareció dos semanas después: el operador cliente pidió el reporte mensual de nivel de servicio y no cuadraba con los meses anteriores. La plataforma nueva contaba los abandonos con otra regla (desde el primer segundo, sin descontar los abandonos cortos), y nadie lo había anotado en el inventario. La lección: la migración incluye las definiciones de las métricas, no solo los flujos. Se escribió una hoja con la fórmula de cada indicador en las dos plataformas, y el contrato pasó a citarla.

## Dónde entra la IA: asistencia al agente, resúmenes y bots

Las plataformas en la nube traen cada vez más funciones de IA, y conviene saber dónde encajan sin confundirlas con magia. En una línea cada una: la **asistencia al agente** transcribe la llamada en vivo y le sugiere a Lucía el artículo de la base de conocimiento que corresponde; el **resumen automático** escribe la nota del trabajo posterior, lo que puede bajar esos 60 segundos del **AHT** (*Average Handling Time*, tiempo medio de atención); la **analítica** clasifica los motivos de todas las llamadas (capítulo 7), y los **bots de voz y de chat** atienden solos los casos simples, como el aviso de falla masiva o el bloqueo de una tarjeta. Todo eso usa los mismos datos y APIs de este capítulo. El diseño de esos bots y sus límites están a fondo en [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

> **En la práctica.** Si te toca participar en una decisión de nube, lleva cuatro preguntas. ¿Quién hará las integraciones con nuestros sistemas y cuánto cuestan? ¿En qué región están los datos y qué dice la ley del país sobre eso? ¿Cómo sacamos las grabaciones y los registros si mañana cambiamos de proveedor? ¿Qué conexión mínima pediremos a cada agente en casa y cómo la vamos a medir? Si nadie tiene la respuesta, el precio por agente todavía no dice cuánto va a costar.

Julián llegó el viernes con una recomendación mixta: pasar a la nube la cola nocturna del banco primero, con sus veinte agentes en casa (unos siete a la vez), medir seis meses la calidad de la voz y el costo real, y decidir después el resto. La plataforma se puede alquilar; el criterio para elegirla, no.

**Lo que te llevas:** en la nube se alquila la plataforma, no la operación: los flujos, las colas y las personas siguen siendo trabajo propio.

### Pruébate

- **¿Qué diferencia hay entre una plataforma alojada y una en la nube (CCaaS)?**
  Respuesta: En la alojada el centro sigue siendo dueño del software y lo actualiza, pero los servidores están en un centro de datos de terceros. En la nube el centro no tiene servidores ni software propio: alquila el servicio completo, que el proveedor opera y actualiza para muchos clientes.
- **¿Qué sigue siendo trabajo del centro de contacto aunque la plataforma esté en la nube?**
  Respuesta: Los flujos del IVR, las colas, las habilidades, los guiones, los turnos, las integraciones con los sistemas de cada cliente y las personas.
- **¿Por qué una campaña de tres meses con 50 agentes extra suele favorecer a la nube?**
  Respuesta: Porque en la nube se pagan esos agentes solo los meses de la campaña; con la central propia hay que comprar las licencias para el pico y mantenerlas todo el año.
- **¿Qué valor de latencia en una dirección recomienda la UIT-T G.114 para la mayoría de las conversaciones?**
  Respuesta: Menos de 150 ms. Por encima de unos 400 ms la conversación se vuelve difícil.
- **¿Qué diferencia hay entre pedir datos a una API y recibir un webhook?**
  Respuesta: Con la API, la plataforma pregunta cuando necesita algo (por ejemplo, quién llama). Con el webhook, la plataforma avisa sola a otro sistema cuando pasa algo (por ejemplo, que la llamada terminó).
- **¿Por qué hay que migrar los registros de las llamadas y no solo las grabaciones?**
  Respuesta: Porque alimentan los reportes históricos: sin ellos no se puede comparar un mes con el mismo mes del año anterior ni responder reclamos viejos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la portabilidad numérica y cómo funciona en tu país para los números gratuitos?
   Pista: busca el nombre de tu regulador y «portabilidad numérica números 0800».
2. ¿Qué técnicas de gestión de colas en un router, como CoDel o fq_codel, evitan que la latencia suba cuando la conexión está ocupada?
   Pista: busca «fq_codel CoDel [RFC 8289](https://www.rfc-editor.org/rfc/rfc8289)».
3. ¿Qué es una arquitectura multiinquilino (*multi-tenant*) y cómo separa los datos de cada cliente en una misma plataforma?
   Pista: busca «multi-tenant SaaS data isolation».
4. ¿Qué es el códec Opus y por qué lo usan los navegadores en WebRTC en lugar de G.711?
   Pista: busca «Opus codec [RFC 6716](https://www.rfc-editor.org/rfc/rfc6716)».
5. ¿Qué es la residencia de datos y por qué algunos países exigen que ciertos datos se guarden dentro de sus fronteras?
   Pista: busca «data residency» y la ley de protección de datos de tu país.

### Para saber más

- [UIT-T G.114: tiempo de transmisión en un sentido (inglés)](https://www.itu.int/rec/T-REC-G.114) · norma
- [UIT-T G.107: el modelo E (inglés)](https://www.itu.int/rec/T-REC-G.107) · norma
- [WebRTC: el proyecto y sus normas (inglés)](https://webrtc.org/) · referencia
- [Requisitos de red para agentes remotos de Amazon Connect, un ejemplo del mercado (inglés)](https://docs.aws.amazon.com/connect/latest/adminguide/ccp-networking.html) · referencia
- [Voz sobre IP, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
