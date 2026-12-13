# Política de privacidad: Audio Agent

**Este texto en español ha sido escrito por una máquina (un modelo de lenguaje) y no ha sido revisado por una persona. La versión en INGLÉS ([privacy-policy.md](privacy-policy.md)) es el original y la que vale; en caso de duda o de diferencia, se aplica el texto en inglés.**

Última actualización: 2026-12-13. English version: [privacy-policy.md](privacy-policy.md).

Audio Agent es un asistente de voz para Android. Pulsas un botón, hablas, y el asistente responde en voz alta y puede ejecutar acciones como música, temporizadores, recordatorios, notas y llamadas. Esta política explica con palabras sencillas qué trata la aplicación, adónde va y cómo lo borras.

## Resumen

- La aplicación **no tiene servidor propio**. El desarrollador no recibe tu voz, tu texto, tus chats ni tus ajustes.
- La aplicación **no tiene cuentas, ni analítica, ni publicidad, ni seguimiento** de ningún tipo.
- Para responderte, la aplicación envía tu **grabación de voz y el texto de tus peticiones** directamente desde tu móvil a los proveedores de IA cuyas claves has introducido (Qwen y DeepSeek). Las claves son tuyas, y también tu acuerdo con esos proveedores. La aplicación no contiene claves propias ni de nadie más: introduces las tuyas en Ajustes > Conexión > Servicios de IA.
- Si añades tú mismo **servidores remotos de herramientas (MCP)**, la aplicación contacta solo con esos servidores, y lo que devuelve un servidor conectado va al modelo de lenguaje indicado arriba (consulta «Servidores remotos de herramientas (MCP)»).
- Todo lo demás (chats, recordatorios, notas, listas de reproducción, ajustes, el registro de eventos) se queda **en tu móvil** hasta que lo borres.

## Qué trata la aplicación y adónde va

### Enviado a los proveedores de IA que elegiste

La aplicación necesita tus propias claves de API para estos servicios; sin ellas no funciona. Habla con los proveedores directamente por HTTPS.

| Qué | Se envía a | Para qué |
|---|---|---|
| Tu grabación de voz (un clip de audio corto; las grabaciones largas, en trozos; en el modo de emisión en directo de la compilación `share`, como una emisión en directo; un clip puede enviarse comprimido, como audio Opus en un archivo Ogg, para que se suba más rápido con una conexión débil) | Reconocimiento de voz de Qwen (Alibaba Cloud Model Studio) | Para convertir la voz en texto |
| Tu grabación de voz, solo si falló el reconocimiento de Qwen y está activada la alternativa opcional (desactivada por defecto; solo la versión que no se distribuye por Google Play; necesita tu clave de DeepSeek) | Reconocimiento de voz de DeepSeek | Para probar un segundo proveedor de reconocimiento como último recurso |
| Una breve pista de reconocimiento (vocabulario), enviada con cada grabación solo a Qwen, no a la alternativa de DeepSeek: consulta las notas de abajo | Reconocimiento de voz de Qwen (Alibaba Cloud Model Studio) | Para que los nombres y los términos se escriban bien |
| El texto de tu petición, los mensajes anteriores del chat que el modelo necesita como contexto, resúmenes breves del chat (hechos con peticiones adicionales en segundo plano al modelo), textos o documentos que adjuntaste o compartiste con la aplicación (consulta «Documentos»), las instrucciones de un chat creado a partir de una plantilla, incluido el texto que escribiste en sus campos (consulta «Plantillas de chat»), y los resultados de las acciones que el asistente ejecutó por ti (consulta «Datos opcionales del dispositivo») | El modelo de lenguaje que seleccionaste: Qwen o DeepSeek | Para escribir la respuesta y decidir qué acción ejecutar |
| El texto de la respuesta que se va a leer en voz alta (en trozos cortos; con la opción «Respuesta en directo», los trozos salen mientras el modelo todavía está escribiendo la respuesta), con la voz y la velocidad de habla que elegiste | Síntesis de voz de Qwen (Alibaba Cloud Model Studio) | Para convertir la respuesta en audio |
| Palabras de búsqueda cortas, cuando pides datos o noticias que necesitan internet | Búsqueda de DeepSeek (con tu clave); para noticias, también Google News (RSS, sin clave) | Para encontrar información actual |
| Un nombre de ciudad o de lugar, cuando preguntas por el tiempo, una ruta o un recordatorio en un lugar | Open-Meteo (geocodificación y previsión) y Photon de Komoot (datos de OpenStreetMap); sin clave | Para encontrar las coordenadas de ese lugar y la previsión |

