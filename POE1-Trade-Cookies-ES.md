# Cookies de comercio para POE1Fixer

Esta página es para POE1Fixer, el programa para Path of Exile 1. Para Path of Exile 2, lee [Cookies de comercio para POE2Fixer](Trade-Cookies-ES): el formulario y la web de comercio allí son distintos.

[Todos los idiomas](Home) · [Guía de POE1Fixer](POE1Fixer-ES) · [Trade Bridge para POE1Fixer](POE1-Trade-Bridge-ES)

Las cookies permiten a POE1Fixer usar tu sesión de la web de comercio. Trátalas como una contraseña: no se las envíes nunca a nadie, ni siquiera al soporte.

[¿Las necesito?](#when) · [Copiar](#copy) · [Comprobar](#check) · [Reino coreano](#korean-realm) · [Ayuda](#help)

<a id="when"></a>

## ¿Necesito cookies?

| **Comercio → Configuración → Fuente** | Cookies |
|---|---|
| **Extensión del navegador** (la predeterminada) | Ninguna. La sección está oculta. Inicia sesión en la web de comercio en el navegador. |
| **Integrado (tls-client)** | POESESSID |
| **Agente TLS remoto** | POESESSID |

<a id="copy"></a>

## Copiar e introducir el POESESSID

1. Detén tus búsquedas. F12, que más abajo abre las herramientas del navegador, es también la tecla de parada de POE1Fixer.
2. En POE1Fixer, abre **Comercio → Configuración** y busca **Cookies de Trade**. Si no está, pon **Fuente** en **Integrado (tls-client)**.
3. En **Navegador**, elige Google Chrome o Firefox: el navegador del que vas a copiar.
4. En ese navegador, abre `https://www.pathofexile.com/trade` e inicia sesión con la cuenta con la que juegas.
5. Pulsa F12. En Chrome abre "Application" y después "Cookies". En Firefox abre "Storage" y después "Cookies". Elige `pathofexile.com`.
6. Busca `POESESSID` y copia su valor, sin el nombre.
7. Pégalo en **POESESSID (obligatorio)**. **Mostrar valor** muestra lo que has escrito.
8. Pulsa **Guardar**.

**cf_clearance (opcional)** solo hace falta cuando la web sigue respondiendo con una comprobación del navegador. Solo funciona junto con el navegador del que salió, así que elige ese navegador en **Navegador**. Con **Agente TLS remoto** el campo no se muestra: allí no hace falta.

**Identidad en uso** es solo información. No puedes cambiarla.

Para quitar las cookies, vacía los campos y pulsa **Guardar**. Después no cierres la sesión en la web de comercio: eso invalida el POESESSID. Cerrar el navegador no pasa nada.

Las cookies se guardan solo para este PC y esta cuenta de Windows. En otro PC introdúcelas de nuevo.

<a id="check"></a>

## Comprobar las cookies

Pulsa **Comprobar cookies**. Guarda los campos y pregunta a la web de comercio.

| Respuesta | Qué significa |
|---|---|
| "POETOKEN recibido — las cookies son válidas" | Todo está bien |
| "Sesión confirmada" | Todo está bien (reino coreano) |
| "POETOKEN no recibido" | Puedes continuar. Si el comercio no funciona, copia cookies nuevas. |
| "La sesión no es válida o ha caducado" | Vuelve a iniciar sesión en la web de comercio y copia un POESESSID nuevo |
| "Introduce primero POESESSID." | El campo está vacío |

<a id="korean-realm"></a>

## Reino coreano

Esto es solo para cuentas del reino coreano. Prueba primero solo con el POESESSID. Si la búsqueda en vivo responde 401:

1. Abre `https://poe.kakaogames.com/trade` en el navegador e inicia sesión.
2. Pulsa F12, abre "Network" y elige cualquier petición a esa web.
3. En "Request Headers", copia el valor completo de "Cookie".
4. Pégalo en **Full Cookie (Korean realm)** y pulsa **Guardar**.

En todos los demás reinos deja este campo vacío.

<a id="help"></a>

## Ayuda

| Problema | Qué hacer |
|---|---|
| No hay sección **Cookies de Trade** | **Fuente** está en **Extensión del navegador**. No necesita cookies. |
| "Se requiere cookie de sesión" | Introduce el POESESSID y pulsa **Guardar** |
| Una búsqueda se queda en **Vinculando...**, o se detiene con una sesión caducada | Vuelve a iniciar sesión en la web de comercio y copia un POESESSID nuevo. Cerrar la sesión o iniciar una nueva puede terminar la sesión antigua. |
| HTTP 403 | Supera la comprobación del navegador de la web en el navegador elegido y copia valores nuevos, incluido **cf_clearance (opcional)** |
| "cuenta equivocada" | Las cookies son de una cuenta distinta de la del juego. Cópialas de la correcta. |
| Las cookies están bien, pero no se compra nada | Mira [No se compra nada](POE1Fixer-ES#nothing-is-bought) |
| Has enviado tu POESESSID a alguien | Cierra enseguida la sesión en la web de comercio, vuelve a iniciarla e introduce el valor nuevo |

[Volver a la guía de POE1Fixer](POE1Fixer-ES) · [Trade Bridge para POE1Fixer](POE1-Trade-Bridge-ES)
