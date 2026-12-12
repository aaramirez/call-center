---
titulo: "La central telefónica y las troncales SIP"
curso: "Cómo funciona un call center"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La central telefónica y las troncales SIP

*Toda llamada entra por un tubo de capacidad fija y la recibe un programa que decide a dónde va. Este capítulo abre la central del centro de contacto, sus reglas de marcación, las troncales que la conectan con el mundo, la puerta de seguridad que la protege y el puesto donde trabaja el agente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html.

Son las 8:55 del lunes. Julián, el jefe de tecnología de Contacto Uno, mira en su pantalla un número que casi nadie más en el edificio conoce: cuántas llamadas hay abiertas en las troncales en este momento. Marca 31. En cinco minutos empieza la hora más cargada de la semana y, desde las 8:40, hay una falla en Las Acacias que hace sonar más los teléfonos de Fibra Ejemplo. Julián sabe que el número de agentes es asunto de Sergio, pero el número de llamadas que caben a la vez por los tubos que conectan el centro con el mundo es asunto suyo. Si ese tubo se llena, la siguiente persona que marque el 0800 no oirá un menú ni una música: oirá el tono de ocupado, y el centro de contacto ni siquiera sabrá que llamó.

En el capítulo anterior, la llamada de Héctor pasó por la troncal, el **SBC** (*Session Border Controller*, controlador de borde de sesión: el equipo que vigila la entrada de la voz) y la central en cuatro segundos. Este capítulo se detiene en esos cuatro segundos: qué es una central, cómo decide a dónde va cada número, qué es una troncal y cuántas hacen falta, qué hace la puerta de seguridad de la voz y con qué trabaja el agente en su puesto.

## De la operadora con cables a la central por software

> **Imagínalo así.** Piensa en las películas antiguas: una señorita con auriculares frente a un tablero lleno de agujeros y cables. Suena un timbre, ella enchufa un cable, pregunta «¿con quién lo comunico?», y conecta ese cable al agujero de la oficina que corresponde. Si la oficina está ocupada, dice «la línea está ocupada, ¿desea esperar?». Si todas las líneas que salen del edificio están en uso, nadie más puede llamar hacia afuera hasta que alguien cuelgue. Una central moderna hace exactamente eso, millones de veces más rápido y sin la señorita: recibe la llamada, decide con qué conectarla y sabe cuántas líneas quedan libres.

Ese tablero se llamaba **cuadro conmutador** (*switchboard*), y cada empresa grande tenía el suyo para repartir las llamadas entre sus oficinas. A esa central privada, que conecta los teléfonos internos de una empresa entre sí y con la red pública, se le llama **PBX** (*Private Branch Exchange*, central privada).

La historia de la PBX tiene cuatro etapas, y en todas la idea es la misma:

1. **Manual.** La operadora conecta con cables. Hasta los años sesenta en muchas empresas.
2. **Electromecánica y luego digital.** Relés primero y, desde los años ochenta, computadoras especializadas que conectan las llamadas en forma digital. La voz viaja por circuitos dedicados: cada llamada ocupa un canal fijo de principio a fin. A esa forma de transmitir, en la que cada conversación tiene su turno fijo en un cable compartido, se le llama **TDM** (*Time Division Multiplexing*, multiplexación por división de tiempo).
3. **IP.** Desde los años 2000, la central es un programa que corre en un servidor común y la voz viaja como paquetes de datos por la red de la empresa. Los teléfonos se conectan al mismo cable que las computadoras. Es la **IP-PBX**.
4. **En la nube.** La central ya no está en el edificio: se alquila como un servicio y los agentes se conectan a ella por Internet. El capítulo [El contact center en la nube](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html) cuenta qué cambia.

*Diagrama: **Cuatro generaciones de la central.** De izquierda a derecha: la operadora con su cuadro de cables, la central digital en un armario con sus tarjetas, la central IP como un programa en un servidor y la central en la nube, alquilada por Internet. Debajo de cada una, cómo viaja la voz: por cables dedicados, por canales fijos de un circuito digital, por paquetes en la red de la empresa y por paquetes a través de Internet. La función no cambia: recibir la llamada, decidir a dónde va y contar las líneas libres.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-1))

