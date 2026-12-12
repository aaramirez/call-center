# Cómo funciona un call center

> Un centro de contacto por dentro, para operadores y para bancos: la llamada de punta a punta, la central y las troncales SIP, el IVR, la distribución de llamadas, la ficha del cliente, la grabación y la calidad, la gestión de la fuerza de trabajo, los marcadores, la omnicanalidad, las métricas y el contact center en la nube.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/call-center/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/temario.html.

## Parte 1 · El mapa

Qué es un centro de contacto, quién trabaja en él y qué le pasa a una llamada desde que suena hasta que se cuelga.

### 01. Qué es un call center y un contact center

Del cuarto lleno de teléfonos al centro de contacto de muchos canales: para qué existe, quién trabaja en él y qué sistemas lo sostienen.

- La analogía de la recepción de un hotel muy grande que atiende a toda hora
- Call center y contact center: de la voz a todos los canales
- Entrante y saliente: atención, soporte, ventas, cobranza y retención
- Propio o tercerizado: el centro de contacto como servicio (BPO)
- Las personas: agente, supervisor, analista de fuerza de trabajo, calidad y formación
- El mapa de sistemas: central, IVR, ACD, CTI, CRM, grabación, WFM y reportes
- Por qué sirve igual para un operador y para un banco, y qué cambia

**Laboratorios**

- Mapa de sistemas: pasa el cursor por cada pieza del centro de contacto y mira qué hace, qué dato recibe y a quién se lo entrega
- ¿Propio o tercerizado?: mueve el volumen de llamadas, el costo por agente y el costo por minuto del tercero, y mira cuál conviene

**Lo que te llevas:** Un centro de contacto es una cadena de sistemas alrededor de personas; cada sistema existe para que el agente correcto atienda con la información correcta.

### 02. La llamada de punta a punta

Las dos llamadas del curso recorren todo el camino: red, central, IVR, cola, agente, pantalla, grabación, cierre y encuesta.

- Del teléfono del cliente a la central del centro de contacto
- Bienvenida, menú e identificación
- La cola: esperar, el mensaje de espera y la posición
- El agente contesta: la ficha aparece y la grabación arranca
- Transferir, consultar a un supervisor o devolver la llamada
- Cerrar: tipificar la llamada, el trabajo posterior y la encuesta
- Lo que queda: registros de la llamada, grabación, ticket y métricas

**Laboratorios**

- Sigue la llamada: avanza paso a paso la llamada de «no tengo Internet» y mira qué sistema actúa en cada momento y cuántos segundos suma
- Línea de tiempo: compara la llamada del lunes a las nueve con la del domingo a la noche y mira dónde se fue el tiempo en cada una

**Lo que te llevas:** Una llamada es una secuencia de estados con tiempos medibles; mejorar la atención es acortar o eliminar estados.

## Parte 2 · La voz y el enrutamiento

Las piezas que reciben la llamada, entienden qué necesita el cliente y la llevan al agente adecuado con sus datos en la pantalla.

### 03. La central telefónica y las troncales SIP

Cómo entran y salen las llamadas: la central (PBX), las troncales, los números y el borde que protege al centro de contacto.

- De la operadora con cables a la central por software
- La central telefónica (PBX): extensiones, grupos y planes de marcación
- Troncales: de los circuitos E1 a las troncales SIP (SIP y RTP por dentro están en Cómo funciona un telco, cap. 22)
- Números gratuitos, números cortos y cuántas llamadas caben a la vez
- El controlador de borde de sesión (SBC): la puerta de seguridad de la voz
- Teléfonos, softphones y diademas: el puesto del agente
- Centrales de código abierto y comerciales como ejemplos del mercado (Asterisk y similares)

**Laboratorios**

- ¿Cuántas líneas?: mueve las llamadas por hora y la duración media, y mira cuántos canales de troncal hacen falta para no dar tono de ocupado
- Plan de marcación: arma las reglas de la central para el número gratuito, las extensiones y el desborde, y llama para ver a dónde va cada número

**Lo que te llevas:** La troncal es un tubo con capacidad finita: se dimensiona como cualquier cola, para la hora pico y no para el promedio.

### 04. El IVR: el menú que contesta primero

La respuesta de voz interactiva: menús por teclado y por voz, autoservicio, identificación y cómo diseñar un árbol que no desespere.

- La analogía del recepcionista que pregunta antes de pasar la llamada
- Menús por tonos (DTMF) y reconocimiento de voz
- Diseñar el árbol: pocas opciones, lo frecuente primero y siempre una salida a un agente
- Autoservicio: saldo, estado del servicio, segunda vía de factura y bloqueo de tarjeta sin agente
- Identificar al cliente: número que llama, documento, clave y biometría de voz
- El IVR que consulta sistemas: avisar de una falla masiva antes de que el cliente la cuente
- Medir el IVR: contención, abandono en el menú y salida a agente
- Bots de voz con IA, en una línea (a fondo en Chatbots empresariales)

**Laboratorios**

- Arma un IVR: construye el árbol de opciones del operador y del banco, haz la llamada simulada y mira cuántos pasos y segundos tarda cada motivo
- Aviso de falla masiva: activa una caída en una zona y mira cuántas llamadas se resuelven en el IVR y cuántas llegan a la cola

**Lo que te llevas:** El mejor IVR resuelve lo simple, identifica al cliente y pasa a una persona lo demás, sin perderse en el camino.

### 05. El ACD: colas y distribución de llamadas

El distribuidor automático elige quién atiende: colas, habilidades, prioridades, desbordes y la cola que se llena con Erlang C.

- La analogía de la fila del banco con un número y varias ventanillas
- El distribuidor automático de llamadas (ACD): qué decide y en qué orden
- Estrategias: el agente más libre, el que lleva más tiempo esperando, por turno
- Enrutamiento por habilidades: idioma, producto, nivel y cliente preferente
- Prioridades, desbordes y colas virtuales con devolución de la llamada
- Por qué la espera crece de golpe: carga, ocupación y Erlang C (la teoría de colas a fondo está en Investigación de operaciones)
- Abandono y paciencia del cliente

**Laboratorios**

- La cola que se llena: mueve las llamadas por hora, la duración y el número de agentes, y mira con Erlang C cómo la espera y el abandono saltan cuando la ocupación pasa de 85 %
- Enrutador por habilidades: asigna habilidades a los agentes y reglas a las colas, y mira quién atiende cada llamada y qué cola se queda sin gente

**Lo que te llevas:** Una cola no crece en línea recta: cerca del límite, un agente menos multiplica la espera.

### 06. CTI y la ficha del cliente: la pantalla que se llena sola

La integración entre teléfono y computadora: la ficha que aparece al contestar, el escritorio del agente y la conexión con el CRM y los sistemas del negocio.

- La integración de telefonía y computación (CTI): que el sistema sepa quién llama
- La ficha emergente: los datos del cliente antes de decir «hola»
- El escritorio del agente: teléfono por software, CRM, guiones y base de conocimiento en una pantalla
- Consultar los sistemas del negocio: el estado del equipo del cliente en el operador, los movimientos de la tarjeta en el banco
- Transferir con contexto: que el cliente no repita nada
- Tipificación y registro de la llamada en el CRM (los tickets y la mesa de ayuda están en Cómo funciona un telco, cap. 35)

**Laboratorios**

- Ficha emergente: atiende la llamada del banco con y sin CTI y compara los segundos que tarda el agente en identificar y bloquear la tarjeta
- Transferencia con contexto: pasa la llamada de soporte a un especialista con y sin los datos de la ficha, y mira qué preguntas se repiten

**Lo que te llevas:** El contexto viaja con la llamada: identificar una vez y mostrarlo a cada persona que la toque.

## Parte 3 · Personas, calidad y llamadas salientes

Cuántas personas hacen falta, cómo se escucha y se mejora lo que dicen, y cómo se llama a los clientes sin abusar.

### 07. Grabación y calidad: escuchar para mejorar

Grabar voz y pantalla, evaluar con una pauta, dar retroalimentación al agente y analizar miles de llamadas con analítica de voz.

- Grabar: voz, pantalla, consentimiento y cuánto tiempo se guarda
- La pauta de calidad: saludo, identificación, solución, cierre y errores críticos
- Monitoreo en vivo: escuchar, susurrar al agente e intervenir
- Calibración: que dos evaluadores califiquen igual la misma llamada
- Retroalimentación y formación del agente
- Analítica de voz y texto: transcribir, buscar palabras y medir emociones en todas las llamadas
- Pausar la grabación cuando se dicta una tarjeta y otros cuidados (la seguridad completa está en el cap. 13)

**Laboratorios**

- Evalúa una llamada: califica una transcripción simulada con la pauta, compara tu nota con la de otros evaluadores y mira dónde no coinciden
- Analítica de voz: busca palabras como «cancelar» o «reclamo» en un mes de llamadas simuladas y mira qué motivos crecen y en qué cola

**Lo que te llevas:** Escuchar una muestra mide al agente; escuchar todas, con analítica, mide al proceso.

### 08. Gestión de la fuerza de trabajo: cuántas personas y a qué hora

Pronosticar las llamadas, calcular los agentes con Erlang C, armar turnos y vigilar el día: el trabajo del planificador.

- La analogía del restaurante que decide cuántos meseros poner cada media hora
- Pronosticar: patrones por hora, día, mes, campañas y fallas masivas
- Del pronóstico a los agentes: Erlang C y el nivel de servicio buscado
- Reductores: descansos, formación, ausentismo y rotación
- Turnos y horarios: cubrir la curva con personas reales
- Adherencia y gestión del día: mover gente cuando la realidad no sigue al plan
- Herramientas de gestión de la fuerza de trabajo (WFM) como ejemplos del mercado

**Laboratorios**

- Del pronóstico al turno: carga la curva de llamadas de un lunes, mira cuántos agentes pide Erlang C cada media hora y arma los turnos que la cubren
- El día que no sigue al plan: provoca una falla masiva a las once y mueve agentes desde otras colas para recuperar el nivel de servicio

**Lo que te llevas:** Se planifica para cada media hora, no para el día: el promedio esconde las horas en que la cola explota.

### 09. Marcadores salientes: llamar a los clientes sin abusar

Campañas de ventas, cobranza y avisos: marcación manual, progresiva y predictiva, las listas, los horarios y las reglas que protegen al cliente.

- Para qué se llama: ventas, cobranza, retención, encuestas y avisos de servicio
- Modos de marcación: vista previa, progresiva y predictiva
- Detectar contestadoras y la llamada que nadie atiende
- Listas, intentos, horarios y la mejor hora para llamar
- Llamadas abandonadas por el marcador: por qué molestan y cuánto se permite
- Listas de no llamar, consentimiento y horarios permitidos
- Mensajes automáticos de voz y SMS como alternativa

**Laboratorios**

- Marcador predictivo: mueve la agresividad del marcador y mira cuántos contactos logra cada agente y cuántas llamadas quedan sin nadie que conteste del otro lado
- Campaña de cobranza: arma la lista, los horarios y los intentos, y mira cuántos clientes se contactan y cuántos reclamos genera

**Lo que te llevas:** Un marcador equilibra el tiempo ocioso del agente con la molestia del cliente; ese equilibrio tiene un límite que pone el regulador.

## Parte 4 · Todos los canales, los números y la nube

Chat, correo y WhatsApp junto a la voz, las métricas que gobiernan el centro, la plataforma que se alquila y las reglas que lo protegen.

### 10. Omnicanalidad: chat, correo, WhatsApp y la misma historia

Los canales escritos junto a la voz: bandeja única, concurrencia, enrutamiento universal y el cliente que cambia de canal sin empezar de nuevo.

- Multicanal y omnicanal: varias puertas frente a una sola historia
- Chat web, correo, redes sociales y WhatsApp: qué cambia en cada uno
- La bandeja única y el enrutamiento universal: un mismo ACD para todos los canales
- Concurrencia: cuántos chats atiende un agente a la vez y qué pasa con la calidad
- Pasar de canal: del bot al humano, del chat a la llamada, con el contexto
- Plantillas, tiempos de respuesta y ventanas de conversación en las apps de mensajería
- Los bots y el diseño conversacional, en una línea (a fondo en Chatbots empresariales)

**Laboratorios**

- Concurrencia: mueve cuántos chats atiende cada agente y mira el tiempo de respuesta, la satisfacción y los agentes que hacen falta
- Una historia, tres canales: sigue a la clienta del banco que empieza en WhatsApp, sigue por chat y termina llamando, y mira qué ve cada agente con y sin bandeja única

**Lo que te llevas:** El canal es la puerta, no la historia: la conversación pertenece al cliente y viaja con él.

### 11. Métricas: AHT, nivel de servicio, FCR y las demás

Los números del centro de contacto, qué mide cada uno, cómo se calculan y cómo se engaña a un indicador cuando se mira solo.

- Nivel de servicio y tiempo medio de respuesta: el 80 % en 20 segundos
- Tiempo medio de atención (AHT): conversación, espera y trabajo posterior
- Resolución al primer contacto (FCR) y llamadas repetidas
- Abandono, ocupación, utilización y adherencia
- Satisfacción, NPS y esfuerzo del cliente
- Costo por contacto y por resolución
- Tableros en tiempo real y reportes históricos
- Cuando la métrica se vuelve el objetivo: colgar rápido para bajar el AHT

**Laboratorios**

- Calculadora de métricas: con el registro de un día de llamadas simuladas, calcula el nivel de servicio, el AHT, el abandono y el FCR, y mira cómo cambian al filtrar por cola
- Tira y afloja: baja el AHT a la fuerza y mira cómo sube el FCR perdido, las llamadas repetidas y el costo real

