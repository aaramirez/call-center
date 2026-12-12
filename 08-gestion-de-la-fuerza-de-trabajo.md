---
titulo: "Gestión de la fuerza de trabajo: cuántas personas y a qué hora"
curso: "Cómo funciona un call center"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gestión de la fuerza de trabajo: cuántas personas y a qué hora

*Los 43 agentes que atendieron a Héctor el lunes a las 9:00 no estaban ahí por casualidad: alguien los calculó una semana antes, media hora por media hora. Este capítulo cuenta cómo se pronostican las llamadas, cómo Erlang C las convierte en agentes, por qué hay que contratar más personas de las que la fórmula pide y qué se hace cuando el día no sigue al plan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html.

Martes de la semana anterior, cuatro de la tarde. Sergio, el analista de fuerza de trabajo de Contacto Uno, tiene abierta una planilla con 28 filas: una por cada media hora del lunes siguiente, de 7:00 a 21:00, para la cola de Fibra Ejemplo. En la fila de las 9:00 dice «210 llamadas». Al lado, «43 agentes». Y más al lado, «62 personas con turno». Con esos números va a publicar el horario de la semana para casi doscientos agentes, que van a organizar su vida alrededor de él.

Seis días después, a las 9:00, Héctor Salinas llama porque se quedó sin Internet. Lo atiende Lucía después de 16 segundos en la cola, como contaron los capítulos 2 y 5. Que Lucía estuviera conectada y libre en ese momento no fue suerte: fue el resultado de esa planilla. Este capítulo cuenta cómo se arma, de dónde salen esos tres números y qué hace Sergio cuando, a las 11:00 de ese mismo lunes, la realidad deja de parecerse al plan.

## La analogía del restaurante que decide cuántos meseros poner cada media hora

Piensa en el dueño de un restaurante. Sabe que los lunes al mediodía se llena, que a las cuatro de la tarde casi no entra nadie y que los viernes a la noche hay fila. Si pone diez meseros todo el día, a las cuatro le sobran ocho y les paga por mirar la puerta; si pone cuatro todo el día, al mediodía los clientes esperan veinte minutos para pedir y algunos se van. Lo que hace un buen dueño es otra cosa: mira cuántos clientes tuvo los lunes anteriores, hora por hora, decide cuánto puede esperar un cliente antes de enojarse, calcula cuántos meseros hacen falta en cada franja y arma los turnos para que entren y salgan siguiendo esa curva. Y como sabe que alguno se enferma y que todos almuerzan, contrata un poco más de los que la cuenta pide.

> **Imagínalo así.** El restaurante tiene clientes que llegan, meseros que atienden y un dueño que planifica. El centro de contacto tiene llamadas que llegan, agentes que atienden y un analista de fuerza de trabajo que planifica. La diferencia es de escala y de precisión: el restaurante piensa por horas y con intuición; el centro de contacto piensa por medias horas, con fórmulas, y con cientos de personas. Pero las preguntas son las mismas: ¿cuántos clientes van a venir?, ¿cuánto pueden esperar?, ¿cuántas personas necesito?, ¿quién entra a qué hora?

A ese trabajo se le llama **gestión de la fuerza de trabajo**, o **WFM** (*Workforce Management*). Es a la vez un proceso, un puesto (el de Sergio) y un tipo de sistema. El proceso es un ciclo que se repite cada semana y cada día, y que se alimenta de lo que pasó: lo que la cola hizo el lunes pasado es el dato principal para planificar el próximo.

*Diagrama: **El ciclo de la gestión de la fuerza de trabajo.** Seis pasos en círculo, en el sentido de las agujas del reloj. ① El histórico del **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas; llamadas y duración por media hora) alimenta el ② pronóstico. El pronóstico pasa por ③ Erlang C, que devuelve los agentes en línea que pide cada media hora. ④ Los reductores convierten esos agentes en personas con turno. ⑤ Los turnos se publican a los agentes. ⑥ El día se vigila en tiempo real: adherencia, nivel de servicio y ajustes. Lo que realmente pasó vuelve al histórico y cierra el ciclo. El color dice quién hace cada paso: el ACD registra (1), Sergio trabaja con el sistema WFM (2 a 5) y Mónica, Sergio y los agentes corrigen en vivo (6).* ([ver el diagrama](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-diagrama-1))

## Pronosticar: patrones por hora, día, mes, campañas y fallas masivas

