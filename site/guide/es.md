# Guía de usuario: Audio Agent

> Esta guía es para la versión alfa. Alfa significa temprana y experimental. Las pantallas, los nombres de los botones y los menús pueden cambiar de una compilación a otra, y algo de lo que se dice aquí puede que ya no coincida con lo que ves. En ese caso, fíate de las palabras de tu pantalla y de la ayuda de la aplicación, y cuéntanoslo (consulta «Dónde informar de los problemas», al final).

> El texto en español de esta página lo ha escrito una máquina (un modelo de lenguaje) y no lo ha revisado ninguna persona. Las funciones de voz en español son nuevas y están en fase alfa, así que alguna formulación puede sonar rara o no encajar del todo. Si ves un error o algo que suene raro, escríbenos a [[contact]]: toda corrección es bienvenida.

Esta guía está escrita para quien empieza. Usa palabras sencillas y pasos cortos. Está pensada para que sirva también a personas ciegas o con baja visión: cada paso es texto y no hace falta ninguna imagen. Usa los encabezados de tu lector de pantalla para saltar de una parte a otra.

Audio Agent es un asistente de voz para un móvil Android, hecho sobre todo para personas ciegas o con baja visión y para personas con un uso limitado de las manos. Pulsas un botón, hablas y sueltas. Te responde en voz alta.

La idea principal es la conversación larga. Un chat dura muchos turnos, conserva el contexto de lo que se ha dicho antes, y puedes volver a él más tarde, encontrarlo por su tema, adjuntarle un documento y hablar del documento con la voz. Consulta «Conversaciones largas y documentos». Los comandos cortos (música, temporizadores, recordatorios, notas, calendario, tiempo, llamadas, rutas) son una segunda parte, de apoyo: se ejecutan al instante, en el mismo chat.

Con un solo botón basta para todo. Un mando (llavero) con varios botones solo te ahorra palabras y agiliza las acciones de rutina: parar, repetir, saltar y chat nuevo tienen cada uno su propio botón. Casi todo lo que hace un botón se puede hacer también con un solo botón y tu voz.

[[toc]]

## Qué necesitas {#need}

Necesitas cuatro cosas.

1. Un móvil Android con Android [[androidmin]] o posterior.
2. Una conexión a internet (wifi o datos móviles). La aplicación envía tu voz y tus peticiones por internet para que las entiendan y las respondan.
3. Una clave de Qwen. Es obligatoria. Sin ella la aplicación no puede ni oírte ni hablar.
4. Una clave de DeepSeek. Es opcional. Añade más modelos de respuesta. La aplicación funciona solo con la clave de Qwen.

**¿Qué es una clave?** Una clave es un texto largo y secreto, como una contraseña. Permite que la aplicación use un servicio de IA en tu nombre. La clave la creas tú mismo en tu propia cuenta del servicio. Con la aplicación no se entregan claves. Mantén tus claves en privado: no las publiques en chats ni en capturas de pantalla.

**¿Cuesta dinero?** Los servicios (Alibaba Cloud Model Studio para Qwen, y DeepSeek) los gestionan otras empresas. Pueden cobrarte por el uso. Los precios y las ofertas gratuitas cambian y dependen de tu cuenta y de tu región. La factura la envía el proveedor, no este proyecto. Antes de un uso intenso, mira la página de precios actual del proveedor y fija un límite de gasto si el proveedor lo ofrece.

**¿Dónde consigo las claves?** La aplicación tiene un botón para esto: Ajustes, luego Servicios de IA, luego «Cómo conseguir las claves». Muestra los pasos y abre las páginas del propio proveedor. La dirección del servicio de un proveedor puede variar según la región, así que sigue la guía de la aplicación en lugar de copiar direcciones de otro sitio.

## Instalar paso a paso {#install}

La aplicación no está en Google Play. La instalas desde un archivo, un APK.

1. En tu móvil, abre la página de inicio de esta web y usa el botón de descarga. El archivo se guarda en Descargas.
2. Abre el archivo. Puedes hacerlo desde el aviso de descarga del navegador o desde la aplicación Archivos.
3. Android puede decir que tu navegador o tu gestor de archivos no tiene permiso para instalar aplicaciones. Elige la opción de permitirlo desde este origen y vuelve atrás. Es un permiso único para esa aplicación.
4. Android Play Protect puede avisar de que la aplicación es desconocida o no está comprobada. Es normal en una aplicación de fuera de Google Play. Lee el aviso. Si aceptas el riesgo, toca «Más detalles» y después «Instalar de todos modos». Si la instalación está bloqueada y no aparece esa opción, consulta abajo «Si la instalación se bloquea».
5. Espera a que diga «Aplicación instalada» y elige Abrir. En el móvil la aplicación puede llamarse «Audio Agent» o «Audio Agent POC».

### Si la instalación se bloquea

Los nombres de los menús dependen de tu versión de Android y del fabricante del móvil (en Samsung, de la versión de One UI). Si un nombre de los de abajo no está en tu pantalla, busca uno parecido.

**Play Protect dice «Bloqueada por Play Protect» o que la aplicación es desconocida.**
- Toca «Más detalles» y después «Instalar de todos modos». El enlace puede estar debajo del texto: desplázate hacia abajo.
- Si no aparece esa opción, puedes desactivar Play Protect un momento. Abre Google Play, toca tu foto de perfil, después Play Protect, después el icono del engranaje y desactiva «Analizar aplicaciones con Play Protect». Instala la aplicación. Después vuelve a activar el ajuste. No lo dejes desactivado.

**Samsung: Auto Blocker.** Auto Blocker bloquea las instalaciones que no vienen de las tiendas de aplicaciones. Está en Ajustes, luego Seguridad y privacidad, luego Auto Blocker; el nombre y el lugar cambian según la versión de One UI. Desactívalo para la instalación y vuelve a activarlo después. También puede salir la pregunta única de si permites instalar desde este origen (tu navegador o Mis archivos): permítelo, como en el paso 3.

**«Aplicación no instalada» o un conflicto de paquetes.** Normalmente significa que en el móvil ya hay otra compilación con el mismo nombre pero con otra firma, por ejemplo una de prueba. Hay que desinstalar primero la antigua, y sus datos se van con ella: chats, notas, recordatorios, listas de reproducción, ajustes y claves. La única exportación que describe esta guía es «Exportar todo» para los perfiles del mando (Ajustes, Mando y teclado); aquí no se describe ninguna copia de seguridad de los chats. Si los datos de esa compilación te importan, no desinstales todavía: guarda lo que puedas, apunta tus claves de API en otro sitio y pregúntanos antes (consulta «Dónde informar de los problemas»). Desinstala solo cuando estés seguro.

