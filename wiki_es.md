# Guía de uso de POEFixer

[Todos los idiomas](Home) · [Trade Bridge](Trade-Bridge-ES) · [Cookies de comercio](Trade-Cookies-ES)

Elige lo que quieres hacer. No necesitas leer toda la guía.

<a name="contents"></a>

| Quiero… | Abrir |
|---|---|
| Configurar POEFixer | [Inicio rápido](#quick-start) |
| Buscar y comprar objetos | [Comercio](#trade) |
| Comerciar con el juego cerrado | [Packages](#packages) |
| Comerciar en PoE 2 o PoE 1 con el ordenador apagado | [TradeNode](#tradenode) |
| Comerciar monedas automáticamente | [Intercambio de objetos](#currency-exchange) |
| Ver mapas, rutas y recompensas | [Mapas y superposiciones](#maps) |
| Configurar frascos o fabricación | [Automatización](#automation) |
| Añadir plugins para botín, precios y más | [Plugins](#plugins) |
| Cambiar precios, idioma o avisos | [Ajustes](#settings) |
| Resolver un problema | [Solución de problemas](#help) |

Esta guía es para Path of Exile 2; el servicio alojado [TradeNode](#tradenode) también gestiona cuentas de Path of Exile 1. Algunas funciones necesitan una licencia determinada. Los nombres en **negrita** indican botones o secciones que debes buscar en la aplicación.

<a name="quick-start"></a>

## Inicio rápido

1. Abre POEFixer e instala la actualización que se ofrezca. Mientras haya una disponible, la versión en el extremo derecho de la fila de pestañas es un botón de actualización.
2. Después de iniciar sesión, POEFixer descarga los datos del juego que necesita. El primer inicio los descarga una sola vez; una franja sobre las pestañas muestra el progreso ([Datos del juego](#game-data)).
3. Abre **Configuración → Configuración** para elegir el idioma del programa y ajustar el tamaño de la interfaz. POEFixer detecta por sí solo el idioma del juego ([Idioma del programa y del juego](#languages)).
4. Para mapas, barras de vida y otras funciones que se muestran en el juego, inicia PoE 2 y entra con tu personaje.
5. Pulsa **Insert** para mostrar u ocultar el menú de POEFixer, salvo que hayas cambiado esa tecla.
6. Activa la función que necesites. Empieza con sus ajustes predeterminados y cambia solo lo que quieras modificar.

Para comerciar, elige la configuración que prefieras:

| Configuración | ¿Qué debe seguir abierto? | Guía |
|---|---|---|
| Comercio a través de la ventana del juego | POEFixer y el juego | [Comercio](#trade) |
| Packages | POEFixer; también el navegador si usas Trade Bridge | [Packages](#packages) |
| TradeNode alojado (PoE 2 y PoE 1) | Nada: el servicio sigue comprando aunque cierres el panel y apagues el ordenador | [TradeNode](#tradenode) |

Antes de iniciar compras automáticas, abre **Atajos** y asigna una tecla para detener el comercio. Esa tecla no está asignada de forma predeterminada.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Comercio

Hay dos ajustes de comercio en **Comercio → Configuración**:

- **Método de Escaneo** decide cómo se realizan las compras. Elige **Memoria (Modo Usuario)** para comerciar con PoE 2 abierto, o **Paquetes (Snipe por paquetes)** con el juego cerrado.
- **Fuente de datos de comercio** conecta con la web de comercio. **Extensión del navegador** utiliza [Trade Bridge](Trade-Bridge-ES). **Integrado (tls-client)** utiliza [cookies de comercio](Trade-Cookies-ES).

La opción **Agente TLS remoto** conecta con la web mediante un agente configurado por separado. No es el servicio TradeNode alojado.

### Iniciar tu primera búsqueda

1. Configura [Trade Bridge](Trade-Bridge-ES) o las [cookies de comercio](Trade-Cookies-ES).
2. Abre la [web oficial de comercio de PoE 2](https://pathofexile2.com/trade) en el navegador. Inicia sesión con la cuenta que vas a usar para comerciar.
3. Selecciona la liga correcta. Define los filtros del objeto y un precio que estés dispuesto a pagar, y realiza la búsqueda.
4. Copia la dirección completa de la búsqueda desde el navegador.
5. En POEFixer, abre **Comercio → Enlaces** y pulsa **+** encima de las búsquedas. Pega la dirección, pon un nombre claro y pulsa **Rastrear URL**.
6. Comprueba que tu personaje tenga monedas, suficiente oro y espacio para las compras.
7. Inicia la búsqueda con su botón de reproducción. Revisa su estado y **Registros de comercio**.

Empieza con una búsqueda específica. Añade más después de comprobar la primera.

![Comercio → Enlaces con un grupo de búsquedas y las búsquedas que contiene](https://i.imgur.com/Rpub8NK.png)

### Live Search o Manual Buy

- **Live Search** vigila los anuncios nuevos que coinciden con tu búsqueda.
- **Compra manual** compra entre los resultados que ya están disponibles. Usa el carrito junto a una búsqueda y elige una cantidad de objetos o **Comprar TODO lo Listado**.

Ambas opciones pueden comprar automáticamente una vez iniciadas. **Comprar TODO lo Listado** puede comprar muchos objetos, así que revisa primero la búsqueda y las monedas disponibles.

Detén una búsqueda con su botón de parada. Cada grupo tiene sus botones de inicio y parada; consulta [Grupos, orden, exportación e importación](#trade-groups). Detén las búsquedas en directo antes de usar Manual Buy y deja que termine antes de volver a iniciarlas.

Abre los ajustes de una búsqueda para cambiar sus [filtros de monedas](#currency-filters) y opciones de compra. Sus registros muestran sus resultados; el botón del portapapeles encima de las búsquedas abre el historial conjunto.

![Registros de comercio con cada intento de compra y su resultado](https://i.imgur.com/pF9GILJ.png)

<a name="currency-filters"></a>

### Filtros de monedas

El botón del engranaje de una búsqueda abre **Configuración de Búsqueda**. Sus **Filtros de Ganancia** tienen una fila por moneda:

1. Haz clic en **Añadir moneda** y elige la moneda en la lista de la fila. La lista muestra todas las monedas en las que el juego pone precios, con su icono. No se ofrece una moneda que ya usa otra fila.
2. Fija **Mín** y **Máx**: el precio más bajo y más alto que pagas en esa moneda. 0 significa sin límite.
3. Marca **Aplicar** para usar la fila. El botón × quita la fila.

Mientras haya alguna fila marcada, la búsqueda solo compra objetos con precio en una moneda marcada dentro del rango de esa fila. Sin filas marcadas, compra a cualquier precio. Una búsqueda puede tener hasta 8 filas de monedas.

![Ventana Configuración de Búsqueda con los Filtros de Ganancia](https://i.imgur.com/FVWuORs.png)

<a name="trade-groups"></a>

### Grupos, orden, exportación e importación

- Crea un grupo con el botón de carpeta con más encima de las búsquedas. Un grupo nuevo se añade al final y conserva su lugar; un grupo sin búsquedas se mantiene hasta que lo elimines.
- Arrastra una búsqueda por el asa de puntos que hay antes de su nombre: suéltala sobre otra búsqueda para colocarla en ese lugar, o sobre el encabezado de un grupo para moverla a ese grupo, aunque esté plegado o vacío. Para sacar una búsqueda de su grupo, suéltala sobre el encabezado **Desagrupados** del final; si no hay ninguna búsqueda sin grupo, mientras arrastras aparece ahí una franja para ello. Arrastra un grupo por el asa que hay antes de su encabezado para cambiar el orden de los grupos. El orden se guarda.
- El botón de controles deslizantes de un grupo (**Configuración del grupo**) le cambia el nombre, lo copia al portapapeles con **Exportar grupo** o lo elimina con **Eliminar el grupo y sus búsquedas**: pulsa ese botón dos veces; tras la primera pulsación indica cuántas búsquedas se eliminarán. Las búsquedas del grupo que estén en marcha se detienen primero. Se rechaza un nombre que ya tenga otro grupo. Con **Integrado (tls-client)** y **Agente TLS remoto**, **Configuración del grupo** también contiene la **POESESSID** propia del grupo; consulta [POESESSID de un grupo](Trade-Cookies-ES#group-poesessid). Con varios agentes TLS remotos, **Configuración del grupo** también elige el **Agente** del grupo; consulta [Varios agentes](Trade-Bridge-ES#several-agents). Con **Integrado (tls-client)**, **Conectar a través de** en **Configuración del grupo** elige una dirección de este PC para las búsquedas en vivo y la carga de anuncios del grupo (útil con varias conexiones de red o una segunda IP); las compras siempre usan la conexión habitual. Si esa dirección desaparece, las búsquedas del grupo se detienen y muestran **Dirección ausente** en lugar de usar otra dirección.
- El botón de exportar encima de las búsquedas (**Exportar todos los grupos y búsquedas**) copia todos los grupos y búsquedas al portapapeles. El botón de importar (**Importar búsquedas**) abre una ventana: pega ahí ese texto (Ctrl+V o **Pegar desde el portapapeles**), revisa la vista previa de grupos, búsquedas que se añadirán y entradas omitidas, y pulsa **Importar**.
- Importar añade a lo que ya tienes: un grupo con el mismo nombre recibe las búsquedas nuevas, los grupos nuevos van al final, y se omiten las búsquedas que ya tienes y las direcciones que no son búsquedas de la web de comercio de PoE 2. Las búsquedas importadas no se inician. La POESESSID, el estado de ejecución y las estadísticas nunca forman parte del texto. El panel de TradeNode importa el mismo texto, pero solo sus direcciones de pathofexile2.com (las antiguas de www.pathofexile.com también se aceptan). La ventana de importación acepta texto pegado: para traer un archivo guardado por el panel de TradeNode, ábrelo en un editor de texto y copia su texto.
- Haz clic derecho en el nombre de una búsqueda y elige un grupo en **Mover al grupo** para moverla sin arrastrar.

<a name="auto-stash"></a>

### Guardar las compras automáticamente

Abre los ajustes de Auto-Stash en **Comercio → Configuración**.

1. Activa **Auto-Stash**.
2. En **Depositar en**, elige tu alijo o el de la hermandad.
3. Añade los nombres de las pestañas de destino en el orden en que quieras usarlas.
4. Elige cuánto debe llenarse el inventario antes de depositar objetos.
5. Marca las casillas del inventario que quieras conservar. Los objetos de las casillas protegidas no se depositan.
6. Para reponer monedas, elige **Reponer moneda desde**, añade las pestañas de origen y configura las casillas de monedas.
7. Elige qué hacer cuando las pestañas de destino estén llenas: parar o usar otra pestaña adecuada.

El depósito y la reposición pueden usar alijos distintos. Cada alijo tiene su propia lista de pestañas. Estas opciones también funcionan en Packages.

Las cuatro columnas de la derecha del inventario están reservadas para compras nuevas. Puedes proteger hasta 40 casillas de la izquierda. El porcentaje de llenado se aplica al espacio restante para compras.

![Comercio → Configuración con Auto-Stash, casillas protegidas del inventario y reposición de monedas](https://i.imgur.com/GdIktzq.png)

Para comerciar mediante la ventana del juego, deja el alijo elegido accesible en tu guarida. Si usas el de la hermandad, colócalo allí también. Si se detiene un depósito, revisa los nombres de las pestañas, el espacio libre y el acceso al alijo.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limitar el gasto

Abre **Comercio → Límite de gasto**.

Crea una regla, elige la moneda y el límite, y aplícala a las búsquedas que quieras controlar. Comprueba el total actual de la regla antes de empezar. Reinicia su contador solo cuando quieras empezar a contar de nuevo.

Una compra en curso puede terminar antes de que la búsqueda se pause al alcanzar su límite. Configura también el filtro de precio de cada búsqueda y deja margen para esa compra.

[Volver al índice](#contents)

<a name="currency-exchange"></a>

### Comerciar en el intercambio de objetos

Abre **Comercio → Intercambio de objetos**. POEFixer publica órdenes de compra y venta en el intercambio del juego por sí solo, entre compras o por su cuenta, recoge lo terminado y lo guarda en el alijo.

El intercambio funciona en Memory y en Packages. En Memory hace clic en la ventana real del intercambio, así que espera a que el personaje esté en una guarida, el juego sea la ventana activa y no hayas tocado el ratón ni el teclado durante 10 segundos, y cede ante cualquier compra; la página dice qué está esperando. Una clave Standard ve la página bloqueada con Packages seleccionado. El personaje debe estar en una guarida con un PNJ de intercambio.

1. Abre **Reglas** y pulsa **Añadir regla**. Elige **Venta**, **Compra** o **Reventa**, el objeto, por qué lo cambias y la cantidad.
2. Fija el precio: **Precio exacto** o **Porcentaje del mercado**. Una reventa primero compra y luego vende lo recibido con el margen que indiques.
3. Opcional: limita la cantidad por día y, en **Cuándo**, añade franjas horarias con sus días y horas. Una franja puede tener su propio precio.
4. La línea bajo el editor muestra la orden que publicará la regla o qué le falla. Pulsa **Guardar**.
5. Con **Iniciar junto con el comercio**, el intercambio funciona mientras haya comercio y una regla activa. Pulsa **Iniciar sin comercio** para ejecutarlo solo.

**Opciones** reúne la revisión del mercado (cada 5 minutos por defecto), la reserva de oro y el límite diario, los espacios libres, la recogida y la lista de pestañas del alijo. Las órdenes nunca dejan el oro por debajo de tu reserva ni del mínimo de comercio más 50.000. Una pestaña llena avisa y sigue la siguiente. Con poco espacio, el intercambio recoge en varios viajes y no toca las casillas protegidas.

**Órdenes** muestra cada orden con su avance y un botón para cerrar o recoger. Al cerrar se pierde la tarifa en oro. **Horario** muestra la semana de un vistazo e **Historial** muestra lo ocurrido con los totales de hoy y de la semana. Para elegir qué eventos te avisan, abre **Configuración → Notificaciones**.

[Volver al índice](#contents)

<a name="packages"></a>

## Packages: comerciar con el juego cerrado

Packages conecta a tu personaje desde POEFixer. Puedes cerrar el juego, pero **POEFixer debe seguir funcionando**. Si usas Trade Bridge, deja también el navegador abierto.

### Iniciar sesión

1. Detén las búsquedas activas y abre **Comercio → Configuración**.
2. Selecciona **Paquetes (Snipe por paquetes)** como método de escaneo.
3. Introduce **Correo de la cuenta** y **Contraseña**. Usa la misma cuenta del juego que en la web de comercio.
4. Elige **Recordar en este equipo** si quieres guardar los datos para utilizarlos después.
5. Pulsa **Iniciar sesión**. Si se solicita, introduce el código recibido por correo y pulsa **Enviar**.
6. Elige tu personaje con **Jugar** si aparece la lista.
7. Espera a **personaje conectado - listo para comerciar** y después inicia una búsqueda en **Comercio → Enlaces**.

La conexión con la web de comercio sigue siendo necesaria. Iniciar sesión en Packages no sustituye a [Trade Bridge](Trade-Bridge-ES) ni a las [cookies de comercio](Trade-Cookies-ES).

Solo una sesión del juego puede usar la cuenta a la vez. Antes de jugar con esa cuenta en el cliente normal, detén el comercio y desconecta Packages con **Desconectar**.

### Mantener el comercio en marcha

- **Reconexión automática** puede volver a iniciar sesión tras una desconexión. Una solicitud de código por correo o de elección de personaje sigue necesitando tu atención.
- **Renovar la instancia del escondite (tras iniciar sesión y cada hora)** (en **Reconexión automática**, activado por defecto): tras cada inicio de sesión, el personaje pasa una vez a una nueva instancia de su propio escondite antes de comprar nada, así que las compras empiezan desde un servidor de juego cercano al gateway de inicio de sesión. Después, cada hora, mientras el personaje espera en su propio escondite, vuelve a pasar a una nueva copia del escondite hasta que la copia esté en otro servidor de juego (10 intentos como máximo). La renovación horaria espera a un momento tranquilo y nunca envía al personaje a casa para ello. Mientras tanto, las búsquedas en vivo se pausan y las compras esperan unos segundos. Un personaje que inicia sesión fuera de su escondite se queda donde está.
- **Oro mínimo** detiene y desconecta Packet Trade cuando queda poco oro. Repón el oro del personaje antes de iniciar sesión de nuevo.
- **Waiting for gold balance** significa que POEFixer espera el saldo actual. Deja que termine; no significa que tengas cero oro.
- **Auto-Stash** y la reposición de monedas funcionan sin la ventana del juego. Configúralos como se explica [arriba](#auto-stash).
- Con **Auto-Stash** desactivado, Packet Trade se detiene cuando el inventario no tiene espacio para el objeto que se está comprando. Ese objeto no se compra y no se gasta moneda en él. POEFixer muestra el aviso **Sin espacio para el objeto: trade detenido**; si el evento **Comercio detenido** está activado, Discord o Telegram también te avisan. Libera espacio en el inventario dentro del juego (o activa **Auto-Stash**) y luego pulsa **Reanudar** en **Comercio → Enlaces**.
- Si la zona de un vendedor aún no es compatible, la compra puede omitirse. Consulta el registro del objeto y prueba otros anuncios.

Estar en línea indica que el personaje está conectado. El registro de compras indica si el objeto se compró realmente.

<a name="tradenode"></a>

## TradeNode: comerciar con el ordenador apagado

TradeNode sigue comprando por ti en nuestros servidores, para Path of Exile 2 y Path of Exile 1 (llamados **POE2** y **POE1** en el panel y en esta guía). En los dos juegos, las compras a vendedores lejanos se hacen a través de un servidor regional cercano al vendedor, allí donde haya uno disponible, así que son muy rápidas ([cómo funciona](#tradenode-regional)). Lo administras todo desde el panel web, en cualquier navegador. No hay nada que instalar ni ningún cliente del juego que abrir: una vez iniciadas tus búsquedas, puedes cerrar el panel y apagar el ordenador. Tampoco hace falta que POEFixer esté abierto en tu ordenador.

<a name="tradenode-features"></a>

### Qué hace TradeNode

- Inicia sesión con tu cuenta del juego en nuestros servidores y mantiene al personaje conectado.
- Vigila tus búsquedas en vivo de la web oficial de comercio e intenta comprar cada anuncio nuevo en cuanto aparece: el personaje viaja hasta el vendedor y compra el objeto por sí solo.
- Compra a los vendedores lejanos a través de un servidor regional cercano a ellos, donde haya uno disponible, para que la compra llegue al vendedor mucho antes ([cómo funciona](#tradenode-regional)).
- Conserva hasta 180 búsquedas por cuenta del juego, en hasta 100 grupos con nombre; en cada dirección IP y con cada POESESSID funcionan 20 búsquedas a la vez, y más con las [IP adicionales](#tradenode-ips) que compres y POESESSID propias de los grupos. Un grupo puede usar su propia POESESSID y una búsqueda puede tener un filtro de monedas.
- Guarda las compras con **Auto-stash**: las deposita en las pestañas del alijo que indiques, en tu propio alijo o en el alijo de la hermandad, respeta las casillas de la mochila que protejas y repone en ellas las monedas.
- Puede usar **Force Teleport** para llegar hasta el vendedor incluso cuando otro comprador ya está comprando el objeto.
- Funciona con los servicios opcionales que compres en **Billing** (helpers personales, plazas de Super Helper e IP adicionales) en los dos juegos.
- Detiene el comercio cuando el oro baja de tu **Minimum gold**.
- Registra cada intento de compra en **Trade Logs**, con el objeto, el precio, el vendedor, el resultado y el tiempo de cada etapa, y lo conserva 15 días.
- Resume tus compras del juego seleccionado de los últimos 15 días en **Purchase statistics**, en **Overview**: totales, dónde compras, por dónde pasaron tus compras, tus helpers personales y plazas de Super Helper, lo que gastaste y tu actividad por día.
- Te avisa de compras, compras fallidas, solicitudes del inicio de sesión, inicios de sesión programados que fallaron y paradas en Discord, Telegram o con un aviso emergente en el panel.
- Vuelve a iniciar sesión en la cuenta por sí solo tras una caída de la sesión, si su contraseña está guardada.
- Hace que tus cuentas guardadas de un mismo juego se turnen solas a las horas que fijes cada día ([horario](#tradenode-schedule)).

![Purchase statistics de TradeNode con los totales y las compras por ciudad del vendedor](https://i.imgur.com/Ur6KgT3.png)

Cada juego tiene su propia suscripción, y puedes guardar hasta 10 cuentas del juego para cada juego ([suscripciones](#tradenode-subscriptions)). Una suscripción ejecuta una sola cuenta del juego a la vez, de cualquiera de los dos juegos; con una suscripción para cada juego, una cuenta POE2 y una POE1 funcionan a la vez.

En qué se diferencian los dos juegos:

| Función | POE2 | POE1 |
|---|---|---|
| **Game realm** | Todos los reinos que muestra el panel; **Texas (US)** está marcado como **Best** | **Texas (US)** |
| Poner a la venta en tu tienda los objetos comprados | Sí | No |
| Visor **Show stash** | Sí | No |
| Sección **Currency Exchange** | Sí | No |

<a name="tradenode-regional"></a>

### Compras muy rápidas a vendedores lejanos

La velocidad de compra es la primera prioridad de TradeNode. Las órdenes de Currency Exchange y las solicitudes de **Show stash** se ejecutan en los huecos entre compras, y una compra tiene preferencia.

Comprar un objeto es un breve intercambio con el servidor de juego que aloja la guarida del vendedor: la solicitud de viaje, la carga de la guarida, la apertura de la ventana del vendedor y la compra. Cada paso espera la respuesta de ese servidor de juego. Cuando el vendedor juega en un servidor de juego de otro continente, cada paso tarda más, y un comprador más cercano a ese servidor puede llegar antes.

TradeNode se encarga de esto por ti, en los dos juegos. Además del propio servidor de tu cuenta, TradeNode tiene servidores regionales en otras partes del mundo. Cuando el servidor de juego del vendedor está lejos y hay libre un servidor regional cercano a él, TradeNode hace la compra desde allí, cerca del vendedor, así que normalmente llega al vendedor mucho antes. No tienes que pulsar ni elegir nada, y está incluido en tu suscripción.

- Cada servidor regional compartido hace varias compras al mismo tiempo, en cada juego. Cuando todas sus plazas están ocupadas, o no hay ningún servidor regional cerca del vendedor, la compra se hace de la forma habitual, desde el propio servidor de tu cuenta.
- A un vendedor cercano al propio servidor de tu cuenta se le compra directamente. Una compra en un servidor de juego que TradeNode aún no conoce puede hacerse directamente la primera vez; TradeNode aprende a reconocer ese servidor, y las compras posteriores en él pueden usar un servidor regional.
- Una compra regional interrumpida cuyo resultado es incierto no se repite automáticamente, para no comprar por error el mismo objeto dos veces.
- Cuando la cuenta inicia sesión dentro de su guarida, normalmente el personaje pasa primero a una nueva copia de esa guarida en el reino del juego en el que inició sesión, para que las compras empiecen desde un servidor de juego cercano a ese reino.

Para las compras más rápidas:

- Deja el **Game realm** en **Texas (US)**, marcado como **Best**. El panel te pide confirmar un reino fuera de EE. UU., porque allí la velocidad de compra baja considerablemente.

Para ver cómo fue una compra, abre **Trade Logs**. Cada fila muestra la ciudad del vendedor con su bandera, o un guion cuando no se conoce. Debajo aparece por dónde pasó la compra: **Helper** (un servidor regional compartido), **Your helper** (tu helper), **Your helper slot** (tu plaza de Super Helper) o **Node** (el servidor en el que funciona tu cuenta), con la ciudad y la bandera de ese servidor cuando se conocen. Un guion ahí significa que el intento terminó antes de elegir el lugar de la compra. Cada fila muestra el tiempo total; abre una fila para ver el tiempo de cada etapa en **Purchase cycle**. Cada búsqueda muestra también su tiempo medio de compra. Para añadir la ciudad del helper y la ciudad del vendedor a los mensajes de compra, marca **Helper region** y **Purchase region** en **Notifications → Message contents**.

**Billing** empieza por **Optional services**, seguido de **Subscription**, **Balance**, **Licence keys**, **Billing history** y **Orders**. **Trade** te recuerda que allí puedes comprar más helpers, y su **?** explica para qué sirven los helpers. **Optional services** ofrece estos servicios para cuentas POE2 y POE1 en las pestañas **Main Node**, **Service 1**, **Service 2** y **Super Helpers**, y muestra las ubicaciones que se ofrecen en cada momento:

- **Service 1** y **Service 2**: un **Personal helper** en la ciudad que elijas; estas dos pestañas no venden nada más. Sigue la ubicación real de tus cuentas y puede ayudar con los vendedores lejanos; en su ciudad, tus compras pasan por él en lugar de por los servidores regionales compartidos, en los dos juegos, mientras esté activado. El rendimiento varía y no garantiza ninguna compra. Su plazo de 30 días empieza cuando está listo. Para sustituir un helper, compra uno nuevo en la misma ciudad con **Replace my helper**: el helper nuevo se prepara y se comprueba primero, y solo entonces se retira el antiguo. Pagas el precio completo del helper nuevo, no se devuelve nada por el tiempo que le quedara al antiguo, y si el nuevo no se puede preparar, el antiguo se queda.
- **Super Helpers** (con la marca **Best speed**): una plaza de pago en un helper compartido rápido de una ciudad, además de los servidores regionales incluidos en tu suscripción, mientras haya plazas a la venta. Sirve por igual a tus cuentas POE2 y POE1, empieza al pagarla y dura 30 días. Cuando el helper compartido está ocupado, las compras se hacen de la forma habitual.
- **Main Node**: IP adicionales en el servidor compartido. Cada IP adicional es solo tuya y permite que funcionen 20 búsquedas más a la vez en un grupo de búsquedas que también tenga su propia POESESSID ([IP adicionales](#tradenode-ips)).

**Helpers**, en el menú del panel, muestra los helpers personales y las plazas de Super Helper que tienes y el estado de su preparación. Sirven por igual a tus cuentas POE2 y POE1, junto a los servidores regionales compartidos incluidos en la suscripción. Una IP adicional sirve al juego que le asignes.

Cada helper personal y cada plaza de Super Helper tiene ahí un interruptor: **Use this helper for my purchases** (**Use this slot for my purchases** en una plaza). Desmárcalo para dejar de usar ese helper un tiempo: tus compras en su ciudad se hacen entonces como si no lo tuvieras, por un servidor regional compartido si lo hay, y su plazo pagado sigue corriendo. Vuelve a marcarlo cuando quieras; un cambio tarda aproximadamente un minuto. Para comparar, abre **Trade Logs**: una compra hecha por tu helper aparece como **Your helper**, una compra hecha por un servidor regional compartido aparece como **Helper**, y cada fila muestra su tiempo.

<a name="tradenode-easy"></a>

### Fácil de usar

- **Nada que instalar.** Abre el panel en cualquier navegador. TradeNode sigue comprando con el ordenador apagado.
- **Inicio de sesión guiado.** Cuando el juego envía un código por correo, el panel te lo pide; cuando el juego pide un personaje, el panel muestra tus personajes para que elijas uno.
- **Asignación automática.** TradeNode elige el servidor en el que funciona tu cuenta; la tarjeta de la cuenta muestra su región.
- **Se guarda solo.** Los ajustes de Trade, Auto-stash y (en POE2) Currency Exchange se guardan automáticamente, y los cambios de Auto-stash se aplican sin detener ni volver a iniciar la cuenta. Solo añadir, quitar y vaciar esperan a que pulses el botón.
- **Panel en vivo.** Los estados de las cuentas y de las búsquedas y los contadores se actualizan al momento, cada estado con un breve motivo. **Recent activity** en **Game accounts** muestra lo ocurrido, con las pestañas **Session**, **Trade** y **System**.
- **Trae tus búsquedas.** **Import searches** acepta el texto que copia **Exportar todos los grupos y búsquedas** en POEFixer (búsquedas de POE2) o un archivo exportado desde el panel.
- **Vuelve a iniciar sesión solo.** Con la contraseña guardada, la cuenta vuelve a iniciar sesión por sí sola tras una caída de la sesión; **Automatic re-sign-in**, en la tarjeta de la cuenta, define cuántos intentos hace y cuánto espera entre uno y otro.
- **Notificaciones.** Discord, Telegram o un aviso emergente en el panel, con las líneas de mensaje que elijas y un **Purchase summary** cada pocas horas.
- **Qué ha cambiado.** **Changelog**, el último elemento del menú del panel, muestra lo que ha cambiado en el servicio. Las actualizaciones de TradeNode también se publican en el canal changelog de nuestro servidor de Discord.
- **Juega tú cuando quieras.** Pulsa **Stop & release** para recuperar la cuenta del juego; tus búsquedas en vivo esperan como **Paused**. Pulsa **Start** cuando termines: si TradeNode vuelve a tener la cuenta en el juego en 10 minutos, continúan; si no, se desactivan y tienes que volver a iniciarlas.
- **Los dos juegos.** Con una suscripción para cada juego, una cuenta POE2 y una POE1 funcionan a la vez. Con una sola suscripción, pulsa **Stop & release**, elige el otro juego en **TradeNode game** y pulsa **Start**; la suscripción cambia sola.

### Configurar una cuenta

1. En el panel, abre **Billing**. En **Subscription**, pulsa **Buy 30 days for POE2** o **Buy 30 days for POE1** en la fila de tu juego, o canjea un código en **Redeem a voucher** ([cómo](#tradenode-subscriptions)). Si has recargado tu **Balance** y cubre el precio, puedes pulsar en su lugar **Pay … from balance** en esa misma fila.
2. En **Overview**, en **TradeNode game**, pulsa **POE2** o **POE1**. La insignia junto al título de la página muestra el juego seleccionado; **Game accounts** y **Trade** muestran entonces la cuenta de ese juego.
3. Abre **Game accounts**. En **Add a game account**, introduce un **Name**, el **Game account email** y la **Game account password**.
4. Elige el **Game realm**, el gateway de inicio de sesión del juego; el servidor en el que funciona tu cuenta se te asigna automáticamente. En POE2, **Texas (US)** está marcado como **Best**; un reino fuera de EE. UU. te pide confirmación, porque allí la velocidad de compra baja considerablemente. En POE1 el único reino es **Texas (US)**.
5. Debajo de **Add account**, deja marcada **Save this password so the account can sign itself back in**. Sin ella, tendrás que escribir la contraseña en cada **Start** y cada vez que se cierre la sesión de la cuenta (tras un reinicio por nuestra parte, un fallo o una sesión perdida).
6. Pulsa **Add account**. No empieza nada hasta que pulses **Start**.
7. Pulsa **Start**. Si la cuenta muestra **Code needed**, introduce el código del correo en **Sign-in code** y pulsa **Send the code**. Si muestra **Character needed**, pulsa el personaje con el que jugar. Si muestra **Password needed**, introduce la contraseña y pulsa **Sign in**. Espera a **Online**.
8. Abre **Trade**. El panel de la cuenta se abre solo; si está plegado, haz clic en el nombre de la cuenta. Pega la **POESESSID** de esa cuenta en su campo del encabezado y haz clic fuera para guardarla. Consulta [cómo copiarla](Trade-Cookies-ES#copy).
9. En POE2, lee la lista de comprobación de configuración de **Overview** antes de añadir búsquedas. En POE1, comprueba que cada búsqueda esté bien acotada y que la cuenta del juego no esté comerciando en ningún otro sitio.
10. Pulsa el botón de lupa con más (**Add a search**) y pega la dirección de una búsqueda en vivo de la liga correcta: una búsqueda de comercio de PoE 2 para una cuenta POE2 y una de PoE 1 para una cuenta POE1. Se aceptan direcciones largas de búsquedas con muchos filtros; si el panel dice que una es demasiado larga, quita algunos filtros en el sitio de comercio y pega la nueva dirección. Empieza con una sola búsqueda y después abre **Trade Logs** con el botón de documento (**Trade log of this account**).

TradeNode no tiene límite de gasto: configura filtros de moneda y de precio bien acotados en la web de comercio.

**Start** permanece en gris mientras la suscripción no está activa, y la tarjeta explica por qué. Para elegir otro personaje más adelante, pulsa **Choose a different character next time** en la cuenta en marcha; el próximo inicio te lo volverá a preguntar.

<a name="tradenode-subscriptions"></a>

### Suscripciones de POE2 y POE1

Cada juego tiene su propia suscripción. En **Billing**, la tarjeta **Subscription** tiene una fila **POE2** y una fila **POE1**, cada una con su propia fecha de fin, **Buy 30 days for …** o **Renew … for 30 days**, **Pay … from balance** y **Renew … automatically from my balance**.

- Con una suscripción para cada juego, una cuenta del juego POE2 y una POE1 funcionan a la vez.
- Una sola suscripción sirve a cualquiera de los dos juegos, pero a uno solo cada vez. Si inicias una cuenta del otro juego cuando la que estaba en marcha ya se ha detenido, la suscripción cambia a ese juego (consulta «Cambiar entre POE2 y POE1», más abajo); después **Billing** la muestra en la fila de ese juego.

Una suscripción te da una plaza en nuestro servidor, para uno de los dos juegos. Una segunda suscripción, para el otro juego, permite que ambos juegos funcionen a la vez: no ocupa una segunda plaza y viene con una dirección IP propia ([IP adicionales](#tradenode-ips)). Cuando todas las plazas del servidor están ocupadas, un cliente nuevo puede iniciar igualmente una suscripción, a un precio más alto durante sus primeros 30 días; renovarla después cuesta el precio habitual. Las claves de cupón compradas mientras todas las plazas están ocupadas también cuestan ese precio más alto, y cada una puede iniciar una suscripción nueva. Una clave comprada al precio habitual puede extender una suscripción en curso, pero no puede iniciar una nueva mientras todas las plazas estén ocupadas: una clave rechazada no se consume, así que puedes guardarla y canjearla más tarde. Mientras tengas una suscripción, siempre puedes renovarla al precio habitual, y puedes añadir la segunda mientras quede libre una dirección IP para ella. **Billing** muestra el precio antes de que pagues y te avisa cuando no se puede iniciar una suscripción.

Para canjear un código:

1. Pega la clave en **Voucher key**, dentro de **Redeem a voucher**, y pulsa **Redeem voucher**.
2. En **Which game is this voucher for?**, pulsa el botón del juego. Cada botón dice lo que hace, por ejemplo **Extend POE2 until …** o **Activate POE1**. No se pregunta nada más; **Cancel** vuelve a la clave.

Un crédito de suscripción pendiente (**Apply (+30 days)**) pregunta su juego de la misma forma.

Para prolongarla, pulsa **Renew POE2 for 30 days** o **Renew POE1 for 30 days** en la fila del juego, o canjea un código para ese juego: cada vez se añaden 30 días, también después de que la suscripción haya caducado. Marca **Renew POE2 automatically from my balance** (o la misma casilla en la fila POE1) para renovar esa suscripción con tu saldo 24 horas antes de que termine; una suscripción que ya ha terminado solo se renueva a mano.

Si el soporte congela una suscripción, su fila en **Billing** y la cuenta del juego indican que está congelada por el soporte. Mientras esté congelada, la cuenta del juego permanece detenida y no se puede iniciar. Los días restantes se conservan y vuelven a contar cuando el soporte la descongela. Aun así puedes renovar una suscripción congelada; los 30 días se suman a los días conservados.

### Cambiar entre POE2 y POE1

Con una suscripción para cada juego no hay nada que cambiar: la cuenta de cada juego funciona por su cuenta. Una sola suscripción ejecuta una sola cuenta del juego a la vez; para pasarla al otro juego:

1. Pulsa **Stop & release** en la cuenta en marcha y espera hasta que muestre **Stopped**.
2. En **Overview**, elige el otro juego en **TradeNode game**. El panel se recarga para ese juego.
3. Abre **Game accounts** y pulsa **Start** en una cuenta de ese juego; si todavía no tiene ninguna, añade una primero como se explica en «Configurar una cuenta», más arriba. La suscripción cambia sola a ese juego. Si el panel dice que tu otra cuenta del juego está terminando su último trabajo, vuelve a pulsar **Start** unos segundos después.

<a name="tradenode-accounts"></a>

### Varias cuentas del juego

Puedes guardar hasta 10 cuentas del juego para cada juego. De las cuentas de un mismo juego funciona una a la vez.

- Para añadir otra cuenta, vuelve a rellenar **Add a game account** en **Game accounts**; la tarjeta sigue visible mientras puedas añadir más y dice cuántas hay guardadas.
- Con dos o más cuentas, **Game accounts** las muestra como mosaicos; pulsa uno para abrir su tarjeta. **Runs now** marca la que está en marcha.
- Para poner en marcha otra cuenta del mismo juego, pulsa **Stop & release** en la que está en marcha, espera hasta que muestre **Stopped** y pulsa **Start** en la otra, o deja que lo haga el [horario](#tradenode-schedule).
- Inicia sesión una vez a mano en cada cuenta nueva: pulsa **Start** e introduce el código que el juego envía por correo a esa cuenta. Solo entonces un horario puede iniciar sesión en ella por sí solo.
- Para sustituir una cuenta, pulsa **Stop & release** en ella y después elimínala con **Delete**. Una cuenta que añadas después de eliminar otra empieza con una copia de los ajustes de la eliminada y de sus búsquedas en vivo, desactivadas: comprueba su liga, quita las que ya no quieras y después inicia las que conserves.

<a name="tradenode-schedule"></a>

### Horario: las cuentas se turnan solas

La tarjeta **Schedule** en **Game accounts** inicia sesión en tus cuentas del juego elegido y las detiene por sí sola a las horas que fijes, cada día. Las horas están en la zona horaria de tu navegador, que la tarjeta indica.

1. Elige el **Mode**: **Off** (no se inicia ni se detiene nada por ti), **Manual** o **Auto**.
2. En **Manual**, cada cuenta tiene sus propias franjas: pulsa **Add a window** y elige **From** y **To**. Una franja dura al menos 30 minutos, una cuenta tiene hasta 6, y una franja puede pasar la medianoche (entonces termina al día siguiente). Las horas que ya ocupa la franja de otra cuenta aparecen como ocupadas. El resto del día es tiempo libre, en el que no se inicia nada.
3. En **Auto**, el día se reparte a partes iguales entre las cuentas, en su orden, desde las 00:00. Cambia el orden con las flechas; desmarca **Takes part** para dejar fuera una cuenta.
4. Pulsa **Save schedule**. Un cambio guardado se aplica en menos de un minuto.

Cómo funciona:

- Cuando empieza una franja, el servicio detiene la cuenta cuya franja ha terminado y después inicia la cuenta de la nueva franja.
- Con una sola suscripción, tus franjas de POE1 y POE2 no pueden solaparse, y un horario en **Auto** ocupa todo el día. Con una suscripción para cada juego sí pueden solaparse.
- Si una cuenta no puede iniciar sesión a su hora, recibes un aviso (**Scheduled sign-in failed** en **Notifications**), no se inicia nada más en esa franja y la siguiente cuenta empieza a su propia hora. Si el juego pide el código enviado por correo, un personaje o la contraseña, también recibes un aviso; responde en la tarjeta de la cuenta antes de que termine su franja.
- Un **Stop & release** que pulses se mantiene hasta que empieza la siguiente franja. Mientras dura una franja, no se puede iniciar a mano otra cuenta de este juego; una cuenta que inicies a mano en tiempo libre funciona hasta la siguiente franja.
- Un horario solo inicia sesión en una cuenta marcada **Ready**. Para una cuenta marcada **Sign in once first**, guarda su contraseña, pulsa **Start** a mano, introduce el código del correo, elige su personaje, espera a **Online** y detenla; la tarjeta indica los pasos que faltan.

### Búsquedas y grupos

Los ajustes se guardan automáticamente. Pulsa el botón de carpeta con más (**Add a group**) para organizar las búsquedas. Cada cuenta del juego guarda hasta 180 búsquedas en hasta 100 grupos, y en cada dirección IP y con cada POESESSID funcionan 20 búsquedas a la vez; el contador **▶ n/20** del encabezado de un grupo muestra cuántas búsquedas funcionan en su dirección IP, y añade **POESESSID n/20** cuando con la POESESSID del grupo funcionan más.

El lápiz (**Edit this search**) contiene **Enable currency filter**, la dirección, una **Description** que solo ves tú, el **Group** y si quieres recibir avisos de las compras de esta búsqueda. El filtro de monedas admite hasta 8 monedas, cada una con **Min** y **Max**; marca **Apply** para usar una fila. No se compra un anuncio con precio en una moneda que no tenga una fila marcada; 0 significa sin límite, y ambos límites se incluyen. El filtro de monedas es un filtro adicional y no sustituye a los filtros de la propia web de comercio: define primero en la web de comercio tus límites de moneda y precio. Al activarlo, el panel avisa de que sigue recibiendo y cargando las ofertas de la búsqueda, así que demasiadas ofertas pueden provocar límites de solicitudes; pulsa **I understand** para continuar.

Arrastra una búsqueda o un grupo por su asa para reordenarlo, o suelta una búsqueda sobre el encabezado de otro grupo para moverla allí; un asa con el foco también se mueve con las flechas arriba y abajo del teclado. Suelta una búsqueda sobre **Ungrouped** para sacarla de su grupo; si no hay ninguna búsqueda sin grupo, mientras arrastras aparece al final una franja para ello. El orden se guarda. El engranaje de un grupo (**Group settings**) contiene su nombre, su propia POESESSID (**POESESSID for this group**: la usan las búsquedas en vivo y la carga de anuncios del grupo; hasta 10 grupos; sin una POESESSID de la cuenta, solo pueden funcionar los grupos que tengan la suya), **Export group** y **Delete group and its searches**; al eliminar se pide confirmación, que indica cuántas búsquedas se borran y que las activas se detienen, y **Keep it** lo cancela. Una llave gris en el encabezado de un grupo marca su propia POESESSID; una roja significa que la web de comercio la rechazó: las búsquedas de ese grupo se detuvieron, así que pega una nueva y vuelve a iniciar el grupo. Consulta [POESESSID de un grupo](Trade-Cookies-ES#group-poesessid). **Export group** y el botón de flecha hacia abajo (**Export all groups and searches**) guardan un archivo que puedes importar en cualquier cuenta o cuyo texto puedes pegar en la importación de POEFixer; el botón de flecha hacia arriba (**Import searches**) añade búsquedas desde ese archivo o desde texto pegado. Se omiten las búsquedas que la cuenta ya tiene y las direcciones del otro juego, las búsquedas importadas quedan detenidas y se rechaza una importación que superaría las 180 búsquedas o los 100 grupos. La POESESSID nunca forma parte de la exportación.

Los botones de **Trade** son iconos; pasa el ratón por encima para ver su nombre. El botón de reproducir junto a la cuenta o a un grupo (**Start every search of this account** / **Start every search in this group**) inicia todas sus búsquedas; mientras alguna esté activa, se convierte en un botón de detener que las para. Cada fila de búsqueda tiene reproducir/detener, un lápiz (**Edit this search**), un documento (**Log for this search**) y una papelera (**Remove this search**). El engranaje de un grupo abre su configuración. La papelera de los contadores (**Clear these totals** / **Clear this search’s counters**) los pone a cero; púlsala dos veces para confirmar.

En los dos juegos:

- **Más búsquedas funcionando.** Dale al grupo una [IP adicional](#tradenode-ips) en **Group IP**, dentro de **Group settings** (**Auto** asigna una disponible), y su propia POESESSID: con la POESESSID de la cuenta funcionan como máximo 20 búsquedas para Ungrouped y todos los grupos sin POESESSID propia, sea cual sea su IP.
- **Force Teleport**, en los ajustes de comercio de la cuenta, pide al juego que lleve al personaje hasta el vendedor incluso cuando otro comprador ya está comprando el objeto.

Solo en POE2:

- **Venta en la tienda.** **List the bought item in my shop** (en **Edit this search**) o **Shop listing for this group** (en **Group settings**) pone a la venta lo comprado al precio que fijes, en las pestañas de tienda que indiques (hasta 10): tras la compra, el personaje vuelve a casa, abre la tienda de Ange y pone el objeto a la venta. Ange debe estar en tu guarida. Si todas las pestañas de la tienda están llenas o la venta falla, el objeto va a tu alijo.
- Marca **Show stash** en el encabezado de la cuenta para abrir una ventana con tus pestañas **Stash**, **Guild** y **Sale**; elige una pestaña para ver lo que contiene mientras el personaje está inactivo en su guarida.

<a name="tradenode-ips"></a>

### IP adicionales

Cada suscripción tiene su propia IP, que no usa ningún otro cliente: las búsquedas de tu cuenta en marcha salen por ella, 20 a la vez. No se reparte ninguna IP gratis: un grupo de búsquedas solo consigue una IP propia de una IP adicional que compres.

1. Abre **Game accounts** y, en **Additional IPs**, pulsa **Buy an IP**; se paga con tu saldo. Con una suscripción para cada juego, pulsa **Buy an IP for POE2** o **Buy an IP for POE1**: la IP pertenece entonces a ese juego. Suele estar lista en pocos minutos, y su plazo empieza en ese momento. **Billing** vende las mismas IP en la pestaña **Main Node** de **Optional services**.
2. Un grupo de búsquedas cuyo **Group IP** (en **Group settings**) está en **Auto** la toma solo en cuanto está lista; para dársela a un grupo concreto, elígela ahí (**IP 1**, **IP 2** …). Dale también a ese grupo su propia POESESSID: con cada POESESSID funcionan 20 búsquedas a la vez. **Free IPs** en el encabezado de la cuenta muestra cuántas IP puede tomar todavía un grupo.

En la lista de tus IP, **Game** fija a qué juego sirve una IP; puedes cambiarlo en cualquier momento:

- **POE2** o **POE1**: las 20 búsquedas de la IP sirven a ese juego.
- **Split**: indica cuántas búsquedas sirven a cada juego (de 1 a 19 cada uno, 20 en total como máximo) y pulsa **Save**. Antes de guardar, el panel dice qué búsquedas detiene un cambio.
- Con una sola suscripción, cada IP adicional sirve al juego al que está cambiada la suscripción; el juego elegido aquí se aplica en cuanto tengas una suscripción para cada juego.

**Auto-renew** paga el siguiente plazo con tu saldo 24 horas antes de que termine la IP; **Renew** paga ahora un plazo más. Una IP caducada sigue funcionando durante un breve periodo de gracia. **Cancel** la elimina al instante y no reembolsa nada. Una IP adicional funciona en **Main Node**, el servidor compartido.

### Auto-stash y oro

Configúralo en el bloque **Auto-stash** de la cuenta en **Trade**, de arriba abajo:

1. Marca **Deposit the backpack into the stash after buying**.
2. Fija **Deposit when the backpack is over**.
3. En **Protected inventory slots**, pulsa una casilla para protegerla a ella y a las anteriores. Se pueden proteger hasta 48 casillas; doce casillas de la parte inferior derecha quedan libres para los objetos comprados. Haz clic derecho en una casilla protegida para fijar en ella una moneda y su cantidad de reposición: amarillo significa que espera esa moneda, y verde confirma que está en esa casilla. En un teléfono o una tableta, mantén el dedo sobre la casilla protegida en lugar del clic derecho.
4. Fija **Minimum gold**: el comercio se detiene por debajo de esa cantidad. El bloque también muestra el oro de la cuenta.
5. Si fijaste una moneda, indica en **Refill currency from these tabs** las pestañas desde las que se repone.
6. Indica en **Deposit into these stash tabs** las pestañas en las que depositar.
7. Elige **When the target tabs are full**: **Stop and tell me** o **Use any tab with room**.

En los dos juegos eliges, en **Deposit into** y **Refill protected cells from**, **Your own stash** o **The guild stash**, e indicas las pestañas que se usan. En POE1, las monedas se reponen desde una pestaña de monedas de la hermandad de la que tu rango en ella te permita sacar; si no se puede usar el alijo de la hermandad (no tienes hermandad o tu rango no permite añadir o sacar), el comercio se detiene con un mensaje que explica el motivo, y nada va a tu propio alijo en su lugar. En los dos juegos el personaje vuelve a casa tras cada compra. En POE1, indica al menos una pestaña en la que depositar (o elige **Use any tab with room**) y, antes de fijar una moneda, las pestañas desde las que se repone. Los cambios se aplican sin detener ni volver a iniciar la cuenta (**When changes apply**).

Mantén suficientes monedas y oro para las búsquedas que actives. Con **Auto-stash** desactivado, el comercio se detiene cuando la mochila no tiene espacio para el objeto que se está comprando; haz sitio dentro del juego y luego pulsa **Resume**, o activa **Auto-stash** (al guardar el cambio, el comercio se reanuda). Las demás paradas del alijo también muestran un aviso con lo que debes hacer y un botón **Resume**.

### Jugar tú mismo con la cuenta

Puedes cerrar el panel tras configurarlo. Para usar tú mismo la cuenta en el juego, selecciona primero **Stop & release**. Tus búsquedas en vivo siguen conectadas y muestran **Paused**; continúan al instante cuando pulsas **Start** y el servicio vuelve a tener la cuenta en el juego. Lo mismo ocurre mientras el servicio vuelve a iniciar sesión en la cuenta por sí mismo tras una caída de la sesión de juego. Si el servicio no vuelve a tener la cuenta en el juego en 10 minutos, las búsquedas se desactivan y recibes un aviso **Searches stopped**; después vuelve a iniciarlas tú mismo. Con un [horario](#tradenode-schedule) activo, tu **Stop & release** se mantiene hasta que empieza la siguiente franja.

Si el panel dice que la cuenta espera asignación o no está lista, sigue el mensaje o contacta con soporte. El servidor de comercio se te asigna automáticamente.

<a name="maps"></a>

## Mapas y superposiciones

Estas funciones se utilizan con PoE 2 abierto. Activa solo la información que quieras ver.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Superposición del mapa: encontrar cosas en el mapa

1. Abre **Radar** y actívalo.
2. Elige los monstruos, cofres, salidas y demás objetos que quieras mostrar.
3. Ajusta el tamaño de los iconos, las etiquetas y los colores.
4. Usa **Objetos** para encontrar un objeto o añadir una ruta hasta él.

![Superposición del mapa en el juego con rutas, la zona transitable y objetos](https://i.imgur.com/fts7rV9.jpeg)

Puedes mostrar caminos transitables y guardar filtros de objetos. Añade una sala como destino desde el mapa si quieres una ruta hacia una sala en vez de hacia un objeto concreto.

![Radar → Objetos con ajustes de caminos, puntos de interés y filtros de objetos](https://i.imgur.com/StyMbBp.png)

En **Gestión de Iconos → Mecánicas de liga**, elija qué marca el radar en los mapas de endgame: Supplies, Ritual, Breach, Monolith y Waygate. El engranaje de una fila abre sus ajustes: si se muestra, la ruta hasta ella y el color de la ruta. Un cofre de Supplies abierto y un Breach cerrado desaparecen del mapa. Un Ritual, Monolith o Waygate completado conserva un icono inactivo y pierde su ruta.

Algunos monstruos se esconden bajo tierra hasta que usted se acerca. El radar también muestra sus iconos. Para ver un tipo de monstruo solo cuando ya ha salido, abra el engranaje de ese tipo en **Gestión de Iconos → Iconos base** y desmarque **Mostrar monstruos ocultos bajo tierra**. El tamaño del icono del tipo sigue aplicándose: 0 lo oculta.

En **Fuegos fatuos de Azmeri**, elige los marcadores de fuegos fatuos que necesites. Las opciones de Wildwood pueden mostrar la luz restante, los fuegos fatuos que la reponen, las bombas de luz y rutas hacia estas ayudas. Para mover el indicador de luz, abre el menú de POEFixer y arrástralo. Su engranaje también permite bloquearlo o sacarlo del juego ([Organizar las ventanas de información](#info-windows)).

<a name="expedition"></a>

### Expedition: planear explosivos y comparar recompensas

Abre **Radar → Grand Expedition**.

- **Ajustes del planificador** permite elegir prioridades y cosas que evitar. Revisa la ruta sugerida antes de colocar explosivos.
- **Recompensas** enumera las recompensas descubiertas y su valor estimado. Elige el encuentro actual o todas las recompensas descubiertas.
- La ventana de recompensas independiente es opcional. Úsala si quieres la lista al lado del juego en vez de dentro del menú.

![Planificador de Expedition en el juego con explosivos numerados y el overlay de runas](https://i.imgur.com/lpN8hA7.jpeg)

El total cuenta una recompensa elegida o la mejor disponible por monolito, sin sumar todas las alternativas. Un precio desconocido no significa que la recompensa no valga nada. Las entradas vistas anteriormente pueden seguir en la lista cuando te alejas.

En mapas normales, **Radio de objetivos en mapas normales** controla hasta dónde busca objetivos el planificador. Auméntalo si faltan objetivos tuyos; redúcelo si la ruta incluye una expedición cercana. No cambia las Grand Expeditions.

**Pesos de runas** define cuánto vale cada runa en el Remnant que la añade. **Pesos de transferencia** define cuánto vale una runa brillante en cada Remnant posterior al que la cadena la lleva. Da a una runa un peso de transferencia alto y el planificador colocará su Remnant al principio de la cadena, de modo que la runa refuerce todos los Remnants posteriores. Una runa sin peso de transferencia propio sigue su peso de runa, y su control deslizante aparece atenuado; haz clic derecho en un control deslizante para que vuelva a seguirlo.

![Radar → Grand Expedition → Ajustes del planificador](https://i.imgur.com/QV1C1lX.png)

**Esperando el número de cargas de la expedición** significa que el planificador espera información del juego. Espera a que el encuentro esté listo antes de usar la ruta.

Un explosivo colocado en el punto marcado no inicia un cálculo nuevo: la ruta pasa al punto siguiente. La ruta se vuelve a calcular cuando colocas un explosivo fuera de ella o deshaces una colocación (se oculta hasta que la nueva ruta está lista), y cuando aparecen objetivos nuevos mientras caminas. En ese caso, la ventana de runas muestra **plan desactualizado** y después **calculando ruta...**, y la ruta anterior sigue en pantalla hasta que la nueva la sustituye.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: elegir tu próximo mapa

Activa **Superposición del Atlas** y abre el atlas del mundo en el dispositivo de mapas. La superposición también funciona dentro de un mapa mientras el Gran Espejo del Delirio elige un mapa.

![Superposición del Atlas sobre el atlas del mundo](https://i.imgur.com/6yS0rVn.jpeg)

En **Búsqueda**, escribe un nombre de mapa, un contenido como Breach o un modificador; separa varios con comas. Cada coincidencia recibe una línea desde el centro de la pantalla, y las coincidencias fuera de la pantalla se fijan a su borde.

- Elige **Ruta a través de mapas** para ver el camino por el atlas revelado. El número junto al destino indica cuántos mapas debes completar antes de que esté disponible.
- **Límite de distancia** ignora las coincidencias en regiones lejanas.
- Escribe un término entre comillas para encontrar solo ese nombre exacto, incluidas mayúsculas y minúsculas: `"Headhunter"` encuentra Headhunter como recompensa de una Guarida de jugador, pero no el modificador Headhunters. Sin comillas, coincide cualquier parte de un nombre, sin distinguir mayúsculas y minúsculas.
- **Buscar también en propiedades del mapa** encuentra contenido y modificadores, por ejemplo con la consulta en inglés `All Verisium Remnants` o `Area contains +3 Verisium Remnants`. También encuentra una Guarida de jugador por su recompensa, por ejemplo `Divine Orb`, en el idioma del juego o en inglés; la recompensa aparece como etiqueta sobre la tarjeta de esa guarida, y su descripción emergente indica la recompensa en inglés cuando el juego la escribe en otro idioma. También encuentra un Puesto de avanzada de reclutamiento por las tropas que ofrece, por ejemplo `Nigromante espinoso`, en el idioma del juego o en inglés. Las tropas aparecen como etiqueta sobre la tarjeta del puesto; mientras están listas para contratar, la etiqueta empieza por su número, por ejemplo `27x Gigantón aplacado`, y las tropas Veterano o Élite muestran su rango tras el nombre. Mientras no se pueda entrar en un puesto, el juego no dice cuántas tropas tiene y la etiqueta no muestra ningún número. Un puesto en el que el juego muestra 0 tropas no se encuentra por ellas, y su etiqueta empieza por `0x`: ya se contrataron todas o una torre con una tablilla única abrió los mapas de alrededor.
- Las casillas que hay debajo eligen qué se busca: **Recompensas de Guarida de jugador**, **Tropas de los puestos de avanzada**, **Contenido y modificadores**, **Rumores de islas** y **Biomas**. Desactiva **Nombres de mapas** para encontrar mapas solo por sus propiedades. Mientras **Tropas de los puestos de avanzada** esté activado, una palabra del nombre de unas tropas, por ejemplo `karui`, encuentra los puestos que las ofrecen, pero no los mapas de batallas de ejércitos ni mapas por su bioma. Para encontrar esos, escribe más del nombre, por ejemplo `Castillo karui`.
- Guarda las búsquedas frecuentes en **Búsquedas guardadas** y activa o desactiva cada una. Cada una se dibuja con su propio color y puede tener **Ajustes de visualización propios**. El orden es la prioridad: un mapa que encuentran varias búsquedas toma el color y los ajustes de líneas de la más alta, y el cuadro de búsqueda siempre va primero. Arrastra una búsqueda por el asa a la izquierda de su fila para moverla.

![Pestaña Búsqueda de la Superposición del Atlas](https://i.imgur.com/mArESoU.png)

En **Visualización**, la **Vista previa** muestra tus tarjetas de mapa tal como se ven en el juego. Ajusta **Tamaño general**, los colores de las tarjetas, **Ocultar mapas completados** y **Ocultar mapas a los que aún no puedes entrar**. **Vista de niebla de guerra** muestra los mapas que siguen en la niebla dentro de la pantalla, con sus conexiones. **Líneas de disponibilidad** colorea cada conexión según si ya puedes entrar en el mapa. El juego marca un puesto de avanzada como completado en cuanto contratas sus tropas, así que **Ocultar mapas completados** también lo oculta.

![Pestaña Visualización de la Superposición del Atlas con la Vista previa de las tarjetas de mapa](https://i.imgur.com/0ZhoXMe.png)

En **Iconos y biomas**, elige dónde aparecen los iconos de contenido y qué tipos de contenido se muestran (la etiqueta **Tropas del Puesto de avanzada de reclutamiento** es uno de ellos); pasa el cursor sobre un icono del atlas para ver su descripción. Los bordes de bioma colorean cada tarjeta según el bioma de su mapa.

![Pestaña Iconos y biomas de la Superposición del Atlas](https://i.imgur.com/zfNvUlu.png)

En **Resaltados**, pasa el cursor sobre un barco de Uncharted Waters para resaltar los mapas que abre su cartografía. Mantén **Ctrl**, o tu **Tecla de fijación**, para conservar el resaltado al mover el ratón. Mientras el Gran Espejo elige un mapa, cada objetivo válido brilla. La tabla de rumores de islas aparece al pasar el cursor; Ctrl+Alt la mueve y la fija. Un rumor se muestra tal como lo escribe el juego en su idioma (un juego en inglés muestra la línea en inglés propia del overlay), y su actividad en el idioma del programa; la búsqueda encuentra ambos y también el texto en inglés.

![Resaltado de un barco de Uncharted Waters fijado con Ctrl, con la tabla de rumores de islas](https://i.imgur.com/kFXvcf0.png)

En **Grupos de mapas**, las tarjetas de los mapas de un grupo toman sus colores. Los nombres de un grupo coinciden no solo con nombres de mapas, sino también con la recompensa de una Guarida de jugador, las tropas de un Puesto de avanzada de reclutamiento y el contenido, los modificadores y el rumor de isla de un mapa. En el atlas, haz Ctrl + clic izquierdo en la tarjeta de un mapa para ponerlo en un grupo o en una búsqueda guardada. **Usar como búsqueda guardada** convierte un grupo en una búsqueda guardada.

Si todas las tarjetas quedan desplazadas de su icono de mapa en la misma medida, desplaza la superposición en **Avanzado**.

Si la superposición no muestra nada en tu atlas, pulsa **Informe del Atlas** en la parte superior de la pestaña y abre el Atlas en el dispositivo de mapas; si el informe no empieza solo, pulsa **El Atlas ya está abierto**. Se guarda un archivo de texto en la carpeta `Logs\Atlas`, y **Abrir carpeta** lo muestra. Envía ese archivo a soporte. Describe el programa, el juego y tus ajustes del Atlas, y no contiene la clave de licencia ni datos de cuenta o de personajes.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### HealthBars: haz la vida más visible

Activa **Mostrar barras de vida**. La **Vista previa** de arriba dibuja cada grupo exactamente como se ve en el juego; haz clic en una barra de muestra para editar su grupo.

![Barras de vida e iconos de buffs sobre los monstruos en el juego](https://i.imgur.com/bsrMHeB.png)

En **Apariencia**, elige un grupo: **Normales**, **Mágicos**, **Raros**, **Únicos**, **Esbirros**, **Grupo** o **Tú**. Para cada grupo, elige las filas que se muestran (**Vida**, **Escudo de energía** y **Maná** para tu propio personaje), el tamaño, los **Segmentos**, el **Texto** sobre la barra y los colores. **Solo si recibe daño** mantiene legibles las hordas grandes: los monstruos intactos no dibujan nada. **Marco de rareza** rodea la barra con el color de la rareza mientras la vida sigue en rojo.

Formatos de texto: **Porcentaje** (`72%`), **Corto** (vida más escudo de energía, `8.30K`) y **Actual / máximo** (`7500/10000`, cada recurso en su propio color). Para tu personaje, el máximo es la capacidad tras la reserva, y los valores superiores siguen visibles, como `7500/5000`.

![Pestaña Apariencia de HealthBars con el grupo Raros seleccionado](https://i.imgur.com/U3L0Jbd.png)

En **Comportamiento**, elige dónde aparecen las barras (**En ciudades**, **En escondites**), cómo se mueven (**Movimiento suave**, **Rastro de daño**, **Aparición gradual**), la **Escala de barras** general y el **Tamaño del texto**, y la marca de **Golpe de gracia (Culling Strike)**. La marca solo se dibuja en las barras de enemigos, en los umbrales del juego de 30 / 20 / 10 / 5 %, salvo que subas los números para tu build.

![Pestaña Comportamiento de HealthBars](https://i.imgur.com/jOpwQGh.png)

En **Monstruos ocultos**, añade parte de una ruta de metadatos o haz clic en un monstruo de la lista de cercanos para quitar de la pantalla las barras de ese tipo. Tu propia barra nunca se oculta.

Si la pantalla está recargada, activa **Solo si recibe daño** en más grupos antes de reducir el tamaño de todas las barras.

<a name="automation"></a>

## Automatización

Configura una acción cada vez y compruébala en el juego antes de añadir más.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: usar una tecla cuando un recurso esté bajo

1. Abre **AutoPot** y activa **Activar AutoPot**.
2. Activa el recurso que quieras vigilar: **Vida**, **Maná**, **Escudo** o **Ward**.
3. Define su umbral **Activador**.
4. Pulsa **Asignar tecla** y elige la tecla del frasco o acción que usas en el juego.
5. Ajusta **Retraso de repetición** para que la acción no se repita más a menudo de lo que quieras.

Cada recurso tiene sus propios ajustes. Sin una tecla asignada, solo se muestra su valor. Haz clic derecho en una asignación para borrarla.

**Desconexión auto** es una acción opcional independiente con su propio umbral. En **Acción** elige qué hace:

- **Desconectar** corta de inmediato la conexión del juego y llegas al lobby. También funciona con la ventana del juego en segundo plano o con el menú del juego abierto (en grupo el juego sigue detrás del menú).
- **Pausa (Esc)** pulsa Esc para abrir el menú del juego, tanto en modo teclado como en modo mando. Una pulsación por cada caída; si había un panel o el chat abierto, vuelve a pulsar, como máximo tres veces (si la tecla de una regla es un botón del mando, una repetición puede pulsar Start). Mientras mantienes Ctrl, Alt o la tecla de Windows, espera, porque Esc con ellas va a Windows. Si cierras el menú tú mismo, no vuelve a pulsar hasta que el valor suba unos puntos por encima del umbral o cambies de zona. El juego solo se pausa de verdad cuando juegas solo; en grupo el menú se abre, pero el juego sigue. Mantén el juego en primer plano.

Para usar botones del mando, conecta uno compatible con el juego y activa el modo mando. Mantén el juego en primer plano. En AutoPot o Hotkeys, elige el botón en la lista de botones del mando; la captura habitual de teclas y botones Xbox sigue disponible. Los equivalentes de Xbox y PlayStation aparecen juntos. No necesitas un segundo mando. La compatibilidad nativa depende de la versión del programa y del juego.

La entrada del mando se activa cuando AutoPot o Hotkeys está funcionando con una asignación de mando habilitada. El estado aparece en AutoPot y, si hay botones del mando configurados, también en Hotkeys. Las pulsaciones repetidas tienen un intervalo mínimo de 200 ms; los intervalos menores se limitan a ese valor.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Hotkeys: asignar acciones a una tecla

Abre **Atajos**, añade un grupo y después una tecla con sus acciones. Elige si se ejecuta una vez, mientras la mantienes pulsada o como interruptor. Prueba una acción sencilla antes de crear una secuencia larga.

![Pestaña Atajos con un grupo de atajos y Atajos del sistema](https://i.imgur.com/xfeQR7o.png)

Valores predeterminados útiles:

| Acción | Tecla |
|---|---|
| Mostrar u ocultar el menú de POEFixer | Insert |
| Detener el comercio o pausar búsquedas en directo | Asigna tu propia tecla |
| Seleccionar un objeto para AutoCraft | Ctrl+Alt con el cursor sobre el objeto |
| Detener AutoCraft | Esc |
| Mostrar u ocultar Runeshape | Asigna tu propia tecla |

Puedes cambiar las teclas en los ajustes. Ctrl+Alt también tiene funciones en las pantallas del Atlas, así que úsalo en la pantalla correcta.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: detenerse cuando el objeto cumpla los requisitos

1. Abre **AutoCraft**, activa **Activar AutoCraft** y abre el inventario o el alijo en el juego.
2. Pasa el cursor sobre el objeto y pulsa **Ctrl+Alt**. Para craftear varios objetos en una sola tanda, pulsa **Ctrl+Alt** sobre cada uno; si lo pulsas sobre un objeto ya elegido, ese objeto se quita.
3. Elige el objeto monetario para el crafteo y fija un **Límite** para su consumo. Con varios objetos, el límite es para cada objeto. Una plantilla que todavía no tiene objeto monetario, como una nueva, toma el Orbe del caos si hay alguno en el sitio del que el crafteo saca el objeto monetario (**Tomar de**, por defecto tu inventario).
4. En **Modificadores buscados**, escribe parte del texto de un modificador y añade los que necesites. Para cada uno eliges un grado («T1+» significa este grado o uno mejor para este tipo de objeto) o introduces valores. Un grado que no puede aparecer en el tipo base del objeto se ve en gris en la lista: una Piedra guía (grado 15), por ejemplo, solo obtiene T2. Un modificador que nunca aparece en este tipo base, como la evasión en una armadura corporal que solo tiene armadura, queda al final de la lista con un símbolo.
5. Ordena las condiciones, revísalas en **El crafteo termina cuando el objeto tiene** y pulsa **Iniciar crafteo**. Pulsa **Esc** o **Ctrl+Alt** para detenerlo.

**Varios objetos.** Los objetos elegidos tienen un marco de color en el juego: el azul está en espera, el naranja se está crafteando, el verde tiene los modificadores y el rojo terminó sin ellos. El crafteo pasa por los objetos uno tras otro con el mismo objeto monetario y las mismas condiciones, y sigue con el siguiente cuando un objeto está listo, llega a su límite o no puede obtener los modificadores. La lista **Objetos** de la ventana de crafteo muestra cómo va cada uno. El primer objeto que elijas después de un crafteo empieza una lista nueva, sin los objetos con los que el crafteo ya acabó.

**Objetos y objetos monetarios en el alijo.** Los objetos pueden estar en tu inventario y en distintas pestañas del alijo. **Tomar de** fija de dónde sale el objeto monetario: de tu inventario (por defecto) o de una pestaña del alijo. Abre el alijo una vez para que sus pestañas aparezcan en la lista. El crafteo abre las pestañas por sí solo, pero no las páginas dentro de una pestaña, como las de una pestaña de mapas: abre la página de los objetos antes de iniciar. Cuando un objeto está en una pestaña distinta de la del objeto monetario, primero se pasan pilas del objeto monetario a tu inventario: deja una casilla libre en él. Lo que sobre se queda en tu inventario.

Un crafteo que trabaja en el alijo usa tu ratón. Mantén el alijo abierto y la ventana del juego en primer plano, y no toques el ratón hasta que termine el crafteo; una pequeña franja en la parte superior de la pantalla muestra el progreso. **Esc** o **Ctrl+Alt** lo detiene.

La búsqueda de modificadores también acepta el texto de los modificadores y los nombres de afijos en el idioma de tu juego; la lista muestra entonces los modificadores en ese idioma, con el texto en inglés en la información emergente. Los modificadores híbridos, que dan varios stats a la vez, están en la misma lista.

Cómo se combinan los modificadores que añades:

- **O**: las entradas separadas son alternativas. Cualquiera de ellas termina el crafteo.
- **Y**: arrastra un modificador sobre otro para unirlos en un conjunto. El objeto debe tener todos los modificadores del conjunto. Un conjunto puede tener más de dos.
- **Y UNO DE**: un modificador que debe aparecer junto con cualquier modificador de un conjunto. Arrástralo a la franja discontinua bajo el conjunto. Puede emparejarse con varios conjuntos.

Haz clic en una etiqueta para cambiarla; **Deshacer** revierte tu último cambio. El botón del lápiz cambia el grado o los valores de un modificador.

Por ejemplo, une Vida y Resistencia al fuego en un conjunto y luego empareja Espíritu con ese conjunto. El crafteo termina con Vida y Resistencia al fuego, con Espíritu y Vida, o con Espíritu y Resistencia al fuego.

**El crafteo termina cuando el objeto tiene** muestra cada variante que termina el crafteo. Cuando una variante nunca puede darse en este objeto con el objeto monetario elegido, la lista explica por qué: por ejemplo, un Orbe del caos sustituye un modificador por otro, así que un objeto con un modificador nunca tendrá dos. Si ninguna variante es posible, **Iniciar crafteo** queda desactivado; con varios objetos, el crafteo se salta ese objeto.

Las plantillas creadas en versiones anteriores se convierten. Una plantilla que no se puede convertir con exactitud se abre con sus modificadores desactivados y un aviso: revísalos y activa lo que necesites.

Abre la pestaña **Historial** de AutoCraft para ver tus crafteos terminados, los objetos monetarios que usaron y el gasto medio por hallazgo.

Guarda como plantillas las configuraciones que repitas; la pestaña **Plantillas** las exporta e importa.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: reducir efectos visuales

Cierra el juego antes de modificar archivos. Abre **Smoother**, selecciona la instalación del juego y elige los efectos o parches que quieras cambiar.

Pulsa **Aplicar Parches Seleccionados** y espera el resultado. Usa **Revertir Cambios** para restaurar la copia de seguridad.

![Pestaña Smoother con la lista de parches](https://i.imgur.com/SOmlD4a.png)

Empieza con pocos cambios y comprueba el resultado. Conserva una copia de seguridad cuando se ofrezca. Tras una actualización del juego, comprueba la compatibilidad antes de volver a aplicar los cambios.

Las herramientas de colores, efectos de habilidades y pantalla negra son opcionales. Los cambios visuales más intensos también pueden ocultar cosas que quieras ver.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Launcher: iniciar el juego con otro usuario de Windows

Úsalo solo si quieres un usuario de Windows separado para el juego.

En **Usuario limitado**, elige o crea el usuario de Windows, selecciona el ejecutable del juego y pulsa **Iniciar Juego**. Para una instalación de Steam, selecciona **steam.exe**.

Mientras Windows crea o elimina un usuario, lee la lista de usuarios o inicia el juego, la pestaña muestra una línea que dice lo que está haciendo y sus botones esperan; el resto de POEFixer sigue funcionando. El primer inicio de un usuario nuevo puede tardar un minuto o más mientras Windows prepara su perfil.

Un usuario de Windows es distinto de tu cuenta de Path of Exile.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Los plugins añaden herramientas opcionales a POEFixer. Se instalan, actualizan y eliminan en **Plugins → Gestor de plugins**, la primera pestaña de **Plugins**. Cada plugin instalado tiene su propia pestaña al lado.

<a name="plugin-manager"></a>

### Instalar y actualizar plugins

1. Abre **Plugins → Gestor de plugins**.
2. En **Disponibles**, pulsa **Instalar** junto al plugin que quieras. Se descarga, se comprueba y se activa.
3. Abre la pestaña del plugin y elige qué muestra. **Activado**, arriba en la pestaña, lo enciende o lo apaga.

Para encontrar un plugin, escribe parte de su nombre o de su descripción en el campo de búsqueda que hay encima de **Instalados**. **Instalados** y **Disponibles** muestran entonces solo los plugins que coinciden; el botón × al final del campo vuelve a mostrarlos todos.

Los plugins muestran sus textos en el idioma del programa que eliges en **Configuración → Configuración**.

Cuando hay actualizaciones, **Actualizaciones**, arriba en el Gestor de plugins, indica cuántas. Pulsa **Actualizar todos** para instalarlas todas, o **Actualizar** junto a un plugin en **Instalados**. En la pestaña de un plugin, su versión aparece a la derecha de **Activado**; cuando hay una versión más nueva, ahí aparece el botón **Actualizar a v…**.

Una actualización recarga el plugin en su sitio. Sus ajustes y su estado activado/desactivado se conservan. **Eliminar** desactiva un plugin y borra su carpeta, ajustes incluidos.

**Comprobar ahora** busca actualizaciones al momento. En **Ajustes** del Gestor de plugins, elige si POEFixer comprueba al iniciar, cada cuánto comprueba mientras está abierto y si las actualizaciones se instalan automáticamente.

Cada comprobación, descarga, instalación y error del Gestor de plugins se escribe en **Registros del Sistema**, en líneas que empiezan por `[Plugins]`.

Para cambiar el orden de las pestañas de los plugins, arrastra un plugin en **Instalados** por el asa que hay a la izquierda de su nombre y suéltalo donde deba ir: las pestañas siguen la lista. Al hacer clic en el nombre de un plugin se abre su página en GitHub.

Si un plugin da problemas, POEFixer lo detiene, y una línea bajo el nombre del plugin, en su pestaña y en **Instalados**, explica por qué y qué hacer. Tu elección de usar el plugin se conserva siempre:

- **Ralentiza el overlay:** se pausa 30 segundos y luego vuelve a arrancar solo; sus ajustes siguen disponibles. Tras tres pausas en 10 minutos queda desactivado hasta que pulses **Volver a activar** en su pestaña o reinicies POEFixer. Desactiva las opciones del plugin que no necesites.
- **POEFixer se cerró mientras se cargaba el plugin:** el plugin se omite en el siguiente inicio. Instala su actualización si el Gestor de plugins ofrece una (un plugin actualizado se carga solo). Si POEFixer se cerró por otro motivo, pulsa **Volver a cargar**.
- **Hizo fallar o congeló POEFixer:** la primera vez solo ves un aviso. Si vuelve a pasar en 7 días, POEFixer se inicia sin el plugin: actualízalo o pulsa **Volver a activar** para iniciarlo ahora. Si habías desactivado el plugin, no ves ningún aviso, y aparece **Volver a cargar** en su lugar: el plugin se carga y sigue desactivado.
- **Se creó para otra interfaz de plugins:** no se carga. Actualízalo en el Gestor de plugins; la actualización se carga en el siguiente inicio.
- **Una actualización pide reiniciar:** reinicia POEFixer para usar la nueva versión.

Si el problema vuelve y no hay actualización, avisa al autor del plugin o desactiva el plugin en su pestaña.

### Después de actualizar a POEFixer 364

Las versiones de plugins creadas para versiones antiguas de POEFixer ya no se cargan. Sus pestañas muestran **Obsoleto** y el Gestor de plugins las marca como **Requiere actualizar**. Pulsa una vez **Actualizar todos** en el Gestor de plugins. Los ajustes de tus plugins se conservan.

<a name="plugins-from-github"></a>

### Plugins de otros autores

1. Abre **Plugins → Gestor de plugins → Añadir desde GitHub**.
2. Pega la dirección del repositorio de GitHub del autor y pulsa **Añadir**.

El plugin se instala y se comprueban sus actualizaciones junto con las demás. El repositorio aparece en **Tus fuentes**. POEFixer no revisa los plugins de otros autores: añade solo plugins de autores en los que confíes.

<a name="farm-counter"></a>

### Farm Counter: seguir tus sesiones de farmeo

Farm Counter muestra el botín por mapa y sesión, su valor estimado, las bajas, el oro y la XP.

- Usa **Statistics** para revisar recorridos y sesiones, incluidos los modificadores de mapas y el botín.
- Ajusta **Visible item rows** para acortar la lista en pantalla. Las pilas de más valor aparecen primero; las filas ocultas siguen contando en los totales y el historial.
- Añade un precio personalizado si un objeto no tiene una estimación útil.
- Activa la vista compacta de XP para ver el nivel, la XP por hora y la XP del mapa actual.
- **Reset XP measurement** reinicia la medición de XP por hora. Conserva la XP del mapa actual, el botín y el historial de farmeo.

![Pestaña de ajustes de Farm Counter](https://i.imgur.com/s2aMu84.png)

Las penalizaciones por muerte reducen la XP neta. Los temporizadores se pausan con el menú de pausa del juego en solitario, y el tiempo activo de farmeo se pausa tras pasar un rato en la guarida. Al regresar al mismo mapa, se continúa su recorrido.

Los contadores de Hiveblood y balizas de Atziri también están disponibles en los ajustes de la superposición.

<a name="ninja-pricer"></a>

### Ninja Pricer: ver precios estimados

Elige la liga y el proveedor en **Configuración → Configuración → Precios** y después activa las ubicaciones que necesites en Ninja Pricer.

Los precios pueden mostrarse en objetos del suelo, inventario y alijo, recompensas de Ritual, tiendas de PNJ, cofres de recompensa y opciones de Runeshape. Hay una ventana independiente de Runeshape para comparar recompensas al lado del juego.

Un cofre de recompensa es un cofre que abre una ventana de objetos en la que tomas uno de ellos. Los precios ahí necesitan POEFixer 415 o posterior y Ninja Pricer 1.1.0 o posterior; el interruptor es **Cofres de recompensa** en la pestaña **Overlays** del plugin.

Elige una moneda de visualización y un valor mínimo para reducir el ruido visual. El mínimo usa el valor de toda la pila o recompensa. Cada moneda de visualización tiene su propio mínimo; **0** lo desactiva.

Los objetos de la moneda elegida para mostrar precios no tienen su propia etiqueta de precio. Por ejemplo, elegir Divine oculta las etiquetas de los Divine Orbs.

Los precios son estimaciones. Comprueba el objeto y los anuncios actuales antes de tomar una decisión costosa.

<a name="plugin-list"></a>

### Plugins disponibles

| Plugin | En qué ayuda |
|---|---|
| Amanamu Void Alert | Marca los monstruos del abismo de Amanamu (Lightless Well) con un anillo, una etiqueta y una flecha en el borde; el color indica si el monstruo sigue en su nube de vacío |
| Auto My Aim | Mueve el cursor al mejor monstruo cercano mientras mantienes una tecla o tras activarlo, para que las habilidades lo apunten; tiene en cuenta la línea de visión, la rareza y la prioridad por vida |
| Belt Toggle On Buff | Vuelve a equipar tu cinturón automáticamente (abre el inventario, dos clics, lo cierra) cuando muere cerca un monstruo Walker o aparece un nuevo beneficio de modificador robado |
| Buff Overlay | Muestra los beneficios y estados de habilidades elegidos como iconos, cargas, tiempo restante o texto propio en cualquier lugar de la pantalla, con vista previa en vivo y colocación arrastrando |
| Build Planner | Muestra una build de Path of Building en el juego: los siguientes puntos del árbol de pasivas, el objeto de la build al señalar un espacio de equipo y las habilidades de la build con sus gemas de asistencia; pega el enlace o el código de una build y las indicaciones aparecen al instante |
| Example Plugin | Una referencia para desarrolladores de plugins; no hace falta para jugar con normalidad |
| Farm Counter | Registra las partidas de mapas: valor del botín, tiempo del mapa, bajas, oro y XP por hora, con historial ([detalles](#farm-counter)) |
| Foretold Rewards | Muestra con precios las recompensas que el Rite of the Nameless puede ofrecer en cada mapa del Atlas, para planear una ruta; pasa el cursor sobre un mapa revelado y pulsa Ctrl+Alt para elegir un inicio |
| GGPK Explorer | Una herramienta avanzada para explorar y extraer los archivos del juego; no hace falta para jugar con normalidad |
| Get Back My Zoom | Recupera un alejamiento de cámara mucho mayor, quita la niebla del Atlas, revela todo el mapa y amplía el radio de luz; se deshace al desactivarlo |
| Ground Effects | Dibuja círculos de colores a tamaño real sobre efectos de suelo peligrosos: suelo electrificado, helado o en llamas, nubes cáusticas y tus propias reglas |
| Ninja Pricer | Muestra precios en objetos del suelo, del inventario y del alijo, en la tienda de Ritual, en las tiendas de PNJ, en los cofres de recompensa y en las recompensas de Runeshape ([detalles](#ninja-pricer)) |
| Pick My Loot | Recoge los objetos del suelo que marques, o todo lo que supere un precio elegido, empezando por los más cercanos, con los precios de POEFixer; se pausa con paneles abiertos, enemigos cerca, en la ciudad y en el menú |
| Quick Stash | Mueve objetos de la mochila al alijo, la ventana del vendedor o de intercambio abierta con un clic, y saca objetos del alijo con la búsqueda del propio juego |
| Radar | Una vista de mapa aparte y más sencilla con monstruos, PNJ, cofres, salidas y la zona transitable; los ajustes principales del mapa están en la pestaña **Radar** |
| Ritual Helper | Resalta las recompensas de Ritual que quieres en la ventana Favours, muestra sus precios y las aplaza todas con un clic |
| Sekhema Helper | Puntúa cada sala de la Prueba de las Sekhemas, sugiere la mejor ruta hasta el jefe y la marca en el mapa; no completa la Prueba por ti |
| Skill DPS | Muestra el DPS que calcula el propio juego para cada habilidad en los iconos de la barra de habilidades, además de una lista móvil opcional de todas las habilidades evaluadas, súbditos incluidos |
| Tablet Helper | Resalta las tablillas de Precursor en el inventario, el alijo, el alijo del gremio y las ventanas de comerciantes, coloreadas por tipo y filtradas por bonificaciones, valores y usos restantes |
| Waystone Helper | Marca las piedras de ruta del inventario y del alijo con distintivos de número de afijos, estadísticas del mapa y grupos de afijos, bordes de colores según tus reglas y un desglose al pasar el cursor |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Pestaña del plugin Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Pestaña del plugin Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Pestaña del plugin Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Pestaña del plugin Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Pestaña del plugin Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Pestaña del plugin Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Pestaña del plugin Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Pestaña del plugin Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Pestaña del plugin Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Los plugins pueden cambiar de una versión a otra. La pestaña de cada plugin explica sus propios ajustes.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Ajustes, actualizaciones y notificaciones

Usa **Configuración → Configuración** para el idioma, el tema y el tamaño de la interfaz. Si hay varias instancias del juego abiertas, **Selección manual de proceso** permite elegir la que usa POEFixer.

![Configuración → Configuración con idioma, apariencia, rendimiento y precios](https://i.imgur.com/y8VzOCZ.png)

Algunos ajustes de comercio no están disponibles mientras hay búsquedas o compras activas. Detenlas antes de cambiar la cuenta, la liga, el método de escaneo o la conexión de comercio.

La versión de POEFixer aparece en el extremo derecho de la fila de pestañas. Pasa el cursor por encima para ver qué versión usas: **Versión gratuita**, **Versión de pago** o **Versión de pago + comercio por paquetes**. Con una clave de pago, la ventana emergente muestra también el tiempo que le queda a la clave.

Cuando haya una actualización, POEFixer abre la ventana de actualización. Pulsa **Update**, espera la descarga y después pulsa **Launch New Version**. Si cerraste la ventana, la versión en el extremo derecho de la fila de pestañas es ahora un botón amarillo de actualización: púlsalo para volver a abrir la ventana. Sigue cualquier mensaje que te pida actualizar antes de continuar.

<a name="languages"></a>

### Idioma del programa y del juego

POEFixer ofrece los diez idiomas de Path of Exile 2: inglés, portugués de Brasil, ruso, tailandés, alemán, francés, español, japonés, coreano y chino tradicional. Elige el idioma del programa en **Configuración → Configuración → Idioma y apariencia**. Si antes usabas ucraniano o chino simplificado, POEFixer cambió a ruso o a chino tradicional y te lo avisó una vez.

**Añadir otro idioma.** Pulsa el botón redondo **+** junto al selector de idioma, elige el idioma y para qué sirve la traducción (el programa o un plugin) y, después, suelta tu archivo de traducción en el formulario o haz clic para elegirlo. El archivo es un archivo JSON con las mismas claves que el de inglés, y el formulario indica dónde encontrar ese archivo. POEFixer comprueba cada texto antes de guardar nada y enumera lo que falta o es incorrecto. Esos textos se quedan en inglés, y el idioma se añade al final de la lista. La fuente se elige automáticamente, o puedes elegir una instalada en Windows. Los idiomas que se escriben de derecha a izquierda y las escrituras con letras unidas, como el árabe o el hindi, se pueden añadir, pero no se muestran correctamente.

**Idioma del juego** es el idioma en el que funciona tu juego. Los textos del juego que muestra POEFixer, como los nombres de buffs, el contenido del Atlas y los nombres de habilidades y modificadores, usan este idioma. **Automático** lo detecta a partir del juego, y la línea de debajo muestra lo que se encontró, por ejemplo **Detectado: Español (a partir del archivo de ajustes del juego)**. Elige un idioma tú mismo solo si la detección falla. Los dos idiomas pueden diferir: los menús de POEFixer siguen el idioma del programa y los textos del juego siguen el idioma del juego.

<a name="game-data"></a>

### Datos del juego

Después de iniciar sesión, POEFixer descarga los datos del juego que necesitan sus funciones: iconos de mapas y de buffs, datos del Atlas y de Runeshape, listas de modificadores y descripciones de estadísticas, los textos del juego en el idioma de tu juego y los datos de compatibilidad de Aspecto visual. El primer inicio lo descarga todo una sola vez; los siguientes solo comprueban si hay cambios. Cada descarga se verifica antes de instalarse.

Una franja sobre las pestañas muestra **Comprobando los datos del juego…**, después **Descargando datos del juego** con las partes, el tamaño y la velocidad, luego **Instalando los datos del juego…**, y desaparece cuando termina. Cuando los datos del juego cambian más adelante, por ejemplo tras un parche del juego, POEFixer los descarga y los aplica mientras se ejecuta, sin actualizar el programa ni reiniciarlo.

Hasta que lleguen sus datos, una función muestra **Esperando los datos del juego**. Si la descarga falla, la franja dice **No se pudieron descargar los datos del juego** con el motivo y un botón **Reintentar**:

- **sin conexión con el servidor**: revisa tu conexión a internet, el cortafuegos o la VPN y pulsa **Reintentar**.
- **los datos descargados no superaron la verificación**: no se instaló nada; pulsa **Reintentar**.
- **no se pudieron escribir los archivos**: revisa el espacio libre en disco y que se pueda escribir en la carpeta de POEFixer.
- **el servidor respondió con un error**: POEFixer lo reintentará por sí solo.

<a name="mtx-changer"></a>

### Probar MTX localmente

Abre **Aspecto visual → MTX Changer** y activa **Activar**; pasa el cursor por el **?** de al lado para ver una breve explicación. Abre un MTX en la tienda del juego y pulsa **EQUIP** para aplicar su vista previa local. La línea bajo el interruptor muestra el estado, por ejemplo **Listo — usa EQUIP en el juego**, **Esperando los datos del juego** hasta que lleguen sus [datos del juego](#game-data), o **No disponible para esta versión del juego** si la versión del juego no es compatible. El Cursor Pack no tiene botón **EQUIP**: elige sus cursores en la lista **Cursor**. Esta elección es temporal, y **Cursor del juego** vuelve al cursor elegido en el juego. Desactiva la opción para restaurar el aspecto anterior. Esto no compra cosméticos ni los añade a tu cuenta.

<a name="effect-removal"></a>

### Ocultar efectos visuales

Abre **Aspecto visual → Ocultar efectos**. En **Efectos que ocultar**, marca los efectos que no quieras ver y después activa **Activar**. **Habilidades actuales** lista las habilidades de tu personaje y de sus criaturas cargadas en ese momento; **Todos los efectos** lista todos los efectos por categoría, con **Buscar** y ordenación mediante los encabezados de las columnas. Ambas listas comparten una sola selección. **Seleccionar todo** y **Deseleccionar todo** se aplican a los resultados mostrados con la búsqueda y los filtros actuales; **Borrar selección** desmarca todo. Los efectos se ocultan solo en tu pantalla y los archivos del juego no se modifican; un efecto que comparten varias habilidades se oculta para todos los personajes. Tu selección se conserva mientras la opción está desactivada. La línea bajo el interruptor muestra el estado, como **Listo**, **Ocultación de efectos activa**, **Esperando los datos del juego** o **No disponible para esta versión del juego**.

![Aspecto visual → Ocultar efectos con la lista de efectos](https://i.imgur.com/iMyacOf.png)

<a name="game-graphics"></a>

### Reducir los gráficos del juego

Abre **Aspecto visual → Juego**. En **Ajuste de calidad**, el deslizador ofrece seis modos, desde **Original** hasta **Sin imagen**, que oculta el mundo y la interfaz del juego; cualquier modo distinto de **Original** activa **Activar reducción gráfica**. En **Mundo**, **Iluminación y pantalla** e **Interfaz** también puedes elegir por separado: ocultar el mundo o solo partículas, estelas, calcomanías o terreno, congelar las sombras, desactivar los efectos de pantalla o el suavizado SMAA, u ocultar la interfaz del juego. Desactiva **Activar reducción gráfica** para ver los gráficos originales; tus elecciones se conservan. POEFixer sigue visible; **Restaurar original** desactiva la reducción y borra las elecciones de esta pestaña. No se modifican los ajustes de Windows. La mejora de FPS depende del equipo y la escena.

![Aspecto visual → Juego con el Ajuste de calidad y las opciones gráficas](https://i.imgur.com/5W5Juiq.png)

<a name="game-text-editor"></a>

### Editar el texto del juego

Abre **Aspecto visual → Editor de texto**, entre **Juego** y **Otros**, y activa **Activar cambios de texto**. Elige una categoría como **Todo el texto**, **Modificadores**, **Objetos**, **Habilidades**, **Interfaz**, **Misiones y diálogos** o **Mundo**, y busca un texto con **Buscar texto del juego**, o usa **Añadir texto exacto** para introducirlo exactamente como lo muestra el juego. Selecciónalo y ajusta **Color del texto**, **Negrita**, **Cursiva**, **Subrayado**, **Ajuste de tamaño**, **Fuente** o **Color del contorno**, o escribe un texto nuevo en **Sustituir texto**; conserva los marcadores numéricos como `{0}` donde los tenga el original. **Vista previa** muestra el contenido y el color; la fuente, el tamaño y la distribución del juego pueden variar. Pulsa **Aplicar** para usar tus cambios; **Descartar borrador** descarta los cambios que aún no has aplicado.

Un cambio se aplica en todos los lugares donde aparece el mismo texto. **Tus cambios** lista lo que has modificado: **Restablecer este texto** elimina un cambio y **Restablecer todo** los elimina todos. La lista de textos sigue el idioma del juego, y un cambio hecho en un idioma del juego también se aplica al mismo texto en otro; un cambio sin equivalente allí queda en pausa. Los cambios afectan solo a lo que ves; los archivos del juego no se modifican.

![Aspecto visual → Editor de texto con la búsqueda de texto del juego](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Otros ajustes del juego

Abre **Aspecto visual → Otros**, justo después de **Editor de texto**. Las opciones están agrupadas en **Delirium**, **Atlas**, **Monstruos**, **Mapa de la zona**, **Clima** y **Recogida automática**. Los interruptores visuales siguientes están desactivados por defecto y solo afectan al juego; los ajustes de Windows no cambian.

- **Eliminar la niebla de Delirium** oculta la niebla durante Delirium.
- **Silenciar la música de Delirium** silencia únicamente la música de Delirium. El resto de la música y los efectos de sonido siguen sonando.
- **Eliminar la niebla del Atlas** oculta la niebla del Atlas y mantiene visibles los nodos del mapa y la interfaz.
- **Mostrar las barras de vida de todos los monstruos** muestra las barras de vida de los monstruos vivos, incluidos aliados e invocaciones, y mantiene las reglas de visibilidad del juego y la distinción entre aliados y enemigos.
- **Revelar el mapa de la zona** — Las zonas sin explorar se muestran más oscuras. El límite azul sigue indicando dónde has estado.
- **Quitar efectos climáticos** oculta la lluvia, la nieve y los efectos climáticos atmosféricos. La niebla de Delirium tiene su propia opción.

Estas opciones son independientes de las selecciones de **Ocultar efectos** y del modo gráfico de **Juego**. Desactiva una opción para dejar de aplicarla desde esta pestaña, o usa **Restablecer todo** para restaurar los valores predeterminados de esta pestaña. Los ajustes de las demás pestañas se conservan.

<a name="auto-loot"></a>

#### Recogida automática

Activa **Recoger objetos automáticamente** en **Aspecto visual → Otros → Recogida automática**; está desactivado por defecto. El **Radio de recogida** se mide en casillas de la cuadrícula del juego, de **1–200**, con un valor predeterminado de **100**. Los objetos ocultos por el filtro de botín nunca se recogen, aunque **Alt** muestre sus etiquetas.

**Ignorar los objetos que he soltado** está activado por defecto. Protege los nuevos objetos que tu personaje suelta y que POEFixer observa después de conectarse al juego. Los objetos que ya estaban en el suelo pueden recogerse. Si no se pueden distinguir objetos del mismo tipo o falta información de seguimiento, los objetos dudosos se dejan en el suelo mientras esta opción esté activa.

Asigna una tecla en **Atajos → Atajos del sistema**. No hay ninguna asignada por defecto; solo funciona durante la partida con el menú de POEFixer cerrado.

**Intentos de recogida** fija el límite por objeto entre **1–20**, con un valor predeterminado de **3**. Si se envía esa cantidad de intentos y el objeto sigue en el suelo, aparece en el juego un aviso de inventario lleno durante **5 segundos**. Se omite ese objeto en la zona actual y se siguen recogiendo los demás. La recogida puede hacer que tu personaje se desplace hacia el objeto.

Pulsa **Configurar aviso** para mantener una vista previa mientras el menú de POEFixer esté abierto. Arrastra el mensaje para moverlo y usa el engranaje para cambiar su aspecto; estos ajustes se guardan. Elige **Cerrar** en el engranaje o cierra el menú de POEFixer para ocultar la vista previa. Esto no desactiva la recogida automática; los avisos normales siguen durando **5 segundos**.

<a name="separate-menu-window"></a>

### Mantener el menú en su propia ventana

**Configuración → Configuración → Menú en ventana separada** viene activado por defecto: el menú se muestra en una ventana normal fuera del juego, por ejemplo en un segundo monitor. El radar, las barras de vida, las superposiciones de los plugins y las demás superposiciones dentro del juego siguen dibujándose sobre el juego por su cuenta.

- Mueve y cambia el tamaño de la ventana del menú como cualquier otra ventana. POEFixer recuerda dónde la dejaste.
- La tecla de menú y el icono de la bandeja del sistema muestran y ocultan la ventana del menú. Si la minimizas, se oculta en la bandeja.
- Para mover una ventana de superposición, como el indicador de luz de Wildwood o las barras de vitales, haz clic primero en la ventana del menú y luego arrastra la ventana de superposición. Hacer clic en el juego lo cancela. Para colocarla fuera del juego, usa su engranaje ([Organizar las ventanas de información](#info-windows)).
- Con **Siempre visible**, la ventana del menú se queda por encima de las demás ventanas. Mientras POEFixer hace clic por sí mismo en el juego (comercio, inicio de sesión automático), una ventana de menú situada sobre el juego se oculta y vuelve después.
- Un plugin creado para una versión anterior de POEFixer pausa su parte dentro del juego (su superposición y lo que hace en el juego) en este modo hasta que lo actualices en el **Gestor de plugins**.

Desactiva la opción para volver a tener el menú dentro de la superposición del juego.

<a name="info-windows"></a>

### Organizar las ventanas de información

Las ventanas que muestran información tienen un engranaje: el contador de FPS, el indicador de luz de Wildwood, las ventanas de runas y recompensas de Expedition, las barras de vitales y las ventanas de los plugins actualizados, como Runeshape, Farm Counter o Skill DPS. El engranaje está en la barra de título de la ventana, o en su esquina superior derecha cuando señalas una ventana que no la tiene. Dentro del juego aparece mientras puedes hacer clic en la ventana; en la mayoría, mientras el menú de POEFixer está abierto.

Haz clic en el engranaje para:

- **Bloquear ventana**: la ventana ya no se puede mover ni cambiar de tamaño hasta que la desbloquees.
- **Modo overlay del juego**: activado por defecto. Desactívalo para sacar la ventana del juego. Entonces se queda por encima en cualquier punto de tus pantallas, por ejemplo en un segundo monitor, se ve igual que en el juego y puedes arrastrarla en cualquier momento. Actívalo de nuevo para devolver la ventana al juego.
- **Restablecer posición**: devuelve la ventana a su lugar predeterminado.
- **Cerrar**: oculta la ventana. Vuelve a mostrarla con su opción de mostrar en el menú.

Cada ventana recuerda su posición por separado dentro y fuera del juego, también tras reiniciar.

<a name="prices"></a>

### Elegir los precios correctos

Abre **Configuración → Configuración → Precios**.

1. Elige la liga en la que juegas.
2. Elige **poe.ninja** o **poe2scout**.
3. Comprueba la liga y la fuente cargadas en la línea de estado.

Los precios y la lista de ligas se actualizan automáticamente: las ligas terminadas desaparecen y aparecen las nuevas. Cuando termina una liga que el programa eligió por ti, pasa a la nueva liga del mismo tipo (una liga HC a la nueva liga HC) y una línea bajo el estado nombra ambas. Una liga que elegiste tú sigue seleccionada y se muestra como no disponible al terminar: elige entonces una liga actual. Si el estado indica datos en caché o no disponibles, las estimaciones pueden estar desactualizadas o faltar.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Recibir avisos

Abre **Configuración → Notificaciones**.

Elige los avisos de escritorio que quieras. Si tu licencia permite notificaciones remotas, conecta Discord o Telegram con los botones de esa sección. Envía una notificación de prueba y activa después los eventos que te interesen.

![Configuración → Notificaciones con avisos de escritorio, Discord, Telegram y eventos](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| No veo el menú de POEFixer | Pulsa Insert o tu tecla de menú. |
| Una función no está disponible | Comprueba que tu licencia esté activa e incluya esta función. |
| La superposición del mapa, las barras de vida o un plugin no muestran nada | Entra con tu personaje en PoE 2, activa la función y comprueba la instancia elegida. Packages por sí solo no proporciona superposiciones en la ventana del juego. |
| El overlay se congela unos segundos en combates intensos | Abre **Configuración → Configuración** y establece **Dibujar el overlay con** en **Procesador**; después reinicia POEFixer. Si prefieres conservar la tarjeta gráfica, activa en su lugar **Prioridad de GPU para el overlay**; algunos controladores gráficos se vuelven inestables con ella. |
| POEFixer se reinicia y avisa de que el controlador gráfico dejó de responder | Con **Dibujar el overlay con** en **Automático**, se reinicia una vez y el procesador dibuja el overlay durante los 7 días siguientes. Si sigue reiniciándose, elige **Procesador** en **Configuración → Configuración** y reinicia POEFixer. Actualiza también el controlador gráfico. |
| Una función muestra **Esperando los datos del juego** | Espera a que termine la franja sobre las pestañas después de iniciar sesión. Si muestra un error, sigue su motivo y pulsa **Reintentar** ([Datos del juego](#game-data)). |
| Los textos del juego están en el idioma equivocado | Revisa **Idioma del juego** en **Configuración → Configuración** ([Idioma del programa y del juego](#languages)). |
| No puedo cambiar un ajuste | Detén las búsquedas y compras activas y vuelve a intentarlo. |
| Trade Bridge está desconectado o no está listo | Mantén el navegador y POEFixer abiertos, inicia sesión en la web y consulta la [guía de Bridge](Trade-Bridge-ES#help). |
| El comercio indica sesión no válida o acceso denegado | Vuelve a iniciar sesión en la web. Si usas cookies, [copia valores nuevos](Trade-Cookies-ES). |
| Una búsqueda muestra una cuenta atrás por límite de solicitudes | Espera a que termine. Reconectar repetidamente no elimina el límite. |
| No se compra ningún objeto | Revisa liga, filtros de precio y monedas, disponibilidad del personaje, monedas, oro, espacio de inventario y Trade Logs. |
| Packages pide un código o personaje | Completa la solicitud en Comercio → Configuración. |
| Packages se detiene por poco oro | Repón el oro del personaje e inicia sesión de nuevo. |
| Sin espacio para el objeto: trade detenido | Libera espacio en el inventario dentro del juego (o activa Auto-Stash) y luego pulsa **Reanudar** en **Comercio → Enlaces**. |
| Auto-Stash se detiene | Revisa nombres de pestañas de destino, espacio libre, casillas protegidas y acceso al alijo elegido. |
| Los precios parecen incorrectos | Comprueba la liga y la fuente cargada en [Precios](#prices), y si el valor es por objeto o por toda la pila. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Pedir ayuda

Para un problema de compra, abre **Registros de comercio** y busca el objeto afectado. Para un problema de la aplicación, abre **Registros del Sistema** y busca el mensaje de la hora en que ocurrió.

![Entrada abierta en Registros de comercio con las etapas del ciclo de compra y los modificadores del objeto](https://i.imgur.com/7BAxg09.png)

Envía a soporte:

- Tu versión de POEFixer.
- La función y el modo que usabas.
- Lo que intentaste y lo que ocurrió.
- La hora del problema y el mensaje de error visible.

Oculta contraseñas, claves de licencia y valores de cookies en capturas o texto copiado. Abre **Depuración** solo si soporte te pide información de ahí.

[Volver al índice](#contents) · [Todos los idiomas](Home) · [Trade Bridge](Trade-Bridge-ES) · [Cookies de comercio](Trade-Cookies-ES)
