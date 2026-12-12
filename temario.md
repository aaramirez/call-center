---
titulo: "Tabla de contenido"
curso: "Cómo funciona un call center"
url: https://aaramirez.github.io/call-center/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