El **pronóstico** (*forecast*) responde dos preguntas para cada media hora: cuántos contactos van a llegar y cuánto va a durar cada uno. La segunda se mide con el **AHT** (*Average Handle Time*, tiempo medio de atención): la conversación, más el tiempo en espera durante la llamada, más el **trabajo posterior** (*after-call work*), los segundos que el agente usa después de colgar para tipificar y anotar. En la cola de Fibra Ejemplo, el AHT de un lunes por la mañana es de 320 segundos: 240 de conversación, 20 de espera y 60 de trabajo posterior.

¿De dónde sale el número de llamadas? Del **histórico** (*historical data*) que guarda el ACD, el distribuidor del capítulo 5: cuántas llamadas entraron en cada media hora de cada día. Al mirarlo aparecen patrones que se repiten, como capas que se suman:

- **Por hora del día.** En la cola de soporte de un operador, las llamadas suben desde las 7:00, llegan al máximo a media mañana, bajan al mediodía, tienen un segundo repunte después de almorzar y caen de noche. La curva tiene forma de dos jorobas.
- **Por día de la semana.** El lunes es el día más pesado: llama la gente que tuvo problemas el fin de semana y esperó. El sábado y el domingo tienen menos llamadas y una curva más plana.
- **Por día del mes.** Los días en que llegan las facturas y los días de vencimiento traen llamadas de facturación y de pagos. En el banco, los días de pago de sueldos mueven las consultas de saldo.
- **Por mes y temporada.** Diciembre, el inicio de clases o el verano cambian el volumen de todo el mes.
- **Por eventos planificados.** Una campaña de ventas, un cambio de precios, una migración de sistemas o un correo masivo del cliente. Son los que más se olvidan: la cola se entera cuando ya está llena. Por eso Sergio le pide a Fibra Ejemplo el calendario de sus campañas.

El método más sencillo, y todavía muy usado, es el **promedio de semanas comparables**: para el lunes que viene, se toman los últimos seis u ocho lunes normales (sin feriados ni fallas grandes), se promedia cada media hora y se ajusta por la tendencia (si la base de clientes crece, crecen las llamadas) y por los eventos conocidos. Los sistemas de planificación hacen lo mismo con métodos estadísticos más finos, como el suavizado exponencial o los modelos de series de tiempo, y hoy también con aprendizaje automático, pero la lógica es la misma: el pasado, separado en capas, más lo que se sabe del futuro.

*Diagrama: **Un lunes de la cola de Fibra Ejemplo, media hora por media hora.** Barras: llamadas por hora pronosticadas en cada media hora, de 7:00 a 21:00, con las dos jorobas de la mañana y de la tarde; el máximo, 420 llamadas por hora, cae a las 9:00. Debajo de cada barra, los agentes que pide Erlang C para el 80/20 (de 14 a las 7:00 a 43 a las 9:00). La línea punteada es el promedio del día, unas 301 llamadas por hora, que pide 32 agentes. Las barras rojas son las medias horas en que esos 32 agentes no alcanzan ni para que la cola se vacíe: de 9:00 a 11:30.* ([ver el diagrama](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-diagrama-2))

El lunes de Héctor, el pronóstico decía 420 llamadas por hora para la media hora de las 9:00: 210 llamadas en esos treinta minutos, con 320 segundos de AHT. Lo que el pronóstico no sabía es que a las 8:40 una cuadrilla de una obra municipal iba a cortar un cable en Las Acacias. Ese corte afectó a dos manzanas y sumó unas pocas llamadas, que además el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva) atendió en parte con el aviso de falla del capítulo 4. Ningún pronóstico adivina las **fallas masivas** (*mass outages*); lo que sí se puede planificar es qué hacer cuando ocurren, como se verá al final del capítulo.

¿Qué tan bueno es un pronóstico? Se mide comparándolo con lo que pasó. Una medida común es el error porcentual de cada media hora: si se pronosticaron 210 llamadas y llegaron 231, el error fue del 10 %. Un pronóstico diario suele quedar a menos del 5 % del real; uno por media hora, a menos del 10 % o 15 %. Errores más grandes casi siempre tienen una causa que se puede anotar (una campaña que nadie avisó, un feriado mal cargado) y que mejora el pronóstico siguiente.

## Del pronóstico a los agentes: Erlang C y el nivel de servicio buscado

Con las llamadas y el AHT de una media hora, la primera cuenta es el **tráfico** (*traffic load*): cuántos agentes estarían ocupados todo el tiempo si las llamadas llegaran perfectamente parejas. Se mide en **erlangs**, la unidad que lleva el nombre del ingeniero danés Agner Krarup Erlang, que estudió las centrales telefónicas de Copenhague a principios del siglo XX:

