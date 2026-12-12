---
titulo: "Seguridad, cumplimiento y continuidad"
curso: "Cómo funciona un call center"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad, cumplimiento y continuidad

*El teléfono es la puerta más fácil de abrir de una empresa: basta con sonar convincente. Este capítulo explica cómo un centro de contacto sabe con quién habla, cómo cobra con tarjeta sin quedarse con los datos, qué cuida en sus grabaciones y pantallas, cómo lo atacan a él mismo y cómo sigue atendiendo cuando se cae un sitio. Al final, recorre de punta a punta las dos llamadas del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html.

Domingo, 23:05. Veinticinco minutos después de que Patricia Rojas bloqueara su tarjeta terminada en 4417, entra otra llamada a la cola de Banco Ejemplo. Una voz de mujer, nerviosa, dice ser Patricia Rojas: le robaron la cartera, ya bloqueó la tarjeta, pero ahora necesita cambiar el número de celular registrado porque «también se llevaron el teléfono». Sabe su número de documento, su fecha de nacimiento y su dirección. Llora un poco. Gabriel la escucha y algo no le cierra: la Patricia de hace media hora llamó desde su celular, que no le robaron.

No era Patricia. Era alguien que encontró la cartera, con el documento adentro, y que intentaba lo que buscan casi todos los estafadores telefónicos: **tomar el control de la cuenta cambiando el dato con el que el banco confirma la identidad**. Lo que lo detuvo no fue la intuición de Gabriel, sino el flujo: en Banco Ejemplo, cambiar el celular registrado por teléfono exige un factor que el ladrón no tenía.

Este capítulo trata de esas defensas, que se diseñan antes de que suene la llamada. Y de otra amenaza que no viene de un estafador sino de un cable cortado o de un edificio sin luz: cómo seguir atendiendo cuando algo se cae.

> **Imagínalo así.** Piensa en el portero de un edificio. Si deja pasar a cualquiera que diga «vengo al 5.º B» con seguridad, el edificio no tiene portero. Si a cada vecino le pide documento, huella y una carta del administrador, nadie quiere vivir ahí. Un buen portero pide más o menos según lo que se quiere hacer: para dejar un paquete, casi nada; para entrar a un departamento, que el dueño confirme por el citófono; para llevarse un mueble, una autorización por escrito. Y si el edificio se incendia, tiene un plan para sacar a todos por otra puerta.

## Ingeniería social: el estafador que llama haciéndose pasar por el cliente o por el banco

La **ingeniería social** (*social engineering*) es engañar a una persona para que haga algo que no debería: dar un dato, abrir una puerta, aprobar una operación. Por teléfono tiene nombre propio: **vishing** (de *voice* y *phishing*: el *phishing* es el engaño que se hace pasar por una entidad de confianza, casi siempre por correo o mensaje, para sacar datos; el vishing es el mismo engaño hecho por voz). Tiene dos direcciones.

**El estafador llama al centro haciéndose pasar por el cliente**, como la falsa Patricia. Busca que el agente le cambie un dato de contacto, le reponga una tarjeta en otra dirección, le dé un saldo o le revele información para usarla en otro lado. Su mejor arma son los datos personales que ya tiene: los de una cartera robada, los de una filtración masiva o los que la víctima publicó en redes. Su segunda arma es la presión: urgencia, llanto, enojo, «¿me va a dejar sin poder pagar el hospital?».

**El estafador llama al cliente haciéndose pasar por el banco o por el operador.** Es la variante más dañina hoy. El número que aparece en la pantalla puede ser falso: el **falseo del número que llama** (*caller ID spoofing*) es posible porque, en la telefonía, el número de origen lo declara quien origina la llamada. Algunos países ya exigen que los operadores firmen y verifiquen ese número con **STIR/SHAKEN** (*Secure Telephone Identity Revisited* y *Signature-based Handling of Asserted information using toKENs*, identidad telefónica segura revisada y manejo de información declarada basado en firmas), un marco del **IETF** (*Internet Engineering Task Force*, el grupo que publica las normas de Internet) y de la industria de EE. UU. que agrega una firma digital a la señalización **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) según la **RFC** 8224 (*Request for Comments*, petición de comentarios, el formato de los documentos de normas del IETF), pero no está en todas partes. La víctima ve «Banco Ejemplo», oye una voz amable que le habla de una compra sospechosa y, para «anularla», le pide el código que le acaba de llegar por **SMS** (*Short Message Service*, servicio de mensajes cortos). Ese código era la llave para entrar a su cuenta.

