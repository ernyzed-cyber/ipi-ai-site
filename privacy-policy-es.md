# Política de privacidad — Ipi

**Aplicación:** Ipi (Ipi Ai), `ai.ipi.ipi_ai`
**Contacto:** ipi.ai.companion@gmail.com
**Vigente desde:** 12 de diciembre de 2026

Este mismo texto en otros idiomas: [Русский](privacy-policy.md) · [English](privacy-policy-en.md) · [Deutsch](privacy-policy-de.md) · [Français](privacy-policy-fr.md) · [Português (Brasil)](privacy-policy-pt.md).
Una versión resumida en tu propio idioma también vive dentro de la app: **Ajustes → Privacidad**. Se abre sin conexión a internet, como todo lo demás.

---

## En resumen

Ipi es un compañero que vive en tu teléfono. La red neuronal, la memoria, las conversaciones, los libros y tu perfil permanecen en el dispositivo. No tenemos servidor propio, no creamos ninguna cuenta para ti y no hay ningún lugar al que enviar tus conversaciones.

**Hay una sola excepción, y la activas tú mismo.** En los ajustes puedes elegir dónde vive la mente de Ipi: en el teléfono (por defecto) o **«por clave»** — una red neuronal externa a través de internet. Ese segundo camino funciona de forma distinta en materia de privacidad y tiene su propia sección más abajo: [La mente por clave](#la-mente-por-clave--un-segundo-camino-y-no-es-privado). Mientras esté elegida la mente en el teléfono, todo lo escrito aquí se cumple sin reservas.

**No** recopilamos, almacenamos ni compartimos:

- tus conversaciones con Ipi, chats de rol o lectura compartida;
- lo que Ipi recuerda sobre ti ni tu tarjeta «Sobre ti»;
- grabaciones de voz ni el texto producido por el reconocimiento de voz;
- fotos y archivos que adjuntas;
- tu número de teléfono, correo electrónico, contactos ni la agenda de Ipi;
- tu **ubicación** — la aplicación nunca la solicita.

---

## Qué sale del dispositivo y cuándo

Internet es un **interruptor aparte** (Ajustes → Internet) que un adulto puede proteger opcionalmente con un **código parental de cuatro dígitos** (Ajustes → Privacidad). Mientras esté apagado, no sale absolutamente nada.

Cuando está encendido, una petición sale **solo cuando pides algo**, y lleva únicamente lo necesario para responder:

| Qué hiciste | Qué sale | Adónde |
| --- | --- | --- |
| preguntaste el tiempo | el nombre de la ciudad; si Open-Meteo no responde — las coordenadas de esa ciudad (no las tuyas) | Open-Meteo; si no responde — MET Norway |
| hiciste una consulta informativa | el término consultado | Wikipedia, Wikidata |
| pediste un tipo de cambio | nada más que la propia consulta del tipo de cambio | CBR (Banco Central de Rusia), CoinGecko |
| pediste noticias | nada más que la lectura del feed | los feeds de los propios medios |
| diste un enlace | ese enlace | el sitio que indicaste |
| pediste una imagen | la palabra de búsqueda | Wikimedia Commons |
| preguntaste sobre ciencia | la palabra de búsqueda | Europe PMC |

Tu nombre, la memoria de Ipi, tu perfil y los mensajes vecinos **no** forman parte de esas peticiones. No añadimos ningún identificador de dispositivo.

### Catálogo de metadatos y avisos de la app (`remote-config.json`)

Con el interruptor de internet activado, la aplicación realiza una petición GET anónima de solo lectura como máximo una vez cada 12–24 horas (o cuando pulsas manualmente «Buscar actualizaciones») a su archivo JSON estático público en GitHub Pages (`ernyzed-cyber.github.io`, espejo `raw.githubusercontent.com`):

- listas de modelos de proveedores de IA en la nube, enlaces a páginas de claves y avisos regionales;
- enlaces a las comunidades oficiales de Ipi Ai (Telegram, Discord; y VK fuera de las compilaciones de Google Play);
- avisos de nuevas versiones de la app y anuncios importantes de Ipi Ai.

En esta petición **no se envían cookies, claves API, nombres de usuario ni identificadores de dispositivo**, y las direcciones de servidores API (`baseUrl`) nunca se modifican de forma remota. Si el interruptor de internet está apagado, esta petición no se ejecuta en absoluto. Las novedades y sugerencias de la comunidad también se pueden desactivar por separado en los ajustes.

### Mundos, escenas, tarjetas y fragmentos de diálogo

Los **Mundos** de rol, las **Escenas**, los archivos `.ipishare` exportados, las tarjetas PNG de personajes y los **Fragmentos de diálogo** se crean y guardan **localmente en tu dispositivo**. La aplicación nunca los sube automáticamente: solo salen de tu dispositivo cuando pulsas «Compartir» y eliges un mensajero u otra aplicación (a partir de ese momento rigen las reglas de ese servicio).

## Quién puede ver esas peticiones

Ipi se conecta a estas fuentes **directamente desde tu dispositivo**. No hay ningún servidor nuestro en medio — por lo tanto tampoco existen «registros en servidores del desarrollador». La propia fuente, como cualquier sitio web, ve los datos habituales de red: la dirección IP de tu conexión, la hora y el texto de la petición. Rigen sus propias reglas:

| Fuente | Para qué | Direcciones |
| --- | --- | --- |
| Open-Meteo | clima y búsqueda de ciudades | `api.open-meteo.com`, `geocoding-api.open-meteo.com`, `open-meteo.com` |
| MET Norway (Instituto Meteorológico de Noruega) | pronóstico de respaldo — solo cuando Open-Meteo no responde | `api.met.no` |
| Wikimedia: Wikipedia, Wikidata | consultas de referencia e imágenes por palabra (Commons) | `ru.wikipedia.org`, `en.wikipedia.org`, `de.wikipedia.org`, `fr.wikipedia.org`, `es.wikipedia.org`, `pt.wikipedia.org`, `api.wikimedia.org`, `query.wikidata.org`, `upload.wikimedia.org`, `commons.wikimedia.org` |
| Tipos de cambio del Banco Central de Rusia | tasas de divisas | `www.cbr.ru` |
| CoinGecko | cotizaciones de criptomonedas | `api.coingecko.com`, `www.coingecko.com` |
| Europe PMC | artículos científicos | `www.ebi.ac.uk` |
| Feeds de medios (RSS/Atom) | noticias | las direcciones de los propios medios para los temas que activaste |
| Telegram: interfaz de bots | tu propio bot, opcional | `api.telegram.org`, `t.me` |
| Discord: interfaz de bots | tu propio bot, opcional; servidor oficial de la comunidad (solo si pulsas el enlace) | `discord.com`, `discord.gg`, `gateway.discord.gg`, `cdn.discordapp.com`, `media.discordapp.net` |
| VK: interfaz de comunidades | tu propio bot de comunidad, opcional (desactivado en compilaciones de Google Play) | `api.vk.ru`, `vk.ru`, `vk.com`, `userapi.com`, `vkuserphoto.ru` |
| Cerebro de Ipi: archivo del modelo Gemma | se descarga una sola vez | `huggingface.co`, `hf-mirror.com` |
| Vídeos «Ipi puede» en el recorrido de funciones | se descargan al pulsar «Descargar vídeo», cada uno una vez (unos 2 MB); solo la petición del archivo llega al servidor | `huggingface.co`, `hf-mirror.com` |
| Oído: modelos Vosk | se descargan bajo petición | `alphacephei.com` |
| Voz: modelos sherpa-onnx | se descargan bajo petición | `github.com` |
| La mente por clave (si la elegiste y diste consentimiento) | la conversación, el contexto, los adjuntos y la memoria (más tu descripción de imagen al pulsar «Dibujar») | `api.anthropic.com`, `api.openai.com`, `generativelanguage.googleapis.com`, `api.x.ai`, `api.deepseek.com`, `api.mistral.ai`, `api.groq.com`, `api.z.ai`, `oai.endpoints.kepler.ai.cloud.ovh.net`, `opencode.ai`, `api.cerebras.ai`, `integrate.api.nvidia.com`, `openrouter.ai`; páginas donde se obtienen claves — `console.anthropic.com`, `platform.claude.com`, `platform.openai.com`, `aistudio.google.com`, `console.x.ai`, `platform.deepseek.com`, `console.mistral.ai`, `console.groq.com`, `z.ai`, `endpoints.ai.cloud.ovh.net`, `cloud.cerebras.ai`, `build.nvidia.com` |
| Catálogo de metadatos y avisos de Ipi (solo lectura) | actualiza enlaces públicos de claves, listas de modelos, enlaces oficiales de la comunidad y avisos de actualización como máximo cada 12–24 h solo con internet activado; no se envían datos personales, claves, cookies ni identificadores | `raw.githubusercontent.com`, `ernyzed-cyber.github.io` |
| Tiendas de aplicaciones (solo al pulsar «Actualizar») | abre la página oficial de Ipi Ai en la tienda de tu compilación | `play.google.com` (Google Play), `rustore.ru` / `www.rustore.ru` (RuStore) |
| Herramientas MCP (si conectaste alguna) | los datos de la llamada que permitiste; con inicio de sesión en navegador, el registro de la app y el intercambio de token | preajustes — `mcp.context7.com`, `mcp.deepwiki.com`, `api.githubcopilot.com`, `mcp.notion.com`; cualquier otra — las que tú mismo ingresaste |

Sus condiciones varían y todas son abiertas: Open-Meteo es CC-BY 4.0, MET Norway es CC-BY 4.0 y NLOD 2.0, Wikimedia es CC-BY-SA y CC0 (cada imagen de Commons tiene su propia licencia y autor, e Ipi muestra ambos), CBR y Europe PMC publican datos abiertos, y los modelos de cerebro, oído y voz son Apache 2.0. Los feeds se leen bajo las reglas de sus editores, y Telegram bajo las suyas.

## La red neuronal se descarga una sola vez

Para que Ipi pueda hablar, la aplicación descarga una sola vez un archivo de modelo Gemma desde Hugging Face (unos 2,6 GB o 3,6 GB, según el cerebro elegido). Después piensa **sin internet**. Tus palabras no se usan para entrenar ese modelo y nunca salen del dispositivo: funciona en tu teléfono igual que una calculadora.

## La mente por clave — un segundo camino, y no es privado

Por defecto Ipi piensa con una red neuronal que vive en tu teléfono, y nada sale del dispositivo. Pero en los ajustes («Cerebro de Ipi» → «Dónde vive la mente») puedes elegir un segundo camino: **responde una red neuronal externa por internet**, usando una clave que tú mismo obtienes y pagas.

Esa decisión es tuya y viene desactivada por defecto. Mientras esté desactivada, la aplicación nunca contacta esas direcciones.

**Si la activas, no hay privacidad en este camino, y lo decimos abiertamente.** Todo lo que Ipi necesita para responder se envía al servidor del proveedor elegido:

- tus mensajes y las respuestas de Ipi en esa conversación;
- fotos y archivos que adjuntes;
- **la memoria de Ipi sobre ti** y tu tarjeta «Sobre ti»;
- los resúmenes del inicio de conversaciones largas;
- tus tareas y recordatorios, cuando Ipi responde sobre ellos.

Nosotros seguimos sin ver nada de esto: ningún servidor nuestro participa en la ruta — el teléfono se conecta directamente con el proveedor. Pero el proveedor sí lo ve, y lo que haga con ello lo deciden **sus** reglas, no las nuestras. Léelas antes de activarlo: Anthropic, OpenAI, Google, xAI (Grok), DeepSeek, Mistral, Groq, Z.ai, OVHcloud, OpenCode, Cerebras, NVIDIA NIM y OpenRouter tienen sus propias políticas, que cambian con independencia de nosotros. Si ingresaste **tu propia dirección**, rigen las reglas de quien opere ese servidor.

Dos notas adicionales sobre el **grupo de múltiples claves** y las **claves de prueba de NVIDIA NIM**:

- **Grupo de múltiples claves (respaldo y rotación):** si activas un grupo con varios proveedores, tus peticiones (incluido el contexto, adjuntos y memoria de Ipi) se envían **solo a los proveedores que habilitaste explícitamente en tu grupo** con claves guardadas (ante límites de uso, errores o en modo de rotación, un turno puede ir a otro proveedor habilitado de tu grupo). Nada se envía a proveedores fuera de tu grupo, y cada proveedor añadido requiere tu confirmación expresa;
- **Aviso de registro en pruebas de NVIDIA NIM:** según las condiciones de prueba gratuita / vista previa de NVIDIA NIM (`build.nvidia.com`, `integrate.api.nvidia.com`), NVIDIA puede registrar y conservar consultas y respuestas (por ejemplo, para control de seguridad y evaluación del servicio). No envíes información personal sensible usando una clave gratuita de prueba de NVIDIA NIM.

Tres puntos más que conviene saber:

- **la mente por clave requiere tu confirmación expresa** antes del primer uso y vive detrás del interruptor de internet (opcionalmente bloqueado con un código parental de cuatro dígitos). Con internet apagado, Ipi te lo dice con palabras y no sale a la red;
- **transferencia internacional de datos:** los servidores del proveedor de IA elegido pueden encontrarse fuera de tu país; al conectar tu propia clave API aceptas la política de privacidad, condiciones y jurisdicción de ese proveedor;
- **la clave se guarda solo en tu teléfono**, en un archivo separado. Nunca viaja en el archivo de exportación de ajustes, en reportes de respuestas ni en el diario; en pantalla solo se muestran sus últimos cuatro caracteres;
- **puedes volver atrás en cualquier momento**, con un solo interruptor. El cerebro descargado sigue en su lugar, igual que tus conversaciones y memoria.

## Las herramientas (MCP) son opcionales

La mente por clave puede usar **herramientas** — servidores externos que tú mismo conectas («Cerebro de Ipi» → «Mente por clave» → «Servidores de herramientas»): búsqueda de documentación, GitHub y otros. Ninguno está conectado por defecto, y hasta que añadas uno, Ipi nunca contacta esas direcciones.

Si has conectado un servidor:

- **antes de cada llamada Ipi muestra una tarjeta** — qué servicio, qué herramienta y qué datos se enviarán — y solo realiza la llamada cuando pulsas «Permitir» o si marcaste antes esa herramienta como «Confiar». Tanto añadir un servidor como marcar «Confiar» requieren el código de cuatro dígitos;
- **el servidor de la herramienta recibe los datos de esa llamada** — exactamente lo que muestra la tarjeta — y tu clave para ese servidor, si introdujiste una. Lo que haga con ellos lo deciden **sus** reglas;
- **la respuesta de la herramienta va al proveedor de la mente por clave**, junto con el resto de la conversación, para que Ipi pueda responder con esos datos;
- las herramientas funcionan **solo con internet encendido** y únicamente en el chat normal: los chats de rol, el libro y las llamadas no las ven;
- **las claves de servidores se guardan solo en tu dispositivo**, en un archivo aparte: nunca viajan en la exportación de ajustes ni se escriben en el diario.

Algunos servicios (como Notion) no usan clave sino **inicio de sesión en el navegador**. Ipi abre entonces la página de acceso del propio servicio en tu navegador — introduces allí tu usuario y contraseña e Ipi nunca los ve. Antes del primer inicio de sesión, Ipi se registra en el servicio como la app «Ipi». Tras iniciar sesión, el servicio emite un token de acceso; se guarda solo en tu dispositivo junto a las claves de servidores y tampoco viaja en exportaciones ni en el diario. «Cerrar sesión» en la página del servidor lo borra. Iniciar sesión requiere el código de cuatro dígitos.

Los preajustes apuntan a `mcp.context7.com` y `mcp.deepwiki.com` (búsqueda de documentación), `api.githubcopilot.com` (GitHub) y `mcp.notion.com` (Notion). Cualquier otra dirección la introduces tú mismo — y rigen las reglas de quien administre ese servidor.

## El reconocimiento de voz preciso en ordenador es opcional

En el ordenador, Ipi escucha los comandos con su propio modelo pequeño, directamente en el equipo. El «reconocimiento de voz preciso» vuelve a escuchar con un modelo mayor una frase que ya dijiste, y funciona de dos maneras a tu elección:

- **en ese mismo ordenador** — con el programa whisper que tú mismo indicas. Ipi lo inicia sin ventanas y lo cierra junto consigo mismo; la grabación no sale del equipo;
- **por internet, con tu propia clave** — en OpenRouter, Groq, OpenAI o en un servidor cuya dirección escribiste tú mismo. Entonces **la grabación de la frase que dijiste a Ipi se envía a ese proveedor**, y lo que ocurra con ella lo deciden **sus** reglas. Funciona solo con internet activado; la clave se guarda en un archivo aparte en el ordenador y no se envía a ningún otro sitio.

En una llamada o nota de voz, solo se envía para transcripción la propia intervención — el fragmento que el modelo pequeño ya marcó como voz. El sonido ambiente entre intervenciones no va a ninguna parte. El reconocimiento de voz preciso está desactivado por defecto.

## Telegram, Discord y VK son opcionales

Ipi puede responder en Telegram, Discord y VK mediante **tu propio bot** (en VK el bot es tu propia comunidad): tú creas el token o la clave y lo introduces tú mismo. Si lo activas, tus mensajes pasan por ese mensajero y se aplican **sus** reglas, no las nuestras. Si nunca lo activas, Ipi no se conecta a él en absoluto.

En el ordenador puedes activar por separado el **control remoto por Telegram, Discord o VK**: envías una orden al bot de tu ordenador (en VK, a la comunidad de tu ordenador) e Ipi la ejecuta en el equipo; la consola Ipi Code también funciona allí. Las órdenes, respuestas y cualquier captura o archivo que pidas o envíes pasan por ese mensajero hacia tu chat con el bot. Un archivo que elijas en el control remoto del teléfono con «Enviar a Telegram», «Enviar a Discord» o «Enviar a VK» sigue el mismo camino: lo envía el ordenador, el teléfono solo lo solicita. El control remoto está desactivado por defecto y cada mensajero tiene su propio interruptor.

### Invitados y chats grupales

El dueño del bot decide si permite hablar con su bot a otras personas (invitados) o en chats grupales. Por defecto los desconocidos son ignorados, y la escucha pasiva de conversación grupal no dirigida al bot está **desactivada por defecto** (solo se activa si el dueño la enciende expresamente y nunca recopila mensajes de usuarios no aprobados).

Cuando el dueño usa una **mente en la nube por clave**:

- **consentimiento obligatorio por invitado:** antes de enviar cualquier mensaje de un invitado a la IA en la nube (en privado o en grupo), el bot muestra a ese invitado exactamente qué datos se envían en cada petición (texto del mensaje, contexto reciente del chat, nombre/usuario, notas o fichas guardadas del invitado y fotos o archivos adjuntos), el proveedor y nombre del modelo y un enlace a esta política. Hasta que el invitado pulse el botón de confirmación (o envíe `/agree`), el código se niega a enviar sus mensajes a la IA en la nube; cambiar de proveedor exige nuevo consentimiento;
- **aviso de primer contacto en grupos:** la primera vez que el bot responde en un grupo usando IA en la nube, publica un aviso claro con el proveedor, un enlace a esta política y los comandos siguientes;
- **comandos disponibles para cualquier participante** en Telegram, Discord y VK:
  - `/privacy` — muestra qué cerebro está activo (local o proveedor y modelo en la nube), qué datos se guardan o transmiten y el enlace a esta política;
  - `/forget` — borra del dispositivo del dueño el historial de chat, notas/fichas de invitado, hechos de rol y consentimiento en la nube de ese participante;
  - `/report [motivo]` (respondiendo a un mensaje del bot) — guarda un reporte para el dueño (con proveedor/modelo) e intenta eliminar el mensaje reportado del bot.

## Reportar una respuesta

Debajo de cada respuesta de Ipi hay un botón «reportar» — que cubre tanto errores del modelo como categorías de seguridad de IA (consejos dañinos o peligrosos, discurso de odio, contenido sexual/18+, acoso o amenazas). Al enviar un reporte, **la respuesta marcada se oculta de inmediato** en el chat (con opción de mostrarla localmente); el reporte se guarda **en tu teléfono** y no se envía a ninguna parte por sí solo.

Puedes enviarlo por correo a ipi.ai.companion@gmail.com: la aplicación te muestra el correo completo palabra por palabra y abre tu app de correo con él. Pulsar «enviar» depende de ti. El correo contiene solo tu pregunta, la respuesta de Ipi, el motivo elegido, lo que hayas añadido con tus palabras, la hora, el idioma, el tamaño del cerebro, una nota indicando si la respuesta fue generada por código o por el modelo y (en respuestas en la nube) el proveedor y nombre del modelo. No incluye la memoria de Ipi, tu perfil ni los mensajes cercanos.

Leemos esos correos para corregir los fallos de Ipi. Cualquier respuesta regresa a la dirección desde la que escribiste.

## Diario de diagnóstico

Guardar registros de diagnóstico en disco está **desactivado por defecto** (Ajustes → Privacidad → «Diario de diagnóstico»). Incluso activado, nunca se escriben hechos de memoria personal, búsquedas sin filtrar, descripciones de imágenes ni transcripciones de voz — solo eventos técnicos y contadores. Usar «Olvidar todo» o apagar el interruptor borra los archivos de diagnóstico.

## Permisos de Android y por qué

- **Internet** — todo lo de la tabla superior, y solo mientras el interruptor esté encendido;
- **Micrófono** — mensajes de voz y conversación por voz. El audio se reconoce **en el dispositivo** y no se envía a ninguna parte;
- **Cámara** — tomar una foto para adjuntarla al chat, solo cuando pulsas el botón de cámara tú mismo;
- **Calendario (lectura y escritura)** — solo cuando pides a Ipi consultar tu agenda o añadir un evento al calendario de tu dispositivo;
- **No molestar (Política de notificaciones)** — solo cuando activas el modo Enfoque en Cuidado;
- **Notificaciones** — recordatorios, temporizadores y alarmas;
- **Alarmas exactas, trabajo en segundo plano, inicio al arrancar, bloqueo de suspensión** — para que un recordatorio suene a su hora y no cuando el teléfono despierte. La app no solicita `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, y la copia de seguridad en la nube del sistema está desactivada (`android:allowBackup="false"`);
- **Fotos y archivos** — solo los que tú mismo seleccionas y adjuntas mediante el selector del sistema. La app no escanea tu galería.

## Menores

La aplicación no está dirigida a menores de 13 años y no recopila datos sobre ellos — ni sobre nadie más. Un adulto puede bloquear opcionalmente el interruptor de internet, los mensajeros, el control remoto y las herramientas tras un código parental de cuatro dígitos (Ajustes → Privacidad); con internet apagado, la búsqueda de imágenes también queda desactivada. Además, la propia aplicación impide enviar al exterior consultas con palabras para adultos en sus seis idiomas.

Ipi es una red neuronal. Como cualquier red neuronal, **puede equivocarse e inventar cosas**. Sus respuestas no deben tomarse como consejo médico, legal ni financiero.

## Cómo borrarlo todo

- una conversación — mantenla pulsada en la lista de chats;
- un reporte — en la pantalla «Reportes sobre respuestas»;
- la memoria de Ipi y tu perfil — «Olvidar todo» en la tarjeta «Sobre ti»;
- **todo a la vez** — desinstala la aplicación. Las conversaciones, la memoria y el archivo del modelo descargado desaparecen con ella. No nos queda nada tuyo, porque nada tuyo llegó nunca hasta nosotros.

## Cambios

Si algo de lo escrito aquí cambia, cambiarán este documento y la fecha de su encabezado. Las revisiones anteriores son visibles en el historial del repositorio.

Cuando Ipi envía un documento que ha creado (PDF, Word, …) en un chat privado de mensajería, una copia de ese archivo se almacena en los servidores de la plataforma según sus propias reglas. La copia local en tu dispositivo se elimina junto con el historial del bot.