**Lo que te llevas:** Las métricas se miran en pares que se equilibran: velocidad con resolución, eficiencia con satisfacción.

### 12. El contact center en la nube

Del equipo en la sala de servidores a la plataforma que se alquila por agente: qué cambia, qué se integra, el trabajo remoto y dónde entra la IA.

- Local, alojado o en la nube (CCaaS): quién opera qué
- Pago por agente y por minuto: el costo frente a la central propia
- Plataformas del mercado como ejemplos públicos (Genesys Cloud, Amazon Connect, Twilio Flex y similares)
- Integrar con el CRM y los sistemas del negocio por APIs
- Agentes desde casa: calidad de la voz, conexión y supervisión remota
- Migrar sin dejar de atender: números, flujos, grabaciones e historiales
- Dónde entra la IA: asistencia al agente, resúmenes y bots, en una línea (a fondo en Chatbots empresariales)

**Laboratorios**

- Central propia o nube: mueve los agentes, los años y el crecimiento, y compara el costo total de cada opción
- Agente en casa: cambia la latencia, el jitter y la pérdida de la conexión del agente y escucha cómo se degrada la llamada simulada

**Lo que te llevas:** En la nube se alquila la plataforma, no la operación: los flujos, las colas y las personas siguen siendo trabajo propio.

### 13. Seguridad, cumplimiento y continuidad

Autenticar sin dar datos al estafador, cobrar por teléfono sin exponer la tarjeta, cumplir las reglas de grabación y seguir atendiendo cuando algo se cae.

- Ingeniería social: el estafador que llama haciéndose pasar por el cliente o por el banco
- Autenticación por teléfono: preguntas, claves de un solo uso y voz, y sus límites ante las voces clonadas
- Pagos por teléfono y PCI DSS: pausar la grabación o capturar la tarjeta por tonos
- Datos personales en grabaciones y pantallas (a fondo en Protección de datos)
- Fraude telefónico contra el propio centro: llamadas a destinos caros y abuso de troncales
- Continuidad: sitios alternos, desborde a otro centro y el mensaje cuando todo falla
- Repaso: las dos llamadas del curso, de punta a punta, con cada pieza y cada métrica

**Laboratorios**

- ¿Es el cliente?: decide qué preguntas hacer en llamadas simuladas, algunas de estafadores, y mira cuántos fraudes pasan y cuántos clientes reales se frustran
- Se cae un sitio: apaga el centro principal en la hora pico y mira cuántas llamadas se pierden con y sin desborde a un sitio alterno

**Lo que te llevas:** Cada atajo para atender más rápido es una puerta para el estafador; la seguridad del centro de contacto se diseña en el flujo, no se agrega después.

---

# Qué es un call center y un contact center

*Detrás de «su llamada es muy importante para nosotros» hay personas, colas y una cadena de sistemas que decide quién te atiende y qué ve en su pantalla. Este capítulo dibuja el mapa completo y presenta a Contacto Uno, el centro de contacto que recorre todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html.

Es lunes, son las nueve de la mañana y en el piso de **Contacto Uno** suenan las llamadas sin parar. En una pared, una pantalla grande muestra dos filas de números. La primera dice «Fibra Ejemplo: 38 llamadas en curso, 6 esperando, la más antigua hace 12 segundos». La segunda dice «Banco Ejemplo: 9 en curso, ninguna esperando». Mónica, la supervisora de la cola de Fibra Ejemplo, mira la primera fila con atención: hace veinte minutos una cuadrilla de una obra municipal cortó un cable en el barrio Las Acacias y los teléfonos empezaron a sonar más que de costumbre.

Contacto Uno es un **centro de contacto** (*contact center*) inventado para este curso: una empresa de la región, con unos 180 puestos de trabajo, que atiende por teléfono y por escrito a los clientes de otras dos empresas. Una es **Fibra Ejemplo**, el operador de fibra hasta el hogar (**FTTH**, *Fiber To The Home*) que aparece en todos los cursos de telecomunicaciones de esta biblioteca. La otra es **Banco Ejemplo**, un banco mediano de la región. Cada una tiene su línea gratuita y su equipo de agentes, y comparten edificio, sistemas y técnicos.

Este capítulo dibuja el mapa de ese lugar: qué es un centro de contacto, para qué existe, qué tipos de trabajo hace, por qué una empresa lo tiene propio o lo contrata afuera, quién trabaja en él y qué sistemas lo sostienen. Al final conocerás a las dos personas cuyas llamadas seguiremos durante todo el curso.

## La analogía de la recepción de un hotel muy grande que atiende a toda hora

> **Imagínalo así.** Piensa en la recepción de un hotel enorme que nunca cierra. Los huéspedes llegan por varias puertas: la principal, la del estacionamiento, el teléfono de la habitación. En el mostrador, un conserje pregunta «¿en qué lo puedo ayudar?» y, según la respuesta, resuelve él mismo (la clave del Wi-Fi), lo manda a una fila (check-in) o llama a un especialista (el gerente, mantenimiento). Detrás del mostrador hay un tablero con las llaves, un sistema con la reserva de cada huésped y un jefe de turno que mira cuánta gente espera y decide si abre otra ventanilla. Por la mañana, alguien calculó cuántos recepcionistas poner en cada turno, porque sabe que a las doce salen todos y a las tres llegan los nuevos.

Un centro de contacto es esa recepción, pero para miles de clientes que no están en el edificio. Las puertas son el teléfono, el chat, el correo y las aplicaciones de mensajería. El conserje que pregunta primero es un menú automático. Las filas son colas de llamadas. El tablero de llaves es la ficha del cliente en la pantalla del agente. El jefe de turno es la supervisora que mira la pantalla de la pared. Y el que calculó los turnos es un analista con una fórmula que veremos más adelante.

La analogía también muestra lo que no se ve. El huésped solo ve al recepcionista, pero el recepcionista depende de que el sistema de reservas funcione, de que alguien haya puesto la cantidad justa de gente en el turno y de que los teléfonos internos conecten. En un centro de contacto pasa lo mismo: el cliente oye a una persona, y detrás de esa voz trabaja una cadena de sistemas.

*Diagrama: **El mapa de Contacto Uno.** Cuatro franjas, de izquierda a derecha. Primero, los clientes con su teléfono o su chat. Luego, la red pública de los operadores, por donde llegan las llamadas a los números gratuitos. En el centro, Contacto Uno: la puerta de seguridad de la voz (**SBC**, *Session Border Controller*, controlador de borde de sesión), la central telefónica, el menú automático (**IVR**, *Interactive Voice Response*, respuesta de voz interactiva), el distribuidor de llamadas (**ACD**, *Automatic Call Distribution*, distribución automática de llamadas) y los agentes, con la grabación, la planificación de turnos (**WFM**, *Workforce Management*, gestión de la fuerza de trabajo) y los reportes alrededor. A la derecha, los sistemas de cada empresa cliente: la ficha y el estado del servicio de Fibra Ejemplo (con el de la **ONT**, *Optical Network Terminal*, terminal óptico de red, el equipo de fibra que está dentro de la casa), y la ficha y las tarjetas de Banco Ejemplo, a los que se llega por la integración de telefonía y computadora (**CTI**, *Computer Telephony Integration*). Cada capítulo del curso enciende una de estas cajas.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-1))

## Call center y contact center: de la voz a todos los canales

Las dos expresiones se usan casi como sinónimos, pero cuentan una historia.

Un **call center** (centro de llamadas) es un lugar organizado para atender o hacer llamadas telefónicas en volumen. Nació en los años sesenta y setenta, cuando las aerolíneas, los bancos y las compañías telefónicas descubrieron que era más barato concentrar a muchas personas con teléfono en una sala que tener a cada empleado contestando desde su escritorio. Al principio era literalmente un cuarto lleno de teléfonos con una persona que repartía las llamadas a mano. Con los años llegaron los menús automáticos, el reparto automático de llamadas y las pantallas con los datos del cliente.

Un **contact center** (centro de contacto) es el mismo lugar cuando ya no atiende solo la voz. Hoy un cliente puede escribir por el **chat** de la página web, por **WhatsApp**, por correo o por las redes sociales, y espera que le contesten con la misma calidad que por teléfono. Cada una de esas puertas se llama **canal** (*channel*). El centro de contacto los recibe todos, los reparte entre las mismas personas y guarda la historia en un mismo lugar.

|  | Call center | Contact center |
|---|---|---|
| Canales | Voz | Voz, chat, correo, mensajería, redes sociales, video |
| Cómo llega el trabajo | Llamadas que suenan | Llamadas y conversaciones escritas que esperan en una bandeja |
| Cuántas a la vez | Una llamada por agente | Una llamada, o varios chats por agente |
| Historia del cliente | La llamada y sus notas | Todas las conversaciones, en todos los canales |

La diferencia no es solo de nombre. Un chat no suena: espera. Un agente puede atender dos o tres chats a la vez pero solo una llamada. Un correo puede contestarse en una hora sin que nadie se enoje, y una llamada no puede esperar cinco minutos. Por eso un contact center necesita reglas distintas para cada canal y, a la vez, una sola historia del cliente. Cuando todos los canales comparten esa historia y el cliente puede pasar de uno a otro sin empezar de nuevo, se habla de **omnicanalidad** (*omnichannel*); el capítulo [Omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html) la trata a fondo.

En este curso se usa «centro de contacto» para el lugar y «call center» cuando la conversación es por teléfono. La voz sigue siendo el centro del curso, por dos razones: es el canal más caro (una persona dedicada a una sola conversación) y es al que el cliente recurre cuando el problema es urgente o cuando los otros canales fallaron. Nadie escribe un correo para bloquear una tarjeta robada a las once de la noche.

*Diagrama: **Del cuarto de teléfonos al centro de contacto.** Una línea de tiempo con cuatro etapas. En la primera, una operadora reparte llamadas a mano entre escritorios con teléfono. En la segunda llegan la central, el menú automático y el reparto automático: el call center clásico. En la tercera, la pantalla del agente se llena sola con la ficha del cliente y aparecen el correo y el chat. En la cuarta, todos los canales entran a una misma bandeja y la plataforma se alquila en la nube. Debajo de cada etapa, el canal que se suma.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-2))

## Entrante y saliente: atención, soporte, ventas, cobranza y retención

La primera pregunta para entender un centro de contacto es quién llama a quién.

En el **servicio entrante** (*inbound*), el cliente llama o escribe. Es lo que hace Contacto Uno casi todo el día: alguien se quedó sin Internet, quiere saber cuánto debe, perdió una tarjeta o no entiende un cobro. El centro de contacto no decide cuándo llega el trabajo; solo puede prepararse para que haya gente cuando llegue. Por eso los números del servicio entrante giran alrededor de la espera: cuánto tardamos en contestar y cuántos clientes se cansan y cuelgan.

En el **servicio saliente** (*outbound*), el centro de contacto llama al cliente. Aquí el trabajo sí se puede programar: se arma una lista, se elige la hora y un sistema marca los números. El problema se invierte: ya no es la espera del cliente, sino el tiempo del agente que espera a que alguien conteste y la molestia del cliente que recibe una llamada que no pidió. El capítulo [Marcadores salientes](https://aaramirez.github.io/call-center/09-marcadores-salientes.html) cuenta cómo se equilibra eso y qué límites ponen los reguladores.

Dentro de cada sentido hay tipos de trabajo distintos, con objetivos distintos:

- **Atención al cliente** (*customer service*): consultas de facturas, planes, horarios, cambios de datos. Entrante. Se mide por la rapidez y por resolver a la primera.
- **Soporte técnico** (*technical support*): «no tengo Internet», «la tarjeta no pasa en el cajero». Entrante. Necesita consultar sistemas técnicos y a veces escalar a otra área.
- **Ventas** (*sales*): puede ser entrante (el cliente llama para contratar) o saliente (se le ofrece un plan mejor). Se mide por contratos cerrados.
- **Cobranza** (*collections*): saliente casi siempre. Recordar una deuda, acordar un pago. Tiene reglas estrictas de horario y de trato.
- **Retención** (*retention*): entrante cuando el cliente pide la baja y lo pasan a un equipo especial que intenta convencerlo; saliente cuando el sistema detecta que un cliente probablemente se va a ir y se le llama antes.
- **Avisos y encuestas**: salientes y muchas veces automáticos. «Su técnico llega mañana entre las 8 y las 12», «califique la atención que recibió».

*Diagrama: **Quién llama a quién.** A la izquierda, el servicio entrante: las flechas van del cliente al centro de contacto, y la pregunta clave es cuánto espera el cliente. A la derecha, el servicio saliente: las flechas van del centro al cliente, y la pregunta clave es cuánto espera el agente y cuánto molesta la llamada. En cada lado, cinco tipos de trabajo con una frase de ejemplo, entre ellas las dos llamadas del curso. Ventas y retención aparecen en los dos lados.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-3))

Contacto Uno hace los dos. Para Fibra Ejemplo atiende soporte y atención las 24 horas y, de lunes a sábado, hace llamadas salientes de cobranza temprana y de confirmación de visitas técnicas. Para Banco Ejemplo atiende tarjetas y cuentas todos los días a toda hora, y hace campañas salientes de venta de seguros y de aviso de movimientos sospechosos.

## Propio o tercerizado: el centro de contacto como servicio (BPO)

