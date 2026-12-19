# Comandos de voz de Audio Agent

> El texto en español de esta página lo ha escrito una máquina (un modelo de lenguaje) y no lo ha revisado ninguna persona. Las funciones de voz en español son nuevas y están en fase alfa: las ha comprobado un modelo, pero ningún hablante nativo las ha probado con una voz real.

Esta página responde a una pregunta: qué puedes decir. Las frases son ejemplos, importa más el sentido que las palabras exactas. Si una frase no está en la lista, pruébala igualmente: el modelo de IA entiende el lenguaje libre.

[[toc]]

## Cómo funcionan los comandos {#how}

Hay dos caminos. En cada grupo de abajo se indica cuál siguen sus frases.

**Se ejecuta al instante, sin el modelo.** El móvil reconoce por sí mismo las frases cortas y las ejecuta en una fracción de segundo. La frase entera tiene que encajar. La grabación puede durar como mucho unos 4,5 segundos o tener como mucho 8 palabras. Las palabras "por favor" y las muletillas como "venga", "vale", "oye" o "pues" no se cuentan, estén donde estén en la frase. Los acentos son opcionales: "que hora es" funciona igual que "qué hora es". Se usa la forma de tú ("pon", "salta", "sube"), con unas pocas formas de vosotros, y se aceptan algunas palabras latinoamericanas inofensivas ("súbele", "regresa", "celular", "computadora"); las respuestas siguen en español de España. Si el móvil no reconoce una frase como comando (es más larga, está formulada de otra manera o lleva una corrección), no se pierde nada: pasa sola al modelo de IA (LLM), que atiende la petición.

**A través del modelo.** Todo lo demás lo entiende el modelo de IA. Acepta formulaciones libres, frases largas y correcciones sobre la marcha, por ejemplo: "pon un temporizador de diez, no, mejor de quince minutos". La respuesta tarda unos segundos.

Las frases que se ejecutan al instante solo funcionan en tus idiomas de comandos: Ajustes, Idiomas, "Idioma de los comandos de voz" (por defecto "Como el idioma de la interfaz") y, si eliges uno, "Segundo idioma de comandos". Hay comandos en inglés, ruso, alemán y español. El español es nuevo y no lo ha revisado ninguna persona; el ucraniano es solo un idioma de la interfaz y no tiene comandos de voz. Una frase en otro idioma va al modelo, y la respuesta llega en el idioma de tu frase (inglés, ruso, alemán o español). Una frase que mezcla dos idiomas también va al modelo.

**Intercambios de servicio.** Las peticiones breves como el tiempo, la hora, el temporizador, los recordatorios, la música y el manejo de chats se marcan como comandos. No pasan al resumen ni a la memoria del chat y se borran al cabo de un día. Para conservar un intercambio así en el chat, añade a la frase "y guarda esto en el chat". En el chat de la pantalla, un intercambio de comandos o de música ocupa una sola línea; púlsala para desplegarlo.

## Chats y memoria {#chats}

### Chat nuevo y chat anterior

**Se ejecuta al instante, sin el modelo.**
- "Nuevo chat." "Abre un chat nuevo."
- "Nuevo chat, cuéntame algo sobre Kafka." La pregunta va directa al chat nuevo, por larga que sea.
- "Chat anterior." "Vuelve al último chat." La aplicación lo abre y dice su nombre.
- "Lee los temas de los últimos chats." "Cuáles fueron mis últimos chats." Lee cinco títulos.
- "Guarda el audio del chat como material."

### Buscar un chat y buscar en chats anteriores

**A través del modelo.**
- "Busca el chat sobre Kafka." Después, "abre el chat" y su nombre.
- "¿Qué decidimos sobre la clave de firma?" "¿En qué chat hablé de Docker?" La búsqueda mira tus propias palabras, los títulos de los chats y los resúmenes breves, no las respuestas del asistente. Lee hasta tres resultados de una vez y hasta 15 en total. La respuesta empieza con la cantidad y después lee cada resultado por orden, con la fecha y el tema; un chat cuyo título contiene tu palabra va primero. Si no se encuentra nada, la aplicación lo dice en una frase: reformula la pregunta o indica la fecha.
- "Separa el chat, las últimas tres preguntas a uno nuevo." "Separa el chat a partir de donde hablamos de Docker."

