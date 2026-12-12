---
titulo: "El ACD: colas y distribución de llamadas"
curso: "Cómo funciona un call center"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/call-center/05-acd-y-distribucion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ACD: colas y distribución de llamadas

*Cuando todos los agentes están ocupados, alguien tiene que decidir quién espera, cuánto y con quién habla después. Ese alguien es el ACD. Este capítulo abre sus reglas y muestra, con Erlang C, por qué un agente menos puede duplicar la espera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/05-acd-y-distribucion.html.

Lunes, 9:00:40. Héctor Salinas, de la casa 118 de Las Acacias, lleva veinte minutos sin Internet. Marca el 0800-555-0100 de Fibra Ejemplo, el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva: el menú automático) lo reconoce por su número, le avisa que hay una falla en su zona y él, igual, pide hablar con alguien. En ese instante, en la central de Contacto Uno, 43 agentes de esa cola están conectados y todos están hablando o cerrando su llamada anterior: ninguno está disponible, así que Héctor entra a la cola con dos llamadas delante. Lucía, que lleva una conversación larga con otro cliente, está por terminar.

¿Quién atiende a Héctor? ¿La primera que quede libre, o el agente que lleve más tiempo sin llamadas? ¿Héctor pasa antes que la persona que llamó hace dos minutos? ¿Y si nadie se libera en un minuto? Todas esas preguntas las responde, en milisegundos y miles de veces por hora, una sola pieza del centro de contacto: el distribuidor automático de llamadas. Este capítulo cuenta qué decide, con qué reglas, y por qué la espera de una cola no crece en línea recta.

## La fila del banco con número y varias ventanillas

**Imagínalo así.** Entras a una oficina de banco grande. En la puerta hay una máquina que te pregunta a qué vienes: caja, créditos o tarjetas. Eliges «tarjetas» y te da el número T-047. Te sientas. En la pantalla aparecen los números que se llaman y a qué ventanilla ir. Cuando una ventanilla de tarjetas se libera, la pantalla llama al siguiente número de tarjetas, no al siguiente de caja.