Una empresa puede tener su propio centro de contacto, con empleados propios, en un edificio propio y con sistemas propios. O puede contratar a otra empresa que lo haga por ella. A esto último se le llama **tercerización** (*outsourcing*) y, cuando lo que se contrata es un proceso de negocio completo, **BPO** (*Business Process Outsourcing*, tercerización de procesos de negocio). Contacto Uno es un BPO: Fibra Ejemplo y Banco Ejemplo le pagan para que atienda a sus clientes en su nombre.

Para el cliente que llama no debería notarse. Héctor marca el número de Fibra Ejemplo y lo atienden diciendo «Fibra Ejemplo, buenos días, habla Lucía». No sabe ni le importa que Lucía trabaje en otra empresa.

¿Por qué una empresa tercerizaría algo tan importante como hablar con sus clientes? Las razones típicas son estas:

- **Especialización.** Un BPO vive de esto: sabe reclutar, formar, planificar turnos y medir. Una empresa de telecomunicaciones o un banco tienen otro negocio principal.
- **Escala.** Un BPO que atiende a varias empresas reparte el costo de la plataforma, el edificio, los técnicos y los analistas entre todas.
- **Flexibilidad.** Si mañana hay una campaña o una falla masiva, el BPO puede mover agentes entre clientes o contratar temporales más rápido.
- **Costo variable.** Se paga por lo que se usa, y no hay que sostener una estructura fija en los meses tranquilos.

Y las razones para tenerlo propio:

- **Control** de la calidad, del trato y de la marca, sin intermediarios.
- **Conocimiento del negocio**: un agente propio conoce mejor los productos, los sistemas y la cultura de la empresa.
- **Datos sensibles**: un banco puede preferir que los datos de sus clientes no salgan de su edificio, aunque la ley permite tercerizar con contratos y controles.
- **Volumen grande y estable**: si hay trabajo suficiente todo el año, la estructura propia puede salir más barata.

Muchas empresas hacen las dos cosas: un centro propio para lo complejo o lo sensible y un BPO para el volumen, los picos o los horarios de noche.

### Cómo se cobra un BPO

Los contratos usan alguno de estos modelos, o una mezcla:

- **Por hora de agente** (*per agent hour*): se paga cada hora en que un agente está conectado para ese cliente. Al BPO le conviene tener gente de más; al cliente, de menos.
- **Por minuto atendido** (*per handled minute*): se paga cada minuto de conversación y de trabajo posterior. El riesgo de los minutos muertos queda del lado del BPO.
- **Por contacto o por transacción**: un precio por llamada atendida o por caso cerrado.
- **Por resultado**: un porcentaje de las ventas o de lo cobrado. Típico en ventas y cobranza.

Casi siempre el contrato agrega un **acuerdo de nivel de servicio** (*Service Level Agreement*, SLA), con metas como «contestar el 80 % de las llamadas en menos de 20 segundos», y multas o premios según se cumplan. Ese «80 en 20» aparecerá en casi todos los capítulos.

> **Laboratorio interactivo: ¿Propio o tercerizado?**
>
> Mueve las llamadas que recibe la empresa cada mes, lo que le cuesta un agente propio y lo que cobra el tercero por minuto atendido. Mira cuántos agentes necesitaría un centro propio (con margen para la hora pico y para cubrir todos los turnos), cuánto costaría cada opción y en qué volumen se cruzan las dos líneas. Las cifras son de ejemplo y no corresponden a ningún contrato real.
>
> Supuestos de ejemplo: cada llamada ocupa 320 segundos del agente (conversación, espera y trabajo posterior); un agente propio atiende 120 horas al mes de las 160 que se le pagan; como el centro se dimensiona para la hora pico y debe cubrir todos los turnos, el número de agentes se calcula con la carga media más un 30 % de margen; hay un supervisor cada 15 agentes, que cuesta 1,5 veces un agente; la plataforma, el edificio y la tecnología propios cuestan $15.000 fijos más $150 por puesto. El tercero cobra los mismos 320 segundos por llamada.
>
> Se usa en la página: https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-lab-2

## Las personas: agente, supervisor, analista de fuerza de trabajo, calidad y formación

Un centro de contacto es, ante todo, un lugar de personas. La tecnología existe para que trabajen mejor. En Contacto Uno, alrededor de cada cola hay un equipo con papeles bien definidos.

**El agente** (*agent*) es quien conversa con el cliente. En el oficio también se le dice asesor, ejecutivo o representante. Atiende llamadas o conversaciones escritas, consulta los sistemas, resuelve o escala y registra lo que pasó. **Lucía** es agente de la cola de Fibra Ejemplo: atiende fallas, facturas y cambios de plan, y conoce bien la pantalla donde aparece el estado del equipo de cada casa. **Gabriel** es agente de la cola de Banco Ejemplo y trabaja en el turno de noche: bloqueos de tarjetas, consultas de movimientos y reclamos.

**El supervisor** (*supervisor* o *team leader*) tiene a cargo un grupo de agentes, normalmente entre doce y veinte. Escucha llamadas, ayuda en los casos difíciles, autoriza excepciones y vigila en tiempo real que la cola no se desborde. **Mónica** supervisa la cola de Fibra Ejemplo en el turno de la mañana: es la que mira la pantalla de la pared y decide, por ejemplo, pedir que dos agentes de otra cola pasen a la suya.

**El analista de fuerza de trabajo** (*workforce management analyst*, WFM) responde la pregunta más cara del centro: cuántas personas tienen que estar conectadas cada media hora. Pronostica cuántas llamadas van a llegar, calcula cuántos agentes hacen falta, arma los turnos y, durante el día, ajusta cuando la realidad no sigue el plan. **Sergio** hace ese trabajo para las dos colas. El capítulo [Gestión de la fuerza de trabajo](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html) es el suyo.

**El analista de calidad** (*quality analyst*) escucha una muestra de las llamadas grabadas, las califica con una pauta y le devuelve a cada agente qué hizo bien y qué puede mejorar. **Paula** es la analista de calidad de Contacto Uno. El capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) muestra su trabajo.

**El formador** (*trainer*) prepara a los agentes nuevos y actualiza a los demás cuando cambia un producto, un proceso o un sistema. En un centro con mucha rotación, la formación nunca para.

Alrededor de ellos hay otros papeles: el **gerente de cuenta** (*account manager*), que es el puente con cada empresa cliente y responde por el SLA; el equipo de **reportes**, que arma los tableros; y el equipo de **tecnología**, que mantiene la central, las troncales, la grabación y las integraciones. **Julián** es el jefe de tecnología de Contacto Uno: cuando la voz se corta o la pantalla del agente no carga, lo llaman a él.

*Diagrama: **Quién es quién en Contacto Uno.** Arriba, el gerente de cuenta de cada empresa cliente. Debajo, dos colas, una por empresa, cada una con su supervisor y sus agentes: Mónica con Lucía y el resto del equipo de Fibra Ejemplo, y el supervisor de noche con Gabriel en la cola de Banco Ejemplo. A los costados, los equipos que sirven a las dos colas: fuerza de trabajo (Sergio), calidad (Paula), formación y tecnología (Julián). Las flechas dicen qué entrega cada equipo a las colas: turnos, notas de calidad, agentes formados y sistemas funcionando.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-4))

Una idea que conviene llevarse desde ya: el agente es la parte más costosa del centro. En la mayoría de los centros de contacto, los sueldos y cargas de los agentes son la mayor parte del costo total, muy por encima de la tecnología. Por eso casi todos los sistemas del curso tienen un fin parecido: que cada minuto del agente sirva para resolver algo, y que no se pierda buscando datos, esperando llamadas o repitiendo preguntas.

## El mapa de sistemas: central, IVR, ACD, CTI, CRM, grabación, WFM y reportes

Ahora las piezas. Cada una tiene su capítulo; aquí basta con saber qué hace y con quién habla. El orden sigue el camino de una llamada entrante.

**Las troncales** (*trunks*) son las líneas por las que entran y salen las llamadas desde la red pública. Antes eran circuitos físicos; hoy casi siempre son **troncales SIP** (*SIP trunks*, por el protocolo **SIP**, *Session Initiation Protocol*, protocolo de inicio de sesión), llamadas que viajan como datos por una conexión a Internet o por un enlace privado con el operador.

**El SBC** es la puerta de seguridad de la voz: está en el borde, entre la red del operador y la red del centro de contacto, y deja pasar solo las llamadas legítimas.

**La central telefónica** o **PBX** (*Private Branch Exchange*, central privada) recibe cada llamada y decide a dónde va según el número marcado. Tiene las extensiones de los agentes y las reglas de marcación. El capítulo [Central y troncales SIP](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) abre estas tres piezas.

**El IVR** es el menú que contesta primero: «para soporte técnico, marque 1». Identifica al cliente, resuelve lo simple y averigua qué necesita lo demás. Capítulo [IVR](https://aaramirez.github.io/call-center/04-ivr.html).

**El ACD** pone las llamadas en colas y elige qué agente atiende cada una, según quién está libre, quién sabe de qué y quién lleva más tiempo esperando. Capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html).

**La CTI** conecta el teléfono con la computadora del agente: cuando suena la llamada, le dice al sistema quién llama, y el sistema abre la ficha del cliente en la pantalla. **El CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) es donde vive esa ficha: datos, productos, historial de contactos y casos abiertos. En un BPO, el CRM suele ser de la empresa cliente, y Contacto Uno se conecta a él. Capítulo [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html).

**La grabación** (*call recording*) guarda la voz y a veces la pantalla de cada llamada, para la calidad, los reclamos y las obligaciones legales. Capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html).