> tráfico = llamadas por hora × AHT en segundos ÷ 3.600 = 420 × 320 ÷ 3.600 = 37,3 erlangs

Pero con 37 o 38 agentes la cola no funciona, porque las llamadas llegan al azar y los ratos tranquilos no se pueden guardar para los picos. El capítulo 5 lo explicó con la curva del palo de hockey. La fórmula que dice cuántos agentes hacen falta, sabiendo que las llamadas llegan al azar y que el cliente espera en la cola, es **Erlang C**. Le das el tráfico, el AHT y un número de agentes, y te devuelve la probabilidad de que una llamada tenga que esperar y cuánto espera en promedio.

Falta decidir cuánto se acepta que espere el cliente. Eso es el **nivel de servicio** (*service level*): el porcentaje de llamadas que se atienden antes de cierto número de segundos. Contacto Uno y Fibra Ejemplo pactaron el **80/20**: el 80 % de las llamadas, atendidas en menos de 20 segundos. Es un valor muy común en la industria, pero no una ley; el banco podría pedir 90/15 para la línea de robo de tarjetas y 70/60 para las consultas generales. Con Erlang C, el nivel de servicio se calcula así:

> nivel de servicio = 1 − C × e^(−(N − A) × T ÷ AHT)

donde C es la probabilidad de esperar que da Erlang C, N los agentes, A el tráfico y T el objetivo en segundos (20). Sergio no hace esta cuenta a mano: prueba con 38 agentes, 39, 40… hasta que el resultado pasa del 80 %. Para la media hora de las 9:00 el primer número que cumple es **43 agentes**, con un 80,7 % de llamadas atendidas en 20 segundos, una espera media de 15,6 segundos y una **ocupación** (*occupancy*, la parte del tiempo en que los agentes están atendiendo) del 87 %. Con 42 agentes, el nivel de servicio cae a 73,4 % y la espera media sube a 24,4 segundos.

Esa cuenta se repite para cada una de las 28 medias horas del lunes. El resultado es una fila de números que sube de 14 agentes a las 7:00 a 43 a las 9:00, baja a 33 al mediodía, vuelve a 37 a las 14:00 y termina en 17 a las 20:30. Ese es el **requerimiento** (*requirement*): los agentes que tienen que estar conectados y atendiendo, minuto a minuto, para cumplir el 80/20.

Aquí aparece la razón del patrón de este capítulo. El lunes tiene 4.215 llamadas pronosticadas: unas 301 por hora en promedio. Con ese promedio, Erlang C pide 32 agentes. Si Sergio pusiera 32 agentes de 7:00 a 21:00, a las 7:00 sobrarían 18 y de las 9:00 a las 11:30 la cola no se vaciaría nunca: con 32 agentes y 37 erlangs, entran más llamadas de las que se pueden atender. **El promedio del día no existe para el cliente que llama a las 9:00.**

### Práctica (en la terminal): Calcula el requerimiento de un lunes con Python

Vas a calcular con Erlang C los agentes que pide cada media hora del lunes de la cola de Fibra Ejemplo y las personas con turno que hacen falta con un 30 % de reductores. Necesitas Python 3 instalado. Guarda este programa como `erlang_lunes.py`:

```
import math

def erlang_c(n, a):
    """Probabilidad de que una llamada espere, con n agentes y a erlangs."""
    termino, suma = 1.0, 1.0
    for k in range(1, n):
        termino *= a / k
        suma += termino
    termino *= a / n
    cola = termino * n / (n - a)
    return cola / (suma + cola)

def nivel_servicio(n, a, objetivo, aht):
    if n <= a:
        return 0.0
    return 1 - erlang_c(n, a) * math.exp(-(n - a) * objetivo / aht)

AHT, OBJETIVO, META, REDUCTORES = 320, 20, 0.80, 0.30
llamadas_por_hora = [110, 160, 240, 330, 420, 410, 400, 390, 380, 360, 330, 310, 320, 340,
                     350, 350, 340, 330, 320, 310, 300, 290, 280, 270, 250, 220, 180, 140]

for i, llamadas in enumerate(llamadas_por_hora):
    a = llamadas * AHT / 3600
    n = math.floor(a) + 1
    while nivel_servicio(n, a, OBJETIVO, AHT) < META:
        n += 1
    personas = math.ceil(n / (1 - REDUCTORES))
    hora = f"{7 + i // 2:02d}:{30 * (i % 2):02d}"
    print(f"{hora}  {llamadas:4d} llamadas/h  {a:5.1f} erlangs  {n:3d} agentes  {personas:3d} con turno")
```