> **Imagínalo así.** La máquina de la puerta es el IVR, que ya conociste en el [capítulo 4](https://aaramirez.github.io/call-center/04-ivr.html): pregunta el motivo. El número que te dan es tu lugar en la **cola** (*queue*). Las ventanillas son los agentes. Y la pantalla que decide qué número va a qué ventanilla es el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas). Si un día una ventanilla de caja está libre y en tarjetas hay diez personas, una buena oficina le pide a esa cajera que atienda tarjetas, si sabe. Eso, con reglas escritas, es el enrutamiento por habilidades.

La analogía tiene un límite útil: en el banco ves la fila. Por teléfono, el cliente no ve nada. Solo oye música, y cada segundo le parece más largo que en una silla. Por eso el centro de contacto mide la espera al segundo y por eso el ACD tiene tantas reglas para que nadie se quede olvidado.

## El distribuidor automático de llamadas (ACD): qué decide y en qué orden

El **ACD** es el programa que recibe cada llamada que ya pasó por el IVR, la pone en la cola correcta y la entrega al agente adecuado cuando hay uno disponible. En las centrales antiguas era una función de la central telefónica; hoy es un módulo de software de la plataforma de contact center, junto a la central y al IVR (el [capítulo 3](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) cuenta la central y el [12](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html), las plataformas en la nube). En sistemas de código abierto como Asterisk se configura como «colas» (*queues*); en plataformas comerciales como Genesys Cloud o Amazon Connect, como colas con **perfiles de enrutamiento** (*routing profiles*), que dicen qué colas atiende cada agente y con qué prioridad.

Cada vez que llega una llamada o un agente se libera, el ACD hace la misma secuencia de preguntas:

1. **¿A qué cola va?** La respuesta viene del IVR: el número marcado (0800-555-0100 es Fibra Ejemplo; 0800-555-0200, Banco Ejemplo), la opción del menú («soporte técnico») y los datos que el IVR averiguó (cliente identificado, falla masiva en su zona, cliente preferente).
2. **¿Hay un agente libre que pueda atenderla?** «Libre» quiere decir en estado **disponible** (*available*): conectado, sin llamada y sin estar en pausa, en almuerzo ni en **trabajo posterior a la llamada** (*after-call work*, ACW), los segundos en que el agente termina de anotar lo que pasó. «Que pueda» quiere decir que tiene las habilidades que la llamada pide.
3. **Si hay varios, ¿cuál?** Lo decide la **estrategia de distribución** (siguiente sección).
4. **Si no hay ninguno, ¿qué hace la llamada mientras espera?** Entra a la cola con una prioridad, escucha mensajes, quizá le dicen su posición, y el ACD vigila su tiempo para aplicar desbordes o una oferta de devolución de llamada.
5. **Cuando un agente se libera, ¿qué llamada le toca?** La más prioritaria y, entre las de igual prioridad, la que lleva más tiempo esperando.

El ACD también lleva la cuenta de todo: cuándo entró cada llamada, cuánto esperó, quién la atendió, cuánto duró y cuántas colgaron antes de ser atendidas. De esos registros salen las métricas del [capítulo 11](https://aaramirez.github.io/call-center/11-metricas.html) y los pronósticos del [capítulo 8](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html).

*Diagrama: **Lo que decide el ACD con cada llamada.** El tiempo corre hacia abajo. La llamada llega del IVR con sus datos (cola, cliente, prioridad). El ACD pregunta si hay un agente disponible con las habilidades pedidas: si lo hay, elige uno según la estrategia y la llamada suena en su puesto. Si no, la llamada entra a la cola con su prioridad y espera con música y mensajes. Mientras espera, tres relojes la vigilan: a los 60 segundos se amplía la búsqueda a otros agentes (desborde), a los 120 se le ofrece que el centro la llame de vuelta y, si el cliente cuelga antes, la llamada queda contada como abandonada. Cuando un agente se libera, el ACD le entrega la llamada más prioritaria y más antigua.* ([ver el diagrama](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-diagrama-1))

## Estrategias: el agente más libre, el que lleva más tiempo esperando, por turno

Para comparar las estrategias, imagina un momento distinto y hipotético, un lunes más tranquilo en que sí hay tres agentes disponibles de la cola de Fibra Ejemplo: Lucía, libre desde hace 70 segundos; otro agente, libre desde hace 40; y una tercera, libre desde hace 15. ¿A quién le suena la llamada de Héctor? Depende de la estrategia que configuró Julián, el jefe de tecnología de Contacto Uno, junto con Mónica, la supervisora de la cola:

- **El que lleva más tiempo libre** (*longest idle agent*). Le toca a Lucía, la de los 70 segundos. Es la estrategia más común porque reparte la carga de forma pareja: nadie encadena llamadas mientras otro descansa. Las plataformas la llaman de distintas formas (en Asterisk, `leastrecent`).
- **Por turno** (*round robin*, en ronda). Las llamadas se entregan en un orden fijo, uno tras otro, como quien reparte cartas. Es simple y predecible, pero no mira quién acaba de terminar una llamada larga.
- **El que menos llamadas atendió hoy** (*fewest calls*). Empareja la cantidad de llamadas, no el tiempo. Puede castigar al agente que atiende llamadas largas: como tiene menos llamadas contadas, recibe más.
- **Por orden fijo** (*linear* o jerárquica). Siempre se prueba primero al mismo agente, luego al segundo… Sirve para tener un equipo de reserva que solo atiende cuando los de adelante están ocupados.
- **Todos a la vez** (*ring all*). Suena en todos los disponibles y la toma el primero que contesta. Es común en oficinas pequeñas; en un centro grande genera carreras y es injusto.

Hay estrategias más finas, como entregar la llamada al agente con mejor resultado en ese tipo de llamada, pero las cinco de arriba son las que vas a encontrar en casi cualquier plataforma.

*Diagrama: **Tres estrategias con los mismos tres agentes en un momento hipotético.** Cada fila es una estrategia; en cada una, los tres agentes disponibles con el tiempo que llevan libres (70, 40 y 15 segundos) y cuántas llamadas atendieron hoy. Un recuadro de color con una marca ✓ señala a quién le suena la llamada: con «más tiempo libre», a Lucía, la de 70 segundos; con «por turno», al agente 2, al que le toca en la ronda aunque lleve menos tiempo libre; con «menos llamadas», a la agente que atendió 31 llamadas largas contra las 38 de los otros. A la derecha, qué busca cada estrategia y su punto débil.* ([ver el diagrama](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-diagrama-2))

## Enrutamiento por habilidades: idioma, producto, nivel y cliente preferente

Con una sola cola y agentes iguales, la estrategia basta. Pero Contacto Uno atiende dos empresas, y en cada una hay motivos muy distintos: no sabe lo mismo quien bloquea tarjetas que quien revisa una **ONT** (*Optical Network Terminal*, el aparato de fibra que el operador instala en la casa del cliente), ni quien vende un plan de 500 megas que quien negocia una deuda. Además, algunos clientes hablan inglés y algunos son preferentes. Para eso existe el **enrutamiento por habilidades** (*skills-based routing*, SBR).

Funciona en dos partes:

- **Cada agente tiene una lista de habilidades** (*skills*), a veces con un **nivel** (de 1 a 10, o básico, intermedio y experto). Lucía tiene «Fibra: soporte técnico» en nivel alto y «Fibra: facturación» en nivel medio. Gabriel tiene «Banco: tarjetas» y «Banco: cuentas».
- **Cada llamada pide habilidades.** El IVR y los datos del cliente las definen: la llamada de Héctor pide «Fibra: soporte técnico»; la de un cliente extranjero que pregunta por su factura, «Fibra: facturación» más «inglés»; la de un cliente pyme, «Fibra: soporte técnico» con nivel alto.

El ACD solo ofrece la llamada a los agentes que tienen **todas** las habilidades pedidas y, entre ellos, aplica la estrategia. Algunas plataformas permiten reglas que se relajan con el tiempo: si a los 30 segundos no apareció nadie con nivel 8, aceptar nivel 5; si al minuto no hay nadie con inglés, aceptar a cualquiera de tarjetas y avisarle al agente.

*Diagrama: **La matriz de habilidades.** Filas: seis agentes de Contacto Uno. Columnas: cinco habilidades de la cola de Fibra Ejemplo (soporte técnico, ventas y facturación, retención, inglés y nivel 2 para clientes pyme). Un punto lleno marca que el agente tiene la habilidad. Abajo, cuántos agentes cubren cada columna: retención, inglés y nivel 2 tienen uno solo cada una, y eso las vuelve cuellos de botella. A la derecha, tres llamadas con las habilidades que piden y los agentes que pueden tomarlas: cuantas más habilidades pide una llamada, menos agentes califican.* ([ver el diagrama](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-diagrama-3))

El enrutamiento por habilidades resuelve un problema y crea otro. Si cada combinación de habilidades se vuelve casi una cola aparte, el centro pierde la ventaja de tener muchos agentes juntos: tres colas de 15 agentes esperan más que una cola de 45 que atiende lo mismo. Los planificadores llaman a esto la **economía de escala** de las colas, y la vas a ver con números en la sección de Erlang C. Por eso conviene que muchos agentes tengan varias habilidades y que las combinaciones raras sean pocas.

El otro problema es más sutil: si el ACD le entrega una llamada común a la única agente que habla inglés, la próxima llamada en inglés no tendrá a nadie. Algunas plataformas lo evitan prefiriendo, para cada llamada, al agente disponible **con menos habilidades** que sirva, y guardando a los más versátiles para lo que solo ellos pueden atender. Pruébalo.

> **Laboratorio interactivo: Enrutador por habilidades**
>
> Asigna habilidades a los seis agentes de la cola de Fibra Ejemplo tocando la tabla, elige una estrategia y aprieta «Repartir». Es un momento hipotético, distinto del de Héctor, con los seis agentes libres a la vez (Lucía lleva 70 segundos). Ocho llamadas llegan juntas: mira quién atiende cada una, cuáles se quedan en cola y por qué. Después quítale el inglés a la única agente que lo tiene, o cambia a «el menos versátil primero», y mira qué cola se queda sin gente.
>
> Las llamadas de prioridad alta (marcadas con ▲) se reparten primero; entre iguales, por orden de llegada. Con «por turno» el reparto depende de a quién le tocaba la ronda; aquí empieza en la primera fila. Cada agente atiende una llamada; las demás esperan en cola al próximo agente con todas las habilidades que piden.
>
> Se usa en la página: https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-lab-1

## Prioridades, desbordes y colas virtuales con devolución de la llamada

Una cola no es siempre «el primero que llega es el primero que se atiende». El ACD tiene tres herramientas para cambiar ese orden o para evitar que la espera se vuelva eterna.

**Prioridades.** Cada llamada entra con un número de **prioridad** (*priority*). El ACD atiende primero las de prioridad más alta y, entre iguales, la más antigua. En Banco Ejemplo, un bloqueo de tarjeta por robo tiene más prioridad que una consulta de saldo: cada minuto que la tarjeta sigue activa es dinero que el estafador puede gastar. En Fibra Ejemplo, un cliente pyme con contrato de nivel de servicio pasa antes que un cliente hogar. La prioridad se puede subir con el tiempo («si espera más de 3 minutos, súbele un punto») para que las llamadas comunes no esperen para siempre detrás de las urgentes.

**Desbordes** (*overflow*). Cuando una llamada espera más de un tiempo dado, el ACD amplía la búsqueda: primero a los agentes de la misma cola con menos nivel, luego a otra cola con habilidades parecidas, y en último caso a otro sitio o a otro centro de contacto (el [capítulo 13](https://aaramirez.github.io/call-center/13-seguridad-cumplimiento-y-continuidad.html) cuenta el desborde entre sitios). El desborde también puede ser por cantidad: si hay más de 20 llamadas esperando, las nuevas van al grupo de refuerzo. Mónica tiene configurado que, si la cola de Fibra Ejemplo pasa de 60 segundos de espera, las llamadas de soporte se ofrezcan también a los agentes de facturación que tienen soporte como segunda habilidad.

**Colas virtuales con devolución de la llamada** (*virtual hold* o *callback*). En lugar de dejar al cliente con música, el IVR le dice: «Su tiempo de espera estimado es de 8 minutos. Si prefiere, marque 1 y lo llamaremos cuando llegue su turno, sin perder su lugar». El cliente cuelga, pero su lugar en la cola se mantiene. Cuando le toca, el sistema hace la llamada saliente y lo conecta con un agente. Al cliente le ahorra la música; al centro le baja el abandono y le alivia las troncales, porque no hay una llamada ocupando un canal mientras espera (el capítulo 3 cuenta cuántos canales caben a la vez).

Para que funcione bien hay tres detalles. El primero, **estimar bien la espera**: si el IVR dice «8 minutos» y lo llaman a los 25, el cliente queda peor que si hubiera esperado. El segundo, **cuándo marcar**: lo normal es llamar un poco antes de que haya un agente libre y conectar al agente apenas contesta el cliente. El tercero, **qué hacer si no contesta**: reintentar una o dos veces y dejar registro.

*Diagrama: **La cola virtual con devolución de la llamada.** Tres participantes: el cliente, la plataforma (IVR y ACD) y el agente; el tiempo corre hacia abajo. ① El cliente llama y entra a la cola. ② El IVR le anuncia la espera estimada y le ofrece que lo llamen. ③ El cliente marca 1, confirma su número y cuelga: la llamada se libera, pero su lugar sigue en la cola. ④ Cuando falta poco para su turno, el ACD reserva al próximo agente libre. ⑤ La plataforma llama al cliente. ⑥ Cuando contesta, lo une con el agente, que ya ve en pantalla que es una devolución. A la derecha, qué ocupa un canal de troncal en cada fase: mientras el cliente espera colgado, ninguno.* ([ver el diagrama](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-diagrama-4))

## Por qué la espera crece de golpe: carga, ocupación y Erlang C

Esta es la parte del capítulo que más sorprende a quienes no trabajan en un centro de contacto. Tiene tres ideas.

### Carga: cuánto trabajo llega

La **carga** o **tráfico** se mide en **erlangs**, una unidad que lleva el nombre de Agner Krarup Erlang, el ingeniero danés que a principios del siglo XX estudió cuántas líneas necesitaba una central de Copenhague. Un erlang es una línea (o un agente) ocupada todo el tiempo. La cuenta es:

**tráfico (erlangs) = llamadas por hora × duración media de atención en segundos ÷ 3.600**

La duración media es el **AHT** (*Average Handle Time*, tiempo medio de atención): conversación, más la espera en que el agente pone al cliente en silencio, más el trabajo posterior. En la cola de Fibra Ejemplo, el lunes entre las 9:00 y las 9:30 llegan 420 llamadas por hora (210 en la media hora) y el AHT es de 320 segundos: 240 de conversación, 20 de espera y 60 de trabajo posterior. El tráfico es 420 × 320 ÷ 3.600 = **37,3 erlangs**. Quiere decir que, en promedio, hay trabajo para tener a 37,3 personas hablando sin parar.

### Ocupación: qué tan llenos están los agentes

Si pones exactamente 38 agentes, no alcanza. Las llamadas no llegan parejas: llegan al azar, a veces tres en el mismo segundo y a veces ninguna durante medio minuto. Los agentes que sobran en los ratos tranquilos no pueden guardar ese tiempo para los ratos de mucha demanda. La **ocupación** (*occupancy*) es la parte del tiempo en que los agentes están atendiendo: tráfico ÷ agentes. Con 43 agentes es 37,3 ÷ 43 = 87 %.

### Erlang C: la fórmula de la espera

Erlang dejó también la fórmula que dice qué pasa con la espera. Se llama **Erlang C** y supone que las llamadas llegan al azar, que nadie cuelga mientras espera y que todas las que esperan son atendidas en orden. Con el tráfico y el número de agentes calcula la probabilidad de que una llamada tenga que esperar; con eso y el AHT salen el **nivel de servicio** (*service level*), la parte de las llamadas atendidas antes de un tiempo meta, y la **espera media**, que las métricas llaman **ASA** (*Average Speed of Answer*, velocidad media de respuesta). La fórmula se ve complicada, pero cualquier hoja de cálculo o calculadora de Erlang la resuelve, y el laboratorio de abajo la usa tal cual. La versión completa, con sus supuestos, está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

El objetivo de Contacto Uno para Fibra Ejemplo es el clásico **80/20**: el 80 % de las llamadas atendidas en 20 segundos o menos. Con 37,3 erlangs, Erlang C da esto:

| Agentes | Ocupación | Esperan algo | Atendidas en 20 s | Espera media |
|---|---|---|---|---|
| 40 | 93 % | 57 % | 51,7 % | 68,5 s |
| 41 | 91 % | 45 % | 64,0 % | 39,5 s |
| 42 | 89 % | 36 % | 73,4 % | 24,4 s |
| **43** | **87 %** | **28 %** | **80,7 %** | **15,6 s** |
| 44 | 85 % | 21 % | 86,1 % | 10,1 s |
| 46 | 81 % | 12 % | 93,1 % | 4,4 s |

Mira la columna de la espera. De 46 a 44 agentes, la espera media sube unos 6 segundos. De 43 a 42, sube 9. De 41 a 40, casi 30. Y con 38 agentes, apenas por encima de los 37,3 erlangs, la espera media pasaría de 7 minutos; con 37 o menos, la cola crece sin fin. **Cerca del límite, cada agente que falta pesa más que el anterior.** Por eso Sergio, el analista de fuerza de trabajo, planifica 43 agentes para esa media hora y no 40: con 42 ya no se cumple el 80/20, y si dos agentes se van al baño a la vez, la cola lo nota en un minuto.

*Diagrama: **La curva del palo de hockey.** Eje horizontal: agentes conectados en la cola de Fibra Ejemplo, de 39 a 48, con 37,3 erlangs de tráfico. Barras: espera media en segundos según Erlang C; sobre cada barra, la ocupación. A la derecha la curva es casi plana (de 48 a 44 agentes la espera apenas pasa de 2 a 10 segundos); a la izquierda se dispara (con 39 agentes, 136 segundos). Una línea marca los 43 agentes del plan (80,7 % en 20 s) y otra, los 42 con los que ya no se cumple el objetivo.* ([ver el diagrama](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-diagrama-5))

La misma fórmula explica la economía de escala. En la cola del banco, el domingo entre las 22:00 y las 22:30 llegan 60 llamadas por hora con un AHT de 240 segundos: 4 erlangs. Para el 80/20 hacen falta **7 agentes**, con una ocupación de solo 57 % (89,5 % en 20 s y 10,8 s de espera media). Con 6 agentes cae a 75,9 % y 34,2 s. Una cola chica necesita mucho más margen que una grande: en la de Fibra Ejemplo, los agentes están ocupados el 87 % del tiempo; en la del banco de noche, poco más de la mitad. Por eso juntar colas parecidas ahorra gente, y separarlas por habilidades raras la gasta.

> **Laboratorio interactivo: La cola que se llena**
>
> Mueve las llamadas por hora, el AHT y el número de agentes, y mira con Erlang C cómo cambian la espera, el nivel de servicio y el abandono estimado. Empieza con la cola de Fibra Ejemplo del lunes a las 9:00 (420 llamadas, 320 s, 43 agentes) y quita un agente; después prueba los otros dos escenarios. Fíjate en lo que pasa cuando la ocupación pasa de 85 %.
>
> Erlang C estándar con objetivo de 20 segundos: nivel de servicio = 1 − C·e^(−(N−A)·20/AHT) y espera media = C·AHT/(N−A). El abandono es una estimación con paciencia repartida al azar alrededor de la media; Erlang C supone que nadie cuelga.
>
> Se usa en la página: https://aaramirez.github.io/call-center/05-acd-y-distribucion.html#05-lab-2

### Práctica (en el navegador): Calcula la cola de Fibra Ejemplo con una calculadora pública

Vas a usar una calculadora de Erlang C gratuita, sin registro, y a comparar su resultado con el de este capítulo.

1. Abre la calculadora de Erlang de Call Centre Helper: `https://www.callcentrehelper.com/tools/erlang-calculator/`.
2. Carga los datos de la media hora de las 9:00: 210 llamadas en un intervalo de 30 minutos, AHT de 320 segundos, objetivo del 80 % en 20 segundos. Si la calculadora pide reductores (*shrinkage*), pon 0 % para comparar con la tabla.
3. Anota cuántos agentes recomienda, el nivel de servicio, la espera media (ASA) y la ocupación.
4. Repite con 900 llamadas por hora (450 en la media hora) y con los datos del banco: 30 llamadas en media hora y 240 segundos.

**Qué observar:** la calculadora debe recomendar 43 agentes para la primera cola, con un nivel de servicio cercano al 80,7 % y una espera media de unos 16 segundos, y 7 para la del banco. Si pones reductores, el número sube: la calculadora suma los agentes que estarán en descanso, en formación o ausentes, que es lo que hace Sergio en el [capítulo 8](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html). Fíjate también en que las llamadas se multiplican por 2,14 (de 420 a 900 por hora) y los agentes, solo por 2,05 (de 43 a 88), mientras la ocupación sube del 87 al 91 %. Es la economía de escala de la sección.

## Abandono y paciencia del cliente

Erlang C supone que nadie cuelga. En la vida real, la gente cuelga. Se le llama **abandono** (*abandonment*): la llamada que entra a la cola y termina antes de que la atiendan. La **tasa de abandono** es la parte de las llamadas que abandonan y es, junto con el nivel de servicio, el número que más mira una supervisora como Mónica.

Cada cliente tiene una **paciencia** distinta: cuánto está dispuesto a esperar antes de colgar. Depende del motivo (quien llama por un robo de tarjeta espera mucho más que quien pregunta un saldo), de si ya sabe que hay una falla, de lo que le dijeron los mensajes de espera y de si tiene alternativas. Por eso se miden dos cosas:

- **El abandono corto**: las llamadas que cuelgan en los primeros 5 o 10 segundos. Muchas son números equivocados o clientes que oyeron en el IVR lo que necesitaban. Muchos centros las restan del abandono para no castigar a la cola por ellas.
- **El abandono por espera**: el que crece cuando la cola se llena. Ese es el que importa, porque cada cliente que abandona suele volver a llamar, con más enojo y quizá por otro canal.

Si la paciencia se reparte al azar alrededor de un promedio, se puede estimar el abandono a partir de la espera que da Erlang C. El laboratorio de la sección anterior lo hace con una paciencia media de 3 minutos: con 43 agentes estima un 6,6 % de abandono; con 42, cerca del 10 %. Es una aproximación, porque los que cuelgan alivian la cola para los que se quedan; el modelo que lo tiene en cuenta se llama **Erlang A** (la A es de *abandonment*) y es el que usan las herramientas de planificación más finas.

El abandono tiene además un efecto que engaña: **cuando la cola se llena, los que cuelgan hacen que la espera de los demás parezca mejor de lo que es.** Un nivel de servicio que «mejora» mientras sube el abandono no es una buena noticia. Por eso el capítulo 11 propone mirar siempre esas dos métricas juntas.

Hay tres cosas que bajan el abandono sin poner más agentes: **decir la verdad sobre la espera** (anunciar la posición o el tiempo estimado ayuda a que el cliente decida a tiempo, en lugar de colgar a los tres minutos frustrado), **ofrecer la devolución de la llamada** de la sección anterior, y **resolver en el IVR** lo que se puede, como el aviso de falla masiva que escuchó Héctor: cada cliente que ya sabe que hay una cuadrilla trabajando y cuelga contento es una llamada menos en la cola.

> **Un caso real.** Un centro de contacto de la región que atendía a un operador de fibra tenía su cola de soporte con los agentes justos para el 80/20 en un día normal. Cuando hubo un corte grande un lunes por la mañana, las llamadas se triplicaron en veinte minutos; la espera pasó de segundos a más de diez minutos y el abandono superó el 40 %. Lo que más ayudó no fueron los agentes que se sumaron desde otras colas, sino dos cambios en el IVR: anunciar la falla por zona apenas el centro de operaciones la confirmó y ofrecer la devolución de la llamada a quien ya llevaba dos minutos esperando. Después crearon un procedimiento: con cada falla masiva confirmada, el aviso en el IVR se activa en menos de diez minutos.

> **En la práctica.** Cuando una supervisora mira el tablero de su cola, las tres preguntas que se hace son estas: ¿cuántas llamadas esperan y desde hace cuánto la más vieja?, ¿cuántos agentes están disponibles, en llamada y en pausa?, ¿cómo vamos en la media hora contra el 80/20? Si la llamada más vieja pasa de un minuto, Mónica no espera al reporte del día: pide que los agentes en trabajo posterior lo terminen, posterga una formación o activa el desborde. Con 43 agentes y 37,3 erlangs, dos agentes en pausa no planificada ya bastan para pasar del 80 % al 64 %.

Volvamos a Héctor. A las 9:00:40 tenía dos llamadas delante. El ACD le dio prioridad normal y lo puso al final de la cola de soporte de Fibra Ejemplo. Con 43 agentes terminando llamadas, en 16 segundos se liberaron tres: los dos primeros se llevaron las llamadas más antiguas y, a las 9:00:56, cuando Lucía terminó su trabajo posterior, la llamada de Héctor era la primera de la cola y el ACD se la entregó. En ese mismo instante, la pantalla de Lucía empezó a llenarse con los datos de Héctor, la falla de su zona y el estado de su ONT. Cómo se llena esa pantalla es el tema del [capítulo 6](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html).

### Pruébate

- **¿Qué tres datos necesita el ACD para decidir a quién entregar una llamada?**
  Respuesta: La cola a la que va (que sale del número marcado y del IVR), las habilidades y la prioridad que pide la llamada, y qué agentes están disponibles con esas habilidades; con varios candidatos, la estrategia decide.
- **¿Qué diferencia hay entre la estrategia «el que lleva más tiempo libre» y «por turno»?**
  Respuesta: La primera elige al agente que lleva más tiempo sin llamada, con lo que reparte el descanso; la segunda sigue un orden fijo aunque el siguiente acabe de colgar.
- **Llegan 600 llamadas por hora con un AHT de 300 segundos. ¿Cuál es el tráfico?**
  Respuesta: 600 × 300 ÷ 3.600 = 50 erlangs.
- **Con 37,3 erlangs, ¿por qué no alcanza con 38 agentes?**
  Respuesta: Porque las llamadas llegan al azar: con una ocupación del 98 % casi no queda margen para los picos y la espera media pasa de 7 minutos; con 37 agentes o menos, la cola crece sin fin.
- **¿Qué ventaja tiene la cola virtual con devolución de la llamada para el centro, además de la del cliente?**
  Respuesta: Baja el abandono y libera canales de troncal, porque el cliente no ocupa una línea mientras espera.
- **Si el nivel de servicio mejora pero el abandono sube, ¿por qué no es buena noticia?**
  Respuesta: Porque los clientes que cuelgan sacan de la cola las esperas más largas: la cola parece más rápida porque se fueron los que más esperaban.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un proceso de Poisson y por qué se usa para describir cómo llegan las llamadas?
   Pista: busca «proceso de Poisson llegadas aleatorias».
2. ¿Qué es Erlang B, en qué se diferencia de Erlang C y por qué se usa para las troncales?
   Pista: busca «Erlang B fórmula de bloqueo».
3. ¿Cómo se mide en la práctica la paciencia de los clientes a partir de los registros de llamadas, incluidos los que no colgaron?
   Pista: busca «customer patience estimation call center abandonment data».
4. ¿Por qué algunos centros usan objetivos como 90/10 o 70/30 en lugar de 80/20, y quién los decide?
   Pista: busca «service level objective call center 80/20 origen».
5. ¿Qué es el enrutamiento predictivo o por emparejamiento (*predictive behavioral routing*) y qué datos usa?
   Pista: busca «predictive routing contact center».

### Para saber más

- [Erlang (unidad) y las fórmulas de Erlang B y C (Wikipedia)](https://es.wikipedia.org/wiki/Erlang_(unidad)) · lectura
- [Calculadora de Erlang C de Call Centre Helper (inglés)](https://www.callcentrehelper.com/tools/erlang-calculator/) · herramienta
- [Perfiles de enrutamiento en Amazon Connect (inglés)](https://docs.aws.amazon.com/connect/latest/adminguide/routing-profiles.html) · referencia
- [TaskRouter de Twilio: enrutamiento por habilidades como servicio (inglés)](https://www.twilio.com/docs/taskrouter) · referencia
- [Investigación de operaciones: la teoría de colas a fondo](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) · curso