**Comprobar el archivo.** La página de descarga y la lista de versiones muestran el SHA-256 de cada compilación. Para compararlo, calcula el SHA-256 del archivo descargado (en un ordenador: «certutil -hashfile archivo SHA256» en Windows, «sha256sum archivo» en Linux, «shasum -a 256 archivo» en Mac) y compáralo carácter por carácter con el valor de la página. Si no coinciden, borra el archivo y descárgalo de nuevo.

**Con TalkBack.** El botón «Instalar de todos modos» está debajo de «Más detalles». Explora la pantalla con el tacto o desliza a la derecha hasta oírlo. En los ajustes de Samsung puedes buscar un ajuste por su nombre con el campo de búsqueda de arriba. Después de instalar, vuelve a activar lo que hayas desactivado.
### Primer inicio y permisos

La primera pantalla explica dos permisos. Permítelos.
- El micrófono, para oírte.
- Las notificaciones, para mostrar una notificación con botones mientras la aplicación está lista.

Los demás permisos (contactos, mensajes, calendario, ubicación, archivos de música) se piden más tarde, la primera vez que un comando los necesita. Cada vez la aplicación te explica por qué. Puedes rechazarlos y permitirlos después. También se pueden permitir todos juntos en la pestaña Ajustes, en la tarjeta Preparación, con el botón «Permitirlos ahora».

La tarjeta Preparación, arriba en la pestaña Ajustes, es una lista de comprobación («N de M listos», con la primera cosa que arreglar). Dice qué está listo y qué necesita atención. Cuando todo lo obligatorio está hecho, se reduce a una línea: «Preparación: todo listo». Vuelve a ella siempre que algo no funcione.

### Acceso a los botones para mandos y teclados

Este permiso solo hace falta si quieres usar un mando o un teclado. Puedes saltártelo y usar el botón de la pantalla.

Android lo llama servicio de accesibilidad. En la aplicación se llama «Permitir el acceso a los botones». Para qué hace falta: la aplicación tiene que enterarse de cuándo pulsas un botón de tu mando o de tu teclado, también con la pantalla apagada o con otra aplicación abierta.

Lo que la aplicación no hace con él:
- No lee la pantalla, ni otras aplicaciones, ni lo que escribes.
- No toca, no escribe ni cambia nada por ti.
- No recoge ni envía tus pulsaciones de teclas. Solo las teclas de los dispositivos que has configurado activan acciones. Todas las demás se ignoran.

Para activarlo:
1. Abre Ajustes, luego Cómo iniciar la grabación, luego Mando y teclado. Toca «Permitir el acceso a los botones».
2. Una pantalla completa explica para qué sirve el permiso y qué no hace. Léela. Elige «Aceptar y continuar», o «Ahora no» para dejarlo desactivado. Si eliges «Ahora no», la aplicación sigue funcionando con el botón de la pantalla y con la notificación.
3. Android abre sus ajustes de accesibilidad. La aplicación tiene allí dos servicios; activa «Mando y teclas». Confirma si Android te lo pide.
4. Vuelve a la aplicación. La página dice «Permitido».

Puedes desactivarlo en cualquier momento en los ajustes de accesibilidad de Android. Tras actualizar la aplicación, Android a veces lo desactiva: consulta «Cuando algo no funciona».

### Opcional: el botón de encendido

Puedes iniciar una grabación con una pulsación larga del botón de encendido. Esto sustituye a Gemini en ese gesto. Tiene dos pasos.
1. En la aplicación: Ajustes, luego Cómo iniciar la grabación, luego Botón de encendido. Elige «Hacer que sea el asistente» (Paso 1: haz de Audio Agent la aplicación de asistente).
2. En Android: configura la pulsación larga del botón de encendido para el asistente digital. En los Pixel está en Ajustes, Sistema, Gestos, Mantener pulsado el botón de encendido. En otros móviles el menú puede tener otro nombre. La aplicación no puede comprobar este paso, así que lo marcas tú mismo con «He hecho el paso 2».

Después, una pulsación larga inicia una grabación y una segunda pulsación larga la envía. Para recuperar Gemini, cambia la aplicación de asistente digital predeterminada en los ajustes de Android.

## Introducir las claves {#keys}

1. Abre la pestaña Ajustes y entra en Servicios de IA (las páginas de Qwen y de DeepSeek).
2. Consigue tus claves con el botón de la aplicación «Cómo conseguir las claves» (consulta «Qué necesitas»).
3. En los campos de Qwen introduce la dirección del servidor y la clave. Hacen falta las dos. La aplicación no adivina la dirección, porque depende de tu región y de tu cuenta. La guía de la aplicación te dice dónde encontrarla.
4. DeepSeek es opcional. Si lo usas, rellena los tres campos de DeepSeek (dirección del servidor, modelo de respuestas y clave) o deja los tres vacíos.
5. Toca «Mostrar la clave» para ver lo que has pegado. Toca «Guardar».
6. Toca «Comprobar» (o «Comprobar todos» en la página Servicios de IA). La aplicación envía una petición mínima de prueba a cada servicio y dice el resultado con palabras, por ejemplo «funciona», «clave rechazada (401)», «pago o saldo (402)» o «no se encuentra la dirección o no hay internet». Un servicio que has dejado vacío no se comprueba.

Si la comprobación de Qwen dice «funciona», ya puedes hablar.

### Dónde está cada cosa en Ajustes

La pestaña Ajustes se abre con una lista de seis grupos: Conexión (Servicios de IA, Servidores MCP, Uso de tokens), Cómo iniciar la grabación (el botón de grabar de la aplicación, el botón flotante y la notificación, el botón de encendido, el mando y el teclado, la pantalla negra para conducir), Voz y sonido (Voz y respuestas, Sonidos y vibración), General (Idiomas, Pantalla, Lugares guardados), Mis datos en el móvil (Memoria, Documentos, Plantillas de chat) y Ayuda (Ayuda y comandos de voz, Informar de un problema, Acerca de). Cada fila muestra su valor actual. La flecha de arriba y Atrás suben un nivel. Si sales de un formulario con cambios sin guardar, la aplicación pregunta «¿Guardar los cambios?».

## Tu primera conversación {#first}