**El WFM** es el sistema del analista: guarda el historial de llamadas, pronostica, calcula agentes, arma turnos y mide si cada agente está conectado cuando debe. Capítulo [Gestión de la fuerza de trabajo](https://aaramirez.github.io/call-center/08-gestion-de-la-fuerza-de-trabajo.html).

**El marcador** (*dialer*) hace las llamadas salientes de las campañas. Capítulo [Marcadores salientes](https://aaramirez.github.io/call-center/09-marcadores-salientes.html).

**Los reportes y tableros** (*reporting* y *dashboards*) juntan los datos de todas las piezas: cuántas llamadas, cuánto esperaron, cuánto duraron, cuántas se resolvieron. La pantalla de la pared de Mónica es un tablero en tiempo real. Capítulo [Métricas](https://aaramirez.github.io/call-center/11-metricas.html).

Todas esas piezas pueden estar en una sala de servidores del propio centro o alquilarse como una plataforma en la nube. Los productos del mercado las agrupan de formas distintas: hay centrales de código abierto como Asterisk o FreeSWITCH a las que se les suman piezas, y plataformas que traen casi todo junto, como Genesys Cloud, Amazon Connect, Twilio Flex o NICE CXone. Aparecen en el curso solo como ejemplos públicos del mercado. El capítulo [El contact center en la nube](https://aaramirez.github.io/call-center/12-contact-center-en-la-nube.html) compara las opciones.

Pasa el cursor por cada pieza (o tócala en el celular) y fíjate en las flechas: cada sistema recibe un dato de otro y le entrega algo a un tercero.

> **Laboratorio interactivo: Mapa de sistemas**
>
> Elige una pieza del centro de contacto, con el cursor, con un toque o con los botones. Mira qué hace, qué dato recibe, a quién se lo entrega y qué hace en la llamada de Héctor. Las líneas que se encienden son sus conexiones.
>
> Las conexiones están simplificadas: en un centro real hay más integraciones, pero el camino principal es este.
>
> Se usa en la página: https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-lab-1

### Práctica (en el navegador): Las puertas de tu operador y de tu banco

Vas a hacer el inventario de los canales de atención que publican dos empresas reales: tu operador de telecomunicaciones (o cualquier operador de tu país) y tu banco (o cualquier banco). Solo necesitas el navegador y sus páginas públicas de contacto. No llames ni escribas a nadie: solo mira.

1. Busca en el sitio de cada empresa la página «Contacto», «Atención al cliente» o «Ayuda».
2. Anota en una tabla cada canal que ofrece: teléfono (fíjate si es un número gratuito, un número corto o uno común), WhatsApp, chat web, correo, redes sociales, aplicación, oficinas.
3. Para cada canal, anota el horario y para qué temas dice que sirve. Fíjate si alguno es solo para emergencias, como el bloqueo de tarjetas.
4. Busca si hay líneas distintas para ventas, soporte, cobranza o clientes empresa.

**Qué observar:** casi seguro el banco tiene una línea que atiende a toda hora para bloqueos y fraudes, y el operador una línea de soporte técnico separada de la de ventas. Cada línea distinta suele ser una cola distinta en el ACD, a veces con agentes distintos o en otro centro de contacto. Si una empresa ofrece cinco canales pero solo el teléfono atiende de noche, ya sabes por dónde entra lo urgente. Lo que encuentres depende del país y de la empresa.

## Por qué sirve igual para un operador y para un banco, y qué cambia

Las piezas son las mismas. Un banco y un operador usan la misma central, el mismo tipo de IVR, el mismo ACD, la misma grabación y el mismo cálculo de agentes. Lo que cambia es lo que viaja por esas piezas.

**En el operador**, la llamada típica es técnica y llega en oleadas. Cuando se corta un cable, cientos de clientes de una misma zona llaman en pocos minutos. Lo que más ayuda es que el centro de contacto sepa de la falla antes de que el cliente la cuente, y que el agente vea en su pantalla el estado del equipo de la casa: si la red ve la ONT, si tiene luz, cuándo se cayó. Las preguntas de identidad son simples, porque el riesgo de que alguien se haga pasar por el cliente para saber si tiene Internet es bajo.

**En el banco**, la llamada típica toca dinero y la identidad lo es todo. Antes de bloquear una tarjeta o dar un saldo, el banco tiene que estar seguro de que habla con su cliente: número registrado, documento, clave, a veces la voz. Las grabaciones contienen datos financieros y hay reglas estrictas sobre cómo se guardan, y si se cobra por teléfono, la norma de la industria de tarjetas, **PCI DSS** (*Payment Card Industry Data Security Standard*, estándar de seguridad de datos de la industria de tarjetas de pago), obliga a proteger el número de la tarjeta. El banco atiende de noche no por comodidad, sino porque un robo no espera al lunes.

*Diagrama: **Mismas piezas, otra carga.** Una tabla con dos columnas, Fibra Ejemplo y Banco Ejemplo, y una fila por tema: horario, de dónde vienen los picos, cuánto pesa la identificación, qué sistema del negocio consulta el agente, qué datos sensibles hay en la grabación y qué norma pesa más. En el medio, la columna de las piezas compartidas: central, IVR, ACD, CTI, grabación y WFM son las mismas para las dos colas.* ([ver el diagrama](https://aaramirez.github.io/call-center/01-que-es-un-contact-center.html#01-diagrama-5))

Para ver esas diferencias en acción, el curso sigue dos llamadas.

**La llamada del operador.** Héctor Salinas vive en la casa 118 de Las Acacias, en la manzana 8, y es cliente de Fibra Ejemplo. El lunes a las 8:40 una cuadrilla de una obra municipal corta un cable de distribución y deja sin servicio a las manzanas 7 y 8. A las 9:00, Héctor llama al **0800-555-0100**. El menú automático lo reconoce por su número, consulta el estado del servicio y le avisa que hay una falla en su zona. Él igual pide hablar con alguien, y lo atiende Lucía, con su ficha en pantalla y el estado de su ONT.

**La llamada del banco.** Patricia Rojas es clienta de Banco Ejemplo. Un domingo a las 22:40, al salir de un restaurante, le roban la cartera. Llama al **0800-555-0200** para bloquear su tarjeta de crédito terminada en **4417**. El menú la identifica por su número y su documento y le ofrece el bloqueo automático, pero ella prefiere hablar con una persona: la atiende Gabriel.

Las dos llamadas pasan por las mismas piezas. Una entra un lunes por la mañana, a la hora de más trabajo de la semana, en medio de una falla: a esa hora, la cola de Fibra Ejemplo recibe unas 420 llamadas por hora y Sergio programó 43 agentes conectados para contestar el 80 % en 20 segundos. La otra entra un domingo por la noche, cuando la cola del banco recibe unas 60 llamadas por hora y bastan 7 agentes. El capítulo siguiente sigue las dos de punta a punta, y el capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html) explica de dónde salen esos 43 y esos 7.

> **Un caso real.** Un operador FTTH de la región tercerizó su soporte técnico en un BPO y, durante el primer año, midió el contrato solo por el nivel de servicio: contestar el 80 % de las llamadas en 20 segundos. El BPO cumplía todos los meses, pero las llamadas repetidas crecían, porque los agentes no tenían acceso al estado de los equipos de los clientes y terminaban agendando visitas que no hacían falta. La solución no fue cambiar de BPO, sino darle a su escritorio una consulta de solo lectura al sistema de red y agregar al contrato una meta de resolución en el primer contacto. La lección: el BPO hace lo que el contrato mide y lo que sus sistemas le dejan ver.

> **En la práctica.** Si trabajas en un operador o en un banco, probablemente nunca entres al piso del centro de contacto, pero tus decisiones llegan hasta él. Un cambio de precio, una campaña de marketing, una migración de sistemas o un mantenimiento de red se convierten en llamadas. La pregunta útil antes de cada uno es: ¿quién avisa al centro de contacto, con cuánta anticipación y con qué guion? Un aviso a tiempo a Sergio y a Mónica vale más que diez agentes extra improvisados.

La idea con la que cierra este capítulo es la que ordena todo el curso: **un centro de contacto es una cadena de sistemas alrededor de personas; cada sistema existe para que el agente correcto atienda con la información correcta.**

### Pruébate

- **¿Qué diferencia a un call center de un contact center?**
  Respuesta: El call center atiende y hace llamadas de voz; el contact center suma los canales escritos (chat, correo, mensajería, redes sociales) y guarda la historia del cliente de todos los canales en un mismo lugar.
- **¿Qué cambia entre el servicio entrante y el saliente en lo que se mide?**
  Respuesta: En el entrante el cliente decide cuándo llega el trabajo y se mide la espera del cliente; en el saliente el centro decide cuándo llama y se mide la espera del agente y la molestia del cliente.
- **¿Qué es un BPO y por qué una empresa lo contrataría?**
  Respuesta: Una empresa que hace un proceso de negocio completo por otra, como atender a sus clientes. Se contrata por especialización, escala, flexibilidad ante picos y costo variable.
- **Nombra tres modelos de cobro de un BPO.**
  Respuesta: Por hora de agente conectado, por minuto atendido, por contacto o transacción y por resultado.
- **¿Qué hace el ACD y en qué se diferencia del IVR?**
  Respuesta: El IVR contesta primero, identifica y pregunta qué necesita el cliente; el ACD pone la llamada en una cola y elige qué agente la atiende.
- **¿Por qué la identificación pesa más en el banco que en el operador?**
  Respuesta: Porque en el banco la llamada toca dinero y datos financieros: un estafador que se haga pasar por el cliente puede causar un daño grande, y las normas exigen comprobar la identidad antes de actuar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué problema técnico resolvió SABRE en los años sesenta para las reservas de las aerolíneas?
   Pista: busca «SABRE airline reservation system history».
2. ¿Qué países de la región se han vuelto exportadores de servicios de centro de contacto y qué los hace atractivos para empresas de otros países?
   Pista: busca «nearshore contact center América Latina».
3. ¿Qué es la rotación de personal (*attrition*) en un centro de contacto y cuánto suele ser en el sector?
   Pista: busca «contact center agent attrition rate benchmark».
4. ¿Qué normas de calidad específicas para centros de contacto existen, como COPC o la ISO 18295?
   Pista: busca «ISO 18295 customer contact centres».
5. ¿Qué obliga la ley de protección al consumidor de tu país sobre los canales y horarios de atención de bancos y operadores?
   Pista: busca el reglamento de atención al usuario del regulador de telecomunicaciones o de bancos de tu país.

### Para saber más

- [Atención al cliente: canales, tickets y mesa de ayuda, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Centro de llamadas (Wikipedia)](https://es.wikipedia.org/wiki/Centro_de_llamadas) · lectura
- [Qué es Amazon Connect, un ejemplo de plataforma de centro de contacto en la nube (inglés)](https://docs.aws.amazon.com/connect/latest/adminguide/what-is-amazon-connect.html) · referencia
- [Documentación de Asterisk, una central de código abierto (inglés)](https://docs.asterisk.org/) · referencia
- [Cómo funciona un banco: temario](https://aaramirez.github.io/banca/temario.html) · lectura

---

# La llamada de punta a punta

*Héctor llama porque se quedó sin Internet y Patricia porque le robaron la tarjeta. Este capítulo sigue las dos llamadas segundo a segundo: por qué red llegan, quién contesta, cuánto esperan, qué ve el agente, cómo se cierran y qué queda guardado cuando cuelgan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html.

Lunes, 9:00 de la mañana. Héctor Salinas lleva veinte minutos sin Internet en la casa 118 de Las Acacias. Ya reinició el router dos veces y la luz roja sigue ahí. Toma el celular y marca el número que viene en su factura: **0800-555-0100**. Desde que aprieta el botón verde hasta que cuelga pasan unos seis minutos. Él escucha un menú, una música, una voz que se llama Lucía y una encuesta. Lo que no ve es que en esos seis minutos su llamada cruzó dos redes, pasó por una puerta de seguridad, fue clasificada por una central, consultada contra dos sistemas de Fibra Ejemplo, puesta en una fila, entregada a una persona elegida entre cuarenta y tres, grabada, anotada y convertida en una docena de números.

Domingo, 22:40. Patricia Rojas sale de un restaurante y se da cuenta de que no tiene la cartera. Adentro estaba su tarjeta de crédito terminada en **4417**. Marca el **0800-555-0200** de Banco Ejemplo. Su llamada recorre las mismas piezas, pero con otra urgencia, otro horario y otras preguntas.

Este capítulo sigue esas dos llamadas paso a paso. Cada paso tiene un sistema responsable y un tiempo medible, y esa es la idea que importa: una llamada es una secuencia de estados, y casi todo lo que se hace para mejorar un centro de contacto consiste en acortar o eliminar alguno de ellos.

*Diagrama: **La llamada de Héctor, de punta a punta.** Siete participantes de izquierda a derecha: Héctor con su celular, la red pública, la central de Contacto Uno (con su **SBC**, *Session Border Controller*, controlador de borde de sesión), el **IVR** (*Interactive Voice Response*, respuesta de voz interactiva), el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas), Lucía con su escritorio y los sistemas de Fibra Ejemplo. El tiempo corre hacia abajo. Las flechas numeradas siguen la llamada: ① Héctor marca y la red entrega la llamada; ② la central la manda al IVR de Fibra Ejemplo; ③ y ④ el IVR busca su número y el estado de su zona; ⑤ le avisa de la falla y Héctor pide un agente; ⑥ la llamada espera en la cola; ⑦ el ACD se la da a Lucía y la ficha aparece, con el estado de la **ONT** (*Optical Network Terminal*, terminal óptico de red, el equipo de fibra que está dentro de la casa); ⑧ conversan; ⑨ Héctor cuelga y responde la encuesta; ⑩ Lucía tipifica y la llamada queda registrada. A la derecha, las fases con sus segundos.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-1))

## Del teléfono del cliente a la central del centro de contacto

Cuando Héctor marca el 0800-555-0100, su celular no sabe dónde está Contacto Uno. Ni siquiera sabe que existe. Lo único que sabe es que marcó un número que empieza con 0800, y eso para la red de su operador quiere decir: «este es un **número gratuito** (*toll-free number*), lo paga quien recibe la llamada, y hay que averiguar a dónde se entrega».

> **Imagínalo así.** Un número gratuito funciona como un apartado postal. Tú escribes «Apartado 100» en el sobre sin saber en qué edificio está la oficina que lo recibe, y el correo tiene un registro que dice a qué dirección real llevarlo. Si mañana la empresa se muda, cambia el registro, no el apartado. Por eso Fibra Ejemplo puede cambiar de centro de contacto sin cambiar el número que aparece en sus facturas.

El operador de Héctor consulta una base de datos de números de servicio, que dice qué operador tiene a cargo ese 0800 y a qué número real se traduce. Con esa respuesta, la llamada viaja por la red pública hasta el operador que tiene contratado Fibra Ejemplo para su línea gratuita, y ese operador la entrega a Contacto Uno por una **troncal** (*trunk*), la conexión por la que entran y salen las llamadas del centro. Hoy casi todas son **troncales SIP** (*SIP trunks*): la llamada viaja como datos por una conexión **IP** (*Internet Protocol*, protocolo de Internet: el sistema de direcciones y paquetes con que viajan los datos), con el protocolo **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión, descrito en la **RFC** 3261, *Request for Comments*, petición de comentarios: así llama a sus normas el organismo que estandariza Internet) para armarla y cerrarla y **RTP** (*Real-time Transport Protocol*, protocolo de transporte en tiempo real, [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550)) para llevar la voz. Cómo funcionan por dentro está en el capítulo [Voz sobre IP de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html).

Con la llamada viajan dos números que el centro de contacto usará durante todo el camino:

- El **número que llama**, que en el oficio se conoce como **ANI** (*Automatic Number Identification*, identificación automática del número) o *caller ID*. Es el celular de Héctor. Servirá para reconocerlo.
- El **número marcado**, conocido como **DNIS** (*Dialed Number Identification Service*, servicio de identificación del número marcado). Es el 0800-555-0100. Servirá para saber que la llamada es para Fibra Ejemplo y no para Banco Ejemplo, aunque las dos lleguen por las mismas troncales.

En el borde de Contacto Uno, la llamada pasa por el **SBC**, que comprueba que viene de un operador conocido y la deja entrar. Luego llega a la **central** (*PBX*), que mira el número marcado, consulta su **plan de marcación** (*dial plan*) y decide: el 0800-555-0100 va al IVR de Fibra Ejemplo. Todo esto tarda unos cuatro segundos, la mayor parte en la red pública. El capítulo [Central y troncales SIP](https://aaramirez.github.io/call-center/03-central-y-troncales-sip.html) abre estas piezas.

La llamada de Patricia hace el mismo camino, con otro número marcado: el 0800-555-0200 la lleva al IVR de Banco Ejemplo.

### Práctica (en la terminal): Mira una llamada SIP de verdad en Wireshark

Vas a descargar una captura pública de ejemplo con dos llamadas de voz sobre IP y abrirla con **Wireshark**, el analizador de tráfico gratuito y de código abierto. No capturas nada de tu red ni llamas a nadie: solo miras una grabación de paquetes que el proyecto Wireshark publica para aprender. Instala Wireshark desde su sitio oficial si no lo tienes y descarga la captura:

```
# Windows (PowerShell)
curl.exe -L -o sip-rtp-g711.pcap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/sip-rtp-g711.pcap

# macOS y Linux
curl -L -o sip-rtp-g711.pcap https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/sip-rtp-g711.pcap
```

1. Abre el archivo en Wireshark (*File* → *Open*).
2. Ve a *Telephony* → *VoIP Calls*. Verás dos llamadas en la lista, con su hora de inicio y de fin.
3. Selecciona la primera y aprieta *Flow Sequence*: es el diagrama de la llamada, con una línea de vida por equipo y una flecha por mensaje.
4. Vuelve a la lista y aprieta *Play Streams* para escuchar la voz que viaja en los paquetes.

**Qué observar:** la primera llamada empieza con un `INVITE` (la llamada que llega, el equivalente al momento en que la central recibe la de Héctor), sigue con `100 Trying` («la estoy procesando»), `200 OK` (contestó) y `ACK` (confirmado), luego unos nueve segundos de paquetes RTP en las dos direcciones, y termina con un `BYE` (colgó). Esos tres momentos, entrada, respuesta y fin, son los que la central anota en el registro de cada llamada, y de ellos salen casi todas las métricas. Esta captura viene de un generador de pruebas, que contesta sin hacer sonar: en una llamada real verías también un `180 Ringing` entre el `100` y el `200`. La primera llamada usa el **códec** (*codec*, codificador-decodificador: el programa que convierte la voz en números y de vuelta) **G.711**, la norma de la **UIT-T** (*ITU-T*, el sector de normalización de la Unión Internacional de Telecomunicaciones) para digitalizar la voz telefónica, en su variante **µ-law** (**PCMU**, *Pulse Code Modulation* µ-law, modulación por codificación de pulsos); la segunda llamada usa la variante **A-law** (**PCMA**, el mismo método con la ley A).

## Bienvenida, menú e identificación

Lo primero que oye Héctor no es una persona, sino el **IVR**: el menú automático que contesta todas las llamadas. Su trabajo en estos segundos es triple: saludar y avisar que la llamada se graba, identificar al cliente y averiguar qué necesita.

El IVR de Fibra Ejemplo toma el número que llama y lo busca en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), donde está la ficha de cada cliente. Encuentra a Héctor Salinas, casa 118 de Las Acacias, manzana 8. Con ese dato hace una segunda consulta, esta vez al sistema que conoce el estado de la red, y la respuesta es que las manzanas 7 y 8 están sin servicio desde las 8:40 por un cable de distribución cortado.

Entonces, en lugar de recitar el menú completo, el IVR dice algo así: «Detectamos una falla que afecta el servicio en su zona desde las 8:40. Nuestro equipo ya está trabajando y estimamos restablecerlo antes de la una de la tarde. Si desea que le avisemos por mensaje de texto cuando el servicio vuelva, marque 1. Si necesita hablar con un agente, marque 0». Héctor quiere saber si tiene que estar en casa para la reparación, así que marca 0.

Patricia, el domingo, vive otra cosa. El IVR de Banco Ejemplo también reconoce su número, pero un banco no puede confiar solo en eso: un número se puede falsificar y un celular se puede robar. Le pide que marque su número de documento con el teclado. Con el número que llama y el documento coincidiendo, el IVR la da por identificada en un primer nivel y le ofrece lo que más piden a esa hora: «Para bloquear su tarjeta terminada en 4417, marque 1. Para hablar con un asesor, marque 0». El bloqueo automático está a una tecla, pero Patricia quiere saber si alguien ya usó la tarjeta, y marca 0.

Las dos decisiones son razonables y frecuentes. El IVR resolvió una parte: sabe quién llama, sabe por qué y le dio al cliente una salida sin agente. Lo que no logró resolver pasa a la siguiente pieza con todo lo que averiguó. El capítulo [IVR](https://aaramirez.github.io/call-center/04-ivr.html) entra en el diseño de estos menús, en cómo se identifica a un cliente y en cómo se mide si el IVR ayuda o estorba.

## La cola: esperar, el mensaje de espera y la posición

Cuando Héctor marca 0, el IVR entrega la llamada al **ACD**, junto con lo que sabe: quién es, qué cola corresponde (soporte de Fibra Ejemplo), que ya escuchó el aviso de falla masiva y que igual pidió un agente. Si hay un agente libre, el ACD se la da de inmediato. Si no, la pone en una **cola** (*queue*): una fila ordenada de llamadas que esperan.

A las 9:00 de un lunes con falla, no hay agentes libres. La cola de Fibra Ejemplo tiene dos llamadas antes que la de Héctor. Mientras espera, el ACD le reproduce lo que se configuró para esa cola:

- **Un mensaje de espera** (*queue announcement*): «Todos nuestros agentes están ocupados; su llamada será atendida en breve».
- **Música** (*music on hold*), para que el cliente sepa que la llamada sigue viva. El silencio hace colgar.
- **La posición o el tiempo estimado** (*position in queue*, *expected wait time*): «Usted es el número siete en la fila» o «el tiempo de espera estimado es menor a un minuto». Ayuda a decidir si esperar, pero un estimado que falla molesta más que no decir nada.
- **Una oferta de devolución de llamada** (*callback*): «Si prefiere que lo llamemos, marque 1 y conservará su lugar en la fila». La llamada se cuelga, pero el lugar se guarda en una **cola virtual** (*virtual queue*) y, cuando le toca, el sistema llama al cliente.

Algunos clientes no esperan y cuelgan antes de que los atiendan. A eso se le llama **abandono** (*abandonment*), y es una de las métricas más vigiladas: cada llamada abandonada es un cliente que no fue atendido y que probablemente vuelva a llamar más enojado.

Héctor entra a la cola a las 9:00:40 y espera 16 segundos. No es casualidad: Sergio, el analista de fuerza de trabajo, programó 43 agentes para la media hora de 9:00 a 9:30 justamente para que la espera media rondara los 15 segundos y el 80 % de las llamadas se contestara antes de los 20. Con un agente menos, la espera media habría subido a unos 24 segundos. Esa sensibilidad, en la que un agente cambia tanto, es el tema del capítulo [ACD y distribución](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html).

*Diagrama: **Lo que puede pasar en la cola.** La llamada entra a la cola desde el IVR, a la izquierda, y tiene cuatro salidas posibles. La más común: un agente queda libre y la llamada es atendida. Si el cliente se cansa, cuelga: es un abandono. Si acepta la devolución de llamada, sale de la línea pero conserva su lugar en una cola virtual, y el sistema lo llama cuando le toca. Si la espera supera un límite, la llamada se desborda a otra cola o a otro sitio. Debajo, lo que oye el cliente mientras tanto: el mensaje de espera, la música y la posición en la fila.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-2))

Patricia, el domingo a las 22:40, entra a una cola mucho más chica: la del banco recibe unas 60 llamadas por hora a esa hora y tiene 7 agentes. Espera 11 segundos.

## El agente contesta: la ficha aparece y la grabación arranca

A los 16 segundos, Lucía termina su llamada anterior y su trabajo posterior. Su estado en el sistema pasa a **disponible** (*available*). Antes se liberaron otros dos agentes y se llevaron las dos llamadas que esperaban delante. Lucía, que sabe de soporte de Fibra Ejemplo, termina su trabajo posterior a las 9:00:56, es la siguiente agente libre y el ACD le entrega la llamada de Héctor.

En el mismo instante pasan tres cosas:

1. **Suena el teléfono de Lucía**, que no es un aparato sino un **softphone** (teléfono por software) en su computadora, y oye en su diadema un tono corto. En muchos centros, antes de conectar al cliente se le susurra al agente un mensaje de uno o dos segundos (*whisper*): «Fibra Ejemplo, soporte, falla masiva». Así sabe de qué va la llamada antes de decir «hola».
2. **Aparece la ficha**. La **CTI** (*Computer Telephony Integration*, integración de telefonía y computación) avisa al escritorio de Lucía quién llama, y el escritorio abre la ficha de Héctor en el CRM: nombre, dirección, plan, facturas, contactos anteriores, y una línea que dice qué hizo en el IVR («escuchó el aviso de falla masiva; pidió agente»). Al lado, el estado de su equipo: la ONT de la casa 118 no responde desde las 8:40, igual que todas las de las manzanas 7 y 8. A esto se le llama **ficha emergente** (*screen pop*). El capítulo [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html) la explica.
3. **Arranca la grabación**. La voz de los dos lados empieza a guardarse, con la fecha, la hora, el número que llama, la cola y el nombre de la agente, para poder encontrarla después. El capítulo [Grabación y calidad](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) cuenta cómo se usa.

Lucía contesta: «Fibra Ejemplo, buenos días, habla Lucía. Señor Salinas, veo que tenemos una falla en su zona, ¿en qué más lo puedo ayudar?». No le pidió el nombre ni la dirección: ya los tenía. Esos segundos que no se gastan en identificar al cliente son el primer ahorro visible de todo lo que pasó antes.

El sistema registra el estado de Lucía en cada momento, porque de esos estados salen las métricas del agente: **disponible**, **sonando** (*ringing*), **en conversación** (*talking*), **en espera** (*on hold*, el cliente escucha música mientras el agente consulta algo), **trabajo posterior** (*after-call work*) y **no disponible** (*not ready*), con un motivo como descanso, formación o reunión.

Con Patricia pasa lo mismo. A Gabriel le suena la llamada, la ficha se abre con su identidad ya validada por el IVR, sus tarjetas, sus últimos movimientos y la opción que eligió: «quiso bloquear la tarjeta 4417; pidió asesor». Gabriel empieza por lo urgente: «Señora Rojas, habla Gabriel. Vamos a bloquear su tarjeta terminada en 4417 ahora mismo».

## Transferir, consultar a un supervisor o devolver la llamada

No todas las llamadas se resuelven con el primer agente. A veces hace falta otra persona, otra área u otro momento. Para eso la central y el ACD ofrecen varias herramientas.

**Poner en espera** (*hold*). El agente deja al cliente escuchando música mientras busca algo o consulta a alguien. Es lo más simple, y también lo que más molesta si se alarga: una espera de más de un minuto sin explicación se siente eterna.

**Consultar** (*consult*). Con el cliente en espera, el agente llama a otra persona, un supervisor o un especialista, habla con ella y vuelve con la respuesta. El cliente nunca habla con el tercero.

**Transferir sin aviso** (*blind transfer*, transferencia ciega). El agente pasa la llamada a otra cola o a otra extensión y se desconecta. Es rápido, pero si el que recibe no sabe de qué se trata, el cliente tiene que contar todo de nuevo.

**Transferir con aviso** (*warm transfer* o *attended transfer*, transferencia asistida). El agente primero habla con quien va a recibir la llamada, le explica el caso y recién entonces la pasa. Cuesta unos segundos más, pero el cliente no repite nada.

**Conferencia** (*conference*). El agente, el cliente y un tercero hablan a la vez. Sirve cuando el especialista necesita oír al cliente.

**Devolver la llamada** (*callback*). Si el caso no se puede resolver ahora, el agente agenda una llamada saliente para más tarde, que a la hora acordada lanza el marcador o el ACD y no el agente marcando a mano. Es una promesa, y una promesa incumplida se convierte en otra llamada, más enojada.

*Diagrama: **Cuatro formas de pasar una llamada.** Cuatro filas, cada una con tres participantes: el cliente, el primer agente y un segundo (un supervisor o un especialista). En la consulta, el cliente queda en espera mientras los dos agentes hablan, y el primero vuelve con la respuesta. En la transferencia sin aviso, la llamada salta al segundo y el primero se va: el segundo no sabe nada. En la transferencia con aviso, los dos agentes hablan primero y luego la llamada pasa con el contexto. En la conferencia, los tres hablan a la vez. A la derecha, cuántas veces tiene que contar su caso el cliente en cada forma.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-3))

Lucía usa la consulta. Héctor pregunta si tiene que quedarse en casa para la reparación. Lucía cree que no, porque el corte es en la calle, pero prefiere confirmarlo. Le dice «permítame un momento, voy a confirmarlo con mi supervisora», lo pone en espera y le escribe a Mónica por el chat interno del centro. Mónica revisa el aviso del incidente: la cuadrilla de Fibra Ejemplo ya está empalmando el cable en la calle y no necesita entrar a ninguna casa. Lucía vuelve a la línea a los 20 segundos: «Confirmado, señor Salinas, no necesita estar en casa; cuando termine la reparación el servicio vuelve solo. Si después de eso su equipo sigue en rojo, llámenos y le agendamos una visita». Si eso pasara, la visita la haría Jorge, uno de los técnicos de campo de Fibra Ejemplo.

Gabriel no necesita transferir: bloquea la tarjeta desde su propia pantalla. Pero mientras revisa los movimientos de la tarjeta 4417, pone a Patricia en espera 15 segundos para mirar con calma: hay un intento de compra por internet a las 22:42, un minuto después del bloqueo, y fue rechazado. Le cuenta a Patricia que la compra no pasó porque la tarjeta ya estaba bloqueada, abre el pedido de una tarjeta nueva y le dice que el caso queda anotado para el área de fraudes. Lo que hace esa área está en el curso [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

## Cerrar: tipificar la llamada, el trabajo posterior y la encuesta

Héctor da las gracias y cuelga. Para él la llamada terminó. Para Lucía, no del todo.

Primero, Lucía **tipifica** la llamada (*call disposition* o *wrap-up code*): elige de una lista el motivo y el resultado. En este caso, «Sin servicio — falla masiva conocida — informado, sin visita». La tipificación parece un trámite, pero es la materia prima de muchos reportes: cuántas llamadas generó la falla, cuántas se resolvieron sin visita, qué temas crecen esta semana.

Después escribe una nota corta en la ficha y asocia la llamada al incidente masivo que abrió el centro de operaciones de Fibra Ejemplo. Así, cuando la falla se cierre, el sistema sabe que tiene que avisarle a Héctor, y si él vuelve a llamar, el próximo agente verá lo que ya se le dijo. Ese registro es un caso o un **ticket**; cómo se gestionan los tickets y la mesa de ayuda en un operador está en el capítulo [Atención al cliente de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html).

Todo este tiempo después de colgar se llama **trabajo posterior a la llamada** (*after-call work*, ACW). Lucía tarda 60 segundos: Héctor colgó a las 9:05:16 y ella termina a las 9:06:16. Mientras está en ese estado, el ACD no le entrega llamadas nuevas. Por eso el trabajo posterior es parte del tiempo que cuesta cada llamada, aunque el cliente ya no esté.

Esto permite entender el número más usado de un centro de contacto: el **tiempo medio de atención** (*Average Handle Time*, AHT). Es la suma de la conversación, las esperas dentro de la llamada y el trabajo posterior. En la cola de Fibra Ejemplo, el promedio es de 320 segundos: 240 de conversación, 20 de espera y 60 de trabajo posterior. La llamada de Héctor es exactamente así. En la cola del banco, el AHT promedio es de 240 segundos, y la de Patricia también: 165 de conversación, 15 de espera y 60 de trabajo posterior. El capítulo [Métricas](https://aaramirez.github.io/call-center/11-metricas.html) explica por qué este número se mira tanto y cómo se engaña cuando se mira solo.

Mientras Lucía tipifica, a Héctor lo pasan a una **encuesta posterior a la llamada** (*post-call survey*): dos preguntas grabadas que se responden con el teclado. «Del 1 al 5, ¿cuán satisfecho quedó con la atención?» y «¿Se resolvió el motivo de su llamada? Marque 1 para sí, 2 para no». Héctor marca 4 y 1. A Patricia, en cambio, el banco le manda la encuesta por mensaje de texto al día siguiente: a las once de la noche, después de un robo, nadie quiere quedarse en la línea para calificar.

Ya puedes recorrer la llamada de Héctor entera. Avanza paso a paso y mira qué sistema actúa en cada momento y cuántos segundos suma.

> **Laboratorio interactivo: Sigue la llamada**
>
> Avanza la llamada de Héctor paso a paso con los botones. En cada paso se enciende el sistema que actúa, el reloj avanza y la barra de abajo suma los segundos de ese tramo. Fíjate en qué tramos espera el cliente y en cuáles trabaja el agente.
>
> Se usa en la página: https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-lab-1

## Lo que queda: registros de la llamada, grabación, ticket y métricas

Cuando la llamada termina, quedan huellas en varios sistemas. Ninguna la ve Héctor, pero todas se usan.

**El registro de la llamada.** La central y el ACD guardan una fila por cada llamada, el **CDR** (*Call Detail Record*, registro detallado de llamada): número que llama, número marcado, hora de entrada, hora de respuesta, hora de fin, cola, agente, opción del IVR, tiempo en cola, tiempo de conversación, tiempo en espera, trabajo posterior, tipificación y si fue abandonada o transferida. Junto al CDR, muchos sistemas guardan el detalle de cada cambio de estado de la llamada y del agente. Es la fuente de casi todos los números del centro.

**La grabación.** Un archivo de audio con los datos para encontrarlo: fecha, hora, número, agente, cola, duración. Paula podrá elegirla para su muestra de calidad, y si Héctor reclama dentro de un mes que le dijeron otra cosa, se puede escuchar qué se dijo.

**El ticket y la ficha.** En el CRM de Fibra Ejemplo, la ficha de Héctor tiene un contacto nuevo, con su tipificación y la nota de Lucía, asociado al incidente masivo de la zona. En el de Banco Ejemplo, la ficha de Patricia muestra la tarjeta 4417 bloqueada, el pedido de reposición y el caso para el área de fraudes.

**Las métricas.** Con los registros de todas las llamadas, los reportes calculan cuántas se contestaron antes de 20 segundos, cuánto duraron en promedio, cuántas se abandonaron, cuántas se resolvieron al primer contacto. La pantalla de la pared de Mónica se actualiza cada pocos segundos con esos datos, y el sistema de Sergio guarda el historial para pronosticar el próximo lunes.

*Diagrama: **Lo que queda de una llamada.** En el centro, la llamada de Héctor. De ella salen cuatro flechas a cuatro depósitos. El registro de la llamada (CDR), con sus horas y tiempos, alimenta los reportes y el sistema de turnos. La grabación, con sus datos de búsqueda, alimenta la calidad y los reclamos. El ticket en el CRM, asociado al incidente, alimenta el historial del cliente y el aviso cuando vuelva el servicio. La tipificación alimenta los reportes de motivos. Debajo de cada depósito, quién lo usa: Mónica, Sergio, Paula y el próximo agente que atienda a Héctor.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-4))

Ahora mira las dos llamadas juntas, como estados que se suceden con sus tiempos. Cada estado se puede acortar o eliminar, y cada uno tiene un dueño.

*Diagrama: **Las dos llamadas como estados.** Dos pares de barras sobre un mismo eje de minutos, divididas en tramos de colores en el orden en que ocurren. La barra de arriba de cada par es lo que vive el cliente: red y central, IVR, cola, timbre, conversación, espera dentro de la llamada, conversación otra vez y, en el caso de Héctor, la encuesta. La de abajo es lo que ocupa al agente: empieza cuando suena su puesto y termina con el trabajo posterior, que el cliente no ve. La llamada de Héctor dura unos 5 minutos y 41 segundos del lado del cliente (entra a la cola a las 9:00:40, Lucía contesta a las 9:00:56 y Héctor cuelga a las 9:05:16), y la de Patricia algo menos de 4. A la izquierda, el AHT de cada agente: 320 y 240 segundos.* ([ver el diagrama](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-diagrama-5))

Fíjate dónde se va el tiempo en cada una. En la de Héctor, la conversación domina, pero el IVR se lleva más de medio minuto, y vale la pena: si el aviso de falla convence a uno de cada tres clientes de colgar sin pedir agente, ese medio minuto ahorra muchas llamadas completas. En la de Patricia, la identificación en el IVR es un tramo largo, pero hace que Gabriel no tenga que preguntar nada antes de bloquear. Prueba qué pasa si sacas piezas o si falta un agente.

> **Laboratorio interactivo: Línea de tiempo**
>
> Compara la llamada de Héctor del lunes a las nueve con la de Patricia del domingo a la noche. Quita el agente que falta, apaga el reconocimiento del número en el IVR o la ficha en pantalla, y mira cómo cambian los tramos, el tiempo total del cliente y el AHT que paga el centro.
>
> La espera en la cola y los agentes necesarios salen de Erlang C con las llamadas de esa media hora (420 por hora en Fibra Ejemplo, 60 por hora en el banco) y el AHT de la cola, suponiendo que el cambio afecta a todas sus llamadas. El capítulo 5 explica la fórmula.
>
> Se usa en la página: https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html#02-lab-2

> **Un caso real.** Un centro de contacto de la región que atiende a un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) revisó los registros de un mes y encontró que el tramo más largo de las llamadas de soporte no era la conversación, sino los primeros 50 segundos con el agente: preguntar el nombre, el documento, la dirección, buscar al cliente y abrir el sistema de red en otra pantalla. El IVR ya pedía el documento, pero ese dato no llegaba al agente, porque la CTI no estaba integrada con el CRM del operador. Integrarla bajó el AHT en casi un minuto por llamada sin cambiar nada de lo que se conversaba. La lección: antes de pedir que los agentes hablen más rápido, conviene medir cuánto de cada llamada se va en buscar lo que el sistema ya sabía.

> **En la práctica.** Si trabajas en un área que no es el centro de contacto, la próxima vez que llames a una empresa cuenta los estados: cuánto tardó en contestar el menú, cuántas opciones escuchaste, cuánto esperaste, si el agente ya sabía quién eras y cuántas veces te pusieron en espera. Es la misma cuenta que hacen los analistas con los registros. Y si tu área diseña un proceso que termina en «el cliente llama al centro de contacto», pregúntate qué datos necesita el agente para resolver sin repreguntar, y cómo llegan a su pantalla.

La idea con la que cierra este capítulo es la que vas a ver aplicada en todos los demás: **una llamada es una secuencia de estados con tiempos medibles; mejorar la atención es acortar o eliminar estados.**

### Pruébate

- **¿Qué son el ANI y el DNIS, y para qué usa cada uno el centro de contacto?**
  Respuesta: El ANI es el número que llama: sirve para reconocer al cliente. El DNIS es el número marcado: sirve para saber a qué empresa o servicio va la llamada cuando varias llegan por las mismas troncales.
- **¿Qué cuatro cosas pueden pasarle a una llamada que espera en la cola?**
  Respuesta: Que la atienda un agente, que el cliente cuelgue (abandono), que el cliente acepte la devolución de llamada y conserve su lugar en una cola virtual, o que se desborde a otra cola o a otro sitio.
- **¿Qué tres cosas pasan en el instante en que el ACD entrega la llamada al agente?**
  Respuesta: Suena el softphone del agente (a veces con un mensaje susurrado), la CTI abre la ficha del cliente en su pantalla y arranca la grabación.
- **¿En qué se diferencia una transferencia sin aviso de una con aviso?**
  Respuesta: En la transferencia sin aviso la llamada salta al otro agente sin explicación y el cliente suele repetir su caso; en la transferencia con aviso el primer agente explica el caso antes de pasar la llamada.
- **¿De qué se compone el AHT y cuánto vale en la llamada de Héctor?**
  Respuesta: De la conversación, las esperas dentro de la llamada y el trabajo posterior. En la de Héctor: 240 + 20 + 60 = 320 segundos.
- **¿Por qué el trabajo posterior cuenta en el costo de la llamada aunque el cliente ya colgó?**
  Respuesta: Porque mientras el agente tipifica y anota, el ACD no le entrega llamadas nuevas: ese tiempo ocupa al agente igual que la conversación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se gestiona en tu país la base de datos de números gratuitos y quién decide qué operador atiende cada 0800?
   Pista: busca el plan nacional de numeración de tu regulador de telecomunicaciones.
2. ¿Por qué el número que llama (caller ID) se puede falsificar y qué es STIR/SHAKEN?
   Pista: busca «caller ID spoofing STIR SHAKEN».
3. ¿Qué diferencia hay entre las variantes µ-law y A-law del códec G.711 y por qué cada región del mundo usa una?
   Pista: busca «G.711 mu-law A-law regiones».
4. ¿Qué es la escala CSAT y en qué se diferencia de preguntar por la resolución?
   Pista: busca «customer satisfaction score CSAT vs first contact resolution».
5. ¿Cuánto tiempo deben guardarse las grabaciones de llamadas de un banco en tu país?
   Pista: busca la norma del supervisor bancario sobre conservación de registros.

### Para saber más

- [Voz sobre IP: SIP, RTP y la telefonía del operador, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
- [Atención al cliente: canales, tickets y mesa de ayuda, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Capturas de ejemplo de Wireshark, con llamadas SIP y RTP (inglés)](https://wiki.wireshark.org/SampleCaptures) · herramienta
- [Wireshark: el diálogo VoIP Calls (inglés)](https://www.wireshark.org/docs/wsug_html_chunked/ChTelVoipCalls.html) · referencia
- [RFC 3261: SIP, Session Initiation Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc3261) · norma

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

---

# Omnicanalidad: chat, correo, WhatsApp y la misma historia

*El lunes después del robo, Patricia escribe al banco por WhatsApp, sigue por el chat de la página y termina llamando. Si cada canal es una puerta distinta, cuenta su historia tres veces; si el centro de contacto es omnicanal, la cuenta una. Este capítulo muestra qué cambia en cada canal escrito, cómo un mismo distribuidor reparte llamadas, chats y correos, cuántos chats puede atender un agente y cómo viaja el contexto de un canal a otro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/call-center/10-omnicanalidad.html.

Lunes, 8:15. Patricia Rojas ya no tiene tarjeta de crédito: el domingo a la noche Gabriel la bloqueó y pidió una nueva. Ahora quiere saber cuándo llega y si se la pueden mandar a la oficina, porque de día no está en casa. No tiene ganas de llamar ni de esperar en la línea, así que abre WhatsApp y le escribe a Banco Ejemplo.

A las 12:30, desde la computadora del trabajo, sigue la conversación por el chat de la página del banco. A las 18:00, camino a casa, se da cuenta de que necesita pagar una factura hoy mismo y llama al 0800-555-0200. Tres canales, un mismo asunto, en el mismo día. En un centro de contacto, esa secuencia puede ser una sola conversación que avanza o tres conversaciones que empiezan de cero. La diferencia entre las dos es el tema de este capítulo.

## Multicanal y omnicanal: varias puertas frente a una sola historia

Durante décadas, el centro de contacto fue de voz. Después llegaron el correo, el chat de la página web, las redes sociales y las aplicaciones de mensajería, y cada uno se agregó a su manera: el correo lo atendía un equipo con su propia bandeja, el chat una herramienta comprada aparte, las redes sociales el área de marketing. A eso se le llama **multicanal** (*multichannel*): la empresa está en muchos canales, pero cada uno funciona como un mundo aparte, con su sistema, su equipo y su historial.

**Omnicanal** (*omnichannel*) es otra idea: todos los canales son puertas a **una misma historia del cliente**. Lo que el cliente dijo por WhatsApp lo ve el agente del chat; lo que se resolvió en el chat lo ve el agente que atiende la llamada; y un mismo sistema decide quién atiende cada contacto, sea del canal que sea.

> **Imagínalo así.** Piensa en una clínica. En la multicanal, cada consultorio tiene su propia carpeta del paciente: el cardiólogo no sabe lo que recetó el clínico y el paciente repite su historia en cada puerta. En la omnicanal hay una sola historia clínica que siguen todos: cada médico lee lo anterior antes de empezar, anota lo suyo y el siguiente lo encuentra. El paciente entra por la puerta que le queda más cerca, pero la historia es una sola. En el centro de contacto, los consultorios son los canales y la historia clínica es el registro de las interacciones del cliente.

El capítulo 35 de [Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) presenta la omnicanalidad desde la mesa de ayuda del operador, y el curso [Banca](https://aaramirez.github.io/banca/temario.html) (capítulo 11) y el de [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html), desde los canales del banco. Aquí se ve desde adentro del centro de contacto: qué piezas hacen falta para que la historia sea una sola.

*Diagrama: **Multicanal frente a omnicanal.** Dos mitades. A la izquierda, la multicanal: cuatro canales (voz, chat web, WhatsApp y correo), cada uno con su propia cola, su propio equipo y su propio historial; Patricia aparece tres veces, en tres historiales que no se tocan. A la derecha, la omnicanal: los mismos cuatro canales entran a un solo enrutador, que reparte a un solo grupo de agentes con una bandeja única, y todos leen y escriben en una sola historia del cliente; Patricia aparece una vez, con sus tres contactos en orden.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-1))

## Chat web, correo, redes sociales y WhatsApp: qué cambia en cada uno

Cada canal tiene su propio ritmo, sus propias expectativas y su propia tecnología. La primera distinción es entre canales **sincrónicos** (*synchronous*), donde las dos partes están presentes al mismo tiempo, como la llamada, y **asincrónicos** (*asynchronous*), donde cada uno contesta cuando puede, como el correo. Los canales de mensajería están en el medio: a veces la conversación va rápida y a veces el cliente contesta dos horas después.

| Canal | Ritmo | Respuesta que espera el cliente | Cuántos a la vez por agente | Cómo se identifica al cliente |
|---|---|---|---|---|
| Voz | sincrónico | segundos | uno | número que llama, IVR (*Interactive Voice Response*, respuesta de voz interactiva) |
| Chat web | casi sincrónico | menos de un minuto | dos o tres | sesión en la web o en la app |
| WhatsApp y otras apps de mensajería | mixto | minutos | tres o más | número de teléfono verificado |
| Redes sociales | mixto, a veces público | una hora o menos | varios | usuario de la red, sin datos personales |
| Correo | asincrónico | horas o un día | uno por vez, pero muchos en la bandeja | dirección de correo |

**El chat web** (*web chat*) es la ventanita que aparece en la página o en la aplicación. Por dentro, el navegador del cliente abre una conexión que se mantiene abierta con la plataforma del centro de contacto, normalmente con **WebSocket**, un protocolo que permite que el servidor mande mensajes al navegador sin que el navegador los pida cada vez ([RFC 6455](https://www.rfc-editor.org/rfc/rfc6455), donde **RFC**, *Request for Comments*, solicitud de comentarios, son los documentos que publican las normas de Internet). Empieza con una petición **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto) común, con el encabezado `Upgrade: websocket`; si el servidor acepta, responde `101 Switching Protocols` y esa misma conexión queda abierta para los mensajes de ida y de vuelta. Cada mensaje del cliente viaja por esa conexión y aparece en la pantalla del agente; cada respuesta vuelve por el mismo camino. Si el cliente entró a la página con su usuario, el chat ya sabe quién es: es la mejor identificación de todos los canales.

*Diagrama: **Cómo se abre y se usa la conexión del chat.** Tres participantes con su línea de vida: el navegador de Patricia, la plataforma del centro de contacto y el agente; el tiempo corre hacia abajo. ① El navegador manda una petición HTTP con `Upgrade: websocket`. ② La plataforma responde `101 Switching Protocols` y la conexión queda abierta: termina la fase de abrir. ③ Patricia escribe un mensaje por esa conexión. ④ La plataforma se lo muestra al agente. ⑤ El agente responde. ⑥ La respuesta llega al navegador sin que este la pida. A la derecha, las dos fases: abrir con una petición normal y conversar por la conexión abierta.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-5))

### Práctica (en el navegador): Mira cómo viaja un mensaje de chat

Vas a abrir una página pública que mantiene una conexión WebSocket con un servidor de eco (devuelve lo que le mandas) y a mirar los mensajes en las herramientas de desarrollador (*DevTools*) del navegador. No hace falta registrarse y no se envía nada a nadie más que a ese servidor de prueba.

1. Abre Chrome, Edge o Firefox y presiona F12 para abrir las DevTools. Ve a la pestaña **Red** (*Network*) y elige el filtro **WS**.
2. Con las DevTools abiertas, entra a [echo.websocket.org/.ws](https://echo.websocket.org/.ws). Verás aparecer una conexión en la lista.
3. Haz clic en esa conexión y abre la pestaña **Mensajes** (*Messages*).
4. En la página, escribe «Hola, soy una prueba» en el cuadro de texto y aprieta *Send Message*.

**Qué observar:** la conexión aparece una sola vez, con el código `101 Switching Protocols`, y se queda abierta. Cada mensaje que mandas aparece como una línea con flecha hacia arriba y la respuesta del servidor, casi al instante, con flecha hacia abajo, por la misma conexión. Así funciona el chat de un centro de contacto: una conexión que se mantiene abierta durante toda la conversación, por la que van y vienen los mensajes del cliente y del agente, sin volver a cargar la página.

**El correo** (*email*) es el canal asincrónico por excelencia. Los mensajes llegan por **SMTP** (*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo), el protocolo con que los servidores de correo se pasan los mensajes, a un buzón como `atencion@bancoejemplo.com`. La plataforma del centro de contacto lee ese buzón, convierte cada correo en un caso, lo clasifica (a veces con reglas por palabras, a veces con modelos de lenguaje) y lo pone en cola. El cliente no espera respuesta en segundos sino en horas, así que el correo se puede atender en los ratos tranquilos de la curva de llamadas del capítulo 8. Su dificultad es otra: el cliente escribe todo de una vez, a veces con adjuntos, y la respuesta tiene que resolver sin poder preguntar en el momento.

### Práctica (en la terminal): Mira a dónde llega el correo de un dominio

Cada dominio publica en el **DNS** (*Domain Name System*, sistema de nombres de dominio) a qué servidores hay que entregarle su correo: son sus registros **MX** (*mail exchanger*, intercambiador de correo). Así empieza el viaje de cualquier correo que un cliente manda a un centro de contacto. Vas a consultar los de un dominio público.

```
# Windows
nslookup -type=mx wikipedia.org

# macOS y Linux
dig mx wikipedia.org +short
```

1. Mira cuántos servidores aparecen y qué número de preferencia tiene cada uno.
2. Repite con el dominio de tu propia empresa o de tu proveedor de correo.

**Qué observar:** aparecen uno o más nombres de servidor con un número delante, la preferencia: el remitente prueba primero el de número más bajo y, si no responde, el siguiente. Si dos tienen el mismo número, el correo se reparte entre ellos. Muchas empresas tienen su correo en un proveedor de la nube, y su nombre aparece en el MX. El centro de contacto no recibe el correo directamente: lo lee de ese buzón y lo convierte en un caso de su cola.

*Diagrama: **El viaje de un correo hasta el centro de contacto.** Cuatro participantes con su línea de vida: el correo de Patricia, el DNS, el servidor de correo del banco con su buzón y la plataforma del centro de contacto. ① El servidor de Patricia pregunta al DNS por el registro MX de `bancoejemplo.com`. ② El DNS responde con el servidor del banco y su preferencia. ③ El servidor de Patricia entrega el mensaje por SMTP y recibe un «250 OK». ④ El mensaje queda en el buzón `atencion@bancoejemplo.com`. ⑤ La plataforma del centro de contacto lee el buzón. ⑥ Crea un caso, lo clasifica y lo pone en cola. A la derecha, las fases: buscar, entregar y convertir en caso.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-6))

**Las redes sociales** tienen dos caras. Los mensajes privados funcionan como cualquier mensajería. Pero los comentarios públicos («Banco Ejemplo, hace una hora que no me atienden») los ve todo el mundo, y la regla de oro es contestar rápido en público, sin datos personales, y pasar la conversación a un canal privado: «Te escribimos por mensaje privado para ayudarte». Las plataformas del centro de contacto se conectan a las redes por sus interfaces de programación y traen las menciones a la misma cola.

**WhatsApp y las otras aplicaciones de mensajería** son hoy el canal escrito que más crece en América Latina. La empresa no usa la aplicación del celular, sino la plataforma para empresas (WhatsApp Business Platform), a la que se conecta por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) directamente o a través de un proveedor. Tiene ventajas enormes: el número de teléfono del cliente ya viene verificado, la conversación queda en el celular del cliente, puede mandar fotos y documentos, y el cliente contesta cuando quiere sin perder el hilo. Y tiene reglas propias, que se ven al final del capítulo.

## La bandeja única y el enrutamiento universal: un mismo ACD para todos los canales

Para que la historia sea una sola, hacen falta dos piezas. La primera, del lado del agente: la **bandeja única** (*unified agent desktop*), una sola pantalla donde le llegan las llamadas, los chats, los mensajes y los correos, con la ficha del cliente y su historial de todos los canales al lado. Es el escritorio del agente del capítulo 6, ampliado a todos los canales.

La segunda, del lado del centro: el **enrutamiento universal** (*universal routing*), que significa que el mismo distribuidor, el **ACD** (*Automatic Call Distributor*, distribuidor automático de llamadas) del capítulo 5, decide quién atiende cada contacto sin importar de qué canal viene. Una sola **cola universal** (*universal queue*) en lugar de una cola de voz, otra de chat y otra de correo. El ACD aplica las mismas ideas de siempre (habilidades, prioridades, desbordes) con dos agregados:

- **La capacidad del agente.** Una llamada ocupa al agente por completo; un chat, solo una parte; un correo, otra. Muchas plataformas lo expresan en **unidades de capacidad** (*capacity units*): por ejemplo, un agente tiene 100 unidades, una llamada usa 100, un chat 30 y un correo 50. Con dos chats abiertos (60 unidades), puede recibir un tercero, pero no una llamada.
- **El tipo de trabajo.** Las llamadas y los chats son de **tiempo real** (*real-time*): si nadie los atiende ya, el cliente se va. Los correos y muchos mensajes son **diferibles** (*deferrable*): pueden esperar minutos u horas. El ACD les da prioridad a los primeros y llena los huecos con los segundos. Algunos centros permiten incluso que una llamada **interrumpa** un correo a medio escribir, que queda guardado para después.

*Diagrama: **El enrutamiento universal en Contacto Uno.** De izquierda a derecha, en tres franjas. En la del cliente, cinco canales: teléfono, chat web, WhatsApp, redes sociales y correo. En la del centro de contacto, cada canal entra por su conector (la troncal **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión) y el IVR para la voz, WebSocket para el chat, la API de la plataforma de mensajería, la API de la red social y el buzón de correo) y todos llegan al enrutador universal, el ACD, que reparte según habilidades, prioridad y capacidad libre de cada agente. A la derecha, la bandeja única del agente, que muestra a la vez una llamada o varios chats y correos. Debajo, en la franja de los sistemas del negocio, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) y el registro de interacciones: una sola historia del cliente que el enrutador consulta y que cada agente lee y actualiza.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-2))