*Diagrama: **Vishing: el falso banco que pide el código.** Cuatro participantes: el estafador, la clienta, la app o web del banco y el sistema que envía los códigos. ① El estafador entra a la web del banco con el usuario de la clienta y pide recuperar la clave. ② El banco le envía a la clienta un código de un solo uso por SMS. ③ Al mismo tiempo, el estafador la llama mostrando un número falso del banco: «detectamos una compra sospechosa». ④ Le pide el código «para anular la compra». ⑤ La clienta se lo dicta. ⑥ El estafador escribe el código y entra a la cuenta. A la derecha, las fases: preparar, engañar y robar. La defensa está en ② y ④: el mensaje del código debe decir para qué es y que el banco nunca lo pide, y el banco nunca debe pedirlo por teléfono.* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-1))

Las defensas contra las dos direcciones se parecen:

- **Reglas que el banco cumple siempre y avisa a sus clientes.** «Banco Ejemplo nunca le pedirá por teléfono su clave, su código de un solo uso ni el código de seguridad de su tarjeta». Si la regla no tiene excepciones, el cliente sabe que quien se lo pide es un estafador.
- **Agentes formados para resistir la presión.** El estafador apuesta a que el agente quiera ayudar. Por eso el procedimiento no depende de la simpatía: si falta un factor, la operación no se hace, aunque la historia sea triste. El agente tiene una salida digna: «por su seguridad, ese cambio lo hacemos en la app o en la sucursal».
- **El flujo, no la persona, decide el nivel de verificación.** Es lo que veremos en la sección siguiente.

El área que busca patrones de fraude en todas las operaciones del banco es otra: su funcionamiento está en el curso [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

### Práctica (en el navegador): Qué datos tuyos ya podría tener un estafador

Vas a mirar una lista pública de grandes filtraciones de datos para ver qué tipo de información circula. No necesitas escribir tu correo ni registrarte.

1. Abre `https://haveibeenpwned.com/PwnedWebsites`, la lista de filtraciones que recopila el sitio Have I Been Pwned.
2. Recorre las más grandes y mira, en cada una, la lista de «datos comprometidos» (*compromised data*).
3. Cuenta en cuántas aparecen fechas de nacimiento, números de teléfono, direcciones físicas o respuestas a preguntas de seguridad.

**Qué observar:** muchos datos que se usan para «verificar identidad» por teléfono (fecha de nacimiento, dirección, número de documento, teléfono) aparecen una y otra vez en filtraciones. Por eso saber esos datos no prueba que quien llama sea el cliente: los tiene cualquiera que compró una base filtrada. Si quieres saber si tu propio correo aparece, el mismo sitio permite buscarlo, pero no es necesario para esta práctica.

## Autenticación por teléfono: preguntas, claves de un solo uso y voz, y sus límites ante las voces clonadas

**Identificar** es saber quién dice ser el que llama. **Autenticar** (*authenticate*) es comprobarlo. El **IVR** (*Interactive Voice Response*, respuesta de voz interactiva) de Banco Ejemplo identifica a Patricia por el número que llama y su documento (capítulo 4); eso alcanza para ofrecerle el bloqueo, pero no para todo. Los métodos de autenticación por teléfono se agrupan en tres tipos de **factor** (*factor*):

- **Algo que sabes**: una clave telefónica que se teclea en el IVR, o preguntas. Las **preguntas basadas en conocimiento** (*Knowledge-Based Authentication*, KBA) son de dos tipos: estáticas («¿cuál es su fecha de nacimiento?», «¿nombre de su primera mascota?») y dinámicas («¿cuál fue su último movimiento?», «¿cuánto pagó en su última factura?»). Las estáticas son débiles por lo que viste en la práctica: esos datos circulan. Por eso la guía de identidad digital del **NIST** (*National Institute of Standards and Technology*, el instituto de normas y tecnología de EE. UU.), la *Special Publication* (SP, publicación especial) 800-63B, no las incluye entre los tipos de autenticador válidos y prohíbe pedirlas al crear una clave. Las dinámicas resisten mejor, pero también se filtran o se adivinan.
- **Algo que tienes**: el celular registrado. Puede ser un **código de un solo uso** (*One-Time Password*, OTP) que llega por SMS, o una notificación en la app del banco que el cliente aprueba con su huella. El SMS tiene un punto débil: la **duplicación de la SIM** (*SIM swap*; la **SIM**, *Subscriber Identity Module*, es la tarjeta que identifica al celular en la red), en la que el estafador convence al operador móvil de pasar el número de la víctima a una SIM nueva y empieza a recibir sus códigos. NIST clasifica el SMS como un método «restringido» y recomienda mirar señales como un cambio reciente de SIM o una portabilidad antes de usarlo. La notificación en la app resiste mejor, porque está atada al aparato y no al número.
- **Algo que eres**: la **biometría de voz** (*voice biometrics*). El sistema compara la voz de quien llama con una «huella de voz» guardada antes, de forma activa (el cliente repite una frase) o pasiva (mientras conversa). Es cómoda y rápida.

El problema nuevo es la **voz clonada** (*voice cloning*): con unos segundos de audio de una persona, por ejemplo de un video en redes, las herramientas de **inteligencia artificial** (*Artificial Intelligence*, IA) generativa pueden imitar su voz con un realismo que engaña a familiares y, a veces, a los sistemas de biometría. Los proveedores agregan **detección de vida** (*liveness detection*), que busca señales de voz sintética, pero es una carrera entre atacantes y defensores. La conclusión práctica: **la voz ya no debería ser el único factor para nada importante**.

Ningún método es perfecto, y cada uno que se agrega demora y frustra a algunos clientes reales (la que olvidó su clave, el que cambió de celular). Por eso la regla de diseño es **autenticación proporcional al riesgo**:

*Diagrama: **Autenticación proporcional al riesgo.** Una escalera de tres peldaños, de abajo hacia arriba. Abajo, riesgo bajo: bloquear una tarjeta o consultar el estado de una falla. Basta con identificar (número que llama y documento), porque si lo pide un impostor, nadie pierde dinero. En el medio, riesgo medio: dar un saldo o los últimos movimientos. Se suma un factor: la clave telefónica o una pregunta dinámica. Arriba, riesgo alto: cambiar el celular registrado, reponer la tarjeta en otra dirección o subir un límite. Se exigen dos factores de tipos distintos, uno de ellos una aprobación en la app, y señales de riesgo como un cambio reciente de SIM. A la derecha, la flecha del tiempo y la fricción, que crecen con cada peldaño.* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-2))