En un centro de contacto, la central tiene un trabajo más exigente que en una oficina. En una oficina, la mayoría de las llamadas son internas o salientes, y pocas suenan a la vez. En Contacto Uno, a las nueve de un lunes, entran decenas de llamadas por minuto, cada una tiene que ir a un **IVR** (*Interactive Voice Response*, respuesta de voz interactiva), una cola o un agente, y ninguna puede perderse. Por eso la central de un centro de contacto casi siempre trabaja junto al IVR y al **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas), y muchos productos traen las tres cosas en el mismo paquete.

## La central telefónica (PBX): extensiones, grupos y planes de marcación

La central tiene tres conceptos que conviene conocer.

**Extensiones** (*extensions*). Cada teléfono interno tiene un número corto, por ejemplo de cuatro dígitos. En Contacto Uno, los puestos de los agentes usan números que empiezan con 2: el de Lucía es una extensión 2XXX y el de Mónica, otra. Una extensión no es un aparato, sino una cuenta: Lucía puede iniciar sesión en cualquier puesto y su extensión la sigue.

**Grupos** (*ring groups* o *hunt groups*). Un número que hace sonar varias extensiones, todas a la vez o una tras otra hasta que alguien conteste. Es la forma más simple de repartir llamadas y sirve para una oficina chica. Un centro de contacto necesita más: colas con espera, reglas de prioridad y métricas. Eso es el **ACD** (*Automatic Call Distribution*, distribución automática de llamadas), y la central le entrega las llamadas a él. El capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html) lo explica.

**El plan de marcación** (*dial plan*). Es el conjunto de reglas con que la central decide qué hacer con cada número. Se lee de arriba hacia abajo y cada regla tiene dos partes: un patrón que dice qué números le corresponden y una acción que dice qué hacer con ellos. Las reglas pueden depender del número marcado, del número que llama, de la hora o del estado de una cola.

El plan de marcación de Contacto Uno, simplificado, se parece a esto:

| Si llega… | Haz esto |
|---|---|
| Una llamada al 0800-555-0100 | Mándala al IVR de Fibra Ejemplo |
| Una llamada al 0800-555-0200 | Mándala al IVR de Banco Ejemplo |
| Un número de cuatro dígitos que empieza con 2 | Llama a esa extensión |
| Un 9 seguido de un número externo, desde un supervisor | Sácala por la troncal |
| Un 9 seguido de un número externo, marcado a mano por un agente | Recházala con un mensaje |
| Cualquier otra cosa | Mensaje de «número no válido» |

La cuarta y la quinta fila limitan el marcado libre hacia afuera: solo los supervisores pueden sacar una llamada marcando el 9, y la de un agente se rechaza. Eso no impide las salientes del trabajo. La cobranza, la confirmación de visitas técnicas y las devoluciones de llamada las lanza el marcador o el ACD con un perfil saliente propio, que trae su lista de números y sale por la troncal sin pasar por esa regla; el agente solo participa cuando el cliente contesta. El capítulo [Marcadores salientes](https://aaramirez.github.io/call-center/09-marcadores-salientes.html) las explica.

Y algunas reglas condicionales: si la cola de Fibra Ejemplo tiene más de cierta cantidad de llamadas esperando, las nuevas se desbordan al sitio alterno de Contacto Uno en otra ciudad; si alguien llama a la línea de ventas fuera de horario, oye un mensaje con el horario.

En las centrales de código abierto, el plan de marcación se escribe en un archivo de texto. En Asterisk, por ejemplo, se escribe en `extensions.conf` y una regla para las extensiones de los agentes se parece a esto, donde `_2XXX` quiere decir «un 2 seguido de tres dígitos cualesquiera»:

```
[agentes]
exten => _2XXX,1,Dial(PJSIP/${EXTEN},20)
 same => n,VoiceMail(${EXTEN})
```

Se lee así: si se marca un número de cuatro dígitos que empieza con 2, primero haz sonar esa extensión durante 20 segundos; si no contesta, mándala a su buzón de voz. Las plataformas comerciales y las de la nube hacen lo mismo con un editor gráfico de flujos, arrastrando cajas.

*Diagrama: **El plan de marcación de Contacto Uno.** A la izquierda, la central recibe un número. Las reglas se prueban de arriba hacia abajo, como un árbol de decisiones. El 0800-555-0100 va al IVR de Fibra Ejemplo y, si la cola está desbordada, al sitio alterno. El 0800-555-0200 va al IVR de Banco Ejemplo. Los números 2XXX van a las extensiones de los agentes y, si no contestan, al buzón. El 9 más un número externo sale por la troncal solo si quien marca es supervisor. Todo lo demás termina en un mensaje de número no válido. Cada hoja del árbol es un destino.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-2))