Esa historia única no vive en la plataforma de contacto sino, casi siempre, en el CRM, el sistema que guarda los datos y la relación de cada cliente, y que el curso [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html) explica a fondo. Cada interacción, del canal que sea, se registra allí con la misma clave: el identificador del cliente, más un identificador del caso cuando el asunto sigue abierto. Si los canales no comparten esa clave (si el chat guarda «visitante 8812» y la voz guarda el número de teléfono), no hay omnicanalidad posible, por más bandeja única que haya: el problema es de datos antes que de pantallas.

## Concurrencia: cuántos chats atiende un agente a la vez y qué pasa con la calidad

En la voz, un agente atiende una llamada. En el chat, puede atender varios a la vez, porque entre un mensaje y el siguiente del cliente hay segundos o minutos libres. A eso se le llama **concurrencia** (*concurrency*). Parece una ganancia gratis: si un agente atiende tres chats, hace falta un tercio de los agentes. No es así, por tres razones:

1. **Cada chat dura más.** Mientras el agente contesta en un chat, los otros esperan. Un chat que solo dura ocho minutos, con tres a la vez puede durar doce o más.
2. **El cliente espera más entre respuesta y respuesta.** Ese tiempo, que el cliente ve como «nadie me contesta», es lo que más baja la satisfacción en el chat.
3. **Los errores crecen.** Con cuatro conversaciones abiertas, mandar una respuesta al chat equivocado (con datos de otra persona) deja de ser raro. En un banco, eso es un incidente de seguridad.