**Justo después de una búsqueda, sin el modelo.** "Más", "los resultados anteriores" y "lee los resultados otra vez" solo funcionan justo después de una búsqueda, durante un máximo de 10 minutos y mientras no digas otra cosa.
- "Dame más resultados." "Más." Lee los tres siguientes.
- "Los resultados anteriores." Una página atrás.
- "Lee los resultados otra vez." La misma página de nuevo.
- "Abre el segundo." Abre el chat de entre los que se acaban de leer.
- La lista encontrada se conserva hasta tu siguiente búsqueda (como máximo una hora, solo en la memoria de trabajo), también después de abrir un chat o preguntar otra cosa. ¿Has abierto el chat equivocado? Pídele al modelo "ve al segundo resultado de la búsqueda" y se abrirá sin buscar de nuevo. "Más" y "los resultados anteriores" siguen funcionando solo en los primeros 10 minutos y mientras no hayas dicho otra cosa.

### Cambio de tema

**Se ejecuta al instante, sin el modelo.** Cuando la conversación se desvía a otro tema, el asistente ofrece una vez abrir un chat nuevo. Acepta con "sí, abre un chat nuevo" o "de acuerdo". Un simple "sí" no basta. Responde poco después de la oferta.

### Memoria sobre ti

**A través del modelo.**
- "Recuerda que ya he publicado la política de privacidad." "No me expliques más qué es Docker."
- "Olvida el número 3." "Olvida que conozco la política de privacidad."
- "Olvida todo sobre mí." "Olvida todo sobre los coches." La aplicación pregunta antes: responde "sí, borrar" o "no". Un simple "sí" no borra nada.
- "¿Qué sabes de mí sobre coches?" Lee solo ese tema.
- "Desactiva la memoria." "Activa la memoria."

**Se ejecuta al instante, sin el modelo.**
- "¿Qué sabes de mí?" "¿Qué hay en tu memoria?" Lee la lista con números.

### Borrar un chat

**A través del modelo.**
- "Borra este chat." Solo el chat abierto. La aplicación pregunta antes: responde "sí, borrar" o "no".
- "Restaura el chat." Recupera el último chat borrado. Un chat borrado permanece 7 días en la papelera.

### Documentos y servicios conectados

**A través del modelo.**
- Si hay un documento adjunto al chat: "¿En qué apartado se habla del cargo duplicado?" "¿Qué dice el quinto capítulo?"
- "¿Qué documentos tiene este chat?" Los nombra con números y tamaños.
- "Quita el documento 2 del chat." La aplicación nombra el documento y espera un "sí" o un "no" (aquí basta un "sí" sencillo). Solo se quita de este chat y se queda en el móvil; por voz no se puede borrar del todo (eso se hace en Ajustes, Documentos).
- Después de separar un chat, la aplicación puede preguntar si quieres adjuntar los documentos anteriores al chat nuevo: responde "sí" o "no".
- Servicios MCP que hayas añadido en Ajustes: "¿Qué servicios hay conectados?" "Conecta el servicio de transcripción." "Desconecta el servicio de transcripción." "Desconecta todos los servicios."

## Clases y chats de plantilla {#templates}

En un chat creado a partir de una plantilla de chat (consulta la [guía](../../guide/es/), "Plantillas de chat") hay menos comandos que en un chat normal: solo los permanentes y los grupos que la plantilla permite. Las frases de un grupo que la plantilla no permite no se ejecutan: oirás que no está disponible aquí.

Las frases valen en los idiomas de comandos de la plantilla (la pantalla de carga los indica). Una plantilla sin idioma indicado mantiene tus idiomas de comandos, y entonces valen las frases de esta página.

**Se ejecuta al instante, sin el modelo.**
- Siempre dentro de una clase: "nuevo chat", "chat anterior", "lee los temas de los últimos chats", "repite", "lee la respuesta anterior", "salta la respuesta", "para", "voy a reformular la pregunta", "sube el volumen", "baja el volumen", "habla más despacio", "habla más rápido", además de sí o no a una pregunta de la aplicación.