Un plan de marcación es poder y es riesgo. Una regla mal escrita puede mandar todas las llamadas del banco al IVR del operador, o dejar que cualquier extensión llame a números internacionales caros. Por eso Julián prueba cada cambio con llamadas de prueba antes de aplicarlo, y por eso conviene que lo pruebes tú también.

> **Laboratorio interactivo: Plan de marcación**
>
> Cambia las reglas de la central: a dónde va cada número gratuito, quién puede sacar llamadas al exterior y qué pasa cuando la cola de Fibra Ejemplo se llena. Después elige una llamada o escribe un número, indica quién marca (un cliente, un agente, una supervisora o el marcador) y aprieta «Llamar» para ver qué reglas recorre y a dónde llega.
>
> Se usa en la página: https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-lab-2

## Troncales: de los circuitos E1 a las troncales SIP

Una **troncal** (*trunk*) es la conexión entre la central del centro de contacto y la red pública. Por ella entran las llamadas de los clientes y salen las del marcador y los agentes. Lo importante de una troncal es cuántas llamadas lleva a la vez, y eso depende de su tipo.

### El circuito E1

Durante décadas, la troncal típica fue el **E1**, un circuito digital normalizado por la **UIT-T** (*ITU-T*, el sector de normalización de la Unión Internacional de Telecomunicaciones; recomendación G.704) que se usa en casi todo el mundo salvo Norteamérica y Japón. Un E1 transmite 2,048 Mbit/s divididos en 32 turnos fijos (*timeslots*) de 64 kbit/s. Uno se usa para sincronizar, otro para la señalización (los mensajes de «llamada entrante al número tal», «contestó», «colgó») y los otros **30 llevan voz**: un E1 son 30 llamadas a la vez, ni una más. En Norteamérica se usa el **T1**, con 24 canales en 1,544 Mbit/s.

Cada canal de 64 kbit/s lleva una llamada con el **códec** (*codec*, codificador-decodificador) **G.711** (UIT-T G.711), la forma estándar de convertir la voz en números: 8.000 muestras por segundo de 8 bits cada una. Es la calidad de la telefonía de toda la vida.

Un centro de contacto que necesitaba 60 llamadas a la vez contrataba dos E1, con dos cables físicos y dos tarjetas en la central. Si al año siguiente necesitaba 70, tenía que contratar un tercero completo, aunque usara solo 10 canales de los 30 nuevos, y esperar semanas a que el operador lo instalara.

### La troncal SIP

Hoy casi todos los centros usan **troncales SIP** (*SIP trunks*). En lugar de un circuito con canales fijos, la troncal es una conexión de datos (por Internet o, mejor, por un enlace privado con el operador) por la que viajan llamadas de voz sobre IP. La llamada se arma y se cierra con mensajes **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) y la voz viaja en paquetes **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real); cómo funcionan por dentro está en el capítulo [Voz sobre IP de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html).

Con una troncal SIP, la capacidad ya no la fijan los cables sino dos números:

- **Las sesiones simultáneas contratadas** (*concurrent sessions* o *channels*): cuántas llamadas a la vez permite el operador. Se contratan de a una o de a diez, y se pueden ampliar en horas.
- **El ancho de banda del enlace**: cada llamada en G.711 ocupa unos 64 kbit/s de voz más las cabeceras de los paquetes, unos 80 kbit/s por sentido medidos en IP con paquetes cada 20 milisegundos. Con códecs comprimidos se ocupa menos, a cambio de algo de calidad.

*Diagrama: **E1 frente a troncal SIP.** Arriba, un E1: un tubo dividido en 32 carriles iguales; uno sincroniza, otro lleva la señalización y 30 llevan voz. Si llega la llamada 31, no hay carril y suena ocupado. Abajo, una troncal SIP: un tubo de datos donde las llamadas viajan como paquetes, con un límite de sesiones contratadas y un ancho de banda; ampliar es cambiar un número en el contrato. A la derecha, la comparación: capacidad, cómo se amplía, qué pasa si se corta y cuánto tarda en instalarse.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-3))