1. Abre la pestaña Agente.
2. Mantén pulsado el botón ancho de grabar, que dice «mantén y habla». Sigue pulsando mientras hablas.
3. Di algo corto, por ejemplo «qué hora es» o «pon un temporizador de un minuto».
4. Suelta. La aplicación envía tus palabras y la respuesta se lee en voz alta. El texto también aparece en el chat.

**Respuesta corta o larga.** Una respuesta corta es rápida. Una respuesta larga es más detallada. En el mando hay dos botones de grabar para esto. Para el botón de la pantalla, la notificación y el botón de encendido, lo eliges en Ajustes, Cómo iniciar la grabación, en la página de ese botón («Longitud de la respuesta»: Corta o Detallada). También puedes decir «más detallado» o «más corto» en cualquier momento.

Botones bajo el chat:
- Parar / reproducir: pausa la respuesta hablada y la reanuda desde el mismo punto. Cuando nada está en pausa, reproduce la última respuesta.
- Repetir: reproduce otra vez la última respuesta. Púlsalo de nuevo en menos de 3 segundos para la respuesta anterior, y así sucesivamente. Manténlo pulsado para retroceder 15 segundos dentro de la respuesta.
- Saltar la respuesta: corta la respuesta que se está leyendo y pasa a la siguiente. Manténlo pulsado para avanzar 15 segundos.
- Reformular: borra del chat tu última pregunta y su respuesta, para que puedas grabar la pregunta otra vez.
- Modelo: cambia el modelo de IA. Normalmente no lo necesitas.

Un mensaje del asistente también tiene un pequeño botón de reproducir («Reproducir esta respuesta»), mientras su sonido siga en el móvil. Reproduce ese mensaje al instante.

Para que el chat sea corto de leer, un intercambio que fue un comando o trató de música se muestra en una sola línea, por ejemplo «Comando» o «Música» y el principio de tu frase. Tócala para abrirla, y toca un mensaje abierto para cerrarlo de nuevo. El último intercambio se queda abierto hasta que le sigue otro.

Arriba en la pestaña Agente hay botones con iconos (un lector de pantalla lee sus nombres): «Chats», «Nuevo» y «Chat a partir de una plantilla» (consulta «Plantillas de chat»), y en un chat abierto también el velocímetro «Velocidad de la voz», el clip «Añadir documento», el botón de los servicios MCP y, en un chat a partir de una plantilla, «Terminar y revisar». Mientras una petición no tiene respuesta, bajo el último mensaje está la línea «Trabajando…».

Para empezar una conversación nueva, di «nuevo chat».

### Idiomas

- Las pantallas están en inglés, ruso, alemán, español o ucraniano: como el móvil, o como se elija en Ajustes, Idiomas.
- La voz (comandos, frases habladas, ayuda) funciona en inglés, ruso, alemán y español. El alemán y el español son nuevos y no los ha revisado todavía ninguna persona.
- El ucraniano es solo la interfaz. La aplicación no entiende ni habla ucraniano, porque el proveedor de voz no lo admite. Con la pantalla en ucraniano, las frases habladas y la ayuda están en ruso.
- En la misma página (Ajustes, Idiomas) eliges «Idioma de los comandos de voz» (por defecto «Como el idioma de la interfaz»; ruso cuando la pantalla está en ucraniano) y, si quieres, «Segundo idioma de comandos». Los comandos cortos se ejecutan al instante solo en estos idiomas. Una frase en otro idioma va al modelo de IA.

## Control con las manos libres {#hands-free}

Puedes usar el asistente sin tocar la pantalla.

### Mando Bluetooth o teclado

Solo funcionan los botones que se comportan como un teclado o un mando de juegos (Bluetooth o USB). Los pulsadores de domótica que necesitan su propia central no funcionan. Empareja primero el mando en los ajustes de Bluetooth de Android.

La aplicación trae perfiles ya hechos, y puedes crear los tuyos para cualquier mando. Como ejemplo, aquí está el perfil hecho para un mando concreto, el 8BitDo Micro (tu mando puede tener otros botones; consulta «Configurar tus propios botones»):
- Mantén el botón derecho A y habla: grabar, respuesta corta.
- Mantén el botón de arriba X y habla: grabar, respuesta larga.
- Botón de abajo B: parar.
- Botón izquierdo Y: repetir la última respuesta.
- Menos: canción anterior. Más: canción siguiente.
- Corazón: cambiar de modelo. Estrella: chat nuevo.
- R1: desbloquear.

No necesitas un mando con muchos botones. Los botones solo sustituyen a los comandos hablados: en lugar de decir «para» o «repite», pulsas un botón. La mayor parte de la lista de arriba también se puede decir, y con un solo botón (consulta «Un solo botón») puedes hacer lo mismo con la voz.

Algunas acciones más no están en ningún perfil hecho, y puedes asignarlas tú a un botón: «Atrás 15 s (respuesta)» y «Adelante 15 s (respuesta)» saltan dentro de la respuesta hablada; «Confirmar (sí a la pregunta de borrar)» y «Cancelar (no a la pregunta de borrar)» responden a la pregunta que hace la aplicación antes de borrar algo.

El mando se bloquea solo tras 15 segundos sin pulsaciones, para evitar pulsaciones accidentales en el bolsillo. Pulsa R1 para desbloquearlo. Si la pantalla del móvil está apagada, la primera pulsación de R1 solo enciende la pantalla. Pulsa R1 una segunda vez. Es normal.

También hay un perfil hecho para un teclado (teclas F7 a F12). Por ejemplo, mantén F9 para hablar y pulsa F8 para parar.

### Configurar tus propios botones

Abre Ajustes, luego Cómo iniciar la grabación, luego Mando y teclado. Mientras esta página está abierta, pulsar un botón solo muestra lo que hace, así que puedes explorar sin riesgo.

Para añadir o cambiar un botón, usa «Aprender un botón». Tiene tres pasos.
1. Pulsa el botón del mando en menos de 10 segundos. El volumen, el encendido y algunas otras teclas son de Android y no se pueden usar.
2. Elige qué debe hacer, por ejemplo grabar, parar, repetir, canción siguiente, pausa o chat nuevo.
3. Elige el gesto.

Gestos que puedes usar: toque, mantener, doble toque, doble toque y mantener, triple toque, triple toque y mantener. Un botón puede hacer varias cosas con gestos distintos. La aplicación te avisa cuando una combinación hace que una pulsación espere una tercera parte de segundo, para poder distinguir un toque simple de un doble toque.