Por eso los centros fijan un **máximo de concurrencia** por agente y por tipo de contacto: dos o tres chats para la mayoría, uno solo para los temas delicados (un fraude, un reclamo grave) y más en los canales de mensajería, donde el cliente contesta lento. La cuenta de cuántos agentes hacen falta usa la misma lógica de Erlang C del capítulo 8, pero sobre «lugares de chat» en vez de agentes, y con un tiempo de atención que crece con la concurrencia. Pruébalo.

> **Laboratorio interactivo: Concurrencia**
>
> Mueve cuántos chats atiende cada agente a la vez y mira, para la cola de chat del banco, cuánto dura cada chat, cuánto espera el cliente entre respuesta y respuesta, la satisfacción estimada y cuántos agentes hacen falta para responder el 80 % de los chats en menos de un minuto. Después cambia el volumen de chats y la duración base.
>
> Modelo de ejemplo: cada chat extra a la vez alarga un 25 % la duración de todos; el cliente espera unos 25 s entre respuestas con un solo chat y bastante más con varios; la satisfacción baja con esa espera. Los agentes salen de Erlang C sobre los «lugares de chat» (agentes × concurrencia), con objetivo de primera respuesta del 80 % en 60 s: es una aproximación.
>
> Se usa en la página: https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-lab-1