Con esa regla, el bloqueo de Patricia salió rápido, como debía: bloquear una tarjeta es una acción que protege al cliente aunque la pida otro. El cambio de celular que pidió la falsa Patricia, en cambio, está arriba de la escalera: exigía aprobar la operación en la app del banco, que estaba en el celular de la verdadera Patricia. El ladrón tenía el documento, pero no el aparato.

> **Laboratorio interactivo: ¿Es el cliente?**
>
> Elige qué verificaciones exige el banco y para qué operación. El laboratorio simula 1.000 llamadas: la mayoría son clientes reales y algunas son impostores con datos filtrados, con la SIM de la víctima duplicada o con su voz clonada. Mira cuántos fraudes pasan, cuántos clientes reales se quedan sin poder hacer su trámite y cuántos segundos se van en verificar.
>
> Verificaciones que exige el banco (todas deben pasar):
>
> Simulación con probabilidades inventadas pero razonables, sobre 1.000 llamadas: 960 clientes reales y 40 impostores (24 con datos filtrados o de una cartera robada, 10 con la SIM de la víctima duplicada y 6 con su voz clonada). Los resultados son valores esperados, no una muestra al azar.
>
> Se usa en la página: https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-lab-1

## Pagos por teléfono y PCI DSS: pausar la grabación o capturar la tarjeta por tonos

Marcos Ibáñez, cliente de Fibra Ejemplo de la casa 37 de Las Acacias, está suspendido por una factura vencida. Llama para pagar con tarjeta y que le reconecten el servicio. Lucía puede cobrarle por teléfono, pero en el momento en que Marcos dicta los 16 dígitos, la fecha de vencimiento y el código de seguridad, el centro de contacto entra en el mundo de **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago).

PCI DSS es la norma que publica el **PCI Security Standards Council**, el consejo que fundaron las grandes marcas de tarjetas. Su versión vigente es la 4.0.1, de 2024. Se aplica a toda organización que guarda, procesa o transmite datos de tarjetas, y también a los sistemas conectados con ellas. Distingue dos clases de datos:

- **Datos del titular** (*cardholder data*): el número de la tarjeta (*Primary Account Number*, PAN), el nombre, la fecha de vencimiento. Se pueden guardar si hace falta, pero protegidos, por ejemplo ilegibles para quien no deba verlos.
- **Datos sensibles de autenticación** (*sensitive authentication data*): entre ellos, el **código de seguridad** de tres o cuatro cifras que va al dorso o al frente de la tarjeta (**CVV2**, *Card Verification Value 2*; **CVC2**, *Card Validation Code 2*; o **CID**, *Card Identification Number*, según la marca: tres nombres del mismo dato). **No se pueden guardar después de autorizar el pago, ni siquiera cifrados.**

Ahí está el problema de los centros de contacto: **la grabación**. Si Marcos dicta el código de seguridad y la llamada se graba, la grabación contiene un dato que la norma prohíbe conservar. Y si la grabación se transcribe con analítica de voz (capítulo 7), el dato termina además en un texto que se puede buscar. El PCI Security Standards Council publicó una guía específica para los pagos telefónicos, *Protecting Telephone-Based Payment Card Data*, que repasa las formas de evitarlo. Las tres más comunes:

