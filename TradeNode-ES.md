# Guía de TradeNode

[Todos los idiomas](Home) · [Trade Bridge](Trade-Bridge-ES) · [Cookies de comercio](Trade-Cookies-ES)

Esta página trata de **TradeNode**, el servicio que comercia por ti en nuestros servidores y que se gestiona en el panel web. No trata del programa POEFixer de tu PC: ese tiene su propia [guía](wiki_es).

El panel está en inglés, así que aquí cada botón y cada mensaje están escritos exactamente como los ves allí.

<a name="contents"></a>

## Contenido

| Quiero… | Abrir |
|---|---|
| Saber qué es y qué hace TradeNode | [Qué es TradeNode](#tradenode) |
| Configurarlo desde cero hasta la primera compra | [Primera configuración](#tradenode-first-setup) |
| Activar o desactivar una función | [Activar o desactivar cualquier función](#tradenode-switches) |
| Leer mis resultados | [Overview y estadísticas](#tradenode-overview) |
| Añadir, iniciar, detener o sustituir una cuenta del juego | [Cuentas del juego](#tradenode-accounts) |
| Conservar mis búsquedas cuando cambio de cuenta | [Exportar e importar búsquedas](#tradenode-import) |
| Saber por qué se cayó la cuenta | [Volver a iniciar sesión sola](#tradenode-relogin) |
| Hacer que las cuentas se turnen solas | [Horario](#tradenode-schedule) |
| Añadir búsquedas, grupos y filtros | [Búsquedas y grupos](#tradenode-searches) |
| Captar publicaciones que la búsqueda en vivo no vio | [Search refresh](#tradenode-search-refresh) |
| Guardar las compras en el alijo, reponer moneda, vigilar el oro | [Auto-stash y oro](#tradenode-auto-stash) |
| Poner las compras en mi tienda, mirar mi alijo | [Publicar en la tienda y Show stash](#tradenode-shop) |
| Colocar órdenes en el Currency Exchange | [Currency Exchange](#tradenode-exchange) |
| Comprar más rápido a vendedores lejanos | [Velocidad y ayudantes](#tradenode-regional) |
| Ejecutar más búsquedas a la vez | [IP adicionales](#tradenode-ips) |
| Saber por qué falló una compra | [Trade Logs](#tradenode-logs) |
| Saber por qué fallan tantas compras, y por qué más por la tarde y la noche | [Por qué fallan las compras](#tradenode-why-lost) |
| Saber por qué se pierden los objetos muy buscados | [Objetos muy buscados](#tradenode-popular-items) |
| Saber por qué no se usó ningún ayudante | [Sin ayudante](#tradenode-no-helper) |
| Volver a poner en marcha el comercio | [El comercio se ha detenido](#tradenode-stopped) |
| Conseguir que la cuenta arranque | [La cuenta no arranca](#tradenode-not-starting) |
| Recibir mensajes en Discord o Telegram | [Notificaciones](#tradenode-notifications) |
| Pagar, renovar, canjear un vale | [Facturación](#tradenode-subscriptions) |
| Proteger mi cuenta web | [Seguridad de la cuenta web](#tradenode-security) |
| Contactar con el soporte, leer respuestas rápidas | [Actualizaciones, soporte y preguntas](#tradenode-help) |

<a name="tradenode"></a>

## Qué es TradeNode

TradeNode mantiene conectado tu personaje del juego en nuestros servidores y compra por ti, en Path of Exile 2 y en Path of Exile 1. El panel los llama **POE2** y **POE1**.

- No hay nada que instalar ni ningún cliente del juego que ejecutar. Necesitas un navegador web.
- Una vez iniciadas tus búsquedas, puedes cerrar el panel y apagar el ordenador.
- El programa POEFixer no tiene que estar en ejecución, y no lo necesitas para usar TradeNode.
- El panel está en [poefixer.trade](https://poefixer.trade).

El personaje no tiene que estar conectado en tu PC. No debe estarlo: TradeNode inicia la sesión de la cuenta por sí mismo, y solo una sesión puede usar una cuenta del juego a la vez.

Cada juego tiene su propia suscripción. Una suscripción ejecuta una cuenta del juego a la vez. Con una suscripción para cada juego, una cuenta de POE2 y una de POE1 funcionan al mismo tiempo.

<a name="tradenode-features"></a>

### Qué hace TradeNode

Todo esto funciona en nuestros servidores. Tu ordenador puede estar apagado y el juego cerrado.

- Inicia la sesión de tu cuenta del juego y mantiene conectado al personaje.
- Vigila tus búsquedas en vivo de la web de comercio oficial e intenta comprar cada publicación nueva: el personaje viaja hasta el vendedor, compra el objeto y vuelve a casa.
- Compra a vendedores lejanos a través de un [ayudante](#tradenode-regional) cercano a ellos, cuando hay uno disponible.
- Guarda las compras en tu propio alijo o en el alijo del gremio, respeta las casillas de la mochila que proteges y repone moneda en ellas ([Auto-stash](#tradenode-auto-stash)).
- Se detiene cuando el oro baja de tu **Minimum gold**.
- Anota cada intento en [Trade Logs](#tradenode-logs), con el resultado y el motivo.
- Hace que tus cuentas guardadas se turnen según el reloj ([Horario](#tradenode-schedule)).
- Te avisa de compras y problemas en Discord, en Telegram o en el panel ([Notificaciones](#tradenode-notifications)).
- Solo en POE2: pone las compras en tu tienda y coloca órdenes en el [Currency Exchange](#tradenode-exchange).

![Purchase statistics de TradeNode con los totales y las compras por ciudad del vendedor](https://i.imgur.com/Ur6KgT3.png)

TradeNode no puede prometer una compra: otro comprador siempre puede llegar primero. No tiene ningún tope de gasto, así que pon tus límites de precio en las propias búsquedas.

<a name="tradenode-does-not"></a>

### Lo que TradeNode no hace

- Solo comercia. No hay fabricación, ni radar ni otro overlay, ni plugins, y no juega por ti. Esas son funciones de los programas [POE2Fixer](wiki_es) y [POE1Fixer](POE1Fixer-ES) en tu PC.
- No existe Compra manual como en los programas. Solo compra lo que se publica después de iniciar una búsqueda, no lo que ya está a la venta.
- No hay tope de gasto.
- No hay ningún ajuste de proxy, y no puedes elegir dónde está una dirección IP. No necesitas un proxy: la cuenta inicia sesión desde nuestros servidores, no desde tu conexión.
- Dos cuentas del mismo juego no pueden comerciar a la vez.

<a name="tradenode-games"></a>

### En qué se diferencian POE2 y POE1

| Función | POE2 | POE1 |
|---|---|---|
| Web de comercio para las búsquedas y el POESESSID | pathofexile2.com | www.pathofexile.com |
| **Game realm** | Todos los reinos que muestra el panel; **Texas (US)** está marcado como **Best** | **Texas (US)** |
| Publicar los objetos comprados en tu tienda | Sí | No |
| **Show stash** | Sí | No |
| Sección **Currency Exchange** | Sí | No |
| **Force Teleport** | Sí | Cuando se ofrece en el panel |
| Pestañas del alijo que pueden recibir compras | Las pestañas que indiques | Las pestañas Normal, Premium y Quad que indiques |
| Alijo del gremio | Sí | Cuando se ofrece en el panel |

Un POESESSID copiado para un juego no funciona para el otro.

<a name="tradenode-switch-game"></a>

### Cambiar entre POE2 y POE1

El panel muestra un juego cada vez. Para cambiarlo, abre **Overview** y pulsa **POE2** o **POE1** en **TradeNode game**. La etiqueta junto al título de la página muestra el juego elegido.

Con una suscripción para cada juego, eso es todo: la cuenta de cada juego funciona por su cuenta.

Una suscripción ejecuta una cuenta a la vez. Para pasarla al otro juego:

1. Pulsa **Stop & release** en la cuenta que está en marcha y espera a que muestre **Stopped**.
2. Elige el otro juego en **TradeNode game**.
3. Abre **Game accounts** y pulsa **Start** en una cuenta de ese juego. La suscripción cambia sola.

Si el panel dice que la cuenta anterior está terminando su último trabajo, pulsa **Start** otra vez unos segundos más tarde. Si el mensaje sigue, mira [Una cuenta está terminando su último trabajo](#tradenode-last-work).

[Volver al índice](#contents)

<a name="tradenode-first-setup"></a>

## Primera configuración

Necesitas: una cuenta web, una suscripción de TradeNode, una cuenta del juego con un personaje, el **POESESSID** de esa cuenta, y moneda y oro en el juego.

<a name="tradenode-register"></a>

### Registrarte e iniciar sesión

1. Abre [poefixer.trade/account/register](https://poefixer.trade/account/register).
2. Escribe tu dirección de correo y una contraseña de al menos 10 caracteres, o pulsa **Continue with Google**.
3. Abre el enlace del correo de confirmación. Funciona durante 24 horas.

Hasta que no confirmes la dirección no puedes comprar, ni añadir una cuenta del juego, ni iniciarla. Si el correo no ha llegado, mira en la carpeta de spam y después pulsa **Send the link again** en el panel.

Si no puedes iniciar sesión: pulsa **Forgot your password?** en la página de inicio de sesión. Si la autenticación en dos pasos está activada, también necesitas el código de tu aplicación de autenticación o un código de recuperación.

El correo trae un enlace que funciona durante una hora. Al elegir con él una contraseña nueva también queda confirmada tu dirección de correo, si aún no lo estaba. El correo de confirmación anterior ya no hace falta: su enlace dice "This link is no longer valid", y puedes ignorarlo.

<a name="tradenode-prepare"></a>

### Preparar la cuenta del juego

Haz esto una vez en el cliente normal del juego y después sal del juego.

1. POE2: cómprale tú un objeto a Ange. Hasta que no hagas esa primera compra a mano, todas las compras del servicio terminan como **Buy failed**.
2. Saca de la mochila los objetos de misión.
3. Pon en la mochila, o en una pestaña del alijo desde la que TradeNode pueda reponerla, la moneda con la que pagan tus búsquedas.
4. Ten suficiente oro. Cada compra cuesta oro.
5. Deja al personaje en su propio escondite.
6. Sal del juego. Solo una sesión puede usar la cuenta a la vez.

El **Overview** del panel muestra la misma lista de comprobación para POE2. Para comprar rápido, sigue también [estos ajustes](#tradenode-fast-setup).

<a name="tradenode-add-account"></a>

### Añadir la cuenta e iniciarla

1. Abre **Billing**. En **Subscription**, pulsa **Buy 30 days for POE2** o **Buy 30 days for POE1**, o [canjea un vale](#tradenode-vouchers).
2. En el **Overview**, elige el juego en **TradeNode game**.
3. Abre **Game accounts**. En **Add a game account**, rellena **Name** (solo para ti), **Game account email** y **Game account password**. No se puede iniciar sesión a través de Steam: la cuenta del juego necesita su propio correo y su propia contraseña.
4. Elige el **Game realm**. En POE2, deja **Texas (US)**, marcado como **Best**. Un reino fuera de Estados Unidos hace las compras mucho más lentas, y el panel te pide que lo confirmes.
5. Deja marcado **Save this password so the account can sign itself back in**. Sin eso tienes que escribir la contraseña en cada inicio y después de cada sesión perdida.
6. Pulsa **Add account** y después **Start**.
7. Si la tarjeta muestra **Code needed**, escribe en **Sign-in code** el código que el juego te envió por correo y pulsa **Send the code**.
8. Si muestra **Character needed**, pulsa el personaje con el que jugar.
9. Espera a ver **Online**.

<a name="tradenode-first-search"></a>

### Añadir la primera búsqueda

1. Copia el **POESESSID** de la misma cuenta del juego. Mira [cómo copiarlo](Trade-Cookies-ES#copy). Para POE2 cópialo de pathofexile2.com, para POE1 de www.pathofexile.com. Mantén la sesión iniciada ahí: si la cierras, el POESESSID deja de servir.
2. Abre **Trade**, abre la cuenta y pega el valor en **POESESSID**, en su cabecera. Haz clic fuera del campo para guardarlo.
3. En la web de comercio, crea una búsqueda concreta con un límite de precio y copia su dirección.
4. En **Trade**, pulsa **Add a search** (la lupa con un signo más), pega la dirección en **Live search address** y pulsa **Save and close**.
5. Comprueba [Auto-stash](#tradenode-auto-stash) y **Minimum gold**. En una cuenta nueva, Auto-stash está activado y puede usar cualquier pestaña del alijo, y **Minimum gold** es 50 000. Con menos oro, la cuenta se detiene.
6. Pulsa **Start this search**. Funciona cuando muestra **Monitoring**.
7. Después del primer intento, pulsa **Trade log of this account** y lee el resultado.

Empieza con una sola búsqueda. Añade más cuando las compras salgan bien.

[Volver al índice](#contents)

<a name="tradenode-switches"></a>

## Activar o desactivar cualquier función

Los ajustes se guardan solos salvo que la tabla diga otra cosa.

| Función | Activar | Desactivar |
|---|---|---|
| Una cuenta del juego | **Game accounts** → **Start** | **Stop & release** |
| Una búsqueda | **Trade** → **Start this search** en su fila | **Stop this search** |
| Todas las búsquedas de una cuenta o de un grupo | **Start every search of this account**, **Start every search in this group** | El mismo botón mientras alguna de ellas está en marcha |
| Volver a iniciar sesión sola | Marca **Save this password so the account can sign itself back in**; pon **Attempts after a session drop** por encima de 0 | Pon **Attempts after a session drop** en 0 |
| Horario | **Game accounts** → **Schedule** → **Manual** o **Auto**, **Save schedule** | **Off**, **Save schedule** |
| Filtro de moneda | **Edit this search** → **Enable currency filter** | Desmárcalo |
| Search refresh de una búsqueda | **Edit this search** → **Also refresh this search** | Desmárcalo |
| POESESSID propio de un grupo | **Group settings** → **POESESSID for this group** | **Remove this group’s POESESSID** |
| IP propia de un grupo | **Group settings** → **Group IP** → **Auto** o una IP | **Common IP** |
| **Force Teleport** | Márcalo en los ajustes de comercio de la cuenta | Desmárcalo |
| Auto-stash | **Deposit the backpack into the stash after buying** | Desmárcalo |
| Una casilla protegida | Pulsa la casilla en **Protected inventory slots** | Pulsa una casilla anterior, o **Clear all** |
| Moneda en una casilla protegida | Haz clic derecho en la casilla (mantén pulsado en un teléfono) → elige la moneda → **Apply** | Clic derecho → **Clear** |
| Parar con poco oro | **Minimum gold** por encima de 0 | 0 |
| Publicar en la tienda lo de una búsqueda (POE2) | **Edit this search** → **List the bought item in my shop** | Desmárcalo |
| Publicar en la tienda lo de un grupo (POE2) | **Group settings** → **Shop listing for this group** | Desmárcalo |
| Ventana del alijo (POE2) | **Show stash** en la cabecera de la cuenta | Desmárcalo |
| Currency Exchange (POE2) | **Currency Exchange** → **Options** → **The rules run on this account**, y al menos una regla activada. La casilla está marcada al principio | Desmárcalo |
| Exchange sin comerciar (POE2) | **Start exchange only** | **Turn trading back on** |
| Un ayudante que compraste | **Helpers** → **Use this helper for my purchases** | Desmárcalo |
| Una plaza de Super Helper | **Helpers** → **Use this slot for my purchases** | Desmárcalo |
| Renovación automática de una suscripción | **Billing** → **Renew POE2 automatically from my balance**, igual para POE1 | Desmárcalo |
| Renovación automática de una IP adicional | **Auto-renew** en la IP | Desmárcalo |
| Mensajes sobre un evento | **Notifications** → marca el evento en la columna de Discord, Telegram o ventana emergente | Desmárcalo |
| Ventanas emergentes en el panel | **Show pop-ups on this panel** | Desmárcalo |
| Inicio de sesión en dos pasos | **Settings** → **Set up authenticator** | **Turn off two-factor** |

Los ayudantes incluidos en tu suscripción no tienen interruptor: se usan solos.

[Volver al índice](#contents)

<a name="tradenode-easy"></a>
<a name="tradenode-overview"></a>

## Overview y estadísticas

**Overview** es la primera página del panel. Contiene la elección **TradeNode game**, el estado de tu suscripción, la lista de comprobación de la configuración (POE2) y **Purchase statistics**.

**Purchase statistics** cubre los últimos 15 días del juego elegido: intentos, compras, fallos, porcentaje de éxito, tiempo medio, dónde compras, a través de qué pasaron las compras, lo que has gastado y la actividad por día.

Cómo cuenta:

- Las publicaciones que se saltaron no son intentos.
- Una compra que otro cliente de TradeNode hizo antes no se cuenta como fallo tuyo.
- Las cuentas que borraste siguen incluidas.
- El historial que borraste con **Clear Trade Logs** no se cuenta.

El panel se actualiza solo. No tienes que recargarlo.

El menú: **Overview**, **Game accounts**, **Trade**, **Currency Exchange** (POE2), **Notifications**, **Billing**, **Helpers**, **Settings**, **Changelog**.

[Volver al índice](#contents)

<a name="tradenode-accounts"></a>

## Cuentas del juego

Puedes guardar hasta 10 cuentas del juego para cada juego. De cada juego funciona una cuenta a la vez, con uno de sus personajes. Con dos o más, el panel muestra mosaicos; **Runs now** marca la que está en marcha.

Dos cuentas del mismo juego nunca funcionan juntas, tampoco con dos suscripciones. Una segunda suscripción es para el otro juego: entonces una cuenta de POE2 y una de POE1 funcionan al mismo tiempo.

- Añadir otra: rellena otra vez **Add a game account**.
- Ejecutar otra: pulsa **Stop & release** en la que está en marcha, espera a **Stopped** y pulsa **Start** en la otra. O usa el [Horario](#tradenode-schedule).
- La otra se rechaza porque la cuenta anterior "is finishing its last work" (está terminando su último trabajo): pulsa **Start** otra vez después de 10 segundos. Si sigue rechazada después de dos minutos: inicia de nuevo la cuenta que funcionó la última, con sus búsquedas desactivadas, detenla cuando esté **Online** y después inicia la que quieres. [Paso a paso](#tradenode-last-work).
- Sustituir una: pulsa **Stop & release** y después **Delete**. Con ella se borran sus datos de inicio de sesión guardados. La siguiente cuenta que añadas para este juego empieza con una copia de sus ajustes, grupos y búsquedas, desactivados. El POESESSID no se copia: pega el de la cuenta nueva. Comprueba la liga de las búsquedas antes de iniciarlas.
- Conservar las dos cuentas y llevarte las búsquedas: [expórtalas e impórtalas](#tradenode-import) en la otra cuenta.
- Jugar con otro personaje: pulsa **Choose a different character next time** en la cuenta que está en marcha, después **Stop & release** y **Start**. El panel pregunta qué personaje usar. En una cuenta detenida, en su lugar vacía el campo **Character** en **Account & session**.
- Cambiar el nombre, el reino, el correo o la contraseña: detén la cuenta y abre **Account & session**. Los cambios se guardan solos. En una cuenta guardada no hace falta rellenar nada ahí: **New game account email** y **New password** se muestran siempre vacíos, y si los dejas vacíos se conservan los datos guardados. Solo **Name** no puede estar vacío. Si el panel dice "Enter a name of 1–64 characters", recarga la página y el nombre guardado vuelve a aparecer; hasta entonces **Start** se rechaza.
- Quitar la contraseña guardada: detén la cuenta y pulsa **Forget the saved password**. Después, la cuenta ya no puede volver a iniciar sesión sola.

Si **Stop & release** no hace nada, o el botón vuelve atrás, recarga la página y púlsalo otra vez.

<a name="tradenode-last-work"></a>

### Una cuenta está terminando su último trabajo

Una suscripción ejecuta una cuenta a la vez, así que pasa de una cuenta a otra: entre tus cuentas de un mismo juego, y entre POE2 y POE1 cuando una sola suscripción sirve para los dos. Justo después de **Stop & release**, el panel puede rechazar **Start** en la cuenta siguiente: "The account that used your subscription before is finishing its last work." (La cuenta que usaba antes tu suscripción está terminando su último trabajo.) Se refiere a la cuenta que funcionó la última, sea del juego que sea.

Durante unos segundos es normal: pulsa **Start** otra vez después de 10 segundos. Si había una compra en marcha cuando pulsaste **Stop & release**, la cuenta la termina primero y tarda un poco más.

Si sigue rechazada después de dos minutos:

1. En **Trade**, en la cuenta que funcionó la última, pulsa **Stop every search of this account**. Si no, sus búsquedas vuelven a comprar en cuanto esté **Online**. 10 minutos después de detener la cuenta se desactivan solas: entonces déjalas desactivadas. Si la cuenta es del otro juego, elige antes ese juego: **Overview** → **TradeNode game**.
2. En **Game accounts**, pulsa **Start** en esa cuenta y espera a que muestre **Online**.
3. Pulsa **Stop & release** y espera a que muestre **Stopped**.
4. Pulsa **Start** en la cuenta que quieres. Si el mensaje sale otra vez, pulsa **Start** de nuevo después de 10 segundos.

Si no ayuda, escribe al soporte y di el nombre de las dos cuentas.

<a name="tradenode-account-states"></a>

### Estados de la cuenta

| Estado | Qué significa | Qué hacer |
|---|---|---|
| **Stopped** | La cuenta no está en marcha. | Pulsa **Start**. |
| **Starting** | Está iniciando sesión. Normalmente tarda menos de un minuto. | Espera. |
| **Code needed** | El juego envió un código por correo. | Escríbelo en **Sign-in code** y pulsa **Send the code**. |
| **Character needed** | El juego pregunta con qué personaje jugar. | Pulsa el personaje. La lista puede tardar unos segundos. |
| **Password needed** | Se necesita otra vez la contraseña y no está guardada. | Escríbela y pulsa **Sign in**. |
| **Online** | El personaje está en el juego. | Nada. Las búsquedas pueden funcionar. |
| **Failed** | El inicio de sesión o la sesión falló. La tarjeta muestra el motivo. | Lee el motivo, comprueba el correo, la contraseña y el reino, pulsa **Stop & release** y después **Start**. |
| **Blocked** | No volverá a intentarlo sola. La tarjeta muestra el motivo. | Arregla el motivo, pulsa **Stop & release** y después **Start**. |
| **Out of touch** | El panel perdió el contacto con el servidor que ejecuta la cuenta. Ves el último estado conocido. | Espera: vuelve solo. Si dura, escribe al soporte. |

**Recent activity** en la tarjeta enumera lo que pasó. La pestaña **Session** muestra inicios de sesión y desconexiones, **Trade** muestra compras y paradas. Las notas sobre comercio, arranques y paradas se guardan 7 días, las demás 24 horas. **Clear** vacía solo la pestaña en la que estás.

<a name="tradenode-relogin"></a>

### Volver a iniciar sesión sola

Cuando se cae la sesión del juego, la cuenta vuelve a iniciar sesión sola. No tienes que pulsar **Start** cada vez. Una caída de vez en cuando es normal: los servidores del juego terminan sesiones, y después de un viaje que falló en el vendedor puede que la cuenta también tenga que iniciar sesión otra vez.

Dos ajustes en la tarjeta de la cuenta en **Game accounts**, en **Automatic re-sign-in**:

- **Attempts after a session drop**: de 0 a 20, 3 al principio. 0 lo desactiva. Si la cuenta se queda a menudo desconectada, súbelo.
- **Wait between attempts**: de 3 a 120 segundos, 10 al principio.

Solo funciona del todo con la contraseña guardada. Si el juego pide un código o elegir personaje, sigue haciendo falta que actúes tú: la tarjeta lo muestra y se envía un mensaje **Waiting for you**.

Las búsquedas en marcha esperan mientras tanto como **Paused**. Si el personaje no ha vuelto al juego en 10 minutos, las búsquedas se desactivan y recibes un mensaje **Searches stopped**. Vuelve a iniciarlas tú. En POE1 no cuenta el tiempo en el que la cuenta está volviendo a iniciar sesión sola.

¿No volvió sola? Abre **Recent activity** → **Session** en la tarjeta y busca el motivo:

| Motivo | Qué hacer |
|---|---|
| Se agotaron todos los intentos. La cuenta de intentos solo empieza de nuevo cuando la cuenta ha estado un minuto en el juego. | Pulsa **Start**. Sube **Attempts after a session drop**. |
| **Attempts after a session drop** está en 0 | Ponlo por encima de 0 y pulsa **Start**. |
| La contraseña no está guardada, o se necesita un código o un personaje | Responde en la tarjeta. Guarda la contraseña. |
| Alguien inició sesión en la cuenta | Sal del juego allí y pulsa **Start**. |
| El juego limita los inicios de sesión | Espera unos minutos y pulsa **Start** una vez. |
| El texto dice que nunca se aprendió el terreno de la zona | El personaje está en un lugar al que el servicio no puede entrar. En el cliente del juego, llévalo a su propio escondite, sal del juego y pulsa **Start**. |

Si se cae una y otra vez sin un motivo que veas, escribe al soporte con el texto y la hora.

<a name="tradenode-play-yourself"></a>

### Jugar tú con la cuenta

1. Pulsa **Stop & release** y espera a **Stopped**.
2. Juega. Tus búsquedas esperan como **Paused**.
3. Sal del juego y pulsa **Start**.

Si la cuenta vuelve al juego en menos de 10 minutos, las búsquedas siguen. Si no, se desactivan y las inicias tú de nuevo.

Si entras en el juego sin detener antes la cuenta, el juego termina la sesión de TradeNode, y se puede perder una compra en curso. Con un horario activado, **Stop & release** solo se mantiene hasta que empiece la siguiente franja.

[Volver al índice](#contents)

<a name="tradenode-schedule"></a>

## Horario

La tarjeta **Schedule** en **Game accounts** inicia y detiene tus cuentas del juego elegido a horas fijas, todos los días. Las horas están en la zona horaria de tu navegador.

1. Elige el modo: **Off**, **Manual** o **Auto**.
2. **Manual**: pulsa **Add a window** para una cuenta y elige **From** y **To**. Una franja dura al menos 30 minutos, puede pasar de la medianoche, y una cuenta puede tener hasta 6.
3. **Auto**: el día se reparte a partes iguales entre las cuentas, desde las 00:00. Cambia el orden con las flechas. Desmarca **Takes part** para dejar fuera una cuenta.
4. Pulsa **Save schedule**. Se aplica en menos de un minuto. **Undo changes** descarta lo que no has guardado.

Una cuenta debe estar marcada como **Ready**. Si muestra **Sign in once first**: guarda su contraseña, pulsa **Start** a mano, escribe el código, elige el personaje, espera a **Online** y detenla.

Conviene saber:

- **Stop & release** se mantiene hasta que empiece la siguiente franja.
- Durante una franja no puedes iniciar a mano otra cuenta del mismo juego.
- Una cuenta iniciada a mano en tiempo libre funciona hasta la siguiente franja.
- Con una sola suscripción, las franjas de POE1 y de POE2 no pueden solaparse, y **Auto** ocupa el día entero.

<a name="tradenode-schedule-failed"></a>

### Falló un inicio de sesión programado

Recibes el mensaje **Scheduled sign-in failed**. No se inicia nada más en esa franja. La siguiente cuenta empieza a su hora.

| Motivo | Qué hacer |
|---|---|
| No hay contraseña guardada | Guarda la contraseña en la tarjeta de la cuenta. |
| No se conectó en 10 minutos | Abre la tarjeta: puede que haga falta un código, un personaje o una contraseña. La cuenta espera tu respuesta hasta que termine la franja. |
| El inicio de sesión terminó | Lee el motivo en la tarjeta, arréglalo y pulsa **Start** a mano una vez. |
| La suscripción no está activa o está congelada | Mira [Facturación](#tradenode-subscriptions). Por este motivo no se envía ningún mensaje: lo muestra la tarjeta **Schedule**. |
| La suscripción la está usando el otro juego | Detén la cuenta del otro juego, separa las franjas o añade una suscripción para este juego. |
| La cuenta anterior aún se estaba deteniendo, o el servidor no pudo tomarla | El horario sigue intentándolo mientras dure la franja. Si la cuenta sigue sin conectarse, pulsa **Start** a mano. Si se repite, escribe al soporte. |

[Volver al índice](#contents)

<a name="tradenode-searches"></a>

## Búsquedas y grupos

Todo lo de aquí está en **Trade**, en el panel de la cuenta del juego. Los botones son iconos: deja el puntero sobre uno para ver su nombre. Los ajustes se guardan solos.

<a name="tradenode-add-search"></a>

### Añadir e iniciar una búsqueda

1. Pulsa **Add a search** y pega la dirección en **Live search address**.
2. Opcional: **Description** (solo la ves tú) y **Group**.
3. Pulsa **Save and close** y después **Start this search**.

Direcciones aceptadas:

| Juego | Dirección |
|---|---|
| POE2 | `https://pathofexile2.com/trade/search/poe2/<league>/<search>` |
| POE1 | `https://www.pathofexile.com/trade/search/<league>/<search>` |

- La web de comercio de Path of Exile 2 se ha trasladado a pathofexile2.com. Una dirección copiada de la antigua (www.pathofexile.com/trade2) se sigue aceptando, pero un POESESSID de allí no: mira [POESESSID](#tradenode-poesessid).
- La liga de la dirección debe ser la liga de tu personaje.
- Una búsqueda de un juego no se puede añadir a una cuenta del otro.
- Si el panel dice que la dirección es demasiado larga, quita algunos filtros en la web de comercio y copia la dirección nueva.
- Una búsqueda solo arranca mientras el personaje está **Online**.
- **Edit this search** la cambia, **Log for this search** muestra sus intentos y **Remove this search** la borra.

Haz que cada búsqueda sea concreta y pon el límite de precio en la web de comercio. No hay tope de gasto.

<a name="tradenode-same-item"></a>

### Dos búsquedas encuentran el mismo objeto

No se estorban, y nada se compra dos veces. Una cuenta va a por un objeto cada vez. La búsqueda que informa del objeto primero inicia el viaje, y el mismo objeto de otra búsqueda se ignora. No tienes que borrar ninguna.

Un objeto que aparece mientras la cuenta está ocupada con otra compra:

- POE2: se guarda el más reciente y se intenta en cuanto la cuenta vuelve a estar lista, si solo han pasado unos segundos. Los demás se saltan.
- POE1: se salta.

Así que menos búsquedas y más concretas dejan la cuenta libre para los objetos que más quieres.

<a name="tradenode-limits"></a>

### Cuántas búsquedas

- En cada dirección IP funcionan 20 búsquedas a la vez, y 20 con cada POESESSID. Tu suscripción incluye una dirección IP.
- Para ejecutar más, un grupo necesita a la vez una [IP adicional](#tradenode-ips) y su propio POESESSID. Una cosa sin la otra no sirve.
- Una cuenta guarda hasta 100 grupos. Hasta 10 de ellos pueden tener su propio POESESSID.
- El panel muestra cuántas búsquedas puede guardar la cuenta, como "… of … searches", debajo de la lista. Las detenidas también cuentan. Es el número que puedes guardar, no el que funciona a la vez. No tienes que llenarlo: unas pocas búsquedas buenas bastan. Una cuenta puede guardar hasta 180 búsquedas. Si ya tiene más, las conserva todas, pero solo puedes añadir una nueva cuando queden menos de 180.
- Un cliente puede tener hasta 8 IP adicionales.

La propia web de comercio permite unas 20 búsquedas en vivo por cada POESESSID. Una búsqueda en vivo abierta en tu navegador con el mismo POESESSID ocupa una de esas plazas: ciérrala.

<a name="tradenode-poesessid"></a>

### POESESSID

El POESESSID de la cabecera de la cuenta debe pertenecer a la misma cuenta del juego cuya sesión inicia TradeNode. Copia solo el valor: mira [cómo copiarlo](Trade-Cookies-ES#copy).

- Para POE2 cópialo de pathofexile2.com, para POE1 de www.pathofexile.com.
- El comercio de Path of Exile 2 se trasladó de www.pathofexile.com a pathofexile2.com. Un POESESSID de la web antigua ya no funciona para POE2: las búsquedas o los viajes terminan como **POESESSID refused**. Inicia sesión en pathofexile2.com, copia uno nuevo y pégalo en la cabecera de la cuenta y en cada grupo que tenga el suyo.
- Haz clic fuera del campo para guardarlo. El botón del ojo muestra el valor guardado. Al vaciar el campo se quita.
- Mantén la sesión iniciada en la web de comercio en el navegador del que lo copiaste. Si cierras la sesión allí, el POESESSID termina.
- Si la web de comercio lo rechaza más adelante, por ejemplo después de una actualización del juego, vuelve a iniciar sesión allí y copia uno nuevo.

Un grupo puede tener su propio POESESSID, de otra cuenta de comercio: abre **Group settings** y pégalo en **POESESSID for this group**. Las búsquedas en vivo del grupo lo usan. Las compras las hace siempre la cuenta del juego que tiene la sesión iniciada. **Remove this group’s POESESSID** lo borra; el panel avisa antes si se fueran a detener búsquedas.

Una llave gris en la cabecera del grupo significa que tiene su propio POESESSID. Una llave roja significa que la web de comercio lo rechazó: pega uno nuevo y vuelve a iniciar el grupo. Mira también [POESESSID de grupo](Trade-Cookies-ES#group-poesessid).

<a name="tradenode-groups"></a>

### Grupos

- **Add a group** crea uno. Los nombres deben ser distintos.
- **Start every search in this group** inicia todas sus búsquedas. Mientras alguna está en marcha, el mismo botón las detiene.
- Arrastra una búsqueda sobre la cabecera de un grupo para moverla, o sobre **Ungrouped** para sacarla. Arrastra un grupo por su tirador para reordenar.
- **Group settings** (el engranaje) contiene **Name**, **POESESSID for this group**, **Group IP** cuando tienes una IP adicional, **Shop listing for this group** (POE2), **Export group** y **Delete group and its searches**.
- Al borrar se pregunta una vez más: **Delete group** borra el grupo con sus búsquedas, **Keep it** cancela.

<a name="tradenode-currency-filter"></a>

### Filtro de moneda

1. Abre **Edit this search** y marca **Enable currency filter**. La primera vez, lee la advertencia y pulsa **I understand**.
2. Pulsa **+ Add currency** para cada moneda con la que pagas, hasta 8.
3. Define **Min** y **Max**. 0 significa sin límite. Los dos extremos están incluidos.
4. Marca **Apply** en cada fila que quieras usar.

Un objeto con precio en una moneda sin fila marcada no se compra. La búsqueda sigue recibiendo esas ofertas, así que esto no sustituye a los filtros de la web de comercio: una búsqueda demasiado amplia puede seguir quedando como **Rate limited**.

El filtro no retrasa el viaje al vendedor: el precio llega con la oferta, que TradeNode lee en cualquier caso. Pero una oferta que el filtro rechaza también hay que leerla, y mientras tanto espera la siguiente oferta de la misma cuenta. Por eso, pon tu límite de precio también en la búsqueda de la web de comercio y deja este filtro como protección.

Para desactivarlo, desmarca **Enable currency filter**.

<a name="tradenode-force-teleport"></a>

### Force Teleport

**Force Teleport** es una casilla de los ajustes de comercio de la cuenta. Una cuenta nueva la tiene marcada. En POE1 solo aparece cuando se ofrece. TradeNode todavía tiene esta función.

- **Desactivado**: el personaje pide un viaje normal. Si el juego responde que otro comprador ya está comprando el objeto, lo pide una vez más y va de todos modos. El registro muestra entonces **Travel requests: 2**.
- **Activado**: pide ir de todos modos directamente, sin la petición normal.

Así que esos objetos se intentan en los dos casos. No hace que el objeto sea tuyo: normalmente se lo lleva el primer comprador. Desactivarlo tampoco te consigue más objetos: en nuestros datos no vimos ninguna diferencia.

El riesgo es tuyo. El programa POEFixer advierte sobre la misma función: puede provocar un baneo permanente de la cuenta del juego.

<a name="tradenode-search-refresh"></a>

### Search refresh

Una búsqueda en vivo se entera de una publicación solo en el momento en que la web de comercio la anuncia. Con Search refresh, TradeNode además repite la búsqueda por sí mismo, como si pulsaras Search en la web de comercio, cada pocos segundos o hasta una vez por minuto, y compra las publicaciones que acaban de aparecer.

- Es una segunda mirada, no una más rápida. La búsqueda en vivo sigue activada y sigue enterándose primero de la mayoría de las publicaciones. Search refresh capta las que no vio.
- Solo se compran publicaciones nuevas: las de los últimos minutos. Lo que ya estaba publicado cuando empezó a refrescar se salta.
- Después de una pausa de más de 10 minutos (una espera, o la cuenta fuera del juego) empieza de nuevo. Lo que se publicó durante la pausa también se salta.
- La búsqueda conserva su plaza entre las 20 búsquedas en marcha. Search refresh no ocupa ninguna plaza más.
- El [filtro de moneda](#tradenode-currency-filter) de la búsqueda se aplica también a estas publicaciones.

Para activarlo:

1. Abre **Edit this search**.
2. Marca **Also refresh this search**. Se guarda solo.
3. Inicia la búsqueda y la cuenta, si están detenidas. Search refresh funciona mientras el personaje está en el juego.

En cada dirección IP se puede refrescar una búsqueda, porque la web de comercio limita con qué frecuencia se puede repetir una búsqueda:

- Las búsquedas sin grupo y los grupos sin IP propia usan la IP de tu suscripción, así que entre todos tienen una búsqueda refrescada.
- Cada grupo con su propia [IP adicional](#tradenode-ips) puede tener una más.
- Si marcas el interruptor en otra búsqueda de la misma IP, Search refresh pasa a ella. La línea bajo el interruptor nombra la búsqueda que lo tiene ahora.
- TradeNode elige cada cuánto comprobar según los límites que indica la web de comercio, y va más despacio por sí mismo. No puedes ajustarlo.
- Buscar en la web de comercio en tu navegador con la misma cuenta gasta el mismo cupo. Las comprobaciones van más lentas mientras lo haces.
- Una búsqueda concreta funciona mejor: cada comprobación ve solo las 100 publicaciones más recientes de la búsqueda.

Una búsqueda refrescada tiene una etiqueta debajo de su estado. Deja el puntero sobre la etiqueta para leer más. Cuando Search refresh espera o falla, la línea bajo **Also refresh this search** también dice por qué.

| Etiqueta | Qué significa | Qué hacer |
|---|---|---|
| "every 12 s", verde | Search refresh está comprobando, más o menos con esa frecuencia. La etiqueta también muestra la última comprobación, cuántas publicaciones nuevas se encontraron y cuántas se compraron. | Nada. |
| La misma, amarilla | Otra cosa está gastando las búsquedas de esta IP o de este POESESSID en la web de comercio, por ejemplo una pestaña del navegador. Las comprobaciones van más lentas. | Cierra las pestañas de la web de comercio que usan esta cuenta. |
| **Refresh** | Está arrancando, la búsqueda está detenida o la cuenta está fuera del juego. | Inicia la búsqueda y la cuenta. |
| **Refresh paused** | La cuenta no puede comprar ahora mismo. O la web de comercio limita cuántas publicaciones se pueden abrir, y la búsqueda en vivo va primero. | Nada. Continúa solo. |
| **Refresh waits** | La web de comercio ha pedido ir más despacio. La etiqueta dice cuándo continúan las comprobaciones. | Espera. Detener e iniciar no lo acorta. |
| **Refresh failed** | Search refresh no funciona. La etiqueta dice por qué. | Mira más abajo. |

**Refresh failed**, según lo que diga la etiqueta:

- La web de comercio no aceptó esta búsqueda, o el enlace tiene un formato antiguo: abre el enlace en la web de comercio, pulsa allí Search y pega la dirección nueva en **Live search address**.
- La web de comercio rechazó la petición de búsqueda: vuelve a intentarlo solo. Si dura, pega un [POESESSID](#tradenode-poesessid) nuevo.
- La web de comercio no responde a las peticiones de búsqueda: vuelve a intentarlo solo.
- La búsqueda no está conectada: mira el estado de la búsqueda en [Estados de una búsqueda](#tradenode-search-states).

Los mismos problemas se anotan en **Recent activity** → **Trade** en la tarjeta de la cuenta, igual que cada publicación nueva que Search refresh va a comprar.

El interruptor está en gris cuando no se puede activar. La línea de debajo dice por qué:

- "Your trade node needs an update for search refresh": el servidor de tu cuenta se está actualizando. Vuelve a intentarlo más tarde.
- "Search refresh is switched off for now": lo hemos desactivado para todos durante un tiempo. Tu elección se conserva y después vuelve a funcionar.
- "Search refresh is not available for Path of Exile 1 yet": por ahora solo funciona para POE2.

<a name="tradenode-import"></a>

### Exportar e importar búsquedas

Las búsquedas pertenecen a una cuenta del juego. Para llevarlas a otra, expórtalas allí e impórtalas aquí. No tienes que añadirlas a mano.

1. En **Trade**, en la cuenta antigua, pulsa **Export all groups and searches**. Se guarda un archivo. Hazlo antes de borrar una cuenta.
2. En la cuenta nueva pulsa **Import searches**, elige el archivo y pulsa **Import**.
3. Pega el POESESSID de la cuenta nueva en su cabecera, y otra vez en cada grupo que tenía el suyo.
4. Comprueba las ligas y después inicia las búsquedas.

El archivo contiene los grupos, las direcciones de las búsquedas, sus descripciones y sus filtros de moneda. No contiene ningún POESESSID, ni la publicación en la tienda, ni la IP de un grupo, ni los ajustes de Auto-stash, ni los contadores.

- **Export group** guarda un solo grupo.
- **Import searches** también admite texto pegado, incluido el texto que copia la exportación propia de POEFixer.
- Las búsquedas que la cuenta ya tiene, y las búsquedas del otro juego, se omiten.
- Las búsquedas importadas están detenidas. Inícialas tú.

- Una importación que superaría los límites de la cuenta se rechaza. Importa menos.

<a name="tradenode-counters"></a>

### Contadores

Cada búsqueda, cada grupo y cada cuenta llevan el recuento de viajes, compras y fallos. El porcentaje de éxito son las compras divididas entre los viajes. **Clear this search’s counters** y **Clear these totals** los ponen a cero: pulsa dos veces. Esto no toca los Trade Logs.

<a name="tradenode-search-states"></a>

### Estados de una búsqueda

| Estado | Qué significa | Qué hacer |
|---|---|---|
| **Monitoring** | La búsqueda está activa y espera publicaciones. | Nada. |
| **Buying** | Hay una compra en curso. | Nada. |
| **Connecting** | Se está conectando. Varias búsquedas se conectan una tras otra, con unos segundos de separación. | Espera. |
| **Reconnecting** | La web de comercio cortó la conexión. | Espera, se reconecta sola. |
| **Paused** | El personaje no está en el juego, o está volviendo ahora. | Inicia la cuenta si la detuviste. A los 10 minutos la búsqueda se desactiva. |
| **Idle** | La búsqueda está activada, pero el comercio está retenido o el personaje está fuera del juego. | Lee el aviso que hay encima de las búsquedas: [El comercio se ha detenido](#tradenode-stopped). |
| **Waiting for a free slot** | La web de comercio rechazó una búsqueda en vivo más con este POESESSID. | Cierra las búsquedas en vivo que lo usan en pestañas del navegador y en otros programas. La búsqueda arranca sola. |
| **Rate limited** | La web de comercio ha pedido ir más despacio. La espera puede durar hasta cerca de una hora. | Espera. Reiniciar las búsquedas no la acorta. Usa menos búsquedas y más concretas. |
| **POESESSID refused** | La web de comercio no aceptó el POESESSID. | Copia uno nuevo, pégalo en la cabecera o en el grupo y vuelve a iniciar la búsqueda. |
| **No POESESSID** | Ni la cuenta ni el grupo tienen uno. | Pégalo. |
| **Search not found** | La web de comercio no conoce esta búsqueda, a menudo después de terminar una liga. | Abre la dirección en tu navegador. Vuelve a crear la búsqueda y pega la dirección nueva. |
| **Address unavailable** | La dirección IP del grupo no se puede usar ahora. | En **Group settings**, pon **Group IP** en **Auto** o en otra IP. Si se repite, escribe al soporte. |
| **Connection error** | La conexión falló. | Espera, vuelve a intentarlo. Si dura, escribe al soporte. |
| **Stopped** | La búsqueda está apagada. | Pulsa **Start this search**. |

La palabra de la parte superior de la cuenta lo resume: **Buying** significa que el comercio está activado, no que haya una compra en este momento. **Held** y un **Stopped** rojo tienen un aviso que dice por qué.

Las búsquedas muestran **Monitoring**, pero llegan pocos objetos: abre una de ellas en la web de comercio como una búsqueda normal. Si ahí aparecen objetos nuevos todo el tiempo, la web de comercio está pasando solo una parte de ellos a las búsquedas en vivo. Ocurre a veces, a todo el mundo. Deja las búsquedas en marcha, se acaba solo. En esos momentos, [Search refresh](#tradenode-search-refresh) da una segunda mirada a una búsqueda en cada IP.

La web de comercio reinicia sus búsquedas en vivo de vez en cuando, a menudo una vez al día hacia las 03:00 UTC. Entonces todas las búsquedas pierden la conexión a la vez, y muchas muestran **Rate limited** durante cerca de una hora. Vuelven solas. Un POESESSID nuevo, o detener e iniciar, no lo acorta.

[Volver al índice](#contents)

<a name="tradenode-auto-stash"></a>

## Auto-stash y oro

Estos ajustes están en el bloque **Auto-stash** de la cuenta, en **Trade**. Un cambio se aplica sin detener la cuenta.

Una cuenta nueva empieza con Auto-stash activado: deposita cuando la mochila pasa del 10 %, no hay ninguna pestaña indicada y está elegido **Use any tab with room**. Así que las compras pueden acabar en cualquiera de tus pestañas hasta que indiques las tuyas. Si antes borraste una cuenta de este juego, la nueva tiene en su lugar los ajustes de aquella.

<a name="tradenode-stash-setup"></a>

### Activar Auto-stash

1. Marca **Deposit the backpack into the stash after buying**.
2. Define **Deposit when the backpack is over**, de 10 a 80 %.
3. En **Deposit into**, elige **Your own stash** o **The guild stash**.
4. Añade los nombres de las pestañas, en el orden en que se deben usar, en **Deposit into these stash tabs**. Hasta 20 nombres en cada lista. Escríbelos como en el juego.
5. En **When the target tabs are full**, elige **Stop and tell me** o **Use any tab with room**.

El personaje vuelve a casa después de cada compra. El depósito se hace allí.

Para desactivarlo, desmarca la primera casilla. Los objetos comprados se quedan entonces en la mochila, y el comercio se detiene cuando no hay sitio para el siguiente objeto.

Dos ajustes más:

- **Wait between items**: de 30 a 1000 ms entre dos movimientos del alijo, 100 al principio. Déjalo en 100. No ralentiza la compra en sí, pero mientras la cuenta guarda objetos no se compra nada, así que un valor más alto cuesta tiempo. Uno más bajo ahorra muy poco.
- **Give a purchase this long to confirm**: de 1 a 60 segundos, 10 al principio. También limita la espera hasta que se abre la tienda del vendedor, que nunca es menor de 3 segundos. Se aplica también con Auto-stash desactivado. Si las compras terminan como `purchase_timeout` y la fila abierta muestra **Buy attempts** 1 o más, súbelo. Si no apareció ninguna tienda, un tiempo más largo no ayuda.

<a name="tradenode-protected-cells"></a>

### Conservar y reponer moneda en la mochila

Las casillas protegidas nunca se depositan. Úsalas para la moneda con la que pagan tus búsquedas.

1. En **Protected inventory slots**, pulsa una casilla. Esa y todas las anteriores quedan protegidas, columna por columna. Hasta 48 casillas; doce casillas abajo a la derecha quedan siempre libres para las compras.
2. En POE1, indica primero las pestañas de reposición (paso 4).
3. Haz clic derecho en una casilla protegida (en un teléfono, mantenla pulsada), elige la moneda en la lista, escribe la cantidad y pulsa **Apply**. La casilla se rellena cuando tiene menos de esa cantidad. 0 significa: solo cuando está vacía.
4. En **Refill protected cells from**, elige el alijo, e indica las pestañas en **Refill currency from these tabs**.

- Amarillo: la casilla espera su moneda. Verde: la moneda está ahí.
- Los demás montones de la misma moneda que haya en la mochila vuelven a la pestaña de reposición.
- Las casillas protegidas anteriores que todavía no tienen moneda reciben la misma moneda y cantidad. Si una de ellas tiene que quedarse sin moneda, haz clic derecho en ella y pulsa **Clear**.
- Una casilla protegida sin moneda no se toca. Úsala para un objeto de misión que tiene que quedarse. Cualquier otra cosa que caiga ahí también se queda, incluso un objeto que ocupe solo una de esas casillas. Es la razón habitual por la que un objeto comprado no se guarda. Así que da moneda a todas las demás casillas protegidas.
- Una casilla que todavía tiene algo de moneda nunca detiene el comercio, tampoco cuando está por debajo de tu cantidad y las pestañas de reposición no tienen más. El comercio se detiene solo cuando una casilla está vacía y ninguna pestaña de reposición tiene su moneda.
- **Clear** en la misma ventana quita la moneda de la casilla. **Clear all** quita la protección de todas las casillas.

<a name="tradenode-guild"></a>

### Alijo del gremio

- Los nombres de las pestañas deben coincidir exactamente.
- Tu rango en el gremio debe permitir añadir objetos a la pestaña, y sacarlos para reponer.
- Las pestañas que solo admiten un tipo de objeto, como las de monedas o de esencias, no se usan para depositar.
- Con **Use any tab with room**, los objetos nunca van a una pestaña del gremio que no hayas indicado. Cuando las pestañas indicadas están llenas, van a tu propio alijo.
- El servicio no puede deshacer un depósito en el alijo del gremio. Otros miembros del gremio pueden llevarse los objetos.
- POE1: la moneda se repone solo desde una pestaña de monedas del gremio. Si no se puede usar el alijo del gremio, el comercio se detiene; en su lugar no va nada a tu propio alijo. Las opciones del gremio solo aparecen cuando se ofrecen.

<a name="tradenode-poe1-tabs"></a>

### Pestañas del alijo en POE1

- Las compras van solo a pestañas Normal, Premium y Quad. Los demás tipos nunca se usan.
- Con **Use any tab with room**, primero se usan tus otras pestañas Normal y después las Quad. Una pestaña Premium solo se usa cuando la indicas.
- Advertencia: una pestaña pública pone a la venta lo que cae en ella, al precio de esa pestaña. Haz privadas esas pestañas, o elige **Stop and tell me**.

En POE2, **Use any tab with room** puede meter un objeto en una pestaña para un solo tipo de objeto. Si no quieres eso, elige **Stop and tell me**.

<a name="tradenode-gold"></a>

### Oro mínimo

**Minimum gold**, en el mismo bloque, protege tu último oro. Es 50 000 al principio. Cuando el saldo baja de esa cifra, la cuenta se detiene y recibes un mensaje.

Para seguir: consigue oro con el personaje en el juego y pulsa **Start**, o baja **Minimum gold** y pulsa **Start**. 0 lo desactiva.

Si el saldo aparece como desconocido, el servicio todavía lo está esperando. Eso no significa que el oro sea cero.

[Volver al índice](#contents)

<a name="tradenode-shop"></a>

## Publicar en la tienda y Show stash

Las dos funciones solo funcionan en POE2.

<a name="tradenode-shop-listing"></a>

### Publicar en mi tienda lo que se compra

Ange debe estar en tu escondite.

Para una búsqueda: abre **Edit this search**, marca **List the bought item in my shop**, define el precio y su moneda, añade nombres de pestañas de la tienda si quieres y pulsa **Save and close**.

Para un grupo: abre **Group settings** y usa **Shop listing for this group**. En **Apply to these searches**, desmarca las búsquedas que quieras dejar fuera. Una búsqueda con regla propia usa la suya.

- El precio es un número entero de 1 a 99 999 999.
- Puedes indicar hasta 10 pestañas de la tienda. Se prueban en orden y después cualquier otra pestaña de la tienda con sitio.
- Si todas las pestañas de la tienda están llenas o la publicación falla, el objeto va a tu alijo.
- El juego bloquea durante unos minutos un objeto publicado.

Para dejar de publicar, desmarca la misma casilla. Los objetos ya publicados siguen en la tienda.

Si los objetos no se publican: comprueba que Ange está en el escondite, que alguna pestaña de la tienda tiene sitio y que los nombres de las pestañas coinciden. **Notifications** tiene los eventos **Item listed in your shop** y **Shop listing problems**.

<a name="tradenode-show-stash"></a>

### Show stash

Marca **Show stash** en la cabecera de la cuenta. Se abre una ventana con **Stash**, **Guild** y **Sale**. Elige una pestaña para ver qué contiene.

Una pestaña solo se carga mientras el personaje está en su escondite y no tiene otra cosa que hacer. Una compra tiene preferencia, así que puede tardar. Solo puedes mirar: desde el panel no se puede mover nada. Desmarca **Show stash** para cerrarla.

[Volver al índice](#contents)

<a name="tradenode-exchange"></a>

## Currency Exchange

La sección **Currency Exchange** (solo POE2) coloca órdenes en el Currency Exchange del juego según tus reglas, recoge lo que se ha completado y lo guarda en el alijo. Los cambios se guardan solos. El programa POEFixer tiene una página parecida propia, descrita [en su guía](wiki_es#currency-exchange); las dos no comparten ajustes.

El personaje debe estar en un escondite que tenga un PNJ con el Currency Exchange.

<a name="tradenode-exchange-rules"></a>

### Crear una regla e iniciar

1. Abre la cuenta en **Currency Exchange** y pulsa **Add rule**.
2. Elige el tipo: **Sell**, **Buy** o **Flip** (comprar y después vender lo que llegó a un precio más alto).
3. Elige el objeto y en qué se paga (**Paid in**).
4. Define **Amount per order** y, si quieres, **Limit per day**. 0 es sin límite. El límite cuenta lo que se ha comerciado, y la última orden del día solo toma lo que queda.
5. Define el precio: **Market percent** o **Exact price**. Con un porcentaje también puedes definir **Lowest price** y **Highest price**.
6. Para un Flip, define **Spread, %**. Debe ser mayor que 0. Es lo mínimo que pide la venta: si el mercado ha subido, pide más.
7. Opcional: **Add a time window** para que la regla funcione solo a ciertas horas, hasta 4 franjas. Una regla que cierra su orden al final de una franja no coloca nada en sus últimos 15 minutos (menos si la franja dura menos de una hora).
8. Lee la frase de debajo del formulario: dice qué se va a colocar. Pulsa **Done**.
9. Comprueba en **Options** que **The rules run on this account** está marcado. Lo está al principio.

Una cuenta puede tener hasta 30 reglas. **Edit** cambia una regla; **Remove** y después **Remove rule** la borra. Las órdenes que colocó siguen en la lista.

Para ejecutar el exchange sin comprar objetos, pulsa **Start exchange only**. Activa las reglas, deja de comprar desde las búsquedas e inicia la cuenta. **Turn trading back on** recupera las compras. Cualquier cambio en tus búsquedas también lo hace.

<a name="tradenode-exchange-options"></a>

### Opciones

| Opción | Qué hace |
|---|---|
| **The rules run on this account** | El interruptor principal. |
| **Run together with trade** | Activado: las órdenes se colocan en los huecos entre compras, y una compra tiene preferencia. Desactivado: las reglas funcionan solo mientras las compras están apagadas. |
| **Check the market on a schedule** | Lee los precios del mercado a intervalos de 1 minuto a 24 horas; 5 minutos al principio. |
| **Gold reserve** | Ninguna orden deja tu oro por debajo de esta cifra, ni por debajo de **Minimum gold** más 50 000. Es 100 000 al principio. |
| **Daily gold limit** | El máximo de oro gastado en comisiones en un día. 0 es sin límite. |
| **Slots to keep free** | Huecos de órdenes que se dejan para ti. |
| **Price guard, %** | No se coloca una orden que sea este tanto peor que el mercado. 10 al principio. |
| **Relist an order when the market moves** | Desactivado al principio. Cierra una orden y la vuelve a colocar. Al cerrar una orden se pierde su comisión en oro. |
| **Also sell currency kept in protected cells** | Permite vender la moneda que guardas para las compras. |
| **Collect filled orders by itself** | Activado al principio. Desactivado: pulsa **Collect** tú. Un Flip solo vende lo que se ha recogido. |
| **Also collect orders placed by hand** | Activado al principio. Incluye las órdenes que colocaste en el juego. |
| **Deposit right after collecting** | Desactivado al principio: los objetos esperan a la siguiente visita al alijo. |
| **Stash tabs, one per line, in order** | Adónde van los resultados. Después las pestañas de Auto-stash y después cualquier pestaña. |

En **Orders**, **Collect** coge lo que se ha completado y **Close** termina una orden. La comisión en oro de una orden cerrada no se devuelve. La regla de una orden que cierras, aquí o en el juego, espera hasta que la edites o la desactives y actives otra vez, para no pagar la comisión en oro dos veces.

<a name="tradenode-exchange-waiting"></a>

### El exchange no coloca órdenes

La línea de la tarjeta y la palabra de cada regla dicen por qué.

| El panel dice | Qué hacer |
|---|---|
| The rules are switched off | Marca **The rules run on this account**. |
| No rule is on | Activa o añade una regla. |
| Run together with trade is off | Marca **Run together with trade**, o pulsa **Start exchange only**. |
| Waiting for the session | Inicia la cuenta y espera a **Online**. |
| Waiting: not in a hideout | El personaje debe estar en un escondite. Inicia la cuenta desde allí. |
| No exchange NPC in the hideout | Coloca el PNJ en tu escondite en el juego. El intercambio sigue en cuanto haya uno ahí. |
| No free order slot | Recoge o cierra una orden, o baja **Slots to keep free**. |
| Gold at the reserve | Consigue más oro, o baja **Gold reserve** o **Minimum gold**. |
| Daily gold limit reached, Daily limit reached | Espera al día siguiente o sube el límite. |
| Price too far from the market | Cambia el precio, o **Price guard, %**. |
| This price cannot be listed | Cambia un poco el precio o la cantidad. |
| No market price yet | Espera a la siguiente comprobación, o usa **Exact price**. |
| Kept for purchases | La moneda está en casillas protegidas. Permítelo con **Also sell currency kept in protected cells**. |
| No room in the backpack, No stash tab has room | Libera espacio en la mochila o en las pestañas del alijo. |
| Paused for a while | Espera, sigue solo. |
| You closed its order | Edita la regla, o desactívala y actívala otra vez, para que vuelva a colocar órdenes. |
| Its order ended outside the exchange | Vende tú lo que compró y luego desactiva y activa la regla: empieza otra vez con una compra. |
| Waits for your open order on this pair | Cierra o recoge esa orden, y la regla sigue. |
| At this amount the sale would ask far more than the spread | Compra más por orden. |
| Waiting for its items to be collected | Pulsa **Collect** en **Orders**, o marca **Collect filled orders by itself**. |
| Its time window is about to end | Nada: la regla sigue en su próxima franja. |
| Paused by the service | El exchange está desactivado para todos por ahora. Espera: tus reglas se conservan. |

Si cambiaste las reglas en dos ventanas del navegador, el panel pregunta cuáles conservar: **Keep mine** o **Use the saved rules**.

[Volver al índice](#contents)

<a name="tradenode-regional"></a>

## Velocidad y ayudantes

Una compra es una breve conversación con el servidor del juego donde está el escondite del vendedor. Cuando ese servidor está en otro continente, cada paso tarda más.

Un **ayudante** es uno de nuestros servidores colocado cerca de los servidores del juego de una región. Cuando el vendedor está lejos, hace la compra el ayudante más cercano al vendedor. No tienes que pulsar nada.

- Los ayudantes incluidos en tu suscripción se usan solos, en los dos juegos.
- Cuando en ese momento están ocupadas todas las plazas del ayudante incluido, o no hay ninguno cerca del vendedor, la compra se hace desde el servidor principal. Nadie tiene prioridad: la plaza es para quien llega primero.
- Con un Personal helper tienes tu propia plaza en la ciudad que elegiste y no esperas a que quede una libre.
- A un vendedor cercano al servidor principal se le compra directamente. Es normal y no es más lento.
- Un ayudante hace una compra más rápida. No puede garantizarla: otro comprador puede seguir llegando primero.

Qué puedes hacer para ganar velocidad:

- Deja el **Game realm** en **Texas (US)**.
- Haz búsquedas concretas, para que la cuenta no esté ocupada con objetos que no necesitas.
- Sigue la [lista de ajustes para las compras más rápidas](#tradenode-fast-setup), sobre todo casillas protegidas con moneda y sin gremio.
- Mira los **Trade Logs**: abre una fila para ver el tiempo de cada etapa.

<a name="tradenode-fast-setup"></a>

### Ajustes para las compras más rápidas

Cada compra es un viaje hasta el vendedor y de vuelta a casa. Cuanto menos tenga que cargar el juego por el camino, más rápida es la compra. Estos ajustes son obligatorios para comprar rápido, del más importante al menos importante. Los puntos 1 y 2 son los que más cuentan.

1. **Protected inventory slots** con moneda. Protege casillas y asígnales la moneda con la que pagan tus búsquedas: [cómo se hace](#tradenode-protected-cells). Así la moneda ya está en la mochila cuando aparece un objeto. Como cantidad, pon un montón completo, no una parte.
2. Sin gremio. El personaje no debe estar en un gremio; si lo está, el juego carga el alijo del gremio en cada viaje. Guarda en tu propio alijo y repón desde él.
3. Las menos pestañas de alijo posibles. Bastan una pestaña Quad para los objetos y una pestaña de moneda.
4. Los menos PNJ posibles en el escondite. Ange tampoco tiene que estar: un escondite sin ella también está bien. Ella es además el PNJ del Currency Exchange, así que solo la necesitas para [poner en venta en la tienda](#tradenode-shop-listing) o para [el intercambio](#tradenode-exchange). El alijo tiene que quedarse.
5. Una lista de amigos vacía, o con los menos amigos posibles.
6. Ningún equipo puesto en el personaje. Tampoco lo dejes en la mochila: las compras necesitan el espacio.
7. Un personaje de nivel bajo. Cuanto más bajo sea el nivel, mejor. Lo ideal es un personaje aparte, creado solo para TradeNode.

<a name="tradenode-helpers"></a>

### Ayudantes que puedes comprar

Están en **Billing**, en **Optional services**, cuando se ofrecen. El panel muestra las ciudades y el precio. Sirven por igual a tus cuentas de POE2 y de POE1. Añade una cuenta del juego antes de comprar uno. Una plaza de Super Helper necesita además una suscripción activa.

- **Personal helper** (pestañas **Service 1** y **Service 2**): te sirve en la ciudad que elijas, desde una dirección IP que solo usan tus cuentas del juego. Uno por cada ciudad. Sus 30 días empiezan cuando muestra **Ready**. Prepararlo puede tardar media hora: es normal, solo espera. Si no se puede preparar, el precio vuelve a tu saldo y puedes intentarlo otra vez una hora más tarde, o la tarjeta te pide que escribas al soporte.
- **Super Helpers** (**Best speed**): una plaza en un ayudante rápido de una ciudad. Empieza cuando se paga y dura 30 días. Cuando está ocupado, la compra se hace de la forma habitual.

En esa ciudad, tus compras pasan por lo que compraste en lugar del ayudante incluido.

**Helpers**, en el menú, enumera lo que tienes:

- **Use this helper for my purchases** / **Use this slot for my purchases**: desmárcalo para dejar de usarlo, márcalo para volver a usarlo. Tarda alrededor de un minuto. El tiempo pagado sigue corriendo.
- Con un Personal helper y una plaza de Super Helper en una ciudad, elige allí cuál de los dos se usa.
- **Add renewal to basket**: lo renueva 30 días, sumados al tiempo que queda. Termina el pago en **Billing**.
- **Cancel service**, y en una plaza **Cancel**: lo termina. No se reembolsa nada.
- **Renew automatically from my balance**: renueva 24 horas antes del final si el saldo alcanza.

Para sustituir un Personal helper, abre **Billing** → **Optional services** y pulsa **Replace my helper** en la misma ciudad. El nuevo cuesta el precio completo. El antiguo funciona hasta que el nuevo esté listo. No se reembolsa nada por el antiguo.

| Estado | Qué hacer |
|---|---|
| **Awaiting payment** | Termina el pago en **Billing**. |
| **Queued**, **Setting up** | Espera. Los días pagados no han empezado. |
| **Ready**, **Active** | Funciona. |
| **Grace** | El tiempo pagado de una plaza ha terminado. Sigue funcionando 24 horas. Renuévala. |
| **Expired** | Ya no funciona. Un Personal helper aún se puede renovar durante un tiempo corto: la tarjeta muestra hasta cuándo. Una plaza hay que comprarla de nuevo. |
| **Needs attention** | Escribe al soporte. |
| **Ended**, **Cancelled**, **Deleted** | Ya no existe. Compra uno nuevo si lo necesitas. |

Si un servicio no se puede comprar, el panel dice por qué: las ventas están en pausa, todo está vendido, necesitas una suscripción activa o la ciudad vuelve a abrir pronto. Si no dice nada, pregunta al soporte.

<a name="tradenode-no-helper"></a>

### Una compra no usó un ayudante

A menudo es normal y no significa que los ayudantes estén rotos. Motivos:

- La compra terminó antes de que el personaje estuviera en el escondite del vendedor: el objeto ya se había vendido, o el escondite no dejó entrar al personaje. Esa fila muestra un guion, o **Node** en un viaje fallido. Ocurre sobre todo con objetos que quieren muchos compradores. Un ayudante no cambia nada ahí.
- El viaje falló en la puerta del vendedor: **Hideout loading**, en la fila abierta, dice `timeout` o `failed`. La fila muestra entonces **Node**, aunque un ayudante hubiera tomado el viaje.
- El vendedor está cerca del servidor principal, o no hay ningún ayudante cerca del vendedor. Un ayudante que compraste es para su propia ciudad, no para todas las ciudades de ese país.
- En ese momento estaban ocupadas todas las plazas del ayudante incluido.
- Tu propio ayudante está apagado, todavía se está preparando o está en mantenimiento unos minutos. Míralo en **Helpers**.
- El vendedor está en un servidor del juego nuevo que el servicio aún no conoce.

Ya no hay ningún interruptor para "volver a casa después de cada compra". Todas las cuentas lo hacen, y los ayudantes no necesitan nada más de ti.

Si las compras en la ciudad de un ayudante que compraste siguen mostrando **Node**, aunque el ayudante esté **Ready** y en uso, escribe al soporte con dos o tres números de **Case**.

[Volver al índice](#contents)

<a name="tradenode-ips"></a>

## IP adicionales

Una IP adicional permite que funcionen a la vez 20 búsquedas más de un grupo. El grupo necesita además su propio POESESSID; sin él la IP no aporta nada. No hace las compras más rápidas.

Una búsqueda de POE2 en cada IP también puede usar [Search refresh](#tradenode-search-refresh), así que un grupo con su propia IP puede tener su propia búsqueda refrescada.

Se compra en **Game accounts**, en **Additional IPs**. Si el panel dice "The IP address limit has been reached", están todas vendidas y ahora no se puede comprar ninguna. Nadie puede decir cuándo volverá a haber una libre: mira más tarde. Un cliente puede tener como máximo 8 IP adicionales; la IP incluida en la suscripción no cuenta.

1. En **Game accounts**, en **Additional IPs**, pulsa **Buy an IP**. Se paga con tu [saldo](#tradenode-balance). **Billing** → **Optional services** → **Main Node** vende lo mismo.
2. Espera a que esté lista, normalmente unos minutos. Su tiempo pagado empieza entonces. Si no se puede preparar, el precio vuelve a tu saldo.
3. En **Trade**, abre el **Group settings** de un grupo. Pon **Group IP** en **Auto** o en esa IP.
4. Pega el POESESSID propio del grupo en **POESESSID for this group**.
5. Inicia el grupo.

Las IP pertenecen a tu cuenta web, no a una cuenta del juego. Si cambias a otra cuenta del juego del mismo juego, inicia primero esa cuenta y después elige la IP en sus grupos.

<a name="tradenode-ip-blocks"></a>

### Bloques de IP

Una IP de un bloque funciona exactamente como una suelta. Solo cambia el pago. Cuando se ofrece, varias IP se pueden vender juntas como un bloque. El panel muestra los tamaños y el precio. Un bloque se renueva y se cancela entero. Sus IP se muestran con dos números, por ejemplo IP 3.1 e IP 3.2. Cada una puede ir a otro grupo.

<a name="tradenode-ip-manage"></a>

### Juego, renovación y cancelación

- **Game**: **POE2**, **POE1** o **Split**. Con **Split**, escribe cuántas de las 20 búsquedas recibe cada juego y pulsa **Save**. El panel dice qué búsquedas detiene el cambio.
- Con una sola suscripción, la IP sirve al juego en el que se usa tu suscripción.
- **Auto-renew** paga con el saldo 24 horas antes del final. Se intenta una vez por periodo: si el saldo no alcanza, la IP no se renueva y recibes un aviso. Recarga el saldo y pulsa **Renew** tú mismo. El interruptor sigue activado para el periodo siguiente.
- **Renew** paga ahora un periodo más. Se suma al tiempo que queda.
- Después del final, la IP funciona un poco más: la tarjeta y el mensaje sobre el final del periodo muestran hasta cuándo. Si renuevas en ese plazo, el periodo nuevo cuenta desde el final anterior. Después, el grupo vuelve a la IP común, y las búsquedas que no caben en ella se detienen.
- Recibes un mensaje unos días antes del final si **Auto-renew** está desactivado ("Additional IP expires soon"), cuando una renovación automática no salió y cuando el periodo ha terminado. Llega por correo, y también a Discord, Telegram y las ventanas emergentes del panel si **Billing and service problems** está marcado para ellos en [Notificaciones](#tradenode-notification-events).
- **Cancel** la quita enseguida. No se reembolsa nada.

Si las búsquedas de un grupo se detuvieron porque su IP volvió a la cuenta: renueva o compra una IP, elígela en **Group IP** e inicia el grupo.

[Volver al índice](#contents)

<a name="tradenode-logs"></a>

## Trade Logs: por qué falló una compra

Cada intento queda anotado con el objeto, el precio, el vendedor, el resultado y la hora.

- **Trade log of this account** abre todos los intentos de la cuenta, **Log for this search** los de una búsqueda.
- En el registro de la cuenta entera, cada fila muestra el grupo y la descripción de la búsqueda de la que vino. Ahí mismo puedes detener esa búsqueda con **Stop**.
- Filtra por **Status**, cambia la ordenación o busca por objeto, vendedor, descripción o grupo. Las horas están en UTC.
- Los registros se guardan 15 días.
- Pulsa una fila para abrirla: **Purchase cycle** muestra el tiempo de cada etapa, **Reason** la causa exacta y **Case** el número que enviar al soporte.
- **Clear Trade Logs** y después **Confirm clear** borra los registros y las estadísticas hechas con ellos. No se puede deshacer.

<a name="tradenode-log-status"></a>

### Estados

| Estado | Qué significa |
|---|---|
| **Success** | El objeto se compró. |
| **Unknown** | La compra se envió, pero no llegó la respuesta. Puede que el objeto se haya comprado. Mira la mochila y el alijo. |
| **In Demand** | Otro comprador ya se había asegurado el objeto. |
| **Travel failed** | El personaje no entró en el escondite del vendedor. Lo más habitual es que el objeto ya se hubiera vendido. No se compró nada y no se pagó nada. Es común con los [objetos muy buscados](#tradenode-popular-items). |
| **Buy failed** | El personaje estaba allí, pero la compra no se hizo. |
| **Skipped hideout** | TradeNode todavía no puede comprar en el escondite de este vendedor. No cuenta como intento. |
| **Lost to buyer** | Otro comprador llegó primero. |
| **Lost to TradeNode** | Otro cliente de TradeNode fue más rápido. Nadie tiene prioridad. No cuenta como fallo tuyo. |
| **Item Gone** | El objeto se vendió o se retiró de la venta antes del viaje. |
| **Maintenance**, **Site Busy**, **Rate Limited** | La web de comercio no respondió a la petición. Espera. |
| **Not In Game**, **Unauthorized**, **Bad Query**, **Blocked** | La web de comercio rechazó la petición. Mira los motivos más abajo. |
| **Skipped spend limit** | No es lo esperado: TradeNode no tiene límite de gasto. Si lo ves, escribe al soporte. |

Perder objetos frente a otros compradores es normal, sobre todo con los baratos y populares. No es un fallo de tus ajustes. Los números están en [Por qué fallan las compras](#tradenode-why-lost).

<a name="tradenode-why-lost"></a>

### Por qué fallan las compras, y por qué más por la tarde y la noche

Los números salen de nuestros datos: compras en Path of Exile 2 en diciembre de 2026 con **Force Teleport** activado. No son una promesa.

**La mayoría de las pérdidas son carreras perdidas.** En unas seis de cada diez, el juego aceptó el viaje, pero el objeto se vendió antes de que llegara el personaje. En una de cada cinco, más o menos, se vendió antes incluso de que se pidiera el viaje.

**Por la tarde y por la noche fallan más compras.** Pasa desde el 19 de diciembre de 2026, en algún momento entre las 11:00 y las 21:00 UTC. Las horas cambian de un día a otro.

- Desde el 21 de diciembre, a esas horas la web de comercio envía tarde las publicaciones nuevas. Lo normal es que lleguen 1 o 2 segundos después de publicarse. En hora punta, la mitad llega con 5 a 10 segundos de retraso, a veces 15 o más.
- El 19 y el 20 de diciembre, en cambio, la web de comercio y el juego respondían lento.
- Afecta a todas las cuentas y a todas las búsquedas a la vez. Ocurre antes de que la publicación llegue a TradeNode, así que ningún ajuste lo cambia. No sabemos si va a seguir así.

Lo que cuesta el retraso:

| Cuándo pide TradeNode el viaje | El objeto ya no está |
|---|---|
| 3 a 4 segundos después de la publicación | en unos 2 de cada 100 intentos |
| 8 a 11 segundos después | en unos 20 de cada 100 |
| 15 segundos después | en más de la mitad |

Si en ese momento el objeto sigue en venta, la probabilidad es tan buena como en las horas tranquilas.

**Un escondite no está limitado a un solo comprador.** No hemos visto ninguna señal de una regla así. En dos de cada tres visitas, también en hora punta, había otros dos jugadores o más. En un escondite caben unos 30 jugadores. Si se llena, el juego dice que está lleno: eso pasó más o menos una vez cada 2000 viajes.

**Un objeto es para un solo comprador.** El juego reserva el objeto para el primer comprador al que deja entrar. Con **Force Teleport** los demás pueden ir igual, pero normalmente se lo lleva el primero.

**Manda quién llega primero.** Cuando al llegar no había nadie más, se compraron unos 9 de cada 10 objetos. Con otros dos o más allí, más o menos 1 de cada 5; con más de diez, casi ninguno.

**Una avalancha puede dejar un escondite cerrado.** Con objetos muy buscados, a veces el escondite del vendedor no deja entrar al personaje, sobre todo cuando muchos compradores van a la vez. No se paga nada. Ningún ajuste lo cambia.

**Lo que más pesa es lo que buscas:**

| Objeto | Comprado |
|---|---|
| Pocos compradores van a por él, o hay muchas publicaciones | unas 8 de cada 10 veces |
| Muy buscado | 3 a 4 de cada 10 |
| Los más famosos | más o menos 1 de cada 10 |
| A menos de la mitad del precio habitual | más o menos 2 de cada 10 |
| Cerca del precio habitual | 4 a 5 de cada 10 |

Un precio alto por sí solo no es una desventaja.

Lo que puedes hacer:

- Ten suficiente moneda. Quedarse corto es la única causa frecuente que puedes arreglar: unos 5 de cada 100 fallos, pero en algunas cuentas es la principal. Esa fila muestra `send_failed` y **Buy attempts** 1 o más. Mira las [casillas protegidas](#tradenode-protected-cells).
- Busca solo lo que necesitas. Mientras la cuenta está fuera por un objeto, el siguiente espera, y cada segundo le quita probabilidad. Tener muchas búsquedas no es un problema en sí; los hallazgos que no necesitas sí lo son.
- Añade búsquedas de objetos que busque menos gente.

Lo que no ayuda: desactivar **Force Teleport**, volver a intentar enseguida un objeto vendido (casi nunca vuelve al momento) ni evitar a los vendedores lejanos (una vez aceptado el viaje, un vendedor lejano no es una desventaja).

<a name="tradenode-log-reasons"></a>

### Motivos y qué hacer

**Reason**, en una fila abierta, muestra uno de estos códigos. Los mensajes de Discord y Telegram dicen lo mismo con palabras. Los mensajes antiguos eran más cortos: "The game refused the next step" es `continue_refused` y "The game refused the trip to the seller" es `whisper_refused`.

No hay nada que arreglar:

| Motivo | Qué pasó |
|---|---|
| `continue_refused`, `item_gone` | El objeto ya estaba vendido cuando el juego recibió la petición, así que el viaje no empezó. No se pagó nada. Volver a intentarlo enseguida no ayuda. |
| `continue_refused`, y **Travel request** tardó 13,5 segundos o más | El escondite del vendedor no respondió a tiempo. Puede que muchos compradores fueran allí a la vez. No se pagó nada. |
| `sold_before_entry` | Otro comprador compró el objeto mientras el personaje iba de camino. No se pagó nada. |
| `lost_to_other_buyer`, `not_found` | El personaje estaba en la tienda del vendedor, pero el objeto ya se lo habían llevado. No se pagó nada. |
| `send_failed` con **Travel failed**, **Travel request** `ok` | El juego aceptó el viaje, pero el escondite del vendedor no dejó entrar al personaje. Pasa sobre todo con objetos muy buscados, cuando muchos compradores van allí a la vez. No se pagó nada. |
| `send_failed` con **Travel failed**, **Travel request** `failed` | No se pudo enviar la solicitud. No se pagó nada. |
| `purchase_timeout`, **Buy attempts** 0 | El personaje estaba en el escondite, pero no apareció ninguna tienda. No se pagó nada. Dar más tiempo para confirmar no ayuda. |
| `unlearned` | El escondite del vendedor es uno que TradeNode aún no conoce. Con el tiempo aprende nuevos. |

Algo que puedes comprobar:

| Motivo | Causa | Qué hacer |
|---|---|---|
| `send_failed` con **Buy failed**, **Buy attempts** 1 o más | No había suficiente moneda para el precio. El juego no vendió el objeto. | Pon más de esa moneda en la pestaña de reposición y en las casillas protegidas, o fija un **Max** en el [filtro de moneda](#tradenode-currency-filter). |
| `send_failed` con **Buy failed**, **Buy attempts** 0 | El personaje estaba en la tienda, pero la compra se detuvo antes de pagar: no había suficiente moneda, no había sitio en la mochila o el vendedor había cambiado la publicación. | Si se repite: comprueba la moneda y la mochila. |
| `failed_after_5_attempts` | No se aceptaron cinco peticiones de compra. | POE2: cómprale a mano un objeto a Ange en el cliente del juego. Comprueba la moneda, el oro y el sitio en la mochila. |
| `purchase_timeout`, **Buy attempts** 1 o más | La compra se envió, pero el juego no la confirmó a tiempo. | Mira en la mochila. Asegúrate de que tiene sitio. Sube **Give a purchase this long to confirm** si lo pusiste corto. |
| `travel_timeout` | El juego no dejó entrar al personaje en el escondite a tiempo. Ocurre cuando muchos compradores van al mismo vendedor, o cuando los servidores del juego van lentos. | Es normal con objetos muy buscados. Si los viajes a objetos baratos y corrientes también terminan así, escribe al soporte. |
| `whisper_refused` | El viaje no empezó. Lo más habitual es que el personaje siguiera ocupado o reconectando; a veces el objeto ya estaba vendido. No se pagó nada. | Si sigue así más de una hora: detén e inicia la cuenta, y después escribe al soporte. |
| `session_lost` | La sesión del juego terminó durante la compra. | No inicies sesión con esta cuenta en otro sitio. Mira la tarjeta de la cuenta. |
| `not_in_game` | La web de comercio no ve esta cuenta en el juego. | El POESESSID debe ser de la misma cuenta del juego. Cópialo otra vez y pégalo. La cuenta debe estar **Online**. |
| `unauthorized` | La web de comercio rechazó el POESESSID. | Copia uno nuevo y pégalo. |
| `rate_limited` | Demasiadas peticiones en poco tiempo, así que esta se saltó. | Nada. Tener menos búsquedas o más concretas ayuda. No uses el mismo POESESSID en ningún otro sitio. |
| `bad_query` | La web de comercio no aceptó la búsqueda. | Ábrela en la web de comercio, comprueba la liga y añádela otra vez. |
| `cancelled_before_send` | Se detuvo antes de la compra: tú o el servicio detuvisteis la búsqueda o la cuenta. No se compró nada. | Nada. |
| `cancelled_after_send` | Se detuvo después de enviar la compra. | Mira la mochila y el alijo. |
| `unknown_confirmation`, `unknown_ambiguous` | La compra se envió y no se sabe el resultado. No se repite, así que nada se paga dos veces. | Mira la mochila y el alijo. |
| `ambiguous_duplicate` | El vendedor tenía varios objetos idénticos y no se podía saber cuál era el correcto. No se compró nada. | Nada. |
| `maintenance`, `site_busy` | La web de comercio está en mantenimiento o sobrecargada. | Espera. |
| `blocked` | La web de comercio rechazó la propia petición. | Espera un rato. Si sigue, escribe al soporte. |

Cuando no se pudo pagar una publicación, en POE2 la cuenta se salta durante 5 minutos las publicaciones a ese precio o más en la misma moneda. Un [filtro de moneda](#tradenode-currency-filter) con un **Max** que puedas pagar evita esos intentos.

<a name="tradenode-bought-not-found"></a>

### El registro dice Success, pero el objeto no está

**Success** significa que el juego confirmó el objeto en la mochila del personaje. Después, Auto-stash lo guarda en el alijo. Para encontrarlo:

1. Entra en el juego con el personaje de esa cuenta y abre el alijo.
2. Escribe el nombre del objeto en la búsqueda del alijo y recorre todas las pestañas. El registro muestra el nombre en inglés: si tu juego está en otro idioma, allí el objeto se llama de otra forma, así que busca una palabra de sus propiedades o guíate por la imagen del registro. Con **Use any tab with room**, un objeto que no cabe en tus pestañas indicadas va a otra. Un objeto grande, por ejemplo un arco, necesita un hueco libre de su tamaño completo, así que puede estar en una pestaña distinta de la de tus objetos pequeños.
3. Mira también en la mochila, en el alijo del gremio si guardas allí, y en las pestañas de tu tienda si **List the bought item in my shop** está activado.

`4 [9, 8]` en una fila del registro es la pestaña y el lugar en el alijo del vendedor, no en el tuyo.

Si el objeto no está en ninguna parte, no pulses **Clear Trade Logs**. Abre la fila y envía al soporte el número que aparece en **Case**.

<a name="tradenode-log-details"></a>

### Líneas de una fila abierta

| Línea | Significado |
|---|---|
| **Travel requests** | Cuántas veces se pidió el viaje al juego. Lo habitual es 1. |
| **Buy attempts** | Cuántas veces se envió la compra. 0: no se llegó a comprar, así que no se pagó nada. |
| **Force teleport** | Si la opción estaba marcada. |
| **Continue sent** | Si se le pidió al juego ir de todos modos. |
| **Send committed** | Si la compra salió hacia el juego. |
| **Seller instance entered** | Si el personaje estuvo en el escondite del vendedor. |
| **Packet / delivery** | Cómo terminó el intento. `cancelled` en un viaje fallido significa que terminó antes de la compra, no que alguien lo cancelara. |

Dos peticiones de viaje son normales y no son dos compras. Nunca pagas dos veces por ellas. Se dan en dos casos:

- **Force Teleport** está desactivado y el juego respondió que otro comprador ya está comprando el objeto. Entonces la cuenta pide una vez más ir de todos modos.
- POE2: el objeto era tan nuevo que el juego todavía no lo conocía. Entonces se pide una vez más un momento después. Esto ocurre también con **Force Teleport** activado.

<a name="tradenode-popular-items"></a>

### Los objetos muy buscados se pierden a menudo

Un objeto que quiere mucha gente, o uno muy por debajo de su precio habitual, lo ven muchísimos compradores en el mismo segundo. Se lo lleva el primero al que el juego deja entrar. Así que **Travel failed**, **In Demand** y **Lost to buyer** son normales con esos objetos. En nuestros datos salió bien más o menos 1 de cada 10 compras de los objetos más famosos, de 3 a 4 de cada 10 de otros muy buscados, y más o menos 2 de cada 10 de objetos a menos de la mitad de su precio habitual.

Un precio alto por sí solo no es una desventaja. Ningún ajuste gana la carrera por un objeto muy buscado. Un ayudante solo puede hacer más rápida la parte que viene después de empezar el viaje.

Algunos días, y sobre todo por la tarde y por la noche, va mucho peor, aunque no hayas cambiado nada. No cambies tus ajustes por eso: mira [Por qué fallan las compras, y por qué más por la tarde y la noche](#tradenode-why-lost).

Para comprobar que todo funciona, añade una búsqueda de un objeto barato por el que nadie tenga prisa. Si se compra, tu cuenta está bien. Si los viajes a esos objetos también fallan, todo el día, escribe al soporte con algunos números de **Case**.

Para comprar más, usa búsquedas de objetos que busque menos gente.

<a name="tradenode-no-purchases"></a>

### No hay ninguna compra

Repasa esta lista de arriba abajo:

1. **Game accounts**: la cuenta está **Online**. Si no, mira [La cuenta no arranca](#tradenode-not-starting).
2. **Trade**: no hay ningún aviso encima de las búsquedas. Si lo hay, mira [El comercio se ha detenido](#tradenode-stopped).
3. La búsqueda muestra **Monitoring**. Si no, mira [Estados de una búsqueda](#tradenode-search-states).
4. Abre la búsqueda en la web de comercio. Si ahí no aparecen objetos nuevos, no hay nada que comprar: hazla más amplia. Si ahí aparecen pero aquí no, mira [Estados de una búsqueda](#tradenode-search-states).
5. La liga de la búsqueda es la liga del personaje.
6. El [filtro de moneda](#tradenode-currency-filter), si está activado, tiene una fila marcada para la moneda que piden los vendedores.
7. Los **Trade Logs** no están vacíos. En ese caso, lee los motivos de arriba. Si los intentos se han parado, mira más abajo.
8. Todas las compras fallan: en POE2, cómprale a mano un objeto a Ange y después comprueba la moneda y el oro.

**Había muchos intentos y ahora no hay ninguno.** La cuenta está **Online**, no hay ningún aviso y las búsquedas muestran **Monitoring**, pero en **Trade Logs** no aparece ni un solo intento desde hace 10 o 15 minutos. Entonces pulsa **Stop & release** en la cuenta, espera a **Stopped** y pulsa **Start**. Cambiar las búsquedas o pegar otra vez el POESESSID no suele servir aquí. Si después tampoco llegan intentos, escribe al soporte e indica la cuenta y la hora del último intento.

Si todo esto está bien y sigue sin comprar, escribe al soporte con el número de **Case** de una compra fallida.

<a name="tradenode-log-stages"></a>

### Etapas, lugares y tiempos

Las etapas: **Listing fetch**, **Travel request**, **Hideout loading**, **Seller window**, **Buy**.

Debajo de la ciudad del vendedor, una fila muestra a través de qué pasó la compra:

| Valor | Significado |
|---|---|
| **Helper** | Un ayudante incluido en tu suscripción. |
| **Your helper** | Tu Personal helper. |
| **Your helper slot** | Tu plaza de Super Helper. |
| **Node** | El servidor principal que ejecuta tu cuenta. |
| Un guion | El intento terminó antes de elegir un lugar. |

[Volver al índice](#contents)

<a name="tradenode-stopped"></a>

## El comercio se ha detenido: qué hacer

Abre **Trade** y lee el aviso que hay encima de las búsquedas.

- Un aviso rojo que empieza por "Trading stopped" viene del alijo. Arregla la causa y pulsa **Resume**. Guardar un ajuste cambiado de Auto-stash también reanuda el comercio.
- Un aviso amarillo significa que el comercio está retenido. Termina solo cuando desaparece la causa.
- La propia cuenta está detenida: mira [La cuenta se detuvo](#tradenode-account-stopped).

Si entras en el juego para arreglar algo, pulsa primero **Stop & release** y después **Start**. Si el aviso sigue ahí, pulsa **Resume**.

<a name="tradenode-stash-stops"></a>

### Paradas por el alijo

| El aviso dice | Qué hacer |
|---|---|
| The backpack has no room for the item being bought. | Auto-stash está desactivado. Actívalo, o libera la mochila en el juego y pulsa **Resume**. |
| Every target tab is full. | Libera una pestaña de destino, o añade otro nombre de pestaña. |
| No stash tab would take the items. | Puede que liberar espacio no sirva. Comprueba que las pestañas indicadas son pestañas normales y que tu rango en el gremio permite añadir objetos. Indica otras pestañas. |
| The stash could not be used. | Comprueba los nombres de las pestañas y las casillas protegidas y pulsa **Resume**. |
| The refill currency ran out. | Pon la moneda en una pestaña de reposición y pulsa **Resume**. |
| The auto-stash settings cannot be applied. | El aviso nombra el ajuste: mira más abajo. |
| An item was left held on the cursor. | **Resume** no sirve. Pulsa **Stop & release** y después **Start**. |
| A stash action had no effect in the game. | Pulsa **Resume**. Si vuelve a detenerse, pulsa **Stop & release** y después **Start**. |
| Auto-stash could not finish in five visits. | Mira si hay pestañas llenas y objetos de misión en la mochila y pulsa **Resume**. |
| An item in the backpack is unknown to the size table of this build. | Saca ese objeto de la mochila en el juego y pulsa **Resume**. Di su nombre al soporte. |
| The stash phase was cancelled. | Pulsa **Resume**. |
| The stash phase sent more packets than one visit allows. | Pulsa **Resume**. Si se repite, escribe al soporte. |
| A packet the deposit needs is not known to this build. | Esto no puedes arreglarlo tú. Escribe al soporte. Puedes desactivar Auto-stash hasta que se resuelva. |
| No cause was reported. | Pulsa **Resume**. Si se repite, pulsa **Stop & release** y después **Start**. |

Lo que puede significar "settings cannot be applied":

| Detalle | Qué hacer |
|---|---|
| No target tab is named | Añade una pestaña en **Deposit into these stash tabs**, o elige **Use any tab with room**. |
| No guild target tab is named | Añade una pestaña en **Deposit into these guild stash tabs**. |
| None of the target tab names matches | Copia otra vez los nombres de las pestañas del juego. Comprueba que en **Deposit into** está elegido el alijo correcto. |
| None of the currency source tab names matches | Lo mismo para **Refill protected cells from** y sus pestañas. |
| The protected cells do not fit | Pulsa **Clear all** y elige las casillas otra vez. |

Un objeto de misión en la mochila puede detener el depósito una y otra vez. Sácalo en el juego, o protege su casilla y no le des moneda.

<a name="tradenode-holds"></a>

### El comercio está retenido

| Causa | Qué hacer |
|---|---|
| No hay POESESSID | Pégalo en la cabecera de la cuenta. |
| La web de comercio rechazó el POESESSID | Copia uno nuevo, pégalo y vuelve a iniciar las búsquedas. |
| No hay ninguna búsqueda activada | Inicia una búsqueda. |
| La web de comercio dice que la cuenta no ha iniciado sesión en el juego | Espera a que la cuenta esté **Online**. Después copia el POESESSID de esta misma cuenta del juego y pégalo otra vez, aunque sea el mismo valor. |
| La web de comercio rechazó una búsqueda | Puede que la liga haya terminado. Arregla o quita la búsqueda y después pulsa **Stop & release** y **Start**. |
| Los ajustes no son válidos | Abre las búsquedas, revísalas y guárdalas otra vez. |
| El servicio perdió el rastro de una compra | Retiene el comercio para que nada se pague dos veces. Normalmente se resuelve en unos minutos. Mientras la tarjeta de la cuenta diga que una compra se está resolviendo, espera. Si no, pulsa **Stop & release** y después **Start**. En una cuenta detenida, la marca `engine_control_lost` puede quedarse en la tarjeta: no bloquea nada y desaparece cuando sus búsquedas vuelven a funcionar. |
| El aviso pide actualizar un servidor o un nodo | No te toca a ti arreglarlo. Escribe al soporte. |

<a name="tradenode-account-stopped"></a>

### La cuenta se detuvo

| Mensaje o causa | Qué hacer |
|---|---|
| El oro bajó de **Minimum gold** | Consigue oro, o baja **Minimum gold**, y pulsa **Start**. |
| La sesión del juego terminó porque alguien inició sesión en la cuenta | Sal del cliente del juego y pulsa **Start**. Si no fuiste tú, cambia la contraseña de la cuenta del juego. |
| El inicio de sesión terminó con un error | Léelo en la tarjeta. Mira [La cuenta no arranca](#tradenode-not-starting). |
| No se conectó a tiempo | Pulsa **Start** y responde pronto a la petición de código o de personaje. |
| La suscripción terminó | Renuévala en **Billing** y pulsa **Start**. |
| Detenida por el soporte: **Recent activity** → **Session** dice "Stopped by support." | Escribe al soporte. |
| El servidor se desconectó | Espera. Vuelve solo. |
| Pide la contraseña después de una actualización del servidor | Escríbela y pulsa **Sign in**. Guarda la contraseña para evitarlo. |

<a name="tradenode-searches-stopped"></a>

### Las búsquedas se desactivaron

Recibes el mensaje **Searches stopped** con uno de estos motivos:

- El personaje no volvió al juego en 10 minutos. Inicia la cuenta, espera a **Online** e inicia las búsquedas.
- La IP propia del grupo volvió a la cuenta: la IP terminó o se canceló. Renuévala o elige otra en **Group IP**.
- No había sitio: ya funcionan 20 búsquedas en esa IP o con ese POESESSID. Detén algunas, o mira [IP adicionales](#tradenode-ips).
- No se pudo usar la IP del grupo. Pon **Group IP** en **Auto** e inicia el grupo.
- La web de comercio rechazó el POESESSID. Pega uno nuevo e inícialas.

[Volver al índice](#contents)

<a name="tradenode-not-starting"></a>

## La cuenta no arranca

Cuando **Start** está en gris o se rechaza, la tarjeta dice por qué.

| El panel dice | Qué hacer |
|---|---|
| La suscripción ha caducado, o no hay ninguna | Cómprala o renuévala en **Billing**. |
| La suscripción está congelada por el soporte | Escribe al soporte. Tus días restantes se conservan. |
| La suscripción fue anulada por el soporte | Escribe al soporte, o compra una nueva. |
| Tu dirección de correo no está confirmada | Abre el enlace del correo, o pulsa **Send the link again**. |
| Otra cuenta de este juego está en marcha | Pulsa **Stop & release** en ella y espera a **Stopped**. |
| La cuenta del otro juego está usando la suscripción | Detén esa cuenta, o compra una suscripción también para este juego. |
| Otra de tus cuentas todavía usa tu suscripción | Si hay una en marcha, pulsa **Stop & release** en ella y espera a **Stopped**. Si no hay ninguna en marcha, pulsa **Start** otra vez dentro de un minuto. Si el mensaje sigue, haz [estos pasos](#tradenode-last-work). |
| La cuenta que usaba antes tu suscripción está terminando su último trabajo | Pulsa **Start** otra vez en unos segundos. Si sigue rechazada después de dos minutos: mira [Una cuenta está terminando su último trabajo](#tradenode-last-work). |
| El horario da esta hora a otra cuenta | Iníciala en su propia franja o en tiempo libre, o pon el horario en **Off**. |
| Se necesita una contraseña | Escríbela y guárdala. |
| Se está preparando una dirección para la cuenta | Espera cerca de un minuto y pulsa **Start** otra vez. |
| Se están actualizando los servidores | Espera a que termine la actualización que muestra el aviso. |
| No se puede contactar con el servidor | Vuelve a intentarlo en un momento. Si dura, escribe al soporte. |
| No hay ningún servidor asignado, o no hay ninguna dirección libre | Escribe al soporte. |
| El juego todavía no está disponible | El comercio de este juego está desactivado por ahora, a menudo después de una actualización del juego. Mira el **Changelog**. |

<a name="tradenode-signin-fails"></a>

### El inicio de sesión falla

1. Lee el motivo en la tarjeta de la cuenta.
2. Comprueba el correo y la contraseña: inicia sesión con ellos en el cliente normal del juego o en la web oficial. Después detén la cuenta aquí, abre **Account & session** y escríbelos otra vez.
3. Escribe solo el código más reciente. Uno anterior ya no sirve. Si no llegó ningún correo, mira la carpeta de spam, pulsa **Stop & release**, espera un minuto y pulsa **Start**.
4. La cuenta debe tener un personaje en el juego que elegiste, POE2 o POE1.
5. Comprueba el **Game realm**.
6. En el cliente del juego, lleva el personaje a su propio escondite y después sal del juego. Desde otros lugares, el servicio no puede entrar en el juego.
7. Justo después de una actualización del juego o durante el mantenimiento del juego nadie puede iniciar sesión. Espera.
8. No pulses **Start** una y otra vez después de un error. Espera unos minutos entre intentos.

Si sigue fallando, escribe al soporte con el texto de la tarjeta. Nunca envíes tu contraseña.

[Volver al índice](#contents)

<a name="tradenode-notifications"></a>

## Notificaciones

1. Abre **Notifications**.
2. Pulsa **Link Discord** o **Link Telegram** y sigue los pasos.
3. Marca los eventos que quieras, para cada canal por separado.
4. Pulsa **Send a test**. Funciona una vez por minuto.

**Unlink** desconecta un canal.

Mientras tu suscripción está activa, vincular Discord aquí te da además automáticamente el rol de TradeNode en nuestro servidor de Discord, y con él el canal privado de TradeNode. Nadie tiene que dártelo. Si falta el rol, comprueba que te uniste al servidor con la misma cuenta de Discord que está vinculada aquí. Si sigue sin llegar, escribe al soporte.

<a name="tradenode-notification-events"></a>

### Eventos

| Grupo | Eventos |
|---|---|
| Te necesita | **Waiting for you**, **Trading stopped**, **A POESESSID was refused**, **Account stopped**, **Searches stopped**, **Scheduled sign-in failed** |
| Conexión | **Session dropped**, **Search rate limited**, **Server problems**, **Server updates** |
| Compras | **Purchases**, **Failed purchases**, **Purchase summary** |
| Tienda (POE2) | **Item listed in your shop**, **Shop listing problems** |
| Currency Exchange (POE2) | **Exchange order placed**, **Exchange order filled**, **Exchange: stash tab full**, **Exchange: gold limit**, **Exchange problem**, **Exchange stopped** |
| Servicio | **Updates**, **Service notices**, **Payments and services**, **Billing and service problems** |

Al principio están desactivados: **Purchases**, **Failed purchases**, **Search rate limited**, **Item listed in your shop**, **Exchange order placed** y **Exchange order filled**. Márcalos si quieres un mensaje por cada uno.

- **Purchase summary** llega cada 1, 3, 5, 9, 12 o 24 horas, como elijas, y solo cuando se ha intentado algo. Si cambias el intervalo y guardas, empieza de nuevo desde ese momento: el primer resumen llega un intervalo completo después y cubre solo ese tiempo.
- **Billing and service problems** también avisa de que una IP adicional termina pronto, de que su renovación automática no salió o de que su periodo ha terminado.
- **Message contents** define qué líneas tiene un mensaje de compra y en qué orden. **Preview** lo muestra.
- Para silenciar una búsqueda, abre **Edit this search** y desmarca ahí la casilla de notificación.

<a name="tradenode-popups"></a>

### Ventanas emergentes y sonido en el panel

- **Show pop-ups on this panel** las activa y desactiva. El panel debe estar abierto.
- **Close a pop-up after (seconds)**: de 0 a 3600. 0 la mantiene hasta que la cierres.
- **Play a sound** activa el sonido. Elige el sonido y el volumen. Si no suena: haz clic una vez en cualquier parte de la página, los navegadores lo necesitan.

Si no llegan mensajes a Discord o Telegram, comprueba que tu suscripción está activa, el canal está vinculado, el evento está marcado en su columna y **Send a test** llega. En Discord, permite los mensajes directos del servidor. En Telegram, no bloquees el bot.

[Volver al índice](#contents)

<a name="tradenode-subscriptions"></a>

## Facturación

**Billing** contiene **Optional services**, **Subscription**, **Balance**, **Licence keys**, **Billing history** y **Orders**. Los precios se muestran ahí antes de que pagues.

**Subscription** tiene una fila para POE2 y una fila para POE1, cada una con su propia fecha de fin.

- Comprar: pulsa **Buy 30 days for POE2** o **Buy 30 days for POE1**, o **Pay … from balance** en la fila. Ese botón aparece cuando tu saldo alcanza.
- Renovar: pulsa **Renew POE2 for 30 days** o **Renew POE1 for 30 days**. Los 30 días se suman a lo que queda, así que no pierdes nada por renovar antes, tampoco con la renovación automática activada. Lo mismo vale para las IP adicionales y los ayudantes. También puedes renovar después del final.
- Renovar solo: marca **Renew POE2 automatically from my balance** (igual para POE1). Paga 24 horas antes del final. Si el saldo es demasiado bajo, no se cobra nada y recibes un correo. Se intenta una vez por cada periodo: después de recargar, renueva a mano. El interruptor sigue activado para el periodo siguiente. Una suscripción que ya ha terminado no se renueva sola.
- Congelada por el soporte: la cuenta se detiene y los días restantes se conservan. Escribe al soporte.

A veces no hay ninguna plaza libre para una suscripción nueva, o los primeros 30 días cuestan más. **Billing** lo dice antes de que pagues. Renovar mantiene el precio habitual mientras tu suscripción está activa. Si la dejas terminar y todas las plazas están ocupadas, volver a empezarla cuesta lo mismo que una nueva. Así que renueva a tiempo.

<a name="tradenode-pay"></a>

### Pagar un pedido

En el panel se paga con criptomoneda. No admite tarjetas bancarias ni PayPal. Elige la moneda en **Pay with**: enumera las monedas que puedes usar ahora. Envía exactamente la cantidad que se muestra, en la misma red, antes de que la factura termine.

| Estado del pedido | Qué hacer |
|---|---|
| **Awaiting payment** | Págalo. **Pay** o **Resume payment** abre la factura otra vez. En los ayudantes, **Cancel invoice** la cancela. |
| **Paid** | Hecho. |
| **Under review** | El pago se tiene que revisar a mano, por ejemplo porque la cantidad es distinta. Escribe al soporte si dura, y también antes de volver a enviar nada. Con USDT, el pedido también se completa solo si llega exactamente la cantidad mostrada antes de que se acabe su tiempo. |
| **Expired** | Se acabó el tiempo. No lo pagues: haz un pedido nuevo. Si ya enviaste el dinero, no se ha perdido: escribe al soporte con el número de pedido, puede abonarlo a este pedido. |
| **Canceled** | Se canceló. |

**Con tarjeta bancaria:** compra una clave de TradeNode en una de las tiendas en línea Digiseller, Plati o FunPay y después [canjéala como vale](#tradenode-vouchers) en **Billing**. Si la página que se abre después de una compra en Digiseller dice que Digiseller no responde, no se ha perdido nada: abre el mismo enlace otra vez en unos minutos.

**Prueba y reembolsos:** TradeNode no tiene período de prueba y los pagos no se reembolsan. Si no estás seguro, lee antes [qué hace TradeNode](#tradenode) y pregunta en nuestro servidor de Discord antes de pagar.

Un pago con criptomoneda necesita un tiempo para que la red lo confirme. Un pago enviado en los últimos minutos del plazo también cuenta: el pedido cambia solo a **Paid** en cuanto se encuentra el pago, aunque hasta entonces ponga **Expired**. Si has pagado y el pedido no cambia, escribe al soporte con el número de pedido.

<a name="tradenode-balance"></a>

### Saldo

Recarga en **Balance**. El panel muestra la cantidad mínima y la máxima. El saldo paga suscripciones, IP adicionales, ayudantes y renovaciones automáticas. No se devuelve como dinero.

<a name="tradenode-vouchers"></a>

### Vales

Una clave de vale da 30 días de TradeNode para el juego que elijas.

Para canjear: pega la clave en **Voucher key**, pulsa **Redeem voucher** y después el botón del juego.

Para comprar: en **Buy voucher keys** elige cuántas, de 1 a 20 en un pedido. Después del pago pulsa **Reveal voucher keys** en **Orders**. Se muestran una sola vez y también se envían por correo. Guárdalas.

El botón sigue ahí siete días o hasta que lo pulses, en la página del pedido y en **Orders**, también cuando el correo no se pudo entregar. Si no has abierto las claves y el correo no llegó, por ejemplo porque la dirección era incorrecta, escribe al soporte con el número de pedido: puede enviarlas a la dirección correcta.

- Una clave rechazada no se gasta. El mensaje dice por qué: por ejemplo, puede que ahora no haya plaza para una suscripción nueva. Prueba más tarde o pregunta al soporte. Una clave comprada al precio más alto, cuando todas las plazas estaban ocupadas, no necesita una plaza libre, solo una dirección IP libre. Si no hay ninguna, el panel da la misma respuesta: "All places on the server are taken right now". En ese caso no compres otra clave, escribe al soporte.
- **Pending subscription credits**: pulsa **Apply (+30 days)** y elige el juego.

<a name="tradenode-fixer-keys"></a>

### Claves de licencia para POEFixer

**Licence keys** vende claves para el programa POEFixer de tu PC. No son una suscripción de TradeNode, y una suscripción de TradeNode no es una clave del programa.

1. Elige el tipo de clave, cuántas (de 1 a 50) y para cuántos días (de 1 a 365).
2. Pulsa **Buy keys** y paga.
3. Tus claves están en **Your keys**. **Copy** copia una. Los días empiezan cuando la clave se usa por primera vez.

[Volver al índice](#contents)

<a name="tradenode-security"></a>

## Seguridad de la cuenta web

Abre **Settings**.

- **Change password** cierra tu sesión en todos los dispositivos. Si inicias sesión con Google, pulsa **Signed in with Google, or forgot your password? Email me a set-password link** y elige una contraseña desde el correo.
- **Change email**: escribe la dirección nueva y pulsa **Send confirmation link**. La dirección antigua se mantiene hasta que abras el enlace.
- **Signed-in devices** muestra dónde tienes la sesión iniciada. **Sign out everywhere** las cierra todas.

Para activar la autenticación en dos pasos, escribe tu contraseña actual, pulsa **Set up authenticator**, escanea el código con una aplicación de autenticación, escribe su código y pulsa **Turn on two-factor**. Guarda los diez códigos de recuperación: se muestran una sola vez y cada uno sirve una vez. Después vuelve a iniciar sesión.

Para desactivarla, pulsa **Turn off two-factor**. **Replace recovery codes** crea diez nuevos y anula los antiguos.

Si pierdes el teléfono: inicia sesión con un código de recuperación y configúrala otra vez. Si no te quedan códigos de recuperación: escribe al soporte e indica la dirección de correo de tu cuenta.

Nadie del soporte te pide tu contraseña, tu código de inicio de sesión, tus códigos de recuperación ni tu POESESSID. No se los envíes a nadie.

Para que se borren tu cuenta web y sus datos, escribe al soporte.

[Volver al índice](#contents)

<a name="tradenode-help"></a>

## Actualizaciones, soporte y preguntas

**Changelog**, en el menú del panel, enumera lo que ha cambiado. Lo mismo se publica en nuestro servidor de Discord.

Durante una actualización del servidor, el panel muestra un aviso. El comercio se pausa. Después de la actualización, cada cuenta que estaba en marcha arranca de nuevo y sigue comerciando sola. Una cuenta que detuviste tú durante la actualización se queda detenida. Una cuenta sin contraseña guardada puede pedirla después.

Si un botón no hace nada, o el panel dice que la página está desactualizada, recarga la página y púlsalo otra vez.

Soporte: nuestro [servidor de Discord](https://discord.gg/ysg64jfG62). El panel muestra los contactos actuales dondequiera que te pida escribir al soporte.

Envía: qué juego, el nombre de la cuenta en el panel, el texto del mensaje o del aviso, y el número de **Case** de la compra o el número de pedido. Nunca envíes contraseñas, códigos, claves de vale ni el POESESSID.

<a name="tradenode-faq"></a>

### Preguntas frecuentes

*¿Tiene que estar encendido mi ordenador?* No. TradeNode funciona con tu ordenador apagado. Cierra el panel cuando las búsquedas estén en marcha.

*¿Tiene que estar conectado mi personaje en mi PC?* No. Sal del juego: TradeNode inicia la sesión de la cuenta por sí mismo.

*¿Qué Game realm es el mejor?* **Texas (US)**. Está marcado como **Best** en el panel. Los reinos son servidores de inicio de sesión del juego. Para TradeNode no importa el reino cercano a tu casa, porque tu ordenador no participa.

*¿Puedo jugar mientras comercia?* No con la misma cuenta del juego. Pulsa antes **Stop & release**, o juega con otra cuenta.

*¿Compra objetos que ya están publicados?* No. Una búsqueda compra solo lo que se publica después de iniciarla.

*¿Search refresh compra más rápido?* No. Repite una búsqueda en cada IP para captar publicaciones que la búsqueda en vivo no vio: mira [Search refresh](#tradenode-search-refresh).

*¿Pueden comerciar dos cuentas a la vez?* Una de cada juego, con una suscripción para cada juego. Dos cuentas del mismo juego se turnan, también con dos suscripciones: mira [Horario](#tradenode-schedule).

*¿Hay un límite de gasto?* No. Pon límites de precio en las búsquedas y usa el [filtro de moneda](#tradenode-currency-filter).

*¿Por qué se compró un objeto que no quería?* Coincidía con una de tus búsquedas. Abre su fila en **Trade Logs** para ver cuál y haz esa búsqueda más concreta.

*¿Por qué un objeto comprado no está en mi alijo?* Mira primero la mochila: el depósito solo empieza cuando la mochila pasa de tu porcentaje. Un objeto que ocupa una [casilla protegida](#tradenode-protected-cells) sin moneda se queda ahí. Después mira las otras pestañas y, en POE2, la tienda si la publicación está activada.

*¿Necesito una clave de POEFixer?* No. TradeNode tiene su propia suscripción.

*¿También fabrica objetos o juega mapas?* No. TradeNode solo comercia: compra, usa el alijo y, en POE2, publica objetos y usa el Currency Exchange.

*¿Qué búsqueda compró este objeto?* Su fila en **Trade Logs** nombra el grupo y la descripción de la búsqueda.

*¿Funciona después de una actualización del juego?* Puede hacer una pausa hasta que el servicio esté listo para la nueva versión. El **Changelog** y nuestro servidor de Discord dicen cuándo.

*¿Puedo pagar con tarjeta bancaria?* En el panel no, pero sí en las tiendas en línea Digiseller, Plati y FunPay: mira [Pagar un pedido](#tradenode-pay).

*¿Hay período de prueba o reembolso?* No. TradeNode no tiene período de prueba y los pagos no se reembolsan.

*¿Es seguro para mi cuenta del juego?* No, nadie puede prometerlo. El comercio automático es más arriesgado que las demás funciones de nuestros programas. TradeNode juega la cuenta por ti, y las condiciones de uso del juego restringen el juego automatizado. Las cuentas del juego que comercian solas sí reciben baneos. No uses una cuenta que no puedas permitirte perder. La decisión es tuya.

[Volver al índice](#contents)