El primer cambio en un perfil hecho guarda tu propia copia. También puedes tener varios mandos, cada uno con su perfil. «Exportar todo» guarda en un archivo una copia de seguridad de tus perfiles. Guárdala: al desinstalar la aplicación se borran.

### Un solo botón

Si solo puedes pulsar un botón o un pulsador, hazlo tu botón de grabar. Elige la acción «Grabar, respuesta larga» (o «Grabar, respuesta corta») para el gesto Toque. Entonces el primer toque inicia la grabación y el siguiente la envía. Puedes añadir el gesto Doble toque para Parar en el mismo botón. En la misma página puedes poner el bloqueo del mando en Desactivado, así no necesitas un botón de desbloqueo.

### El botón de la pantalla y la notificación

- La notificación tiene los botones Grabar, Parar y Chat nuevo. Un toque en Grabar inicia una grabación, el siguiente la envía.
- El botón flotante de grabar: en los ajustes de Android, Accesibilidad, busca «Botón flotante de grabación», y activa el botón y su acceso directo. Entonces un toque en el botón flotante funciona como el botón Grabar: toca para empezar, toca para enviar, toca mientras habla para parar. Es un servicio propio, aparte de «Mando y teclas»: quitar el botón desactiva solo el botón, y el mando sigue funcionando. Si usabas el botón flotante antes de la versión 0.2.0-alpha.7, activa este servicio nuevo una vez. Ajustes, Cómo iniciar la grabación, Botón flotante y notificación indica si está activado y tiene un enlace a los ajustes de accesos directos de Android.

### El botón de encendido

Consulta «Opcional: el botón de encendido» más arriba.

## Qué puedes decir y qué puedes pulsar {#say}

Hay dos clases de control, y la segunda es opcional.
- Comandos de voz: simplemente los dices. No hay nada que configurar. Puedes hablar con normalidad, las palabras exactas no importan mucho. Usa inglés, ruso, alemán o español; los comandos cortos se ejecutan al instante solo en tus idiomas de comandos (consulta «Idiomas»).
- Botones: acciones que puedes asignar a un botón de un mando, a una tecla del teclado o al botón de la pantalla. Puedes asignarlas o no. Cada una tiene también una frase hablada o un botón en la pantalla, así que un botón y tu voz bastan.

Los comandos cortos como pausa, siguiente canción o la hora se ejecutan al instante, sin el modelo de IA. Una frase cuenta como corta cuando la grabación dura hasta unos 4,5 segundos o tiene como mucho 8 palabras, y la frase entera coincide con un comando. Un temporizador dicho de otra manera, o con una corrección («pon un temporizador de diez, no, mejor de quince minutos»), pasa por el modelo. Justo después de buscar en chats anteriores, también se ejecutan al instante frases cortas como «más», «los resultados anteriores», «lee los resultados otra vez» y «abre el segundo». Las peticiones cortas como el tiempo, la hora o un temporizador se marcan como comandos y se borran del chat al cabo de un día. Para conservar una, añade «y guarda esto en el chat». Una frase que el móvil no reconoce como comando no se pierde: pasa sola al modelo de IA (LLM). Estas peticiones tardan unos segundos.

La página [Comandos de voz](../../commands/es/) enumera cada grupo de comandos e indica cuáles se ejecutan al instante y cuáles pasan por el modelo.

- Comandos de voz (se dicen)
  - Chats largos y documentos
    - «Nuevo chat.» «Nuevo chat, cuéntame algo sobre el tiempo.»
    - «Chat anterior.» «Lee los temas de los últimos chats.»
    - «Busca el chat sobre Kafka.» Después, «abre el chat» y su nombre.
    - «Separa el chat, las últimas tres preguntas a uno nuevo.»
    - Con un documento adjunto: «¿En qué apartado se habla del cargo duplicado?» «¿Qué dice el quinto capítulo?»
    - «¿Qué documentos tiene este chat?» «Quita el documento 2 del chat.»
  - La respuesta
    - «Más detallado.» «Más corto.» «Repite.»
    - «Habla más despacio.» «Habla más rápido.» (la velocidad del chat abierto, un paso)
    - «Lee la respuesta anterior.» «Retrocede 2 respuestas.»
    - «Salta la respuesta.» «Voy a reformular la pregunta.»
  - Música (los archivos de música tienen que estar en el móvil, en una tarjeta SD o en una unidad USB)
    - «Pon (nombre del artista).» «Pon el álbum ...» «Pon la canción ...»
    - «Pausa», «siguiente canción», «canción anterior», «qué suena».
    - «Sube el volumen», «baja el volumen», «volumen al 50 por ciento».
    - La música de una tarjeta SD o de una unidad USB se encuentra y se reproduce como la del almacenamiento del móvil. En la pestaña Música, Carpetas empieza con una lista de almacenamientos cuando hay más de uno. «Actualizar la biblioteca de música» está en Ajustes, Ayuda, Acerca de.
    - En la pestaña Música, mantén pulsado Anterior o Siguiente para ir 10 segundos atrás o adelante en la canción.
    - «Guarda esto como lista de reproducción ...» «Pon la lista de reproducción ...»
  - Hora y recordatorios
    - «¿Qué hora es?»
    - «Pon un temporizador de cinco minutos.» «¿Cuánto queda del temporizador?» «Cancela el temporizador.»
    - «Recuérdame mañana a las diez que llame al banco.» «¿Qué recordatorios tengo?»
  - Notas y calendario
    - «Añade leche a la lista de la compra.» «Apunta: llamar al banco.» «¿Qué hay en la lista de la compra?»
    - «¿Qué tengo mañana en el calendario?» «Pon una reunión el viernes a las tres de la tarde.»
  - Tiempo, llamadas y rutas
    - «¿Qué tiempo hace en Madrid?»
    - «Llama a mamá.» La aplicación encuentra el contacto y abre el teclado de marcación. La llamada la pulsas tú.
    - «Llévame a casa.» «Traza una ruta al trabajo.» Se abre la aplicación de mapas.
  - Ayuda
    - «¿Qué sabes hacer?» «Ayuda sobre música.» (o sobre otro tema)
- Botones (puedes asignarlos a un botón, o no)
  - Grabar, respuesta corta: mantén y habla
  - Grabar, respuesta larga: mantén y habla. O, con un solo botón, un toque inicia y el siguiente envía
  - Parar todo
  - Repetir la última respuesta
  - Saltar la respuesta que se está leyendo
  - Reformular la última pregunta
  - Pausar y reanudar la voz
  - Música: canción anterior, canción siguiente, pausa, retroceder y avanzar 10 segundos
  - Cambiar el modelo de IA
  - Chat nuevo
  - Desbloquear el mando

