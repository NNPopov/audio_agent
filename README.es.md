# Audio Agent

[English](README.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Українська](README.uk.md) | **Español**

> Esta traducción la ha escrito un modelo de lenguaje y no la ha revisado ninguna persona nativa. Si hay diferencias, prevalece el [README.md](README.md) en inglés.

Un asistente de voz para Android que se maneja con un solo botón, un mando Bluetooth o un teclado. Está hecho sobre todo para personas ciegas o con baja visión, para personas con un uso limitado de las manos u otras discapacidades, y para cualquiera que necesite controlar el móvil con la voz sin tocar la pantalla. No es una herramienta para comandos sueltos: mantiene una conversación larga, el chat dura muchos turnos y conserva el contexto, y puedes adjuntar un documento a un chat y hablar de él con la voz.

Lo que puede hacer, todo con la voz:

- Basta un botón: puedes hablar con el asistente con un único botón de un mando, de un pulsador o una tecla (empezar una grabación, parar, repetir la respuesta). Con más botones puedes dar a cada uno una función, y cada botón puede hacer hasta seis cosas distintas (pulsación corta o larga, una, dos o tres veces).
- Conversaciones largas que conservan el contexto.
- Documentos: añade a un chat un documento de texto o Markdown con el clip (portapapeles, archivo o ya guardado) o con Compartir, y luego pregunta por él. Los documentos se guardan una sola vez, los comparten varios chats y se gestionan en Ajustes.
- Música: reproducir por artista, álbum o canción; pausa, siguiente, anterior, retroceder y avanzar, volumen, listas de reproducción.
- Chats: empezar un chat nuevo, volver al anterior, oír los temas de los últimos chats, encontrar y abrir un chat por su tema, dividir un chat. En la pantalla: borrar un chat, copiar su resumen corto, crear un chat nuevo a partir de un mensaje.
- Temporizadores y recordatorios (por hora o por lugar), notas y listas.
- El tiempo, la hora, noticias y búsqueda en la web (la búsqueda y las noticias necesitan una clave de DeepSeek).
- Calendario, llamar a un contacto, rutas y lugares guardados, leer en voz alta los SMS sin leer.
- Saltar la respuesta que está sonando, reformular tu última pregunta, temas claro y oscuro.
- Volver a oír respuestas anteriores con la voz o con el botón de reproducir de un mensaje, y saltar atrás o adelante dentro de una respuesta hablada.

**Idiomas.** Voz (comandos, frases habladas, ayuda): inglés, ruso, alemán, español (el alemán y el español son nuevos y no están revisados por una persona nativa; el texto en español de este sitio está escrito por una máquina). Pantallas de la app: inglés, ruso, alemán, español, ucraniano. El ucraniano es solo la interfaz: la app no entiende ni habla ucraniano.

**Página web y descargas:** https://nnpopov.github.io/audio_agent/es/ (inglés, ruso, alemán, español y ucraniano)

**Estado: ALFA.** Anterior a la beta. Es software experimental hecho por una sola persona: espera errores, funciones que faltan y cambios sin previo aviso, y no dependas de ella para nada importante ni relacionado con la seguridad. No hay garantía de soporte ni de actualizaciones.

Este repositorio contiene la página web pública, la política de privacidad, las condiciones de uso y la lista de versiones públicas. No contiene el código fuente de la app.

## Instalación

Requiere Android 12 o más reciente. La app no está en Google Play.

1. Abre la [página web](https://nnpopov.github.io/audio_agent/es/) (o la página de Releases de este repositorio) y descarga el APK de la última versión alfa. La página indica el SHA-256 de cada versión.
2. Abre el archivo en el móvil. Android pregunta si permites instalar apps desde esa fuente (tu navegador o gestor de archivos): permítelo para esta instalación. Play Protect puede avisar de que la app es desconocida; es lo esperable en una app que no está en Google Play.
3. Abre Audio Agent, lee las primeras pantallas (explican cada permiso) e introduce tus propias claves de API en Ajustes.

Si la instalación se bloquea (los nombres de los menús dependen de tu versión de Android y, en Samsung, de One UI):

- Play Protect («Bloqueada por Play Protect» o app desconocida): toca «Más detalles» y después «Instalar de todos modos»; el enlace puede estar más abajo, desplázate. Si no aparece esa opción: en Google Play toca tu foto de perfil, después Play Protect y el engranaje, desactiva «Analizar aplicaciones con Play Protect», instala y vuelve a activarlo después.
- Samsung: Auto Blocker (Ajustes, Seguridad y privacidad, Auto Blocker) bloquea las instalaciones que no vienen de las tiendas. Desactívalo para la instalación y vuelve a activarlo después. Cuando lo pregunte, permite también instalar desde este origen (tu navegador o Mis archivos).
- «Aplicación no instalada» o conflicto de paquetes: en el móvil ya hay otra compilación con el mismo nombre pero con otra firma (por ejemplo una de prueba). Hay que desinstalarla primero y sus datos se van con ella (chats, notas, recordatorios, ajustes, claves); la guía solo describe la exportación de los perfiles del mando. No desinstales antes de guardar lo que te importe.
- Comprobar el archivo: compara el SHA-256 del archivo descargado (Windows: «certutil -hashfile archivo SHA256»; Linux: «sha256sum archivo»; Mac: «shasum -a 256 archivo») con el valor de la página.
- Con TalkBack: «Instalar de todos modos» está debajo de «Más detalles»; explora con el tacto o desliza a la derecha hasta oírlo. Los ajustes de Samsung se pueden buscar por su nombre.

Paso a paso, para quien empieza: la [guía de usuario](https://nnpopov.github.io/audio_agent/guide/es/) ([in English](https://nnpopov.github.io/audio_agent/guide/en/), [по-русски](https://nnpopov.github.io/audio_agent/guide/ru/), [Deutsch](https://nnpopov.github.io/audio_agent/guide/de/), [українською](https://nnpopov.github.io/audio_agent/guide/uk/)).

## Necesitas tus propias claves

La app no tiene servidor propio ni cuentas. Habla directamente con servicios de IA (Qwen y DeepSeek) con claves de API que introduces tú. Así que necesitas tus propias claves y tu propio acuerdo con esos proveedores; los proveedores pueden cobrarte.

## Datos

Sin servidor del desarrollador, sin cuentas, sin analítica, sin publicidad. Tu voz y tus peticiones van directamente de tu móvil a los proveedores de IA cuyas claves has introducido. Este sitio web no hace peticiones a terceros. Lee la [política de privacidad](https://nnpopov.github.io/audio_agent/privacy/es/).

## Informar de problemas

Usa la [página de Issues](https://github.com/NNPopov/audio_agent/issues) de este repositorio o escribe a nn.popov@gmail.com. No publiques claves de API ni grabaciones privadas.

## Licencia

- El texto del sitio web y la política de privacidad de este repositorio están bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (con la atribución «Audio Agent» y un enlace a este repositorio); véase [LICENSE](LICENSE).
- Las versiones de la app (APK): todos los derechos reservados, gratuitas para uso personal, bajo las [Condiciones](TERMS.es.md) ([in English](TERMS.md)). Al descargar, las aceptas.
- El código fuente no es público: está en un repositorio privado aparte. Publicarlo como código abierto es una posible decisión posterior.

Notas para quien mantiene el repositorio (cómo se genera el sitio y se publican las versiones): [MAINTAINING.md](MAINTAINING.md).
