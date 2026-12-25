# Cookies de comercio

Esta página es para POE2Fixer, el programa para Path of Exile 2, y para TradeNode. Para Path of Exile 1, lee [Cookies de comercio para POE1Fixer](POE1-Trade-Cookies-ES).

[Todos los idiomas](Home) · [Guía de uso](wiki_es) · [Configurar el comercio](wiki_es#trade) · [TradeNode](TradeNode-ES)

Las cookies permiten a POEFixer usar tu sesión de la web de comercio. Cópialas de la misma cuenta del juego con la que vas a comerciar. Mantén sus valores en privado.

[Elegir configuración](#setup) · [Copiar cookies](#copy) · [POESESSID de grupo](#group-poesessid) · [Reino coreano](#korean-realm) · [Ayuda](#help)

<a id="browser-selection"></a>
<a id="setup"></a>

## Elegir tu configuración

| Tu configuración | Qué introducir |
|---|---|
| **Extensión del navegador** | No hace falta copiar nada. Inicia sesión en la web de comercio en tu navegador. Consulta [Trade Bridge](Trade-Bridge-ES). |
| **Integrado (tls-client)** | **POESESSID**, en **Comercio → Configuración → Cookies de Trade**. **Cookies adicionales** es opcional. |
| **Agente TLS remoto** | **POESESSID** en la misma página. El agente solo usa POESESSID. |
| TradeNode | El **POESESSID** de esa cuenta en el panel web. Consulta [POESESSID en TradeNode](TradeNode-ES#tradenode-poesessid). |

Los grupos de búsquedas también pueden tener su propio POESESSID con **Integrado (tls-client)** y **Agente TLS remoto**, y en TradeNode. Consulta [POESESSID de grupo](#group-poesessid).

<a id="how-to-get-them"></a>
<a id="copy"></a>

## Copiar e introducir las cookies

1. Detén el comercio activo antes de cambiar las cookies del programa de escritorio.
2. Para la fuente de datos integrada, elige **Google Chrome** o **Firefox** en **Navegador**. Copia las cookies de ese mismo navegador en este PC.
3. Abre en el navegador la [web de comercio oficial de PoE 2](https://pathofexile2.com/trade), inicia sesión y completa cualquier comprobación del navegador.
4. Pulsa F12. En Chrome, abre Application → Cookies. En Firefox, abre Storage → Cookies. Selecciona `pathofexile2.com`, no otro sitio de Path of Exile.
5. Busca **POESESSID**, selecciona su **Value** y cópialo. Pega el valor en el campo **POESESSID** de POEFixer. Copia solo el valor, sin el nombre de la cookie. También puedes pegar una línea Cookie entera: el programa saca de ella el POESESSID. Un texto sin un POESESSID completo se rechaza, y el guardado se conserva.
6. Si necesitas otras cookies, marca **Cookies adicionales** e introdúcelas en el campo que aparece, por ejemplo `name=value; name2=value2`. Aquí puedes incluir `cf_clearance` si hace falta.
7. Haz clic fuera del campo. Los cambios se guardan solos. Usa el botón del ojo para revisar lo que has escrito.

El formulario de cookies no tiene ningún botón para guardar ni para comprobar las cookies. Si dice **Aún no guardado: hay una operación de intercambio en curso. El cambio se aplicará en cuanto termine.**, espera a que termine la operación de comercio o detén el comercio.

Deja **Cookies adicionales** sin marcar en el uso normal: el POESESSID es obligatorio y las demás cookies son opcionales. Al desmarcarla se conserva el texto guardado pero se deja de usar. Si las cookies pegadas contienen un POESESSID distinto, tiene prioridad el campo principal **POESESSID**. Las cookies adicionales se aplican a la sesión común de la aplicación; los grupos con su propio POESESSID conservan sus sesiones. En el modo **Agente TLS remoto**, las cookies adicionales se aplican solo a las peticiones que envía la propia aplicación; el agente solo usa POESESSID.

<a id="group-poesessid"></a>

## POESESSID de grupo

Un grupo de búsquedas puede usar su propio POESESSID, por ejemplo una cuenta de comercio por grupo. Esto funciona con **Integrado (tls-client)** y **Agente TLS remoto**, y en TradeNode. La **Extensión del navegador** no lo usa: siempre usa la sesión del navegador en el que funciona.

1. Copia el POESESSID de la cuenta que quieres para ese grupo, como en [Copiar e introducir las cookies](#copy).
2. En **Comercio → Enlaces**, pulsa el botón de los controles deslizantes del grupo (**Configuración del grupo**) y pega el valor en **POESESSID**. Haz clic fuera del campo; se guarda solo. El botón del ojo muestra el valor; la goma de borrar (**Borrar**) lo borra.
3. En la cabecera del grupo aparece una llave.

- Las búsquedas en vivo y las consultas de publicaciones del grupo usan su propio POESESSID. Las compras usan siempre el POESESSID común de **Cookies de Trade**, que sigue siendo obligatorio.
- Con **Memoria (Modo Usuario)**, el POESESSID del grupo tiene que ser de la cuenta que compra. El grupo encuentra los objetos con su propio POESESSID, pero el viaje hasta el vendedor usa el común. Si el grupo tiene otra cuenta, la web de comercio rechaza el viaje con HTTP 400 "Invalid query" y POEFixer detiene todo el comercio. Borra el POESESSID del grupo, para que una sola cuenta busque y compre. Buscar con una cuenta y comprar con otra funciona con **Paquetes (Snipe por paquetes)**: ahí el viaje va por el juego.
- Los grupos sin POESESSID propio usan el común. Como máximo 10 grupos pueden tener el suyo.
- Cuando lo cambias, las búsquedas en marcha del grupo se reconectan solas con el valor nuevo, después de que termine una compra en curso. Al mover una búsqueda en marcha a un grupo con otro POESESSID, se reconecta de la misma forma.
- Si la web de comercio rechaza el POESESSID propio de un grupo, solo se detienen las búsquedas que lo usan (todos los grupos con ese POESESSID), la llave de su grupo se pone roja y POEFixer muestra un mensaje. Un grupo cuyo POESESSID es igual al común cuenta como el común. Con **Comercio detenido** activado en **Configuración → Notificaciones**, el mensaje llega también a Discord o Telegram. Copia un POESESSID nuevo, pégalo en **Configuración del grupo** y vuelve a iniciar el grupo.
- En el reino coreano, mientras **Cookies adicionales** está marcada y rellena, todas las búsquedas usan las cookies comunes y el campo del grupo está desactivado.
- En TradeNode, el engranaje de un grupo (**Group settings**) tiene el mismo campo, **POESESSID for this group**. Una llave gris en la cabecera del grupo significa que el grupo tiene su propio POESESSID; una llave roja significa que la web de comercio lo rechazó y que se detuvieron las búsquedas de ese grupo. La sección **Notifications** del panel puede avisarte de ello en Discord, en Telegram o con una ventana emergente (**A POESESSID was refused**).

<a id="korean-realm"></a>

## Reino coreano

Para la fuente de datos integrada, marca **Cookies adicionales** si la web de comercio coreana rechaza el POESESSID solo. En las herramientas de desarrollador de tu navegador, abre Network, selecciona una petición a la web de comercio coreana y copia en el campo que aparece el valor completo de Request Headers → Cookie. Si además rellenas el campo principal **POESESSID**, su valor tiene prioridad.

<a id="checking-the-cookies"></a>
<a id="when-to-refresh"></a>
<a id="security"></a>
<a id="help"></a>

## Ayuda

| Problema | Qué hacer |
|---|---|
| Falta la sección Cookies de Trade | Revisa la fuente de datos. El modo de extensión del navegador la oculta porque inicias sesión a través del navegador. |
| La web de comercio rechaza la sesión o muestra 401 | Vuelve a iniciar sesión con la cuenta correcta y copia un POESESSID nuevo. Cógelo de `pathofexile2.com`, no de otro sitio de Path of Exile. Después no cierres la sesión en el navegador: eso termina la sesión que copiaste. |
| Una búsqueda encuentra objetos, pero todos los viajes fallan con HTTP 400 "Invalid query" | Con **Memoria (Modo Usuario)**, mira si el grupo de la búsqueda tiene el POESESSID de otra cuenta. Si es así, bórralo en **Configuración del grupo**. Si no, comprueba que tu personaje esté en la liga de la búsqueda y que el POESESSID común sea de la cuenta que juega. Mira [POESESSID de grupo](#group-poesessid). |
| Tengo que introducir un POESESSID nuevo una y otra vez | La web de comercio termina las sesiones por su cuenta, a menudo después de las actualizaciones del juego. No hay un tiempo fijo. Cerrar la sesión en el navegador también la termina, y también copiarlo de www.pathofexile.com en vez de `pathofexile2.com`. Con **Extensión del navegador** no hay nada que copiar. |
| "POESESSID refused" aunque la búsqueda muestra **Monitoreando** | El comercio de Path of Exile 2 se trasladó a `pathofexile2.com`: un valor de www.pathofexile.com se rechaza. Copia uno nuevo de `pathofexile2.com` en el campo principal (**Cookies de Trade** en el programa, la cuenta en TradeNode) y en cada grupo que tenga el suyo. En el programa, las compras usan siempre el campo principal. |
| Las búsquedas se quedan en **Vinculando...** | Copia un POESESSID nuevo. Si eso no ayuda, mira [Una búsqueda se queda en Vinculando](wiki_es#search-does-not-connect). |
| La llave de un grupo está roja | La web de comercio rechazó el POESESSID de ese grupo. Copia uno nuevo de la cuenta que usa ese grupo, pégalo en **Configuración del grupo** y vuelve a iniciar el grupo. Consulta [POESESSID de grupo](#group-poesessid). |
| El comercio integrado muestra 403 o una comprobación del navegador | Abre la web en el navegador seleccionado, completa la comprobación y renueva las cookies. |
| Las cookies están introducidas, pero el comercio no puede empezar | Revisa la [configuración del comercio](wiki_es#trade) y el estado de la cuenta. Las cookies no inician la sesión de tu personaje en el juego. |

[Volver a la guía de uso](wiki_es) · [Trade Bridge](Trade-Bridge-ES) · [Más ayuda](wiki_es#help)
