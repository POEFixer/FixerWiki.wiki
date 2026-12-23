# Trade Bridge para POE1Fixer (extensión del navegador)

Esta página es para POE1Fixer, el programa para Path of Exile 1. Para Path of Exile 2, lee [Trade Bridge para POE2Fixer](Trade-Bridge-ES): la instalación allí es distinta.

[Todos los idiomas](Home) · [Guía de POE1Fixer](POE1Fixer-ES) · [Cookies de comercio para POE1Fixer](POE1-Trade-Cookies-ES)

Trade Bridge es una extensión gratuita para el navegador. Usa la web de comercio en la que tienes la sesión iniciada, encuentra los objetos y se los pasa a POE1Fixer, que los compra en el juego. No copias ninguna cookie. El navegador, POE1Fixer y el juego funcionan en el mismo ordenador.

La extensión se llama "POEFixer Trade Bridge". Una sola extensión sirve para los dos programas.

[Instalar](#install) · [Conectar](#connect) · [Usar](#use) · [Actualizar](#update) · [Agente remoto](#remote-agent) · [Ayuda](#help)

<a id="install"></a>

## Instalar la extensión

La extensión viene con POE1Fixer, en la carpeta `Resources\extension` junto al programa. La cargas a mano; POE1Fixer no tiene botón de instalación. Si un mensaje del programa menciona "Assisted install", sigue esta página en su lugar.

<a id="chrome-edge"></a>

### Chrome o Edge

1. Abre `chrome://extensions` en Chrome o `edge://extensions` en Edge.
2. Activa "Developer mode".
3. Pulsa "Load unpacked".
4. Elige la carpeta `Resources\extension\chrome` dentro de tu carpeta de POE1Fixer. Contiene el archivo `manifest.json`.
5. "POEFixer Trade Bridge" aparece en la lista. Déjala activada.

Si no hay carpeta `chrome`, descomprime `poefixer-extension-chrome.zip`, de `Resources\extension`, en una carpeta nueva y elige esa. No borres la carpeta después: el navegador lee la extensión desde ella.

<a id="firefox"></a>

### Firefox

Necesitas Firefox 128 o más reciente.

1. Descomprime `poefixer-extension-firefox.zip`, de `Resources\extension`, en una carpeta nueva.
2. Abre `about:debugging#/runtime/this-firefox`.
3. Pulsa "Load Temporary Add-on…" y elige `manifest.json` en esa carpeta.

Firefox quita los complementos temporales al cerrarse. Repite los pasos 2 y 3 después de cada inicio de Firefox.

<a id="connect"></a>

## Conectar con POE1Fixer

1. En POE1Fixer, abre **Comercio → Configuración**. En **Fuente de datos de comercio**, pon **Fuente** en **Extensión del navegador**. Es el valor predeterminado.
2. Mira **Puerto**. El predeterminado es 47362.
3. En la fila **Puente**, el botón debe decir **Detener puente**: el puente arranca solo con el programa. Si dice **Iniciar puente**, púlsalo.
4. En el navegador, inicia sesión en `https://www.pathofexile.com/trade` con la cuenta con la que juegas.
5. Haz clic en el icono de la extensión. Debe decir "Host: connected". Si el puerto de ahí es distinto, escribe el mismo puerto y pulsa "Save".
6. POE1Fixer dice ahora **Extensión conectada**.

Para desconectar, pulsa **Detener puente**.

POE1Fixer y POE2Fixer: una clave de licencia ejecuta solo uno de los dos a la vez, así que cierra POE2Fixer antes de iniciar POE1Fixer. Los dos usan al principio el puerto 47362, y solo un programa puede ocupar un puerto. Si ejecutas los dos con dos claves, dale a un programa otro puerto y usa un segundo navegador o perfil de navegador con ese puerto: la extensión se conecta a un solo puerto.

Después de cambiar el puerto, pulsa **Detener puente** e **Iniciar puente**. Se permiten puertos de 1024 a 65535.

<a id="use"></a>

## Encontrar y comprar objetos

1. Haz una búsqueda en la web de comercio y copia su dirección.
2. En POE1Fixer, abre **Comercio → Enlaces de Comercio**, pulsa +, pega la dirección y pulsa **Rastrear URL**.
3. Pulsa el botón de reproducir de la búsqueda. El estado pasa a ser **Monitoreando**.

La extensión abre una pestaña fijada por cada búsqueda en marcha. Deja esas pestañas abiertas. No tienes que iniciar tú la búsqueda en vivo en la web.

A veces la web de comercio pide "Verify you are human" en una pestaña fijada. El icono de la extensión muestra entonces "!". Abre esa pestaña y supera la comprobación; la búsqueda se conecta sola. Con varias búsquedas, una comprobación superada suele bastar: la extensión recarga las demás pestañas. El botón "Show tab" de la ventana de la extensión abre la pestaña correcta.

Los filtros de precio, **Compra manual**, los límites y los registros se describen en la [guía de POE1Fixer](POE1Fixer-ES#trade).

<a id="update"></a>

## Actualizar la extensión

Después de una actualización de POE1Fixer, el navegador sigue ejecutando la extensión antigua. Hasta que la actualices, puede que las compras estén desactivadas con el mensaje **Extensión obsoleta — actualízala**.

- Chrome o Edge: abre la página de extensiones y pulsa el botón de recargar de Trade Bridge. Si descomprimiste un ZIP tú, descomprime antes el nuevo en la misma carpeta.
- Firefox: descomprime el ZIP nuevo y carga otra vez `manifest.json`.

"Extensión más nueva que el cliente — actualiza POEFixer" significa lo contrario: actualiza POE1Fixer.

<a id="turn-off"></a>

## Desactivarla

- Durante un rato: pulsa **Detener puente** en **Comercio → Configuración**.
- Para comerciar sin navegador: pon **Fuente** en **Integrado (tls-client)** e introduce las [cookies](POE1-Trade-Cookies-ES). Las búsquedas en marcha se detienen cuando cambias la fuente.
- Definitivamente: quita la extensión en la página de extensiones del navegador.

<a id="remote-agent"></a>

## Opcional: Agente TLS remoto

Esta fuente es para usuarios que tienen su propio equipo Linux: de 64 bits (x86-64), con permisos de administrador (root). Las búsquedas se ejecutan allí; POE1Fixer y el juego siguen abiertos en tu ordenador. No es [TradeNode](TradeNode-ES).

1. En **Comercio → Configuración**, pon **Fuente** en **Agente TLS remoto**.
2. Copia el comando de **Instalar en el host** y ejecútalo en tu equipo Linux.
3. Escribe el equipo en **Dirección del agente**: `host` o `host:port`. Sin puerto es el 47362. Ese puerto debe estar abierto para conexiones entrantes en el equipo y en el panel de tu alojamiento.
4. Ahora aparece el **Código de emparejamiento**. Pulsa **Copiar** a su lado y pégalo en el equipo cuando el instalador lo pida. Si el programa dice que todavía no hay clave de emparejamiento, pulsa antes **Generar**.
5. Introduce **POESESSID (obligatorio)** en **Cookies de Trade**, en la misma página. Consulta [Cookies de comercio](POE1-Trade-Cookies-ES).
6. Si se muestra el botón **Reiniciar el puente**, púlsalo. Después pulsa **Iniciar puente** y espera a ver **Agente conectado**.

**Generar** crea una clave de emparejamiento nueva, y el código de emparejamiento antiguo deja de funcionar. Introduce el código nuevo en el equipo con `sudo pfx pair`. `pfx status` muestra si el agente está en marcha, `sudo pfx update` lo actualiza y `sudo pfx uninstall` lo quita.

POE1Fixer usa un agente, y un agente atiende a un programa cada vez. Si otro programa lo ha tomado, pulsa **Reconectar**.

Para dejar de usarlo, elige otra **Fuente**.

<a id="help"></a>

## Ayuda

| Lo que ves | Qué hacer |
|---|---|
| "La extensión del navegador no está conectada" | Abre el navegador, comprueba que la extensión está activada, pulsa **Iniciar puente** y compara el puerto en los dos sitios |
| **Esperando la extensión…** no desaparece | El navegador está cerrado, la extensión está desactivada o su puerto es distinto |
| **Detenido** sigue después de **Iniciar puente** | Otro programa ocupa el puerto, normalmente POE2Fixer. Ciérralo, o cambia el puerto en los dos sitios. |
| "Host: disconnected" en la extensión | POE1Fixer está cerrado o el puente está detenido |
| **Extensión obsoleta — actualízala** | [Actualiza la extensión](#update) |
| **configuración cambiada: reinicie el puente para aplicar** | Pulsa **Detener puente** y después **Iniciar puente** |
| "Extensión más nueva que el cliente — actualiza POEFixer" | Las compras siguen funcionando. Actualiza POE1Fixer cuando puedas. |
| Una búsqueda se queda en **Vinculando...** | Abre su pestaña fijada. Inicia sesión y supera la comprobación del navegador. Si eso no ayuda, [actualiza la extensión](#update). |
| "cuenta equivocada" | El navegador tiene la sesión iniciada en una cuenta distinta de la del juego. Cámbiala e inicia las búsquedas otra vez. |
| Se conecta, pero no se compra nada | Mira [No se compra nada](POE1Fixer-ES#nothing-is-bought) |
| "El agente remoto no está listo" | Comprueba la dirección, el puerto abierto y `pfx status` en el equipo |
| El agente rechazó la clave de emparejamiento | Copia un **Código de emparejamiento** nuevo e introdúcelo en el equipo con `sudo pfx pair` |
| "El agente remoto está desactualizado" | Ejecuta `sudo pfx update` en el equipo |
| "Otra instancia de POEFixer se ha quedado con este agente" | Pulsa **Reconectar**. Un agente atiende a un programa cada vez. |

[Volver a la guía de POE1Fixer](POE1Fixer-ES) · [Cookies de comercio para POE1Fixer](POE1-Trade-Cookies-ES)