La troncal SIP tiene otras ventajas que importan en un centro de contacto. Se puede contratar con dos operadores a la vez y repartir las llamadas, para que una falla de uno no deje mudo al centro. Se puede llevar al sitio alterno con un cambio de configuración. Y el operador puede entregar en la misma troncal números de varias ciudades o países.

Para encontrar los servidores del operador, la central suele usar el **DNS** (*Domain Name System*, sistema de nombres de dominio), el mismo directorio que traduce nombres de páginas web a direcciones. Un tipo especial de registro, el **SRV** (*service record*, registro de servicio), dice qué servidores atienden SIP para un dominio, en qué puerto y en qué orden de preferencia. Si el primero no responde, la central prueba el siguiente.

*Diagrama: **Cómo la central encuentra los servidores SIP con el DNS.** Cuatro participantes: la central, el DNS y dos servidores del operador, uno preferido (sip1) y otro de respaldo (sip2). El tiempo corre hacia abajo. ① La central pregunta por el registro SRV del dominio del operador. ② El DNS responde con dos servidores y su prioridad: sip1 con 10 y sip2 con 20. ③ y ④ La central pregunta la dirección IP de sip1 y la recibe. ⑤ Manda a sip1 el pedido de llamada (**INVITE**, el mensaje SIP que pide abrir una llamada) y no hay respuesta: espera unos segundos. ⑥ Prueba con sip2, el de prioridad 20. ⑦ sip2 contesta con 200 OK y la llamada sigue. A la derecha, los cuatro datos de un registro SRV: prioridad, peso, puerto y nombre del servidor.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-6))

### Práctica (en la terminal): Busca los servidores SIP de un proveedor público

Vas a consultar en el DNS, con un comando de solo lectura, qué servidores atienden llamadas SIP para el dominio de un servicio público de voz sobre IP (Linphone, un proyecto de código abierto). Es la misma consulta que hace una central cuando su troncal está configurada con un nombre de dominio. No te conectas a ningún servidor de voz: solo preguntas al directorio.

```
# Windows
nslookup -type=SRV _sip._udp.sip.linphone.org
nslookup -type=SRV _sips._tcp.sip.linphone.org

# macOS y Linux
dig SRV _sip._udp.sip.linphone.org +short
dig SRV _sips._tcp.sip.linphone.org +short
```

1. Mira la primera respuesta: cada línea tiene una prioridad, un peso, un puerto y el nombre de un servidor.
2. Compara las dos consultas: la primera pregunta por SIP sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario: envía sin pedir confirmación) y la segunda por SIP cifrado (`sips`) sobre **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión: confirma cada envío).
3. Fíjate si hay más de un servidor y cuál tiene el número de prioridad más bajo.

**Qué observar:** en SIP sin cifrar aparece el puerto 5060, el puerto estándar de SIP; en SIP cifrado, el 5061 y a veces el 443. Cuando hay varios servidores, el de número de prioridad más bajo es el preferido y los demás son el respaldo: si el primero no responde, la central prueba el siguiente. Así se arma la redundancia de una troncal sin cambiar nada en la central. Los nombres y la cantidad de servidores pueden cambiar con el tiempo, porque los decide el proveedor.

## Números gratuitos, números cortos y cuántas llamadas caben a la vez

Los clientes no marcan la troncal: marcan un número. Hay varios tipos.

**Números gratuitos** (*toll-free numbers*), como el 0800-555-0100 de Fibra Ejemplo y el 0800-555-0200 de Banco Ejemplo. La llamada la paga la empresa que lo contrata, no quien llama. El prefijo depende del país (0800, 1-800 y otros). Como vimos en el capítulo anterior, la red pública traduce el número gratuito a un destino real, y ese destino se puede cambiar sin cambiar el número.

**Números cortos** (*short codes*), de tres o cuatro dígitos, que los operadores móviles asignan para sus propios servicios o para empresas, con reglas que fija cada regulador. Son fáciles de recordar, pero suelen funcionar solo desde ciertas redes.

**Números geográficos** comunes, de una ciudad, que muchas empresas mantienen además del gratuito, para quienes llaman desde el exterior o desde redes que no permiten el gratuito.

Todos esos números llegan por las mismas troncales, y la central los distingue por el número marcado. Y todos compiten por la misma capacidad: si las troncales de Contacto Uno admiten 120 llamadas a la vez y están todas ocupadas, la llamada 121 recibe tono de ocupado, sea del banco o del operador.