**En una clase en vivo** (compilación completa, una plantilla que permite En vivo; consulta la guía, «Clase en vivo»). La tecla de hablar sujeta el micrófono: mantén pulsada y habla, suelta para oír la respuesta. «Para» (el botón de parar) termina la clase, «repite» (el botón de repetir) reproduce de nuevo la última respuesta, «nuevo chat» la termina y abre un chat nuevo. En una clase en vivo no se lee ningún comando de voz, porque todo lo que dices va a la clase; por eso «habla más despacio» y «habla más rápido» no funcionan allí: usa el botón de velocidad.

**A través del modelo.** Todo lo demás que la plantilla permita, por ejemplo la música en una plantilla con el grupo Música. El modelo sabe que el resto no está disponible aquí.

## La respuesta {#answer}

**Se ejecuta al instante, sin el modelo.**
- "Más detallado." "Con más detalle." Para todo el chat. "Más corto." "Más breve." "Sé breve."
- "Repite." "Dilo otra vez." Repite la última respuesta.
- "Lee la respuesta anterior." Si lo repites, retrocede una respuesta más.
- "Retrocede 2 respuestas." El número, en cifra o en palabra. Se reproduce el audio guardado del chat abierto; si el audio de una respuesta ya no está, la aplicación lo dice.
- "Salta la respuesta." "Deja de leer." "Siguiente respuesta." Interrumpe la respuesta que se está leyendo y sigue la siguiente.
- "Para." "Detente." "Alto." "Basta." "Silencio." "Cállate." "Stop." "Para todo." "Apaga el sonido." "Detén la reproducción." Detienen todo lo que suena: la respuesta y la música. La cola de música se conserva. Hay varias formas porque durante las pruebas la palabra suelta "pausa" se oyó mal.
- "Voy a reformular la pregunta." "Pregunto otra vez." Borra la última pregunta con su respuesta para que puedas preguntar de nuevo.
- "Cambia a Qwen." "Usa DeepSeek." "Cambia al modelo de razonamiento." El modelo de este chat.
- "Habla más despacio." "Habla más rápido." Cambia un paso la velocidad de voz del chat abierto. También valen "lee" y "háblame" en lugar de "habla". Las palabras sueltas "despacio" y "rápido" van al modelo.
- Una grabación que empieza con una palabra de parada y una pausa, por ejemplo "para, cuéntame qué tiempo hace", interrumpe al instante la respuesta que se está leyendo, y el resto de la frase se ejecuta una vez.

## Música {#music}

Los archivos de música tienen que estar en el móvil, en una tarjeta SD o en una unidad USB. La música de una tarjeta o de una unidad se encuentra y se reproduce como la del almacenamiento del móvil, y el nombre de una carpeta de la tarjeta sirve para buscar ("pon" y el nombre de la carpeta).

### Elegir y formar una cola

**A través del modelo.**
- "Pon Metallica." "Pon Los Van Van." Di "toda la lista" o "una selección" para formar una cola por artista.
- "Pon en aleatorio."
- "Añade Metallica a la cola." "Añade la lista de reproducción Road a la cola." La música no se interrumpe.
- "Pon la quinta canción."
- "¿Qué escuché ayer?" "Pon lo que escuché esta mañana."

**Se ejecuta al instante, sin el modelo.**
- "Restaura la cola anterior." Si una cola se sustituyó por otra, la antigua se conserva.

### Control del reproductor

**Se ejecuta al instante, sin el modelo.**
- "Siguiente canción." "Salta esta canción." "Otra canción."
- "Canción anterior." "Vuelve a la anterior."
- "Pausa." "Pon pausa." "Pon la música en pausa." "Haz una pausa." "Dale a pausa."
- "Reanuda." "Continúa reproduciendo." "Quita la pausa."
- "Para la música." "Apaga el reproductor." "Música fuera." La cola, la canción y el punto se conservan: "reanuda" sigue desde el mismo punto.
- "Pon música." Solo funciona si hay una cola.
- "Vacía la cola." Es el único comando de voz que vacía la cola. En la pestaña Música, "Vaciar" hace lo mismo.
- "Avanza 30 segundos." "Retrocede 10 segundos." "Adelanta medio minuto."
- "¿Qué suena?" "¿Cómo se llama esta canción?"
- "Sube el volumen." "Más alto." "Baja el volumen." "Más bajo." "Volumen al 50 por ciento." "Volumen máximo." "Volumen mínimo."

