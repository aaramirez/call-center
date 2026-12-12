---
titulo: "Métricas: AHT, nivel de servicio, FCR y las demás"
curso: "Cómo funciona un call center"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/call-center/11-metricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Métricas: AHT, nivel de servicio, FCR y las demás

*Un centro de contacto se gobierna con números que se miran minuto a minuto: cuánto se espera, cuánto dura cada llamada, cuántos problemas se resuelven a la primera y cuánto cuesta cada solución. Este capítulo explica de dónde sale cada número, cómo se calcula y cómo se engaña cuando se mira solo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/11-metricas.html.

Lunes, 9:30. En la pared de la sala de Contacto Uno hay una pantalla grande con la cola de Fibra Ejemplo. Mónica, la supervisora, la mira cada pocos minutos: «Nivel de servicio 80,7 %. Espera media, 15,6 segundos. Tiempo medio de atención, 320 segundos. Ocupación, 87 %». Media hora antes, Héctor Salinas llamó porque se quedó sin Internet, y Lucía lo atendió. Su llamada ya es parte de esos números.

A esa misma hora, en otra oficina, Sergio, el analista de fuerza de trabajo, compara la cifra con su plan: había puesto 43 agentes para esa media hora, justo los que pide **Erlang C** (la fórmula de teoría de colas que calcula cuántos agentes hacen falta para cumplir un nivel de servicio, con llamadas que llegan al azar). Y Paula, la analista de calidad, mira otra cosa: cuántos de los clientes que llamaron el viernes volvieron a llamar hoy por lo mismo.

Cada uno mira un número distinto, y los tres tienen razón. Este capítulo recorre esos números: qué mide cada uno, de qué datos sale y por qué **ninguno sirve solo**.

> **Imagínalo así.** Piensa en el tablero de un auto. La velocidad sola no dice si vas bien: puedes ir rápido y sin gasolina, o lento y con el motor recalentado. Por eso el tablero tiene varios relojes y el conductor los mira juntos. Un centro de contacto es igual: la rapidez para contestar, la duración de cada llamada y los problemas resueltos son relojes distintos del mismo motor, y mirar uno solo lleva a decisiones malas.

## Nivel de servicio y tiempo medio de respuesta: el 80 % en 20 segundos

La primera pregunta que se hace cualquier centro de contacto es: **¿cuánto esperan los clientes?** Hay dos formas de responderla.

El **nivel de servicio** (*service level*, SL) es el porcentaje de llamadas que se contestan antes de un tiempo fijado. La meta más conocida del mercado es **80/20**: el 80 % de las llamadas, contestadas en 20 segundos o menos. No es una ley; es una costumbre que muchos centros adoptaron, y cada contrato fija la suya (un banco puede pedir 90/15 en la línea de tarjetas robadas, y una línea de ventas puede aceptar 70/30).

El **tiempo medio de respuesta** (*Average Speed of Answer*, ASA, literalmente «velocidad media de respuesta») es el promedio de segundos que esperan en la cola las llamadas que llegan a ser atendidas. En la cola de Fibra Ejemplo, el lunes de 9:00 a 9:30, con 43 agentes, el nivel de servicio es del 80,7 % y la espera media, de 15,6 segundos.

¿Por qué se usan los dos? Porque el promedio engaña. Una espera media de 15 segundos puede salir de que todos esperan 15 segundos, o de que la mayoría entra al instante y unos pocos esperan cuatro minutos. El nivel de servicio pone un límite que importa al cliente; la espera media cuenta el costo total de la espera.

### La fórmula no es única

El nivel de servicio parece una división simple, pero **la pregunta es qué se pone abajo**: ¿qué pasa con las llamadas que se cortaron antes de ser atendidas? Las tres fórmulas más comunes son:

| Fórmula | Qué cuenta abajo | Efecto |
|---|---|---|
| Atendidas en 20 s ÷ ofrecidas | Todas las llamadas que entraron a la cola, también las abandonadas | La más estricta: el que se cansó y colgó cuenta como mal atendido |
| Atendidas en 20 s ÷ atendidas | Solo las que se atendieron | La más benévola: el que colgó desaparece del cálculo |
| Atendidas en 20 s ÷ (atendidas + abandonadas después de 5 s) | Ignora a quienes colgaron enseguida, que suelen ser errores de marcación | Un término medio frecuente |