### Cuántas líneas hacen falta

La pregunta de Julián es: ¿cuántas llamadas pueden estar abiertas al mismo tiempo en la hora pico? Para responderla se usa una medida que inventó a principios del siglo XX un ingeniero danés de la compañía telefónica de Copenhague, Agner Krarup Erlang. El **erlang** es la unidad de **tráfico** (*traffic*): un erlang es una línea ocupada durante toda una hora. Se calcula así:

**Tráfico (erlang) = llamadas por hora × duración media en segundos ÷ 3.600**

La duración que importa aquí es la que la llamada ocupa la troncal: desde que entra hasta que cuelga. Incluye el IVR, la cola, la conversación y las esperas dentro de la llamada, pero no el trabajo posterior del agente, porque para entonces el cliente ya colgó y la línea quedó libre. En la cola de Fibra Ejemplo, una llamada que llega a un agente ocupa la troncal unos 336 segundos en promedio: unos 60 en el IVR (Héctor tardó 36, pero muchos clientes escuchan el menú completo), unos 16 en la cola, 240 de conversación y 20 de espera. Con las 420 llamadas por hora que llegan a la cola a las nueve del lunes:

420 × 336 ÷ 3.600 = **39,2 erlang**

Eso quiere decir que, en promedio, hay unas 39 llamadas abiertas a la vez. Pero no se puede contratar justo 39 canales: las llamadas no llegan en fila ordenada sino al azar, y en algunos minutos hay 45 o 50 abiertas. Para saber cuántos canales hacen falta para que solo una pequeña fracción de las llamadas encuentre todo ocupado se usa la fórmula de **Erlang B**. Con 39,2 erlang y un objetivo de 1 % de llamadas bloqueadas, Erlang B pide **52 canales**: dos E1 de los de antes o una troncal SIP de 52 sesiones o más.

Una aclaración que evita una confusión frecuente. **Erlang B** supone que la llamada que no encuentra lugar se pierde: el cliente oye ocupado y cuelga. Sirve para las troncales. **Erlang C** supone que la llamada que no encuentra agente espera en una cola. Sirve para calcular agentes, y es la que da los 43 agentes de Sergio en el capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html). Misma familia, distinta pregunta.

Hay que sumar lo que comparte la troncal. A las nueve del lunes, las troncales de Contacto Uno llevan también las llamadas que terminan en el IVR sin llegar a la cola, la cola del banco, las salientes del marcador y las de las otras líneas. Y hay que dimensionar para la hora pico, no para el promedio del día: si Julián contratara canales para el promedio del lunes, alrededor de una de cada ocho llamadas de esa media hora encontraría todo ocupado (con 39 canales para 39,2 erlang, Erlang B da un bloqueo cercano al 12 %), y las que no encuentran lugar no esperan: suenan ocupado.

> **Laboratorio interactivo: ¿Cuántas líneas?**
>
> Mueve las llamadas por hora, cuánto ocupa cada llamada la troncal y el porcentaje de llamadas que aceptas que encuentren ocupado. Mira cuántos canales pide Erlang B, cuántos E1 serían y cuánto ancho de banda ocupa una troncal SIP con G.711. Abajo, mira qué pasaría si se dimensionara para el promedio del día.
>
> Erlang B supone que las llamadas llegan al azar y que la que encuentra todo ocupado se pierde (no espera). El ancho de banda supone G.711 con paquetes cada 20 ms: unos 80 kbit/s por llamada y por sentido, medidos en IP.
>
> Se usa en la página: https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-lab-1

### Práctica (en el navegador): Compara con una calculadora pública de Erlang B

Vas a comprobar el cálculo del laboratorio con una calculadora de Erlang B pública y gratuita que no pide registro.