### Listas de reproducción

**A través del modelo.**
- "Guarda esto como lista de reproducción Road."
- "Pon la lista de reproducción Road." "¿Qué listas de reproducción tengo?"
- "Borra la lista de reproducción Road." La aplicación pide confirmación: responde "sí, borrar" o "no". Borrar un recordatorio o un lugar guardado pregunta igual.

## Hora, temporizador, recordatorios, calendario {#time}

### Hora y temporizador

**Se ejecuta al instante, sin el modelo.** Si dices la frase en la forma habitual.
- "¿Qué hora es?" "Dime la hora."
- "Pon un temporizador de cinco minutos." "Temporizador de media hora."
- "¿Cuánto queda del temporizador?" "Cancela el temporizador."

**A través del modelo.** Cualquier otra formulación y las correcciones, por ejemplo: "pon un temporizador de diez, no, mejor de quince minutos".

### Recordatorios y despertador

**A través del modelo.**
- "Recuérdame mañana a las diez que llame al banco."
- "Recuérdame cuando esté en el supermercado que compre leche." Un recordatorio por lugar.
- "¿Qué recordatorios tengo?" "Borra el recordatorio del banco."
- "Despiértame a las siete y media."

### Calendario

**A través del modelo.**
- "¿Qué tengo mañana en el calendario?"
- "Pon una reunión el viernes a las tres de la tarde." Di "marca el evento como libre" si quieres que ese tiempo siga libre.

## Mensajes, llamadas, rutas, notas, tiempo y noticias {#more}

Todo lo de esta sección va **a través del modelo**.

### Mensajes (SMS)

- "Lee mis mensajes sin leer."
- "¿Qué SMS han llegado de Correos?" "Mis mensajes de los últimos tres días."
- "Lee el último mensaje." "Los últimos tres mensajes." "El último de SEUR."
- "Lee el mensaje 4." "Léelo otra vez."

Los números de teléfono, los códigos, los enlaces y las cifras largas se ocultan en el móvil antes de que el texto llegue al modelo.

### Llamadas y rutas

- "Llama a mamá." "Marca el número de Iván." Se abre el teclado de marcación; la llamada la pulsas tú.
- "Llévame a casa." "Traza una ruta al trabajo." "¿Cómo llego a pie a la estación?" Se abren los mapas.
- "Recuerda este lugar como casa del pueblo." "¿Qué lugares tengo?" "Borra el lugar casa del pueblo."

### Notas y listas

- "Añade leche a la lista de la compra." "Apunta: llamar al banco."
- "¿Qué hay en la lista de la compra?" "Tacha la leche de la lista." "Vacía la lista de la compra."

### Tiempo y noticias

- "¿Qué tiempo hace en Madrid?"
- "Busca noticias sobre ..." La búsqueda en la web funciona con una clave de DeepSeek.

## Lo que no es un comando {#not}

- "Más" pasa por los resultados de la búsqueda solo justo después de una búsqueda. En cualquier otro momento, una frase así va al modelo.
- "Para" y "repite" sin la palabra "resultados" conservan su sentido habitual: detener todo, repetir la respuesta. No pasan por los resultados de la búsqueda.
- Las palabras sueltas "continúa" y "sigue" no son comandos instantáneos. Di "siguiente canción" o "reanuda". Tampoco lo es "atrás" solo: di "canción anterior" o "los resultados anteriores".
- Una frase con una palabra de más o con el nombre de una canción ("siguiente canción Metallica") va al modelo. También una frase de más de 8 palabras cuando la grabación dura además más de 4,5 segundos.
- La palabra "llame" en un recordatorio ("recuérdame mañana que llame al banco") nunca inicia una llamada de teléfono.

Si el móvil no reconoce un comando, no se pierde nada: la frase va al modelo, que casi siempre se las arregla.

La guía completa: [guía](../../guide/es/).