Cada botón puede tener hasta seis acciones: toque, mantener, doble toque, doble toque y mantener, triple toque, triple toque y mantener. Consulta «Configurar tus propios botones».

## Conversaciones largas y documentos {#chats}

Esta es la parte principal de Audio Agent. No se olvida después de cada respuesta. Todo lo que dices va a un chat. El chat continúa a lo largo de muchos turnos y conserva su contexto, así que puedes hacer una pregunta de seguimiento sin repetirte. Puedes hablar de un mismo tema durante una hora, irte y volver mañana al mismo chat.

Cómo se mantiene manejable un chat larguísimo: el asistente no tiene que releerlo todo cada vez. Los turnos más antiguos se pliegan en un breve resumen continuo que se actualiza mientras hablas, y los turnos más recientes se conservan completos. Así el chat puede seguir mucho tiempo.

Lo que puedes hacer con los chats largos:
- tener muchos chats, cada uno sobre su propio tema;
- volver al chat anterior, oír los temas de los últimos chats o encontrar un chat antiguo por una palabra de su tema;
- adjuntar un documento largo a un chat y hablar de él con la voz;
- dividir un chat en dos cuando el tema se ha desviado, o empezar un chat nuevo desde cualquier mensaje de la pantalla;
- copiar el resumen breve de un chat o el chat entero.

### Empezar un chat y seguir hablando

1. Di «nuevo chat». Puedes hacer una pregunta en el mismo aliento: «nuevo chat, cuéntame algo sobre el tiempo». El botón de la estrella del mando y el botón «Chat nuevo» de la notificación también inician un chat nuevo.
2. Haz tu pregunta como de costumbre.
3. Sigue hablando. Cada pregunta nueva va al mismo chat abierto, y el asistente recuerda lo que se ha dicho antes. No hace falta decir «nuevo chat» otra vez.
4. Si te desvías a otro tema, el asistente puede ofrecerte, una sola vez, al final de una respuesta, abrir un chat nuevo. Para aceptar, di «sí, abre un chat nuevo» o «de acuerdo». Un simple «sí» no basta.

### Adjuntar un documento y preguntar por él

Puedes adjuntar un documento de texto a un chat y hablar de él con la voz. Funcionan el texto plano y Markdown (archivos .txt y .md). Un documento puede ser larguísimo: la aplicación conserva hasta unos 200 000 caracteres, y el resto se corta.

1. En un chat abierto, toca el clip «Añadir documento» y elige «Desde el portapapeles» (copia antes el texto), «Desde documentos existentes» (uno que ya está en el móvil) o «Desde un archivo» (.txt o .md). Al pegar o elegir un archivo puedes ponerle un nombre al documento; déjalo vacío para un nombre automático. También puedes mantener pulsado un chat en la lista y elegir «Pegar documento del portapapeles».
2. O, en otra aplicación, usa Compartir y elige Audio Agent. Funciona con texto y con archivos .txt y .md. La aplicación pide un nombre y si quieres añadirlo al chat actual o a uno nuevo.
3. Pregunta por él con la voz: «¿en qué apartado se habla del cargo duplicado?», «¿qué dice el quinto capítulo?».
4. Un documento de hasta unos 25 000 tokens (unos 70 000 caracteres) va entero al modelo, y las respuestas sobre él son las más precisas; varios documentos de un mismo chat se reparten este espacio. Uno más grande se entrega como un esquema con un breve resumen de cada sección, y el asistente lee las partes que necesita, así que las respuestas son menos precisas. Los comandos escritos dentro de un documento no se ejecutan.

### Tus documentos

Un documento se guarda una vez en el móvil, y varios chats pueden compartirlo. Un chat con documentos tiene en la lista de chats una marca de clip con su número.

- Un chat nuevo ramificado desde un mensaje recibe los documentos adjuntados hasta ese mensaje. Una división recibe los documentos adjuntados en el punto de división o después, y pregunta una vez si quieres adjuntar también los anteriores al chat nuevo: responde «sí» o «no».
- Borrar un chat no borra sus documentos.
- Para quitar un documento de un chat: mantén pulsado el chat, elige «Documentos» y luego «Quitar de este chat». Con la voz, en el chat abierto: «¿qué documentos tiene este chat?», «quita el documento 2 del chat» (la aplicación lo nombra y espera tu «sí» o tu «no»).
- Ajustes, Documentos enumera todos los documentos, con «Renombrar» y «Borrar documento». Un documento solo se borra definitivamente allí.

### Encontrar un chat antiguo y empezar otro

- «Chat anterior» vuelve al chat que tenías antes.
- «Lee los temas de los últimos chats» lee la lista en voz alta.
- «Busca el chat sobre Kafka» busca por tema en tus chats anteriores. Después di «abre el chat» y su nombre.
- «Separa el chat, las últimas tres preguntas a uno nuevo» traslada el final de una conversación a un chat nuevo.

En la pantalla: toca un chat de la lista para abrirlo. Mantén pulsado un chat para copiar su resumen, copiar el chat entero, borrarlo o pegar un documento. Mantén pulsado un mensaje y elige empezar un chat nuevo desde ahí («Ramificar desde aquí»); la ramificación se hace en la pantalla.

También puedes borrar el chat abierto con la voz: «borra este chat». La aplicación pregunta antes; responde «sí, borrar» o «no». Un chat borrado se queda 7 días en la papelera: di «restaura el chat», o usa la línea «Papelera» al final de la lista de chats.

### Un chat nuevo tras una pausa

En Ajustes, Memoria hay dos filas: «Chat nuevo tras una pausa» (Nunca, 30 minutos, 2 horas o 6 horas; por defecto, Nunca) y «Chat nuevo de lección tras una pausa» (Nunca, 15 minutos, 30 minutos, 1 hora o 2 horas; por defecto, 30 minutos). Cuando el chat abierto lleva en silencio más tiempo que lo elegido, tu siguiente petición va a un chat nuevo y el anterior queda en la lista. Antes, la aplicación lo dice con sus propias palabras («Chat nuevo: la pausa fue de unas 2 horas.» o «Chat nuevo: la lección ha terminado.»), sin nombrar el chat anterior. Un chat que abres a mano desde la lista cuenta su pausa desde el momento en que lo abres, y una lección terminada que abres a mano continúa en ese chat. El título que la aplicación da a un chat al cerrarlo son ahora unas pocas palabras que nombran el tema; un título que pusiste tú nunca se cambia.