## Pasar de canal: del bot al humano, del chat a la llamada, con el contexto

Los clientes cambian de canal por muchas razones: el chat no resolvió, se les acabó el tiempo en la oficina, necesitan algo urgente, o el propio centro les propone pasar a una llamada porque el tema es complejo. El paso más frecuente de todos es del **bot** al humano: el asistente automático resuelve lo simple (cuándo llega la tarjeta, dónde está la sucursal) y pasa a una persona lo demás.

Lo que define un buen cambio de canal es que **el contexto viaje con el cliente**. Eso es lo mismo que el capítulo 6 llamó transferir con contexto, ahora entre canales:

- **Quién es**, ya verificado. Si Patricia se autenticó en WhatsApp con un código, el agente del chat no tiene por qué pedirle de nuevo todos los datos (aunque puede pedir una verificación más liviana, según el riesgo de lo que vaya a hacer).
- **Qué quiere**, con el resumen de lo que ya se habló, no la transcripción entera.
- **Qué se hizo**, el caso abierto con su número, su estado y los compromisos tomados («la tarjeta se envía a la oficina»).

Así fue el lunes de Patricia en un centro omnicanal:

1. **8:15, WhatsApp.** El bot del banco la reconoce por su número, le manda un código de verificación y encuentra el caso de reposición abierto el domingo por Gabriel: la tarjeta sale hoy y llega en tres a cinco días hábiles a su casa. Patricia pide que la manden a la oficina. El bot no puede cambiar la dirección de envío y pasa la conversación a la cola de mensajería, con el resumen. Un agente confirma la nueva dirección con una pregunta de seguridad y la actualiza.
2. **12:30, chat web.** Patricia entra a la banca por internet con su usuario y abre el chat: quiere confirmar que la oficina queda bien escrita. El agente que la atiende ve en la bandeja única la conversación de la mañana y el caso. Confirma en treinta segundos.
3. **18:00, llamada.** Patricia necesita pagar una factura hoy. Llama al 0800-555-0200; el IVR la identifica, ve que tiene un caso abierto de reposición y la manda a la cola de tarjetas con la marca «caso abierto». Gabriel, que empieza su turno de noche, ve el historial completo y le ofrece activar una tarjeta virtual en la app mientras llega la física.

