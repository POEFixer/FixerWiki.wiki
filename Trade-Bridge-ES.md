# Trade Bridge (extensión del navegador)

Esta página es para POE2Fixer, el programa para Path of Exile 2. Para Path of Exile 1, lee [Trade Bridge para POE1Fixer](POE1-Trade-Bridge-ES).

[Todos los idiomas](Home) · [Guía de uso](wiki_es) · [Configurar el comercio](wiki_es#trade) · [TradeNode](TradeNode-ES)

La extensión gratuita Trade Bridge usa la sesión de la web de comercio de tu navegador para encontrar objetos y contactar con los vendedores. POEFixer se encarga de las compras. Mantén POEFixer y el navegador en ejecución en el mismo ordenador.

Las búsquedas, los ajustes de compra y los registros los gestionas en POEFixer. En el modo **Extensión del navegador** no necesitas copiar cookies. Tu licencia debe incluir las funciones de comercio que uses.

[Instalar](#install) · [Conectar](#connect) · [Comprar objetos](#use) · [Agente remoto](#remote-agent) · [Ayuda](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>

## Instalar la extensión

Elige las instrucciones de tu navegador. La extensión viene incluida con POEFixer. No está en Chrome Web Store ni en la tienda de complementos de Firefox. Son compatibles Chrome, Edge y Firefox.

<a id="install-by-hand"></a>

### El botón no hace nada: instálala a mano

**Instalación asistida…** está en **Comercio → Configuración**, junto a **Fuente de datos de comercio**, y solo mientras está elegida ahí **Extensión del navegador**. No instala nada por sí solo: prepara las carpetas y abre esta guía. Los últimos pasos los haces en el navegador. Tarda un momento. Si falla, la extensión que ya tienes queda como estaba.

Si no pasa nada o muestra un error, no necesitas el botón:

1. Abre la carpeta de POEFixer y después `Resources\extension`.
2. Descomprime `poefixer-extension-chrome.zip` para Chrome o Edge, o `poefixer-extension-firefox.zip` para Firefox. Descomprímelo en una carpeta que vayas a conservar: el navegador carga la extensión desde ahí.
3. Chrome o Edge: abre `chrome://extensions` o `edge://extensions`, activa **Developer mode**, haz clic en **Load unpacked** y elige la carpeta descomprimida que contiene el archivo `manifest.json`.
4. Firefox: sigue [estos pasos](#firefox) a partir del paso 4.

Si faltan los archivos ZIP, vuelve a descomprimir toda la descarga de POEFixer en una carpeta normal.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>

### Chrome o Edge

1. En POEFixer, abre **Comercio → Configuración** y elige **Extensión del navegador** en **Fuente de datos de comercio**.
2. Haz clic en **Instalación asistida…**. Prepara las carpetas de las dos extensiones y abre esta guía.
3. En el mensaje de éxito, en **Chrome / Edge**, haz clic en **Copiar** junto a la ruta de carpeta mostrada. Usa esa carpeta para Chrome o Edge.
4. Abre `chrome://extensions` en Chrome o `edge://extensions` en Edge.
5. Activa **Developer mode**.
6. Haz clic en **Load unpacked**. Pega la ruta de carpeta copiada y selecciona esa carpeta.

Para la instalación manual, descomprime `Resources\extension\poefixer-extension-chrome.zip` de tu carpeta de POEFixer. En el paso 6, selecciona la carpeta extraída que contiene `manifest.json`.

Después de una actualización de POEFixer que trae una extensión nueva, instálala otra vez: haz clic en **Instalación asistida…** para preparar carpetas nuevas, después abre la página de extensiones del navegador y haz clic en **Reload** en Trade Bridge. POEFixer rechaza una extensión más antigua y lo dice. Si la instalaste desde un ZIP, extrae primero la copia nueva.

<a id="firefox"></a>

### Firefox

Para la instalación manual, descomprime `Resources\extension\poefixer-extension-firefox.zip` de tu carpeta de POEFixer.

1. En POEFixer, abre **Comercio → Configuración** y elige **Extensión del navegador** en **Fuente de datos de comercio**.
2. Haz clic en **Instalación asistida…**. Prepara las carpetas de las dos extensiones y abre esta guía.
3. En el mensaje de éxito, en **Firefox**, haz clic en **Copiar** junto a la ruta de carpeta mostrada.
4. Abre `about:debugging#/runtime/this-firefox` en Firefox.
5. Haz clic en **Load Temporary Add-on…** y selecciona `manifest.json` en la carpeta de Firefox copiada.
6. Repítelo después de reiniciar Firefox; los complementos temporales no se quedan instalados.

Una instalación permanente en Firefox requiere un complemento firmado por Mozilla. El ZIP incluido usa los pasos de instalación temporal de arriba.

Después de una actualización de POEFixer, haz clic otra vez en **Instalación asistida…**, copia la nueva ruta de **Firefox**, selecciona su `manifest.json` y después haz clic en **Reload** en Trade Bridge. Repítelo después de reiniciar Firefox.

<a id="then-connect"></a>
<a id="connect"></a>

## Conectar con POEFixer

1. Deja **Comercio → Configuración → Fuente de datos de comercio** en **Extensión del navegador**.
2. Fíjate en el **Puerto**. El predeterminado es **47362**. Si el puente está detenido, haz clic en **Iniciar puente**. Para cambiar el puerto, detén primero el puente. El número debe estar entre 1024 y 65535.
3. Abre la ventana emergente de la extensión en tu navegador. Escribe el mismo puerto en **Port** y haz clic en **Save**.
4. Comprueba que la ventana emergente dice **Host: connected**. Si no, el puente está detenido o los puertos no coinciden.
5. Inicia sesión en ese navegador en la web de comercio oficial con la cuenta con la que vas a comerciar.

Con **Memoria (Modo Usuario)**, deja el juego en ejecución y quédate en tu escondite o en una ciudad: las búsquedas se pausan en los mapas. Con [Packages](wiki_es#packages), inicia sesión a través de POEFixer; el cliente del juego puede seguir cerrado.

<a id="3-use-it"></a>
<a id="use"></a>

## Encontrar y comprar objetos

1. Crea una búsqueda en la web de comercio oficial para el juego y la liga correctos. Define un precio que estés dispuesto a pagar y copia la URL de la búsqueda.
2. Abre **Comercio → Enlaces** en POEFixer y haz clic en **+** encima de las búsquedas. Pega la dirección, escribe un nombre y pulsa **Rastrear URL**.
3. Revisa los filtros de moneda del enlace y tus [límites de gasto](wiki_es#spend-limit).
4. Pulsa el botón de reproducir del enlace para empezar a comprar las publicaciones nuevas que coincidan. Púlsalo otra vez para detener esa búsqueda.

La extensión abre una pestaña fijada en segundo plano para cada búsqueda activa. Deja esas pestañas abiertas y no cierres la sesión. No tienes que iniciar Live Search a mano en el navegador. Mira el estado de la búsqueda en POEFixer para saber cuándo está lista. También puedes iniciar sesión en una pestaña así: la extensión no te interrumpe.

Si la web de comercio muestra una comprobación del navegador en una de esas pestañas fijadas, POEFixer pone el estado de esa búsqueda en **Cloudflare**, muestra una notificación y el icono de la extensión muestra **!**. Pulsa **Mostrar pestaña** en el aviso, o **Show tab** en la ventana emergente de la extensión, para abrir esa pestaña. Completa la comprobación ahí; la búsqueda se conecta entonces sola.

Para comprar publicaciones ya existentes, detén las búsquedas en vivo y haz clic en el carrito del enlace. Escribe una cantidad de objetos y pulsa **Comprar Cantidad Específica**, o pulsa **Comprar TODO lo Listado**. Compra manual y las búsquedas en vivo no pueden funcionar a la vez. Revisa los resultados en los **Registros de comercio**. Una compra manual termina cuando POEFixer se cierra o pierde la conexión con el navegador: iníciala otra vez. Si no compró nada, el registro de la búsqueda dice por qué.

Con **Memoria (Modo Usuario)**, una compra manual de 10 hace unas 12 peticiones a la web de comercio. La extensión no las frena por adelantado, ni siquiera con **Activar Límite de Peticiones** activado. **Comprar TODO lo Listado**, o una cantidad de 0, busca una y otra vez hasta que canceles la compra. Si te topas a menudo con el límite de la web, mira [cómo necesitar menos peticiones](wiki_es#live-search-and-manual-buy).

<a id="packages-multi-item-seller-batches"></a>

Las opciones de compra siguen en **Comercio → Configuración**. Se aplican los mismos ajustes de [Auto-Almacenar](wiki_es#auto-stash). En el modo Packages, se pueden comprar varios objetos coincidentes de un mismo vendedor en una sola visita. Comprueba cualquier resultado que aparezca como **Unknown** antes de intentar comprar ese objeto otra vez.

<a id="remote-agent"></a>

## Opcional: Agente TLS remoto

Es una fuente de datos aparte para usuarios que tienen su propio equipo Linux. El agente solo habla con la web de comercio por ti. No es el programa y no compra: POEFixer tiene que seguir en ejecución en tu PC. Para comerciar con el PC apagado, consulta [TradeNode](TradeNode-ES). No necesitas un agente para comerciar.

1. Elige **Agente TLS remoto** en **Comercio → Configuración**. Sigue en tu equipo Linux las instrucciones del instalador que se muestran ahí.
2. En **Agentes TLS remotos**, escribe el equipo en **Dirección del agente**. Usa `host` o `host:port`; el puerto predeterminado es **47362**. Ese puerto debe ser accesible a través de los cortafuegos del equipo y del proveedor de alojamiento. Escribe una dirección IPv6 con puerto como `[address]:port`.
3. Pulsa **Generar**, copia el **Código de emparejamiento** y pega ese código completo cuando el instalador lo pida para emparejar.
4. Escribe tu **POESESSID** en **Cookies de Trade**, en la misma página. Consulta [Cookies de comercio](Trade-Cookies-ES).
5. Haz clic en **Iniciar puente** y espera hasta que el agente muestre **Conectado** en la lista.

<a id="several-agents"></a>

### Varios agentes

POEFixer puede usar varios agentes, uno por cada equipo Linux. Pulsa **Añadir agente** y dale al agente nuevo su propia dirección y su código de emparejamiento, como en los pasos 2 y 3. Cada grupo de búsquedas elige su agente en **Agente**, dentro de su **Configuración del grupo**; las búsquedas sin grupo y los grupos sin una elección funcionan en el **Agente predeterminado**.

- Una búsqueda funciona en un solo agente. Si la misma búsqueda está en dos grupos con agentes distintos, la segunda copia muestra **Duplicada** y no se ejecuta.
- Cuando varios agentes encuentran un objeto en el mismo momento, POEFixer compra del primero; los demás esperan a que termine esa compra.
- Si un agente está desconectado, sus búsquedas muestran **Agente no listo**. No se pasan a otro agente.
- **Eliminar** borra un agente: púlsalo dos veces.

Una dirección o una clave de emparejamiento cambiada se aplica sola: solo ese agente vuelve a conectarse. Una clave de emparejamiento nueva también hay que introducirla en el equipo con `pfx pair`. Cuando POEFixer diga que un agente está desactualizado, ejecuta `sudo pfx update` en ese equipo. Un agente atiende a una sola instancia de POEFixer a la vez. El Agente TLS remoto no es compatible con el reino coreano.

<a id="5-troubleshooting"></a>
<a id="help"></a>

## Ayuda

| Lo que ves | Qué hacer |
|---|---|
| **Host: disconnected** | Deja POEFixer abierto, inicia el puente y haz que coincida el puerto del programa y el de la ventana emergente. |
| La extensión está conectada, pero no se puede comprar | Comprueba el estado de tu cuenta y del juego y el mensaje de POEFixer. Con Packages, termina de iniciar sesión y de elegir personaje. |
| Una búsqueda no llega a estar lista, o se queda en **Vinculando...** | Abre su pestaña fijada y comprueba que la web de comercio tiene la sesión iniciada. Completa cualquier comprobación del navegador. Si acabas de actualizar POEFixer, actualiza también la extensión. Si una búsqueda en vivo tampoco funciona en el navegador, la web de comercio tiene un problema: vuelve a intentarlo más tarde. |
| Estado **Cloudflare** | Pulsa **Mostrar pestaña** en el aviso o **Show tab** en la ventana emergente de la extensión, o abre tú la pestaña fijada de esa búsqueda, y completa la comprobación. La búsqueda se conecta entonces sola. |
| **Extensión Trade Bridge obsoleta** | No se compra hasta que actualices la extensión. Pulsa **Instalación asistida…** en **Comercio → Configuración**, después abre la página de extensiones del navegador y haz clic en **Reload** en Trade Bridge ([Chrome o Edge](#chrome-edge), [Firefox](#firefox)). La versión actual de la extensión es la 1.5.3; el navegador muestra la versión en su página de extensiones. |
| **Extensión más nueva que el cliente — actualiza POEFixer** | [Actualiza POEFixer](wiki_es#updates). |
| **La extensión del navegador no está conectada** | Inicia el navegador y comprueba que la extensión está activada ahí. Si nunca se instaló, pulsa **Instalación asistida…**. |
| El puerto ya está en uso | Detén el puente, elige otro puerto en POEFixer y en la ventana de la extensión, y vuelve a iniciar el puente. |
| El agente no puede conectarse | Comprueba su dirección, el servicio y los dos cortafuegos. Si se rechaza el emparejamiento, introduce en el equipo un código de emparejamiento nuevo. |
| **El agente remoto no está listo**: todos los agentes remotos están desactivados | Marca **Habilitado** en uno de ellos en **Comercio → Configuración**. |
| El agente muestra **Tomado** | Otra copia de POEFixer usa ahora este agente. Pulsa **Reconectar** para recuperarlo. POEFixer no lo hace solo. |
| El agente muestra **Rechazado** | El agente del equipo es de un tipo o una versión incorrectos. Instálalo o actualízalo ahí y pulsa **Reconectar**. |

[Volver a la guía de uso](wiki_es) · [Cookies de comercio](Trade-Cookies-ES) · [Más ayuda](wiki_es#help)