1. **Pausar y reanudar la grabación** (*pause and resume*). El agente o, mejor, el sistema detiene la grabación mientras el cliente dicta y la reanuda después. Es barato, pero el agente sigue oyendo y viendo los datos, la pantalla donde los escribe queda dentro del alcance de la norma y, si la pausa falla o se olvida, el dato queda grabado.
2. **Llevar al cliente a un IVR de pago.** El agente transfiere la llamada a un menú automático donde el cliente teclea los datos, y la llamada vuelve al agente con el resultado. El agente no oye nada, pero el cliente siente que lo «sacaron» de la conversación.
3. **Captura por tonos con enmascaramiento** (*DTMF masking*). El cliente teclea los datos en su teléfono sin salir de la llamada. Una pieza de la plataforma intercepta los tonos **DTMF** (*Dual-Tone Multi-Frequency*, multifrecuencia de dos tonos, los sonidos de cada tecla, que la [RFC 4733](https://www.rfc-editor.org/rfc/rfc4733) define cómo viajan en una llamada por Internet), los manda directo al procesador de pagos y reemplaza el sonido por tonos planos, iguales para todas las teclas. Lucía ve en pantalla que se escribieron 16 dígitos, pero no cuáles; la grabación solo tiene pitidos iguales. Es la opción que más reduce el alcance de la norma, porque los datos nunca pasan por la red, las pantallas ni las grabaciones del centro.

*Diagrama: **El pago de Marcos con captura por tonos.** Cinco participantes: Marcos con su teléfono, la plataforma del centro de contacto con el módulo de captura, Lucía con su escritorio, la grabación y el procesador de pagos. ① Lucía activa el cobro desde su escritorio. ② Marcos teclea el número de la tarjeta, el vencimiento y el código de seguridad. ③ El módulo intercepta los tonos y los manda cifrados al procesador de pagos. ④ A Lucía y a la grabación les llegan tonos planos, iguales para cualquier tecla, y en pantalla solo asteriscos que van llenando cada campo. ⑤ El procesador autoriza el pago y devuelve el resultado y los últimos cuatro dígitos. ⑥ Lucía confirma el pago y reconecta el servicio. A la derecha, una franja marca lo que queda fuera del alcance de PCI DSS: el escritorio de Lucía y la grabación.* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-3))

Lo que pasa después del pago (la autorización, la red de la marca, el banco que emitió la tarjeta) es materia del curso [Procesadores de tarjetas](https://aaramirez.github.io/procesadores-de-tarjetas/temario.html).

### Práctica (en el navegador): Lee lo que dice la guía oficial sobre los pagos por teléfono

Vas a abrir la guía pública del PCI Security Standards Council sobre pagos telefónicos. Es un PDF en inglés, gratuito y sin registro.

1. Abre `https://listings.pcisecuritystandards.org/documents/Protecting_Telephone_Based_Payment_Card_Data_v3-0_nov_2018.pdf`.
2. En la tabla de «datos de la cuenta» del comienzo, separa los datos del titular de los datos sensibles de autenticación.
3. Busca (con Ctrl+F o Cmd+F) las palabras `recording` y `DTMF` y lee los párrafos donde aparecen.
4. Busca el anexo con el proceso de decisión sobre las grabaciones de llamadas y recórrelo con el caso de Marcos.

**Qué observar:** la guía insiste en que el teléfono no es una excepción: si el centro recibe los datos de la tarjeta por voz, las personas, los procesos y los sistemas que los tocan quedan dentro de la norma. Fíjate en que anotar los datos en un papel o dejarlos en un contestador también cuenta como guardarlos. La guía es de 2018 y la norma vigente es la 4.0.1; la guía no reemplaza a la norma, y así lo aclara al pie de cada página.

## Datos personales en grabaciones y pantallas

Las tarjetas son el caso más regulado, pero no el único. Cada llamada que graba Contacto Uno contiene **datos personales**: el nombre de Héctor, su dirección, su número de documento, a veces información de salud («necesito el servicio porque mi madre usa un equipo médico») o financiera. La pantalla de Gabriel muestra los movimientos de la cuenta de Patricia. Las leyes de protección de datos de cada país dicen para qué se pueden usar, cuánto tiempo se guardan y quién puede verlos; el tema a fondo está en el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). En el centro de contacto se traduce en prácticas concretas:

- **Mostrar lo mínimo.** La ficha de Patricia muestra la tarjeta como `•••• 4417`, no completa. El agente ve lo que necesita para su tarea y nada más. Esto se llama **enmascaramiento** (*masking*) de datos en pantalla.
- **Avisar y conservar lo justo.** El aviso de que la llamada se graba va al principio (capítulo 2), y la grabación se borra cuando se cumple el plazo que fija la ley o el contrato, no «cuando se llene el disco».
- **Controlar quién escucha.** Las grabaciones se guardan cifradas, y cada vez que alguien escucha una queda registrado quién, cuándo y por qué. Paula, de calidad, puede escuchar las de su cola; un agente, no las de sus compañeros.
- **Limpiar las transcripciones.** Si la analítica de voz transcribe todas las llamadas, un filtro de **redacción automática** (*redaction*) borra del texto números de tarjeta, documentos y claves que se hayan dicho en voz alta.
- **El puesto limpio.** Nada de papeles con datos de clientes en el escritorio ni celulares personales en la sala, y bloqueo de pantalla al levantarse. En el trabajo desde casa (capítulo 12), las mismas reglas se apoyan en la plataforma: sin descargas, sin capturas de pantalla, sesión que se cierra sola.

## Fraude telefónico contra el propio centro: llamadas a destinos caros y abuso de troncales

El centro de contacto también es víctima. Su central tiene troncales capaces de llamar a cualquier parte del mundo, y eso vale dinero para un delincuente.

El **fraude de tarifa** (*toll fraud*) consiste en usar la central de otro para hacer llamadas que paga la víctima. La variante más rentable es el **fraude de reparto de ingresos internacional** (*International Revenue Share Fraud*, IRSF): el delincuente consigue números de destinos con tarifas muy altas (algunos países chicos, servicios satelitales, números de tarificación especial) con un acuerdo para quedarse con parte de lo que esas llamadas generan. Después entra a una central ajena y la hace llamar a esos números durante horas, casi siempre de noche o en un fin de semana largo, cuando nadie mira. Cuando el operador manda la factura, el dinero ya se repartió.

¿Cómo entra a la central? Por las mismas puertas de siempre: extensiones SIP con claves débiles o de fábrica que se prueban con programas automáticos desde Internet, un buzón de voz que permite «llamar a un número externo», una cuenta de un agente remoto robada o un servidor expuesto sin actualizar.

*Diagrama: **Fraude de tarifa: cómo se abusa de una central.** Cinco participantes en columnas: el atacante en Internet, el **SBC** (*Session Border Controller*, controlador de borde de sesión), la central con sus extensiones, el operador con sus troncales y los números de tarifa alta. El tiempo corre hacia abajo. ① El atacante prueba miles de claves contra las extensiones SIP. ② Halla una débil y se registra como si fuera un teléfono del centro. ③ La central, que confía en sus extensiones, deja salir llamadas internacionales. ④ El operador las cursa a esos números y factura al centro. ⑤ El dueño de los números cobra y reparte lo cobrado con el atacante. Junto a cada paso, en verde, su defensa. A la derecha, las fases: entrar (minutos), abusar (horas, de noche) y cobrar (días después).* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-4))

Las defensas son simples y casi siempre se descuidan. Julián, el jefe de tecnología, las tiene en una lista:

- **El SBC como portero** (capítulo 3): solo deja registrarse a los teléfonos y agentes conocidos, bloquea las direcciones que fallan muchas veces y oculta la central de Internet.
- **Claves fuertes** en cada extensión y cuenta, y ninguna clave de fábrica.
- **Plan de marcación cerrado**: una cola de atención entrante no necesita llamar a otros países. Lo que no se usa, se prohíbe en la central.
- **Topes y alertas**: límite de llamadas simultáneas hacia afuera, límite de gasto diario con el operador y una alarma cuando el tráfico internacional sale de lo normal, sobre todo de noche.
- **Revisión de registros**: los **CDR** (*Call Detail Records*, registros detallados de llamadas) del capítulo 11 también sirven para esto. Cien llamadas a un mismo país a las tres de la mañana de un domingo no son normales.

Hay otra variante que no ataca la central sino a los clientes: el **wangiri** (en japonés, «un timbre y cortar»), llamadas perdidas desde números de tarifa alta para que la víctima devuelva la llamada y pague. En un centro de contacto aparece cuando un marcador o un agente devuelve llamadas perdidas sin revisar el destino.

## Continuidad: sitios alternos, desborde a otro centro y el mensaje cuando todo falla

Lunes, 9:10. En el sitio principal de Contacto Uno, una obra en la calle corta los dos enlaces de fibra del edificio, que pasaban por el mismo ducto. La central, el SBC y 31 de los 43 agentes de la cola de Fibra Ejemplo quedan desconectados. En otra ciudad, el sitio alterno de Contacto Uno sigue funcionando, con 12 agentes de esa misma cola conectados. ¿Cuántas llamadas se pierden?

Depende de decisiones que se tomaron meses antes. La **continuidad del negocio** (*business continuity*) es el conjunto de planes para seguir operando cuando algo grave falla; la norma internacional de referencia es la **ISO 22301**, de la **ISO** (*International Organization for Standardization*, organización internacional de normalización), que fija los requisitos de un sistema de gestión de la continuidad del negocio. En un centro de contacto, el plan responde tres preguntas.

