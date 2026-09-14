# Cookies de comercio

[Todos los idiomas](Home) · [Guía de uso](wiki_es) · [Configurar el comercio](wiki_es#trade)

Las cookies permiten a POEFixer usar tu sesión de la web de comercio. Cópialas de la misma cuenta del juego que vayas a usar para comerciar. Mantén sus valores en privado.

[Elegir configuración](#setup) · [Copiar cookies](#copy) · [Reino coreano](#korean-realm) · [Ayuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Elegir configuración

| Tu configuración | Qué introducir |
|---|---|
| **Extensión del navegador** | No hace falta copiar nada. Inicia sesión en la web de comercio desde el navegador. Consulta [Trade Bridge](Trade-Bridge-ES). |
| **Integrado (tls-client)** | **POESESSID** y **cf_clearance**, en **Configuración → Comercio → Cookies de Trade**. |
| **Agente TLS remoto** | **POESESSID** en la misma página. Este modo no necesita **cf_clearance**. |
| **TradeNode** | La **POESESSID** de esa cuenta en la sección **Trade** del panel web. Consulta la [configuración de TradeNode](wiki_es#tradenode). |

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Copiar e introducir cookies

1. Detén el comercio activo antes de cambiar las cookies del programa de escritorio.
2. Para la fuente integrada, elige **Google Chrome** o **Firefox** en **Navegador**. Copia las cookies de ese mismo navegador en este PC.
3. Abre la web oficial de comercio de Path of Exile en el navegador, inicia sesión y completa cualquier comprobación del navegador.
4. Pulsa **F12**. En Chrome, abre **Application → Cookies**. En Firefox, abre **Storage → Cookies**. Selecciona el dominio de la web de comercio.
5. Busca **POESESSID**, selecciona su **Value** y cópialo. Pega el valor en el campo **POESESSID** de POEFixer. Copia solo el valor, sin el nombre de la cookie.
6. Para la fuente integrada, repite el proceso con **cf_clearance**.
7. Haz clic fuera del campo. Los cambios se guardan automáticamente. Usa el botón del ojo para comprobar lo que introdujiste.

El formulario de cookies del programa de escritorio no tiene botones **Save** ni **Check cookies**. Si indica que un cambio no se ha guardado porque el comercio está activo, detén el comercio y espera la confirmación de guardado.

<a id="korean-realm"></a>

## Reino coreano

Para la fuente integrada, usa **Full Cookie (Korean realm)** si la web coreana rechaza POESESSID por sí sola. En las herramientas de desarrollo del navegador, abre **Network**, selecciona una petición a la web coreana y copia **Request Headers → Cookie** en ese campo. Este campo recibe el valor completo de la cabecera.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Ayuda

| Problema | Qué hacer |
|---|---|
| No aparece la sección Trade Cookies | Comprueba la fuente de datos. Browser extension la oculta porque inicias sesión mediante el navegador. |
| La web rechaza la sesión o muestra **401** | Inicia sesión de nuevo con la cuenta correcta y copia una POESESSID nueva. |
| El comercio integrado muestra **403** o una comprobación del navegador | Abre la web en el navegador elegido, completa la comprobación y actualiza las cookies. |
| Las cookies están introducidas, pero el comercio no empieza | Comprueba la [configuración de comercio](wiki_es#trade) y el estado de la cuenta. Las cookies no conectan a tu personaje al juego. |

[Volver a la guía](wiki_es) · [Trade Bridge](Trade-Bridge-ES) · [Más ayuda](wiki_es#help)