1. Abre la calculadora de Erlang B de Westbay Engineers: [erlang.com/calculator/erlb](https://www.erlang.com/calculator/erlb/).
2. Escribe un tráfico de 39,2 erlang (o el que te dé el laboratorio) y un bloqueo (*blocking*) de 0,01, que es 1 %.
3. Calcula y anota cuántas líneas (*lines*) pide.
4. Repite con un bloqueo de 0,001 (0,1 %) y luego con 0,05 (5 %).

**Qué observar:** con 39,2 erlang y 1 % de bloqueo deberías ver 52 líneas, igual que en el laboratorio. Pasar de 1 % a 0,1 % cuesta solo unas siete líneas más, y aflojar a 5 % ahorra otras siete: en ese rango la curva es empinada, y unos pocos canales cambian mucho el bloqueo. Como las troncales SIP se contratan por sesión, a muchos centros les conviene apuntar a un bloqueo muy bajo en la hora pico. El formato de la calculadora puede cambiar, pero el resultado de la fórmula es el mismo en cualquier calculadora de Erlang B.

## El controlador de borde de sesión (SBC): la puerta de seguridad de la voz

Entre la troncal y la central hay una pieza que el cliente nunca nota: el **SBC**. Es un equipo o un programa que se pone justo en el borde, entre la red del operador (o Internet) y la red del centro de contacto, y por el que pasa toda la voz que entra y sale.

> **Imagínalo así.** El SBC es el guardia de la puerta de un edificio de oficinas. No deja entrar a cualquiera: revisa que el visitante venga de una empresa con cita, le da una credencial de visita para que nadie de afuera conozca los números internos de las oficinas, controla que no entren más personas de las que caben y, si alguien llega hablando otro idioma, le traduce. Adentro, nadie tiene que preocuparse de quién viene de la calle.

Lo que hace el SBC, en concreto:

- **Seguridad.** Acepta llamadas solo de las direcciones de los operadores con contrato y rechaza el resto. Filtra los intentos de saturar la central con miles de mensajes falsos, un ataque de **denegación de servicio** (*Denial of Service*, DoS), y los barridos automáticos que buscan centrales mal configuradas para hacer llamadas caras a costa de otros. El capítulo [Seguridad y continuidad](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html) vuelve sobre ese fraude.
- **Ocultar la red interna** (*topology hiding*). Hacia afuera, todas las llamadas parecen venir del SBC. Nadie de afuera ve las direcciones de la central, del IVR ni de los agentes.
- **Control de admisión** (*call admission control*). Limita cuántas llamadas entran a la vez para no pasarse de las sesiones contratadas ni del ancho de banda del enlace.
- **Normalizar** (*normalization*). Cada operador y cada fabricante implementa SIP con pequeñas diferencias. El SBC corrige los mensajes para que la central los entienda.
- **Traducir códecs** (*transcoding*), si el operador usa uno y la central otro.
- **Cifrar**, cuando la troncal lo permite: los mensajes SIP con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte) y la voz con **SRTP** (*Secure RTP*, RTP seguro).
- **Resolver el NAT** (*Network Address Translation*, traducción de direcciones de red), el mecanismo que permite que varias máquinas compartan una dirección pública y que suele romper la voz si nadie lo maneja.

Técnicamente, el SBC actúa como un **B2BUA** (*Back-to-Back User Agent*, agente de usuario espalda con espalda): no deja pasar la llamada tal cual, sino que la termina de un lado y abre otra nueva del otro. Por eso puede cambiar lo que haga falta en el medio.

*Diagrama: **La llamada de Héctor cruza el borde.** Cuatro participantes: el operador, el SBC, la central y el IVR. ① El operador manda el pedido de llamada (INVITE) al número 0800-555-0100. ② El SBC comprueba que viene de un operador permitido, que quedan sesiones libres, oculta los datos internos y abre una llamada nueva hacia la central. ③ La central aplica el plan de marcación y conecta con el IVR. ④ El IVR contesta y la respuesta (200 OK) vuelve por el mismo camino, ⑤ y el operador confirma (ACK). ⑥ La voz viaja en paquetes RTP entre el operador y el SBC, y del SBC a la central y al IVR. A la derecha, qué revisa el SBC en cada paso. Abajo, una llamada de un origen desconocido se rechaza en esa revisión y nunca llega a la central.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-4))

## Teléfonos, softphones y diademas: el puesto del agente

La última pieza de la cadena es la más cercana al agente: el aparato con el que habla.

**El teléfono IP** (*IP phone*, *desk phone*) es un aparato físico con pantalla y teclado que se conecta al cable de red. Sigue en uso en muchos centros por su robustez, pero cada vez menos.