Con los mismos datos, las tres pueden dar números separados por varios puntos. Por eso un contrato serio entre Contacto Uno y sus clientes dice **qué fórmula se usa y qué se descuenta**. Cuando dos áreas discuten porque una ve 78 % y la otra 84 %, casi siempre están usando fórmulas distintas.

### Por qué un agente menos se nota tanto

En el capítulo de distribución de llamadas (capítulo 5) viste que la espera no crece en línea recta. Aquí se ve en el tablero: con 43 agentes, la cola de Fibra Ejemplo da 80,7 % y 15,6 segundos; con 42, cae a 73,4 % y la espera sube a 24,4 segundos. **Un agente menos, de 43, le cuesta más de siete puntos de nivel de servicio.** Cuando Lucía se toma cinco minutos fuera de su horario de descanso, a las 9:15 de un lunes, toda la cola lo siente.

*Diagrama: **El precipicio de la cola: nivel de servicio según el número de agentes.** Cola de Fibra Ejemplo, lunes de 9:00 a 9:30: 420 llamadas por hora y 320 segundos por llamada, que suman 37,3 Erlang de trabajo. Cada barra es un número de agentes, de 39 a 47, y su altura es el nivel de servicio que da Erlang C. La línea punteada es la meta del 80 %. Debajo de cada barra va la espera media. Con 43 agentes se cruza la meta; con 40 la espera supera el minuto, y de 45 en adelante cada agente extra mejora poco.* ([ver el diagrama](https://aaramirez.github.io/call-center/11-metricas.html#11-diagrama-4))

## Tiempo medio de atención (AHT): conversación, espera y trabajo posterior

El **tiempo medio de atención** (*Average Handling Time*, AHT) es cuánto tiempo de un agente consume, en promedio, cada llamada. No es solo lo que dura la conversación: suma tres partes.

- **Conversación** (*talk time*): desde que el agente contesta hasta que cuelga. En la cola de Fibra Ejemplo, 240 segundos en promedio.
- **Espera en línea** (*hold time*): los momentos en que el agente pone al cliente en espera para consultar algo, por ejemplo el estado de la **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de la casa) o la falla de la zona. 20 segundos en promedio.
- **Trabajo posterior a la llamada** (*After-Call Work*, ACW): lo que el agente hace después de colgar: tipificar el motivo, escribir la nota en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), abrir el ticket. Mientras tanto no recibe llamadas. 60 segundos en promedio.

**AHT = conversación + espera en línea + trabajo posterior = 240 + 20 + 60 = 320 segundos.**