Notas:

- Los proveedores reciben estas peticiones junto con tu dirección de internet, como cualquier servicio de internet. Lo que un proveedor hace con los datos se rige por los términos y la política de privacidad de ese proveedor, no por esta: Alibaba Cloud (https://www.alibabacloud.com/help/en/legal), DeepSeek (https://www.deepseek.com/), Open-Meteo (https://open-meteo.com/en/terms), Photon de Komoot (https://photon.komoot.io/), Google (https://policies.google.com/privacy). Léelos antes de usar la aplicación.
- Por defecto, una grabación corta sale de tu móvil solo cuando terminas de hablar (botón soltado o pulsado de nuevo). Una grabación larga (unos 22 segundos o más) se corta en una pausa, y los trozos terminados se envían mientras el botón sigue pulsado; solo el último trozo se envía cuando terminas. En Ajustes puedes desactivarlo, de modo que la grabación entera se envía cuando terminas.
- En la compilación `share` también puedes elegir el modo de emisión en directo (desactivado salvo que lo elijas, nunca en la versión de Google Play): el sonido va a un canal en tiempo real del reconocimiento de voz de Qwen durante todo el tiempo que el botón está pulsado. Si la emisión falla, la grabación guardada se reconoce en trozos.
- La aplicación no escucha mientras no grabas. Una grabación se envía solo mientras grabas, al proveedor indicado arriba.
- Pista de reconocimiento: con cada grabación a Qwen, la aplicación envía un texto breve de vocabulario. Contiene una lista fija de términos técnicos (o tu propio texto del archivo de ajustes), palabras en alfabeto latino que ya aparecieron en el chat actual (tomadas de su resumen y de sus últimos 20 mensajes, como máximo unos 300 caracteres), los nombres de artistas que se encuentran en la biblioteca de música de tu móvil (como máximo unos 700 caracteres) y los nombres de los servidores remotos de herramientas que añadiste (consulta «Servidores remotos de herramientas (MCP)»). La alternativa de DeepSeek recibe solo la grabación, sin la pista.
- Alternativa: el reconocimiento de DeepSeek se usa solo en la compilación `share`, solo si lo activaste en Ajustes, solo con tu clave de DeepSeek, solo para los idiomas que lo permiten (inglés y ruso) y solo para una grabación de hasta 120 segundos. Se prueba después de que Qwen haya fallado, y en primer lugar mientras Qwen está marcado como fallido durante un breve tiempo. El reconocimiento termina ahí, antes de consultar al modelo de lenguaje.
- La aplicación nunca envía las coordenadas de tu móvil a ningún proveedor. Un recordatorio en un lugar compara tu posición con un lugar guardado solo en el móvil.

### Datos opcionales del dispositivo que el asistente lee cuando lo pides

Android pide antes tu permiso. Los datos se usan solo cuando pides por voz lo que corresponde. Lo que el asistente lee se pasa al modelo de lenguaje indicado arriba para que pueda responderte.

- **Calendario** (leer y añadir eventos): los eventos del día por el que preguntas se envían al modelo de lenguaje; un evento nuevo se escribe en tu calendario.
- **Contactos**: se usan para encontrar a una persona que nombras y abrir el marcador. El nombre que dijiste y, si coinciden varios contactos, los nombres que coinciden van al modelo de lenguaje. El número de teléfono no se envía: se abre el marcador y tú mismo pulsas llamar.
- **Ubicación**: se usa solo para los recordatorios ligados a un lugar y para «guarda este lugar». La posición se queda en el móvil. En la versión de Google Play, los recordatorios en un lugar funcionan solo mientras la aplicación está abierta en la pantalla.
- **Mensajes (SMS), solo en la versión que no se distribuye por Google Play**: un resumen de los mensajes sin leer, con los dígitos y los códigos ocultos, se envía al modelo de lenguaje cuando lo pides. La versión de Google Play no tiene acceso a tus mensajes.
- **Música en el móvil**: la aplicación lee la lista de archivos de audio de tu móvil para reproducirlos. El nombre de una canción o de una lista de reproducción que dices forma parte de tu petición. Los nombres de los artistas de esta lista también se envían al reconocimiento de voz como parte de la pista (consulta las notas de arriba).

### Guardado solo en tu móvil

Los chats y sus mensajes, las líneas de memoria (consulta «Memoria entre chats»), el audio de las últimas respuestas habladas, las grabaciones de tus últimas peticiones (se conservan las 30 más recientes; las más antiguas se borran automáticamente), los recordatorios, las notas y las listas, los lugares guardados (nombre y coordenadas), las listas de reproducción y el historial de reproducción, los documentos que adjuntaste (consulta «Documentos»), una copia en texto plano de tus chats (el archivo chats.md en el almacenamiento privado de la aplicación, reescrito cuando cambian los chats), los contadores de tokens, los ajustes (entre ellos la voz de cada idioma, la velocidad de habla y los valores que escribiste en los campos de las plantillas de chat), la copia de la plantilla que conserva cada chat de plantilla, la memoria de las plantillas de chat (consulta «Plantillas de chat»), el aviso de una respuesta tardía (consulta «Respuestas tardías»), los perfiles del mando a distancia, la lista de servidores remotos de herramientas que añadiste (con sus claves, consulta «Servidores remotos de herramientas (MCP)») y el registro de eventos. Tus claves de API se guardan en el almacenamiento privado de la aplicación en el móvil. Los datos de la aplicación están excluidos de la copia de seguridad de Android.

El **registro de eventos** es un archivo de texto de diagnóstico en el móvil. Por defecto es breve: anota lo que ocurrió (por ejemplo «petición aceptada, 54 caracteres»), no lo que dijiste, ni nombres ni mensajes de error. Existe un nivel detallado como opción que puedes activar tú mismo para resolver problemas. El registro conserva aproximadamente las últimas 300 líneas y se rota por tamaño. Nunca sale del móvil salvo que pulses «Compartir el registro» y lo envíes tú mismo; ves lo que se envía antes de que vaya a ningún sitio.

Si guardas el audio de un chat en tu biblioteca de música («Guardar el audio de las respuestas como material»), los archivos van a la carpeta Music/AudioAgent de tu móvil. Son archivos normales que se quedan hasta que los borres.

### Memoria entre chats

El asistente puede conservar entre chats datos breves sobre ti, por ejemplo «sabe qué es una clave de firma» o «ya publicó la política de privacidad», para no explicar lo mismo otra vez. Es la función «Memoria», y está **activada por defecto**; puedes desactivarla en Ajustes > Mis datos en el móvil > Memoria o diciendo «desactiva la memoria».

- **Qué contiene.** Líneas de texto breves con tus propias palabras: datos sobre ti, cosas que le dijiste al asistente que sabes o que has hecho, y temas ya tratados. Una línea se crea cuando lo pides («recuerda que ...»), cuando la escribes en la pantalla Memoria, o por el asistente al final de un chat, a partir de lo que **tú** dijiste en ese chat. Las propias respuestas del asistente, los documentos, las páginas web, el contenido de los mensajes y los resultados de las acciones no se usan como fuente.
- **Qué nunca contiene.** Contraseñas, claves y tokens, números de teléfono, de tarjeta y de cuenta, contenido de mensajes, direcciones, y datos de salud, política, religión y dinero, y accesos al lugar de trabajo, operador móvil y país de residencia. La aplicación rechaza esas líneas aunque las pidas. Las líneas sobre tus intereses y habilidades, tu familia y la edad de un hijo, o de dónde eres, pueden conservarse, porque ayudan al asistente a responder a tu nivel; puedes ver, cambiar y borrar cada línea.
- **Dónde está.** Solo en tu móvil, en el almacenamiento privado de la aplicación (excluido de la copia de seguridad de Android).
- **Qué se envía.** Las líneas guardadas forman parte del texto que se envía con tus peticiones al modelo de lenguaje que seleccionaste (Qwen o DeepSeek, consulta arriba), igual que los mensajes anteriores de un chat. Al final de un chat, una petición breve con las líneas numeradas y **tus propios mensajes de ese chat** (sin claves, direcciones de correo, enlaces ni números largos) va al modelo más económico del mismo proveedor para encontrar datos que merezca la pena conservar. Nada va al desarrollador. De la misma manera, una segunda petición breve al final de un chat, solo con **tus propios mensajes** de ese chat (con la misma eliminación de claves, direcciones de correo, enlaces y números largos), pide al modelo más económico hasta dos temas del chat, unas pocas etiquetas y un resumen de una o dos frases de lo que preguntaste; se quedan con el chat en tu móvil, agrupan las líneas de memoria por tema y no se hacen para chats privados ni para chats que solo contienen comandos. Si activas «Chats anteriores por tema en un chat nuevo» (desactivado por defecto), se añaden resúmenes breves de tus chats anteriores y sus números al texto de la primera petición de un chat nuevo, para que el asistente pueda referirse a ellos y abrir uno cuando lo pidas.
- **Tu control.** Ajustes > Mis datos en el móvil > Memoria muestra cada línea; puedes cambiar, borrar o añadir líneas, borrarlas todas y desactivar la función. Por voz: «qué sabes de mí», «olvida el número 3», «olvida todo sobre mí», «desactiva la memoria». Con la memoria desactivada no se envía ni se guarda ninguna línea, y las líneas ya guardadas se quedan en el móvil, sin usarse, hasta que las borres. Borrar los datos o desinstalar la aplicación también las borra.

### Documentos

Puedes adjuntar un texto a un chat (copiado del portapapeles, compartido con la aplicación, o un archivo .txt o .md que eliges con el clip o con «Archivo propio» en el formulario de un chat a partir de una plantilla) y comentarlo con el asistente.

- **Dónde está.** Solo en tu móvil. Un documento se guarda una vez y lo comparten los chats que lo usan. **No se borra cuando se borra un chat**; solo lo borras tú, en Ajustes > Mis datos en el móvil > Documentos.
- **Qué se envía.** Mientras un documento está adjunto a un chat, su contenido va al modelo de lenguaje que seleccionaste (Qwen o DeepSeek) con las peticiones de ese chat. Un documento va entero cuando tiene hasta unos 25.000 tokens y los documentos enteros juntos caben en aproximadamente una cuarta parte de la ventana de contexto del modelo. En caso contrario, el modelo recibe un esquema (títulos de sección, números de línea y resúmenes breves; como máximo cinco esquemas, los demás documentos son una línea cada uno: número, título y tamaño) y el asistente lee el pasaje que necesita con una llamada a una herramienta, que envía ese pasaje al modelo. El texto de un documento se marca como material, no como instrucciones.
- **Pasajes conservados en el chat.** Un pasaje leído de un documento grande se conserva como una entrada oculta en el historial de ese chat (como máximo 3 pasajes y 12.000 caracteres; los más antiguos salen primero) y se envía con las peticiones posteriores de ese chat hasta que se descarta. Quitar el documento del chat, o borrarlo, lo descarta.
- **Resúmenes.** Para un documento que se muestra como esquema, la aplicación hace una petición adicional en segundo plano al modelo de lenguaje (un modelo normal, sin razonamiento, de los que configuraste) con el texto de sus secciones, hasta 60.000 caracteres, para escribir un resumen de una línea de cada sección; lo intenta hasta tres veces. Los resúmenes se guardan con el documento.
- **Quitar.** En Ajustes > Mis datos en el móvil > Documentos borras un documento definitivamente: su texto, sus secciones, sus resúmenes y los pasajes conservados desaparecen. En un chat (el menú del chat, o por voz con confirmación) quitas un documento solo de ese chat; se queda en Ajustes > Mis datos en el móvil > Documentos. El título de un chat que lleva el nombre de un documento, el mensaje «documento adjunto» y las respuestas que lo citan se quedan hasta que borres el chat.

### Plantillas de chat

Una plantilla de chat es un tipo de chat ya preparado con sus propias reglas, por ejemplo una lección de idiomas. La eliges en la pestaña Agente, ajustas sus opciones y el tema en un formulario y empiezas el chat. Una plantilla está hecha solo de archivos de texto; no tiene código de programa.

- **Dónde está.** Las plantillas integradas forman parte de la aplicación. Una plantilla que cargas desde un archivo zip (Ajustes > Mis datos en el móvil > Plantillas de chat > «Cargar desde un archivo») se comprueba y luego se escribe en el almacenamiento privado de tu móvil, solo después de que aceptes una pantalla de consentimiento que muestra lo que la plantilla pide. Los archivos de la plantilla no se envían a ningún sitio. Cada chat creado a partir de una plantilla conserva su propia copia de las instrucciones de la plantilla en el chat, en tu móvil.
- **Parámetros de texto.** Una plantilla puede pedirte que escribas texto en campos, por ejemplo un nombre o una calle. Los valores se guardan solo en tu móvil, en los ajustes de la aplicación, para cada plantilla, hasta que cambies o vacíes un campo o borres los datos de la aplicación. Se escriben en las instrucciones de ese chat y, por tanto, van al modelo de lenguaje que seleccionaste (Qwen o DeepSeek) con las peticiones de ese chat, como cualquier otro texto del chat, y se quedan en la copia de las instrucciones del chat en el móvil hasta que borres el chat. Cada campo puede dejarse vacío; escribe solo lo que estés dispuesto a enviar a ese proveedor. Los valores no se escriben en el registro de eventos (solo el número de campos rellenados).
- **Archivos propios.** Un archivo de texto que adjuntas a un chat nuevo con «Archivo propio» se convierte en un documento, consulta «Documentos».
- **Aislamiento.** Las plantillas integradas no leen ni escriben la memoria general (consulta «Memoria entre chats») y no buscan en otros chats. Una plantilla que lo pide lo dice en la pantalla de consentimiento antes de que la cargues. Un chat creado a partir de una plantilla puede, aun así, encontrarse desde otros chats con la búsqueda en chats anteriores, y entonces se trata como cualquier otro chat.
- **Revisión y memoria de la plantilla.** Cuando terminas una lección (el botón «Terminar y revisar», una frase de la plantilla, o tras un tiempo de inactividad), la aplicación envía los mensajes de ese chat desde la última revisión (hasta 48.000 caracteres) al modelo de lenguaje que seleccionaste en una sola petición, para escribir una revisión que se guarda como un mensaje del chat. A partir de esa revisión, la aplicación guarda elementos breves sobre tus errores más frecuentes (frases, palabras, gramática) en una memoria separada de esa plantilla, solo en tu móvil. Los más frecuentes se añaden a las instrucciones de los siguientes chats de la misma plantilla y, por tanto, van al modelo de lenguaje con sus peticiones. En Ajustes > Mis datos en el móvil > Plantillas de chat ves esos elementos con sus recuentos y puedes borrar cualquiera. Borrar un chat o una plantilla no los borra; borrarlos, o borrar los datos de la aplicación, sí.
- **Voz, velocidad e idiomas.** Una plantilla puede fijar una velocidad de habla y los idiomas de los comandos y de las respuestas. Son ajustes del móvil; la velocidad de habla y el idioma de la voz van a la síntesis de voz junto con el texto (consulta la tabla de arriba).

### Respuestas tardías

Si una respuesta llega después del límite de espera que elegiste (Ajustes > Voz y sonido > Sonidos y vibración), la aplicación no la lee en voz alta por sí sola. Muestra una notificación «Respuestas tardías» con el título del chat y el principio de la respuesta, marcada como privada para que Android pueda ocultar su contenido en la pantalla de bloqueo según tus ajustes, y marca la respuesta en el chat como no reproducida. La notificación se crea en tu móvil; no envía nada a ningún sitio.

### Servidores remotos de herramientas (MCP)

En Ajustes > Conexión > «Servidores MCP» puedes añadir servidores remotos de herramientas (el Model Context Protocol), por ejemplo un servidor con tu propio archivo de grabaciones y transcripciones. **Solo tú añades servidores**, y la aplicación contacta solo con los servidores que añadiste.

- **Qué introduces y dónde se guarda.** Un nombre, una dirección, una clave y una descripción breve. Se guardan solo en tu móvil, en un archivo del almacenamiento privado de la aplicación. La aplicación **no cifra este archivo** en esta versión. La lista no forma parte de ninguna exportación que haga la aplicación, está excluida de la copia de seguridad de Android y nunca se escribe en el registro de eventos. «Borrar servidor» elimina la entrada junto con su clave.
- **Cuándo contacta la aplicación con un servidor.** Cuando pulsas «Comprobar», cuando conectas el servicio a un chat, y más tarde en ese chat, cuando el asistente necesita las herramientas del servicio o llama a una. Un servidor que no has comprobado ni conectado a un chat no recibe contacto. Cada petición lleva tu clave a ese servidor, para que el servidor sepa quién pregunta.
- **Qué va al servidor.** Los argumentos de cada llamada (por ejemplo palabras de búsqueda o un identificador), que el modelo de lenguaje rellena a partir de tu petición, y la clave. Tu grabación de voz y tu chat en su conjunto no se envían al servidor.
- **Qué va al modelo de lenguaje.** Mientras un servicio está conectado a un chat, los nombres, las descripciones y los parámetros de sus herramientas y los resultados de sus llamadas (por ejemplo el texto de la transcripción de una llamada, como máximo 12.000 caracteres por resultado) se envían al modelo de lenguaje que seleccionaste (Qwen o DeepSeek) como parte de tu petición, como cualquier otro resultado de una herramienta. Cuando preguntas qué servicios tienes, los nombres y las descripciones breves de los servicios que añadiste también se envían allí. Los nombres de los servidores que añadiste también se envían al reconocimiento de voz de Qwen como pista de vocabulario, para que se escriban como los configuraste. Un servicio funciona solo en el chat al que lo conectaste.
- **Qué se queda en el móvil.** El chat conserva tus preguntas y las respuestas del asistente, que pueden citar o resumir lo que devolvió el servicio; los resultados en bruto de las llamadas no se guardan como mensajes aparte. Las peticiones posteriores del mismo chat envían esos mensajes anteriores al modelo de lenguaje, como en cualquier chat. El hecho de que un servicio esté conectado a un chat (su nombre y la hora) se guarda con el chat, y borrar el chat lo borra.
- **El registro.** El registro de eventos breve anota recuentos y una palabra sencilla como «conectado» o «clave rechazada», nunca la dirección, la clave, los argumentos de las herramientas ni los resultados. El nivel detallado, que activas tú mismo, muestra también el nombre del servidor y la primera parte de los argumentos y de los resultados, pero sigue sin mostrar nunca la dirección ni la clave.
- **El operador del servidor es una parte aparte.** Lo que un servidor hace con tus peticiones y con la clave se rige por su operador y por los términos y la política de privacidad de ese operador, no por esta. Añade solo servidores en los que confíes.

### Denunciar una respuesta

El menú de pulsación larga de una respuesta del asistente tiene «Denunciar esta respuesta». Construye un texto a partir de esa respuesta (y, si marcas la casilla, de tu pregunta anterior), la versión de la aplicación y el nombre del modelo, y te lo muestra. Solo cuando pulsas Enviar va a tu aplicación de correo o al menú de compartir de Android, y tú eliges el destinatario. La aplicación no envía nada por sí sola.

## El servicio de accesibilidad

Audio Agent usa la función de accesibilidad de Android para recibir las pulsaciones de tu mando a distancia, las teclas de un teclado y el botón de accesibilidad de la pantalla. Esto te permite controlar la música y preguntar al asistente sin tocar la pantalla, también con la pantalla apagada o con otra aplicación abierta. Está pensado para personas que no pueden usar con facilidad una pantalla táctil, como las personas ciegas o con baja visión y las personas con un uso limitado de las manos, y para el uso con manos libres.

No lee la pantalla, ni otras aplicaciones, ni lo que escribes. No toca, no escribe ni cambia nada por ti. No recoge tus pulsaciones de teclas ni las envía a ningún sitio: solo las teclas de los dispositivos que configuraste en la aplicación desencadenan acciones; todas las demás teclas se ignoran. Antes de que se abran los ajustes de accesibilidad de Android, la aplicación muestra una explicación a pantalla completa y pide tu consentimiento. Puedes desactivar el permiso en cualquier momento en los ajustes de accesibilidad de Android y retirar tu consentimiento en la aplicación.

## Permisos y para qué

| Permiso | Para qué |
|---|---|
| Micrófono | Grabar tu petición, solo mientras grabas. Una notificación indica que la aplicación está lista; el micrófono se usa solo durante una grabación. |
| Internet | Llegar a los proveedores indicados arriba y a los servidores remotos de herramientas que añadas. |
| Estado de la red | Escribir el tipo y la calidad de la conexión (por ejemplo móvil o Wi-Fi, velocidad estimada) en el registro de eventos local, para averiguar por qué se detiene una respuesta. Sin nombres ni direcciones de red. |
| Notificaciones | La notificación del servicio en ejecución, los recordatorios y el reproductor, y el aviso de que una respuesta tardía está lista (Android 13 y posteriores piden este permiso). |
| Calendario, Contactos, Ubicación | Las funciones opcionales de arriba, solo cuando lo pides. |
| Música y archivos de audio | Reproducir tu música. |
| Bluetooth | Usar unos auriculares Bluetooth conectados para grabar y para el sonido. |
| Teléfono | Solo si activas «Leer la señal móvil para la reserva» en Ajustes (desactivado por defecto; Android te lo pide entonces). La aplicación lee el nivel de señal (de 0 a 4) y el tipo de la red móvil (por ejemplo 4G o 5G) para decidir cuánto de una respuesta hablada retener con una conexión débil, y los escribe en el registro de eventos local. No lee tu número de teléfono, las llamadas, el identificador de celda ni el operador. Nada de esto sale del móvil. |
| Servicio en primer plano, bloqueo de activación, vibración | Mantener la aplicación lista para el mando mientras la pantalla está apagada, reproducir música y lanzar a su hora los recordatorios y los temporizadores. |

## Cuánto tiempo se conservan los datos y cómo borrarlos

- El desarrollador no tiene ninguno de tus datos, así que no hay nada que borrar en un servidor. Los proveedores conservan los datos según sus propias reglas; consulta sus políticas y tus cuentas con ellos.
- Borra chats, notas, recordatorios, listas de reproducción, lugares guardados y líneas de memoria dentro de la aplicación (Ajustes > Mis datos en el móvil > Memoria, o por voz). Los errores que recuerda una plantilla de chat se borran en Ajustes > Mis datos en el móvil > Plantillas de chat; el texto que escribiste en los campos de una plantilla se sustituye cambiando o vaciando el campo. Un chat borrado se queda en la papelera 7 días (puedes restaurarlo) y después se elimina definitivamente. Los documentos se borran en Ajustes > Mis datos en el móvil > Documentos (borrar un chat no borra sus documentos; borrar un documento elimina su texto, sus secciones, sus resúmenes y los pasajes que el asistente conservó de él, mientras que el título de un chat que lleva su nombre, el mensaje «documento adjunto» y las respuestas que lo citan se quedan en los chats hasta que borres esos chats). Quitar un documento de un chat, en el menú del chat o por voz, no borra el documento.
- Borrar todo lo que guarda la aplicación: Ajustes de Android > Aplicaciones > Audio Agent > Almacenamiento > Borrar datos, o desinstalar la aplicación. Los archivos que guardaste en Music/AudioAgent son aparte; bórralos en tu gestor de archivos.
- Revocar un permiso en cualquier momento en Ajustes de Android > Aplicaciones > Audio Agent > Permisos.
- Para dejar de usar un proveedor, borra su clave en la aplicación y revoca la clave en la consola del proveedor.
- Para dejar de usar un servidor remoto de herramientas, desactívalo o pulsa «Borrar servidor» en Ajustes > Conexión > «Servidores MCP» y revoca su clave con el operador del servidor. La copia de tus peticiones que tiene el propio servidor la borra su operador, no la aplicación.

## Menores

La aplicación no está dirigida a menores de 13 años ni está pensada para que la usen. No recoge a sabiendas sus datos. La aplicación no tiene cuentas y el desarrollador no tiene servidor, así que no hay nada que un padre o una madre pueda pedir al desarrollador; un padre o una madre puede borrar los datos del móvil como se describe arriba.

## Seguridad

Todo el tráfico hacia los proveedores usa HTTPS. Para los servidores remotos de herramientas, la pantalla de Ajustes pide una dirección https (el http simple se acepta solo para un servidor de tu propia red). Tus claves, incluidas las claves de los servidores remotos de herramientas, se quedan en el almacenamiento privado de la aplicación y no se escriben en el registro de eventos; la aplicación no cifra además las claves de los servidores remotos de herramientas. No se vende nada ni se comparte con anunciantes.

## Cambios en esta política

Cuando la aplicación cambia lo que trata, esta política se actualiza y cambia la fecha de «Última actualización». La versión vigente es la que está en la dirección enlazada desde la aplicación (Ajustes > Ayuda y comandos de voz > Política de privacidad).

## Contacto

Preguntas sobre esta política: nn.popov@gmail.com.