**¿A dónde van las llamadas si el sitio principal no contesta?** Si el número 0800 apunta solo a la central del sitio principal, cuando esa central cae no importa que el alterno tenga agentes: las llamadas no llegan a ninguna parte. El **desborde entre sitios** (*site failover*) necesita que el número pueda entregarse por otro camino: troncales del operador hacia los dos sitios, con una regla en la red del operador que mande las llamadas al alterno si el principal no responde, o una plataforma en la nube (capítulo 12) que no depende de ningún edificio del centro. Si el cambio es automático tarda segundos o minutos; si hay que llamar al operador y abrir un caso, puede tardar una hora.

**¿Quién atiende?** El alterno tiene pocos puestos. El plan dice cuántos agentes del principal pueden trasladarse o conectarse desde casa, cuánto tardan y qué colas se priorizan. En la cola del banco, el bloqueo de tarjetas no puede esperar; las consultas de factura, sí.

**¿Qué oye el cliente si nadie puede atender?** El **mensaje de contingencia**: un anuncio grabado de antemano que vive fuera del centro, en la red del operador o en la nube, y que se activa cuando no hay ningún sitio disponible. «Estamos con una falla técnica; para bloquear su tarjeta, use la app o marque la opción 1». Una llamada que oye eso se pierde igual, pero el cliente sabe qué pasa y qué hacer. Una llamada que da tono de ocupado o silencio deja al cliente sin nada, y vuelve a llamar diez veces.

Dos medidas resumen cuánto aguanta el plan: el **tiempo objetivo de recuperación** (*Recovery Time Objective*, RTO), cuánto puede tardar el servicio en volver, y el **punto objetivo de recuperación** (*Recovery Point Objective*, RPO), cuántos datos se pueden perder, por ejemplo las grabaciones de los últimos minutos. Un plan sin pruebas es solo un documento: los centros serios apagan un sitio a propósito, una o dos veces al año, en una hora de poco tráfico, para comprobar que el desborde funciona.

*Diagrama: **Cómo sigue atendiendo Contacto Uno cuando cae un sitio.** Cinco participantes: los clientes, la red del operador, el sitio principal, el sitio alterno y los agentes que se conectan desde casa. El tiempo corre hacia abajo. ① Los clientes llaman al 0800. ② La red prueba el camino normal al principal y no hay respuesta: los dos enlaces cortados pasaban por el mismo ducto. ③ La regla de desborde de la red lo detecta; es automática en segundos o manual en hasta una hora. ④ La red manda las llamadas al alterno, donde 12 agentes atienden enseguida. ⑤ Los agentes del principal se conectan desde casa y están listos en unos 30 minutos. ⑥ Si nadie puede atender, la red reproduce el mensaje de contingencia. A la derecha, las fases: camino normal, desborde y último recurso.* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-5))

> **Laboratorio interactivo: Se cae un sitio**
>
> Es lunes en la hora pico y la cola de Fibra Ejemplo recibe 420 llamadas por hora. Elige a qué minuto se corta el sitio principal, si hay desborde hacia el alterno y cuánto tarda, cuántos agentes del principal se conectan desde casa y si hay mensaje de contingencia. Mira, en cinco minutos de cada barra, cuántas llamadas se atienden, cuántas oyen el mensaje y cuántas se pierden sin aviso.
>
> Modelo simplificado: llegan 35 llamadas cada cinco minutos (420 por hora) y cada agente atiende una llamada cada 320 s. Antes del corte hay 43 agentes: 31 en el sitio principal y 12 en el alterno. Sin desborde, el 0800 solo llega a la central del principal. Los agentes que se conectan desde casa tardan 30 minutos en estar listos. Las llamadas que no caben se cuentan como perdidas (abandonos u ocupado); con el mensaje, las que no pueden llegar a ningún agente lo oyen.
>
> Se usa en la página: https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-lab-2

> **Un caso real.** Un centro de contacto de la región tenía dos enlaces de fibra a su edificio, de dos operadores distintos, y lo consideraba redundante. Una mañana, una máquina que abría una zanja en la vereda cortó los dos a la vez: aunque eran de operadores diferentes, entraban al edificio por el mismo ducto. El desborde de los números al sitio alterno estaba contratado, pero era manual: hubo que llamar a los operadores, que tardaron casi una hora en aplicarlo. Desde entonces, el centro exige que sus enlaces lleguen por caminos físicos distintos, tiene el desborde automático configurado en la red de los operadores y prueba el apagado del sitio principal dos veces al año.

## Repaso: las dos llamadas del curso, de punta a punta

Es hora de juntar todo. Las dos llamadas que recorrieron el curso tocaron cada pieza de Contacto Uno, y cada pieza dejó un número.