*Diagrama: **De qué está hecho el AHT.** Arriba, la línea de tiempo de una llamada desde que entra a la cola hasta que el agente queda libre otra vez. La espera en la cola (ASA) va antes y en gris, porque la sufre el cliente pero no ocupa al agente. Después vienen las tres partes del AHT con su color: conversación (240 s), espera en línea (20 s) y trabajo posterior (60 s), que suman 320 s. Abajo, qué sistema registra el comienzo y el fin de cada tramo: el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas) marca cuándo contesta y cuelga el agente, el teléfono por software marca la espera y el escritorio del agente marca cuándo termina la tipificación.* ([ver el diagrama](https://aaramirez.github.io/call-center/11-metricas.html#11-diagrama-2))

El AHT es la entrada más importante del cálculo de agentes. Con 420 llamadas por hora y 320 segundos cada una, el trabajo de esa hora es:

**tráfico = llamadas por hora × AHT ÷ 3.600 = 420 × 320 ÷ 3.600 = 37,3 Erlang**

Un **Erlang** es una hora de trabajo continuo, la unidad con que se mide la carga en telefonía (el nombre viene del ingeniero danés Agner Krarup Erlang). 37,3 Erlang quiere decir que, si nadie esperara nunca, harían falta 37,3 agentes ocupados todo el tiempo. Como las llamadas llegan al azar, hacen falta más: 43 para cumplir el 80/20.

Por eso el AHT importa tanto en dinero. Si baja de 320 a 300 segundos sin perder nada, el tráfico baja a 35 Erlang y la misma cola se atiende con 41 agentes. Si sube a 350, hacen falta 47. Cada segundo de AHT se paga en personas, pero eso no significa que haya que recortarlo a cualquier precio, como se verá al final del capítulo.

### Práctica (en el navegador): Calcula los agentes de un lunes con una calculadora pública

Vas a usar una calculadora de Erlang gratuita y sin registro para comprobar los números de este capítulo.

1. Abre la calculadora de Erlang de Call Centre Tools: `https://www.callcentretools.com/tools/erlang-calculator/`.
2. Escribe 420 llamadas en 1 hora (*1 Hour*), un AHT de 320 segundos, nivel de servicio requerido del 80 % y tiempo de respuesta de 20 segundos. Deja los reductores (*shrinkage*) en 0.
3. Abre las opciones avanzadas (*Show Advanced Options*). Por defecto la calculadora trae una ocupación máxima (*Max Occupancy*) del 85 % y una paciencia media (*Average Patience*) de 60 segundos. Pon la ocupación máxima en 100 %; si no, con 43 agentes la ocupación es del 87 % y la calculadora pedirá más para no pasarse de 85 %. La paciencia (60 segundos) no cambia el número de agentes: solo se usa para estimar los abandonos.
4. Anota cuántos agentes pide. Después cambia el AHT a 300 y a 350 segundos y anota de nuevo.
5. Por último, pon 30 % de reductores y mira cuántas personas hay que tener contratadas para que estén conectadas las que pide la fórmula.

**Qué observar:** con la ocupación máxima en 100 %, 320 segundos dan 43 agentes; con 300, 41 (dos menos); con 350, 47 (cuatro más). Si te da un agente de diferencia, es que la calculadora redondea distinto que Erlang C puro. La herramienta es híbrida: el número de agentes sale de Erlang C, y la paciencia de 60 segundos solo alimenta el modelo **Erlang A**, que estima los abandonos (clientes que cuelgan en la cola). Si dejaste la ocupación en 85 %, verás 44, porque con 43 agentes la ocupación (87 %) pasa de ese tope: es un límite que pone la herramienta, no la fórmula. Con 30 % de reductores, la cifra sube mucho (43 / 0,7 ≈ 61,4, o sea 62 personas): es la diferencia entre agentes conectados y personas en nómina, que el capítulo de fuerza de trabajo trata a fondo.

## Resolución al primer contacto (FCR) y llamadas repetidas

El nivel de servicio y el AHT miden velocidad. La **resolución al primer contacto** (*First Contact Resolution*, FCR) mide otra cosa: **¿se resolvió el problema la primera vez?** Para el cliente es casi siempre lo más importante. Héctor no quiere hablar rápido con Lucía; quiere que vuelva su Internet o, al menos, saber cuándo volverá y no tener que llamar otra vez.

El FCR se calcula como el porcentaje de contactos que no generan otro contacto por el mismo motivo. El problema es saber qué cuenta como «el mismo motivo». Hay tres maneras de medirlo, y conviene saber cuál usa cada reporte:

- **Por llamada repetida.** El sistema busca si el mismo cliente (el mismo número que llama o el mismo número de cliente en el CRM) volvió a llamar dentro de una ventana, por ejemplo siete días, con la misma tipificación. Es automático y barato, pero confunde dos problemas distintos del mismo cliente.
- **Por la palabra del agente.** Al cerrar, el agente marca «resuelto» o «no resuelto». Es inmediato, pero optimista: el agente cree que resolvió cosas que vuelven.
- **Por encuesta.** Se le pregunta al cliente: «¿Se resolvió su consulta?». Es lo más cercano a la verdad, pero contestan pocos.

Cada **llamada repetida** (*repeat call*) es trabajo que no tendría que existir. Si el FCR de la cola de Fibra Ejemplo es del 75 % y cuatro de cada cinco clientes no resueltos vuelven a llamar, una parte de las 420 llamadas de cada hora son repeticiones de problemas viejos. Subir el FCR baja el volumen, y eso, como viste, baja los agentes necesarios.

El FCR también depende de cosas que no maneja el agente. Si la cuadrilla que repara el cable cortado de Las Acacias tarda dos días, Héctor llamará otra vez aunque Lucía haya hecho todo bien. Por eso el FCR se mira por motivo: el de «falla masiva» habla de la red y del aviso que dio el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva, el menú automático) en el capítulo 4; el de «cambio de plan», del agente y del proceso.

## Abandono, ocupación, utilización y adherencia

Cuatro métricas más cuentan qué pasa en la cola y con el tiempo de los agentes.

**Abandono** (*abandonment rate*): el porcentaje de llamadas ofrecidas que se cortan antes de que un agente conteste. Muchos centros descuentan los **abandonos cortos**, los que cuelgan en los primeros 5 segundos, porque casi siempre son errores de marcación o gente que cambió de idea antes de oír nada. El abandono crece con la espera, pero también depende de la paciencia de cada tipo de cliente: Patricia, con la cartera robada a las 22:40, no cuelga fácil; alguien que llama a preguntar por una promoción, sí. El capítulo 5 explica la paciencia; aquí basta con medirla.

**Ocupación** (*occupancy*): de todo el tiempo que los agentes están conectados y disponibles para atender, qué parte pasan atendiendo. Se calcula como tráfico ÷ agentes: 37,3 ÷ 43 = **87 %**. Con 42 agentes sube al 89 %. Una ocupación alta parece buena noticia (nadie está ocioso), pero por encima de 85 a 90 % la cola se vuelve frágil y los agentes no tienen respiro entre llamadas. En la cola nocturna del banco pasa lo contrario: con 4 Erlang y 7 agentes, la ocupación es del **57 %**, y es normal: una cola chica necesita holgura para cumplir el nivel de servicio. Por eso no se le exige la misma ocupación a una cola grande que a una chica.

**Utilización** (*utilization*): de todo el tiempo pagado, qué parte pasan atendiendo. La diferencia con la ocupación son los **reductores** (*shrinkage*): descansos, formación, reuniones, ausencias. Si los reductores son del 30 %, un agente con 87 % de ocupación tiene una utilización cercana al 61 % (0,70 × 0,87). Confundir las dos métricas lleva a conclusiones malas: «los agentes trabajan solo el 61 % del tiempo» no es una queja, es la cuenta.

**Adherencia** (*schedule adherence*): qué parte de su horario el agente estuvo en el estado que le tocaba (conectado cuando debía, en descanso cuando debía). Si Sergio planificó 43 agentes para las 9:00 y a las 9:10 hay 41 porque dos volvieron tarde del descanso, el plan estaba bien y la adherencia falló. Se calcula con los **estados del agente** que registra el ACD: disponible, en llamada, en trabajo posterior, en descanso, en formación.

*Diagrama: **Las métricas en pares que se equilibran.** Cuatro pares, cada uno en una fila: a la izquierda, la métrica de eficiencia o velocidad; a la derecha, la que la equilibra. Nivel de servicio frente a ocupación (contestar rápido exige agentes libres), AHT frente a FCR (atender corto puede dejar problemas sin resolver), costo por contacto frente a costo por resolución, y adherencia frente a satisfacción. En el centro de cada par, una balanza y la pregunta que se hace al mirarlos juntos.* ([ver el diagrama](https://aaramirez.github.io/call-center/11-metricas.html#11-diagrama-1))

## Satisfacción, NPS y esfuerzo del cliente

Hasta aquí, todo sale de los sistemas. Las tres métricas siguientes salen de **preguntarle al cliente**, casi siempre con una encuesta corta al final de la llamada (por el IVR, con tonos) o por **SMS** (*Short Message Service*, servicio de mensajes cortos), correo o WhatsApp minutos después.

- **Satisfacción** (*Customer Satisfaction*, CSAT): «¿Qué tan satisfecho quedó con la atención?», en una escala de 1 a 5. Se reporta como el porcentaje que eligió 4 o 5. Mide la atención de ese contacto.
- **NPS** (*Net Promoter Score*, índice neto de promotores): «Del 0 al 10, ¿qué tan probable es que recomiende a Fibra Ejemplo a un amigo?». Los que dan 9 o 10 son promotores; los de 0 a 6, detractores. El NPS es el porcentaje de promotores menos el de detractores, y va de −100 a +100. Lo propuso Fred Reichheld en 2003. Mide la relación con la empresa, no solo la llamada: Héctor puede dar un 10 a Lucía en la encuesta de satisfacción y un 3 en el NPS, porque está enojado con el corte.
- **Esfuerzo del cliente** (*Customer Effort Score*, CES): «¿Qué tan fácil fue resolver su consulta?», por ejemplo de 1 a 7. Sale de la idea de que la lealtad se pierde más por el esfuerzo (repetir datos, ser transferido tres veces, volver a llamar) que por no recibir un trato excepcional.

Las encuestas tienen un sesgo conocido: contestan sobre todo los muy contentos y los muy enojados. Por eso se miran como tendencia y por cola, no como verdad absoluta, y se cruzan con lo que dicen los sistemas. La **analítica de voz** del capítulo 7 agrega una cuarta fuente: estimar la satisfacción en todas las llamadas a partir de lo que se dice, no solo en las pocas que contestan la encuesta.

## Costo por contacto y por resolución

Para finanzas, la pregunta es otra: **¿cuánto cuesta atender?** Las dos respuestas más usadas son:

- **Costo por contacto**: el costo total del centro en un periodo (sueldos, puestos, plataforma, troncales, supervisión, edificio) dividido por los contactos atendidos.
- **Costo por resolución**: el mismo costo dividido por los problemas resueltos.

La diferencia entre las dos es el FCR. Si una cola cuesta 10.000 en una semana y atiende 2.000 llamadas, cada contacto cuesta 5. Si solo el 60 % de los problemas se resolvió (y el resto son llamadas repetidas del mismo problema), cada resolución cuesta 10.000 ÷ 1.200 ≈ 8,3. Bajar el costo por contacto atendiendo más corto puede **subir** el costo por resolución, porque multiplica las repeticiones.

En un centro tercerizado como Contacto Uno, este número también es el **modelo de cobro**. El contrato con Fibra Ejemplo puede cobrar por hora de agente, por llamada atendida o por resultado (por ejemplo, por caso resuelto). Cada forma premia algo distinto: cobrar por llamada premia atender muchas, aunque se repitan; cobrar por resolución premia resolver. Elegir la forma de cobro es elegir qué métrica va a mandar.

## Tableros en tiempo real y reportes históricos

¿De dónde salen todos estos números? De los **eventos** que registran los sistemas que ya viste en el curso. Cada vez que algo pasa (la llamada entra, el IVR la pasa a la cola, el agente contesta, la pone en espera, cuelga, termina la tipificación), la plataforma anota un evento con la hora exacta. Con esos eventos se arman dos tipos de reporte que no se parecen.

**El tablero en tiempo real** (*real-time dashboard*), y su versión en pantalla grande, el **tablero de pared** (*wallboard*), muestra lo que pasa ahora: llamadas en cola, la más antigua esperando, agentes por estado, nivel de servicio de los últimos 15 o 30 minutos. Lo usan Mónica para mover gente y Sergio para decidir si adelanta un descanso. Lo alimenta directamente el ACD con sus eventos, y se actualiza cada pocos segundos.

**Los reportes históricos** (*historical reports*) cuentan lo que pasó: por media hora, día, semana o mes. Salen de los **registros de cada llamada**: el **CDR** (*Call Detail Record*, registro detallado de la llamada) de la central, con origen, destino, hora y duración, y el **registro de la interacción** de la plataforma del centro de contacto, que agrega la cola, el agente, los tiempos de cada tramo y la tipificación. Esos registros se copian a un **almacén de datos** (*data warehouse*), donde se cruzan con el CRM (motivo y cliente), con las encuestas y con el sistema de fuerza de trabajo (horarios), y desde ahí se arman los reportes.

*Diagrama: **Cómo una llamada se convierte en métricas.** Cinco participantes de izquierda a derecha: el ACD, el registro de la interacción, el tablero en tiempo real, el almacén de datos y el reporte histórico. El tiempo corre hacia abajo. ① El ACD emite eventos mientras ocurre la llamada de Héctor (entra a la cola a las 9:00:40, la contesta Lucía a las 9:00:56). ② Esos eventos llegan al tablero en tiempo real en segundos y mueven el nivel de servicio de la media hora. ③ Al terminar el trabajo posterior, la plataforma cierra el registro de la interacción con todos sus tiempos. ④ Cada pocos minutos u horas, una carga lleva los registros al almacén de datos. ⑤ El almacén los cruza con el CRM, las encuestas y los horarios. ⑥ El reporte del día siguiente muestra el nivel de servicio, el AHT, el abandono y el FCR por cola. A la derecha, la fase: tiempo real (segundos) o histórico (horas o días).* ([ver el diagrama](https://aaramirez.github.io/call-center/11-metricas.html#11-diagrama-3))

Una consecuencia práctica: **el tablero y el reporte no siempre coinciden.** El tablero cuenta la llamada cuando entra; el reporte, cuando se cierra. Una llamada que empezó a las 9:29 y terminó a las 9:35 cae en una media hora distinta según quién la cuente. Y el FCR nunca está en el tablero, porque para saber si un cliente vuelve hay que esperar días.

> **Laboratorio interactivo: Calculadora de métricas**
>
> Este es el registro simulado de un lunes completo en Contacto Uno: cada fila es una llamada, con su cola, su hora, su espera, si se abandonó, sus tres tiempos de atención y si el cliente volvió a llamar por lo mismo. Elige la cola y la franja horaria y mira el nivel de servicio, la espera media, el AHT, el abandono y el FCR. Después cambia la fórmula del nivel de servicio y mira cuánto se mueve el número con los mismos datos.
>
> Datos simulados con semilla fija: 43 agentes de 9:00 a 9:30 en Fibra Ejemplo y 7 de 22:00 a 22:30 en el banco, como en los números del curso; en otras horas, el plan tiene huecos a propósito. Por el azar y los abandonos, la simulación no da exactamente los valores de Erlang C (80,7 % y 15,6 s), pero se acerca. Una llamada «repetida» es la de un cliente que volvió a llamar por lo mismo en 7 días. El banco atiende las 24 horas; su franja de las 22:00 tiene el mismo volumen que la noche del domingo de Patricia.
>
> Se usa en la página: https://aaramirez.github.io/call-center/11-metricas.html#11-lab-1

### Práctica (en la terminal): Calcula tú las métricas de seis llamadas

Vas a escribir un programa corto en Python que lee un registro de llamadas inventado y calcula el nivel de servicio, la espera media, el AHT y el abandono. Necesitas Python 3 (en Windows, desde python.org o la Microsoft Store). Guarda este texto en un archivo llamado `metricas.py`:

```
llamadas = [
    # (cola s, abandonada, conversacion s, en espera s, posterior s)
    (8, False, 250, 0, 55),
    (31, False, 210, 40, 70),
    (3, True, 0, 0, 0),
    (45, True, 0, 0, 0),
    (12, False, 260, 20, 55),
    (0, False, 240, 20, 60),
]
atendidas = [l for l in llamadas if not l[1]]
abandonadas = [l for l in llamadas if l[1]]
en_meta = [l for l in atendidas if l[0] <= 20]
largas = [l for l in abandonadas if l[0] > 5]
print("Nivel de servicio (sobre ofrecidas):", round(100 * len(en_meta) / len(llamadas), 1), "%")
print("Nivel de servicio (sobre atendidas):", round(100 * len(en_meta) / len(atendidas), 1), "%")
print("Nivel de servicio (sin abandonos cortos):", round(100 * len(en_meta) / (len(atendidas) + len(largas)), 1), "%")
print("Espera media de las atendidas:", round(sum(l[0] for l in atendidas) / len(atendidas), 1), "s")
print("AHT:", round(sum(l[2] + l[3] + l[4] for l in atendidas) / len(atendidas)), "s")
print("Abandono:", round(100 * len(abandonadas) / len(llamadas), 1), "%")
```

Después, en la carpeta donde lo guardaste, ejecútalo:

```
# Windows
python metricas.py

# macOS y Linux
python3 metricas.py
```

1. Anota los tres niveles de servicio. Son los mismos datos con tres fórmulas.
2. Cambia la espera de la segunda llamada de 31 a 18 segundos y vuelve a ejecutar.
3. Agrega a la lista una llamada abandonada a los 2 segundos (la línea `(2, True, 0, 0, 0),`) y mira qué fórmula cambia y cuál no.

**Qué observar:** con los datos originales, el nivel de servicio va del 50 % (sobre ofrecidas) al 75 % (sobre atendidas) y queda en 60 % si se descuentan los abandonos cortos, y el AHT da 320 segundos, como la cola de Fibra Ejemplo. Una sola llamada mueve mucho los porcentajes cuando hay pocas: por eso los reportes de media hora de una cola chica, como la nocturna del banco, saltan tanto. El abandono a los 2 segundos sube el abandono y baja la fórmula sobre ofrecidas, pero no toca la que descuenta los abandonos cortos.

## Cuando la métrica se vuelve el objetivo: colgar rápido para bajar el AHT

El economista Charles Goodhart dejó una observación que en los centros de contacto se cumple todos los días, y que suele citarse así: **cuando una medida se convierte en objetivo, deja de ser una buena medida.** Si a los agentes se les paga un bono por bajar su AHT, el AHT baja. Lo que no se ve en el tablero es cómo.

Las formas de «mejorar» un indicador sin mejorar la atención son conocidas, y los analistas de calidad como Paula las buscan a propósito:

- **Bajar el AHT**: transferir llamadas difíciles a otra cola, dejar el trabajo posterior a medias, prometer «lo llamamos» sin abrir el ticket o, en el peor caso, cortar la llamada. El AHT baja; el FCR y la satisfacción caen, y las llamadas repetidas suben.
- **Subir el nivel de servicio**: contestar y poner en espera enseguida, o cambiar en silencio la fórmula para que los abandonos no cuenten.
- **Subir el FCR medido por el agente**: marcar «resuelto» en todo.
- **Subir la satisfacción**: pedirle al cliente que conteste la encuesta solo cuando la llamada salió bien.

La defensa es la idea de todo el capítulo: **mirar las métricas en pares**. Si el AHT de un agente baja y su FCR baja con él, el agente no se volvió más eficiente: empezó a dejar trabajo para la próxima llamada. Si el nivel de servicio sube y el tiempo en espera dentro de la llamada también, alguien está contestando para poner en espera. Y para eso hacen falta los datos de varios sistemas cruzados en el almacén de datos, no la pantalla de un solo sistema.

El laboratorio muestra la cuenta completa: qué pasa con las llamadas, los agentes y el costo cuando se exige un AHT más bajo que el que el trabajo necesita.

> **Laboratorio interactivo: Tira y afloja**
>
> Baja el AHT exigido desde los 320 segundos naturales de la cola de Fibra Ejemplo y mira qué pasa con el FCR, las llamadas repetidas, los agentes que pide Erlang C para el 80/20 y el costo por resolución. Mueve también cuánto daña el apuro al FCR: si lo que se recorta es desperdicio, el daño es cero y bajar el AHT ahorra de verdad.
>
> Supuestos del laboratorio: la cola de Fibra Ejemplo recibe 420 llamadas por hora con un AHT natural de 320 s y un FCR del 75 %; cuatro de cada cinco clientes no resueltos vuelven a llamar. Los agentes salen de Erlang C para 80 % en 20 s. «Daño al FCR» son los puntos de FCR que se pierden por cada 10 s que se recortan del AHT natural. El costo es un número de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/call-center/11-metricas.html#11-lab-2

> **Un caso real.** Un centro de contacto de la región que atendía a un operador de fibra puso como meta principal de sus agentes un AHT de cuatro minutos. En tres meses, el AHT bajó casi un minuto y el reporte mensual se veía mejor que nunca. Pero el volumen de llamadas subió, aunque el número de clientes era el mismo: los motivos «sigo sin servicio» y «nadie me llamó» crecieron, y el costo total del servicio subió en lugar de bajar. Al cruzar los registros con el CRM, el equipo de calidad vio que muchas llamadas cortas terminaban sin ticket. La meta se cambió por un par: AHT y FCR juntos, con un tope de llamadas repetidas por agente. El AHT subió unos segundos y el volumen bajó.

> **En la práctica.** Cuando alguien te muestre una métrica del centro de contacto, haz tres preguntas. Primera: **¿con qué fórmula?** (qué se cuenta abajo, qué se descuenta, en qué ventana). Segunda: **¿en qué intervalo?** (un día bueno puede esconder una hora mala; el nivel de servicio se mira por media hora). Tercera: **¿cuál es su par?** (si te muestran el AHT, pide el FCR; si te muestran la ocupación, pide el nivel de servicio). En la cola de Fibra Ejemplo, un lunes normal a las 9:00 debería verse así: 80/20 cumplido con 43 agentes, AHT de 320 segundos y ocupación cercana al 87 %. Si algún número se aleja, la pregunta no es «¿quién lo hizo mal?», sino «¿qué otro número se movió con él?».

**Lo que te llevas:** las métricas se miran en pares que se equilibran: velocidad con resolución, eficiencia con satisfacción. Un número solo, convertido en meta, siempre encuentra la forma de mejorar sin que mejore la atención.

### Pruébate

- **¿Qué quiere decir una meta de nivel de servicio 80/20?**
  Respuesta: Que el 80 % de las llamadas se contesten en 20 segundos o menos. Hay que aclarar con qué fórmula: si las abandonadas cuentan abajo, si se descuentan los abandonos cortos.
- **¿De qué tres partes está hecho el AHT y cuánto suman en la cola de Fibra Ejemplo?**
  Respuesta: Conversación (240 s), espera en línea (20 s) y trabajo posterior (60 s): 320 segundos.
- **Con 420 llamadas por hora y un AHT de 320 segundos, ¿cuál es el tráfico en Erlang?**
  Respuesta: 420 × 320 ÷ 3.600 = 37,3 Erlang.
- **¿Por qué la cola nocturna del banco tiene una ocupación del 57 % y eso no es un problema?**
  Respuesta: Porque es una cola chica (4 Erlang): para contestar el 80 % en 20 segundos necesita holgura, y con 7 agentes hay más tiempo libre. Con 6 agentes el nivel de servicio cae al 75,9 %.
- **¿Qué diferencia hay entre ocupación y utilización?**
  Respuesta: La ocupación es el tiempo atendiendo sobre el tiempo conectado y disponible; la utilización es el tiempo atendiendo sobre el tiempo pagado, que incluye descansos, formación y ausencias (los reductores).
- **Un agente baja su AHT de 320 a 260 segundos en un mes y su FCR cae del 75 % al 60 %. ¿Mejoró?**
  Respuesta: Probablemente no: está dejando problemas sin resolver que vuelven como llamadas repetidas. Hay que mirar las dos métricas juntas y el costo por resolución.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué parámetro describe la paciencia de los clientes en el modelo Erlang A y cómo se estima con los abandonos reales?
   Pista: busca «Erlang A abandonment Palm model patience theta».
2. ¿Por qué el NPS se calcula restando porcentajes y qué críticas ha recibido como medida?
   Pista: busca «Net Promoter Score criticism».
3. ¿Qué es el sesgo de no respuesta en las encuestas y cómo se corrige?
   Pista: busca «non-response bias survey weighting».
4. ¿Qué es un esquema en estrella (*star schema*) y por qué se usa en un almacén de datos?
   Pista: busca «star schema fact table dimension table».
5. ¿Qué es la ley de Campbell y cómo se relaciona con la de Goodhart?
   Pista: busca «Campbell's law Goodhart's law».

### Para saber más

- [Calculadora de Erlang de Call Centre Tools (inglés)](https://www.callcentretools.com/tools/erlang-calculator/) · herramienta
- [The One Number You Need to Grow, F. Reichheld, Harvard Business Review, 2003 (inglés)](https://hbr.org/2003/12/the-one-number-you-need-to-grow) · lectura
- [Stop Trying to Delight Your Customers, Harvard Business Review, 2010 (inglés)](https://hbr.org/2010/07/stop-trying-to-delight-your-customers) · lectura
- [Atención al cliente, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Investigación de operaciones: la teoría de colas a fondo](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) · curso