### Memoria

El asistente puede guardar entre chats datos breves sobre ti. En Ajustes, Memoria aparecen por temas; puedes cambiarlos o borrarlos, o desactivar la memoria. Con la voz: «qué sabes de mí», «olvida todo sobre los coches». Mantén pulsado un chat y elige «Temas…» para ver o fijar sus temas. La opción «Chats anteriores por tema en un chat nuevo» está desactivada por defecto.

### Ajustes de voz y de respuestas

Ajustes, luego Voz y respuestas. Se abre con una elección entre velocidad y coste:
- Más rápido: reconocimiento en directo, respuesta y voz en directo. La espera más corta, el coste más alto.
- Equilibrado: reconocimiento por partes, respuesta y voz en directo.
- Más barato: la grabación entera se reconoce después de que sueltes, sin respuesta en directo. El coste más bajo.

Si cambias un ajuste en la página «Detallado», la elección pasa a decir «Ajustes personalizados». Una actualización no activa nada por ti.

Bajo el encabezado «Voz» eliges una voz para cada idioma de la voz sintética (también voces masculinas) y la «Velocidad de la voz» para las respuestas del chat, de 0,7 a 1,3. Las frases cortas propias de la aplicación mantienen una velocidad normal. Un cambio se aplica desde la siguiente respuesta. En un chat abierto, el botón del velocímetro de la fila superior fija la velocidad solo de ese chat, y con la voz puedes decir «habla más despacio» o «habla más rápido» para moverla un paso. El modelo de voz anterior tiene una sola voz y no tiene velocidad: elige el modelo más nuevo en «Detallado».

La respuesta en directo está en la página «Detallado», bajo el encabezado «Respuesta», el interruptor «Respuesta en directo». Está desactivado por defecto y funciona con el modelo de voz más nuevo. Una respuesta larga empieza entonces a sonar a los pocos segundos, mientras todavía se está escribiendo. Parar, una grabación nueva, «Saltar la respuesta» y la pausa funcionan como antes, y «Repetir» reproduce la respuesta guardada. Si el audio llega más despacio de lo que se reproduce, el reproductor espera una reserva de unos segundos («Reserva de voz cuando el audio llega despacio», activada por defecto) y el chat muestra «Esperando la voz…».

La página «Detallado» contiene también:
- «Reconocimiento de voz»: en directo (la espera más corta, cuesta unas 2,6 veces más), por partes (predeterminado) o grabación entera. Desde la alfa 9 el reconocimiento usa los modelos más nuevos de Qwen audio 3.1 (`qwen-audio-3.1-asr-flash` para una grabación entera y para las partes, `qwen-audio-3.1-asr-flash-streaming` para la emisión en directo). Una grabación sin voz da un texto vacío y no un error. El audio va al mismo servicio (Alibaba Cloud) que antes. Los modelos anteriores se pueden elegir todavía con una línea del archivo de ajustes; no hay pantalla para ello;
- «Si falla el reconocimiento de Qwen, usar DeepSeek» (desactivado por defecto; necesita la clave de DeepSeek; la grabación va entonces a DeepSeek);
- «Grabación más larga»: 2 (predeterminado), 5, 10 o 15 minutos; 4 como máximo para una grabación entera;
- «Búsquedas web por petición»: 3 (predeterminado), 5, 7 o 10;
- el modelo con el que responde Qwen;
- «Respuestas habladas guardadas»: cuántas de las últimas respuestas habladas se quedan en el móvil para poder oírlas otra vez (50 por defecto).

### Espera, respuestas tardías y conexiones débiles

- Mientras una petición espera su respuesta, suenan señales suaves. Se detienen después de un límite, 30 segundos por defecto (Ajustes, Sonidos y vibración, «Detener las señales después de»: 15 s, 30 s, 1 min, 2 min o sin límite). No suenan señales mientras suena música. Pasado el límite, la aplicación avisa una vez de que la respuesta se retrasa.
- Una respuesta tardía no se lee por sí sola. Una notificación con vibración te avisa, y el chat marca el mensaje como no reproducido («● sin reproducir»). Toca la notificación para abrir el chat y oírlo. En Android 13 y posteriores esto necesita el permiso de notificaciones que la aplicación pide en el primer inicio.
- «Parar / reproducir», Pausa o «Saltar la respuesta», pulsados cuando no suena nada y hay una petición esperando, silencian las señales de espera. La petición sigue su curso.
- Con una conexión móvil débil, la grabación se envía comprimida (unas 12 veces más pequeña). Cuando la subida es lenta, el chat muestra una línea: «La voz se está subiendo despacio…».

## Plantillas de chat {#templates}

Una plantilla de chat es una clase de chat ya preparada, con sus propias reglas. Un buen ejemplo es una clase de idiomas: el asistente dirige la sesión, hace un papel, te hace preguntas, corrige tus errores y, al final, los repasa. Una plantilla es solo un conjunto de archivos de texto, es decir, datos. No contiene código de programa y no puede ejecutar nada en tu móvil.

### Dónde está en la aplicación

- En la pestaña Agente, el botón con icono «Chat a partir de una plantilla» de la fila superior, junto a «Chats» y «Nuevo». Si hay una plantilla en el móvil, abre la elección de plantilla. Si no hay ninguna, abre Ajustes, Plantillas de chat.
- En Ajustes, en el grupo «Mis datos en el móvil», la fila «Plantillas de chat». Allí ves las plantillas, lo que recuerda cada una, y cargas una plantilla desde un archivo.

### Qué trae esta compilación alfa

Esta compilación trae estas plantillas incorporadas: «English for work» y «English for daily routine» (temas de frases, palabras y conversación, nivel de A1 a C1; las dos pueden ir como clase en vivo, consulta más abajo), «Spanish: deliveries and returns» para practicar español de España, y «Test plain» para probar la función. Los títulos de las plantillas son datos de cada una y por ahora están en inglés. Las compilaciones hechas para las tiendas de aplicaciones no traen ninguna plantilla incorporada: allí cargas una desde un archivo (consulta más abajo).

### Empezar un chat a partir de una plantilla

1. Toca «Chat a partir de una plantilla» y elige una plantilla («Elige una plantilla»).
2. Se abre un formulario. Se construye a partir de la plantilla; sus campos se enumeran abajo.
3. Toca «Empezar». Se abre el chat, marcado con el nombre de la plantilla («Plantilla: ...»).