*Diagrama: **Tres canales, un caso.** Seis participantes con su línea de vida: Patricia, el bot de WhatsApp, el agente de mensajería, el agente del chat web, el IVR con Gabriel, y el CRM con el caso. ① Patricia escribe por WhatsApp; el bot la verifica con un código y lee el caso abierto en el CRM. ② El bot pasa la conversación al agente con el resumen; el agente cambia la dirección y lo anota en el caso. ③ A las 12:30, Patricia abre el chat web ya autenticada; el agente lee el historial del caso y confirma. ④ A las 18:00 llama; el IVR la identifica, encuentra el caso y la enruta a la cola de tarjetas. ⑤ Gabriel lee todo y le ofrece la tarjeta virtual; el caso suma el tercer contacto. Las flechas hacia el CRM son el contexto que viaja: punteadas cuando se lee y continuas cuando se escribe.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-3))

En un centro multicanal, la misma historia tiene tres comienzos: en el chat, Patricia vuelve a explicar que le robaron la tarjeta y que pidió el envío a la oficina; en la llamada, lo explica por tercera vez, se autentica de nuevo con todas las preguntas y el agente no sabe si el cambio de dirección se hizo. Míralo en el laboratorio.

> **Laboratorio interactivo: Una historia, tres canales**
>
> Sigue a Patricia en su lunes: empieza en WhatsApp, sigue por el chat web y termina llamando. Avanza paso a paso y mira qué ve el agente en cada canal, con bandeja única y sin ella. Cuenta las preguntas que se repiten, las veces que se autentica y los minutos que pierde.
>
> Recorrido de ejemplo. Las preguntas en naranja son las que Patricia ya había contestado en un contacto anterior. Los minutos son los que pasa Patricia en cada contacto.
>
> Se usa en la página: https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-lab-2

## Plantillas, tiempos de respuesta y ventanas de conversación en las apps de mensajería

Cada canal escrito tiene sus propias reglas de tiempo. En el chat web, el cliente está mirando la pantalla: la primera respuesta debe llegar en menos de un minuto y cada respuesta siguiente en pocos segundos. En el correo, el compromiso es en horas, y muchos centros prometen responder en el mismo día hábil. En las redes sociales, la expectativa ronda la hora. Estos compromisos se miden con un nivel de servicio propio de cada canal, igual que el 80/20 de la voz: por ejemplo, el 80 % de los chats con primera respuesta en 60 segundos o el 90 % de los correos respondidos en 8 horas hábiles. El capítulo 11 trata las métricas de cada uno.

Las aplicaciones de mensajería agregan reglas que no pone el centro de contacto sino la plataforma. En la plataforma para empresas de WhatsApp, las más importantes son:

- **La ventana de atención al cliente** (*customer service window*). Cuando el cliente le escribe a la empresa, se abre una ventana de **24 horas**. Dentro de ella, la empresa puede contestar con mensajes libres, como en cualquier chat. Cada mensaje nuevo del cliente reinicia el reloj.
- **Las plantillas** (*message templates*). Fuera de esa ventana, la empresa solo puede escribir con mensajes de plantilla aprobados previamente por la plataforma, que se clasifican en tres categorías: **marketing** (promociones), **utilidad** (avisos de una transacción o de un servicio, como «su tarjeta fue enviada») y **autenticación** (códigos de verificación).
- **El consentimiento.** Para escribirle primero a un cliente, la empresa necesita su permiso para recibir mensajes por ese canal, y el cliente puede bloquear o reportar a la empresa, lo que baja su calidad en la plataforma.
- **El precio.** Desde julio de 2025, la plataforma cobra por mensaje de plantilla entregado, con precios distintos por categoría y por país; las condiciones cambian, así que se consultan en la página de precios de la plataforma.

*Diagrama: **La ventana de 24 horas de WhatsApp.** Tres participantes: Patricia, la plataforma de mensajería y el centro de contacto del banco; el tiempo corre hacia abajo. ① El lunes a las 8:15 Patricia escribe y se abre la ventana de atención. ② Dentro de ella, el bot y el agente responden con mensajes libres. ③ A las 8:40 Patricia escribe de nuevo y el reloj vuelve a 24 horas. ④ El martes a las 8:40 la ventana se cierra. ⑤ El miércoles, el banco quiere avisarle que la tarjeta llega al día siguiente: fuera de la ventana, solo puede usar una plantilla aprobada de la categoría utilidad. ⑥ Patricia contesta «¡Gracias!» y se abre una ventana nueva. A la derecha, la barra de la ventana: en el color del canal mientras está abierta y, en naranja, el tramo en que solo se pueden mandar plantillas.* ([ver el diagrama](https://aaramirez.github.io/call-center/10-omnicanalidad.html#10-diagrama-4))

Para el centro de contacto, estas reglas tienen consecuencias concretas. Si un agente deja pendiente una conversación de WhatsApp para «contestar mañana» y la ventana se cierra, ya no puede escribir libremente: tiene que usar una plantilla. Por eso las plataformas muestran en la bandeja cuánto le queda a cada ventana y priorizan las que están por vencer. Y los avisos salientes del capítulo 9 por mensajería no se improvisan: se diseñan como plantillas, se aprueban con anticipación y se mandan solo a quien dio permiso.

## Los bots y el diseño conversacional, en una línea

Los bots que atienden la primera parte de una conversación escrita, y cada vez más también la de voz, se diseñan con las técnicas del curso [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html): intenciones, flujos, modelos de lenguaje y el traspaso a una persona. Para el centro de contacto, lo que importa es que el bot sea un canal más dentro de la misma historia: que identifique al cliente, que lea y escriba en el mismo caso, y que pase a un humano con el resumen cuando no puede resolver.

> **Un caso real.** Un banco mediano de la región abrió WhatsApp como canal de atención y lo puso a cargo de un equipo separado, con una herramienta propia, sin conexión con el CRM ni con la cola de voz. En pocos meses, WhatsApp recibía más contactos que el chat web, pero las encuestas mostraban algo raro: los clientes que empezaban por WhatsApp terminaban llamando más que los demás. Al revisar las conversaciones vieron por qué: el equipo de WhatsApp no podía ver ni tocar los casos, así que muchas conversaciones terminaban en «llame al 0800», y el agente de voz empezaba de cero. Unificaron los canales en una sola plataforma, con el mismo identificador de cliente y de caso, y dejaron que el bot de WhatsApp leyera el estado de los casos abiertos. Las llamadas de seguimiento bajaron de forma notable en el semestre siguiente.

> **En la práctica.** Si tu área decide abrir un canal nuevo (un número de WhatsApp para cobranza, un chat en la app, una cuenta en una red social), las preguntas que conviene hacer antes son: ¿quién lo atiende y con qué herramienta?, ¿entra a la misma cola y a la misma bandeja que los demás canales?, ¿con qué dato se identifica al cliente y cómo se une con su ficha?, ¿qué compromiso de respuesta se le promete al cliente y quién lo mide?, ¿qué pasa si el cliente quiere pasar a una llamada? Un canal que se abre sin esas respuestas no agrega una puerta: agrega un laberinto.

Lo que te llevas de este capítulo cabe en una frase: **el canal es la puerta, no la historia**. La conversación pertenece al cliente y viaja con él, de WhatsApp al chat y del chat a la llamada. Para que eso pase hacen falta un enrutador universal que reparta todos los canales con las mismas reglas, una bandeja única para el agente y, sobre todo, un mismo identificador del cliente y del caso en todos los sistemas.

### Pruébate

- **¿Qué diferencia hay entre un centro multicanal y uno omnicanal?**
  Respuesta: En el multicanal la empresa está en muchos canales, pero cada uno tiene su sistema, su equipo y su historial; en el omnicanal todos los canales son puertas a una misma historia del cliente y un mismo enrutador reparte los contactos de todos.
- **¿Por qué un correo puede esperar y un chat no, y cómo lo aprovecha el enrutamiento universal?**
  Respuesta: El chat es de tiempo real: el cliente está mirando la pantalla y se va si nadie contesta. El correo es diferible: el cliente espera la respuesta en horas. El enrutador da prioridad a la voz y al chat, y llena los huecos de los agentes con correos.
- **Si un agente tiene 100 unidades de capacidad, una llamada usa 100 y un chat 30, ¿cuántos chats puede tener abiertos y puede recibir una llamada con uno abierto?**
  Respuesta: Hasta tres chats (90 unidades). Con un solo chat abierto ya no le cabe una llamada de 100 unidades.
- **¿Por qué con tres chats a la vez no hacen falta exactamente un tercio de los agentes?**
  Respuesta: Porque cada chat dura más (el agente reparte su atención), así que la ganancia es menor que tres a uno; además sube la espera del cliente entre respuestas y el riesgo de errores.
- **¿Qué tres cosas debe llevar el contexto cuando un cliente cambia de canal?**
  Respuesta: Quién es, ya verificado; qué quiere, con un resumen de lo hablado; y qué se hizo, con el caso abierto, su estado y los compromisos.
- **¿Qué puede mandar una empresa por WhatsApp fuera de la ventana de 24 horas?**
  Respuesta: Solo mensajes de plantilla aprobados previamente, de marketing, utilidad o autenticación, y a clientes que dieron su permiso.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se mantiene viva una conexión WebSocket cuando hay proxies o balanceadores en el camino que cierran las conexiones inactivas, y para qué sirven los mensajes ping y pong?
   Pista: busca «WebSocket ping pong keepalive idle timeout».
2. ¿Cómo comprueba un servidor de correo que un mensaje que dice venir de un banco viene de verdad de ese banco?
   Pista: busca «SPF, DKIM y DMARC».
3. ¿Qué es el cifrado de extremo a extremo de las aplicaciones de mensajería y qué cambia cuando del otro lado hay una empresa que usa un proveedor?
   Pista: busca «WhatsApp Business cifrado extremo a extremo proveedor».
4. ¿Qué es RCS y por qué se lo presenta como el sucesor del SMS?
   Pista: busca «RCS Business Messaging GSMA».
5. ¿Cómo se identifica a un mismo cliente que escribe desde un número, un correo y un usuario de red social distintos?
   Pista: busca «resolución de identidad del cliente CRM».

### Para saber más

- [Precios y ventana de atención de la plataforma para empresas de WhatsApp (Meta, inglés)](https://developers.facebook.com/docs/whatsapp/pricing) · referencia
- [Pautas de las plantillas de mensajes de WhatsApp (Meta, inglés)](https://developers.facebook.com/docs/whatsapp/message-templates/guidelines) · referencia
- [La API de WebSockets, en MDN](https://developer.mozilla.org/es/docs/Web/API/WebSockets_API) · lectura
- [RFC 6455: The WebSocket Protocol (inglés)](https://www.rfc-editor.org/rfc/rfc6455) · norma
- [Atención al cliente, capítulo 35 de Cómo funciona un telco](https://aaramirez.github.io/telco/35-atencion-al-cliente.html) · lectura
- [Sistemas CRM: tabla de contenido](https://aaramirez.github.io/sistemas-crm/temario.html) · curso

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