**El softphone** (teléfono por software) es un programa en la computadora del agente que hace lo mismo. Hoy muchos funcionan dentro del propio navegador, gracias a **WebRTC** (*Web Real-Time Communication*, comunicación web en tiempo real), una tecnología que permite que una página web capture la voz del micrófono y la mande por la red. Así, el teléfono queda integrado en la misma pantalla donde aparece la ficha del cliente, y el agente puede trabajar desde cualquier computadora.

**La diadema** (*headset*), el auricular con micrófono, es la herramienta más importante del agente, y donde peor se ahorra. Una buena diadema para centro de contacto tiene micrófono con cancelación de ruido, para que el cliente no oiga al agente de al lado; protección contra picos de volumen, para cuidar el oído de quien la usa ocho horas; y, si el códec lo permite, **banda ancha** (*wideband*), que transmite más frecuencias y hace la voz más natural que la telefonía clásica.

Detrás del puesto, la red del edificio tiene que tratar la voz con cuidado. Los paquetes de voz se marcan con **QoS** (*Quality of Service*, calidad de servicio) para que los equipos de la red los dejen pasar antes que una descarga, y muchas veces viajan en una **VLAN** (*Virtual LAN*, red local virtual) separada de la de las computadoras. Tres números miden si la voz llega bien: el **retardo** (*latency*), cuánto tarda la voz en llegar; la **variación del retardo** (*jitter*), cuánto cambia ese tiempo de un paquete a otro; y la **pérdida de paquetes** (*packet loss*). Con un retardo de más de unos 150 milisegundos en un sentido la conversación empieza a pisarse, y con más de 1 % de pérdida se oye entrecortada. El capítulo [El contact center en la nube](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html) vuelve sobre esto con los agentes que trabajan desde su casa.