El formulario puede tener:
- opciones, por ejemplo el nivel o el modo de la clase;
- campos de texto que pide la plantilla, como tu nombre de pila o tu calle. Lo que escribes se queda en el móvil y se rellena de nuevo la próxima vez. También se escribe en las instrucciones de ese chat, así que va al servicio de IA junto con tus peticiones. Escribe solo lo que aceptes enviar;
- «Velocidad de la voz»: «Como en Ajustes» o una velocidad de 0,7 a 1,3. Una plantilla puede sugerir una;
- «Elige un tema»: un tema de la plantilla, o «Sin tema»;
- «Archivo propio»: tus propios archivos .txt o .md para la clase, solos o con un tema.

### Hablar en la clase

Pulsa el botón de grabar y habla como en cualquier chat. La plantilla le dice al asistente cómo dirigir la clase, por ejemplo hacer una sola pregunta cada vez y corregir una sola cosa cada vez. Una plantilla también puede fijar su propio idioma para los comandos de voz y para las respuestas; entonces sustituye a tu elección en sus chats, y la pantalla de carga te lo dice.

Dentro de una clase siempre funcionan unos pocos comandos permanentes, sin el modelo de IA. Funcionan en los idiomas de comandos de la plantilla (la pantalla de carga los indica): la plantilla en español de esta compilación admite frases en español, y una plantilla que no indica idioma mantiene tus propios idiomas de comandos. Los comandos permanentes son, por ejemplo: «nuevo chat», «chat anterior», «repite», «salta la respuesta», «sube el volumen», «baja el volumen», «habla más despacio», «habla más rápido» y «para». Los demás comandos (música, temporizadores, notas, etc.) funcionan solo si la plantilla los permite. Si no, oyes que no está disponible aquí y la petición no se ejecuta. Para preguntar otra cosa, abre un chat normal con el botón «Nuevo» de la pestaña Agente.

### Clase en vivo: habla y oye la respuesta con la voz

Esto solo existe en la compilación completa (share) y solo para las plantillas que lo permiten: «English for work» y «English for daily routine». El modelo de una clase en vivo te escucha y responde con la voz, corrige un solo error cada vez (lo cita y da la frase corregida) y hace la pregunta siguiente.

1. Al empezar el chat, elige «Respuesta: En vivo (conversación de voz)» en el formulario (por defecto es «Normal»). En un chat que ya está abierto, el botón «Modo de voz en vivo», el primer icono del grupo de la derecha de la fila superior, activa y desactiva el modo en vivo; el cambio espera a que termine una respuesta hablada.
2. Todavía no hay nada conectado. La conexión se abre en tu primera pulsación de la tecla de hablar. Mantén pulsada la tecla y habla, y suéltala para oír la respuesta. El micrófono está abierto solo mientras mantienes la tecla. Si pulsas la tecla mientras el modelo habla, lo cortas, y lo que digas es tu respuesta. El botón de grabar muestra que el micrófono está abierto.
3. «Para» termina la clase; el chat se queda y se puede leer. «Repite» reproduce de nuevo la última respuesta. «Nuevo chat» termina la clase y abre un chat nuevo. Los comandos «habla más despacio» y «habla más rápido» no funcionan en una clase en vivo, porque el micrófono es suyo; usa el botón de velocidad del chat.

Tu voz va a Alibaba Cloud (Qwen realtime) mientras mantienes la tecla, y la aplicación guarda el texto de la clase, no el audio (consulta la política de privacidad). Una clase en vivo cuesta unos 3 céntimos de dólar por cada 10 minutos según nuestra medición. Todavía no tiene límite de duración: páralo cuando termines. Si se corta la red, oyes una frase corta y la clase termina; los turnos hechos hasta ese momento se quedan en el chat.

### Terminar la clase y la revisión

Una plantilla que tiene revisión se puede terminar de tres maneras:
- con la voz. Di la frase de la plantilla (en la plantilla en español: «terminar la lección», «terminar la clase» o «fin de la lección»; en la clase de prueba y en la plantilla en inglés: «finish the lesson» o «end the lesson»);
- con el botón «Terminar y revisar» de la fila superior del chat abierto;
- por sí sola: tras un tiempo de inactividad (60 minutos por defecto) la aplicación hace la revisión en silencio, mientras está en marcha.

La revisión se escribe en el chat («Revisión: ...») y se lee en voz alta (la ejecución silenciosa tras un tiempo de inactividad no la lee). Abarca solo lo que se ha dicho desde la revisión anterior. Tras la frase de voz se abre un chat normal nuevo y vacío, y la clase se queda en la lista. El botón deja la clase abierta. Cuando no hay nada nuevo, la aplicación dice «No hay nada nuevo que revisar».

### La memoria de los errores

Una plantilla puede llevar su propia memoria de tus errores. Al final de una revisión, la aplicación añade lo que ha encontrado y cuenta las repeticiones. El siguiente chat de la misma plantilla empieza con los más frecuentes. Para verlos, abre Ajustes, Plantillas de chat y toca la plantilla. Puedes borrar un elemento («Borrar elemento»); es el único cambio posible. Los elementos se conservan cuando borras un chat o la plantilla.

Esta memoria es propia de la plantilla. Un chat a partir de una plantilla no lee la memoria general del asistente ni escribe en ella, y no busca en tus otros chats, salvo que la plantilla lo pida y tú lo hayas aceptado al cargarla. La clase misma aparece en la lista de chats como cualquier chat, marcada con «Plantilla: ...». Si en otro chat pides que la busque o la abra, el asistente dice que es una clase, nunca la abre por sí solo y te pide que elijas.

### Cargar una plantilla desde un archivo zip

1. Abre Ajustes, Plantillas de chat, y toca «Cargar desde un archivo». Elige un archivo .zip que contenga la plantilla: un archivo manifest.json y los archivos de texto (.md) que nombra.
2. La aplicación comprueba el archivo y muestra «¿Cargar esta plantilla?» con el título, la versión y lo que pide la plantilla: la memoria general (no se usa, la lee, le añade datos), tus otros chats (se consultan o no), los grupos de comandos que recibiría además de los permanentes (parar, chat nuevo, repetir, volumen, ayuda) y los idiomas de comandos de voz y de respuestas que fija. Si ya hay una plantilla con el mismo identificador, se te avisa de que sus archivos se reemplazan, mientras que sus chats y lo que recuerda se quedan.
3. Toca «Cargar» (o «Reemplazar»), o sal. No se escribe nada antes de que aceptes.
4. Un archivo incorrecto se rechaza con el motivo en «Plantilla no cargada»: por ejemplo, el archivo pesa más de 1 MB, descomprimido pesa más de 5 MB, un archivo del interior pesa más de 256 KB, tiene más de 100 archivos, no es un zip legible o tiene una ruta insegura, tiene archivos que no son .json ni .md, un archivo no es texto simple, falta manifest.json, o la plantilla misma es incorrecta (el mensaje dice qué).
5. Para quitar una plantilla que cargaste, ábrela en Ajustes, Plantillas de chat y toca «Borrar plantilla». Sus chats siguen funcionando, y lo que recuerda se queda en el móvil.

