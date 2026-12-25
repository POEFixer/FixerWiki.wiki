# Guía de uso de POE1Fixer

Esta guía es para POE1Fixer, el programa para Path of Exile 1. Para Path of Exile 2, abre la [guía de POE2Fixer](wiki_es): varias teclas, pestañas y rutas de menú son distintas.

[Todos los idiomas](Home) · [Trade Bridge para POE1Fixer](POE1-Trade-Bridge-ES) · [Cookies de comercio para POE1Fixer](POE1-Trade-Cookies-ES) · [TradeNode](TradeNode-ES)

<a name="contents"></a>

| Quiero… | Abrir |
|---|---|
| Instalar el programa e iniciar sesión | [Inicio rápido](#quick-start) |
| Encontrar y comprar objetos | [Comercio](#trade) |
| Elegir cómo se compra un objeto | [Ajustes de compra](#buy-settings) |
| Guardar en el alijo los objetos comprados | [Almacenamiento automático](#auto-stash) |
| Limitar lo que se gasta, ver lo que se compró | [Límites de gasto y Registros de comercio](#limits-and-logs) |
| Volver al juego después de una desconexión | [Recuperación AFK](#afk-recovery) |
| Recibir mensajes en el juego, en Discord o en Telegram | [Notificaciones](#notifications) |
| Usar frascos automáticamente | [AutoPot](#autopot) |
| Ver el mapa, las rutas y la guía de la campaña | [Radar](#radar) |
| Cambiar el aspecto del juego | [Suavizador](#smoother) |
| Iniciar el juego con otra cuenta de Windows | [Usuario limitado](#limited-user) |
| Añadir complementos | [Complementos](#plugins) |
| Cambiar idioma, teclas, tamaño o actualizar | [Configuración](#configuration) |
| Resolver un problema | [Solución de problemas](#help) |
| Comerciar con el ordenador apagado | [TradeNode para POE1](#tradenode) |

Los nombres en negrita son botones, pestañas o secciones que debes buscar en el programa.

<a name="quick-start"></a>

## Inicio rápido

1. Descarga POE1Fixer desde [poefixer.trade](https://poefixer.trade) ([enlace directo](https://poefixer.trade/download/latest?product=poe1)). La misma página ofrece POE2Fixer: son dos programas distintos, y ninguno se puede cambiar al otro juego. Una clave de licencia funciona en los dos, pero solo en uno de ellos a la vez.
2. Descomprime el archivo entero en una carpeta propia, no en la raíz de un disco, ni en la carpeta de Windows, ni en la carpeta del juego. No inicies el programa desde dentro del archivo comprimido.
3. Inicia `POE1Fixer.exe`. Windows pide permisos de administrador; concédelos.
4. Elige el **Idioma** en la tarjeta de inicio de sesión. El programa lo toma de Windows la primera vez.
5. Pega tu clave en **Clave de licencia** y pulsa **Pagado**. Sin clave, pulsa **Gratis**. La clave se recuerda para el siguiente inicio.
6. Si se ofrece una actualización, instálala.
7. Inicia Path of Exile, preferiblemente en pantalla completa en ventana, y entra en el juego con un personaje.
8. Mira el icono del enchufe en el extremo derecho de la fila de pestañas. Verde significa que el programa está conectado al juego.
9. Pulsa Insert para ocultar o mostrar la ventana del programa.

Antes de la primera compra automática, recuerda la tecla de parada: F12 detiene todo el comercio de golpe.

Si se rechaza el inicio de sesión, mira [Problemas al iniciar sesión](#sign-in-problems). Si el programa no arranca en absoluto, mira [El programa no arranca](#does-not-start).

<a name="main-window"></a>

### La ventana principal

Las pestañas son, de izquierda a derecha: **Comercio**, **AutoPot**, **Radar**, **Complementos**, **Configuración**, **Suavizador**, **Usuario limitado**, Debug y **Registros del Sistema**. Debug es para los desarrolladores; ábrela solo cuando el soporte lo pida.

En el extremo derecho de la fila:

- El indicador de licencia: cuánto tiempo le queda a tu clave, **Toda la vida** para una clave sin final, o **Gratis**.
- La versión, por ejemplo `v54`. Cuando hay una actualización disponible se convierte en un botón de actualización.
- **Unirse a Discord**. Con una clave de pago vincula tu cuenta de Discord y abre nuestro servidor; mira [Discord y Telegram](#discord-telegram).
- El icono del enchufe. Verde: en el juego (con **Modo de compra** en **WGC**: se ha encontrado el juego). Amarillo: conectando, todavía no hay personaje en el juego, o hay un problema. Rojo: no se encontró el juego. Pon el ratón encima para leer el motivo.

Si hay varias ventanas del juego abiertas, haz clic en el icono del enchufe y elige una en **Proceso de juego**. **Automático (recomendado)** deja que elija el programa, **Actualizar** vuelve a leer la lista.

Una pestaña bloqueada dice por qué lo está:

| Lo que dice la pestaña | Qué significa |
|---|---|
| "característica paga" | La pestaña no forma parte de tu acceso actual. Inicia sesión con una clave que la incluya y reinicia POE1Fixer. |
| "Sin conexión con el servidor" | La lista de tus funciones todavía no ha llegado. La pestaña se abre sola cuando llega. Si pasa más de un minuto, comprueba la conexión a internet y reinicia POE1Fixer. |

Qué pestañas necesitan clave: mira [Gratis y de pago](#free-and-paid).

Algunas pestañas están en gris mientras **Modo de compra** es **WGC**; mira [Memoria o WGC](#buy-mode).

<a name="free-and-paid"></a>

### Gratis y de pago

| Parte de POE1Fixer | Qué necesita |
|---|---|
| **Comercio** (todas las compras automáticas), **Radar** (con la guía de misiones), mensajes en Discord y Telegram | Una clave de pago |
| **Suavizador**, **AutoPot**, **Complementos** (todos los complementos del catálogo), **Usuario limitado**, **Configuración**, **Registros del Sistema** | Nada. Pulsa **Gratis** al iniciar sesión. |

- No hay ninguna clave especial para Path of Exile 1. La clave normal de POE2Fixer abre también POE1Fixer, así que solo necesitas una.
- Una clave con comercio por paquetes también funciona, pero aquí no añade nada: comerciar con el juego cerrado solo existe en POE2Fixer.
- Una clave no está atada a un PC. Ejecuta un programa a la vez.

Si esto cambia alguna vez, una pestaña bloqueada lo dirá después del inicio de sesión.

<a name="not-included"></a>

### Lo que POE1Fixer no tiene

- No hay ningún interruptor entre los juegos. Path of Exile 2 necesita el programa aparte POE2Fixer.
- No hay teclas para habilidades: ni atajos personalizados, ni macros, ni un complemento para ello. [AutoPot](#autopot) solo pulsa frascos.
- No hay precios de objetos en el juego, ni fabricación, ni herramientas del Atlas, ni Currency Exchange automático, ni recogida de botín.
- No se puede comprar con el juego cerrado. Para eso está [TradeNode](#tradenode).
- No hay ningún ajuste de proxy.
- No hay versión para Linux, macOS, Steam Deck ni consolas. POE1Fixer es un programa de Windows, y el juego tiene que funcionar en el mismo PC.

El [catálogo de complementos](#plugins) es pequeño. Lo que contiene ahora lo ves en **Complementos → Catálogo**.

<a name="trade"></a>

## Comercio

POE1Fixer vigila las búsquedas de la web de comercio oficial y compra lo que encuentran. Viaja al escondite del vendedor, compra el objeto en la ventana de la tienda y puede volver a casa. El juego tiene que estar en ejecución en este ordenador, con un personaje dentro. Comerciar necesita una clave de pago.

Lo que tiene que estar listo:

- Una fuente de datos de la web de comercio: la extensión del navegador ([Trade Bridge](POE1-Trade-Bridge-ES)) o las cookies ([Cookies de comercio](POE1-Trade-Cookies-ES)).
- El navegador o las cookies pertenecen a la misma cuenta que está en el juego.
- El personaje tiene nivel 25 o superior. La web de comercio rechaza los inferiores.
- El personaje juega en la liga de la búsqueda.
- La moneda está en el inventario del personaje. La moneda del alijo no cuenta. La [reposición de moneda](#currency-restock) puede rellenarla desde el alijo.
- El personaje tiene suficiente oro para los viajes y espacio libre en el inventario.

No uses tu cuenta principal para esto: el comercio automático siempre conlleva riesgo de baneo.

<a name="first-search"></a>

### Inicia tu primera búsqueda

1. Configura [Trade Bridge](POE1-Trade-Bridge-ES) o las [Cookies de comercio](POE1-Trade-Cookies-ES).
2. Abre en tu navegador la web de comercio oficial `https://www.pathofexile.com/trade` e inicia sesión.
3. Elige la liga, los filtros del objeto y un precio que aceptes pagar. Ejecuta la búsqueda.
4. Copia la dirección completa de la barra de direcciones del navegador. No tiene que terminar en `/live`.
5. En POE1Fixer, abre **Comercio → Enlaces de Comercio** y pulsa el botón + encima de la lista. Pega la dirección, escribe una etiqueta y pulsa **Rastrear URL**.
6. Pulsa el botón de reproducir de la búsqueda.
7. Espera a que **Estado** muestre **Monitoreando**. Las publicaciones nuevas que coincidan se compran ahora solas.

Empieza con una búsqueda concreta. Añade más cuando funcione.

Para detener una búsqueda, pulsa su botón de detener. Para detenerlo todo, pulsa F12.

<a name="live-or-manual"></a>

### Live Search o Compra manual

| | Cómo se inicia | Qué hace |
|---|---|---|
| Live Search | El botón de reproducir de una búsqueda | Espera publicaciones nuevas y las compra |
| **Compra manual** | El carrito de una búsqueda | Compra de las publicaciones que ya existen |

**Compra manual** abre **Configuración de Compra Manual**. Escribe un número en **Límite de Cantidad (0 = Sin Límite):** y pulsa **Comprar Cantidad Específica**, o pulsa **Comprar TODO lo Listado**. **Comprar TODO lo Listado** puede comprar muchos objetos, así que comprueba antes el precio de la búsqueda. Se pueden comprar varios objetos de un mismo vendedor en una sola visita. Pulsa el carrito otra vez para cancelar.

Con la fuente **Integrado (tls-client)**, varias compras manuales esperan en una cola. Con **Extensión del navegador**, inicia la siguiente cuando haya terminado la primera.

Las dos no funcionan a la vez. "No se puede iniciar Manual Buy" significa: detén antes las búsquedas en vivo. "No se puede iniciar Live Search" significa: deja que termine la compra manual o cancélala.

POE1Fixer hace una compra cada vez. Las publicaciones que aparecen mientras compra o deposita se saltan.

<a name="search-list"></a>

### La lista de búsquedas

| Botón de una búsqueda | Qué hace |
|---|---|
| Reproducir / detener | Inicia o detiene la búsqueda en vivo |
| Carrito | **Compra manual** |
| Lápiz | **Editar nota y URL**: cambia la etiqueta, la dirección o el grupo |
| Engranaje | **Configuración de Búsqueda**: filtros de precio y otros ajustes de esta búsqueda |
| Portapapeles | Registros de comercio de esta búsqueda |
| Papelera | Quita la búsqueda después de **Sí, Eliminar** |

Haz clic en el nombre de una búsqueda para abrirla en el navegador. Haz clic derecho en el nombre y usa **Mover al grupo** para moverla.

**Estado** muestra **Monitoreando** (funciona), **Vinculando...** (conectando), **Pausado**, **Detenido**, **Compra manual**, o un tiempo de espera cuando la web de comercio pide una pausa. La búsqueda sigue sola después de ese tiempo.

**Pausado** se mantiene cuando se alcanzó un límite de gasto o, con **Integrado (tls-client)**, cuando la web de comercio rechazó la búsqueda, por ejemplo porque el personaje juega en otra liga. Arregla el motivo, pulsa el botón de la búsqueda para detenerla y después pulsa reproducir.

Si una búsqueda se queda en **Vinculando...**: con **Extensión del navegador**, abre su pestaña fijada, inicia sesión, supera la comprobación del navegador y [actualiza la extensión](POE1-Trade-Bridge-ES#update). Con **Integrado (tls-client)**, introduce un POESESSID nuevo.

**Rendimiento** cuenta lo que ha hecho esta búsqueda: viajes a vendedores, objetos comprados, intentos fallidos, objetos que tenían demanda y cuánto se ha usado de un límite de gasto. Pon el ratón sobre un número para leer su nombre. **tiempo de compra** muestra cuánto duró la última compra; pon el ratón encima para ver las etapas.

El botón de reproducir está en gris mientras no se encuentra el juego. **Compra manual** también está bloqueada mientras se muestra la línea roja "Trade detenido"; mira [El comercio se detuvo solo](#trade-stopped).

<a name="trade-groups"></a>

### Grupos

1. Pulsa el botón de la carpeta que hay encima de la lista, escribe un **Nombre del grupo** y pulsa **Crear**.
2. Añade búsquedas con el + de la cabecera del grupo, o haz clic derecho en el nombre de una búsqueda y elige **Mover al grupo**.
3. Los botones de la cabecera inician o detienen todas las búsquedas del grupo. El lápiz cambia el nombre del grupo.

Las búsquedas sin grupo están en **Desagrupados**, al final. Un grupo sin búsquedas desaparece al reiniciar el programa. No hay ningún botón que inicie todos los grupos a la vez, y POE1Fixer no tiene exportación ni importación de búsquedas.

<a name="price-filters"></a>

### Filtros de precio y otros ajustes de una búsqueda

El engranaje de una búsqueda abre **Configuración de Búsqueda**. Los cambios se guardan enseguida; **Guardar y Cerrar** cierra la ventana.

| Ajuste | Activado | Desactivado |
|---|---|---|
| **Filtros de Ganancia** | Marca una moneda y define **Mín** y **Máx**. Solo se compran las publicaciones en una moneda marcada y dentro de su rango. 0 en **Máx** significa sin límite superior. | Desmarca todas las monedas: se compra cualquier precio |
| **Auto-Reconexión** | La búsqueda vuelve a conectarse sola tras un corte, hasta 5 intentos seguidos | Se queda detenida |
| **Activar notificaciones** | Se te avisa de los hallazgos de esta búsqueda. El mensaje de Discord y Telegram sobre una compra también sigue esta casilla. | No hay mensajes de esta búsqueda |
| **Activar retraso de susurro** | **Compra manual** espera **Retraso (ms):** (de 1 a 10000, al principio 500) después de cada objeto comprado. Solo con la fuente **Integrado (tls-client)**. | Sin pausa |

Una moneda que no está en la lista no se puede marcar. En cuanto hay una moneda marcada, los precios en todas las demás se saltan.

El precio escrito en la búsqueda de la web de comercio también se aplica siempre. Si una búsqueda encuentra objetos pero nunca compra, mira primero los **Filtros de Ganancia**.

<a name="data-source"></a>

### Fuente de datos de comercio

**Comercio → Configuración → Fuente de datos de comercio → Fuente** decide cómo habla POE1Fixer con la web de comercio.

| Fuente | Qué necesita | Guía |
|---|---|---|
| **Extensión del navegador** (la predeterminada) | Tu navegador se queda abierto, con la extensión y la sesión iniciada en la web de comercio | [Trade Bridge](POE1-Trade-Bridge-ES) |
| **Integrado (tls-client)** | La cookie POESESSID; no hace falta navegador mientras se comercia | [Cookies de comercio](POE1-Trade-Cookies-ES) |
| **Agente TLS remoto** | Tu propio equipo Linux y la cookie POESESSID | [Agente remoto](POE1-Trade-Bridge-ES#remote-agent) |

Cambiar la fuente detiene las búsquedas en marcha. Vuelve a iniciarlas después.

POE1Fixer no tiene ningún ajuste de proxy. Con **Agente TLS remoto**, las búsquedas se ejecutan en tu propio equipo Linux; el juego sigue usando la conexión de tu PC.

Con todas las fuentes, POE1Fixer y el juego siguen abiertos en tu ordenador. Para comerciar con el ordenador apagado, mira [TradeNode](#tradenode).

<a name="buy-settings"></a>

## Ajustes de compra

Abre **Comercio → Configuración** y busca **Compra automática en el juego**. Estos ajustes se aplican a todas las búsquedas.

Cuando se abre la tienda del vendedor, POE1Fixer encuentra el objeto y hace clic en él en la ventana del juego. Usa tu ratón y tu teclado reales: el puntero se mueve, y la ventana del juego pasa al frente, también si estaba minimizada. No hay ningún modo que compre sin el ratón.

- Mientras las búsquedas solo esperan, puedes usar otras ventanas del PC.
- Durante una compra o un depósito, no toques el ratón ni el teclado.
- F12 detiene la compra en curso.

<a name="buy-mode"></a>

### Memoria o WGC

| **Modo de compra** | Cómo encuentra el objeto | Cuándo elegirlo |
|---|---|---|
| **Memoria** (predeterminado) | Lee la tienda del juego y hace clic en la casilla exacta | Normalmente. Es el modo más rápido y fiable. |
| **WGC** | Busca en la pantalla el objeto resaltado | Cuando el programa todavía no es compatible con la nueva versión del juego |

**WGC** necesita el juego en modo Windowed o Borderless. Mientras está activado, POE1Fixer no lee el juego, así que **AutoPot**, **Radar**, Debug, **Límites de gasto**, **Almacenamiento automático** y la recuperación AFK no están disponibles. Vuelve a **Memoria** para usarlos.

<a name="shop-open"></a>

### Cuando la tienda no se abre

Estos ajustes solo funcionan en el modo **Memoria**.

- **Abrir la tienda yo mismo** (activado de forma predeterminada). Si la tienda no se abre después del viaje, el personaje camina hasta Faustus en el escondite del vendedor y elige "Comprar objetos". Se intenta una vez por compra. Desmárcalo para desactivarlo.
- **Esperar antes de intentarlo**: cuánto esperar primero a la tienda, de 1000 a 15000 ms, predeterminado 3000. Un valor más alto ayuda cuando tus pantallas de carga son largas.
- El texto **"Comprar objetos"** (Purchase Items): déjalo vacío. El programa conoce la redacción en los idiomas del juego. Rellénalo solo cuando el registro diga que ninguna fila coincidió; copia la fila que muestra el registro.
- **Intervalo de clic**: la pausa entre clics repetidos, de 1 a 300 ms, predeterminado 15. Un valor más bajo repite antes un clic perdido. El primer clic nunca se retrasa.

<a name="return-home"></a>

### Regresar al escondite

**Regresar al escondite después de un viaje comercial (/hideout)** está activado de forma predeterminada. Después de cada viaje, también cuando el objeto ya se había vendido, el personaje vuelve a tu escondite. Desmárcalo para quedarte en el escondite del vendedor.

<a name="in-demand"></a>

### El artículo está en demanda

La web de comercio puede responder que un objeto tiene demanda: otro comprador llegó primero.

**El artículo está en demanda - susurra de nuevo** (en **Susurrar / teletransportarse**, desactivado de forma predeterminada) envía en ese caso la misma petición una vez más, como al pulsar el botón "Teleport anyway?" de la propia web. Márcalo para activarlo. El objeto puede venderse igualmente antes de que llegues.

<a name="force-teleport"></a>

### Forzar teletransporte

**Forzar teletransporte (continuar = verdadero)** pide a la web que te teletransporte aunque otro comprador haya llegado primero.

El programa lo marca como "RIESGO DE BANEO MUY ALTO" y advierte de una "probabilidad muy alta de un baneo permanente e irrecuperable de la cuenta". Aconseja usar en su lugar **El artículo está en demanda - susurra de nuevo**. La decisión y el riesgo son tuyos.

- Activar: márcalo, lee la advertencia y pulsa **Sí, acepto el riesgo de baneo**.
- Desactivar: desmárcalo.
- Nunca se guarda. Después de cada inicio de POE1Fixer está desactivado.

<a name="auto-stash"></a>

## Almacenamiento automático

El Almacenamiento automático pone los objetos comprados en tu propio alijo o en el alijo del gremio cuando el inventario se llena. Funciona con las búsquedas en vivo y con **Compra manual**. Necesita **Modo de compra** en **Memoria** y un alijo en tu escondite.

Está activado de forma predeterminada: **Comercio → Configuración → Almacenamiento automático → Guardar automáticamente artículos comprados**. Desmárcalo para desactivarlo. Los ajustes de abajo solo se muestran mientras está activado. No se puede activar mientras hay una búsqueda o una compra manual en marcha; detén antes el comercio.

1. **Umbral de inventario %**: lo lleno que debe estar el inventario antes de un depósito, de 10 a 80, predeterminado 50.
2. **Ranuras protegidas (nunca ocultas)**: haz clic izquierdo en las casillas cuyos objetos deben quedarse contigo. Cuantas más casillas protejas, más alto es el umbral mínimo posible. **Borrar todo** quita las marcas.
3. **Volcar a**: **Propio alijo** o **alijo del gremio**.
4. **Pestañas de alijo de destino**: escribe el nombre exacto de una pestaña y pulsa **Añadir**. Las pestañas se usan de arriba abajo; las flechas cambian el orden. Sin ninguna pestaña en la lista, se usa una pestaña normal con espacio libre. Una pestaña especial, por ejemplo la de moneda, solo se usa cuando la indicas.
5. **Cuando todas las pestañas de destino estén llenas**: **Utilice cualquier pestaña gratuita** (cualquier pestaña libre, predeterminado) o **Detener y notificar**. La segunda detiene el comercio hasta que hagas sitio y pulses **Reanudar**.

Si has cambiado el nombre de una pestaña de la lista, cambia su nombre también aquí.

¿Tienes más pestañas de las que caben en la fila de encima del alijo? Abre la lista del juego con todas las pestañas en el lado derecho de la ventana del alijo y déjala abierta: el programa encuentra ahí las pestañas por su nombre. Una pestaña cuyo botón o fila no está a la vista se salta. Muévela al principio. Esto vale también para la **Reposición de moneda**.

No hay ningún ajuste que ignore las afinidades del juego. Si los objetos acaban en una pestaña distinta de la que elegiste, quita la afinidad de esa pestaña en el juego.

Para el alijo del gremio, colócalo en tu escondite y comprueba que tu rango en el gremio permite poner objetos en la pestaña.

No hay ningún complemento ni botón que mueva objetos entre tu propio alijo y el alijo del gremio.

<a name="currency-restock"></a>

### Reposición de moneda

POE1Fixer puede rellenar la moneda con la que pagas. **Guardar automáticamente artículos comprados** debe estar activado, y el juego debe estar en inglés: el programa busca los nombres en inglés de la moneda.

1. En **Ranuras protegidas (nunca ocultas)**, haz clic izquierdo en una casilla para protegerla.
2. Haz clic derecho en la casilla protegida y elige una moneda en **Asignar moneda**. Asigna tantas casillas como montones necesites.
3. En **Reposición de moneda**, elige **tomar de**: **Propio alijo** o **alijo del gremio**.
4. Añade los nombres de las pestañas que contienen la moneda en **Pestañas de origen (en orden)**. La pestaña especial de moneda también sirve. Sin un nombre aquí no se rellena nada.

La reposición empieza cuando todas las casillas asignadas a una moneda están vacías, y pone un montón en cada casilla. Para desactivarla en una casilla, haz clic derecho en ella y elige **Borrar tarea**.

"Falló el reabastecimiento de divisas" significa que la moneda no se encontró o no se cogió. Comprueba los nombres de las pestañas, que las pestañas aún contienen esa moneda, que la lista de todas las pestañas está abierta en la ventana del alijo y el idioma del juego. Cuando el alijo ya no tiene, el programa vuelve a intentarlo al cabo de 5 minutos.

<a name="stash-advanced"></a>

### Tiempos avanzados

**Avanzado…** contiene cuatro valores. Cámbialos solo cuando se queden objetos atrás o el juego vaya lento.

| Valor | Rango | Predeterminado |
|---|---|---|
| **Retraso en la transferencia del artículo (ms)** | 30-1000 | 80 |
| **Retraso de verificación de apertura de alijo (ms)** | 50-2000 | 200 |
| **Reintentos de movimiento y clic** | 1-20 | 5 |
| **Clics de transferencia máximos por volcado** | 10-500 | 80 |

Si quedan objetos en el inventario, sube primero el **Retraso en la transferencia del artículo (ms)**.

<a name="limits-and-logs"></a>

## Límites de gasto y Registros de comercio

**Límites de gasto** deja de comprar cuando se ha gastado una cantidad. **Registros de comercio** muestra cada intento y su resultado.

<a name="spend-limits"></a>

### Límites de gasto

Necesita **Modo de compra** en **Memoria**.

1. Abre **Comercio → Límites de gasto** y pulsa **Agregar límite**.
2. Elige la **Moneda** y escribe la **Cantidad límite**.
3. En **Aplicar a enlaces**, marca las búsquedas para las que cuenta. Sin ninguna marcada significa todas.
4. Pulsa **Guardar**.

La casilla al principio de una fila activa o desactiva la regla. Los demás botones la editan, restablecen su progreso o la borran. **Restablecer todo** restablece todas las reglas.

Un objeto que haría que la suma superara el límite no se compra, y su búsqueda se pone en pausa. Así que una búsqueda puede detenerse antes de que la regla muestre **ALCANZADO**.

Para seguir: restablece la regla o sube su límite. Después detén la búsqueda pausada y pulsa reproducir.

Conviene saber:

- Cada regla cuenta una moneda. El caos y el divino no se suman.
- La cuenta no se guarda. Empieza de cero después de cada inicio de POE1Fixer.

Una regla de **oro** cuenta toda pérdida de oro en el juego. Los viajes a vendedores cuestan oro, así que esta regla protege tu reserva.

<a name="trade-logs"></a>

### Registros de comercio

El botón del portapapeles de encima de las búsquedas abre todos los registros. El botón del portapapeles de una búsqueda abre solo los suyos.

| Estado | Qué pasó |
|---|---|
| **Éxito** | El objeto se compró |
| **Muy solicitado** | Otro comprador llegó primero. Se muestra con la fuente **Integrado (tls-client)**. |
| **Teletransporte fall.** | El viaje fue rechazado. Con **Extensión del navegador** o **Agente TLS remoto** significa que otro comprador llegó primero. |
| **Compra fallida** | El personaje llegó, pero la compra no se hizo, a menudo porque el objeto ya no estaba |

Abre una entrada para ver el objeto, el precio y cuánto duró cada etapa. Puedes buscar, ordenar y filtrar por estado. La página de estadísticas tiene **Resumen**, **Sesión**, **Por día** y **Por URL**.

**Borrar** elimina definitivamente. Borrar las estadísticas borra también las entradas del registro a partir de las que se calculan.

<a name="afk-recovery"></a>

## Recuperación AFK

**Comercio → Configuración → Recuperación AFK** recupera al personaje para que el comercio pueda seguir. Solo funciona mientras hay una búsqueda o una compra manual en marcha, y necesita **Modo de compra** en **Memoria**.

| Ajuste | Qué hace | Predeterminado |
|---|---|---|
| **Iniciar sesión automáticamente** | Cuando el juego vuelve a la pantalla de inicio de sesión, pulsa otra vez Log In y Play | Activado |
| **Tiempos de espera de desconexión de carga bloqueada** | Una pantalla de carga que dura más que esto cuenta como colgada; el programa desconecta e inicia sesión otra vez. De 10 a 300 s. | 120 |
| **Reinicia el juego después de un bloqueo.** | Vuelve a iniciar el juego cuando se cierra o falla mientras se comercia. Funciona junto con **Iniciar sesión automáticamente**. | Activado |
| **Ruta del juego** | Dónde está el juego. Se rellena sola mientras el juego está en marcha. **Navegar...** la define a mano; vacía el campo para volver al modo automático. | Automático |

Desmarca **Iniciar sesión automáticamente** cuando quieras quedarte tú con el juego.

El juego tiene que recordar tus datos de inicio de sesión, porque POE1Fixer no escribe la contraseña de la cuenta. Solo encuentra los botones Log In y Play cuando el juego está en inglés o en ruso. En otro idioma del juego, desmarca **Iniciar sesión automáticamente**: el programa espera entonces hasta que hayas iniciado sesión, y el comercio sigue. Si el inicio de sesión falla una y otra vez, el comercio se detiene con "Error al volver a iniciar sesión"; inicia sesión tú en el juego y pulsa **Reanudar**.

<a name="notifications"></a>

## Notificaciones

Abre **Comercio → Notificación**. El lado derecho ajusta los mensajes en este ordenador.

- Activar o desactivar: **Habilitar notificaciones**.
- **Mostrar notificaciones en**: **Automático (juego o Windows)** las muestra en el juego mientras el juego está delante y, si no, como notificaciones de Windows. También puedes fijar una de las dos: **Superposición de juego** o **Notificación de Windows**.
- **Mostrar notificaciones en** (la posición): una esquina, o **Personalizado (arrastrado)**. Marca **Mostrar notificación de prueba** y arrastra la muestra al sitio que quieras.
- **reproducir un sonido** y **Sonido de notificación**: desmarca el primero para que no suene.
- **Qué mostrar**: **Icono de elemento**, **Precio**, **Nombre del vendedor**, **Modificaciones de artículos**.
- **tiempo de visualización**: de 3 a 30 segundos.

<a name="discord-telegram"></a>

### Discord y Telegram

Estos mensajes necesitan una licencia de pago.

Para vincular Discord:

1. Pulsa **Unirse a Discord** en el extremo derecho de la fila de pestañas. O abre **Comercio → Notificación → Notificaciones remotas (Discord y Telegram)** y pulsa **Vincular** junto a **Discord**.
2. Se abre el navegador. Confirma el acceso en Discord.
3. Vuelve al programa: la fila muestra ahora tu nombre de Discord.

Esto te da además el rol Legend en nuestro servidor de Discord. Con la versión gratuita, **Unirse a Discord** solo abre la invitación.

Si el navegador dice "This Link Was Already Used or Has Expired", la última página se cargó por segunda vez o pasaron más de diez minutos hasta que confirmaste. Si el programa muestra tu cuenta de Discord, todo está hecho. Si no, pulsa **Unirse a Discord** otra vez. Si dice "Too Many Attempts", espera antes 15 minutos.

Para vincular Telegram:

1. Pulsa **Vincular** junto a **Telegram** en el mismo sitio.
2. Se abre el bot de Telegram. Pulsa Start en él.

Después elige los mensajes:

| Evento | Cuándo |
|---|---|
| **Artículo comprado** | Se confirma una compra |
| **Se inició el almacenamiento automático (inventario lleno)** | Empieza un depósito. Desactivado de forma predeterminada. |
| **Compras detenidas** | Las compras se detuvieron solas |
| **Vuelve a iniciar sesión en el juego.** | La recuperación AFK volvió a iniciar sesión |
| **Límite de tarifa del sitio comercial** | La web de comercio ha pedido una pausa |
| **Resumen periódico** | Un resumen con el intervalo de **Resumen cada**, de 15 a 360 minutos |

**Probar** envía un mensaje de prueba; funciona cuando Discord o Telegram están vinculados. **Desvincular** desactiva el servicio para esta clave.

Con **Modo de compra** en **WGC** solo se envían los mensajes sobre límites de peticiones, cuenta equivocada y actualizaciones.

<a name="autopot"></a>

## AutoPot

AutoPot pulsa tus frascos según reglas, por ejemplo cuando la vida baja de un límite. Es gratis. Solo pulsa frascos: no habilidades como Steelskin, y POE1Fixer tampoco tiene un complemento ni otra función para habilidades. Está desactivado de forma predeterminada y necesita **Modo de compra** en **Memoria**.

1. Entra en el juego con tu personaje.
2. Abre **AutoPot → Frascos**. Elige tu **Build**, o deja **Detectar según mi personaje**.
3. Pulsa **Configurar automáticamente**. AutoPot lee tu cinturón y crea una regla para cada frasco.
4. Mira las fichas. Haz clic en un frasco para cambiar su regla.
5. Activa el interruptor de arriba. Entonces dice **AutoPot encendido**.

Para desactivarlo, usa el mismo interruptor. Puedes asignarle una tecla: **Configuración → Atajos de teclado → Alternar AutoPot**. La tecla funciona mientras el juego o el programa están delante.

Cada personaje tiene sus propias reglas. Después de cambiar de frascos, pulsa otra vez **Configurar automáticamente**; pregunta antes de sustituir reglas que cambiaste a mano.

AutoPot no pulsa nada en ciudades y escondites, mientras escribes, mientras la ventana del juego no está delante, ni justo después de que entres en una zona. La línea de arriba siempre dice a qué está esperando.

<a name="autopot-builds"></a>

### Perfiles de build

| **Build** | Para quién |
|---|---|
| **Detectar según mi personaje** | Elige vida, escudo de energía o ambos a partir de tus valores máximos |
| **Vida** | Vives de la vida. Frascos de vida al 60 %, frascos de maná al 40 %. |
| **Vida baja** | Mantienes la vida baja a propósito |
| **Vida y escudo de energía** | Dependes de ambos |
| **Escudo de energía (Inoculación al caos)** | Vives del escudo de energía |
| **Enlace sobrenatural** (Eldritch Battery) | Tus habilidades gastan escudo de energía |
| **Mente sobre materia** (Mind over Matter) | El daño golpea primero tu maná, así que los frascos de maná van antes, al 50 % |
| **Fuego justo** (Righteous Fire) | No se pulsa ningún frasco que apague tu fuego |

Una elección nueva funciona después de pulsar **Configurar automáticamente**.

<a name="autopot-rules"></a>

### Cambiar la regla de un frasco

Haz clic en la ficha del frasco.

- **Usar este frasco** activa o desactiva este frasco. La regla se conserva.
- **Tecla** viene de los ajustes del juego. Si el juego usa un botón del ratón o una combinación de teclas, AutoPot no puede pulsarlo: asigna una tecla simple en el juego y elige aquí la misma.
- **Pulsar cuando se cumpla alguna de estas**: basta una condición cierta. **Añadir condición** ofrece límites de vida, maná y escudo de energía, daño recibido, efectos negativos como **Congelado** o **Sangrado**, enemigos cercanos, movimiento, un temporizador, cargas y otros frascos.
- **Pero solo mientras se cumpla todo esto**: condiciones adicionales que deben cumplirse todas.
- **Avanzado**: **Usos que reservar para ti**, **Tiempo mínimo entre usos**, **Pulsar mientras otro está curando**.
- **Para todos los frascos: intervalo mínimo**: la pausa entre dos pulsaciones cualesquiera.

Algunos frascos únicos pueden matarte en el momento equivocado. AutoPot los marca como **Peligroso** y los deja apagados hasta que pulses **Permitir**. Las tinturas se muestran pero nunca se pulsan.

<a name="autopot-tiles"></a>

### Por qué no se pulsa un frasco

| La ficha dice | Qué hacer |
|---|---|
| **Sin regla** | Pulsa **Configurar automáticamente** o añade una condición |
| **Sin tecla** | Asigna una tecla al frasco en el juego, o elige una aquí |
| **Desactivado** | Marca **Usar este frasco** |
| **Requiere permiso** | El frasco es peligroso. Permítelo solo si sabes lo que hace. |
| **En pausa** | Lee la línea de arriba: ciudad, estás escribiendo, otra ventana, acabas de llegar |
| **Pocas cargas**, **Esperando**, **Activo**, **Curando** | Es normal. El frasco todavía no tiene cargas o ahora no hace falta. |
| **Sin respuesta** | El juego no reaccionó. Comprueba que la tecla es la misma en el juego. |
| **Sin efecto** | Se pulsó dos veces sin efecto visible. Está en pausa hasta la siguiente zona. |
| **Sin datos** | El programa no puede leer el frasco ahora. Entra en el juego y espera un momento. |

**AutoPot → Registro** muestra las últimas 32 pulsaciones y desconexiones con su motivo. **Copiar** las copia para el soporte.

<a name="auto-disconnect"></a>

### Autodesconexión

Cuando el personaje está a punto de morir, AutoPot puede cortar la conexión del juego. Apareces en la pantalla de inicio de sesión.

1. Abre **AutoPot → Autodesconexión**.
2. Activa **Desconectar automáticamente**. Está desactivado de forma predeterminada y solo funciona mientras AutoPot está activado.
3. Marca los límites que necesites: **Vida por debajo de**, **Vida por debajo, en puntos**, **Escudo de energía por debajo de**, **Vida y escudo juntos por debajo de**, **Perdido en un segundo**. **Vida por debajo de** está marcado al principio, al 25 %. Cada uno puede dispararse por sí solo.
4. **Pero solo si ningún frasco de vida puede ayudar** hace que espere mientras a algún frasco de vida le quede un uso.

Pon el límite por debajo del de tu frasco de emergencia, para que el frasco tenga primero su oportunidad.

Para desconectar a mano, asigna una tecla en **Configuración → Atajos de teclado → AutoPot: desconectar ahora**. Funciona incluso con AutoPot apagado, pero solo mientras el juego está delante y no estás escribiendo. **Prueba: desconectar ahora** te desconecta de verdad. Las dos se rechazan en ciudades y escondites.

**Lo que no puede hacer**

- Un solo golpe grande puede matarte igualmente: un golpe que el servidor ya ha contado no se puede deshacer.
- Con una mala conexión, el personaje puede quedarse en el juego unos segundos más.
- Pierdes la zona y necesitas un portal para volver.
- No funciona cuando el juego está conectado por IPv6. El programa lo dice.

Si había comercio en marcha, se queda detenido después de una desconexión de emergencia hasta que pulses **Reanudar**.

<a name="radar"></a>

## Radar

El radar dibuja sobre el mapa del juego el trazado de la zona, los monstruos, los cofres, los objetos de liga y las rutas. Forma parte de POE1Fixer y necesita una clave de pago, **Modo de compra** en **Memoria** y un personaje en el juego.

- Activar o desactivar: **Radar → General → Activar radar** (activado de forma predeterminada). Se puede asignar una tecla en **Configuración → Atajos de teclado → Alternar radar**.
- **Ocultar en la ciudad y el refugio** está activado de forma predeterminada: ahí no dibuja nada.

| Ajuste en **General** | Qué hace | Predeterminado |
|---|---|---|
| **Dibujar en el mapa grande** | Dibuja en el mapa completo | Activado |
| **Dibujar en el minimapa** | Dibuja en el minimapa de la esquina | Activado |
| **Mostrar terreno transitable** | El trazado de la zona; **Estilo** es **Contorno** o **Relleno** | Activado, **Contorno** |
| **Dibujar trayectos** | Rutas a pie hasta las cosas que tienen un trayecto activado; **Trayectos máximos** limita su número | Activado, 6 |
| **Mostrar puntos de interés** | Marca jefes, encuentros y salidas que coinciden con tus objetivos | Activado |
| **Ocultar monstruos no seleccionables**, **Ocultar monstruos sin vida**, **Ocultar monstruos de Legión inactivos** | Mantiene el mapa limpio | Activado |
| **Dibujar solo los monstruos cercanos a ti** | Oculta los monstruos que están más lejos que el radio que tiene al lado | Desactivado |

**Panel independiente** es una ventana de mapa aparte del radar. De forma predeterminada aparece **Cuando el mapa no está disponible**; elige **Siempre** o **Desactivado** para cambiarlo.

Si los iconos aparecen al lado de los del propio juego, abre **Avanzado: calibración del mapa** y cambia la escala o la posición. **Restablecer calibración** vuelve a los valores iniciales.

<a name="radar-icons"></a>

### Iconos

**Radar → Iconos** tiene una fila para cada tipo de objeto: monstruos por rareza, cofres, mecánicas de liga, PNJ, jugadores, objetos de misión, salidas y más.

- **Mostrar** activa o desactiva el tipo.
- **Icono**, **Tamaño** y **Color** cambian su aspecto.
- **Etiqueta** escribe el nombre al lado.
- **Trayecto** dibuja una ruta hasta los más cercanos.

**Usar los iconos del juego** (activado de forma predeterminada) dibuja las mecánicas de liga y los objetos de misión con las imágenes del juego. Desmárcalo para usar los iconos de la tabla. **Fijar todos los tamaños en** con **Aplicar a todos** cambia todos los tamaños a la vez.

<a name="radar-targets"></a>

### Objetivos

Un objetivo marca una cosa concreta: un monstruo, un objeto o una parte del mapa.

1. Abre **Radar → Objetivos** cerca de lo que quieres marcar.
2. Búscalo en la lista "Cerca" y pulsa +. También puedes pulsar el + de arriba y escribir tú el **Patrón de ruta**.
3. Ponle un nombre, un icono y un color. Marca **Dibujar un trayecto** para tener una ruta hasta él.
4. En **Se aplica en**, elige **Todas las zonas**, **Zona actual** u otra zona.

**Ignorar (ocultar en lugar de marcar)** oculta la cosa. Desmarca **Activado** para desactivar un objetivo sin borrarlo.

<a name="quest-guide"></a>

### Guía de misiones

La guía de misiones te lleva por la campaña con rutas en el mapa: rojas hacia la historia, amarillas hacia objetivos secundarios útiles (puntos de habilidad pasiva, pruebas del Laberinto), grises hacia los que puedes saltarte.

- Activar o desactivar: **Radar → Guía de misiones → Activar la guía de misiones** (activado de forma predeterminada). El radar debe estar activado.
- **Mostrar objetivos secundarios útiles** está activado, **Mostrar objetivos prescindibles** está desactivado de forma predeterminada.
- **Omitir lo que el registro de misiones marca como hecho** lee el registro de misiones del juego y deja fuera los objetivos terminados.
- **Adivinar salidas sin explorar** dibuja rutas discontinuas hacia salidas desconocidas hasta que se encuentra la correcta.
- **Enmarcar misiones en la lista del juego** enmarca con los mismos colores las misiones de la derecha de la pantalla. **Mostrar el orden** las numera.
- **Máximo de rutas de la guía** es 3 de forma predeterminada.

El progreso se guarda para cada personaje. Si la guía muestra un paso equivocado, usa **Paso anterior** y **Paso siguiente**. Para retroceder más allá de un objetivo que ya has terminado, desmarca antes **Omitir lo que el registro de misiones marca como hecho**. **Restablecer el progreso de este personaje** empieza de nuevo. **Olvidar salidas aprendidas** borra las salidas que recordaba.

<a name="radar-status"></a>

### El radar no muestra nada

Abre **Radar → Estado** y lee las líneas **Radar**, **Terreno** y **Mapa del juego**.

| Lo que dice | Qué hacer |
|---|---|
| "no lee (apagado)" | Marca **Activar radar** |
| "no lee (fuera del juego)" | Entra en el juego con un personaje |
| "no lee (el modo de compra WGC no lee la memoria del juego)" | Pon **Modo de compra** en **Memoria** |
| "en pausa mientras se realiza una operación" | Espera a que termine la compra o el depósito |
| "no disponible para esta versión del juego" | Espera una actualización de POE1Fixer. Hasta entonces, el radar usa su propio panel. |
| "datos de zona no reconocidos (¿juego parcheado?)" | Espera una actualización de POE1Fixer |
| Todo se lee, pero no ves nada | Puede que estés en una ciudad o escondite con **Ocultar en la ciudad y el refugio** activado, o que las dos opciones de mapa estén desactivadas |

<a name="smoother"></a>

## Suavizador

El Suavizador cambia archivos del juego en tu disco: menos efectos, más FPS, otros colores. Cambiar los archivos del juego es tu propia decisión y tu propio riesgo. No prometemos que ningún parche sea seguro para tu cuenta.

Para aplicar parches:

1. Después de una actualización del juego, inicia el juego una vez para que la actualización termine. Después cierra Path of Exile.
2. Abre **Suavizador**. En **Archivos de juego**, pulsa **Carpeta...** y elige la carpeta del juego, o **Archivo...** y elige `Content.ggpk` (juego independiente) o `_.index.bin` en la carpeta `Bundles2` (Steam). El juego independiente no tiene `_.index.bin`.
3. Marca los parches. El engranaje junto a un parche abre sus opciones.
4. Pulsa **Aplicar Parches Seleccionados** y espera a que diga **Listo**. Primero se hace una copia de seguridad cuando los archivos están sin parchear.
5. Inicia el juego.

Para volver atrás:

1. Cierra el juego.
2. Pulsa **Revertir Cambios**. Devuelve los archivos originales desde la copia de seguridad.

Aplicar añade parches y nunca quita ninguno. Para quitar un solo parche, pulsa antes **Revertir Cambios**, después marca los parches que quieres conservar y pulsa **Aplicar Parches Seleccionados**.

Una actualización del juego puede quitar los parches. Entonces aplícalos otra vez. El programa rechaza una copia de seguridad que no corresponde a la nueva versión del juego.

**Eliminar copia de seguridad** quita el original guardado. Sin él, **Revertir Cambios** no puede deshacer los parches, así que no lo pulses mientras haya parches aplicados.

<a name="smoother-patches"></a>

### Qué hace cada parche

| Parche | Efecto |
|---|---|
| **Coloreado de Mods** | Colorea como elijas los nombres y modificadores en el juego |
| **Desbloqueo de Zoom** | Permite que la cámara se aleje más; el control deslizante de al lado define cuánto |
| **Revelar Mapa** | Quita la niebla de guerra del minimapa; su engranaje define los colores |
| **Eliminación de Efectos (Epk)** | Quita archivos de efectos para tener menos desorden y más FPS |
| **Eliminar Niebla** | Quita la niebla |
| **Eliminar Partículas de Entorno** | Quita polvo, ceniza y otras partículas flotantes |
| **Eliminar Sombras** | Desactiva las sombras |
| **Eliminar Iluminación** | Deja la luz plana y uniforme |
| **Quitar cadáveres** | Los cuerpos muertos no se dibujan |
| **Eliminar Niebla de Delirium** | Quita la niebla de Delirium |
| **Eliminar todas las partículas** | Quita casi todas las partículas |
| **Filtrar Efectos de Habilidad** | Quita los efectos de las habilidades que elijas |
| **Desactivar Mundo 3D (Pantalla Negra)** | Dibuja solo la interfaz, para tener los FPS más altos |
| **Mostrar barra de HP** | Los monstruos muestran siempre su barra de vida |

**Coloreado de Mods** y **Filtrar Efectos de Habilidad** necesitan una vez las listas del juego: pulsa **Cargar datos del juego** con el juego cerrado. Todos los parches están desactivados hasta que los marques.

¿**Desactivar Mundo 3D (Pantalla Negra)** oculta más de lo que quieres? Su engranaje enumera los tipos de archivo que vacía, y al principio están todos marcados. Desmarca `.dds` para conservar las imágenes de la interfaz, `.wav` y `.ogg` para conservar el sonido. Después pulsa **Revertir Cambios** y aplica otra vez.

<a name="smoother-problems"></a>

### Problemas del Suavizador

| Lo que ves | Qué hacer |
|---|---|
| "El juego se está ejecutando." | Cierra el juego por completo y vuelve a intentarlo |
| "Content.ggpk / Bundles2\_.index.bin no se encuentra en esa carpeta" | Elige la carpeta donde está instalado el juego |
| "¿Juego equivocado?" | Has elegido Path of Exile 2. Elige la carpeta de Path of Exile 1. |
| El juego vuelve a descargar sus archivos después de cada parcheo | Cierra el juego, repara los archivos del juego (abajo), inicia el juego una vez, ciérralo y aplica otra vez. Si sigue pasando, instala el juego de nuevo. |
| El filtro de objetos no carga después de **Coloreado de Mods** | El filtro busca nombres de objetos que has cambiado. Quita de **Coloreado de Mods** los objetos coloreados y conserva los colores de los modificadores. Pulsa **Revertir Cambios** y aplica otra vez. |
| No ha cambiado nada en el juego | Comprueba que la carpeta elegida es la del juego que inicias y que los parches estaban marcados. Una actualización del juego los quita: aplícalos otra vez. |
| "No se creó ninguna copia de seguridad" | Los archivos ya están parcheados. Repara los archivos del juego (abajo) y después pulsa **Crear copia de seguridad**. |
| **Revertir Cambios** se niega, o el juego no arranca | Repara los archivos del juego |

Para reparar los archivos del juego:

- Steam: haz clic derecho en el juego, Propiedades, Archivos instalados, Verificar integridad de los archivos del juego.
- Epic: usa Verificar en el lanzador.
- Juego independiente: ejecuta `PackCheck.exe` desde la carpeta del juego y después inicia el juego para que repare lo que se haya encontrado.

<a name="limited-user"></a>

## Usuario limitado

Esta pestaña inicia Path of Exile con una cuenta de Windows aparte que no tiene acceso a la carpeta de POE1Fixer, así que el juego no puede analizar tus otros programas. La propia página tiene el título **Usuario Limitado**. Lo recomendamos si usas el programa sin comerciar. Es una precaución más, no una promesa, y no ayuda contra un baneo por comercio automático.

1. Pon POE1Fixer en una carpeta propia. No debe ser la raíz de un disco, una carpeta de Windows, el Escritorio, Descargas ni Documentos, y el juego no debe estar dentro de ella.
2. Abre **Usuario limitado**, pulsa **Crear Nuevo** y escribe un **Usuario** y una **Contraseña** dos veces.
3. Elige la cuenta en **Seleccionar Usuario**.
4. Pulsa **Examinar** y elige el archivo del juego. Para Steam, elige `steam.exe` y antes cierra Steam del todo (icono de la bandeja, Salir).
5. Pulsa **Iniciar Juego**.

**Seleccionar Usuario** solo enumera las cuentas creadas aquí. Tu propia cuenta de Windows no está, así que al principio la lista está vacía.

La línea **Proceso de juego detectado:** dice si el juego en marcha usa la cuenta limitada. La línea **Último inicio:** explica un inicio fallido.

Para dejar de usarlo, inicia el juego de la forma habitual. **Eliminar** quita la cuenta que hayas elegido; su carpeta de perfil se queda en el disco. **Gestionar Todos** enumera las cuentas de Windows. No borres cuentas que no hayas creado tú.

Si **Iniciar Juego** dice que la carpeta no es adecuada, mueve POE1Fixer o el juego como pide el mensaje.

<a name="plugins"></a>

## Complementos

Los complementos añaden funciones a POE1Fixer. Los plugins de POE2Fixer no funcionan aquí.

1. Abre **Complementos → Catálogo** y pulsa **Instalar** en el complemento que quieras. Arranca enseguida.
2. Abre **Complementos → Instalados**, elígelo y configúralo en **Ajustes del complemento**.

| Control | Qué hace |
|---|---|
| **Ejecutar complementos** | Activa o desactiva todos los complementos |
| **Activar** | Activa o desactiva un complemento |
| **Permitir entrada** | Permite que el complemento pulse teclas y haga clic en el juego. Desactivado hasta que lo marques. |
| **Reiniciar** | Vuelve a iniciar el complemento, también después de errores repetidos |
| "Actualizar a …", **Reparar** | Instala una versión nueva o una copia limpia; tus ajustes se conservan |
| **Quitar** | Borra el complemento; sus ajustes se conservan |
| **Volver a buscar**, **Abrir carpeta de complementos** | Para complementos que pongas tú en la carpeta |

Un complemento es un programa de otro autor. Instala solo complementos de autores en los que confíes.

Si un complemento no funciona, abre su **Registro reciente**. "Detenido tras errores" significa que falló varias veces: pulsa **Reiniciar** y después busca una actualización.

Para escribir tu propio complemento, empieza por el complemento "SDK Example" del catálogo.

<a name="passive-tree-planner"></a>

### Passive Tree Planner

Este complemento muestra una build de Path of Building sobre el árbol pasivo del propio juego.

1. Instala "Passive Tree Planner" desde **Complementos → Catálogo**.
2. Abre sus **Ajustes del complemento** y la página "Builds". Pega un código de exportación de Path of Building, un enlace de pobb.in, pastebin.com o poe.ninja, o un enlace de árbol pasivo de pathofexile.com. Pulsa "Import".
3. Abre el árbol pasivo en el juego.

Lo que ves: los anillos verdes son puntos que coger, los números dan el orden, los anillos rojos son puntos que hay que devolver, los anillos naranjas son maestrías con un efecto distinto al de la build.

- Una build con varios árboles sigue tu nivel mientras "Automatic" y "Follow my level" están activados. Haz clic en un árbol de la tabla para elegirlo tú.
- No se dibuja nada mientras el árbol pasivo está cerrado.
- No se muestran los puntos de joyas de conglomerado. Los puntos que planeaste pero no has aplicado no cuentan.
- "The tree data does not match the game" después de un parche: pulsa "Update tree data" en la página "Status".

Para desactivarlo, desmarca **Activar**.

<a name="configuration"></a>

## Configuración

Abre **Configuración → General**.

- **Idioma**: inglés, alemán, español, francés, japonés, coreano, portugués (Brasil), ruso o tailandés. Funciona enseguida.
- **Tema**: los colores del programa.
- **Escala de interfaz**: de 80 a 200 %. **Reiniciar** vuelve al 100 %.

<a name="hotkeys"></a>

### Atajos de teclado

Abre **Configuración → Atajos de teclado**.

| Acción | Predeterminado |
|---|---|
| **Detener todas las operaciones** | F12 |
| **Mostrar/ocultar ventana del programa** | Insert |
| **Alternar radar** | sin asignar |
| **Alternar AutoPot** | sin asignar |
| **AutoPot: desconectar ahora** | sin asignar |

Haz clic en la tecla y pulsa una nueva; mantén Ctrl, Shift o Alt para una combinación. Esc cancela. La cruz junto a la tecla la borra. Solo funcionan las teclas del teclado. Una tecla hace una sola cosa: si le das a otra acción una tecla ya usada, la primera acción la pierde.

Las teclas funcionan en todo Windows, no solo en el juego. F12 en tu navegador también detiene el comercio.

Si has borrado la tecla de la ventana del programa, haz clic en el icono de POE1Fixer junto al reloj de Windows: vuelve a mostrar la ventana.

<a name="settings-files"></a>

### Ajustes, otro PC, restablecer

Todos los ajustes y las búsquedas están en la carpeta `Configs` junto al programa. Una actualización la conserva.

- **Otro PC o una carpeta nueva.** Cierra el programa y copia la carpeta `Configs` en la carpeta nueva del programa. En otro PC, introduce otra vez la clave de licencia y las cookies: se guardan solo para un PC. Una clave no está atada a un PC, pero funciona en un PC a la vez.
- **Empezar de cero.** Cierra el programa y cambia el nombre de la carpeta `Configs`. El siguiente inicio usa los ajustes predeterminados.

No envíes nunca esta carpeta a nadie. Contiene tu clave guardada y tus cookies.

<a name="updates"></a>

### Actualizaciones

- **Configuración → General → Actualizaciones → Buscar actualizaciones** busca una versión nueva. Cuando la hay, la versión del extremo derecho de la fila de pestañas se convierte además en un botón.
- Pulsa **Actualizar**, espera a la descarga y después **Instalar y reiniciar**. El programa se reinicia; vuelve a iniciar tus búsquedas.
- **Buscar actualizaciones al iniciar** está activado de forma predeterminada. Desmárcalo para desactivar la comprobación.
- "Actualización requerida" significa que el programa no puede iniciar sesión sin la versión nueva.

Después de una actualización, recarga también la extensión del navegador; mira [Actualizar la extensión](POE1-Trade-Bridge-ES#update).

<a name="help"></a>

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| El programa no arranca o se cierra enseguida | Mira [El programa no arranca](#does-not-start) |
| La ventana del programa ha desaparecido | Pulsa Insert, o la tecla que elegiste para **Mostrar/ocultar ventana del programa**. O haz clic en el icono de POE1Fixer junto al reloj de Windows. |
| El icono del enchufe está rojo | Inicia el juego. Si está en marcha, haz clic en el icono, pulsa **Actualizar** y elige el proceso. |
| El icono del enchufe se queda amarillo | Pon el ratón encima y lee el motivo; mira [Conexión con el juego](#game-connection) |
| Una pestaña está bloqueada o en gris | Mira [La ventana principal](#main-window) |
| No se compra nada | Mira [No se compra nada](#nothing-is-bought) |
| La línea roja "Trade detenido" | Mira [El comercio se detuvo solo](#trade-stopped) |
| AutoPot no pulsa | Mira [Por qué no se pulsa un frasco](#autopot-tiles) |
| El radar está vacío | Mira [El radar no muestra nada](#radar-status) |
| Funcionaba hasta un parche del juego | Espera una actualización de POE1Fixer. Mientras tanto, el comercio puede funcionar con **Modo de compra** en **WGC**. |

<a name="does-not-start"></a>

### El programa no arranca

1. Descomprime el archivo entero en una carpeta nueva. El programa no funciona desde dentro del archivo comprimido.
2. Mira en el antivirus, también en Windows Defender. Si ha quitado un archivo, añade la carpeta del programa a sus exclusiones y descomprime el archivo otra vez. Defender puede volver a activarse solo.
3. Reinicia el PC e inicia `POE1Fixer.exe`. Concede los permisos de administrador.
4. "no pudo iniciar los gráficos" significa: actualiza el controlador de la tarjeta gráfica.

Si sigue cerrándose, di al soporte tu versión de Windows, el antivirus y el texto exacto del mensaje.

<a name="sign-in-problems"></a>

### Problemas al iniciar sesión

| Título del mensaje | Qué hacer |
|---|---|
| "No se ha introducido ninguna clave de licencia" | Pega la clave y pulsa **Pagado**. Sin clave, pulsa **Gratis**. |
| "Esta clave de licencia no se reconoce" | Copia otra vez la clave de tu compra, sin espacios |
| "Su licencia ha caducado" | Renuévala, o pulsa **Gratis** |
| "Esta clave de licencia está congelada", "Esta clave de licencia está bloqueada", "Clave desactivada", "Esta PC está bloqueada" | Contacta con el soporte |
| "El reloj de tu PC está mal" | En Windows, abre Fecha y hora y activa "Ajustar la hora automáticamente" |
| "Sin conexión con el servidor" | Tu licencia está bien. Comprueba internet, la VPN, el proxy y el cortafuegos. |
| "El servidor no respondió", "El servidor no pudo iniciar sesión", "El servicio está temporalmente caído" | Tu clave no tiene ningún problema. Vuelve a intentarlo en unos minutos. |
| "No se pudo configurar una conexión segura", "La conexión no es confiable." | Desactiva el análisis HTTPS del antivirus, un proxy o una VPN para POE1Fixer |
| "La versión gratuita está desactivada" | Inicia sesión con una clave, o prueba más tarde |
| "Se requiere una actualización" | Instala la actualización ofrecida |
| "No se pudo verificar la actualización ofrecida." | Descarga POE1Fixer otra vez desde [poefixer.trade](https://poefixer.trade/download/latest?product=poe1) |
| "El servidor y POE1Fixer no pudieron ponerse de acuerdo" | Vuelve a intentarlo en poco tiempo. Si sigue, descarga la última versión. |
| "This key is now in use on another computer" | Una clave ejecuta un programa a la vez, POE1Fixer y POE2Fixer en conjunto. El inicio más reciente cierra el anterior. Cierra el otro programa o el otro PC y vuelve a iniciar. |
| "No se pudo leer el ID de hardware de esta PC" | Cierra el programa, haz clic derecho en él y elige "Ejecutar como administrador" |
| "No se pudo iniciar el inicio de sesión", "El inicio de sesión fue rechazado" | Vuelve a intentarlo y reinicia el programa. Si sigue, envía al soporte el código del mensaje. |

**Inténtalo de nuevo** repite el inicio de sesión.

<a name="game-connection"></a>

### Conexión con el juego

| El motivo en el icono del enchufe | Qué hacer |
|---|---|
| "esta versión del juego aún no es compatible" | El juego ha recibido un parche. Espera una actualización de POE1Fixer. |
| "Windows denegó el acceso al proceso" | Inicia POE1Fixer como administrador |
| "sus módulos aún no se pueden leer" | Es normal durante unos segundos mientras el juego arranca |
| "el proceso seleccionado no es el juego" | Haz clic en el icono y elige **Automático (recomendado)** |
| "el proceso ha finalizado" | Inicia el juego otra vez |

El icono del enchufe está verde, pero no se ve nada en el juego: pon el juego en "Windowed Fullscreen" (pantalla completa en ventana) en sus propias opciones gráficas. En pantalla completa exclusiva no se puede dibujar nada encima.

<a name="nothing-is-bought"></a>

### No se compra nada

Comprueba en este orden:

1. El icono del enchufe está verde y el personaje está dentro del juego.
2. La búsqueda muestra **Monitoreando**. Si muestra un tiempo de espera, espera. Si está en **Detenido**, pulsa reproducir.
3. No hay ninguna línea roja "Trade detenido". Si la hay, arregla el motivo y pulsa **Reanudar**. **Pausado** necesita detener e iniciar de nuevo; mira [La lista de búsquedas](#search-list).
4. Abre la búsqueda en el navegador. ¿Aparecen de verdad publicaciones nuevas? Un objeto raro puede tardar horas en aparecer.
5. El engranaje de la búsqueda: los **Filtros de Ganancia** permiten la moneda y el precio.
6. **Comercio → Límites de gasto**: ninguna regla muestra **ALCANZADO**.
7. La moneda está en el inventario del personaje, no solo en el alijo. El personaje tiene oro para los viajes y espacio libre, y juega en la liga de la búsqueda.
8. El navegador, o las cookies, usan la misma cuenta que el juego.
9. Abre los **Registros de comercio**. **Muy solicitado**, **Teletransporte fall.** y **Compra fallida** significan casi siempre que otros compradores fueron más rápidos; eso es normal con objetos baratos y populares. Si no hay ninguna entrada, la búsqueda no encontró nada o no está conectada.

<a name="trade-stopped"></a>

### El comercio se detuvo solo

Una línea roja "Trade detenido" nombra el motivo. Arréglalo y pulsa **Reanudar**, a su lado.

| Motivo | Qué hacer |
|---|---|
| "restricción de la cuenta (nivel de personaje inferior a 25)" | Comercia con un personaje de nivel 25 o superior |
| "Reserva llena" (alijo lleno) | Libera espacio, añade pestañas o elige **Utilice cualquier pestaña gratuita** |
| "El volcado al alijo sigue fallando" | Comprueba que el alijo está en el escondite y que los nombres de las pestañas de **Pestañas de alijo de destino** siguen existiendo |
| "Error al volver a iniciar sesión" | Inicia sesión tú en el juego |
| "Desconexión de emergencia" | AutoPot desconectó al personaje. Entra otra vez en el juego. |
| "parada de seguridad" | Lee las últimas líneas de **Registros del Sistema** para ver el motivo |

Una ventana "cuenta equivocada" significa que el navegador o las cookies pertenecen a una cuenta distinta de la del juego. Inicia sesión en la web de comercio con la misma cuenta y vuelve a iniciar las búsquedas.

<a name="trade-errors"></a>

### Errores de la web de comercio

| Mensaje | Qué hacer |
|---|---|
| "Se requiere cookie de sesión", "Falta POESESSID" | Pulsa **Abrir Ajustes** e introduce el POESESSID. Mira [Cookies de comercio](POE1-Trade-Cookies-ES). |
| "Tu sesión en el sitio de comercio no es válida o ha caducado" | Vuelve a iniciar sesión en la web de comercio y copia un POESESSID nuevo |
| "Esperar: …s" en **Estado** (límite de peticiones) | La web de comercio pide una pausa. Espera a que se acabe el tiempo; las búsquedas siguen solas. Ejecuta menos búsquedas a la vez: la web permite unas 20 búsquedas en vivo por cuenta, y las búsquedas abiertas en tu navegador también cuentan. |
| "Connection failed after 5 attempts" | Probablemente la sesión ha terminado. Vuelve a iniciar sesión en la web de comercio, copia un POESESSID nuevo y pulsa reproducir. |
| "No se pudo agregar", "No se guardó" | Pega la dirección de una búsqueda de la web de comercio de Path of Exile 1. Ejecuta antes la búsqueda allí: entonces la dirección contiene `/trade/search/`, la liga y un código largo. Un enlace de Path of Exile 2 no sirve. |
| "Este enlace está incompleto o dañado" | Copia otra vez la dirección completa desde el navegador y pégala con el botón del lápiz |
| "Demasiado largo" | Quita algunos filtros en la web de comercio y copia la dirección otra vez |
| HTTP 403 | Supera la comprobación del navegador de la web y después introduce cookies nuevas |
| HTTP 404 | La búsqueda o la liga ya no existen. Haz una búsqueda nueva. |
| "The trade site … could not be reached" | Comprueba la web en el navegador y después el cortafuegos, el antivirus y la VPN |
| "La extensión del navegador no está conectada", "Extensión Trade Bridge obsoleta" | Mira la [ayuda de Trade Bridge](POE1-Trade-Bridge-ES#help) |
| "Falta la biblioteca del cliente TLS" | Puede que el antivirus haya quitado un archivo. Descomprime POE1Fixer otra vez. |

<a name="update-errors"></a>

### Errores de actualización

| Mensaje | Qué hacer |
|---|---|
| "No se pudo acceder al servidor de actualización" | Comprueba la conexión y vuelve a intentarlo |
| "La descarga está corrupta" | Vuelve a intentarlo |
| "No hay suficiente espacio libre en disco" | Libera espacio en el disco |
| "La actualización falló y se restauró la versión anterior" | Puedes continuar. Prueba más tarde, o descarga el programa desde [poefixer.trade](https://poefixer.trade/download/latest?product=poe1). |
| "POE1Fixer.exe no se pudo restaurar" | Cambia el nombre de `POE1Fixer.exe.bak` a `POE1Fixer.exe` |

<a name="ask-for-help"></a>

### Pedir ayuda

El soporte responde en [Discord](https://discord.gg/ysg64jfG62). Escribe:

- que usas POE1Fixer, y la versión del extremo derecho de la fila de pestañas;
- qué hiciste, qué esperabas y qué pasó;
- el texto exacto del mensaje y la hora del problema.

Para una compra, abre la entrada en **Registros de comercio** y envía su resultado y sus etapas. Para todo lo demás, abre **Registros del Sistema**, pulsa **Exportar** poco después del problema y envía el archivo cuando el soporte lo pida. **Tamaño del búfer** dice cuántas líneas se conservan.

Nunca envíes tu clave de licencia, contraseñas, códigos de inicio de sesión, el POESESSID ni otras cookies. Ocúltalos en las capturas.

<a name="tradenode"></a>

## TradeNode para POE1

TradeNode es un servicio aparte con su propia suscripción. Ejecuta tu cuenta de Path of Exile 1 por ti: no hace falta ningún programa, ningún juego ni ningún ordenador encendido. Se configura en un panel web.

Una clave de POE1Fixer no incluye TradeNode, y TradeNode no incluye POE1Fixer. Mira la [guía de TradeNode](TradeNode-ES).

[Volver al índice](#contents) · [Todos los idiomas](Home) · [Trade Bridge para POE1Fixer](POE1-Trade-Bridge-ES) · [Cookies de comercio para POE1Fixer](POE1-Trade-Cookies-ES)
