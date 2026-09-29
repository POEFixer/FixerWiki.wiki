# Cookies de comercio

[Todos los idiomas](Home) · [Guía de uso](wiki_es) · [Configurar el comercio](wiki_es#trade)

Las cookies permiten a POEFixer usar tu sesión de la web de comercio. Cópialas de la misma cuenta del juego que vayas a usar para comerciar. Mantén sus valores en privado.

[Elegir configuración](#setup) · [Copiar cookies](#copy) · [POESESSID de un grupo](#group-poesessid) · [Reino coreano](#korean-realm) · [Ayuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Elegir configuración

| Tu configuración | Qué introducir |
|---|---|
| **Extensión del navegador** | No hace falta copiar nada. Inicia sesión en la web de comercio desde el navegador. Consulta [Trade Bridge](Trade-Bridge-ES). |
| **Integrado (tls-client)** | **POESESSID**, en **Configuración → Comercio → Cookies de Trade**. **Cookies adicionales** es opcional. |
| **Agente TLS remoto** | **POESESSID** en la misma página. El agente solo usa POESESSID. |
| **TradeNode** | La **POESESSID** de esa cuenta en la sección **Trade** del panel web. Consulta la [configuración de TradeNode](wiki_es#tradenode). |

Los grupos de búsquedas también pueden tener su propia POESESSID con **Integrado (tls-client)** y **Agente TLS remoto**, y en TradeNode. Consulta [POESESSID de un grupo](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Copiar e introducir cookies

1. Detén el comercio activo antes de cambiar las cookies de la aplicación de escritorio.
2. Para la fuente integrada, elige **Google Chrome** o **Firefox** en **Navegador**. Copia las cookies de ese mismo navegador en este PC.
3. Abre la web oficial de comercio de Path of Exile en el navegador, inicia sesión y completa cualquier comprobación del navegador.
4. Pulsa **F12**. En Chrome, abre **Application → Cookies**. En Firefox, abre **Storage → Cookies**. Selecciona el dominio de la web de comercio.
5. Busca **POESESSID**, selecciona su **Value** y cópialo. Pega el valor en el campo **POESESSID** de POEFixer. Copia solo el valor, sin el nombre de la cookie.
6. Si necesitas otras cookies, marca **Cookies adicionales** e introdúcelas en el campo que aparece, por ejemplo `name=value; name2=value2`. Puedes incluir `cf_clearance` aquí si lo necesitas.
7. Haz clic fuera del campo. Los cambios se guardan automáticamente. Usa el botón del ojo para comprobar lo que introdujiste.

El formulario de cookies de la aplicación de escritorio no tiene botones **Save** ni **Check cookies**. Si indica que un cambio no se ha guardado porque el comercio está activo, detén el comercio y espera la confirmación de guardado.

Para el uso normal, deja **Cookies adicionales** desmarcado: POESESSID es obligatorio y las demás cookies son opcionales. Al desmarcarlo se conserva el texto guardado, pero deja de usarse. Si las cookies pegadas contienen otra POESESSID, el campo principal **POESESSID** tiene prioridad. Las cookies adicionales se aplican a la sesión común de la aplicación; los grupos con POESESSID propia mantienen sus propias sesiones. En el modo **Agente TLS remoto**, las cookies adicionales solo se aplican a las peticiones que envía la propia aplicación; el agente solo usa POESESSID.

<a id="group-poesessid"></a>

## POESESSID de un grupo

Un grupo de búsquedas puede usar su propia POESESSID, por ejemplo una cuenta de comercio por grupo. Funciona con **Integrado (tls-client)** y **Agente TLS remoto**, y en TradeNode. La **Extensión del navegador** no la usa: siempre trabaja con la sesión del navegador en el que se ejecuta.

1. Copia la POESESSID de la cuenta que quieras para ese grupo, como en [Copiar e introducir cookies](#copy).
2. En **Enlaces de Comercio**, pulsa el botón de controles deslizantes del grupo (**Configuración del grupo**) y pega el valor en **POESESSID**. Haz clic fuera del campo; se guarda solo. El botón del ojo muestra el valor y la goma (**Borrar**) lo borra.
3. Aparece una llave en el encabezado del grupo.

- Las búsquedas en vivo y la carga de anuncios del grupo usan su propia POESESSID. Las compras siempre usan la POESESSID común de **Cookies de Trade**, que sigue siendo necesaria.
- Los grupos sin POESESSID propia usan la común. Como máximo 10 grupos pueden tener una propia.
- Cuando la cambias, las búsquedas en marcha del grupo se reconectan solas con el nuevo valor en cuanto termina la compra en curso. Una búsqueda en marcha que muevas a un grupo con otra POESESSID se reconecta de la misma forma.
- Si la web de comercio rechaza la POESESSID propia de un grupo, solo se detienen las búsquedas que la usan (en todos los grupos con esa POESESSID), la llave de su grupo se vuelve roja y POEFixer muestra un mensaje. Un grupo cuya POESESSID es igual a la común cuenta como la común. Con **Comercio detenido** activado en **Configuración → Notificaciones**, el mensaje también llega a Discord o Telegram. Copia una POESESSID nueva, pégala en **Configuración del grupo** y vuelve a iniciar el grupo.
- En el reino coreano, mientras **Cookies adicionales** esté marcado y rellenado, todas las búsquedas usan las cookies comunes y el campo del grupo está desactivado.
- En TradeNode, el engranaje de un grupo (**Group settings**) tiene el mismo campo, **POESESSID for this group**. Una llave gris en el encabezado del grupo indica que tiene su propia POESESSID; una roja, que la web de comercio la rechazó y que las búsquedas de ese grupo se detuvieron. La sección **Notifications** del panel puede avisarte por Discord, Telegram o con una ventana emergente (**Group POESESSID refused**).

<a id="korean-realm"></a>

## Reino coreano

Para la fuente integrada, marca **Cookies adicionales** si la web coreana rechaza POESESSID por sí sola. En las herramientas de desarrollo del navegador, abre **Network**, selecciona una petición a la web coreana y copia el valor completo de **Request Headers → Cookie** en el campo que aparece. Si también rellenas el campo principal **POESESSID**, su valor tiene prioridad.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Ayuda

| Problema | Qué hacer |
|---|---|
| No aparece la sección Trade Cookies | Comprueba la fuente de datos. Browser extension la oculta porque inicias sesión mediante el navegador. |
| La web rechaza la sesión o muestra **401** | Inicia sesión de nuevo con la cuenta correcta y copia una POESESSID nueva. |
| La llave de un grupo está roja | La web de comercio rechazó la POESESSID de ese grupo. Copia una nueva de la cuenta que usa ese grupo, pégala en **Configuración del grupo** e inicia el grupo. Consulta [POESESSID de un grupo](#group-poesessid). |
| El comercio integrado muestra **403** o una comprobación del navegador | Abre la web en el navegador elegido, completa la comprobación y actualiza las cookies. |
| Las cookies están introducidas, pero el comercio no empieza | Comprueba la [configuración de comercio](wiki_es#trade) y el estado de la cuenta. Las cookies no conectan a tu personaje al juego. |

[Volver a la guía](wiki_es) · [Trade Bridge](Trade-Bridge-ES) · [Más ayuda](wiki_es#help)