*Diagrama: **El puesto de Lucía.** De izquierda a derecha: Lucía con su diadema, conectada a la computadora; en la pantalla, el softphone en el navegador junto a la ficha del cliente; el cable de red hasta el switch del piso, donde la voz viaja en su propia VLAN y con prioridad; y de ahí, la central y la plataforma del centro de contacto en la sala de servidores o en la nube. Debajo, los tres números que deciden si la voz se oye bien: retardo, jitter y pérdida, con sus límites de referencia.* ([ver el diagrama](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html#03-diagrama-5))

## Centrales de código abierto y comerciales como ejemplos del mercado

Una central no es un producto único: hay muchas, con modelos distintos. Todas aparecen aquí como ejemplos públicos del mercado, no como recomendación.

**De código abierto.** **Asterisk**, creada en 1999, es la central de software libre más conocida: corre en un servidor Linux, se configura con archivos de texto y se le suman colas, IVR y grabación. **FreeSWITCH** es otra plataforma libre, pensada para alto volumen, que usan como base varios productos comerciales. **Kamailio** y **OpenSIPS** no son centrales sino servidores SIP de muy alto rendimiento que se ponen delante de las centrales para repartir y proteger el tráfico. Sobre estas piezas hay distribuciones listas para usar, con interfaz web.

**Comerciales locales.** Fabricantes como Cisco, Avaya o Mitel, y productos como 3CX, venden centrales y suites de centro de contacto que se instalan en el centro de datos de la empresa.

**En la nube.** Genesys Cloud, Amazon Connect, Twilio Flex, NICE CXone, Five9 y otras plataformas incluyen la central, el IVR, el ACD, la grabación y los reportes como un servicio que se paga por agente o por minuto. Ahí la central casi desaparece de la vista: se configura el flujo de la llamada en una pantalla y el proveedor se ocupa de las troncales, el SBC y los servidores.

La elección depende del volumen, del personal técnico, de las integraciones y de las normas. Un centro con un equipo técnico fuerte puede armar una plataforma de código abierto a la medida; uno que prefiere no operar servidores alquila una plataforma en la nube. En todas, los conceptos de este capítulo son los mismos: extensiones, plan de marcación, troncales con capacidad finita y un borde que protege.

> **Un caso real.** Un centro de contacto de la región que atiende a un banco mediano tenía sus troncales contratadas con un solo operador. Un viernes por la tarde, un corte de fibra en la red de ese operador dejó al centro sin troncales durante dos horas. Los agentes estaban en sus puestos, la central funcionaba y el IVR estaba listo, pero no entraba ninguna llamada: los clientes oían que el número no estaba disponible. Después del incidente, el centro contrató troncales SIP con un segundo operador, por otro camino físico, configuró la central para repartir las llamadas entre los dos y pidió que los números gratuitos pudieran redirigirse al segundo operador en minutos. La lección: la capacidad se dimensiona con Erlang B, pero la disponibilidad se diseña con caminos duplicados.

> **En la práctica.** Si trabajas en marketing, ventas o producto, avisa al centro de contacto antes de publicar un número gratuito en una campaña masiva: una publicidad en televisión puede multiplicar las llamadas en minutos, y el primer límite que aparece no siempre es el de agentes sino el de troncales. Si trabajas en finanzas, cuando revises la factura de troncales recuerda que se paga por capacidad contratada y por minutos: recortar canales ahorra poco y, en la hora pico, cada canal que falta es un cliente que oye ocupado y del que nadie se entera.

La idea con la que cierra este capítulo es simple: **la troncal es un tubo con capacidad finita: se dimensiona como cualquier cola, para la hora pico y no para el promedio.**

### Pruébate

- **¿Qué es una PBX y qué decide su plan de marcación?**
  Respuesta: Es la central privada que conecta los teléfonos internos entre sí y con la red pública. Su plan de marcación decide, regla por regla, qué hacer con cada número marcado: a qué IVR, cola o extensión mandarlo, o si rechazarlo.
- **¿Cuántas llamadas lleva un E1 y por qué no 32?**
  Respuesta: 30. De sus 32 canales de 64 kbit/s, uno se usa para sincronizar y otro para la señalización.
- **¿Qué dos números limitan una troncal SIP?**
  Respuesta: Las sesiones simultáneas contratadas con el operador y el ancho de banda del enlace de datos.
- **Con 420 llamadas por hora que ocupan la troncal 336 segundos cada una, ¿cuánto tráfico hay?**
  Respuesta: 420 × 336 ÷ 3.600 = 39,2 erlang.
- **¿Por qué el trabajo posterior del agente no cuenta para dimensionar las troncales?**
  Respuesta: Porque cuando el agente tipifica, el cliente ya colgó y la línea quedó libre: la troncal solo se ocupa mientras la llamada está abierta.
- **¿En qué se diferencian Erlang B y Erlang C?**
  Respuesta: Erlang B supone que la llamada que no encuentra lugar se pierde (tono de ocupado) y sirve para troncales; Erlang C supone que espera en una cola y sirve para calcular agentes.
- **Nombra tres funciones del SBC.**
  Respuesta: Aceptar solo llamadas de orígenes permitidos y filtrar ataques, ocultar la red interna, limitar las llamadas simultáneas, normalizar el SIP de distintos fabricantes, traducir códecs y cifrar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la señalización ISDN PRI que viaja por el canal 16 de un E1 y en qué se parecen sus mensajes a los de SIP?
   Pista: busca «ISDN PRI Q.931 mensajes SETUP CONNECT».
2. ¿Por qué Norteamérica y Japón usan T1 y el resto del mundo E1?
   Pista: busca «historia jerarquía digital plesiócrona T1 E1».
3. ¿Qué es la portabilidad numérica y cómo afecta a los números gratuitos de una empresa que cambia de operador?
   Pista: busca la reglamentación de portabilidad de tu regulador de telecomunicaciones.
4. ¿Qué códecs de banda ancha se usan en telefonía, como G.722 u Opus, y por qué la red pública tradicional no los lleva de punta a punta?
   Pista: busca «HD voice G.722 interconexión».
5. ¿Qué es el fraude de tráfico internacional con centrales mal configuradas (*toll fraud*) y cuánto cuesta cada año al sector?
   Pista: busca «CFCA fraud loss survey toll fraud».

### Para saber más

- [Voz sobre IP: SIP, RTP y la telefonía del operador, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
- [UIT-T G.704: estructura de las tramas de los circuitos digitales como el E1 (inglés)](https://www.itu.int/rec/T-REC-G.704) · norma
- [UIT-T G.711: el códec de la telefonía (inglés)](https://www.itu.int/rec/T-REC-G.711) · norma
- [El plan de marcación en la documentación de Asterisk (inglés)](https://docs.asterisk.org/Configuration/Dialplan/) · referencia
- [RFC 3263: cómo SIP encuentra servidores con DNS (inglés)](https://www.rfc-editor.org/rfc/rfc3263) · norma
- [Session border controller (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Session_border_controller) · lectura
