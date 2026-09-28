# Trade Bridge (extensión del navegador)

[Todos los idiomas](Home) · [Guía de uso](wiki_es) · [Configurar el comercio](wiki_es#trade)

La extensión gratuita Trade Bridge utiliza la sesión de la web de comercio de tu navegador para encontrar objetos y contactar con vendedores. POEFixer realiza las compras. Mantén POEFixer y el navegador abiertos en el mismo ordenador.

Las búsquedas, las opciones de compra y los registros se gestionan en POEFixer. No necesitas copiar cookies en modo **Extensión del navegador**. Tu licencia debe incluir las funciones de comercio que utilices.

[Instalar](#install) · [Conectar](#connect) · [Comprar objetos](#use) · [Agente remoto](#remote-agent) · [Ayuda](#help)

<a id="1-how-it-works"></a>
<a id="2-install-the-extension"></a>
<a id="install"></a>

## Instalar la extensión

Elige las instrucciones de tu navegador. La extensión viene incluida con POEFixer.

<a id="chrome--edge"></a>
<a id="chrome-edge"></a>

### Chrome o Edge

1. En POEFixer, abre **Configuración → Comercio** y elige **Extensión del navegador** en **Fuente de datos de comercio**.
2. Pulsa **Instalación asistida…**. Prepara las dos carpetas de extensiones y abre esta guía.
3. En el mensaje de éxito, en **Chrome / Edge**, pulsa **Copy** junto a la ruta mostrada. Usa esa carpeta para Chrome o Edge.
4. Abre `chrome://extensions` en Chrome o `edge://extensions` en Edge.
5. Activa **Developer mode**.
6. Pulsa **Load unpacked**. Pega la ruta copiada y selecciona esa carpeta.

Para instalarla manualmente, descomprime `Resources\extension\poefixer-extension-chrome.zip` desde tu carpeta de POEFixer. En el paso 5, elige la carpeta extraída que contiene `manifest.json`.

Después de actualizar POEFixer, pulsa de nuevo **Instalación asistida…** para preparar carpetas nuevas. Después de actualizar POEFixer, abre la página de extensiones del navegador y pulsa **Reload** en Trade Bridge. Si instalaste desde un ZIP, extrae primero la nueva versión.

<a id="firefox"></a>

Descomprime `Resources\extension\poefixer-extension-firefox.zip` desde tu carpeta de POEFixer.

### Firefox

Para instalarla manualmente,

1. En POEFixer, abre **Configuración → Comercio** y elige **Extensión del navegador** en **Fuente de datos de comercio**.
2. Pulsa **Instalación asistida…**. Prepara las dos carpetas de extensiones y abre esta guía.
3. En el mensaje de éxito, en **Firefox**, pulsa **Copy** junto a la ruta mostrada.
4. Abre `about:debugging#/runtime/this-firefox` en Firefox.
5. Pulsa **Load Temporary Add-on…** y elige `manifest.json` en la carpeta copiada de Firefox.
6. Repítelo después de reiniciar Firefox; las extensiones temporales no permanecen instaladas.

Una instalación permanente en Firefox requiere una extensión firmada por Mozilla. El ZIP incluido usa los pasos de instalación temporal anteriores.

Después de actualizar POEFixer, pulsa de nuevo **Instalación asistida…**, copia la nueva ruta de **Firefox**, selecciona su `manifest.json` y pulsa **Reload** en Trade Bridge. Repítelo después de reiniciar Firefox.
<a id="then-connect"></a>
<a id="connect"></a>

## Conectar con POEFixer

1. Mantén **Configuración → Comercio → Fuente de datos de comercio** en **Extensión del navegador**.
2. Anota el **Port**. El predeterminado es **47362**. Si el puente está detenido, pulsa **Iniciar puente**.
3. Abre la ventana emergente de la extensión en el navegador. Introduce el mismo **Port** y pulsa **Save**.
4. Comprueba que indique **Host: connected**.
5. Inicia sesión en la web oficial de comercio desde ese navegador con la cuenta que vayas a usar.

Con **Memory** o **WGC**, deja el juego abierto. Con [Packages](wiki_es#packages), inicia sesión desde POEFixer; el cliente del juego puede seguir cerrado.

<a id="3-use-it"></a>
<a id="use"></a>

## Buscar y comprar objetos

1. Crea una búsqueda en la web oficial para el juego y la liga correctos. Define un precio que estés dispuesto a pagar y copia la URL de búsqueda.
2. Abre **Enlaces de Comercio** en POEFixer y pulsa **+** encima de las búsquedas. Pega la dirección, introduce un nombre y pulsa **Rastrear URL**.
3. Comprueba los filtros de monedas de la búsqueda y tus [límites de gasto](wiki_es#spend-limit).
4. Pulsa **Play** para empezar a comprar anuncios nuevos que coincidan. Pulsa **Stop** para detener esa búsqueda.

La extensión abre una pestaña fijada en segundo plano por cada búsqueda activa. Mantén esas pestañas abiertas y la sesión iniciada. No tienes que iniciar Live Search manualmente en el navegador. Consulta el estado de la búsqueda en POEFixer para saber cuándo está lista.

Si la web de comercio muestra una comprobación del navegador en una de esas pestañas fijadas, POEFixer pone esa búsqueda en el estado **Cloudflare**, muestra un aviso y el icono de la extensión muestra **!**. Abre esa pestaña fijada en el navegador y completa la comprobación; la búsqueda se conecta después por sí sola.

Para comprar anuncios existentes, detén las búsquedas en directo y pulsa el **carrito** de la búsqueda. Elige una cantidad de objetos o **Comprar TODO lo Listado**. Manual Buy y las búsquedas en directo no pueden funcionar a la vez. Revisa los resultados en **Registros de comercio**.

<a id="packages-multi-item-seller-batches"></a>
Configura las opciones de compra en **Configuración → Comercio**. Se aplican los mismos ajustes de [Auto-Stash](wiki_es#auto-stash). En Packages se pueden comprar varios objetos coincidentes de un mismo vendedor en una visita. Comprueba cualquier resultado **Unknown** antes de intentar comprar ese objeto otra vez.

<a id="remote-agent"></a>

## Opcional: Remote TLS agent

Es una fuente de datos aparte para usuarios con su propio host Linux. POEFixer debe seguir abierto en tu PC. Para comerciar con el PC apagado, consulta [TradeNode](wiki_es#tradenode).

1. Elige **Agente TLS remoto** en **Configuración → Comercio**. Sigue las instrucciones del instalador que aparecen allí en tu host Linux.
2. En **Agentes TLS remotos**, introduce el host en **Dirección del agente**. Usa `host` o `host:port`; el puerto predeterminado es **47362**. Debe ser accesible a través de los cortafuegos del host y del proveedor.
3. Pulsa **Generar**, copia el **Código de emparejamiento** y pega el código completo en la solicitud de vinculación del instalador.
4. Introduce tu **POESESSID** en **Cookies de Trade** en la misma página. Consulta [Cookies de comercio](Trade-Cookies-ES).
5. Pulsa **Iniciar puente** y espera a **Agente conectado**.

<a id="several-agents"></a>

### Varios agentes

POEFixer puede usar varios agentes, uno por host Linux. Pulsa **Añadir agente** y da al nuevo agente su propia dirección y su propio código de emparejamiento, como en los pasos 2 y 3. Cada grupo de búsquedas elige su agente en **Agente**, dentro de su **Configuración del grupo**; las búsquedas sin grupo y los grupos sin elección funcionan en el **Agente predeterminado**.

- Una búsqueda se ejecuta en un solo agente. Si la misma búsqueda está en dos grupos con agentes distintos, la segunda copia muestra **Duplicada** y no se ejecuta.
- Cuando varios agentes encuentran un objeto en el mismo momento, POEFixer compra a través del primero; los demás esperan a que termine esa compra.
- Si un agente está desconectado, sus búsquedas muestran **Agente no listo**. No se pasan a otro agente.

Un cambio de dirección o de clave de vinculación se aplica automáticamente: únicamente se reconecta ese agente. También debes introducir una clave nueva en el host con `pfx pair`. Cuando POEFixer indique que un agente está desactualizado, ejecuta `sudo pfx update` en ese host. Un agente atiende una sola instancia de POEFixer a la vez. Remote TLS agent no admite el reino coreano.

<a id="5-troubleshooting"></a>
<a id="help"></a>

## Ayuda

| Qué ves | Qué hacer |
|---|---|
| **Host: disconnected** | Deja POEFixer abierto, inicia el puente y usa el mismo Port en la aplicación y la extensión. |
| Extensión conectada, pero no se puede comprar | Comprueba el estado de la cuenta/del juego y el mensaje de POEFixer. En Packages, termina el inicio de sesión y la elección del personaje. |
| Una búsqueda no llega a estar lista | Abre su pestaña fijada y comprueba la sesión en la web. Completa cualquier comprobación del navegador. |
| Estado **Cloudflare** | Abre la pestaña fijada de esa búsqueda en el navegador y completa la comprobación. La búsqueda se conecta después por sí sola. |
| Extensión del navegador desactualizada | Actualiza POEFixer y recarga la extensión. |
| Puerto ocupado | Elige otro Port en POEFixer y la extensión, y reinicia el puente. |
| El agente no conecta | Comprueba su dirección, servicio y ambos cortafuegos. Si se rechaza la vinculación, introduce un código nuevo en el host. |

[Volver a la guía](wiki_es) · [Cookies de comercio](Trade-Cookies-ES) · [Más ayuda](wiki_es#help)