*Diagrama: **Las dos llamadas, pieza por pieza.** Dos filas de cajas, una por llamada, que avanzan de izquierda a derecha por las mismas estaciones: red y central, IVR, cola y **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas), ficha y **CTI** (*Computer Telephony Integration*, integración de telefonía y computación), conversación y grabación, cierre y métricas. Arriba, Héctor, lunes 9:00, con sus datos en cada estación: el 0800-555-0100, el aviso de falla masiva, 16 segundos de espera entre 43 agentes, la ficha con su **ONT** (*Optical Network Terminal*, terminal de red óptica), 320 segundos de **AHT** (*Average Handling Time*, tiempo medio de atención) y la tipificación «falla masiva». Abajo, Patricia, domingo 22:40: el 0800-555-0200, la identificación con su documento, 11 segundos de espera entre 7 agentes, la ficha con la tarjeta 4417, el bloqueo y 240 segundos de AHT. Debajo de cada estación, el número del capítulo que la explica; cada caja lleva a ese capítulo.* ([ver el diagrama](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html#13-diagrama-6))

**La llamada de Héctor.** El lunes a las 8:40 se corta un cable de distribución en Las Acacias, y a las 9:00 Héctor Salinas, de la casa 118, llama al 0800-555-0100. Un centro de contacto es una cadena de sistemas alrededor de personas ([capítulo 1](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html)), y su llamada es una secuencia de estados con tiempos medibles ([capítulo 2](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html)). Entra por una troncal SIP, pasa el SBC y la central la manda al menú de Fibra Ejemplo ([capítulo 3](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html)). El IVR lo reconoce por su número, consulta el estado de la red y le avisa de la falla masiva antes de que la cuente; él igual pide un agente ([capítulo 4](https://aaramirez.github.io/call-center/04-ivr.html)). El ACD lo pone en la cola de Fibra Ejemplo y, a los 16 segundos, se lo entrega a Lucía, la agente libre que más esperaba ([capítulo 5](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html)). La ficha aparece sola, con el estado de su ONT, y Lucía no le pregunta nada que el sistema ya sepa ([capítulo 6](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html)). La conversación se graba y quizá Paula la evalúe con su pauta ([capítulo 7](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html)). Había 43 agentes porque Sergio los calculó con **Erlang C** (la fórmula de colas que dice cuántos agentes hacen falta) para esa media hora ([capítulo 8](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html)). Cuando vuelva el servicio, un aviso saliente por SMS o una llamada automática le puede ahorrar otra llamada ([capítulo 9](https://aaramirez.github.io/call-center/09-marcadores-salientes.html)), y si Héctor prefiere escribir por WhatsApp, la historia sigue siendo la misma ([capítulo 10](https://aaramirez.github.io/call-center/10-omnicanalidad.html)). Su llamada suma 320 segundos al AHT de la cola y cuenta para el 80/20, para el abandono y, si no vuelve a llamar en siete días, para el **FCR** (*First Contact Resolution*, resolución al primer contacto) ([capítulo 11](https://aaramirez.github.io/call-center/11-metricas.html)). Todo eso puede correr en un servidor propio o en una plataforma alquilada en la nube ([capítulo 12](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html)), y si a las 9:10 se cae el edificio, su llamada depende del plan de continuidad de este capítulo.

**La llamada de Patricia.** El domingo a las 22:40, a Patricia Rojas le roban la cartera y llama al 0800-555-0200. El centro es el mismo, pero un banco cambia la urgencia y la identidad lo es todo ([capítulo 1](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html)). Su llamada recorre los mismos estados, más cortos ([capítulo 2](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html)), entra por la misma central ([capítulo 3](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html)) y el IVR la identifica por su número y su documento y le ofrece el bloqueo en autoservicio; ella pide hablar con alguien ([capítulo 4](https://aaramirez.github.io/call-center/04-ivr.html)). En la cola nocturna del banco, con 7 agentes y 4 Erlang, espera 11 segundos ([capítulo 5](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html)) y la atiende Gabriel, con la ficha de su tarjeta 4417 en pantalla ([capítulo 6](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html)). Si hubiera dictado datos de una tarjeta, la grabación tendría que haberse cuidado ([capítulo 7](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) y este capítulo). Que haya 7 agentes a esa hora, con una ocupación del 57 %, es una decisión de fuerza de trabajo: una cola chica necesita holgura ([capítulo 8](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html)). Al día siguiente, el banco puede llamarla o escribirle para confirmar la tarjeta nueva, siempre dentro de las reglas de contacto ([capítulo 9](https://aaramirez.github.io/call-center/09-marcadores-salientes.html)), y si ella sigue por WhatsApp, el agente ve el bloqueo de anoche ([capítulo 10](https://aaramirez.github.io/call-center/10-omnicanalidad.html)). Su llamada suma 240 segundos al AHT de su cola ([capítulo 11](https://aaramirez.github.io/call-center/11-metricas.html)); la cola nocturna podría atenderse desde casa en una plataforma en la nube ([capítulo 12](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html)). Y veinticinco minutos después, cuando la falsa Patricia pidió cambiar el celular, fue el flujo de autenticación de este capítulo el que la protegió.

Las dos llamadas muestran lo mismo desde dos lados: cada pieza existe para que la persona correcta atienda con la información correcta, y cada atajo que se agrega para atender más rápido tiene que pasar la pregunta de este capítulo: ¿a quién más le abre la puerta?

> **En la práctica.** Tres preguntas para cualquier cambio en un centro de contacto, venga de donde venga. ¿Qué puede hacer con esto alguien que se haga pasar por el cliente? ¿Qué datos nuevos quedan grabados, en pantalla o en un registro, y quién los podrá ver? ¿Qué pasa con esto si mañana se cae el sitio principal? Si un cambio que acorta el AHT no tiene respuesta para las tres, todavía no está listo.

**Lo que te llevas:** cada atajo para atender más rápido es una puerta para el estafador; la seguridad del centro de contacto se diseña en el flujo, no se agrega después.

### Pruébate

- **¿Por qué saber la fecha de nacimiento y el número de documento no prueba que quien llama sea el cliente?**
  Respuesta: Porque esos datos aparecen en carteras robadas, filtraciones masivas y redes sociales. Por eso la guía SP 800-63B del NIST no acepta las preguntas de conocimiento como autenticador.
- **¿Qué es la duplicación de la SIM y a qué método de autenticación afecta?**
  Respuesta: El estafador logra que el operador pase el número de la víctima a una SIM nueva y recibe sus SMS. Afecta a los códigos de un solo uso por SMS y a cualquier verificación basada en el número que llama.
- **¿Por qué el bloqueo de una tarjeta puede pedir poca verificación y el cambio del celular registrado mucha?**
  Respuesta: Porque un bloqueo pedido por un impostor no le roba dinero a nadie, mientras que cambiar el celular le da al estafador el control de los códigos y de la cuenta. La verificación se hace proporcional al riesgo.
- **¿Qué dato de una tarjeta prohíbe PCI DSS guardar después de autorizar el pago, aunque esté cifrado?**
  Respuesta: El código de seguridad (CVV2, CVC2 o CID), que es un dato sensible de autenticación. Por eso no puede quedar en las grabaciones.
- **¿Qué ventaja tiene la captura por tonos con enmascaramiento sobre pausar la grabación?**
  Respuesta: Los datos de la tarjeta no pasan por los oídos del agente, su pantalla ni la grabación: van directo al procesador de pagos. Pausar depende de que alguien recuerde hacerlo, y el agente sigue oyendo y escribiendo los datos.
- **Un centro tiene un sitio alterno con agentes, pero su 0800 apunta solo a la central del sitio principal. ¿Qué pasa si el principal se cae?**
  Respuesta: Las llamadas no llegan a ninguna parte aunque el alterno tenga agentes libres. Hace falta desborde en la red del operador o una plataforma que no dependa del edificio, y un mensaje de contingencia fuera del centro.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona por dentro la firma de STIR/SHAKEN y qué significan sus niveles de confianza A, B y C?
   Pista: busca «SHAKEN attestation levels [RFC 8588](https://www.rfc-editor.org/rfc/rfc8588)».
2. ¿Qué es la autenticación resistente al phishing y por qué las llaves FIDO2 o las *passkeys* lo son y un código por SMS no?
   Pista: busca «phishing-resistant authenticator FIDO2».
3. ¿Qué es la tokenización de tarjetas y en qué se diferencia de cifrar el número?
   Pista: busca «tokenización PAN PCI».
4. ¿Qué obliga la ley de protección de datos de tu país respecto a grabar llamadas: aviso, consentimiento, plazo?
   Pista: busca la ley de datos personales de tu país y «grabación de llamadas».
5. ¿Qué es un análisis de impacto en el negocio (BIA) y cómo se usa para fijar el RTO de cada servicio?
   Pista: busca «business impact analysis RTO».

### Para saber más

- [PCI DSS: el estándar y sus documentos (PCI Security Standards Council, inglés)](https://www.pcisecuritystandards.org/standards/pci-dss/) · norma
- [Protecting Telephone-Based Payment Card Data, guía de pagos telefónicos (PCI SSC, inglés)](https://listings.pcisecuritystandards.org/documents/Protecting_Telephone_Based_Payment_Card_Data_v3-0_nov_2018.pdf) · guía
- [NIST SP 800-63B: autenticación y gestión de autenticadores (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · norma
- [RFC 8224: identidad autenticada en SIP, la base de STIR (inglés)](https://www.rfc-editor.org/rfc/rfc8224) · norma
- [Protección de datos: el curso](https://aaramirez.github.io/proteccion-de-datos/temario.html) · curso