```
# Windows
python erlang_lunes.py

# macOS y Linux
python3 erlang_lunes.py
```

1. Busca la fila de las 09:00 y compárala con la del capítulo: 37,3 erlangs, 43 agentes y 62 personas con turno.
2. Cambia `META` a `0.90` y vuelve a correrlo: anota cuántos agentes pide ahora la media hora de las 9:00.
3. Cambia `REDUCTORES` a `0.35` y mira cuánto crece la columna de personas.

**Qué observar:** el requerimiento sigue la curva de las llamadas, pero no en proporción: a las 7:00 hay 9,8 erlangs y hacen falta 14 agentes (un 43 % más que el tráfico), mientras que a las 9:00 hay 37,3 erlangs y bastan 43 (un 15 % más). Las colas chicas necesitan mucho más margen, que es la economía de escala del capítulo 5. Subir el objetivo del 80 % al 90 % cuesta unos cuantos agentes en cada media hora, y los reductores multiplican todo lo demás.

## Reductores: descansos, formación, ausentismo y rotación

Los 43 agentes que pide Erlang C tienen que estar **en línea**: conectados, disponibles o atendiendo. Pero una persona con turno de 8:00 a 16:00 no está en línea las ocho horas. Almuerza, toma sus descansos, tiene media hora de retroalimentación con Paula, la analista de calidad, una reunión de equipo, y a veces se enferma o no llega. Todo el tiempo pagado en que una persona no puede atender se llama **reductores** (*shrinkage*), y se expresa como un porcentaje del tiempo programado.

En Contacto Uno, los reductores de la cola de Fibra Ejemplo suman un 30 %, repartidos más o menos así:

| Reductor | Qué es | Parte del tiempo programado |
|---|---|---|
| Descansos y almuerzo | Las pausas que fija la ley y el contrato | 11 % |
| Formación y retroalimentación | Cursos de producto, sesiones de calidad, prácticas de sistemas nuevos | 8 % |
| Ausentismo | Enfermedades, permisos, llegadas tarde y faltas | 8 % |
| Reuniones y otros | Reuniones de equipo, problemas técnicos del puesto | 3 % |

Si el 30 % del tiempo se pierde, para tener 43 agentes en línea hace falta programar más gente. La cuenta no es sumar el 30 % (43 × 1,3 = 56), sino dividir por la parte que queda:

> personas con turno = agentes en línea ÷ (1 − reductores) = 43 ÷ 0,70 = 61,4 → **62 personas**

La diferencia importa. Sumar el 30 % daría 56 personas, que con un 30 % de reductores dejan 39 agentes en línea, y con 39 agentes la cola de las 9:00 atiende a tiempo apenas el 36 % de las llamadas, con más de dos minutos de espera media.

*Diagrama: **De 62 personas con turno a 43 agentes en línea.** Una cascada de izquierda a derecha. La primera barra, 62 personas programadas para la media hora de las 9:00. Cada escalón resta un reductor: unas 7 personas en descanso o almuerzo, 5 en formación o retroalimentación, 5 ausentes y 2 en reuniones u otros. La última barra, 43 agentes en línea, coincide con lo que pide Erlang C para el 80/20. Debajo, la cuenta: 43 ÷ (1 − 0,30) = 61,4, que se redondea hacia arriba.* ([ver el diagrama](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-diagrama-3))

Los reductores no son un número fijo. Sergio separa los **planificados**, que conoce de antemano y puede mover (los cursos, las sesiones de calidad, las reuniones), de los **no planificados**, que solo puede estimar con el histórico (el ausentismo, los problemas técnicos). Los planificados se acomodan donde molestan menos: nadie programa un curso el lunes a las 9:00; se programa el miércoles a las 15:00, cuando la curva baja y sobra gente. En la práctica, el porcentaje de reductores cambia a lo largo del día y de la semana, y los sistemas de planificación lo manejan media hora por media hora.

La **rotación** (*attrition*) es otra clase de reductor, más lenta: los agentes que renuncian o dejan la empresa. En los centros de contacto es alta; no es raro que un tercio de los agentes cambie en un año. Su efecto no se ve en el turno de mañana sino en el de dentro de dos meses, porque un agente nuevo necesita varias semanas de formación antes de atender solo. Por eso la planificación tiene dos horizontes: el de **largo plazo** (*capacity planning*), que decide a cuántas personas contratar y formar cada mes contando con la rotación, y el de **corto plazo**, que decide quién trabaja qué turno la semana que viene. Si el largo plazo falla, el corto plazo no tiene con quién armar los turnos.