Carga solo plantillas de personas de confianza. Una plantilla no puede ejecutar código, pero su texto dirige al asistente.

## Lugares guardados, temas y la pantalla negra {#places}

**Lugares guardados.** En Ajustes, luego Lugares guardados, toca «Añadir lugar». Ponle un nombre como «casa», «trabajo» o «médico». Puedes añadir otros nombres (sinónimos), una dirección o unas coordenadas, o tocar «Mi ubicación ahora». Después di «llévame al médico» y se abre la aplicación de mapas con la ruta. También puedes decir «recuerda este lugar como casa del pueblo» cuando estés allí.

**Temas.** En Ajustes, luego Idiomas, puedes elegir el idioma de la interfaz (inglés, ruso, alemán, español, ucraniano o «Como el sistema»; consulta «Idiomas») y los idiomas de los comandos de voz. En Ajustes, luego Pantalla, eliges el tema (Claro, Oscuro o Como el sistema) y el tamaño del texto.

**Pantalla negra.** En Ajustes, Cómo iniciar la grabación, la fila «Pantalla negra para conducir» muestra una pantalla totalmente negra y atenuada que ignora los toques y se mantiene encendida. Está pensada para conducir, para que la pantalla no se ilumine. Para salir, pulsa Atrás o Esc en un teclado conectado, o pulsa el botón de encendido.

## Actualizar, desinstalar y tus datos {#update}

**Actualizar.** La página de inicio enumera las compilaciones. Las versiones se numeran como 0.2.0-alpha.1, luego 0.2.0-alpha.2, y así sucesivamente. La web conserva solo las compilaciones más recientes. Para actualizar, descarga el APK más reciente e instálalo sobre el antiguo, igual que la primera vez. Tus chats, ajustes y perfiles de mando se conservan. Android no acepta una compilación más antigua sobre una más nueva. La versión de tu aplicación está en Ajustes, luego Ayuda, Acerca de. Si usabas el botón flotante de grabación antes de la 0.2.0-alpha.7, activa una vez «Botón flotante de grabación» en los ajustes de accesibilidad de Android.

**Dónde están tus datos.** Los chats, las notas, los recordatorios, las listas de reproducción, los ajustes y las claves se guardan solo en tu móvil. El proyecto no tiene servidor ni cuenta. Tu voz y tus peticiones se envían a Qwen y a DeepSeek con tus propias claves, para que puedan responder. Lee la [política de privacidad](../../privacy/es/) para más detalles.

**Desinstalar.** Abre los ajustes de Android, luego Aplicaciones, elige la aplicación y toca Desinstalar. Esto borra todo lo que hay en el móvil: chats, ajustes, claves y perfiles de mando. Si quieres conservar tus perfiles de mando, usa antes «Exportar todo» y guarda el archivo en un lugar seguro.

## Cuando algo no funciona {#trouble}

**La aplicación no se instala.** Consulta «Si la instalación se bloquea» en «Instalar paso a paso»: Play Protect, Auto Blocker de Samsung, «Aplicación no instalada» y comprobar el archivo.

**El mando no reacciona.**
- Mira Ajustes, Cómo iniciar la grabación, Mando y teclado. Si dice «No permitido» (o «Acceso a los botones no permitido»), el acceso a los botones está desactivado. Tras actualizar la aplicación, Android a veces lo desactiva. Actívalo de nuevo como se describe en «Instalar paso a paso».
- Comprueba que el mando está conectado en los ajustes de Bluetooth de Android.
- Puede que el mando esté bloqueado. Pulsa el botón de desbloqueo (R1 en el perfil de ejemplo del 8BitDo Micro). Si la pantalla está apagada, púlsalo dos veces.
- Abre la página del mando y pulsa el botón. Si la pantalla muestra «sin asignar», el botón no tiene ninguna acción: usa «Aprender un botón».
- Las cruces direccionales y los sticks no se pueden usar. Los botones principales y las teclas del teclado, sí.

**El botón flotante ha desaparecido o no hace nada.** Activa «Botón flotante de grabación» en los ajustes de accesibilidad de Android (consulta «Control con las manos libres»).

**No hay respuesta, o hay un error.**
- Comprueba tu conexión a internet.
- Abre Ajustes, luego Servicios de IA, y toca «Comprobar todos». El resultado te dice si una clave es incorrecta («401»), si la cuenta no tiene saldo («402») o si la dirección no corresponde a la región de la clave (otra vez «401»). Las claves y las direcciones tienen que ser de la misma región.
- Asegúrate de que la dirección y la clave de Qwen están rellenas las dos.
- Mira la tarjeta Preparación de la pestaña Ajustes.

**Problemas de sonido.**
- Sube el volumen del móvil. Di «sube el volumen».
- Pulsa «Repetir» para oír otra vez la última respuesta.
- Si la aplicación deja de reaccionar después de estar un rato en segundo plano, abre los ajustes de Android, luego Aplicaciones, elige la aplicación, luego Batería, y ponla sin restricciones.
- Si la aplicación no puede usar el micrófono de tus auriculares Bluetooth, permite el permiso «Dispositivos cercanos».

**Una respuesta equivocada o dañina.** Mantén pulsada la respuesta en el chat y elige «Denunciar esta respuesta». Se abre tu correo con el texto, y lo envías tú.

## Dónde informar de los problemas {#report}

- Abre una incidencia (issue): <https://github.com/[[repo]]/issues>
- O escribe a [[contact]].

Por favor, no envíes claves de API. Por favor, no publiques grabaciones privadas. Para ayudarnos, puedes enviar el registro: Ajustes, Ayuda, Informar de un problema («Compartir el registro»). El registro breve no tiene texto de conversaciones, nombres ni números, y ves lo que se envía antes de que salga del móvil.

Gracias por probar la versión alfa.