### Práctica (en el navegador): Reproduce los 43 agentes y los 62 turnos en una calculadora pública

Vas a usar una calculadora de Erlang gratuita, sin registro, para comprobar los números de la media hora de las 9:00 y ver qué cambia al agregar los reductores.

1. Abre la [calculadora de Erlang de Call Centre Tools](https://www.callcentretools.com/tools/erlang-calculator/).
2. Carga 210 contactos en un período de 30 minutos, un AHT de 320 segundos y un objetivo del 80 % en 20 segundos. En las opciones avanzadas, pon la ocupación máxima en 100 % y los reductores (*shrinkage*) en 0 %.
3. Anota los agentes, el nivel de servicio y la espera media que devuelve.
4. Cambia los reductores a 30 % y vuelve a calcular. Después prueba con una ocupación máxima de 85 %.

**Qué observar:** sin reductores, la calculadora debe pedir 43 agentes, con un nivel de servicio cercano al 80,7 %. Con 30 % de reductores, el personal sube a unas 62 personas: la calculadora hace la misma división que Sergio. Al limitar la ocupación al 85 %, pide más agentes aunque el 80/20 ya se cumpla, porque algunos centros prefieren no tener a sus agentes ocupados más de ese porcentaje para evitar el desgaste. Esta calculadora también estima el abandono con Erlang A, el modelo que tiene en cuenta a los clientes que cuelgan (capítulo 5); si sus números difieren un poco de los del libro, es por esa razón o por cómo redondea.

## Turnos y horarios: cubrir la curva con personas reales

Con el requerimiento en personas para cada media hora, falta lo más difícil: convertirlo en **turnos** (*shifts*), es decir, en personas concretas que entran a una hora y salen a otra. Aquí la curva choca con la realidad:

- **Los turnos tienen largos fijos.** En Contacto Uno hay turnos de 8 horas (con el almuerzo y los descansos dentro, ya contados en los reductores) y algunos de 6 o de 4 horas para estudiantes. Nadie trabaja solo de 9:00 a 10:30 porque ahí está el pico.
- **La gente tiene reglas.** Las leyes laborales, el contrato colectivo, las horas de descanso entre un turno y el siguiente, los días libres, las preferencias de cada agente.
- **Las habilidades no son intercambiables.** Un agente de la cola del banco no puede atender soporte técnico de Fibra Ejemplo sin formación, y viceversa (capítulo 5, enrutamiento por habilidades).

El **horario** (*schedule*) es la asignación de esos turnos a personas con nombre. El trabajo de Sergio es elegir cuántas personas empiezan a cada hora para que la escalera de turnos siga la curva del requerimiento. Si empiezan pocas a las 8:00, falta gente a las 9:00; si empiezan muchas a las 7:00, sobran a las 7:00 y, peor, se van a las 15:00, justo cuando la tarde todavía tiene llamadas. Todo exceso de una media hora es dinero pagado por mirar la pantalla; todo faltante es una media hora en que la cola no cumple.

Los sistemas de planificación resuelven esto con **optimización matemática** (*optimization*): buscan, entre millones de combinaciones de turnos, la que cubre el requerimiento con el menor costo, respetando todas las reglas. Es un problema clásico de la investigación de operaciones; su teoría está en el curso [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html). Los descansos también se acomodan: el sistema no manda a almorzar a todos los del turno de 8:00 a la misma hora, sino que reparte los almuerzos entre las 11:30 y las 14:00, cuando la curva baja.

Después se publica el horario, normalmente con una o dos semanas de anticipación, y los agentes pueden pedir cambios: intercambiar un turno con un compañero, pedir un día libre o anotarse para horas extra. El sistema acepta un cambio solo si la cobertura de la media hora no queda por debajo del requerimiento.

Arma tú los turnos del lunes de Héctor.

> **Laboratorio interactivo: Del pronóstico al turno**
>
> La curva del lunes ya está cargada. Las barras muestran cuántas personas con turno pide cada media hora, según Erlang C y los reductores. Mueve cuántas personas toman cada turno (de 8 horas, y algunos de 4 y 6) y mira cómo la escalera de turnos (la línea) cubre o no la curva. Las medias horas en rojo no llegan al 80/20. Prueba la propuesta automática y después mueve los reductores.
>
> Turnos de 8 horas y algunos de 4 y 6 horas; el almuerzo y los descansos van dentro de los reductores. Erlang C con 320 s de AHT y objetivo 80 % en 20 s. Las personas en línea de cada media hora son las programadas × (1 − reductores), redondeadas hacia abajo.
>
> Se usa en la página: https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-lab-1

## Adherencia y gestión del día: mover gente cuando la realidad no sigue al plan

El horario publicado es una promesa. El día real se mide con dos números que el sistema WFM calcula comparando el horario con lo que registra el ACD:

- La **adherencia** (*schedule adherence*): qué parte del tiempo cada agente hizo lo que el horario decía en ese momento. Si el horario dice «en línea de 9:00 a 11:00» y la agente se conectó a las 9:07, esos siete minutos cuentan en contra, aunque después compense quedándose más tarde. Muchos centros buscan una adherencia de alrededor del 90 % o más.
- La **conformidad** (*conformance*): si el agente trabajó, en total, las horas que le tocaban, sin importar a qué hora. Se puede tener buena conformidad y mala adherencia: trabajar las ocho horas, pero corridas.

Para la cola, lo que importa es la adherencia. Los siete minutos que faltó una agente a las 9:00 no se compensan con siete minutos de más a las 16:00, porque a las 9:00 era cuando la cola los necesitaba. Con 43 agentes y 37,3 erlangs, dos agentes en pausa no planificada bastan para bajar del 80 % al 64 %, como mostró el capítulo 5. Por eso el sistema WFM tiene un tablero de **adherencia en tiempo real** (*real-time adherence*, RTA): una lista de los agentes que en este momento no están en el estado que dice su horario, con cuántos minutos llevan así.

La **gestión intradía** (*intraday management*) es lo que se hace durante el día para corregir el plan. Sergio y Mónica, la supervisora de la cola de Fibra Ejemplo, miran juntos cada media hora: llamadas reales contra pronosticadas, AHT real contra planificado, agentes en línea contra requeridos. Si una mañana las llamadas vienen un 5 % por encima del pronóstico, no hace falta nada. Si vienen un 30 % arriba, hay que actuar. Las palancas, de la más barata a la más cara:

1. **Recuperar los reductores planificados.** Postergar la formación y las sesiones de calidad de esa hora, mover los descansos un poco más tarde, cancelar la reunión de equipo.
2. **Pedir ayuda a otras colas del mismo cliente.** Los agentes de facturación y ventas de Fibra Ejemplo que tienen soporte como segunda habilidad pueden pasar a la cola de soporte; es el desborde que Mónica ya tiene configurado en el ACD (capítulo 5). Lo que no se puede es tomar agentes del banco: es otro cliente, con otro contrato, otra formación y otras reglas de seguridad.
3. **Bajar la cantidad de llamadas que llegan a la cola.** Activar el aviso de falla en el IVR (capítulo 4) y ofrecer la devolución de la llamada cuando la espera estimada es larga, que mueve una parte de la carga a horas más tranquilas.
4. **Sumar horas.** Pedir horas extra a los que ya están, adelantar la entrada del turno de la tarde o llamar a agentes de su día libre. Es lo más caro y lo más lento.

*Diagrama: **La gestión intradía cuando llega una falla masiva.** Cinco participantes con su línea de vida: el NOC (*Network Operations Center*, centro de operaciones de red: el que vigila la red) de Fibra Ejemplo, el ACD con el IVR, el sistema WFM, Sergio y Mónica, y los agentes; el tiempo corre hacia abajo. ① El ACD registra que las llamadas se duplican y la espera pasa de un minuto. ② El sistema WFM compara con el plan y alerta. ③ El NOC confirma que hay una falla masiva en varios barrios. ④ Sergio y Mónica piden a Julián activar el aviso en el IVR y la devolución de la llamada. ⑤ Suspenden la formación y pasan agentes de facturación y ventas a soporte. ⑥ Los agentes cambian de estado y de cola. ⑦ El ACD muestra que la espera baja. ⑧ El sistema WFM propone horas extra para la tarde. A la derecha, las fases: detectar, decidir y actuar, medir y ajustar, con lo que suele tomar cada una.* ([ver el diagrama](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-diagrama-4))

El lunes de Héctor tuvo su prueba a las 11:00. Además del corte de las 8:40 en Las Acacias, que fue chico, a media mañana una falla mayor dejó sin servicio a varios barrios de la ciudad. El pronóstico de las 11:00 decía 380 llamadas por hora y el plan tenía 40 agentes en línea. Llegaron 900. Con 900 llamadas por hora y 320 segundos de AHT, el tráfico es de 80 erlangs: para el 80/20 harían falta **88 agentes**, más del doble. Con los 40 del plan, la cola no se vacía nunca: entran el doble de llamadas de las que se pueden atender.

Ningún centro de contacto tiene 48 agentes de sobra esperando una falla. Lo que se hace es combinar las palancas: el aviso en el IVR hace que una parte de los clientes cuelgue informada; la devolución de la llamada saca otra parte de la hora pico; el desborde y la formación suspendida suman agentes en minutos; las horas extra llegan más tarde. Ninguna alcanza sola. Con todas juntas, las medias horas de las 11:00 y de las 11:30 se pierden igual, pero la de las 12:00 ya puede cumplir. Pruébalo.

> **Laboratorio interactivo: El día que no sigue al plan**
>
> Es lunes y el plan cubre bien el día. Provoca la falla masiva de las 11:00 y mira cómo cae el nivel de servicio de cada media hora hasta las 14:00. Después usa las palancas: activa el aviso en el IVR y la devolución de la llamada, mueve agentes desde facturación y ventas, suspende la formación y pide horas extra. Mira en qué media hora vuelves a cumplir el 80/20.
>
> Modelo de ejemplo: AHT de 320 s; el aviso en el IVR hace que un 35 % de las llamadas extra por la falla cuelguen informadas; la devolución saca un 15 % de las llamadas de 11:00 a 12:00 y las devuelve entre 13:00 y 14:00. El plan base tiene los agentes justos para el pronóstico normal.
>
> Se usa en la página: https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html#08-lab-2

> **Un caso real.** Un centro de contacto de la región que atiende a un operador de fibra planificaba bien sus días normales, pero cada falla masiva era una improvisación: los supervisores corrían por la sala, nadie sabía a quién se podía mover y el aviso en el IVR tardaba una hora en salir. Después de una mañana especialmente mala escribieron un procedimiento de contingencia de una página, con disparadores claros (si la espera pasa de dos minutos y el centro de operaciones confirma una falla, se activa el plan), una lista de agentes de otras colas del mismo cliente ya formados en soporte básico, un mensaje de IVR preparado de antemano y una regla para suspender la formación sin pedir permiso. En la falla siguiente, el nivel de servicio se recuperó en menos de una hora en lugar de en toda la mañana.

## Herramientas de gestión de la fuerza de trabajo (WFM) como ejemplos del mercado

En un centro chico, todo esto cabe en una hoja de cálculo con una fórmula de Erlang C. En un centro de 180 puestos con varias colas, habilidades cruzadas y reglas laborales, se usa un **sistema WFM**, que hace cinco cosas:

1. **Recoge los datos del ACD**: llamadas, duraciones y estados de cada agente, media hora por media hora, normalmente por una integración directa con la plataforma de contacto o por archivos que se cargan cada noche.
2. **Pronostica** con varios métodos estadísticos y deja que el analista ajuste por eventos.
3. **Calcula el requerimiento** con Erlang C, con Erlang A o con **simulación** (*simulation*), que reproduce la cola llamada por llamada y sirve cuando hay muchas colas y habilidades mezcladas, donde las fórmulas dejan de ser exactas.
4. **Arma y publica los horarios** con optimización, y gestiona los cambios que piden los agentes desde una aplicación en el celular.
5. **Vigila el día**: adherencia en tiempo real, alertas cuando una media hora se aleja del plan y propuestas de reprogramación.

Como ejemplos públicos del mercado están los módulos WFM de NICE, Verint y Calabrio, los de las plataformas de contacto en la nube como Genesys Cloud o Amazon Connect, y herramientas más chicas para centros medianos. Todos usan las mismas ideas de este capítulo; cambian la interfaz, los métodos de pronóstico, la integración con cada plataforma y el precio.

Desde 2020 se agregó un desafío: los agentes que trabajan desde su casa (capítulo 12). El horario es el mismo, pero la adherencia se mide con el estado del teléfono por software, y los problemas técnicos del puesto, que antes resolvía alguien de la sala, ahora son un reductor más.

> **En la práctica.** Cuando un agente pide cambiar su descanso «solo diez minutos» o salir media hora antes, lo que el supervisor ve en el sistema WFM es la cobertura de esa media hora: si sobran personas sobre el requerimiento, el cambio no afecta; si la media hora está justa, ese agente es la diferencia entre cumplir el 80/20 y no. Por eso muchos centros dejan que el propio sistema apruebe los cambios automáticamente cuando hay margen y los rechace cuando no lo hay. Y para el resto del operador o del banco, el aprendizaje es otro: una campaña, un cambio de precios o un correo masivo a los clientes tienen que llegar al calendario del planificador con semanas de anticipación, porque los agentes que van a atender esas llamadas se contratan y se forman antes.

Lucía atendió a Héctor después de 16 segundos en la cola porque, una semana antes, alguien pronosticó 210 llamadas para esa media hora, las convirtió en 43 agentes con Erlang C, las llevó a 62 personas con los reductores y armó una escalera de turnos que ponía a 62 personas en la sala a las 9:00 y no a las 10:00.

Lo que te llevas de este capítulo cabe en una frase: **se planifica para cada media hora, no para el día**. El promedio esconde las horas en que la cola explota. El requerimiento sale de la curva de llamadas con Erlang C, crece con los reductores y se cubre con turnos que siguen esa curva; el resto es vigilar el día y tener listas las palancas para cuando la realidad no sigue al plan.

### Pruébate

- **¿Qué dos cosas pronostica un analista de fuerza de trabajo para cada media hora?**
  Respuesta: Cuántos contactos van a llegar y cuánto va a durar cada uno (el AHT, que suma conversación, espera y trabajo posterior).
- **Con 420 llamadas por hora y un AHT de 320 segundos, ¿cuánto tráfico hay y por qué no alcanza con 38 agentes?**
  Respuesta: 37,3 erlangs. Con 38 agentes la ocupación sería del 98 %: como las llamadas llegan al azar, la cola casi nunca se vacía y la espera se dispara; para el 80/20 hacen falta 43.
- **Si Erlang C pide 43 agentes y los reductores son del 30 %, ¿cuántas personas hay que programar y por qué no 56?**
  Respuesta: 43 ÷ 0,70 = 61,4, es decir, 62 personas. Sumar el 30 % (43 × 1,3 = 56) deja solo 39 agentes en línea, porque el 30 % se pierde sobre el total programado.
- **¿Por qué planificar con el promedio del día deja a la cola sin control a media mañana?**
  Respuesta: Porque el promedio (unas 301 llamadas por hora, 32 agentes) queda muy por debajo del pico de las 9:00 (420 llamadas, 37,3 erlangs): con 32 agentes entran más llamadas de las que se pueden atender y la cola no se vacía.
- **¿Qué diferencia hay entre adherencia y conformidad?**
  Respuesta: La adherencia mide si el agente hizo lo que decía el horario en cada momento; la conformidad, si trabajó las horas totales que le tocaban, sin importar cuándo.
- **Ante una falla masiva, ¿qué palancas tiene la gestión intradía, de la más barata a la más cara?**
  Respuesta: Recuperar los reductores planificados (formación, reuniones), pasar agentes de otras colas del mismo cliente con la habilidad, bajar la carga con el aviso en el IVR y la devolución de la llamada, y sumar horas extra o adelantar turnos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el suavizado exponencial de Holt-Winters y por qué sirve para series con estacionalidad diaria y semanal?
   Pista: busca «Holt-Winters estacionalidad pronóstico».
2. ¿Qué es un proceso de Poisson y por qué se usa para modelar la llegada de llamadas al azar?
   Pista: busca «proceso de Poisson llegadas teoría de colas».
3. ¿Qué es la programación lineal entera y por qué armar turnos es un problema difícil de resolver de forma exacta?
   Pista: busca «problema de programación de turnos programación entera».
4. ¿Qué se mide con el error porcentual absoluto medio (MAPE) y qué limitaciones tiene cuando los volúmenes son chicos?
   Pista: busca «MAPE limitaciones valores pequeños».
5. ¿Qué regulan las leyes laborales de tu país sobre descansos mínimos entre turnos y pausas en trabajos frente a una pantalla?

### Para saber más

- [Calculadora de Erlang de Call Centre Tools (inglés)](https://www.callcentretools.com/tools/erlang-calculator/) · herramienta
- [Calculadora de Erlang C de Erlang.com (inglés)](https://www.erlang.com/calculator/erlc/) · herramienta
- [Workforce management, en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Workforce_management) · lectura
- [Atención al cliente, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Investigación de operaciones: tabla de contenido](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) · curso
