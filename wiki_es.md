# Guía de uso de POE2Fixer

Esta guía es para POE2Fixer, el programa de Windows para Path of Exile 2. En sus propios menús el programa se llama POEFixer. El programa para Path of Exile 1 se descarga aparte y tiene [su propia guía](POE1Fixer-ES).

[Todos los idiomas](Home) · [Trade Bridge](Trade-Bridge-ES) · [Cookies de comercio](Trade-Cookies-ES) · [TradeNode](TradeNode-ES)

Elige lo que quieres hacer. No necesitas leer toda la guía.

<a name="contents"></a>

| Quiero… | Abrir |
|---|---|
| Descargar, iniciar sesión, elegir gratis o de pago | [Primeros pasos](#get-the-program) |
| Resolver un mensaje al iniciar sesión | [Problemas al iniciar sesión](#sign-in-problems) |
| Orientarme en el menú | [El menú](#menu) |
| Encontrar y comprar objetos | [Comercio](#trade), [primera búsqueda](#first-search), [todos los ajustes de comercio](#trade-settings) |
| Comerciar con el juego cerrado | [Packages](#packages) |
| Comerciar en PoE 2 o PoE 1 con el ordenador apagado | [TradeNode](#tradenode) |
| Comerciar monedas automáticamente | [Intercambio de objetos](#currency-exchange) |
| Ver el mapa, rutas y recompensas | [Radar](#radar), [Guía de la campaña](#campaign-guide), [Expedition](#expedition), [Runeshapes](#runeshapes), [Atlas](#atlas) |
| Planificar el Templo vaal | [Templo](#temple) <!-- since 425 --> |
| Ver barras de vida y buffs | [Barras de vida](#health-bars), [Iconos de buffs](#buff-icons) |
| Usar frascos, atajos y fabricación | [AutoPot](#auto-pot), [Atajos](#hotkeys), [AutoCraft](#auto-craft) |
| Cambiar el aspecto del juego | [Smoother](#smoother), [Ocultar efectos](#effect-removal), [Gráficos del juego](#game-graphics), [Otros cambios visuales](#game-others) |
| Añadir plugins | [Plugins](#plugins), [lista de plugins](#plugin-list) |
| Cambiar idioma, velocidad, precios o avisos | [Ajustes](#settings), [Precios](#prices), [Notificaciones](#notifications) |
| Resolver un problema o pedir ayuda | [Solución de problemas](#help), [Registros y soporte](#logs) |

Los nombres en **negrita** son botones, casillas y páginas tal como los muestra el programa en español.

<a name="quick-start"></a>

## Inicio rápido

1. [Descarga e inicia POE2Fixer](#get-the-program) y luego [inicia sesión](#sign-in) con tu clave o como **Gratis**.
2. Instala la actualización que se ofrezca. Mientras haya una disponible, la versión en el extremo derecho de la fila superior es un botón de actualización.
3. Espera a que lleguen los datos del juego. El primer inicio los descarga una sola vez; una franja sobre las pestañas muestra el progreso ([Datos del juego](#game-data)).
4. Abre **Configuración → Configuración** para elegir el idioma del programa y el tamaño del texto. POEFixer detecta por sí solo el idioma del juego ([Idioma del programa y del juego](#languages)).
5. Para el mapa, las barras de vida y otras funciones que se muestran en el juego, inicia PoE 2 y entra con tu personaje. Pon el juego en pantalla completa en ventana en sus propias opciones gráficas.
6. Pulsa **Insert** para mostrar u ocultar el menú, salvo que hayas cambiado esa tecla.
7. Activa la función que necesites. Empieza con sus ajustes predeterminados y cambia solo lo que quieras cambiar.

Para comerciar, elige la configuración que te convenga:

| Configuración | ¿Qué tiene que seguir abierto? | Guía |
|---|---|---|
| Comerciar a través de la ventana del juego | POEFixer y el juego | [Comercio](#trade) |
| Packages | POEFixer; también el navegador si usas Trade Bridge | [Packages](#packages) |
| TradeNode alojado (PoE 2 y PoE 1) | Nada: el servicio sigue comprando después de que cierres el panel y apagues el ordenador | [TradeNode](TradeNode-ES) |

Antes de iniciar compras automáticas, abre **Atajos** y asigna una tecla a **Detener Operaciones de Comercio**. De forma predeterminada no hay ninguna tecla asignada.

<a name="get-the-program"></a>

## Conseguir el programa

1. Descarga POE2Fixer [desde nuestra web](https://poefixer.trade/download/latest?product=poe2). Si la web no se te abre, descárgalo [desde GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip). Para Path of Exile 1 hay un programa aparte, [POE1Fixer](https://poefixer.trade/download/latest?product=poe1).
2. Pon el programa en una carpeta propia, donde Windows le permita escribir archivos. Sus ajustes, registros y datos descargados se guardan en esa carpeta.
3. Inicia el programa y acepta cuando Windows pida permisos de administrador. POEFixer no se inicia sin ellos.
4. [Inicia sesión](#sign-in).

Si has recibido el programa en un archivo comprimido, descomprímelo primero. No lo inicies desde dentro del archivo comprimido: no podría guardar sus ajustes ahí.

POE2Fixer es un programa para Windows. No hay versión para Linux, macOS ni teléfonos.

<a name="does-not-start"></a>

### El programa no se inicia, se cierra enseguida o se borra

Sigue estos pasos en orden. Después de cada uno, intenta iniciar el programa otra vez.

1. Descomprime todo el archivo en una carpeta normal e inicia el programa desde ahí. Un mensaje que dice que falta `Resources\language\en.json` o que está dañado tiene la misma causa: el programa se inició desde dentro del archivo comprimido, o faltan archivos en su carpeta `Resources`.
2. Windows Defender u otro antivirus ha borrado el archivo o lo bloquea: añade la carpeta del programa a las exclusiones y vuelve a descargar el programa desde [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)). Defender puede volver a activarse solo después de un reinicio o de una actualización de Windows.
3. Instala Microsoft Visual C++ Redistributable (x64) desde microsoft.com y reinicia el ordenador.
4. Pon una descarga nueva en una carpeta nueva y vacía e inícialo ahí, sin tus ajustes antiguos.
5. Un mensaje dice que hay otra copia en ejecución: mira [más abajo](#second-copy).
6. Un mensaje dice que el programa no puede crear una carpeta: mueve toda la carpeta del programa a un lugar normal, por ejemplo `C:\POEFixer`, o permite el programa en Seguridad de Windows, en «Acceso controlado a carpetas».
7. Un mensaje dice que Windows rechazó un paso necesario y muestra un código: reinicia el PC, añade la carpeta del programa a las excepciones de tu antivirus y descarga el programa otra vez en una carpeta nueva. Si sigue, envía el código al soporte.
8. Un mensaje habla de Direct3D 11: actualiza el controlador gráfico y reinicia el PC. Si solo falla la tarjeta gráfica, el programa se inicia igualmente y el procesador dibuja el overlay. Si pasa en cada inicio, pon **Dibujar el overlay con** en **Procesador** en **Configuración → Configuración**.

Si sigue cerrándose, escribe al soporte: tu versión de Windows, la versión del programa, si hay un antivirus activado y el texto exacto del error. Si la carpeta `CrashReports` junto al programa contiene un archivo nuevo, dilo.

<a name="game-not-found"></a>

### El programa no encuentra el juego

POE2Fixer solo encuentra Path of Exile 2. Funcionan los clientes de Steam, Epic y el independiente. No hace falta ninguna clave para ello.

1. Inicia Path of Exile 2. Si Path of Exile 1 está en ejecución, ciérralo: este programa no puede usarlo y no hay ningún interruptor para ello. [POE1Fixer](POE1Fixer-ES) se descarga aparte.
2. Pon el juego en "Windowed Fullscreen" (pantalla completa en ventana) en sus propias opciones gráficas. En pantalla completa exclusiva no se puede dibujar nada sobre el juego y parece que el programa no está conectado.
3. En **Configuración → Configuración**, desmarca **No buscar el juego**.
4. Hay dos o más ventanas del juego abiertas: el programa trabaja con la que está encima cuando se conecta, y sigue con ella hasta que ese juego se cierra. Para elegir tú, activa **Selección manual de proceso** y elige el juego en **Proceso:**.
5. Reinicia POEFixer con el juego en ejecución.

<a name="second-copy"></a>

### Dos copias, o "ya está en ejecución"

Cada carpeta ejecuta una sola copia del programa. Cuando lo inicias otra vez, un mensaje dice que ya hay otra copia en ejecución desde esta carpeta. Si acabas de cerrar el programa, un nuevo inicio espera hasta 15 segundos a que la copia anterior termine.

- No ves la primera copia: busca su icono junto al reloj de Windows y haz clic en él.
- La primera copia está colgada o no se cerró: termina POEFixer en el Administrador de tareas de Windows, o reinicia Windows. Después vuelve a iniciarlo.
- Quieres dos copias: pon la segunda en una carpeta propia e iníciala ahí.

Una clave de pago funciona en una sola copia a la vez, también en dos ordenadores. Si inicias sesión con la misma clave en una segunda copia, la primera muestra un mensaje y se cierra. Para tener dos copias de pago al mismo tiempo necesitas dos claves. Las copias gratuitas no tienen ese límite.

<a name="reset-settings"></a>

### Restablecer todos los ajustes o una parte, o quitar el programa

El programa no tiene un botón para restablecer. Si lo único mal es la tecla del menú, mira [La tecla del menú](#menu-key).

Todo lo que guarda POEFixer está en su propia carpeta. Los ajustes están ahí, en la carpeta `Configs`.

Para empezar de nuevo con los ajustes predeterminados:

1. Cierra POEFixer.
2. Cambia el nombre de la carpeta `Configs`, por ejemplo a `Configs_old`. Esto restablece tus búsquedas, atajos, plantillas de fabricación, el inicio de sesión guardado de Packages y todos los demás ajustes del programa. Los plugins y tus objetivos del radar conservan sus ajustes.
3. Inicia POEFixer. Si quieres recuperar tus ajustes antiguos, ciérralo y devuelve a la carpeta antigua su nombre.

Para restablecer solo una parte, haz lo mismo con una carpeta de dentro de `Configs`:

| Carpeta en `Configs` | Qué vuelve a los valores predeterminados |
|---|---|
| `radar` | Radar, mecánicas de liga, planificador de Expedition, iconos de buffs |
| `atlas` | Atlas con sus búsquedas y grupos de mapas |
| `temple` | Templo: tus planes, los templos que has marcado y los cierres contados <!-- since 425 --> |
| `health_bar` | Barras de vida |
| `auto_pot` | AutoPot |
| `auto_craft` | AutoCraft con sus plantillas y su historial |
| `trade` | Búsquedas, grupos, Registros de comercio y las reglas del Intercambio de objetos |
| `prices` | Liga de precios, fuente de precios y tus propios precios |
| `general` | Idioma, apariencia, atajos, todo lo de **Comercio → Configuración**, límites de gasto, cookies, el inicio de sesión de Packages, Aspecto visual |

Exporta primero tus búsquedas si vas a restablecer `trade` ([cómo](#trade-groups)).

Si un archivo de ajustes está dañado o tiene un valor incorrecto, solo vuelve a su valor inicial lo que no se puede leer. El programa guarda el archivo tal como estaba al lado, con la terminación `.rejected`.

Para empezar completamente de cero, descarga el programa otra vez en una carpeta nueva y vacía.

Para quitar el programa:

1. Si has usado [Smoother](#smoother), cierra el juego y pulsa primero **Revertir Cambios**. Si ya no tienes la copia de seguridad, deja que Steam o el lanzador del juego reparen los archivos del juego.
2. Cierra POEFixer y borra su carpeta.

<a name="sign-in"></a>

## Iniciar sesión

El programa se abre con la ventana de inicio de sesión.

- Con clave: pégala en **Introduce la clave de licencia:** y pulsa **Pagado** o la tecla Intro.
- Sin clave: pulsa **Gratis**.

La clave se recuerda después de haber funcionado una vez, y el campo aparece relleno en el siguiente inicio. Si pulsas **Pagado** con el campo vacío, se abre una ventana con **Error de autenticación**: ciérrala y escribe la clave o pulsa **Gratis**.

**Idioma**, **Tema** y **Escala de fuente** también se pueden cambiar en esta ventana. El número de la esquina inferior derecha es la versión del programa; el soporte puede pedírtelo.

Si aparece un mensaje en vez del menú, mira [Problemas al iniciar sesión](#sign-in-problems).

<a name="free-and-paid"></a>

## Gratis, de pago y comercio por paquetes

**Gratis**, sin clave:

- AutoPot, atajos personalizados, AutoCraft, Atlas, Barras de vida, Smoother
- Aspecto visual: vista previa de MTX, ocultar efectos, gráficos, texto y recogida automática
- Plugins: todos los plugins del catálogo se instalan gratis
- Usuario limitado, precios, ajustes y avisos emergentes en el PC
- Templo: el planificador del Templo vaal y sus siguientes jugadas <!-- since 425 -->

Hace falta una clave de pago para:

- Comercio: Live Search, Compra manual, Auto-Almacenar e Intercambio de objetos
- Radar con todo lo que hay en su pestaña: la superposición del mapa, la guía de la campaña, las mecánicas de liga, el planificador de Expedition, los iconos de buffs, los fuegos fatuos y la luz del Wildwood
- Notificaciones en Telegram y Discord

Hay dos tipos de claves:

| Clave | Qué abre |
|---|---|
| La clave normal | Todo lo de las dos listas anteriores. El comercio funciona mientras el juego está abierto en tu PC. |
| La clave con comercio por paquetes | Todo lo de la clave normal, y además [Packages](#packages): comerciar con el juego cerrado. |

Solo necesitas una de ellas. La clave con comercio por paquetes incluye la normal, así que nunca compres las dos. Cada precio de la página de compra es el precio completo de esa clave: no se le suma nada.

Para añadir el comercio por paquetes a una clave normal: inicia sesión con ella, abre **Comercio → Configuración**, elige **Paquetes (Snipe por paquetes)** en **Método de Escaneo** y pulsa **Desbloquear comercio por paquetes**. La página que se abre muestra el precio por los días que le quedan a tu clave. Si dice que hay un pedido de ampliación sin pagar, el enlace de pago está en tu correo.

- Dónde comprar: en poefixer.trade con criptomoneda. Con tarjeta bancaria: en las tiendas en línea Digiseller, Plati y FunPay, o a un Reseller (revendedor) en nuestro servidor de Discord.
- Una misma clave funciona en POE2Fixer y en POE1Fixer. El comercio por paquetes forma parte solo de POE2Fixer. [TradeNode](TradeNode-ES) es una suscripción aparte; ninguna clave lo incluye.
- Una clave no está atada a un ordenador: puedes iniciar sesión con ella en otro PC. Funciona en una sola copia del programa a la vez.
- El tiempo de una clave empieza cuando la usas por primera vez, no cuando la compras.
- Para ver lo que tienes, pasa el ratón por la versión en el extremo derecho de la fila superior: **Versión gratuita**, **Versión de pago** o **Versión de pago + comercio por paquetes**. Con una clave también muestra el tiempo que queda.

Una página que no puedes usar muestra un candado y el motivo:

| Mensaje | Qué hacer |
|---|---|
| **Clave de licencia requerida** | Pulsa **Comprar una clave**, o inicia sesión con la clave que tienes. |
| **El comercio por paquetes es una suscripción aparte** | Pulsa **Desbloquear comercio por paquetes**. Abre una página con el precio por los días que le quedan a tu clave. |
| **Esperando al servidor** | Deja POEFixer abierto. La página vuelve sola. |
| **Temporalmente no disponible** | La función está desactivada por ahora. Inténtalo más tarde; en **Unirse a Discord** están las novedades. |

Qué funciones son gratuitas puede cambiar. Si esta lista y un candado del programa no coinciden, manda el candado.

<a name="what-it-does-not-do"></a>

### Lo que el programa no hace

No hay ninguna función, gratuita ni de pago, que juegue la campaña, suba de nivel a un personaje, limpie mapas o farmee por sí sola. Tú juegas; el programa muestra cosas, pulsa teclas según tus reglas, fabrica y comercia.

Lo que más se acerca: el plugin [Follow Bot](#follow-bot) permite que un segundo personaje te siga, la [guía de la campaña](#campaign-guide) muestra el camino por los actos y la [recogida automática](#auto-loot) recoge objetos.

<a name="sign-in-problems"></a>

## Problemas al iniciar sesión

La ventana nombra el problema y enumera qué probar. Abajo muestra un código de error y la hora. Algunas ventanas tienen un botón **Copiar registro**, que los copia: envía ese texto al soporte. Si no hay ese botón, envía una captura de la ventana. Nunca envíes tu clave en un canal público.

| Mensaje | Qué hacer |
|---|---|
| **El reloj del sistema no está sincronizado** | Pulsa **Abrir ajustes de hora** y elige Sincronizar ahora. Activa el ajuste automático de la hora y de la zona horaria. Si vuelve a ocurrir, comprueba que el servicio de Windows W32Time está en ejecución. |
| **Clave de licencia inválida** | Comprueba que la clave no tenga errores al escribirla. Sin clave, pulsa **Gratis**. |
| **Suscripción caducada** | Pulsa **Renovar**, o entra con **Gratis**. |
| **Clave de licencia congelada** | La clave está en pausa. Pulsa **Contactar con soporte**. |
| **Clave desactivada por el administrador** | Pulsa **Contactar con soporte** y pregunta por qué. |
| **Clave de licencia baneada**, **Dispositivo baneado** | Lee el motivo en la ventana. Pulsa **Contactar con soporte** y añade el texto de **Copiar registro**. |
| **No se puede conectar con el servidor** | Comprueba la conexión a internet. Desactiva la VPN o el proxy. Añade POEFixer a las exclusiones de tu antivirus y de tu cortafuegos. La red de una empresa puede bloquear la conexión. Espera unos minutos y pulsa **Reintentar ahora**. Si solo falla con tu conexión a internet, puede que tu proveedor lo esté bloqueando: mira debajo de la tabla. |
| **Respuesta sospechosa del servidor** | Desactiva la VPN o el proxy, y la opción de tu antivirus que revisa el tráfico cifrado (HTTPS). Si sigue, vuelve a instalar POEFixer desde el sitio oficial. |
| **Discrepancia de protocolo** | Actualiza POEFixer. Si ya tienes la versión más reciente, puede que el servidor esté en mantenimiento: prueba más tarde. |
| **Fallo al obtener el HWID** | Inicia POEFixer como administrador. Reinicia el PC y vuelve a iniciar el programa. Si el error vuelve, inicia el servicio de Windows «Instrumental de administración de Windows» (Windows Management Instrumentation). |
| **Error criptográfico interno** | Reinicia Windows. Comprueba que el servicio de Windows CNG Key Isolation está en ejecución. Si sigue, vuelve a instalar POEFixer. |
| **El servicio está en pausa en este momento** | Espera un rato y vuelve a intentarlo. En nuestro servidor de Discord se dice cuándo vuelve. |
| **La versión gratuita está desactivada en este momento** | Inicia sesión con una clave o inténtalo más tarde. |
| **Error de autenticación** | Comprueba la conexión a internet y vuelve a intentarlo en unos minutos. Si sigue, envía el registro al soporte. |

**No se puede conectar con el servidor** aunque internet funciona: algunos proveedores de internet bloquean la conexión. Entonces pruébalo al revés:

- Activa una VPN, o usa otra conexión, por ejemplo la de tu teléfono.
- Si usas un programa contra ese tipo de bloqueos, desactívalo, inicia POEFixer e inicia sesión, y luego vuelve a activarlo.

**POEFixer se cerró solo la última vez** al iniciar significa que el programa perdió la conexión y no pudo restablecerla, o que el servidor se negó a restablecerla, por ejemplo porque la clave había terminado. Si ahora has iniciado sesión, ya ha pasado. Si ocurre a menudo, comprueba la conexión a internet. **El servidor cerró POEFixer la última vez** dice el motivo, por ejemplo que tu clave se inició en otra copia, y qué hacer.

<a name="menu"></a>

## El menú

Pasa el ratón por los iconos de la fila superior para ver los nombres. La fila muestra dibujos sin texto. De izquierda a derecha:

| Pestaña | Qué contiene |
|---|---|
| **Comercio** | [Búsquedas](#trade), [ajustes de comercio](#trade-settings), [límites de gasto](#spend-limit), [Intercambio de objetos](#currency-exchange) |
| **Configuración** | [Ajustes](#settings) y [Notificaciones](#notifications) |
| **AutoPot** | [Frascos y vida o maná](#auto-pot) |
| **Radar** | [La superposición del mapa](#radar) |
| **Smoother** | [Parches de los archivos del juego](#smoother) |
| **Aspecto visual** | [Vista previa de MTX](#mtx-changer), [efectos](#effect-removal), [gráficos](#game-graphics), [texto](#game-text-editor), [otros cambios visuales y recogida automática](#game-others) |
| **AutoCraft** | [Fabricación](#auto-craft) |
| **Barras de vida** | [Barras de vida](#health-bars) |
| **Atlas** | [Superposición del Atlas](#atlas) |
| **Templo** | [Planificador del Templo vaal](#temple) <!-- since 425 --> |
| **Atajos** | [Atajos del sistema y personalizados](#hotkeys) |
| **Usuario limitado** | [Iniciar el juego con otro usuario de Windows](#launcher) |
| **Plugins** | [Plugins](#plugins) |
| **Depuración** | Solo cuando el soporte lo pida |
| **Registros del Sistema** | [Mensajes del programa](#logs) |

En el extremo derecho están la versión y **Unirse a Discord**. Cuando hay una actualización disponible, la versión es un botón amarillo. Cuando el menú está dentro de la superposición del juego, ahí están también **Minimizar** y **Cerrar aplicación**; la ventana de menú separada tiene en su lugar los botones habituales de Windows.

Al cerrar la ventana del menú se cierra POEFixer. Para solo ocultarla, pulsa Insert o minimízala. El icono junto al reloj de Windows la muestra de nuevo.

Esta guía escribe un recorrido por el menú como **Radar → Objetos**: primero el icono de la fila superior y después la página que hay dentro.

<a name="trade"></a>
<a name="3-trade"></a>
<a name="2-trade"></a>
<a name="2-trade-cookies"></a>
<a name="1-login-trade-browser"></a>

## Comercio

El comercio necesita una clave de pago. La pestaña **Comercio** tiene cuatro páginas: **Enlaces** (tus búsquedas), **Configuración**, **Límite de gasto** e **Intercambio de objetos**.

Elige primero dos cosas en **Comercio → Configuración**:

- **Método de Escaneo** decide cómo se hacen las compras. Elige **Memoria (Modo Usuario)** para comerciar con PoE 2 abierto, o **Paquetes (Snipe por paquetes)** para comerciar con el juego cerrado. Packages necesita una clave con comercio por paquetes.
- **Fuente de datos de comercio** decide cómo vigila POEFixer la web de comercio, mira más abajo.

<a name="trade-data-source"></a>

### ¿Extensión del navegador o Integrado (tls-client)?

Las tres opciones hacen el mismo trabajo: vigilan tus búsquedas y piden el viaje hasta el vendedor. La compra en sí depende del **Método de Escaneo**, no de esta elección.

| Fuente de datos de comercio | Cómo funciona | Qué necesitas |
|---|---|---|
| **Extensión del navegador** | Las búsquedas se ejecutan en tu propio navegador, con la sesión iniciada en la web de comercio | Instalar [Trade Bridge](Trade-Bridge-ES). El navegador se queda abierto. No hay que copiar cookies. |
| **Integrado (tls-client)** | POEFixer habla con la web de comercio por sí mismo. No hace falta navegador | Copiar tu [POESESSID](Trade-Cookies-ES). Copia uno nuevo cuando la web de comercio termine la sesión. |
| **Agente TLS remoto** | Lo mismo desde un servidor Linux tuyo | Un servidor, [el agente](Trade-Bridge-ES#remote-agent) en él y tu POESESSID. POEFixer se queda abierto en tu PC. |

Si una no se conecta, elige otra en **Fuente de datos de comercio** y vuelve a iniciar las búsquedas. Si todavía hay búsquedas en marcha o esperando para reconectarse, el programa pregunta primero: **Desconectar todo y aplicar** las detiene y cambia el ajuste. Pregunta lo mismo cuando cambias el **Método de Escaneo** o el navegador. Ninguna de las tres protege una cuenta de un baneo.

El **Agente TLS remoto** no es el servicio alojado [TradeNode](TradeNode-ES).

<a name="first-search"></a>

### Inicia tu primera búsqueda

No se compra nada hasta que pulsas el botón de reproducir de una búsqueda. Guardar los ajustes no la inicia.

1. Configura [Trade Bridge](Trade-Bridge-ES) o las [cookies de comercio](Trade-Cookies-ES).
2. Abre en tu navegador la [web de comercio oficial de PoE 2](https://pathofexile2.com/trade). Inicia sesión en la cuenta con la que vas a comerciar.
3. Selecciona la liga correcta. Define los filtros del objeto y un precio que estés dispuesto a pagar, y ejecuta la búsqueda.
4. Copia la dirección completa de la búsqueda desde el navegador.
5. En POEFixer, abre **Comercio → Enlaces** y haz clic en **+** encima de las búsquedas. Pega la dirección, ponle a la búsqueda un nombre claro y pulsa **Rastrear URL**. Si POEFixer no puede añadirla, copia otra vez la dirección entera de la página de búsqueda. No tiene que terminar en `/live`. Las direcciones antiguas de búsquedas de Path of Exile 2 en pathofexile.com se cambian solas a la web nueva; las búsquedas de Path of Exile 1 no se aceptan.
6. Pon en el inventario de tu personaje la moneda para las compras. No cuentes con la moneda que está en el alijo. Ten también suficiente oro y espacio libre. POEFixer puede [reponer la moneda](#currency-refill) por ti.
   Si este personaje nunca ha comprado a Ange, cómprale primero un objeto a mano en el juego. Sin eso pueden fallar todas las compras.
7. Con **Memoria (Modo Usuario)**, quédate en tu escondite o en una ciudad. Las búsquedas están en pausa mientras estás en un mapa.
8. Inicia esa búsqueda con su botón de reproducir. Comprueba su estado y los **Registros de comercio**.

Tu personaje debe ser al menos de nivel 25: el sitio de comercio rechaza los niveles inferiores.

Empieza con una búsqueda concreta. Añade más cuando hayas comprobado la primera. La web de comercio permite unas 20 búsquedas en vivo a la vez para una cuenta; una búsqueda por encima de ese número no conecta. Las búsquedas abiertas en tu navegador también cuentan. Ninguna clave sube este límite.

El precio máximo que quieres pagar se pone en la búsqueda de la web de comercio, en los [filtros de moneda](#currency-filters) de la búsqueda en POEFixer, o en ambos. Un [límite de gasto](#spend-limit) es otra cosa: limita la suma de todas las compras.

![Comercio → Enlaces con un grupo de búsquedas y sus búsquedas](https://i.imgur.com/Rpub8NK.png)

<a name="live-search-and-manual-buy"></a>

### Live Search o Compra manual

- Live Search vigila los objetos recién puestos a la venta que coinciden con tu búsqueda.
- **Compra manual** compra de entre los resultados ya disponibles. Usa el carrito que hay junto a una búsqueda, escribe una cantidad de objetos y pulsa **Comprar Cantidad Específica**, o pulsa **Comprar TODO lo Listado**. La cantidad dice cuántas publicaciones intenta comprar como máximo; una que ya no está también cuenta.

Las dos opciones pueden hacer compras automáticamente una vez iniciadas. **Comprar TODO lo Listado** puede comprar muchos objetos, así que revisa primero la búsqueda y la moneda disponible.

Detén una búsqueda con su botón de detener. Cada grupo tiene sus propios botones de iniciar y detener; mira [Grupos, orden, exportar e importar](#trade-groups). Detén las búsquedas en vivo antes de usar Compra manual; deja que Compra manual termine antes de volver a iniciar las búsquedas en vivo.

Si inicias una segunda compra manual mientras hay otra en marcha, espera y empieza sola después de la primera. Si cancelas una compra manual cuando el personaje está con el vendedor, vuelve a casa si **Auto-Escondite (/hideout)** está activado. La tecla de **Detener Operaciones de Comercio** lo detiene todo a la vez, también una compra en curso y el viaje de vuelta.

**La compra manual y el límite de la web de comercio.** La web de comercio limita cuántas peticiones puede hacer tu cuenta. Con **Memoria (Modo Usuario)** y **Extensión del navegador**, una compra manual de 10 hace unas 12: una para buscar, una para leer las publicaciones y una por cada vendedor. Con **Paquetes (Snipe por paquetes)** son unas 2. Para toparte menos con el límite:

- Pon un precio mínimo y uno máximo razonables en la búsqueda de la web de comercio. La compra manual empieza por las publicaciones más baratas, y las rechazadas (vendidas o muy solicitadas) son las que más rápido gastan peticiones, porque enseguida se pregunta al siguiente vendedor.
- Haz una sola compra de 10 en lugar de varias cortas: cada inicio vuelve a buscar.
- Las búsquedas que haces a mano en la web también cuentan, igual que otras herramientas de comercio en la misma cuenta.
- **Activar retraso de susurro**, en las [opciones de la búsqueda](#search-settings), la frena, pero solo después de visitar a un vendedor, no después de un rechazo.
- Con **Extensión del navegador**, **Comprar TODO lo Listado** o una cantidad de 0 busca una y otra vez hasta que canceles la compra.

Si se alcanza el límite, no canceles para empezar de nuevo: la compra manual espera el tiempo que indica la web y normalmente sigue sola.

Cuando algo grave va mal, POEFixer detiene todas las compras y muestra **Trade detenido**: mira [los motivos](#trade-stopped).

Abre los ajustes de una búsqueda para cambiar sus [filtros de moneda](#currency-filters) y [otras opciones](#search-settings). Abre sus registros para ver los resultados de esa búsqueda, o usa el botón del portapapeles encima de las búsquedas para el historial conjunto.

![Registros de comercio con cada intento de compra y su resultado](https://i.imgur.com/pF9GILJ.png)

<a name="search-status"></a>

### Qué significa el estado de una búsqueda

| Estado | Significado |
|---|---|
| **Monitoreando** | La búsqueda está conectada y espera nuevas publicaciones. ¿Encuentra objetos pero no viaja? Mira [abajo](#trade-teleport-limit). |
| **Vinculando...** | Se está conectando, o espera al siguiente intento después de un corte. Si se queda así, mira [abajo](#search-does-not-connect). |
| Espera, con un número de minutos | Con **Extensión del navegador**: las conexiones de esta hora se han agotado, la web de comercio pidió una pausa a tu cuenta o las últimas conexiones fallaron. La búsqueda se conecta sola. Pasa el ratón por el estado para ver cuál de estas cosas es y qué hacer. Mientras tanto no detengas ni inicies las búsquedas: eso gasta más conexiones. Mira [más abajo](#search-does-not-connect). <!-- since 423 --> |
| **Pausado** | Está conectada pero ahora no compra: por ejemplo, estás en un mapa (con **Memoria (Modo Usuario)**), la cuenta no tiene la sesión iniciada (con Packages), has pulsado la tecla de pausa o se ha alcanzado un límite de gasto. |
| **Detenido** | Está apagada. Pulsa su botón de iniciar para ponerla en marcha. Si no puede iniciarse, una ventana dice por qué y qué hacer. |
| **Compra manual** | Está comprando de las publicaciones que ya existen. |
| Wait: con un número de segundos | La web de comercio ha pedido esperar. Sigue sola. |
| **Cloudflare** | La web de comercio quiere una comprobación del navegador. Abre la web o la pestaña fijada de la búsqueda y complétala. |
| **Requiere actualizar** | El grupo tiene una dirección elegida en **Conectar a través de**, y un archivo de la carpeta de tu programa es demasiado antiguo para eso. Actualiza POEFixer, o vuelve a poner **Conectar a través de** en **Automático** e inicia la búsqueda de nuevo. |
| **Duplicada** | La misma búsqueda ya se ejecuta en otro grupo, en otro agente. |
| **Agente no listo** | El [agente remoto](Trade-Bridge-ES#several-agents) de esta búsqueda está desconectado, ha rechazado la clave de emparejamiento o está desactualizado. La búsqueda arranca sola cuando el agente vuelve. |
| **Dirección ausente** | La dirección elegida en **Conectar a través de** ya no existe. Mira [grupos](#trade-groups). |
| **Búsqueda rechazada** por el sitio | Con **Extensión del navegador**: el sitio de comercio cerró esta búsqueda tres veces justo después de conectarse, así que POEFixer la detuvo. Cada intento gasta también las conexiones de tus otras búsquedas. Haz la búsqueda de nuevo en inglés en el sitio de comercio, comprueba que su liga siga activa, pon el enlace nuevo e inicia la búsqueda. |
| **No está en inglés** | El enlace contiene el nombre de un objeto en otro idioma y POEFixer no encontró su nombre en inglés. Mira [más abajo](#search-link-language). |

La fila también cuenta cuántas veces la búsqueda viajó, compró y falló; pasa el ratón por un número para ver qué significa. Los **Registros de comercio** dan el motivo de cada compra.

Si POEFixer muestra **La extensión está activa en dos navegadores. Desactívala en uno de ellos.** encima de las búsquedas: los dos navegadores se quitan la conexión el uno al otro y las búsquedas se cortan una y otra vez. Abre la página de extensiones en uno de los navegadores y desactiva allí Trade Bridge.

<a name="trade-teleport-limit"></a>

### Las búsquedas encuentran objetos, pero no hay teletransporte

Con **Memoria (Modo Usuario)** e **Integrado (tls-client)**, una búsqueda puede mostrar **Monitoreando** y encontrar objetos mientras el personaje no viaja. En ese caso, el límite de la web de comercio para las peticiones de teletransporte está casi agotado, y POEFixer espera (**Activar Límite de Peticiones**). El programa no muestra ningún número para esto. Solo lo ves en la pestaña **Registros del Sistema**, en líneas con `the trade site's rate limit is at 90 %`.

- **Qué cuenta:** cada petición de teletransporte a un vendedor, también las rechazadas, y los teletransportes que pulsas tú en la web de comercio. Encontrar objetos no gasta este límite.
- **Cuánto:** la web de comercio aplica el límite por cuenta. En diciembre de 2026 permitía 15 peticiones en un minuto, 75 en 10 minutos y 300 en una hora. Puede cambiar estos números.
- **Cuánto espera:** normalmente hasta 10 minutos, y hasta una hora más o menos cuando se agota el límite de la hora. Sigue solo.
- **Qué no ayuda:** detener las búsquedas o una dirección IP nueva. Un reinicio tampoco libera el límite. Si la espera dura más de media hora, un solo reinicio aún puede ayudar, porque entonces POEFixer vuelve a preguntar a la web de comercio. No reinicies a menudo: cada inicio conecta otra vez todas las búsquedas, y las conexiones tienen su propio límite.

Para toparte menos con el límite:

1. Desactiva **¡El objeto tiene demanda, teletransportarse de todos modos!** en **Comercio → Configuración → Teletransporte**. Un objeto que ya está comprando otra persona cuesta entonces una petición en lugar de dos.
2. Mira en **Registros de comercio** qué búsquedas fallan más, y hazlas más concretas o desactívalas.
3. Quédate en unos 4 intentos por minuto de media, entre todas las búsquedas.

<a name="search-does-not-connect"></a>

### Una búsqueda se queda en Vinculando

1. Abre la web de comercio en tu navegador e inicia ahí una búsqueda en vivo. Si ahí tampoco funciona, la web de comercio tiene un problema, y lo tiene todo el mundo. Ocurre a menudo por la noche y después de las actualizaciones del juego. POEFixer no puede cambiarlo: espera y vuelve a intentarlo más tarde.
2. Con **Integrado (tls-client)** o **Agente TLS remoto**: vuelve a iniciar sesión en la web de comercio y [copia un POESESSID nuevo](Trade-Cookies-ES#copy).
3. Con **Extensión del navegador**: actualiza la extensión después de cada actualización de POEFixer ([cómo](Trade-Bridge-ES#install)) y deja abiertas sus pestañas fijadas.
4. Detén algunas búsquedas si hay unas 20 en marcha, contando las abiertas en tu navegador.
5. Una búsqueda de una liga que ha terminado no funciona. Vuelve a crearla para la liga en la que juegas.
6. No detengas e inicies la búsqueda una y otra vez. El programa conecta solo; después de un fallo vuelve a intentarlo a intervalos de hasta 5 minutos. Mientras la web de comercio te hace esperar, ninguna búsqueda conecta. La espera puede durar minutos, a veces hasta una hora. Volver a iniciar la búsqueda no acorta la espera. Cuando el sitio de comercio se reinicia, a menudo una vez al día hacia las 03:00 UTC, **Integrado (tls-client)** espera unos 20 minutos y luego se conecta solo.
7. Si sigue sin conectar, [envía el registro al soporte](#logs).

La pestaña que abrió la extensión dice `Failed to load search state. The search is no longer valid.` El sitio no pudo abrir la búsqueda para tu cuenta. Un enlace nuevo rara vez ayuda. Casi siempre este navegador ya no tiene la sesión iniciada en pathofexile2.com, aunque buscar allí siga funcionando: para buscar no hace falta iniciar sesión, pero para abrir una búsqueda guardada y para la búsqueda en vivo sí. Una sesión en el sitio antiguo pathofexile.com no cuenta.

En horas de mucho tráfico, sobre todo por la noche, el mismo mensaje rojo también puede significar que la web de comercio está sobrecargada. Entonces pulsa F5 en esa pestaña, con pausas de unos 20 segundos, hasta que se abra la búsqueda. Si sigue sin abrirse, sigue estos pasos:

1. En el mismo navegador, abre pathofexile2.com, cierra la sesión y vuelve a iniciarla.
2. Pruébalo en el sitio: haz cualquier búsqueda y pulsa F5. Si la búsqueda se abre otra vez sin el mensaje rojo, inicia allí una búsqueda en vivo con el botón del sitio.
3. Si las dos cosas funcionan, cierra la pestaña que abrió POEFixer, detén la búsqueda en POEFixer e iníciala de nuevo.
4. Si el mensaje rojo vuelve tras F5, prueba sin VPN y con las demás extensiones desactivadas. Si solo falla esta búsqueda, hazla de nuevo: es de una liga terminada o el enlace está dañado.

Con **Extensión del navegador**, la pestaña de la búsqueda se abre bien, pero el programa se queda en **Vinculando...**: la extensión solo se conecta unas 15 a 18 veces por hora, todas las búsquedas juntas, para que el sitio de comercio no limite tu cuenta. Iniciar y detener muchas veces, o una búsqueda que no puede conectarse, gastan ese número. Entonces espera, hasta una hora, y se conecta sola. Para empezar de cero, cierra una vez el navegador por completo, con todas sus ventanas, ábrelo de nuevo e inicia las búsquedas una por una.

Desde la versión 423 el programa muestra cuánto falta: la búsqueda dice entonces «Espera» y los minutos que quedan, en lugar de **Vinculando...**. <!-- since 423 -->

<a name="search-link-language"></a>

### Un enlace de búsqueda del sitio en otro idioma

Desde POEFixer 422 puedes usar un enlace del sitio de comercio en cualquiera de sus idiomas. El programa pasa por sí solo al inglés los nombres de objetos del enlace cuando lo añades, lo cambias o lo importas, y también en las búsquedas que ya tienes guardadas. Entonces dice, por ejemplo: `El enlace estaba en ruso. POEFixer usa su versión en inglés.` El nombre, el grupo y los ajustes de la búsqueda se conservan.

A veces no puede: no conoce el nombre, o varios objetos se llaman igual en ese idioma. Entonces lo dice encima de las búsquedas, y la búsqueda muestra **No está en inglés**. Haz el enlace de nuevo con los pasos de abajo. Las palabras que escribiste tú en la búsqueda tampoco se traducen: escríbelas en inglés.

En POEFixer 421 y anteriores no se conecta una búsqueda hecha en el sitio de comercio en un idioma que no sea inglés. Se ve en el enlace: después de `pathofexile2.com` hay una etiqueta corta como `/ru/`, `/de/` o `/br/`. La búsqueda se queda en **Vinculando...** y su pestaña dice `Failed to load search state. The search is no longer valid.` El enlace guarda el nombre del objeto en ese idioma, pero el programa lo abre en el sitio en inglés, que no conoce ese nombre.

1. Abre `https://pathofexile2.com/trade`, sin una etiqueta así en la dirección.
2. Elige el mismo objeto por su nombre en inglés y pon los mismos filtros.
3. Pon el enlace nuevo en el programa y borra la búsqueda antigua.

Bórrala en cualquier caso: una búsqueda que no puede conectarse gasta también los intentos de las demás, unos 15 por hora como mucho. Si otra búsqueda se detuvo por eso, se conecta sola de nuevo en menos de una hora.

<a name="trade-results"></a>

### Por qué no se compró un objeto

La mayoría de las compras fallidas son normales: otro comprador fue más rápido. Los **Registros de comercio** nombran el resultado.

- El personaje no viaja aunque se encontró un objeto: otro comprador pulsó en el mismo momento. El resultado es **Muy solicitado**, **Artículo vendido** o **Teletransporte fallido**. A mano habría pasado lo mismo.
- El personaje viaja pero de vez en cuando no compra: el objeto ya no estaba. No hay nada que arreglar.
- El personaje viaja y nunca compra: mira [más abajo](#travels-but-does-not-buy).

| Resultado | Significado |
|---|---|
| **Éxito** | El objeto se compró. |
| **Compra fallida** | El personaje llegó, pero el objeto no se compró. Normalmente ya no estaba. |
| **Teletransporte fallido** | El personaje no llegó hasta el vendedor. La mayoría de las veces el objeto ya se había vendido. Abre la entrada: muestra la respuesta. Es común con objetos muy buscados y con objetos muy por debajo de su precio habitual. Ningún ajuste cambia eso. Con Packages también puede significar que se perdió la sesión del juego mientras el programa esperaba al vendedor: la entrada lo dice, y el programa vuelve a iniciar sesión solo. |
| **Muy solicitado** | Otro comprador ya está comprando este objeto, o el vendedor no te invitó. Con **Memoria (Modo Usuario)**, **¡El objeto tiene demanda, teletransportarse de todos modos!** lo pide una vez más ([Ajustes de teletransporte](#trade-teleport)). |
| **Otro comprador se adelantó** | Viajaste, pero el objeto se vendió antes de tu compra. |
| **Artículo vendido** | La publicación se vendió o se retiró antes de que pudieras viajar. |
| **Fuera del juego** | La web de comercio dice que tu cuenta no está en el juego. Inicia sesión en la web de comercio con la cuenta en la que está tu personaje. Las compras se detienen hasta que pulses **Reanudar**. |
| **Viaje rechazado** | La web de comercio rechazó el viaje hasta el vendedor, no la búsqueda. Mira si el grupo de la búsqueda tiene el [POESESSID de otra cuenta](Trade-Cookies-ES#group-poesessid) y si tu personaje está en la liga de la búsqueda. Después pulsa **Reanudar**. <!-- since 422 --> |
| «Consulta inválida» (versión 421 y anteriores) | La web de comercio rechazó el viaje hasta el vendedor con HTTP 400 "Invalid query". El programa habla de la búsqueda, pero si está conectada y encuentra objetos, su enlace y su liga suelen estar bien. Con **Memoria (Modo Usuario)**, mira si el grupo de la búsqueda tiene el [POESESSID de otra cuenta](Trade-Cookies-ES#group-poesessid). Después pulsa **Reanudar**. |
| **Demasiadas solicitudes** | La web de comercio ha pedido esperar. Sigue sola. Cuantas más peticiones envías, más te hace esperar la web: de segundos a media hora. Ejecuta menos búsquedas. |
| **No autorizado** | La web de comercio no aceptó tu inicio de sesión. [Copia un POESESSID nuevo](Trade-Cookies-ES#copy), o vuelve a iniciar sesión en el navegador. |
| **Bloqueado** | La web de comercio rechazó la petición, a menudo porque quiere una comprobación del navegador. |
| **Mantenimiento**, **Sitio ocupado** | La web de comercio está caída o sobrecargada. Inténtalo más tarde. |
| **Escondite no aprendido** | Solo en Packages: este tipo de escondite todavía no es compatible, así que el objeto se saltó. |
| **Skipped: Spend Limit** | Se habría superado tu [límite de gasto](#spend-limit). |
| **Desconocido** | La compra se envió, pero su resultado no es seguro. Mira en tu inventario antes de comprar otra vez el mismo objeto. |

<a name="travels-but-does-not-buy"></a>

### Viaja cada vez pero nunca compra

1. Pon la moneda en tu **inventario**, no en el alijo. Es la causa más común. Deja que POEFixer [la reponga](#currency-refill).
2. Comprueba el oro y el espacio libre del inventario. Comerciar también cuesta oro.
3. Si este personaje nunca ha comprado a Ange, cómprale una vez un objeto a mano.
4. Con **Memoria (Modo Usuario)**, mira **Comercio → Configuración**: **Activar Auto-Clic** y **Mantener CTRL al Clicar** deben estar activados. Pon el juego en pantalla completa en ventana y no toques el ratón mientras compra.
5. Hay dos ventanas del juego abiertas: POEFixer trabaja con la que estaba encima cuando se conectó. Cierra la otra o elige la correcta con **Selección manual de proceso** en **Configuración → Configuración**.
6. Haz una prueba con un objeto barato y común por el que nadie tenga prisa. Si se compra, todo funciona y solo pierdes contra compradores más rápidos.

Si el objeto barato tampoco se compra, [envía el registro](#logs) de esa compra al soporte.

<a name="win-more-items"></a>

### Cómo conseguir más objetos

Muchos compradores y bots quieren el mismo objeto barato en el mismo segundo. Nadie puede prometer una proporción de objetos conseguidos, y ningún ajuste los consigue todos. Esto ayuda:

- Mantén la moneda en el inventario con [casillas protegidas y reposición](#currency-refill), para que ninguna compra falle por falta de ella.
- Busca objetos que vigile menos gente. Un objeto muy popular muy por debajo de su precio es el más difícil, y a menudo es solo un cebo.
- Haz búsquedas concretas. Una búsqueda que lo encuentra todo mantiene al personaje ocupado con objetos malos mientras pasa uno bueno.
- Con **Memoria (Modo Usuario)**, activa **¡El objeto tiene demanda, teletransportarse de todos modos!** ([qué hace](#trade-teleport)).
- Con **Memoria (Modo Usuario)**, tu PC tiene que cargar el escondite del vendedor y mover el ratón. [Packages](#packages) no necesita ninguna de las dos cosas, pero necesita una clave con comercio por paquetes.
- Con Packages, elige la [puerta de enlace](#packages-sign-in) más cercana a ti.
- Un [Agente TLS remoto](Trade-Bridge-ES#remote-agent) en un servidor tuyo puede traer antes las publicaciones nuevas si tu propia conexión con la web de comercio es lenta. La compra en el escondite del vendedor no se vuelve más rápida por ello.
- No ejecutes muchas búsquedas a la vez: entonces la web de comercio te hace esperar.

<a name="trade-stopped"></a>

### Trade detenido: los motivos

POEFixer ha detenido todas las compras por seguridad. La línea en **Comercio → Enlaces** nombra el motivo. Arréglalo y pulsa **Reanudar**. Si vuelve el mismo motivo, todavía no está arreglado.

| La línea dice | Qué hacer |
|---|---|
| El alijo está lleno, o ninguna pestaña del alijo aceptaría los objetos | Haz sitio, o añade otra pestaña en las pestañas de destino del alijo. Comprueba los nombres de las pestañas. |
| La moneda para reponer se ha acabado | Pon esa moneda en la pestaña de origen. |
| Los ajustes de auto-almacenar no se pueden aplicar | Escribe al menos una pestaña en las pestañas de destino del alijo, exactamente como está escrita en el juego. Con **Memoria (Modo Usuario)**, las pestañas también deben estar en la parte visible de la lista: muévelas más arriba en el alijo. |
| La mochila no tiene espacio y Auto-Almacenar está desactivado | Libera el inventario, o activa **Auto-Almacenar**. |
| La sesión de la web de comercio es de otra cuenta, o el juego no está en ejecución | Inicia sesión en la web de comercio con la cuenta que juega, y entra en el juego. |
| La web de comercio rechazó el viaje hasta el vendedor | Con **Memoria (Modo Usuario)**, borra el POESESSID del grupo de la búsqueda si es de [otra cuenta](Trade-Cookies-ES#group-poesessid). Comprueba que tu personaje esté en la liga de la búsqueda. Si la búsqueda sigue en **Pausado** después de **Reanudar**, detenla y vuelve a iniciarla. <!-- since 422 --> |
| La web de comercio rechazó la consulta de búsqueda (versión 421 y anteriores) | Se trata del viaje hasta el vendedor. Si la búsqueda está conectada y encuentra objetos, su enlace y su liga suelen estar bien. Con **Memoria (Modo Usuario)**, borra el POESESSID del grupo de la búsqueda si es de [otra cuenta](Trade-Cookies-ES#group-poesessid). Si la búsqueda sigue en **Pausado** después de **Reanudar**, detenla y vuelve a iniciarla. |
| Oro por debajo del mínimo | Consigue oro y vuelve a iniciar sesión en Packages. |
| Un objeto se quedó en el cursor, o un objeto que estorba está atascado en la ranura de la moneda | Guarda el objeto en el juego. |
| El reinicio de sesión automático seguía fallando | Inicia el juego y entra con tu personaje. |
| Desconexión de emergencia de AutoPot | Entra en el juego cuando sea seguro. |
| El proceso del juego ha cambiado | Has elegido otra ventana del juego. Pulsa **Reanudar**. |

Con cualquier otro texto, [envía el registro](#logs) al soporte.

<a name="currency-filters"></a>

### Filtros de moneda

El botón del engranaje de una búsqueda abre **Configuración de Búsqueda**. Sus **Filtros de Ganancia** tienen una fila por moneda:

1. Haz clic en **Añadir moneda** y elige la moneda en la lista de la fila. La lista muestra todas las monedas en las que el juego pone precio a los objetos, con su icono. No se ofrece una moneda que ya usa otra fila.
2. Define **Mín** y **Máx**: el precio más bajo y el más alto que pagarás en esa moneda. 0 significa sin límite.
3. Marca **Aplicar** para usar la fila. El botón × quita la fila.

Mientras haya alguna fila marcada, la búsqueda solo compra objetos con precio en una moneda marcada y dentro del rango de esa fila. Sin ninguna fila marcada, compra a cualquier precio. Una búsqueda puede tener hasta 8 filas de moneda.

El filtro no retrasa el viaje al vendedor: el precio llega con la oferta, que el programa lee en cualquier caso. Pero una oferta que el filtro rechaza también hay que leerla antes, así que pon tu límite de precio también en la búsqueda del sitio de comercio.

![Ventana Configuración de Búsqueda con los Filtros de Ganancia](https://i.imgur.com/FVWuORs.png)

<a name="search-settings"></a>

### Opciones de una búsqueda

El botón del engranaje de una búsqueda abre **Configuración de Búsqueda**. Además de los filtros de moneda tiene:

- **Auto-Reconexión**: la búsqueda se conecta otra vez sola cuando se corta su conexión con el sitio de comercio, dure lo que dure el fallo. Con **Integrado (tls-client)** y esto desactivado, la búsqueda termina cuando se corta su conexión.
- **Activar notificaciones**: una ventana emergente para esta búsqueda. Con **Memoria (Modo Usuario)** aparece cuando la búsqueda encuentra un objeto al que viajar; con **Paquetes (Snipe por paquetes)**, solo después de que se confirme una compra. Las ventanas emergentes necesitan además **Habilitar notificaciones de escritorio** en [Notificaciones](#notifications).
- **Activar retraso de susurro** y **Retraso (ms):** (1-10000, desactivado de forma predeterminada): cuánto esperar después de los objetos de un vendedor antes de ocuparse de los siguientes. La compra manual también lo usa. Después de un viaje rechazado no hay espera; con **Paquetes (Snipe por paquetes)** solo la hay después de un objeto comprado.

Pulsa **Guardar y Cerrar**. El engranaje junto a **Configuración del grupo** es otra cosa: pertenece al [grupo](#trade-groups). Otro enlace para una búsqueda en marcha vale al momento: la búsqueda se reconecta con él.

<a name="trade-groups"></a>

### Grupos, orden, exportar e importar

- Crea un grupo con el botón de la carpeta con un signo más que hay encima de las búsquedas. Un grupo nuevo se añade al final y conserva su sitio; un grupo sin búsquedas se queda hasta que lo borres.
- Arrastra una búsqueda por el tirador punteado que hay antes de su nombre: suéltala sobre otra búsqueda para colocarla ahí, o sobre la cabecera de un grupo para moverla a ese grupo, también cuando el grupo está plegado o vacío. Para sacar una búsqueda de su grupo, suéltala sobre la cabecera **Desagrupados** al final; si no hay ninguna búsqueda sin grupo, mientras arrastras aparece ahí una franja para ello. Arrastra un grupo por el tirador que hay antes de su cabecera para cambiar el orden de los grupos. El orden se guarda.
- El botón de los controles deslizantes de un grupo (**Configuración del grupo**) le cambia el nombre, lo copia al portapapeles con **Exportar grupo**, o lo quita con **Eliminar el grupo y sus búsquedas**: pulsa ese botón dos veces; tras la primera pulsación muestra cuántas búsquedas se van a borrar. Las búsquedas en marcha del grupo se detienen antes. Un nombre que ya tiene otro grupo se rechaza. Con **Integrado (tls-client)** y **Agente TLS remoto**, **Configuración del grupo** contiene además el **POESESSID** propio del grupo; mira [POESESSID de grupo](Trade-Cookies-ES#group-poesessid). Con **Memoria (Modo Usuario)** tiene que ser el POESESSID de la cuenta que compra. Con varios Agentes TLS remotos, en **Configuración del grupo** también se elige el **Agente** del grupo; mira [Varios agentes](Trade-Bridge-ES#several-agents). Con **Integrado (tls-client)**, **Conectar a través de** en **Configuración del grupo** elige una dirección de este PC para las búsquedas en vivo y las consultas de publicaciones del grupo (útil con varias conexiones de red o una segunda IP); las compras usan siempre la conexión habitual. Si esa dirección desaparece, las búsquedas del grupo se detienen y muestran **Dirección ausente** en vez de usar otra dirección.
- El botón de exportar que hay encima de las búsquedas (**Exportar todos los grupos y búsquedas**) copia al portapapeles todos los grupos y búsquedas. El botón de importar (**Importar búsquedas**) abre un cuadro: pega ahí ese texto (Ctrl+V o **Pegar desde el portapapeles**), revisa la vista previa de los grupos, las búsquedas que se añadirán y las entradas omitidas, y pulsa **Importar**.
- Importar añade a lo que ya tienes: un grupo con el mismo nombre recibe las búsquedas nuevas, los grupos nuevos van al final, y se omiten las búsquedas que ya tienes y las direcciones que no son búsquedas de comercio de PoE 2. Las búsquedas importadas no se inician. El POESESSID, el estado de ejecución y las estadísticas nunca forman parte del texto. El panel de TradeNode importa el mismo texto, pero solo sus direcciones de pathofexile2.com (también se aceptan las antiguas de www.pathofexile.com). El cuadro de importación admite texto pegado: para traer un archivo guardado por el panel de TradeNode, ábrelo en un editor de texto y copia su contenido.
- Haz clic derecho sobre el nombre de una búsqueda y elige un grupo en **Mover al grupo** para moverla sin arrastrar.

<a name="auto-stash"></a>

### Guardar las compras automáticamente

No necesitas esto para comprar. Con la opción desactivada, el personaje compra y vuelve a casa hasta que el inventario está lleno.

1. Abre **Comercio → Configuración** y activa **Auto-Almacenar**. De forma predeterminada está desactivado. Detén antes tus búsquedas: no se puede cambiar mientras están en marcha.
2. En **Depositar en**, elige tu cofre propio o el cofre del gremio.
3. En Pestañas de cofre objetivo, añade los nombres de las pestañas en el orden en que quieres que se usen. Escribe siempre al menos una: con la lista vacía, Packages detiene el comercio salvo que esté elegido **Usar cualquier pestaña 12x12/24x24 libre**, y para el cofre del gremio siempre necesita un nombre.
4. **Guardar cuando inventario >** define cuánto puede llenarse el inventario antes de que el personaje vaya al alijo (70 % de forma predeterminada). Las casillas protegidas no se cuentan.
5. En Ranuras de inventario protegidas, haz clic en las casillas que hay que conservar. Los objetos de las casillas protegidas nunca se depositan.
6. Para que además se reponga moneda, mira [Reponer moneda](#currency-refill).
7. En **Cuando las pestañas objetivo están llenas:**, elige **Detener el comercio y notificar** o **Usar cualquier pestaña 12x12/24x24 libre**.

Para desactivarlo, desmarca **Auto-Almacenar**.

Depositar y reponer pueden usar cofres distintos, y cada cofre tiene su propia lista de pestañas. Algunas casillas a la derecha del inventario quedan siempre libres para las compras nuevas y no se pueden proteger. Hasta la versión 427 son las cuatro columnas más a la derecha, así que puedes proteger hasta 40 casillas. Con muchas casillas protegidas puede que un objeto grande no encuentre sitio, y POEFixer lo dice.

![Comercio → Configuración con Auto-Almacenar, casillas protegidas del inventario y reposición de moneda](https://i.imgur.com/GdIktzq.png)

Funciona con los dos métodos de escaneo. Lo que tiene que cumplirse para comerciar a través de la ventana del juego:

- El alijo está en tu escondite y se puede llegar a él. Para el cofre del gremio, colócalo también ahí.
- La lista de pestañas del alijo está visible, y tus pestañas de destino no están dentro de carpetas. Tienen que estar en su parte visible. Si ahí no se encuentra ninguna de las pestañas que escribiste, no se mueve nada y el comercio se detiene con un aviso, salvo que esté elegido **Usar cualquier pestaña 12x12/24x24 libre**.
- **Tecla de movimiento:** (T de forma predeterminada) es la tecla que usas en el juego para moverte, y el tipo de control del juego es Click to Move. En el juego, pon «Método de entrada» en «Haz clic para moverte» (Click to Move): [cómo se hace](#click-to-move). Tiene que ser una tecla del teclado: si en el juego te mueves con un botón del ratón, asigna en el juego una segunda tecla para moverte.

Una pestaña cuenta como llena al llegar al **Umbral de alijo lleno** (90 % de forma predeterminada). Con Packages está en la misma página. Con **Memoria (Modo Usuario)** está detrás de **Ajustes avanzados...**, junto con los tiempos para conexiones lentas, por ejemplo **Retraso al abrir alijo (ms)**. Déjalos como están salvo que fallen los depósitos.

Si un depósito se detiene, comprueba los nombres de las pestañas, el espacio libre y el acceso a ese cofre.

<a name="click-to-move"></a>

### Pon el juego en «Haz clic para moverte» (Click to Move)

Siempre que POEFixer mueve a tu personaje, el propio juego tiene que estar en «Haz clic para moverte» (Click to Move). Vale para el camino al alijo ([Auto-Stash](#auto-stash) y [reponer moneda](#currency-refill) con **Memoria (Modo Usuario)**), al PNJ del [intercambio de objetos](#currency-exchange) y para [Follow Bot](#follow-bot). Con «WASD» el personaje se queda donde está, y el alijo o el intercambio no se abre.

1. En el juego abre «Opciones» → «Entrada».
2. Pon «Método de entrada» en «Haz clic para moverte».
3. Cierra las opciones e inicia la función de nuevo.

Comerciar con **Paquetes (Snipe por paquetes)** no lo necesita: ahí no se hace clic en nada en la ventana del juego.

<a name="currency-refill"></a>

### Reponer moneda desde el alijo

POEFixer puede mantener moneda en el inventario y coger montones nuevos del alijo. Nunca coge moneda para una casilla que no hayas configurado.

1. En **Comercio → Configuración**, activa **Auto-Almacenar**.
2. En Ranuras de inventario protegidas, haz clic en una casilla. Se pone verde: está protegida.
3. Haz clic derecho en esa casilla y elige la moneda. Para una que no esté en la lista, usa **Otra moneda** y escribe su nombre exacto en inglés.
4. Con **Paquetes (Snipe por paquetes)**, define en la ventana **Cantidad de moneda en la pila** por debajo de qué número se rellena el montón. 0 rellena la casilla solo cuando está vacía.
5. En **Reponer moneda desde**, elige **Cofre propio** o **Cofre del gremio**.
6. En Pestañas de origen de moneda, escribe el nombre de la pestaña que guarda la moneda y pulsa **Añadir**. La pestaña de monedas también sirve. Sin una pestaña de origen no se repone nada.

Cuándo repone:

- Con **Memoria (Modo Usuario)**: cuando todas las casillas de una moneda están vacías. Una casilla que todavía tiene un solo orbe basta para esperar.
- Con Packages: cuando una casilla está vacía o tiene menos de la cantidad que definiste.

Si no repone, comprueba:

- El nombre de la pestaña está escrito exactamente como en el juego, y está en la lista del cofre correcto. Tu cofre propio y el del gremio tienen listas separadas.
- La pestaña de origen contiene de verdad esa moneda. Si no, verás **Moneda no encontrada en el alijo**, o el comercio se detiene porque se ha acabado la moneda.
- Con **Memoria (Modo Usuario)**, la lista de todas las pestañas está abierta a un lado del alijo y la pestaña de origen no está dentro de una carpeta.
- Si la fuente es el alijo del clan, tu rango del clan permite coger objetos de esa pestaña. Con Packages, una pestaña que no da nada se deja fuera durante algunas visitas: corrige el rango o escribe otra pestaña.

<a name="spend-limit"></a>
<a name="4-spend-limit"></a>

### Limitar el gasto

1. Abre **Comercio → Límite de gasto** y pulsa **Agregar límite**.
2. Elige la **Moneda** y la **Cantidad límite**. La cantidad debe ser mayor que 0.
3. En **Aplicar a enlaces**, marca las búsquedas. Sin ninguna marcada, el límite se aplica a todas.
4. Pulsa **Guardar**.

**Progreso** muestra cuánto se ha gastado. Cuando una compra fuera a superar el límite, la búsqueda se pone en pausa, y un contador lleno muestra **ALCANZADO**. Para seguir, restablece o sube el límite, y luego detén la búsqueda e iníciala otra vez. Los botones de una fila editan, restablecen o borran ese límite; **Restablecer todo** pone a cero todos los contadores. Los contadores también empiezan de cero después de reiniciar POEFixer. Si cambias la moneda de un límite, su contador vuelve a empezar en cero. **Límites por enlace** muestra para cada búsqueda el límite que la detiene primero, y los demás entre paréntesis.

Conviene saber:

- Un límite cuenta una sola moneda. Con un límite para orbes exaltados, un objeto por orbes divinos se compra igualmente. Añade un límite para cada moneda que lleves.
- No es un precio máximo para un objeto. Para eso, usa los [filtros de moneda](#currency-filters) de la búsqueda.
- Con **Memoria (Modo Usuario)** y en Compra manual, el objeto que superaría el límite no se compra. Con Packages, un último objeto puede pasarse del límite antes de que la búsqueda se pause: deja margen para él.

[Volver al índice](#contents)

<a name="currency-exchange"></a>

### Comerciar en el Intercambio de objetos

Abre **Comercio → Intercambio de objetos**. POEFixer coloca por sí solo órdenes de compra y de venta en el Intercambio de objetos del juego (el Currency Exchange), entre compras o por su cuenta, recoge lo que ha terminado y lo guarda en el alijo.

El Intercambio de objetos funciona con Memoria y con Packages. Con Memoria hace clic en la ventana real del intercambio, así que espera hasta que el personaje esté en un escondite, el juego sea la ventana activa y no hayas tocado el ratón ni el teclado durante 10 segundos, y se aparta ante cualquier compra; la página dice a qué está esperando. Con una clave sin comercio por paquetes, la página está bloqueada mientras esté seleccionado Packages. El personaje debe estar en un escondite con un PNJ de Currency Exchange. En el juego, pon «Método de entrada» en «Haz clic para moverte» (Click to Move): [cómo se hace](#click-to-move). En Memoria, el juego también tiene que usar ratón y teclado, no la interfaz de mando.

1. Abre **Reglas** y pulsa **Añadir regla**. Elige **Venta**, **Compra** o **Reventa**, el objeto, a cambio de qué lo comercias y la cantidad.
2. Define el precio: un **Precio exacto** o un **Porcentaje del mercado**. Una regla de Reventa primero compra y después vende lo que recibió, con el margen que definas. El margen es lo mínimo que pide: si el mercado ha subido, pide más.
3. Opcional: **Por día** limita cuánto comercia la regla en un día; la última orden del día solo toma lo que queda. En **Cuándo**, añade franjas horarias con sus días y horas. Una franja puede tener su propio precio y, con un precio según el mercado, también sus propios precios mínimo y máximo. Una regla que cierra su orden al final de una franja no coloca nada en sus últimos 15 minutos (menos si la franja dura menos de una hora).
4. La línea de debajo del editor muestra la orden que colocará la regla, o qué está mal en ella. Pulsa **Guardar**.
5. Con **Iniciar junto con el comercio** activado, el intercambio funciona siempre que funcione el comercio, mientras haya alguna regla activada. Pulsa **Iniciar sin comercio** para ejecutarlo solo.

Puede haber 30 reglas, con hasta 4 franjas horarias cada una.

La página **Opciones**:

- **Revisar el mercado** lee los precios del mercado para las reglas con **Porcentaje del mercado**, cada 5 minutos de forma predeterminada (**Intervalo, minutos**).
- **Reserva de oro** (100 000 de forma predeterminada) y **Límite diario de oro** retienen oro. **Espacios libres a mantener** deja huecos de órdenes para ti.
- **Gastar moneda de casillas protegidas**: desactivado, una regla cuya moneda está en una casilla protegida espera mientras funciona el comercio.
- **Republicar si el mercado se mueve** cierra una orden y la vuelve a colocar al nuevo precio; cada cierre pierde la comisión en oro de la orden. **Movimiento del mercado, %** y **Republicaciones al día** lo limitan.
- **Recoger las órdenes terminadas automáticamente** trae las órdenes terminadas al inventario. **Incluir órdenes puestas a mano** recoge también tus propias órdenes. Un Flip necesita la recogida automática: solo vende lo que se ha recogido.
- **Guardar justo después de recoger** termina cada recogida con una visita al alijo; las compras esperan mientras tanto. Debajo está la lista de pestañas del alijo.

Las órdenes nunca dejan el oro por debajo de tu reserva ni del mínimo de comercio más 50 000. Una pestaña del alijo llena genera una notificación y la siguiente pestaña toma el relevo. Con poco espacio libre, el intercambio recoge en varios viajes y no toca las casillas protegidas.

**Órdenes** muestra cada orden con lo que lleva completado y un botón Close o Collect; **Recoger todo** recoge todas las terminadas. Al cerrar una orden se pierde su comisión en oro. **Horario** muestra la semana de un vistazo, e **Historial** muestra lo que ha pasado, con los totales del día y de la semana. Para elegir qué eventos del intercambio te avisan, abre **Configuración → Notificaciones**.

Mientras el intercambio espera, la página dice la causa y a menudo la hora del siguiente intento. Un corte breve de la conexión, un mercado lento o un clic fallido no te piden nada: sigue solo. En estos casos puedes hacer algo:

| La página o la regla dice | Qué hacer |
|---|---|
| **Cerraste su orden** | Cerraste la orden aquí o en el juego. No se coloca otra vez, porque eso cuesta la comisión en oro por segunda vez. Edita la regla, o desactívala y vuelve a activarla, y seguirá. |
| **Su orden terminó sin verse** | La orden se cerró o se recogió fuera del programa. Vende tú lo que compró y luego desactiva y activa la regla: empieza otra vez con una compra. |
| **Compra más por orden** | La cantidad es tan pequeña que la venta tendría que pedir mucho más que tu margen. Sube la cantidad. |
| **Sus objetos esperan a ser recogidos** | Recógelos en **Órdenes**, o activa **Recoger las órdenes terminadas automáticamente**. |
| **Espera tu orden abierta en este par** | Cierra o recoge esa orden. |
| **Su horario está por terminar** | Nada: la regla sigue en su próxima franja. |
| **Sin PNJ de intercambio en la guarida** | Coloca ese PNJ en tu escondite. Después sigue solo. |
| No se pudo guardar el archivo de estado | Libera espacio en el disco, comprueba que la carpeta del programa no sea de solo lectura y que tu antivirus no bloquee POEFixer. Sigue solo. |
| El intercambio se detuvo por un error del programa | Pulsa **Iniciar** otra vez. Si vuelve a detenerse, [envía el registro](#logs). |

<a name="trade-settings"></a>

### Todos los ajustes de Comercio → Configuración

**Comercio → Configuración** se abre con cualquier licencia. Algunos ajustes están bloqueados mientras hay una búsqueda o una compra en marcha: deténla primero.

| Grupo | Qué hace | Más |
|---|---|---|
| **Método de Escaneo** | **Memoria (Modo Usuario)** o **Paquetes (Snipe por paquetes)** | [Comercio](#trade), [Packages](#packages) |
| **Auto-Almacenar** | Guarda las compras en el alijo y repone moneda | [Auto-Almacenar](#auto-stash) |
| **Fuente de datos de comercio** | Cómo llega POEFixer a la web de comercio | [Trade Bridge](Trade-Bridge-ES), [Cookies de comercio](Trade-Cookies-ES) |
| **Controles de Automatización** | Cómo compra en casa del vendedor | más abajo |
| **Teletransporte** | Qué pasa cuando otra persona está comprando el objeto | [Ajustes de teletransporte](#trade-teleport) |
| **Recuperación AFK**, **Reconexión automática** | Qué pasa después de una desconexión | [Volver después de una desconexión](#trade-recovery) |

**Controles de Automatización** con **Memoria (Modo Usuario)**:

- **Activar Auto-Clic** (activado de forma predeterminada): POEFixer hace clic en el objeto por ti. Desactivado, solo te avisa y nunca mueve el ratón; viajas y haces clic tú. Entonces un objeto solo cuenta como comprado si haces Ctrl+clic en él en el juego.
- **Cantidad de Clics** (1-10, predeterminado 5): el máximo de clics para una compra. Para en cuanto el objeto está en tu inventario. Con varios objetos de un vendedor, cada uno cuenta como comprado solo cuando ha llegado a tu mochila.
- **Tiempo de Espera de Búsqueda (seg)** (1-60, predeterminado 11): cuánto tiempo buscar el objeto en el escondite del vendedor. La pantalla de carga no cuenta.
- **Mantener CTRL al Clicar** (activado de forma predeterminada): déjalo activado. Sin él no se compra nada.

En los dos métodos de escaneo:

- **Activar Límite de Peticiones** (activado de forma predeterminada): POEFixer hace una pausa antes de alcanzar el límite de peticiones de la web de comercio. Desactivado, la web puede bloquear tu dirección durante un tiempo. Con **Extensión del navegador** no frena nada por adelantado; ahí, un tiempo de espera que indica la web de comercio detiene todas las búsquedas y la compra manual hasta que termina, pongas lo que pongas aquí. Cómo necesitar menos peticiones: [Compra manual](#live-search-and-manual-buy), [Live Search](#trade-teleport-limit).
- **Auto-Escondite (/hideout)** (activado de forma predeterminada): el personaje vuelve a tu escondite después de las compras. Desactivado, vuelve a casa igualmente cuando [Auto-Almacenar](#auto-stash) tiene que hacer sitio.

**Compra por paquetes** con **Paquetes (Snipe por paquetes)**:

- **Tiempo de compra en el vendedor** (3-60 segundos, predeterminado 10): cuánto puede durar una compra después de que el personaje haya entrado en el escondite del vendedor. Un objeto que ya no está termina la visita enseguida.

<a name="trade-teleport"></a>

### Ajustes de teletransporte

**Forzar teletransporte** ya no existe con **Memoria (Modo Usuario)**: la web de comercio ya no acepta una primera petición forzada. Allí usa en su lugar **¡El objeto tiene demanda, teletransportarse de todos modos!**. **Forzar teletransporte** sigue estando con **Paquetes (Snipe por paquetes)**.

Estos ajustes están en **Comercio → Configuración → Teletransporte**. Importan cuando otro comprador ya está comprando el mismo objeto. Cuál ves depende del método de escaneo.

**¡El objeto tiene demanda, teletransportarse de todos modos!** (solo Memoria (Modo Usuario), desactivado de forma predeterminada): cuando la web de comercio responde que el objeto está muy solicitado, POEFixer envía la petición una vez más, como al pulsar "Teleport anyway?" en la web. El otro comprador puede seguir siendo más rápido.

**Forzar teletransporte** (solo Paquetes (Snipe por paquetes), desactivado de forma predeterminada):

- Desactivado: primero se envía una petición de viaje normal. Solo si el juego responde que otro comprador ya está comprando el objeto, el programa la envía una vez más, esta vez forzada.
- Activado: la petición forzada se envía directamente.

Cuando marcas la casilla, el programa muestra esta advertencia y te pide pulsar **Activar de todos modos** o **Cancelar**:

> ¡RIESGO DE BANEO MUY ALTO! Forzar el teletransporte puede resultar en un baneo permanente de la cuenta sin posibilidad de recuperación. Úsalo bajo tu propio riesgo. Un viaje exitoso no garantiza que el objeto siga disponible.

Para desactivarlo, desmarca la casilla. Funciona enseguida. La elección se conserva después de reiniciar.

<a name="trade-recovery"></a>

### Volver después de una desconexión

**Recuperación AFK** se muestra con **Memoria (Modo Usuario)**. Funciona mientras el comercio está en marcha.

- **Inicio de sesión automático** (activado de forma predeterminada): tras una expulsión al lobby o una pantalla de carga que se cuelga, POEFixer pulsa Log In y Play en el juego y sigue comerciando. Desactivado, el comercio se pone en pausa hasta que inicies sesión tú. Para eso, un juego minimizado vuelve al primer plano.
- **Tiempo de espera de desconexión por carga colgada** (10-300 segundos, predeterminado 120): cuánto puede durar una pantalla de carga antes de que POEFixer desconecte el juego e inicie sesión de nuevo. Un valor demasiado bajo corta cargas lentas pero normales.

Si el juego se cierra, el comercio se pone en pausa y se cancela una Compra manual en cola. Si la **Desconexión auto** de AutoPot te llevó al lobby, POEFixer no vuelve a iniciar sesión: el comercio se detiene hasta que pulses **Reanudar**.

**Reconexión automática** se muestra con **Paquetes (Snipe por paquetes)**.

- **Reconectar automáticamente** (activado de forma predeterminada): cuando se cae la sesión de la cuenta, POEFixer vuelve a iniciar sesión y sigue comerciando.
- **Intentos por caída** (1-10, predeterminado 3), **Espera antes de cada intento** (3-120 segundos, predeterminado 10).
- **Tiempo de espera por paso**: cuánto puede durar un paso del inicio de sesión. Súbelo con una conexión lenta.
- **Renovar la instancia del escondite (tras iniciar sesión y cada hora)**: mira [Mantener el comercio en marcha](#packages-keep-running).

[Volver al índice](#contents)

<a name="packages"></a>

## Packages: comerciar con el juego cerrado

Packages inicia la sesión de tu personaje desde POEFixer. Puedes cerrar el juego, y ni siquiera tiene que estar instalado en ese ordenador, pero POEFixer tiene que seguir en ejecución. Si usas Trade Bridge, deja también el navegador abierto.

Necesita una clave con comercio por paquetes. Sin ella, en lugar del inicio de sesión hay un candado con **Desbloquear comercio por paquetes** ([licencias](#free-and-paid)).

<a name="packages-questions"></a>

### Packages: una segunda cuenta, un servidor, qué ven los demás

- **¿Puedo jugar con otra cuenta en el mismo ordenador mientras tanto?** Sí. Inicia el juego y entra con la otra cuenta. Solo la cuenta que comercia no puede estar en el juego al mismo tiempo: si inicias sesión con ella allí, termina la sesión de comercio.
- **¿Pueden dos cuentas comerciar con Packages a la vez?** No en una sola copia del programa. Necesitas una segunda copia en su propia carpeta y una segunda clave con comercio por paquetes.
- **¿Funciona en un servidor alquilado (VPS)?** Sí, en uno con Windows. No hace falta que el juego esté instalado allí. Activa **No buscar el juego** en **Configuración → Configuración**.
- **¿Puede estar mi ordenador apagado?** No, POEFixer tiene que estar en ejecución. Comerciar con el ordenador apagado es [TradeNode](TradeNode-ES), una suscripción aparte.
- **¿Puedo iniciar sesión a través de Steam?** No. Packages necesita el correo y la contraseña de la cuenta del juego.
- **La sesión terminó y el mensaje dice que la firma del terreno de la zona "has never been learned". ¿Y ahora qué?** El personaje está en un lugar al que el programa no puede entrar. Inicia el juego normalmente, lleva el personaje a su propio escondite, sal del juego e inicia sesión otra vez en **Paquetes (Snipe por paquetes)**.
- **¿Dónde está mi personaje?** Está conectado y espera en su escondite. Viaja a los vendedores y vuelve. No hay ninguna ventana del juego que mirar; los **Registros de comercio** muestran lo que hace.
- **¿Es seguro?** Ninguna forma de comercio automático está a salvo de un baneo, esta incluida. No uses una cuenta que no puedas permitirte perder.

<a name="packages-sign-in"></a>

### Iniciar sesión en Packages

1. Detén las búsquedas activas y abre **Comercio → Configuración**.
2. Elige **Paquetes (Snipe por paquetes)** como método de escaneo.
3. Escribe el **Correo de la cuenta** y la **Contraseña**. Usa la cuenta del juego que coincide con tu sesión de la web de comercio. Deja **Personaje** vacío para elegirlo después en una lista.
4. Marca **Recordar en este equipo** si quieres que POEFixer guarde los datos. Se guardan cifrados en este PC; sin la marca no se guarda nada.
5. Pulsa **Iniciar sesión**. Si te lo pide, escribe en **Código** el código que te llega por correo y pulsa **Enviar**. El código tiene 10 caracteres, 0-9 y a-f. Si uno se rechaza, llega otro por correo: escribe el más reciente.
6. Si aparece la lista de personajes, elige el tuyo con **Jugar**.
7. Espera a ver **personaje conectado - listo para comerciar** y entonces inicia una búsqueda en **Comercio → Enlaces**.

Tu conexión con la web de comercio sigue siendo necesaria. Iniciar sesión en Packages no sustituye a [Trade Bridge](Trade-Bridge-ES) ni a las [cookies de comercio](Trade-Cookies-ES).

Solo una sesión de juego puede usar la cuenta a la vez. Antes de jugar con esa cuenta en el cliente normal del juego, detén el comercio y pulsa **Desconectar**.

Si se rechaza el inicio de sesión, la línea dice «sign-in refused» con un número y el motivo. No se aceptó el correo o la contraseña: escribe los dos otra vez. El juego se actualizó: tu cuenta está bien, actualiza POEFixer o inténtalo más tarde.

El botón **Configuración** que está junto a **Desconectar** abre la lista de puertas de enlace, los servidores del juego que puede usar el inicio de sesión. Cuanto más cerca de ti esté la puerta de enlace, mejor. **Aprender del registro del cliente** añade las puertas de enlace que ha usado tu juego; antes hay que definir la ruta del juego en **Usuario limitado**. Si la cuenta tiene la sesión iniciada cuando eliges otra puerta de enlace, POEFixer pregunta primero, luego desconecta e inicia sesión de nuevo a través de la nueva. Tu elección se conserva después de un reinicio.

<a name="packages-keep-running"></a>

### Mantener el comercio en marcha

- **Reconectar automáticamente**, en **Reconexión automática**, vuelve a iniciar sesión tras perder la conexión ([detalles](#trade-recovery)). Si se pide un código por correo o elegir personaje, sigue haciendo falta tu atención.
- **Renovar la instancia del escondite (tras iniciar sesión y cada hora)** (en **Reconexión automática**, activado de forma predeterminada): después de cada inicio de sesión, el personaje pasa una vez a una instancia nueva de su propio escondite antes de comprar nada, para que las compras salgan de un servidor del juego cercano a la puerta de enlace del inicio de sesión. Después, una vez por hora mientras el personaje espera en su escondite, vuelve a pasar a una copia nueva del escondite, hasta que la copia esté en otro servidor del juego (como mucho 10 intentos). La renovación de cada hora espera a un momento tranquilo y nunca manda al personaje a casa para hacerla. Mientras tanto, las búsquedas en vivo se pausan y las compras esperan unos segundos. Un personaje que inicia sesión fuera de su escondite se queda donde está.
- **Oro mínimo** (50 000 de forma predeterminada) detiene y desconecta el comercio por paquetes cuando el oro del personaje está por debajo. El campo se muestra en **Comercio → Configuración** mientras **Auto-Almacenar** está activado. Repón el oro del personaje antes de iniciar sesión otra vez.
- Una línea que habla de esperar el saldo de oro significa que POEFixer está esperando el saldo actual. Déjalo terminar; no significa que el oro sea cero.
- [Auto-Almacenar](#auto-stash) y la reposición de moneda funcionan sin la ventana del juego. Con **Auto-Escondite (/hideout)** activado, el personaje vuelve a casa después de una compra y luego va al alijo; desactivado, solo vuelve a casa cuando hay que vaciar el inventario.
- Con **Auto-Almacenar** desactivado, el comercio por paquetes se detiene cuando el inventario no tiene sitio para el objeto que se está comprando. Ese objeto no se compra y no se gasta moneda en él. POEFixer muestra la notificación de escritorio **Sin espacio para el objeto: trade detenido**; si el evento **Comercio detenido** está activado, también te avisan Discord o Telegram. Libera espacio del inventario en el juego (o activa **Auto-Almacenar**) y pulsa **Reanudar** en **Comercio → Enlaces**.
- Si el escondite de un vendedor todavía no es compatible, esa compra se salta y el registro dice **Escondite no aprendido**. Las demás publicaciones no se ven afectadas.

Estar conectado indica que el personaje está en línea. El registro de compras indica si de verdad se compró un objeto.

<a name="tradenode"></a>
<a name="tradenode-features"></a>
<a name="tradenode-regional"></a>
<a name="tradenode-easy"></a>
<a name="tradenode-subscriptions"></a>
<a name="tradenode-accounts"></a>
<a name="tradenode-schedule"></a>
<a name="tradenode-ips"></a>

## TradeNode: comerciar con el ordenador apagado

TradeNode es un servicio alojado para Path of Exile 2 y Path of Exile 1. Sigue comprando mientras tu ordenador está apagado, y lo controlas desde un panel web. No hace falta que POEFixer esté en ejecución.

Todo sobre él está en su propia página, [TradeNode](TradeNode-ES):

- [Qué hace](TradeNode-ES#tradenode-features), [primera configuración](TradeNode-ES#tradenode-first-setup) y [suscripciones](TradeNode-ES#tradenode-subscriptions)
- [Cuentas del juego](TradeNode-ES#tradenode-accounts), [horario](TradeNode-ES#tradenode-schedule), [ayudantes cerca de los vendedores](TradeNode-ES#tradenode-regional) e [IP adicionales](TradeNode-ES#tradenode-ips)
- [Notificaciones](TradeNode-ES#tradenode-notifications) y [ayuda](TradeNode-ES#tradenode-help)

Puedes pasar búsquedas de **Comercio → Enlaces** al panel y de vuelta con [exportar e importar](#trade-groups).

[Volver al índice](#contents)

<a name="maps"></a>

## Mapas y superposiciones

Estas funciones necesitan PoE 2 en ejecución en este PC, con tu personaje dentro del juego. Activa solo la información que quieras ver.

<a name="radar"></a>
<a name="7-radar-poe-2"></a>

### Radar: encontrar cosas en el mapa

La pestaña **Radar** necesita una clave de pago. Eso incluye todas sus páginas: la guía de la campaña, las mecánicas de liga, los fuegos fatuos del Wildwood, los iconos de buffs, el planificador de Expedition y los pesos de Runeshape. Funciona con ratón y teclado y con mando.

1. Abre **Radar** y activa **Activar Superposición de Radar**. Desmárcalo para ocultar el radar.
2. Entra en una zona. En ciudades y escondites el radar está oculto salvo que lo cambies en [Configuración General](#radar-general).
3. Elige los iconos de monstruos, cofres y salidas en [Gestión de Iconos](#radar-icons).
4. Usa [Objetos](#radar-objects) para añadir un objetivo y una ruta hasta él.

![Superposición del mapa en el juego con rutas, la zona transitable y objetos](https://i.imgur.com/fts7rV9.jpeg)

Las otras páginas son **Campaña** ([guía por los actos](#campaign-guide)), **Grand Expedition** ([planificador](#expedition)) y **RuneShape** ([pesos y rutas](#runeshapes)).

<a name="radar-limits"></a>

### Lo que el radar no puede mostrar desde lejos

**Abismos, cajas fuertes y esencias: no.** No hay icono, flecha ni ruta hacia ellos antes de que te acerques. El servidor del juego solo los envía entonces, así que ningún ajuste ni ninguna clave de pago los muestra antes.

**Supplies, Breach, Monolith y Waygate: sí.** Su posición se conoce en cuanto entras en un mapa del final del juego, y el radar dibuja una ruta hasta cada uno. **Monolith** aquí es el círculo de piedras de esta liga, no el cristal que encierra una esencia. Mira [Iconos y mecánicas de liga](#radar-icons).

El radar solo puede mostrar lo que el juego ya ha enviado a tu PC. Lo mismo vale para cualquier otra cosa que solo aparece cuando te acercas andando.

Los puntos y salas conocidos de un mapa se pueden mostrar enseguida: añádelos con **Añadir POI desde Mapa** o **Añadir Sala desde Mapa** en [Objetos](#radar-objects). Si no encuentras algo en una lista, busca en la otra.

<a name="radar-general"></a>

### Configuración general del radar

Abre **Radar → Configuración General**.

| Ajuste | Qué hace | Predeterminado |
|---|---|---|
| **Superposición de Terreno (Maphack)** | Dibuja en el mapa del juego el suelo transitable de la zona, también donde no has estado. Elige su color y el grosor del borde junto a la casilla | activado |
| **Radio de dibujado de mapas enormes** | En zonas muy grandes, como las plantas de las pruebas de Sekhema, dibuja solo hasta esta distancia a tu alrededor. 0 dibuja el mapa entero y puede costar FPS | 2100 |
| **Ocultar en Ciudades/Escondites** | Sin radar en ciudades y escondites | activado |
| **Ocultar en Pausa** | Sin radar mientras está abierto el menú del juego | activado |
| **Ocultar Entidades Distantes** | Oculta los objetos que están a más de una pantalla y media aproximadamente | desactivado |
| **Dibujar Nombres de Jugadores** | Escribe los nombres de los demás jugadores | desactivado |
| **Zoom en el juego** | Aleja la cámara más de lo que permite el juego. Marca la casilla y define el factor de 1.0 (el límite del juego) a 10.0 | desactivado |

Para desactivar uno, desmarca su casilla. **Superposición de Terreno (Maphack)** muestra más mapa del que muestra el juego, y **Zoom en el juego** cambia un valor dentro del juego en ejecución. El programa no muestra ninguna advertencia aparte para ellos. Eso no es una promesa de que sean seguros para tu cuenta: úsalos bajo tu propio riesgo.

Si un aviso dice que Zoom en el juego está en pausa, POEFixer no ha podido comprobar los datos de la versión actual del juego. Vuelve solo cuando se actualizan los datos.

<a name="radar-objects"></a>

### Objetos, puntos de interés y rutas

Abre **Radar → Objetos**.

- **Habilitar PathFinder** (activado de forma predeterminada) dibuja rutas hasta tus objetivos. **Multicolor** da a cada ruta su propio color.
- **Puntos de Interés (POI)** muestra etiquetas de los lugares importantes. **Fondo de Texto** hace que se lean mejor.

Para añadir un objetivo:

1. Entra en la zona. Para un objeto o un punto de interés, abre también el mapa del juego.
2. Pulsa **Añadir POI desde Mapa**, **Añadir Entidad desde Mapa** o **Añadir Sala desde Mapa** y elige el objetivo en el mapa. Un objetivo de sala lleva a una sala en vez de a un objeto concreto.
3. En la ventana, define el nombre, el color, **Dibujar ruta** y **Mostrar como icono**. **Mostrar siempre la ruta** mantiene la ruta después de que hayas llegado al objetivo. **Cantidad:** es cuántos esperas; 0 muestra todos. Sin eso, la ruta termina ahí, también cuando vuelves al mismo mapa.
4. Pulsa **Guardar**. Un objetivo necesita una ruta interna y un id de zona, o `*` para todas las zonas; la ventana dice en rojo lo que falta.

**Demasiadas rutas, o solo quieres algunas, por ejemplo solo jefes y expediciones:**

- Desmarca la casilla de un objetivo que no necesites. El programa trae muchos objetivos, como jefes y salidas.
- Para conservar el marcador y perder solo su ruta, pulsa el botón de editar del objetivo y desmarca **Dibujar ruta**.
- Supplies, Ritual, Breach, Monolith y Waygate no están en esta lista: pulsa su engranaje en [Gestión de Iconos → Mecánicas de liga](#radar-icons).
- Para no tener ninguna ruta, desmarca **Habilitar PathFinder**.

Tus objetivos aparecen en **Final del juego**, **Actos (Nivel < 65)** y **Objetivos de Sala (Final del juego)** u **Objetivos de Sala (Nivel < 65)**. Cada fila tiene una casilla para desactivarlo, un botón para editarlo y otro para quitarlo. Los objetivos que están en **Ignorar** nunca se dibujan.

Puedes asignar teclas a los tres botones de añadir en **Atajos → Atajos del sistema**. Estas teclas funcionan mientras el juego o POEFixer está en primer plano y no estás escribiendo en un campo.

![Radar → Objetos con los ajustes de rutas, puntos de interés y filtros de objetos](https://i.imgur.com/StyMbBp.png)

<a name="radar-icons"></a>

### Iconos, mecánicas de liga y monstruos ocultos

Abre **Radar → Gestión de Iconos**. Haz clic en un icono para elegir otra imagen. El número que tiene al lado es su tamaño en el radar; 0 lo oculta. **Tamaño para todos los iconos** con **Aplicar** pone el mismo tamaño a todos los iconos, también a los que ahora están en 0.

**Mecánicas de liga.** Sí, el radar muestra el camino al cofre de Supplies, y a Ritual, Breach, Monolith y Waygate. El icono y la ruta están activados de forma predeterminada. Aparecen en los mapas del final del juego (nivel de zona 65 o superior), no en la campaña. Para cambiar uno de ellos:

1. Abre **Gestión de Iconos → Mecánicas de liga** y pulsa el engranaje de su fila.
2. **Mostrar en el radar** activa o desactiva el icono y la ruta.
3. **Dibujar una ruta** activa o desactiva solo la ruta. Su color está al lado.
4. **Mantener la ruta hasta completarla**: desactivado, la ruta termina en cuanto te has acercado.

Si no está el bloque **Mecánicas de liga**, tu programa es antiguo: actualízalo. Un cofre de Supplies abierto y un Breach cerrado desaparecen del mapa. Un Ritual, Monolith o Waygate terminado conserva un icono inactivo y pierde su ruta.

Algunos monstruos se esconden bajo tierra hasta que te acercas. El radar también muestra sus iconos. Para ver un tipo de monstruo solo cuando sale, abre el engranaje de ese tipo en **Gestión de Iconos → Iconos base** y desmarca **Mostrar monstruos ocultos bajo tierra**. El tamaño de icono del tipo se sigue aplicando: 0 lo oculta.

**Wildwood.** Los fuegos fatuos forman parte del radar, así que necesitan una clave de pago. En **Fuegos fatuos de Azmeri**, elige los marcadores de fuegos fatuos que necesites. Las opciones del Wildwood pueden mostrar la luz que queda, los fuegos fatuos de combustible, las bombas de luz y las rutas hasta los ayudantes. **Mostrar acumulaciones de fuegos fatuos**, **Ruta a fuegos fatuos de combustible y bombas de luz** y **Mostrar medidor de combustible en el Wildwood** activan o desactivan cada parte. Para mover el indicador de luz, abre el menú de POEFixer y arrástralo. Su botón de engranaje también puede bloquearlo o sacarlo del juego ([Colocar las ventanas de información](#info-windows)).

<a name="buff-icons"></a>

### Iconos de buffs sobre ti y los monstruos

POEFixer puede mostrar los buffs y debuffs activos de personajes y monstruos como una fila de iconos: en el radar encima del icono, y en el juego encima de la barra de vida. Un icono también puede mostrar el número de acumulaciones, por ejemplo de un debuff que le has puesto a un jefe. Forma parte de la pestaña **Radar**, así que necesita una clave de pago, y está desactivado de forma predeterminada. Para tus propios buffs existe además el plugin gratuito Buff Overlay.

1. Abre **Radar → Gestión de Iconos** y activa **Habilitar iconos de buff**.
2. En **Iconos base**, pulsa el engranaje junto a un tipo, por ejemplo los monstruos raros.
3. Marca **Mostrar** en la columna Radar, en la columna Game o en las dos. Un tipo sin marca no muestra nada.
4. Elige el estilo del **Temporizador**, marca **Valor** para ver qué otorga el buff y define el **Tamaño de icono**.
5. Más abajo, marca los buffs que quieres mostrar en **Buffs** y **Debuffs**. **Activar todo** y **Desactivar todo** actúan sobre los buffs que ha encontrado la búsqueda. **Oculto** contiene los buffs que el propio juego nunca muestra.

**Mostrar nombres de buffs** escribe el nombre encima de cada icono. Actívalo para saber cuál desmarcar. **Máx. iconos en el radar** y **Máx. iconos en el juego** (1-16) limitan la fila; el resto se convierte en +N. **Radio de lectura de buffs** (20-400) es a qué distancia de ti se leen los buffs; los tuyos se leen siempre.

Para pararlo, desactiva **Habilitar iconos de buff**. Tus elecciones se conservan.

<a name="campaign-guide"></a>

### Guía de la campaña: qué hacer en los actos

La guía de la campaña muestra en el mapa las salidas, los jefes de zona y los objetivos de misión de los actos, con una ruta hasta el siguiente paso. Forma parte de la pestaña **Radar** y necesita una clave de pago. No necesitas un plugin para ella. Solo muestra el camino: no juega la campaña por ti.

Dibuja por dónde sigue la historia, qué da una recompensa permanente y adónde lleva cada salida. Lee del juego el progreso de misiones de tu personaje, así que los pasos terminados desaparecen.

1. Activa **Activar Superposición de Radar**.
2. Abre **Radar → Campaña**. **Mostrar la guía de la campaña** está activado de forma predeterminada.
3. En **Actos**, activa los actos que quieras. Los actos 5 y 6 están activados de forma predeterminada. Los actos 1-4 están desactivados porque los objetivos de actos antiguos de **Radar → Objetos** ya los cubren.
4. En **Qué muestra el radar**, elige los tipos de objetivos.

| Ajuste | Qué hace |
|---|---|
| **Usar el progreso de misiones** | Activado: los pasos terminados se ocultan y el siguiente paso tiene un número. Desactivado: se muestra todo lo de la zona |
| **Historia principal (siempre visible)** | El siguiente paso de la historia y su salida. Haz clic en el color para cambiarlo |
| **Recompensas permanentes** | Puntos pasivos y de conjunto de armas, Spirit, resistencias, vida, ranuras de charm |
| **Útil** | Jefes de zona, desbloqueos de fabricación y de vendedores |
| **Opcional** | Objetos secundarios y cofres sin una recompensa duradera (desactivado de forma predeterminada) |
| **Nombres de los objetivos en el mapa** | Escribe el nombre corto del objetivo y su recompensa |
| **Destinos en las transiciones de área** | Escribe adónde lleva una salida visible |
| **Nombres de las demás salidas** | Pone nombre también a las salidas que ahora no necesitas; no se dibuja ninguna ruta hasta ellas |
| **Ventana de información con los siguientes pasos** | Una ventana pequeña con el siguiente paso de la misión, también en ciudades. Muévela mientras el menú está abierto |

**Esta área** enumera los objetivos de la zona en la que estás. *Not located yet* significa que el lugar aparece cuando te acercas.

**Ayudante de actos antiguo (mis objetivos)** activa o desactiva en todas las zonas tus propios objetivos de actos de **Radar → Objetos**. Donde se muestra la guía de la campaña, esta los sustituye; marca **también en las áreas donde se muestra la guía de la campaña** para ver ambos.

Para parar la guía, desactiva **Mostrar la guía de la campaña**. Si la página dice que el progreso de misiones no está disponible para esta versión del juego, las rutas se siguen dibujando y no se oculta nada.

<a name="runeshapes"></a>

### Runeshapes: pesos, rutas y precios

El radar muestra los Runeshapes con sus runas, la mejor recompensa y su precio. Abre **Radar → RuneShape** para valorarlos según las runas que te gustan:

- **Mostrar pesos en el mapa** escribe el peso de la mejor combinación de runas junto a cada Runeshape: verde es bueno, rojo es malo.
- **Ruta al mejor Runeshape** dibuja una ruta hasta el de mayor peso. Cuando llegas, la ruta sigue hasta el siguiente mejor.
- **Peso mínimo**: no hay ruta cuando el mejor está por debajo de este valor. -100 significa siempre.
- **Mostrar runas brillantes** marca un monolito que tiene, o puede conseguir, una runa de tu lista en un engarce brillante. Añade una runa con **+ Añadir runa...**.

Los cuatro empiezan desactivados o en "siempre". Define el peso de cada runa en la lista de la misma página.

Para el aspecto de la etiqueta en el mapa, pulsa el engranaje de Runeshape en **Radar → Gestión de Iconos**. Allí eliges qué muestra la etiqueta (**Runas (engarces)**, **Recompensa**, **Color**, **Precio**), la **Moneda del precio** y la tecla de **Mostrar/Ocultar Runeshape**. En **Precios personalizados** puedes poner precio a una recompensa que no lo tiene; un precio encontrado automáticamente siempre va primero. Una recompensa nunca toma el precio de otro nivel ni de un objeto con un nombre parecido.

<a name="expedition"></a>

### Expedition: planificar explosivos y comparar recompensas

El ayudante de Expedition no es un plugin. Está en el programa: **Radar → Grand Expedition**, y necesita una clave de pago como el resto del radar. Los ajustes predeterminados funcionan; cambia los pesos más adelante si tu build sufre con alguna runa concreta.

Abre **Radar → Grand Expedition**. **Activar planificador de Expedition** activa o desactiva el planificador (activado de forma predeterminada). **Mostrar overlay de runas** es una ventana con las runas que recibirán los monstruos en la ruta planificada. También muestra los Remnants que alcanza una explosión de petróleo o de barril.

- **Ajustes del planificador** te permite elegir prioridades y cosas que evitar. Lee la ruta sugerida antes de colocar explosivos. **Auto (desde el juego)** lee del mapa el radio de explosión y la distancia; déjalo activado.
- **Recompensas** enumera las recompensas descubiertas y su valor estimado. Elige el encuentro actual o todas las recompensas descubiertas.
- **Explorador de recompensas** activa o desactiva la lista de recompensas. **Ventana flotante** muestra la lista al lado del juego en vez de solo dentro del menú.

![Planificador de Expedition en el juego con explosivos numerados y la ventana de runas](https://i.imgur.com/lpN8hA7.jpeg)

El total de recompensas usa una recompensa elegida, o la mejor disponible, por monolito, no la suma de todas las opciones posibles. Un precio desconocido no significa que la recompensa no valga nada. Las entradas vistas antes pueden seguir en la lista cuando te alejas.

En los mapas normales, **Radio de objetivos en mapas normales** controla hasta dónde busca objetivos el planificador. Súbelo si faltan tus propios objetivos; bájalo si la ruta incluye una expedición cercana. No cambia las Grand Expeditions.

**Priorizar recompensas caras** convierte en parada fija de la ruta un Remnant cuya recompensa vale al menos **Cara desde**. **Grupo más grande al final** pasa el grupo de monstruos más grande al final de la ruta. En **Pesos: cofres/cajas fuertes/otros** y **Pesos de reliquias**, 0 ignora un objetivo y 100 va siempre a por él; una reliquia con un modificador malo se puede poner por debajo de 0 para evitarla. Las propiedades de las reliquias aparecen en el idioma del juego.

**Pesos de runas** define cuánto vale cada runa en el Remnant que la añade. **Pesos de transferencia** define cuánto vale una runa brillante en cada Remnant posterior al que la lleva la cadena. Da a una runa un peso de transferencia alto y el planificador pone su Remnant al principio de la cadena, para que la runa refuerce todos los Remnants que vienen después. Una runa sin peso de transferencia propio sigue su peso de runa, y su control deslizante aparece atenuado; haz clic derecho en un control deslizante para que vuelva a seguirlo.

Un marco dorado en la lista de combinaciones de runas del juego señala la combinación con la que cuenta la ruta planeada para ese Remnant: una sola fila, mientras el Remnant está en la ruta o dentro del círculo de un explosivo ya colocado. Se elige por **Pesos de runas** y **Pesos de transferencia**. Con **Priorizar recompensas caras** (activado desde el principio), una combinación cuya recompensa vale al menos **Cara desde** va primero; por debajo de eso, el marco no sigue el precio. Puedes elegir otra fila, y el planificador calcula entonces con ella. Al desactivar **Activar planificador de Expedition** desaparecen el marco y la ruta. Los números verdes y rojos junto a las filas son otra cosa: el plugin [Ninja Pricer](#ninja-pricer) escribe ahí el peso total de las runas, con los pesos separados de **Radar → RuneShape**.

![Radar → Grand Expedition → Planner settings](https://i.imgur.com/QV1C1lX.png)

**Esperando el número de cargas de la expedición** significa que el planificador está esperando información del juego. Espera a que el encuentro esté listo antes de usar la ruta.

Un explosivo colocado en el punto marcado no inicia un cálculo nuevo: la ruta pasa al siguiente punto. La ruta se calcula de nuevo cuando colocas un explosivo lejos de él o deshaces una colocación (se oculta hasta que la nueva ruta está lista), y cuando aparecen objetivos nuevos a medida que caminas. En ese caso la ventana de runas muestra **plan desactualizado**, luego **calculando ruta...**, y la ruta antigua sigue en pantalla hasta que la nueva la sustituye.

<a name="atlas"></a>
<a name="11-atlas"></a>

### Atlas: elige tu próximo mapa

La superposición del Atlas funciona en la versión gratuita. No necesitas ninguna configuración especial: actívala y usa los ajustes predeterminados. Qué buscar depende de lo que farmees.

Abre **Atlas** y activa **Superposición del Atlas**, después abre el Atlas del mundo en el dispositivo de mapas y cierra el inventario: la superposición se oculta mientras el inventario está abierto. No hay ningún atajo que active o desactive la superposición.

**Mostrar solo los mapas que quieres.** Escríbelos en la búsqueda de la página **Búsqueda**. Mientras haya algo en la búsqueda, solo los mapas que encuentra tienen tarjeta; todos los demás pierden su nombre. Vacía el campo y desactiva las búsquedas guardadas para volver a ver todos los mapas. (Con **Vista de niebla de guerra** activada, los mapas en la niebla conservan sus tarjetas.) Para dar a algunos mapas un nombre o un color propios, usa un [grupo de mapas](#atlas-display); a un mapa en sí no se le puede cambiar el nombre. La superposición también funciona dentro de un mapa mientras el Grand Mirror of Delirium elige un mapa.

![Superposición del Atlas en el Atlas del mundo](https://i.imgur.com/6yS0rVn.jpeg)

En **Búsqueda**, escribe el nombre de un mapa, un contenido como Breach o un modificador; separa varios con comas. Cada coincidencia recibe una línea desde el centro de la pantalla, y las coincidencias fuera de la pantalla se fijan en su borde.

- Elige **Ruta a través de mapas** para ver el camino por el atlas revelado. El número junto al objetivo indica cuántos mapas debes completar antes de que esté disponible. Mientras una ruta aún no se conoce, o si no se puede llegar a un mapa, el resultado tiene su tarjeta pero no una línea. Un resultado lejano solo queda fijado al borde mientras una parte de su ruta está en la pantalla.
- **Límite de distancia** ignora las coincidencias de regiones lejanas.
- Pon un término entre comillas para encontrar solo ese nombre exacto, mayúsculas y minúsculas incluidas: `"Headhunter"` encuentra la recompensa de Guarida de jugador Headhunter, pero no el modificador Headhunters. Sin comillas, coincide cualquier parte de un nombre, sin importar mayúsculas o minúsculas.
- **Buscar también en propiedades del mapa** encuentra contenidos y modificadores, por ejemplo la consulta en inglés `All Verisium Remnants` o `Area contains +3 Verisium Remnants`. También encuentra una Guarida de jugador (Player Hideout) por su recompensa, por ejemplo `Divine Orb`, en el idioma del juego o en inglés; la recompensa se muestra como una etiqueta encima de la tarjeta de ese escondite, y su descripción emergente nombra la recompensa en inglés cuando el juego la escribe en otro idioma. También encuentra un Puesto de avanzada de reclutamiento (Recruitment Outpost) por las tropas que ofrece, por ejemplo `Spined Necromancer`, en el idioma del juego o en inglés. Las tropas se muestran como una etiqueta encima de la tarjeta del puesto; mientras están listas para reclutar, la etiqueta empieza con su número, por ejemplo `27x Subdued Behemoth`, y las tropas Veteran o Elite muestran su rango después del nombre. Hasta que se puede entrar en un puesto, el juego no dice cuántas tropas tiene, y la etiqueta no muestra ningún número. Un puesto en el que el juego muestra 0 tropas no se encuentra por ellas, y su etiqueta empieza con `0x`: todas sus tropas se reclutaron, o una torre con una tableta única abrió los mapas a su alrededor.
- Las casillas de debajo eligen en qué se busca: **Recompensas de Guarida de jugador**, **Tropas de los puestos de avanzada**, **Contenido y modificadores**, **Rumores de islas** y **Biomas**. Desactiva **Nombres de mapas** para encontrar mapas solo por sus propiedades. Mientras **Tropas de los puestos de avanzada** está activado, una palabra del nombre de una tropa, por ejemplo `Karui`, encuentra los puestos que ofrecen esas tropas, pero ningún mapa de batalla de ejércitos ni mapas por su bioma. Escribe más del nombre para encontrarlos, por ejemplo `Karui castle`.
- Guarda las búsquedas frecuentes en **Búsquedas guardadas** y activa o desactiva cada una. Cada una dibuja en su propio color y puede tener **Ajustes de visualización propios**. El orden es la prioridad: un mapa que encuentran varias búsquedas toma el color y los ajustes de línea de la que está más arriba, y el cuadro de búsqueda siempre va primero. Arrastra una búsqueda por el tirador a la izquierda de su fila para moverla.

Si un ajuste oculta mapas que tu búsqueda encuentra, una línea bajo el campo de búsqueda lo dice, por ejemplo *12 mapas encontrados, 8 de ellos están ocultos por «Ocultar mapas completados»*. Pulsa **Mostrarlos** para desactivar lo que nombra la línea: un ajuste o los dos. La línea solo aparece mientras el Atlas está abierto. <!-- since 423 -->

![Pestaña Búsqueda de la superposición del Atlas](https://i.imgur.com/mArESoU.png)

<a name="atlas-hideouts"></a>

### Encontrar Guaridas de jugador y lo que la búsqueda no ve

**Guaridas de jugador en la niebla de guerra: no.** Ya no se pueden mostrar ni buscar, y sus recompensas tampoco. El juego (GGG) lo cerró, para siempre. No es un fallo de POEFixer y ningún ajuste lo recupera. Primero tienes que descubrir el Atlas en esa zona.

**Guaridas de jugador en la parte abierta del Atlas: sí.** Abre **Atlas → Búsqueda** y escribe:

- `"Player Hideout"`, entre comillas, para encontrarlas todas, en el idioma de tu juego si no es inglés. La palabra `hideout` sola encuentra también los mapas que puedes quedarte como escondite propio y los que tienen el Player Hideout Modifier, y esos mapas estorban;
- o la recompensa entre comillas, por ejemplo `"Headhunter"`. Separa varias con comas: `"Mageblood", "Headhunter", "Mirror of Kalandra"`. Entre comillas, la búsqueda encuentra solo esa recompensa. Sin comillas, `Headhunter` encuentra también todos los mapas con el modificador Headhunters, y esos mapas estorban. **Buscar también en propiedades del mapa** y **Recompensas de Guarida de jugador** deben estar marcadas; lo están desde el principio. La recompensa aparece encima de la tarjeta del escondite.

Si no se encuentra un mapa que esperas:

- El juego carga el Atlas por partes, solo alrededor del lugar que estás mirando. Recorre una vez rápidamente todo el Atlas: la búsqueda encuentra los mapas que el juego ha cargado. Muy lejos, los nombres pueden tardar un momento en aparecer.
- Ves un muro de niebla, o solo una pequeña parte del Atlas, también con la niebla eliminada: el propio juego muestra los mapas solo hasta cierta distancia de tus mapas abiertos. POEFixer no puede cambiarlo. Juega mapas en esa dirección.
- Escribe la recompensa en inglés o en el idioma de tu juego. Entre comillas tiene que estar escrita exactamente como en el juego, con las mismas mayúsculas: `"headhunter"` no encuentra nada. La cantidad no importa: `"Divine Orb"` encuentra también 10x Divine Orb.

**Ajustes que pueden ocultar un Player Hideout**, u otro mapa, en la parte abierta del Atlas:

- **Ocultar mapas a los que aún no puedes entrar** (Visualización, desactivado al principio): oculta cada mapa que no tiene al lado un mapa completado, también cuando la búsqueda lo encuentra. Un Player Hideout al que aún no has llegado es uno de esos mapas. Desactívalo.
- **Ocultar mapas completados** (Visualización, activado al principio): oculta los mapas que ya has completado, también a la búsqueda. Desactívalo.
- Mira la línea bajo el campo de búsqueda: dice cuántos de los mapas encontrados ocultan estos dos ajustes. **Mostrarlos** desactiva el que nombra la línea, o los dos. Un mapa completado en el que aún puedes entrar no se oculta a una búsqueda. <!-- since 423 -->
- **Límite de distancia** (Búsqueda): por debajo de su valor máximo deja fuera los mapas lejanos.
- **Nombres de mapas** (Búsqueda): sin esta marca, `"Player Hideout"` no encuentra nada. Sin **Buscar también en propiedades del mapa** o **Recompensas de Guarida de jugador**, la recompensa no encuentra nada.
- Una búsqueda guardada que está activada: mientras haya alguna búsqueda activa, solo tienen tarjeta los mapas que encuentra una de las búsquedas.
- **Vista de niebla de guerra** (Visualización): mientras está activada, un mapa de la parte abierta solo tiene tarjeta si una búsqueda lo encuentra.
- **Dibujar una línea a cada coincidencia** (Búsqueda): sin esto, nada señala un escondite encontrado fuera de la pantalla; solo lo ves si te desplazas hasta allí.
- **Recompensa de la Guarida de jugador** oculta en **Iconos y biomas**: solo desaparece el rótulo con la recompensa, la tarjeta se queda.

Para dar a los mapas de un tipo su propio color, ponlos en un [grupo de mapas](#atlas-display).

<a name="atlas-castles"></a>

### Encontrar castillos en el Atlas

Abre **Atlas → Búsqueda** y escribe el nombre del castillo: `Castillo karui`, `Castillo maraketh` o `Castillo ezomita`; en un juego en inglés, `Karui Castle`, `Maraketh Castle` o `Ezomyte Castle`. La palabra `castillo` (`castle`) sola encuentra los castillos de todas las facciones.

Los mapas de la región que rodea un castillo llevan su nombre como bioma, así que la búsqueda también los encuentra, a menudo decenas. Para ver solo los castillos:

1. En **Buscar también en propiedades del mapa**, desmarca **Biomas**. Deja marcado **Nombres de mapas**.
2. Escribe el nombre tal como lo escribe tu juego.

¿No encuentra nada? Desplázate una vez rápido por todo el Atlas: el juego carga los mapas solo alrededor del lugar que miras. Vuelve a marcar **Biomas** cuando busques mapas por su bioma.

<a name="atlas-display"></a>

### Atlas: visualización, iconos, resaltados y grupos de mapas

En **Visualización**, la **Vista previa** muestra tus tarjetas de mapa tal como se ven en el juego. Define el **Tamaño general**, los colores de las tarjetas, **Ocultar mapas completados** y **Ocultar mapas a los que aún no puedes entrar**. **Vista de niebla de guerra** muestra los mapas que siguen en la niebla dentro de la pantalla, con sus conexiones. **Líneas de disponibilidad** colorea cada conexión según si se puede entrar ya en el mapa. El juego marca un puesto de avanzada como completado cuando reclutas sus tropas, así que **Ocultar mapas completados** también lo oculta.

Un mapa completado en el que aún puedes entrar, también una ciudadela fallida, sigue visible mientras una búsqueda lo encuentra, aunque **Ocultar mapas completados** esté activado. Un mapa completado en el que ya no puedes entrar sigue oculto. <!-- since 423 -->

![Pestaña Visualización de la superposición del Atlas con la Vista previa de las tarjetas de mapa](https://i.imgur.com/0ZhoXMe.png)

En **Iconos y biomas**, elige dónde aparecen los iconos de contenido y qué tipos de contenido se muestran (la etiqueta **Tropas del Puesto de avanzada de reclutamiento** es uno de ellos); pasa el ratón por un icono del atlas para ver su descripción. Los bordes de bioma colorean cada tarjeta según el bioma de su mapa.

![Pestaña Iconos y biomas de la superposición del Atlas](https://i.imgur.com/zfNvUlu.png)

En **Resaltados**, pasa el ratón por un barco de Uncharted Waters para resaltar los mapas que abre su cartografiado. Mantén **Ctrl**, o tu **Tecla de fijación**, para conservar el resaltado mientras mueves el ratón. Mientras el Grand Mirror elige un mapa, todos los objetivos válidos brillan. La tabla de rumores de islas aparece al pasar el ratón; Ctrl+Alt la mueve y la fija. Un rumor se lee tal como lo escribe el juego en tu idioma de juego (un juego en inglés muestra la línea en inglés propia de la superposición), y su actividad en el idioma del programa; la búsqueda encuentra ambos, y también las palabras en inglés.

![Resaltado de un barco de Uncharted Waters fijado con Ctrl, con la tabla de rumores de islas](https://i.imgur.com/kFXvcf0.png)

En **Grupos de mapas**, las tarjetas de los mapas de un grupo toman sus colores. Los nombres de un grupo coinciden no solo con nombres de mapas, sino también con la recompensa de una Guarida de jugador, las tropas de un Puesto de avanzada de reclutamiento y el contenido, los modificadores y el rumor de isla de un mapa. En el atlas, haz Ctrl + clic izquierdo en una tarjeta de mapa para poner el mapa en un grupo o en una búsqueda guardada. **Usar como búsqueda guardada** convierte un grupo en una búsqueda guardada.

<a name="atlas-advanced"></a>

### Atlas: posición, mando y zoom

Abre **Atlas → Avanzado**.

- **Desplazamiento X** y **Desplazamiento Y** mueven toda la superposición. Úsalos solo si todas las tarjetas están desviadas de su icono de mapa en la misma cantidad.
- **Forzar la interfaz de mando**: márcalo solo si la superposición no encuentra el atlas mientras juegas con un mando.
- **Activar zoom** aleja el atlas más de lo que permite el juego. Está desactivado de forma predeterminada. El programa muestra esta advertencia y pide pulsar **Entiendo, activar**:

> El zoom del atlas funciona inyectando una llamada en el proceso del juego (un hilo remoto de corta duración que ejecuta la propia función de zoom del juego). Este es exactamente el tipo de acción que buscan los sistemas anti-trampas, así que usarlo conlleva un riesgo real de detección y baneo. Úsalo con moderación y bajo tu responsabilidad. Si tienes dudas, déjalo desactivado.

Para dejar de usarlo, desmarca **Activar zoom**. **Restablecer todo**, en la parte superior de la pestaña, recupera los ajustes predeterminados del Atlas.

<a name="atlas-report"></a>

### El Atlas no muestra nada: envía un informe del Atlas

Si la superposición no muestra nada en tu atlas, comprueba primero:

1. **Superposición del Atlas** está activado, tu personaje está en el juego y el inventario está cerrado.
2. El campo de búsqueda está vacío y las búsquedas guardadas están desactivadas: una búsqueda que no encuentra nada oculta todas las tarjetas.
3. ¿El juego acaba de actualizarse? Espera a que POEFixer tenga sus nuevos datos del juego, o instala su actualización.
4. Reinicia POEFixer.

Si sigue sin mostrar nada, pulsa **Informe del Atlas** en la parte superior de la pestaña y abre el Atlas en el dispositivo de mapas; pulsa **El Atlas ya está abierto** si el informe no empieza solo. Se guarda un archivo de texto en la carpeta `Logs\Atlas`, y **Abrir carpeta** lo muestra. Envía ese archivo al soporte. Describe el programa, el juego y tus ajustes del Atlas, y no contiene ninguna clave de licencia ni datos de cuenta o de personaje.

<a name="temple"></a>

### Templo: planifica el Templo vaal y mira la siguiente jugada
<!-- since 425 -->

La pestaña **Templo** te ayuda a construir el Templo vaal de Atziri (Fate of the Vaal). Lee del juego tu templo, las cartas que te ofrecen y tus medallones, los compara con un plan y te dice dónde va cada carta, y por qué. Solo lee y muestra: las cartas las colocas tú.

1. Abre **Templo** y su página **Planes**. Elige un plan y pulsa **Seguir este plan**. Para tu primer templo elige *Directo al jefe* (el más fácil) o *Anillo de herrerías*.
2. En el juego, ve a las Ruinas vaal y haz clic una vez en la Consola del templo. El juego solo carga el templo en ese momento, así que antes la pestaña te pide que la abras o muestra el último templo del personaje con el que juegas. Haz lo mismo después de cambiar de zona.
3. Abre la página **Asistente**. Los números del tablero y de **Siguientes jugadas** son el orden en que colocar las cartas; las líneas de debajo de cada jugada dicen por qué. Una carta que aparece en **Mejor no ponerlas** no aporta nada ahora.

Cada casilla se nombra con una letra y un número: E9 es la entrada y E1 la casilla antes de Atziri. En el tablero, el azul marca lo que falta por construir, el rojo, una sala tuya que estorba al plan, y una flecha blanca, una sala que necesita un nivel más alto. Una carta de **Camino** se dibuja con sus lados abiertos, porque solo sirve la forma correcta.

**Cristales**, en la parte superior de la pestaña, indica cuántos tienes, de un máximo de 60. El programa lo lee cuando abres la Consola del templo con esta pestaña abierta, así que en los mapas el número puede ser antiguo. Para los mapas usa [Farm Counter](#farm-counter-crystals).

**¿Ya tienes un templo?** No hace falta derribar nada. En **Planes**, la línea verde de cada plan dice cuántas de tus salas aprovecha. Cuando estorban algunas salas o el Arquitecto, el **Asistente** ofrece **Adaptar el plan a mi templo**: guarda una copia del plan que conserva tus salas y rodea con la ruta lo que estorba, y dice lo que cuesta. Cuando un plan aprovecharía claramente más salas tuyas puesto del revés, ofrece **Reflejar el plan**. Los planes con orden de construcción pasan solos a la fase siguiente.

**¿Solo quieres la ruta más corta?** En **Planes**, en **A partir de tu templo**, pulsa **Ruta hasta Atziri** o **Ruta al Arquitecto**: el programa crea un plan con el mínimo de caminos nuevos por el templo que tienes.

**Cuando se cierra el templo**, caen algunas salas y caminos. El juego no dice cuántos, así que las cifras son aproximadas; tras tres cierres tuyos, el programa usa lo que contó en tu templo. Primero caen las salas del final de una cadena. **Marcar lo que puede caer** las muestra en el tablero. Añade salas sobrantes baratas como ramas sin salida: pueden caer en lugar de las salas que quieres. Si vas a matar a un jefe, elige allí **Tras un jefe**, y las jugadas cuentan con una pérdida mayor. Después de un cierre, la pestaña te dice qué casillas has perdido. Cuando cae una sala o un camino del que dependen otras, en su lugar queda un **camino temporal**, con el borde discontinuo. Se puede poner una sala al lado, pero ninguna carta de camino se une a él.

**Medallones.** La lista dice, para cada medallón que tienes, si conviene usarlo, y en qué sala, o guardarlo. Cuando la consola del Arquitecto ofrece salas restringidas, se muestran las tres mejores con sus casillas. Las salas de recompensa que prefieres las eliges en **Salas**; esa elección cuenta también con un plan.

**Un diseño de un vídeo o de una guía.** Copia su enlace, abre **Planes** y pulsa **Pegar**. Valen los enlaces de sulozor.github.io, poe2way.com, exiledb.com, ninthskygames.com y ex3ma1.github.io, y también un mensaje que contenga uno. **Copiar enlace** crea un enlace así a partir de tu propio plan. En **Editor** puedes dibujar un plan o cambiar una copia de uno. Después de hacer clic en otro plan, **Diseño importado** vuelve a mostrar el que pegaste.

**¿Sin plan, o sin el juego delante?** Sin un plan, las jugadas siguen las salas que marcas con el pulgar arriba en **Salas**. Cuando el programa no puede leer el templo, pulsa **Marcar a mano** y dibújalo en **Editor**; después elige en **Asistente** las cartas que te ofrecen. La próxima vez que abras la Consola del templo, el templo del juego sustituye al que marcaste.

**Encima del juego:** marca **Mostrar las siguientes jugadas sobre el juego** en **Asistente**. Una pequeña ventana muestra entonces el tablero y las jugadas numeradas mientras tienes cartas que colocar. Si tienes asignadas pasivas del Atlas del templo, márcalas en **Templo → Ajustes**.

<a name="health-bars"></a>
<a name="10-healthbars"></a>

### Barras de vida: ver la vida más fácilmente

Abre **Barras de vida** y activa **Mostrar barras de vida**; desmárcalo para ocultarlas. La **Vista previa** de arriba dibuja cada grupo exactamente como se ve en el juego; haz clic en una barra de muestra para editar su grupo.

![Barras de vida e iconos de buffs sobre monstruos en el juego](https://i.imgur.com/bsrMHeB.png)

En **Apariencia**, elige un grupo: **Normal**, **Mágico**, **Raro**, **Único**, **Esbirros**, **Grupo** o **Tú**. Para cada grupo elige las filas que se muestran (**Vida**, **Escudo de energía**, y **Maná** para tu propio personaje), el tamaño, los **Segmentos**, el **Texto** encima de la barra y los colores. **Solo si recibe daño** hace que los grupos grandes se puedan leer: los monstruos intactos no dibujan nada. **Marco de rareza** rodea la barra con el color de la rareza mientras la vida sigue en rojo.

Formatos de texto: **Porcentaje** (`72%`), **Corto** (vida más escudo de energía, `8.30K`) y **Actual / máximo** (`7500/10000`, cada recurso en su propio color). Para tu personaje, el máximo es la capacidad después de la reserva, y los valores por encima de él siguen visibles, como `7500/5000`.

![Pestaña Apariencia de Barras de vida con el grupo Raro seleccionado](https://i.imgur.com/U3L0Jbd.png)

En **Comportamiento**, elige dónde aparecen las barras (**En ciudades**, **En escondites**), cómo se mueven (**Movimiento suave**, **Rastro de daño**, **Aparición gradual**), la **Escala de barras** y el **Tamaño del texto** generales, y la marca de **Golpe de gracia (Culling Strike)**. La marca se dibuja solo en las barras de los enemigos, en el 30 / 20 / 10 / 5 % del juego salvo que subas los números para ajustarlos a tu build.

![Pestaña Comportamiento de Barras de vida](https://i.imgur.com/jOpwQGh.png)

En **Monstruos ocultos**, añade parte de una ruta de metadatos, o haz clic en un monstruo de la lista de cercanos, para quitar de la pantalla las barras de ese tipo. Tu propia barra nunca se oculta.

Si la pantalla está saturada, activa **Solo si recibe daño** para más grupos antes de reducir el tamaño de todas las barras.

<a name="automation"></a>

## Automatización

Configura una sola acción cada vez y compruébala en el juego antes de añadir más.

<a name="auto-pot"></a>
<a name="6-autopot-poe-2"></a>

### AutoPot: usar una tecla cuando un recurso está bajo

AutoPot funciona en la versión gratuita.

1. Abre **AutoPot** y activa **Activar AutoPot**.
2. Activa el recurso que quieres vigilar: **Vida**, **Maná**, **Escudo** o **Ward**.
3. Define su nivel de **Activador**.
4. Pulsa **Asignar tecla** y elige la tecla de frasco o de acción que usas en el juego.
5. Define el **Retraso de repetición** para que la acción no se repita más a menudo de lo que quieres.

Cada recurso tiene sus propios ajustes. Al principio, Vida pulsa la tecla 1 y Maná la tecla 2 al 50 %; Escudo no tiene tecla y Ward está desactivado. Sin tecla asignada, un recurso solo muestra su valor. Haz clic derecho en una asignación para borrarla.

La **Desconexión auto** es una acción opcional aparte con su propio nivel. En **Acción** elige lo que hace:

- **Desconectar** cierra la conexión del juego enseguida y apareces en el lobby. Funciona también con la ventana del juego en segundo plano y mientras el menú del juego está abierto (en un grupo, el juego sigue corriendo detrás del menú). Si Windows no deja cerrar la conexión, las pociones siguen y la desconexión se intenta otra vez.
- **Pausa (Esc)** pulsa Esc para abrir el menú del juego, tanto en modo teclado como en modo mando. Pulsa una vez por cada bajada; si había un panel o el chat abierto, pulsa otra vez, como mucho tres veces (cuando la tecla de una regla es un botón del mando, una repetición puede pulsar Start). Mientras mantienes Ctrl, Alt o la tecla de Windows, espera, porque Esc con ellas va a Windows. Una vez que cierras tú el menú, no vuelve a pulsar hasta que el recurso esté unos puntos por encima de su nivel o cambies de zona. El juego solo se pausa de verdad cuando juegas solo; en un grupo se abre el menú pero el juego sigue. Mantén la ventana del juego delante.

**AutoPot no pulsa:**

- Lee el estado en la página: dice a qué espera AutoPot, por ejemplo al juego o a los datos de tu personaje. **Vitales actuales** muestra tu vida y tu maná reales, también antes de activar AutoPot.
- Espera en ciudades y escondites, y mientras está abierto el menú del juego. Pruébalo en un mapa.
- La ventana del juego debe estar delante.
- Solo sabe cuánta vida, maná, escudo o ward queda, en porcentaje. Si tu build necesita otra regla, por ejemplo un buff o un número de monstruos, crea un [atajo personalizado](#hotkey-conditions).

**Mando (Xbox, DualSense, DualShock).** Todos funcionan, los de PlayStation desde la versión 412: actualiza POEFixer si el tuyo es más antiguo. No hace falta un mando virtual de Xbox.

1. Conecta el mando y pon el juego en modo mando.
2. En **AutoPot**, pulsa el botón de mando que está junto a la tecla y elige el botón en la lista. Los nombres de Xbox y de PlayStation se muestran juntos. (Una pulsación en un mando de Xbox también se reconoce con **Asignar tecla**; para un mando de PlayStation, usa la lista.)
3. Mantén la ventana del juego delante y mira **Dispositivo de Entrada** en la misma página: dice si el mando está listo y, si no, qué falta. En [Atajos](#hotkeys) los botones se eligen de la misma forma.

La salida de mando se activa cuando AutoPot o Atajos están funcionando con una asignación de mando activada. Las pulsaciones repetidas del mando tienen un ciclo mínimo de 200 ms; los intervalos más cortos funcionan con ese límite.

<a name="vitals-overlay"></a>

### Tu vida, maná y escudo en la pantalla

1. Abre **AutoPot** y activa **Activar AutoPot**.
2. Activa los recursos que quieres ver. Deja **Asignar tecla** vacío en un recurso que solo deba mostrarse.
3. En **Superposición de Vitales**, marca **Mostrar en el juego**.
4. Elige uno de los siete estilos en **Modo de visualización**, por ejemplo **Barras horizontales** o **Indicadores circulares**, y la **Escala**. **Valores numéricos** muestra 1500/3000 en vez de porcentaje.

Para moverlo, abre el menú y arrástralo en el juego. Para ocultarlo, desmarca **Mostrar en el juego**.

<a name="hotkeys"></a>
<a name="12-hotkeys-custom-hotkeys"></a>

### Atajos: poner acciones en una tecla

**Atajos del sistema** son las teclas del propio programa. Haz clic en una y pulsa la tecla nueva; el botón que tiene al lado la borra. También puede ser un botón de mando; un mando de PlayStation solo funciona aquí si Windows lo ve como uno de Xbox, por ejemplo con Steam Input. Un clic en otro sitio termina la elección y conserva la tecla anterior.

![Pestaña Atajos con un grupo de atajos y los Atajos del sistema](https://i.imgur.com/xfeQR7o.png)

| Atajo | Qué hace | Predeterminado |
|---|---|---|
| **Mostrar/Ocultar Menú** | Muestra u oculta el menú. No se puede usar el botón izquierdo del ratón | Insert |
| **Detener Operaciones de Comercio** | Detiene todas las búsquedas y la compra manual, también una compra en curso y el viaje de vuelta | ninguna |
| **Pausar Live Search** | Pausa las búsquedas en marcha; pulsa otra vez para seguir | ninguno |
| **Mostrar/Ocultar Runeshape** | Runeshapes en el radar | ninguno |
| **Alternar recogida automática** | [Recogida automática](#auto-loot), solo mientras juegas con el menú cerrado | ninguno |
| **Añadir Entidad desde Mapa**, **Añadir POI desde Mapa**, **Añadir Sala desde Mapa** | Añade un [objetivo del radar](#radar-objects) | ninguno |

[AutoCraft](#auto-craft) usa Ctrl+Alt para elegir un objeto y Esc para parar. Ctrl+Alt también tiene acciones en las pantallas del Atlas, así que úsalo en la pantalla correcta.

No hay ningún atajo para iniciar AutoCraft, ni para el radar ni para la superposición del Atlas.

<a name="menu-key"></a>

### La tecla del menú no funciona, o has asignado una equivocada

Si todavía puedes llegar al menú (por ejemplo con el icono de POEFixer junto al reloj de Windows): abre **Atajos**, haz clic en la tecla de **Mostrar/Ocultar Menú** y pulsa Insert.

Si no puedes, vuelve a poner la tecla en el archivo de ajustes:

1. Cierra POEFixer.
2. En la carpeta de POEFixer, abre `Configs\general\config.json` con el Bloc de notas.
3. Busca `"hotkeyMenuToggle"` y cambia su número a `45`. Es la tecla Insert. Deja la coma del final de la línea. Si `"hotkeyMenuToggleMod"`, más abajo, no es 0, ponlo a `0`: es Ctrl, Shift o Alt que además habría que mantener pulsada.
4. Guarda el archivo e inicia POEFixer.

Si habías asignado el botón izquierdo del ratón: la versión actual lo rechaza y vuelve a Insert en el siguiente inicio. Actualiza POEFixer si el tuyo es más antiguo.

<a name="hotkey-conditions"></a>

### Atajos personalizados: condiciones, combos y macros

Un atajo personalizado pulsa por ti una tecla de tu juego, por ejemplo una habilidad o un frasco. La tecla que le asignas es la tecla que POEFixer **pulsa**, no una tecla que tú pulsas para iniciarlo. Funciona solo mientras se cumplan sus condiciones.

1. Abre **Atajos**. En **Atajos personalizados**, pulsa **Agregar grupo** y después el botón con el signo más del grupo.
2. Asigna la tecla de la habilidad, por ejemplo Q.
3. Pulsa **Acción** y añade **Repetir**. Pulsa la tecla una y otra vez; el control deslizante que tiene al lado es el tiempo entre dos pulsaciones.
4. Pulsa **Acción** otra vez para cada condición: **Vida**, **Maná**, **Escudo de energía**, **Cargas**, **Buff/Debuff** o **Conteo de Monstruos**.

**¿Tienen que cumplirse todas las condiciones?** Con **Repetir**: sí, todas (Y). Sin **Repetir**: no, cada condición pulsa la tecla por su cuenta, así que basta con una. Si tu atajo se dispara aunque no se cumpla una condición, es que falta **Repetir**. Dentro de una condición **Buff/Debuff** con varias filas, decide **Coincidencia**: **ALL** o **ANY**.

**Pulsar un frasco cuando está lleno.** Asigna la tecla que este frasco tiene en el juego, añade **Repetir** y la condición **Cargas del frasco**, y elige **Frasco de vida** o **Frasco de maná** y **Lleno**. Úsalo para un frasco que convenga beber cada vez que llega al máximo, por ejemplo Cuna de sangre. **Cargas** y **Porcentaje** comparan, en cambio, con un número de cargas o con una parte del máximo. La línea de debajo de la condición muestra cuántas cargas tiene el frasco ahora. <!-- since 425 -->

Ejemplo: pulsar Q cuando el escudo de energía está por debajo del 70 % y falta un buff. Tecla Q, **Repetir**, **Escudo de energía** por debajo de 70, y **Buff/Debuff** con el nombre del buff y una marca en **NOT**.

**El nombre de un buff:** es el nombre interno del juego, no el que ves en el juego. Para encontrarlo, instala el plugin gratuito Buff Overlay, pulsa **Pick** (Elegir) en **What to watch** (Qué vigilar) mientras tienes el buff y copia el nombre. Los nombres con la terminación antigua `_79` siguen funcionando.

**Combos.** **Cadena (Chain)** pulsa la tecla de un segundo atajo después de la del primero, con un retraso que defines. Añade **Cadena (Chain)** al primer atajo y elige el segundo en la lista. **Modo de disparo** dice qué lo inicia: La lista está junto a **Luego pulsar:**. Si un atajo tiene varias cadenas, se ejecutan todas.

| Modo de disparo | La segunda tecla se pulsa después de que |
|---|---|
| **Solo programa** (predeterminado) | POEFixer haya pulsado la primera tecla |
| **Pulsación de tecla usuario** | tú mismo hayas pulsado la primera tecla |
| **Ambos** | cualquiera de las dos cosas |

La segunda tecla solo se toca, no se mantiene. Ya no funciona por sí sola, solo a través de la cadena. Así que no se puede hacer con ella un combo como "mantener una habilidad y soltarla en el momento justo" (por ejemplo un Snipe perfecto), y no hay ninguna configuración preparada para eso.

**Lo que las condiciones no pueden ver:**

- Los buffs y debuffs de los monstruos. **Buff/Debuff** solo mira tu propio personaje; **Conteo de Monstruos** solo cuenta los monstruos cercanos a ti por rareza.
- Las ventanas del juego, como la del Templo o la del ejército: un atajo sigue funcionando allí. Desmarca la casilla de su grupo mientras las usas.
- La cantidad de Rage. Rage no es un buff, así que **Buff/Debuff** no tiene ningún nombre para Rage y Buff Overlay no lo muestra en su lista. Para Blood Rage usa **Repetir** y **Conteo de Monstruos**, como en [la sección siguiente](#hotkey-skill-ready). La tecla se pulsa entonces en cuanto el juego permite la habilidad, también con muy poco Rage. <!-- until 428 -->

Dos acciones más: **Mantener** deja la tecla pulsada durante un tiempo fijado, una y otra vez; por sí sola no espera a las condiciones. **Mover ratón** mueve el cursor hasta un monstruo, un cofre, un santuario u otro objetivo. Con ella deben cumplirse todas las condiciones de al lado, y solo toma objetivos que están en la pantalla. En los cofres, **Cualquiera** toma todos los cofres y **Caja fuerte** todos los tipos de caja fuerte.

**Foco** limita un atajo a cuando la ventana del juego está delante, **En juego** a la partida activa, y **Zona Segura** lo desactiva en ciudades y escondites. Las tres están activadas al principio, así que haz las pruebas en un mapa. Puede haber 30 atajos con hasta 10 acciones cada uno. La casilla de un grupo activa o desactiva el grupo entero. Los atajos personalizados no hacen nada mientras el menú está abierto. **En juego** también frena un atajo mientras está abierto el menú del propio juego.

<a name="hotkey-skill-ready"></a>

### Pulsar una habilidad en cuanto esté lista

No hay una condición «la habilidad está lista»: un atajo no ve ni el tiempo de reutilización de una habilidad ni su Gloria (Glory). Tampoco necesitas un temporizador. El juego no usa una habilidad que no está lista, así que deja que el atajo pulse a menudo y la habilidad saldrá con la primera pulsación en cuanto esté lista:

1. Pon la tecla que la habilidad tiene en el juego y añade **Repetir** con unos 500 ms.
2. Añade **Buff/Debuff** si la habilidad te da un buff: escribe su nombre, marca **NOT** y desmarca **Cantidad**. Así la tecla no se pulsa mientras tienes el buff.
3. Añade **Conteo de Monstruos**, elige `>` y 0, para que no se pulse nada sin monstruos cerca.

Con **Repetir** deben cumplirse todas las condiciones. Si las pulsaciones molestan, aumenta el tiempo de **Repetir**.

Ejemplo, Grito ancestral (Ancestral Cry): gasta Gloria, que ganas al incendiar enemigos, así que un temporizador no le sirve. El nombre de su buff es `ancestral_cry`.

<a name="auto-craft"></a>
<a name="9-autocraft"></a>

### AutoCraft: parar cuando el objeto coincida

AutoCraft usa un tipo de objeto monetario, por ejemplo el orbe del caos, en un objeto una y otra vez hasta que el objeto tiene los modificadores que quieres. Funciona en la versión gratuita. Forma parte de POE2Fixer; TradeNode y POE1Fixer no lo tienen.

- Siempre necesita al menos un modificador buscado: sin ninguno, **Iniciar crafteo** sigue desactivado. Así que no puedes usarlo solo para corromper waystones, ni para aplicar objetos monetarios a objetos sin buscar nada.
- Un crafteo usa un solo objeto monetario. No pasa de un orbe al siguiente por sí solo.
- ¿El ratón no se mueve? Es normal cuando el objeto y el objeto monetario están los dos en tu inventario. Mira el objeto: sus modificadores cambian. El ratón solo se mueve en un crafteo en el alijo.

1. Abre **AutoCraft**, activa **Activar AutoCraft** y abre tu inventario o tu alijo en el juego.
2. Pasa el ratón por el objeto y pulsa Ctrl+Alt una vez. Para craftear varios objetos en una pasada, pulsa Ctrl+Alt sobre cada uno; sobre un objeto ya elegido, lo vuelve a quitar. Al cerrar la ventana de crafteo, la lista se vacía. Ctrl izquierdo con la tecla Alt derecha (AltGr) no cuenta.
   Deja el objeto en su casilla hasta que termine el crafteo: el programa recuerda la casilla y no sigue a un objeto que muevas.
3. Elige el objeto monetario de crafteo y define un **Límite** para su uso. Una plantilla nueva para a los 10; sube el número para un crafteo más largo. Con varios objetos, el límite es para cada objeto. Una plantilla que todavía no tiene objeto monetario, como una nueva, toma el orbe del caos cuando hay uno en el sitio de donde el crafteo saca los objetos monetarios (**Tomar de**, tu inventario de forma predeterminada). Cada crafteo empieza con el límite completo, y nunca se usa más que el límite.
4. En **Modificadores buscados**, escribe parte del texto de un modificador y añade los modificadores que necesites. Cada uno pide un nivel ("T1+" significa este nivel o uno mejor para este tipo de objeto) o los valores que introduzcas. Escribe los valores como los muestra el juego, por ejemplo 30 para 30 de regeneración de vida por segundo.
5. Ordena las condiciones, lee **El crafteo termina cuando el objeto tiene** y pulsa **Iniciar crafteo**. Pulsa Esc o Ctrl+Alt para parar.

Un nivel que no puede salir en la base del objeto aparece en gris en la lista: una Waystone (Tier 15), por ejemplo, solo consigue T2. Un modificador que esta base no consigue nunca, como evasión en una armadura de cuerpo que solo tiene armadura, está al final de la lista con una marca.

Mientras la ventana de crafteo está abierta, cada objeto elegido tiene un marco de color en el juego: azul claro está esperando, naranja se está crafteando, verde tiene los modificadores, rojo terminó sin ellos. Un marco amarillo solo señala el objeto que tienes bajo el ratón; no significa que esté elegido.

Con varios objetos, el crafteo los toma por turno con el mismo objeto monetario y las mismas condiciones, y pasa al siguiente cuando un objeto está terminado, llega a su límite o no puede conseguir los modificadores. La lista **Objetos** de la ventana de crafteo muestra cómo va cada uno. El siguiente objeto que elijas después de un crafteo inicia una lista nueva, sin los objetos con los que el crafteo ya terminó.

Los objetos pueden estar en tu inventario y en distintas pestañas del alijo. **Tomar de** define de dónde sale el objeto monetario: tu inventario (predeterminado) o una pestaña del alijo. Abre el alijo una vez para que sus pestañas aparezcan en la lista. El crafteo abre las pestañas por sí solo, pero no las páginas de dentro de una pestaña, como las de una pestaña de mapas: abre la página con los objetos antes de empezar. Cuando un objeto está en una pestaña distinta a la del objeto monetario, primero se pasan montones del objeto monetario a tu inventario: deja allí una casilla libre. Lo que sobra se queda en tu inventario.

Un crafteo que trabaja en el alijo usa tu ratón. Mantén el alijo abierto y la ventana del juego delante, y no toques el ratón hasta que termine el crafteo; una pequeña franja en la parte superior de la pantalla muestra el progreso. Esc o Ctrl+Alt lo detiene.

Un crafteo se detiene solo cuando POEFixer necesita el juego para una compra, un viaje al alijo o el inicio de sesión. Vuelve a iniciarlo después.

La búsqueda de modificadores también acepta el texto de los modificadores y los nombres de afijos en el idioma de tu juego; la lista muestra entonces los modificadores en ese idioma, con el texto en inglés en la descripción emergente. Los modificadores híbridos, que dan varias estadísticas a la vez, están en la misma lista.

<a name="auto-craft-conditions"></a>

### AutoCraft: combinar condiciones

Cómo funcionan juntos los modificadores que añades:

- **O**: las entradas que están separadas son alternativas. Cualquiera de ellas termina el crafteo.
- **Y**: arrastra un modificador sobre otro para unirlos en un conjunto. El objeto debe tener todos los modificadores del conjunto. Un conjunto puede contener más de dos.
- **Y UNO DE**: un modificador que debe venir junto con cualquiera de los modificadores de un conjunto. Arrástralo sobre la franja discontinua que hay debajo del conjunto. Se puede emparejar con varios conjuntos.

Haz clic en una etiqueta para cambiarla; **Deshacer** revierte tu último cambio. El botón del lápiz cambia el nivel o los valores de un modificador.

Por ejemplo, une Life y Fire Resistance en un conjunto y empareja Spirit con ese conjunto. El crafteo termina con Life y Fire Resistance, con Spirit y Life, o con Spirit y Fire Resistance.

**El crafteo termina cuando el objeto tiene** enumera todas las variantes que terminan el crafteo. Cuando una variante no puede darse nunca en este objeto con este objeto monetario, la lista dice por qué: por ejemplo, un orbe del caos sustituye un modificador por otro, así que un objeto con un solo modificador nunca consigue dos. Cuando ninguna variante es posible, **Iniciar crafteo** está desactivado; con varios objetos, el crafteo se salta ese objeto.

Las plantillas creadas en versiones anteriores se convierten. Una que no se puede convertir con exactitud se abre con sus modificadores desactivados y un aviso: revísalos y activa lo que necesites.

<a name="auto-craft-settings"></a>

### AutoCraft: velocidad, plantillas e historial

**Configuración**:

- **Velocidad de clic** (-10 a +10): 0 es más o menos medio segundo por clic, +10 unos 50 ms, -10 unos 3 segundos. Bájala si se pierden clics.
- **Espera de reroll (ms)** (800 de forma predeterminada): cuánto esperar los modificadores nuevos. Déjalo en 800; eso sirve para la mayoría de las conexiones y no hay otro valor mejor. Súbelo solo si AutoCraft vuelve a hacer clic antes de que el juego los muestre. Un valor más bajo no hace el crafteo más rápido: sigue en cuanto los modificadores han cambiado.
- **Límite predeterminado** (10 de forma predeterminada): el **Límite** con el que empieza una plantilla nueva.
- **Volver a tomar el objeto monetario cuando se acabe en el cursor**: activado, el crafteo coge más del mismo objeto monetario de tu inventario y sigue.

**Plantillas** guarda las configuraciones que repites. Marca plantillas y pulsa **Copiar al portapapeles** o **Guardar en archivo** para compartirlas. Para traer algunas, elige el origen, pulsa **Mostrar plantillas**, marca las que quieras y pulsa **Importar marcadas**. No se sustituye nada tuyo.

**Historial** muestra tus últimos 1000 crafteos terminados, el objeto monetario que usaron y la cantidad media gastada por hallazgo. **Borrar historial** lo vacía.

<a name="auto-craft-problems"></a>

### AutoCraft no arranca o se para antes de tiempo

| Lo que ves | Qué hacer |
|---|---|
| Ctrl+Alt no abre nada | Activa **Activar AutoCraft**, abre tu inventario o tu alijo en el juego y pasa el ratón por el objeto. |
| El ratón no se mueve | Es normal cuando el objeto y el objeto monetario están en el inventario. Mira si cambian los modificadores del objeto. |
| **El objeto no está en su casilla. Vuelve a seleccionarlo con Ctrl+Alt.** En el registro: Target item not found | El objeto ya no está en la casilla donde lo elegiste, o el programa no puede leerlo ahí; un marco rojo señala esa casilla. Pon el objeto en una casilla libre, también si lo llevas en el cursor, y déjalo ahí. Cierra la ventana de crafteo: así se borra la selección anterior. Después pasa el ratón por el objeto y pulsa Ctrl+Alt una sola vez: si lo pulsas otra vez, el objeto se quita. Junto a su nombre, en la parte superior de la ventana, tienes que ver su rareza y su nivel de objeto. |
| La búsqueda no encuentra modificadores | Escribe el modificador en inglés o en el idioma de tu juego, y solo una parte. Comprueba **Idioma del juego** en **Configuración → Configuración**. |
| **Iniciar crafteo** sigue desactivado: **Añade al menos un modificador.** | AutoCraft necesita algo que buscar. No puede usar un objeto monetario sin un modificador buscado. |
| Se acabó el objeto monetario | El objeto monetario debe estar donde dice **Tomar de**: en tu inventario de forma predeterminada, no en el alijo. Pon más allí o elige la pestaña del alijo. |
| Límite alcanzado, no se encontró nada | Sube el **Límite** y empieza de nuevo. |
| Los modificadores del objeto no cambian | Este objeto monetario no se puede usar en este objeto, o se perdió un clic. Baja la **Velocidad de clic** y sube la **Espera de reroll (ms)**. |
| No se puede pulsar **Iniciar crafteo** | Lee **El crafteo termina cuando el objeto tiene**: dice por qué los modificadores no pueden darse juntos en este objeto. |
| Se para en un modificador que no querías | Las entradas que están separadas son alternativas: cualquiera de ellas termina el crafteo. Une los modificadores con [Y](#auto-craft-conditions). |
| El alijo está cerrado | Abre el alijo en el juego y empieza de nuevo. |
| El crafteo se detuvo porque el programa necesitaba el juego para una compra u otra acción automática | Inícialo otra vez cuando termine. |
| **Iniciar crafteo** sigue apagado: el programa está comprando o moviendo objetos en el juego | Espera a que termine. |

Prueba primero las condiciones nuevas en un objeto barato.

<a name="not-available"></a>

### Lo que POE2Fixer no puede hacer

Los clientes suelen buscar estas cosas. No existen, ni en la versión gratuita ni en la de pago, ni como plugin en el Gestor de plugins:

- un bot que limpie mapas, juegue la campaña o pelee contra jefes por sí solo. [Follow Bot](#follow-bot) solo sigue a otro jugador;
- ayuda para la pantalla del ejército;
- un aviso cuando un miembro del grupo está demasiado lejos;
- una pulsación de tecla en el momento perfecto de una habilidad como Snipe;
- un solo mando para dos personajes;
- otros nombres para los mapas del Atlas, o un color de barra de vida para un monstruo concreto.

Los plugins de otros autores pueden hacer más: mira [Plugins de otros autores](#plugins-from-github). Las ideas son bienvenidas en el canal de Discord para informes de fallos e ideas.

<a name="camera-zoom"></a>

### Alejar la cámara

| Dónde | Cómo | Necesita clave |
|---|---|---|
| Plugin Get Back My Zoom | Instálalo en el Gestor de plugins y marca el zoom en su pestaña. Después usa la rueda del ratón. Funciona con el juego en marcha | no |
| **Smoother** | Marca **Desbloqueo de Zoom**, define la **Distancia de Cámara:**, cierra el juego y pulsa **Aplicar Parches Seleccionados** | no |
| **Radar → Configuración General** | Marca **Zoom en el juego** y define el factor. Funciona con el juego en marcha | sí |

Usa solo uno de ellos a la vez. Cuanto más lejos está la cámara, más bajos son tus FPS. Si el zoom no hace nada justo después de una actualización del juego, espera a la actualización de POEFixer o del plugin. No se promete que ninguno de los tres sea seguro para tu cuenta: úsalos bajo tu propio riesgo. El zoom del Atlas es otro ajuste: [Atlas → Avanzado](#atlas-advanced).

<a name="smoother-or-visuals"></a>

### Smoother o Aspecto visual: cuál usar

Los dos cambian cómo se ve el juego, y los dos funcionan en la versión gratuita.

| | **Smoother** | **Aspecto visual** |
|---|---|---|
| Cómo funciona | Cambia los archivos del juego antes de que inicies el juego. Después, POEFixer ni siquiera tiene que estar en ejecución | Funciona en el juego en marcha mientras POEFixer está en ejecución. Los archivos del juego quedan como están |
| Cambiar algo | Cierras el juego, aplicas el parche e inicias el juego | Marcas una casilla: lo ves al momento |
| Después de una actualización del juego | Aplica los parches otra vez | Puede no estar disponible hasta que POEFixer sea compatible con la nueva versión del juego |
| Lo mejor para | Más FPS | Probar cosas, ocultar efectos concretos, cambiarlo mientras juegas |

**Más FPS:** usa Smoother. Quita más cosas y le ahorra más trabajo a tu PC.

**Los dos a la vez: sí.** No hay problema y puede ayudar aún más. No actives lo mismo en los dos (por ejemplo la niebla de Delirium): no aporta nada más.

**¿Los FPS han empeorado después de Smoother?** Mira primero **Desbloqueo de Zoom**: una cámara muy alejada tiene mucho más que dibujar. Baja la **Distancia de Cámara:** o deja fuera este parche: pulsa **Revertir Cambios** y aplica otra vez los demás.

<a name="smoother"></a>
<a name="8-smoother"></a>

### Smoother: parchear los archivos del juego

Smoother cambia archivos del juego instalado, por ejemplo para quitar efectos y ganar FPS. Funciona en la versión gratuita. Las páginas de **Aspecto visual** no tocan los archivos ([la diferencia](#smoother-or-visuals)). El programa no muestra aquí ninguna advertencia sobre tu cuenta. Eso no es una promesa de que los archivos modificados sean seguros: usa los parches bajo tu propio riesgo.

Para aplicar parches:

1. Cierra el juego.
2. Abre **Smoother**. En **Ruta de Archivo GGPK / Juego:**, pulsa **Seleccionar Archivo...** y elige el archivo del juego. En Steam es `Bundles2\_.index.bin`, en la carpeta del juego; en el cliente independiente es `Content.ggpk`.
3. Cuando el programa pregunte, puedes pulsar **Cargar Datos**: carga la lista de habilidades para **Filtrar Hechizos**. Los demás parches funcionan sin ella.
4. Marca los parches. Pasa el ratón por uno para leer qué hace. Empieza con unos pocos.
5. Pulsa **Aplicar Parches Seleccionados** y espera a **Parcheo Exitoso**. Después inicia el juego. Si para un parche marcado no hay nada elegido, el resultado dice que se dejó fuera.

![Pestaña Smoother con la lista de parches](https://i.imgur.com/SOmlD4a.png)

| Parche | Qué hace |
|---|---|
| **Coloreado de Mods** | Colorea los modificadores según tu lista (**Personalizar Colores**) |
| **Desbloqueo de Zoom** | Permite que la cámara se aleje más (**Distancia de Cámara:**) |
| **Revelar Mapa** | Quita la niebla de guerra del minimapa; **Colores...** cambia sus colores |
| **Eliminación de Efectos (Epk)**, **Filtrar Efectos de Habilidad** | Quita los archivos de efectos, o solo los efectos de las habilidades elegidas en **Filtrar Hechizos** |
| **Eliminar Niebla del Atlas**, **Eliminar Niebla**, **Eliminar Niebla de Delirium**, **Eliminar Lluvia**, **Eliminar Nubes**, **Eliminar Partículas de Entorno** | Quita esa niebla, ese clima o el polvo |
| **Eliminar Sombras**, **Eliminar Iluminación** | Desactiva las sombras, o deja la luz plana |
| **Desactivar Mundo 3D (Pantalla Negra)** | Muestra solo la interfaz; las opciones están en **Pantalla Negra** |
| **Mostrar barra de HP** | Las barras de vida de los monstruos están siempre visibles |

**Quitar el efecto de una habilidad, por ejemplo un tornado (twister):** pulsa **Filtrar Hechizos**, busca la habilidad por su nombre en el idioma de tu juego y márcala. Cierra esa ventana con la X, marca el parche **Filtrar Efectos de Habilidad** y pulsa **Aplicar Parches Seleccionados**. El suelo ardiente y otros efectos que no pertenecen a ninguna habilidad no están en esta lista: usa [Ocultar efectos](#burning-ground). **Mostrar MTX** en la lista muestra también las variantes de la tienda.

**¿Pantalla negra, pero la interfaz también ha desaparecido?** Pulsa **Pantalla Negra** y desmarca `.dds`: son las imágenes de la interfaz. Desmarca `.wav` y `.ogg` para conservar el sonido. Después pulsa **Revertir Cambios** y aplica otra vez.

Para deshacerlo todo, cierra el juego y pulsa **Revertir Cambios**. Restaura la copia de seguridad que se hizo antes del primer parche. También quita los textos de modificadores que editaste en **Personalizar Colores**.

**Revertir Cambios** rechaza una copia que está dañada, que ya contiene parches o que es de otra versión del juego. La ventana dice cuál es el caso, y los archivos del juego quedan como están. Repara el juego en Steam o en su lanzador y luego pulsa **Borrar copia de seguridad**.

Para quitar un solo parche no basta con desmarcar su casilla: se queda en los archivos del juego. Pulsa **Revertir Cambios**, marca solo los parches que quieres y pulsa otra vez **Aplicar Parches Seleccionados**.

Ten cuidado con **Borrar copia de seguridad**: borra esa copia, y después **Revertir Cambios** no tiene nada que restaurar. Una copia nueva solo se hace a partir de archivos del juego sin parches. Si los tuyos están parcheados, deja primero que Steam o el lanzador repare el juego.

Después de una actualización del juego, deja que el lanzador o Steam la termine y luego aplica otra vez tus parches. El programa hace solo una copia nueva, así que no necesitas **Borrar copia de seguridad** para eso. Si el juego no se inicia después de parchear, pulsa **Revertir Cambios**, o deja que el lanzador o Steam repare los archivos del juego.

<a name="smoother-problems"></a>

### Smoother: el parcheo falla, se cuelga o no cambia nada

Primero cierra el juego del todo y vuelve a iniciar el parcheo. Es el remedio habitual: el juego mantiene sus archivos bloqueados mientras está en ejecución. Si la ventana muestra un motivo, **Copiar Registro** lo copia para el soporte.

- Se cuelga al hacer la copia de seguridad: cierra el juego (mira también en el Administrador de tareas), reinicia el PC si hace falta e inicia el parcheo otra vez. La copia en sí es pequeña y solo necesita un momento, así que no esperes mucho.
- `Cannot find bundle`: el juego sigue abierto. Ciérralo y aplica otra vez.
- `Read range out of bounds`: los archivos del juego están dañados o no encajan entre sí. Deja que Steam o el lanzador reparen el juego, pulsa **Borrar copia de seguridad**, luego **Cargar Datos** y aplica otra vez.
- Windows no deja que POEFixer escriba en la carpeta del juego: puede que el antivirus proteja esa carpeta. Permite ahí a POEFixer.
- El disco está casi lleno: deja unos 200 MB libres en el disco del juego. Si el parcheo falla o se interrumpe, el juego queda como estaba.
- El mensaje `Invalid GGPK file: first record is not GGPKRecord` significa que el archivo elegido no es el `Content.ggpk` del juego, o que el archivo está dañado. Elige el archivo correcto. Si es el correcto, deja que el lanzador repare el juego.
- El parcheo fue un éxito pero el juego se ve igual: comprueba en **Ruta de Archivo GGPK / Juego:** que es el archivo del juego que inicias. Los PC con el juego de Steam y el independiente, o con los dos juegos de Path of Exile, tienen varios.

<a name="launcher"></a>
<a name="15-launcher-limited-user"></a>

### Usuario limitado: ejecutar el juego con otro usuario de Windows

Lo recomendamos si usas POEFixer sin comerciar, por ejemplo por el radar, el Atlas o AutoPot: el juego se ejecuta entonces con un usuario de Windows aparte y no puede analizar tus otros programas. Es una precaución más, no una promesa, y no ayuda contra un baneo por comercio automático. Un usuario de Windows es distinto de tu cuenta de Path of Exile.

1. Abre **Usuario limitado** en la fila superior. La página tiene el título **Usuario Limitado**.
2. En **Seleccionar Usuario**, elige un usuario de Windows, o pulsa **Crear Nuevo** y define su nombre y contraseña.
3. En **Ruta del Juego:**, selecciona el ejecutable del juego. Para una instalación de Steam, selecciona steam.exe.
4. Pulsa **Iniciar Juego**.

Mientras Windows crea o borra un usuario, lee la lista o inicia el juego, la página muestra una línea sobre ello y sus botones esperan; el resto de POEFixer sigue funcionando. El primer inicio de un usuario nuevo puede tardar un minuto o más mientras Windows prepara su perfil.

Si no se puede crear un usuario o iniciar el juego, la ventana dice por qué y qué hacer. A menudo es una de estas causas: el juego está en una carpeta personal como Escritorio o Documentos, que el nuevo usuario no puede abrir; la contraseña no cumple las reglas de Windows; o POEFixer está en un disco que no es NTFS.

**Eliminar** quita el usuario seleccionado. **Gestionar Todos** enumera los usuarios de Windows de este PC, y **Eliminar** ahí quita la cuenta de Windows para siempre, con todos sus archivos. No borres un usuario que no conozcas.

<a name="plugins"></a>
<a name="18-plugins"></a>

## Plugins

Los plugins añaden herramientas opcionales a POEFixer. Se instalan, actualizan y quitan en **Plugins → Gestor de plugins**, la primera pestaña de **Plugins**. Cada plugin instalado tiene su propia pestaña al lado.

**Todos los plugins del Gestor de plugins son gratis.** Funcionan en la versión gratuita, sin clave, y no hay nada que comprar para ellos. No necesitas ninguno para usar POEFixer: instala solo los que quieras.

¿Buscas un plugin antiguo? La ventana de Runeshape forma parte de [Ninja Pricer](#ninja-pricer). Contar muertes y Hiveblood forma parte de [Farm Counter](#farm-counter). El ayudante de Expedition y la guía de la campaña no son plugins: están en la pestaña **Radar**.

<a name="plugin-manager"></a>

### Instalar y actualizar plugins

1. Abre **Plugins → Gestor de plugins**.
2. En **Disponibles**, pulsa **Instalar** junto al plugin que quieres. Se descarga, se comprueba y se activa.
3. Abre la pestaña propia del plugin y elige qué muestra. **Activado**, en la parte superior de la pestaña, activa o desactiva el plugin.

Para encontrar un plugin, escribe parte de su nombre o de su descripción en el campo de búsqueda que hay encima de **Instalados**. **Instalados** y **Disponibles** muestran entonces solo los plugins que coinciden; el botón × al final del campo los vuelve a mostrar todos.

Los plugins muestran su texto en el idioma del programa que elijas en **Configuración → Configuración**.

Cuando hay actualizaciones, **Actualizaciones**, en la parte superior del Gestor de plugins, muestra cuántas. Pulsa **Actualizar todos** para instalar todas las actualizaciones, o **Actualizar** junto a un plugin en **Instalados**. En la pestaña propia de un plugin, su versión aparece a la derecha de **Activado**; cuando existe una versión más reciente, ahí aparece el botón **Actualizar a …**.

Una actualización recarga el plugin en su sitio. Sus ajustes y su estado activado o desactivado se conservan. **Eliminar** desactiva un plugin y borra su carpeta, incluidos sus ajustes. Si una actualización falla, la versión que tienes sigue funcionando. **Eliminar** también funciona con un plugin que no se cargó.

**Comprobar ahora** busca actualizaciones enseguida. En **Ajustes**, dentro del Gestor de plugins, elige si POEFixer comprueba al arrancar, con qué frecuencia comprueba mientras está en ejecución y si las actualizaciones se instalan automáticamente.

Cada comprobación, descarga, instalación y error del Gestor de plugins se anota en **Registros del Sistema**, en líneas que empiezan por `[Plugins]`.

Para cambiar el orden de las pestañas de los plugins, arrastra un plugin de **Instalados** por el tirador a la izquierda de su nombre y suéltalo donde deba ir: las pestañas siguen la lista. Haz clic en el nombre de un plugin para abrir su página en GitHub.

<a name="plugin-problems"></a>

### Cuando un plugin está en pausa, detenido o no cargado

Si un plugin causa un problema, POEFixer lo detiene, y una línea debajo del nombre del plugin, en su pestaña y en **Instalados**, dice por qué y qué hacer. Tu elección de usar el plugin se conserva en todos los casos:

- Ralentiza el overlay: se pausa 30 segundos y luego vuelve a arrancar solo; sus ajustes siguen disponibles. Tras tres pausas en 10 minutos se queda apagado hasta que pulses **Volver a activar** en su pestaña o reinicies POEFixer. Desactiva las opciones del plugin que no necesites.
- POEFixer se cerró mientras el plugin se cargaba: el plugin se omite en el siguiente inicio. Instala su actualización si el Gestor de plugins ofrece una (un plugin actualizado se carga solo). Si POEFixer se cerró por otro motivo, pulsa **Volver a cargar**.
- Se colgó o bloqueó POEFixer: la primera vez solo ves un aviso. Si vuelve a ocurrir en un plazo de 7 días, POEFixer arranca sin el plugin: actualízalo, o pulsa **Volver a activar** para iniciarlo ahora. Si habías desactivado el plugin, no ves ningún aviso, y en su lugar muestra **Volver a cargar**: el plugin se carga y sigue desactivado.
- Se hizo para otra interfaz de plugins: no se carga. Actualízalo en el Gestor de plugins; la actualización se carga en el siguiente inicio.
- Una actualización pide reiniciar: reinicia POEFixer para usar la nueva versión.

Si el problema vuelve una y otra vez y no hay actualización, avisa al autor del plugin o desactiva el plugin en su pestaña.

<a name="plugins-364"></a>

### Después de actualizar a POEFixer 364

Las compilaciones de plugins hechas para versiones antiguas de POEFixer ya no se cargan. Sus pestañas muestran **Obsoleto**, y el Gestor de plugins los marca como **Requiere actualizar**. Pulsa una vez **Actualizar todos** en el Gestor de plugins. Los ajustes de tus plugins se conservan.

<a name="plugins-from-github"></a>

### Plugins de otros autores

1. Abre **Plugins → Gestor de plugins → Añadir desde GitHub**.
2. Pega la dirección del repositorio de GitHub del autor y pulsa **Añadir**.

El plugin se instala y se comprueban sus actualizaciones junto con los demás. El repositorio aparece en **Tus fuentes**. POEFixer no revisa los plugins de otros autores: añade solo plugins de autores en los que confíes.

<a name="farm-counter"></a>

### Farm Counter: registra tu farmeo

Farm Counter muestra el botín del mapa y de la sesión, el valor estimado, las muertes, el oro y la experiencia.

- Usa **Statistics** (Estadísticas) para repasar recorridos y sesiones, incluidos los modificadores de los mapas y el botín.
- Elige **Visible item rows** (Filas de objetos visibles) para acortar la lista en pantalla. Los montones más valiosos aparecen primero; las filas ocultas siguen contando en los totales y en el historial.
- Añade un precio personalizado a un objeto que no tenga una estimación útil.
- Activa el indicador compacto de experiencia para ver el nivel, la experiencia por hora y la experiencia del mapa actual.
- **Reset XP measurement** (Restablecer medición de XP) reinicia la medición de experiencia por hora. Conserva la experiencia del mapa actual, el botín y el historial de farmeo.
- `--` en lugar de una cantidad significa que todavía no hay datos de precios.

![Pestaña de ajustes de Farm Counter](https://i.imgur.com/s2aMu84.png)

Las penalizaciones por muerte reducen la experiencia neta. Los cronómetros se pausan con el menú de pausa del juego en solitario, y el tiempo de farmeo activo se pausa después de un rato en el escondite. Volver al mismo mapa continúa su recorrido.

Los objetos que mueves entre la mochila y un alijo, el tuyo o el del gremio, no cuentan como botín en ningún sentido, aunque el alijo esté dentro de la zona, como en The Burning Monolith (El monolito ardiente) o en el Simulacro. Las Vaal Ruins (Ruinas vaal), delante del Templo de Atziri, y el Monastery of the Keepers (Monasterio de los protectores) no cuentan como mapas. Se necesita la versión 1.1.3 del plugin o una más reciente.

La ventana también muestra tu Hiveblood y tus [cristales del templo](#farm-counter-crystals). Los dos están activados desde que instalas el plugin; sus opciones están en las pestañas **Hiveblood** (Sangre de colmena) y **Atziri** del propio plugin.

<a name="farm-counter-crystals"></a>

### Farm Counter: cuántos cristales del templo tienes

El plugin gratuito Farm Counter muestra cuántos cristales para el Templo vaal tienes. El juego los llama Energised Crystals (cristales energizados), y los consigues en los Vaal Beacons (focos vaal). El plugin los llama **Atziri Beacons** (Focos de Atziri).

1. Abre **Plugins → Gestor de plugins** y pulsa **Instalar** junto a Farm Counter. El contador está activado desde que instalas el plugin.
2. Ve a un mapa y mira la ventana del contador, que al principio está cerca de la esquina superior izquierda. La línea con la gema naranja son tus cristales. "17 / 60 (+2)" significa que tienes 17 y que has conseguido 2 de ellos en este mapa.

El plugin busca el número en los mapas, no en una ciudad ni en el escondite, así que allí puede faltar. En un mapa, la línea puede tardar alrededor de medio minuto en aparecer. La ventana se oculta mientras tienes el ratón encima.

**¿No ves la línea?** Abre **Plugins** y la pestaña Farm Counter. **Activado**, en su parte superior, tiene que estar marcado. Después comprueba:

- **Settings** (Configuración): **Show the counter window** (Mostrar la ventana del contador) está marcado.
- **Atziri**: **Show Atziri Beacons overlay** (Mostrar focos de Atziri en el overlay) está marcado y **Show as separate window** (Mostrar en ventana separada) no lo está. La ventana separada es solo una barra sin el número.
- **Atziri**, en **Live** (En vivo), mientras estás en un mapa: "Current: 17 / 60" (Actual: 17 / 60) significa que funciona. "Beacon counter not visible yet" (El contador de focos aún no es visible) significa que todavía no ha encontrado el número. Energiza un Vaal Beacon y espera medio minuto; eso puede ayudar. Si el texto no cambia mientras estás en un mapa, envía al soporte una captura de pantalla de la pestaña **Atziri**.

<a name="farm-counter-beacon-sound"></a>

### Farm Counter: activar o quitar el sonido tras un Vaal Beacon

El pitido corto que suena en un mapa después de completar un Vaal Beacon (foco vaal) viene del plugin Farm Counter, no del juego. Suena cada vez que sube tu contador de focos de Atziri.

A partir de la versión 1.1.6 del plugin, el sonido está desactivado cuando lo instalas. La actualización no cambia tu ajuste: si el sonido ya estaba activado, sigue activado hasta que lo quites.

1. Abre **Plugins** y la pestaña Farm Counter.
2. En esa pestaña, abre **Atziri**.
3. Desmarca la casilla **Sound on beacon gain** (Sonido al ganar un foco) para quitar el sonido, o márcala para activarlo.

Para conservar el sonido pero oírlo más bajo, deja la casilla marcada y baja **Volume** (Volumen), que está debajo; **Test** (Probar) reproduce el sonido. Los dos solo aparecen mientras la casilla está marcada. El contador de focos funciona igual sin el sonido.

<a name="ninja-pricer"></a>

### Ninja Pricer: ver precios estimados

Los precios dentro del juego vienen de este plugin gratuito. Sin él no ves ninguno.

1. Abre **Plugins → Gestor de plugins** y pulsa **Instalar** junto a Ninja Pricer.
2. En su pestaña, abre **Overlay Toggles** (Overlays) y marca dónde deben aparecer los precios: **Show prices on dropped items** (Mostrar precios en los objetos del suelo), **Show prices in inventory** (Mostrar precios en el inventario), **Show prices in stash** (Mostrar precios en el alijo), **Ritual**, **NPC shops** (Tiendas de PNJ), **Reward chests** (Cofres de recompensa), **Runeshape**.
3. Elige tu liga en **Configuración → Configuración → Precios**.

**Un objeto no tiene precio:**

- El precio mínimo de **Display Settings** (Visualización) oculta los objetos baratos. Ponlo en **0** para verlo todo.
- Solo tienen precio los objetos que figuran en la fuente de precios: objetos monetarios y materiales similares, únicos, gemas sin tallar y gemas de apoyo de linaje. Las gemas de habilidad normales y los objetos raros con sus propios modificadores no lo tienen.
- Las recompensas únicas del Ritual ya tienen precio. Si las tuyas no muestran nada, actualiza POEFixer y pulsa **Actualizar todos** en el Gestor de plugins.

**No es posible:** un total de todo el inventario o del alijo. El plugin pone precio a cada objeto por separado.

Una ventana de Runeshape aparte compara recompensas al lado del juego. **Runeshape window** (Ventana de Runeshape), en **Overlay Toggles**, la activa o desactiva. En una zona sin Runeshapes no tiene nada que mostrar.

Un cofre de recompensa es un cofre que abre una ventana de objetos, como War Spoils, donde te llevas uno de ellos. Los precios ahí necesitan POEFixer 415 o posterior y Ninja Pricer 1.1.0 o posterior; se activan o desactivan con **Reward chests** en la pestaña **Overlay Toggles** del plugin.

Elige una moneda de visualización y un valor mínimo para reducir el ruido. El mínimo se aplica al valor del montón entero o de la recompensa. Cada moneda de visualización tiene su propio mínimo; **0** desactiva ese mínimo.

La moneda que usas para mostrar precios no lleva etiqueta de precio en sus propios objetos. Por ejemplo, si eliges Divine se ocultan las etiquetas de los orbes divinos.

Los precios son estimaciones. Revisa el objeto y las publicaciones actuales de comercio antes de tomar una decisión cara.

<a name="foretold-rewards"></a>

### Foretold Rewards: planifica el Rite of the Nameless

1. Instala el plugin. **Show window** (Mostrar ventana) en su pestaña está activado al principio. Si cerraste la ventana, márcalo otra vez: el plugin lo recuerda.
2. En el juego, abre el Atlas y aplica la Head of the King, de modo que se vea la línea morada del Rite. La ventana solo aparece entonces.
3. Pulsa **Find best path** (Buscar la mejor ruta) para ver las 100 rutas más valiosas, la mejor primero. O pasa el ratón por un mapa y pulsa Ctrl+Alt para hacerlo el comienzo de la ruta; Esc lo suelta.
4. Para buscar una recompensa concreta, escribe su nombre en el campo de búsqueda y pulsa **Search** (Buscar).
5. Elige los mapas en el juego en el orden de la ruta. El plugin no los elige por ti.

**No encuentra rutas, o el botón no hace nada:** espera a que diga que los precios están cargados, desplaza un poco el Atlas hacia todos los lados para que el juego lo cargue y pulsa **Find best path** otra vez. En la página **Exclusions** (Exclusiones), mira si has excluido mapas o biomas. Si habías hecho de un mapa el comienzo con Ctrl+Alt, suéltalo con Esc.

**¿Por qué solo 100 rutas?** **Find best path** comprueba todas las rutas que puede formar en la parte cargada del Atlas y después muestra las 100 más valiosas. Según las estimaciones del plugin, ninguna ruta que se queda fuera vale más que la última de la lista. Ningún ajuste cambia ese 100. **Search** es distinto: muestra las rutas con la recompensa que has escrito, no solo las 100 mejores, así que puede mostrar más. Úsalo también para recompensas sin precio, como "+25% Tribute" (Tributo +25%): en **Find best path** cuentan como 0.

**Ocultar rutas baratas:** no hay ningún ajuste de valor mínimo. Las rutas están de la mejor a la peor, así que las baratas están al final.

Una ruta contiene solo mapas que el juego te deja elegir. Si el plugin dice que un número de "branch(es) stop at the edge of the loaded atlas" (ramas terminan en el borde del atlas cargado), aleja la vista y planifica otra vez. Son caminos que quedaron cortados, así que cuantos menos, mejor. Los valores son estimaciones; un único muy raro tiene un valor provisional. El plugin no planifica el primer Rite de un personaje. Si las ramas siguen deteniéndose en el borde con el atlas alejado del todo, llevan a mapas más allá de la parte explorada, que no pueden estar en una ruta.

<a name="ritual-helper"></a>

### Ritual Helper: aplaza las recompensas que quieres

1. En la pestaña del plugin, marca los objetos que quieres, o define un **Minimum value** (Valor mínimo) para que las recompensas caras se elijan solas.
2. En el juego, abre la ventana de favores (Favours). Las recompensas elegidas reciben un marco.
3. Cierra el menú de POEFixer y pulsa el botón **DEFER** (RESERVAR) de la ventana.

**Un atajo en vez del botón: sí.** Asigna **Defer hotkey** (Tecla rápida) en **Clicking** (Clics), en la pestaña del plugin, por ejemplo una tecla de función o un botón lateral del ratón. Funciona mientras la ventana de favores está abierta. Si no ves este ajuste, actualiza el plugin.

**El botón solo funciona a la segunda pulsación, o el plugin dice que el modo reserva está desactivado o que el juego perdió el foco:** era un fallo de versiones antiguas y está corregido desde la 1.6.7. Pulsa **Actualizar todos** en el Gestor de plugins.

**No se encontró el reloj de arena:** actualiza primero el plugin. Si el mensaje sigue, activa a mano el modo reserva en el juego y después pulsa DEFER o tu atajo.

**El plugin dice que no se reservó nada o solo una parte:** el juego rechazó las demás recompensas. No tienes suficiente Tributo, llegaste al límite de objetos reservados, o un objeto es demasiado barato para reservarlo otra vez. Cuando falta Tributo, se reservan primero las recompensas más valiosas.

Se detiene cuando haces clic derecho, pulsas Esc, mueves el ratón, abres el menú de POEFixer o cuando el juego pierde el foco.

<a name="plugin-list"></a>

### Plugins disponibles

Todos son gratis.

| Plugin | Para qué ayuda |
|---|---|
| Amanamu Void Alert | Marca los monstruos del abismo Amanamu (Lightless Well) con un anillo, una etiqueta y una flecha en el borde; el color indica si el monstruo sigue dentro de su nube de vacío |
| Auto My Aim | Mueve el cursor sobre el mejor monstruo cercano mientras mantienes una tecla o tras un interruptor, para que las habilidades se lancen hacia él; usa la línea de visión y la prioridad por rareza y vida. Solo apunta: las habilidades las sigues pulsando tú. Se pausa con el menú Escape o el árbol de pasivas abierto |
| Belt Toggle On Buff | Te quita el cinturón y te lo vuelve a poner solo (por ejemplo un Headhunter, para librarte de un buff robado de parpadeo o de caminante) cuando muere cerca un monstruo Walker o aparece un nuevo buff de modificador robado |
| Buff Overlay | Muestra los buffs y estados de habilidad elegidos como iconos, cargas, tiempo restante o tu propio texto en cualquier sitio de la pantalla, con vista previa en vivo y colocación arrastrando |
| Build Planner | Muestra en el juego una build de Path of Building: los siguientes puntos del árbol pasivo, el objeto de la build al pasar el ratón por una ranura de equipo, y las habilidades de la build con sus gemas de apoyo; pega un enlace de build (pobb.in, poe.ninja, Maxroll o Mobalytics) o un código de Path of Building y las pistas aparecen enseguida. No carga los archivos de build del Build Planner propio del juego. Las indicaciones del equipo necesitan ratón y teclado, no un mando |
| Example Plugin | Una referencia para desarrolladores de plugins; no hace falta para jugar |
| Farm Counter | Registra los recorridos de mapas: valor del botín, tiempo de mapa, muertes, oro y experiencia por hora, con historial ([detalles](#farm-counter)) |
| Follow Bot | Permite que tu segundo personaje siga a un líder que nombres, rodeando paredes y a través de transiciones y portales; también puede usar habilidades, recoger botín y usar el alijo ([detalles](#follow-bot)) |
| Foretold Rewards | Muestra con precio las recompensas que el Rite of the Nameless puede ofrecer en cada mapa del Atlas, para que puedas planificar una ruta ([detalles](#foretold-rewards)) |
| GGPK Explorer | Una herramienta avanzada que explora y extrae los archivos de contenido del juego; no hace falta para jugar |
| Get Back My Zoom | Recupera un alejamiento de cámara mucho mayor, quita la niebla del Atlas, revela el mapa entero y amplía el radio de luz; se deshace al desactivarlo |
| Ground Effects | Dibuja círculos de colores a su tamaño real sobre los efectos de suelo peligrosos: suelo electrizado, helado y ardiente, nubes cáusticas y tus propias reglas |
| Ninja Pricer | Muestra precios en los objetos soltados, en los del inventario y el alijo, en la tienda del Ritual, en las tiendas de PNJ, en los cofres de recompensa y en las recompensas de Runeshape ([detalles](#ninja-pricer)) |
| Pick My Loot | Recoge los objetos del suelo que marques, o cualquiera por encima de un precio que definas, los más cercanos primero, usando los precios de POEFixer; se pausa con paneles abiertos, cerca de enemigos, en la ciudad y en el menú |
| Quick Stash | Pasa a tu inventario todos los objetos que resalta el cuadro de búsqueda del alijo: escribe en el cuadro y pulsa el botón **TAKE** (TOMAR) que hay encima. También pone toda tu mochila en el alijo, el vendedor o la ventana de intercambio que esté abierta con **Transfer** (Transferir). Los dos son botones en la pantalla; no hay atajo para ellos |
| Radar | Una vista de mapa aparte y más sencilla de monstruos, PNJ, cofres, salidas y el mapa transitable; los ajustes principales del mapa están en la pestaña **Radar** |
| Ritual Helper | Resalta en la ventana de favores las recompensas del Ritual que quieres, muestra sus precios y las aplaza todas con un clic o con un atajo ([detalles](#ritual-helper)) |
| Sekhema Helper | Puntúa cada sala de la Trial of the Sekhemas, sugiere la mejor ruta hasta el jefe y la marca en el mapa; no completa la prueba por ti |
| Skill DPS | Muestra el DPS que da el propio juego para cada habilidad sobre los iconos de tu barra de habilidades, además de una lista opcional y movible de todas las habilidades evaluadas, esbirros incluidos |
| Tablet Helper | Resalta las Precursor Tablets en tu inventario, alijo, alijo del gremio y ventanas de mercaderes, coloreadas por tipo y filtradas por bonificaciones, valores y usos restantes |
| Tablet Reforge | Saca del alijo las Precursor Tablets que hayas elegido, las reforja de tres en tres en el banco de la Forgemaster y devuelve los resultados ([detalles](#tablet-reforge)) |
| Waystone Helper | Marca las waystones de tu inventario y alijo con insignias de cantidad de afijos, estadísticas de mapa y grupos de afijos, bordes de color según tus propias reglas y un desglose al pasar el ratón |
| Where Are You Going | Dibuja anillos en el suelo alrededor de los monstruos raros y únicos, coloreados por rareza; unas líneas opcionales muestran adónde va cada uno |

<table>
<tr><td align="center" valign="top"><b>Buff Overlay</b><br><a href="https://i.imgur.com/Q5siU9Q.png"><img src="https://i.imgur.com/Q5siU9Q.png" alt="Pestaña del plugin Buff Overlay" width="420"></a></td><td align="center" valign="top"><b>Build Planner</b><br><a href="https://i.imgur.com/Plc3ib2.png"><img src="https://i.imgur.com/Plc3ib2.png" alt="Pestaña del plugin Build Planner" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ground Effects</b><br><a href="https://i.imgur.com/vP7hqTA.png"><img src="https://i.imgur.com/vP7hqTA.png" alt="Pestaña del plugin Ground Effects" width="420"></a></td><td align="center" valign="top"><b>Pick My Loot</b><br><a href="https://i.imgur.com/v5AWXdG.png"><img src="https://i.imgur.com/v5AWXdG.png" alt="Pestaña del plugin Pick My Loot" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Ritual Helper</b><br><a href="https://i.imgur.com/R05Gdjw.png"><img src="https://i.imgur.com/R05Gdjw.png" alt="Pestaña del plugin Ritual Helper" width="420"></a></td><td align="center" valign="top"><b>Sekhema Helper</b><br><a href="https://i.imgur.com/mB121Wf.png"><img src="https://i.imgur.com/mB121Wf.png" alt="Pestaña del plugin Sekhema Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Skill DPS</b><br><a href="https://i.imgur.com/yVfwf4y.png"><img src="https://i.imgur.com/yVfwf4y.png" alt="Pestaña del plugin Skill DPS" width="420"></a></td><td align="center" valign="top"><b>Tablet Helper</b><br><a href="https://i.imgur.com/xGzzM6t.png"><img src="https://i.imgur.com/xGzzM6t.png" alt="Pestaña del plugin Tablet Helper" width="420"></a></td></tr>
<tr><td align="center" valign="top"><b>Waystone Helper</b><br><a href="https://i.imgur.com/e4FYdJc.png"><img src="https://i.imgur.com/e4FYdJc.png" alt="Pestaña del plugin Waystone Helper" width="420"></a></td><td></td></tr>
</table>

Los plugins pueden cambiar entre versiones. La pestaña de cada plugin explica sus propios ajustes.

<a name="follow-bot"></a>

### Follow Bot: un segundo personaje que te sigue

Follow Bot mueve tu segundo personaje con entradas reales de teclado y ratón. Solo actúa mientras la ventana del juego está delante y el menú de POEFixer está cerrado. Úsalo dentro de las reglas del juego.

**Dos personajes en un PC: no.** Solo la ventana de delante recibe las entradas, así que el seguidor no puede funcionar en segundo plano junto a tu propia partida. Necesita un segundo PC o una máquina virtual con su propia copia del juego y de POEFixer.

**¿Funciona ahora?** Sí. La versión 1.0.7 del plugin reparó los fallos que llegaron con la versión 1.0 del juego. Si tienes una anterior, pulsa **Actualizar todos** en el Gestor de plugins. Algo que aún no puede hacer: entrar en la arena de un jefe cuya puerta se ha cerrado detrás del líder.

1. En el juego, haz clic en un hueco libre de la barra de habilidades y elige «Solo mover» (Move only) en la lista. La tecla de ese hueco ahora hace caminar al personaje. El bot espera la T, así que asigna esa tecla al hueco en Options → Input, o usa otra tecla que no haga nada más.
2. Instala y activa Follow Bot y abre su pestaña. En **General**, escribe el nombre del personaje líder y pon la tecla de ese hueco como tecla de movimiento.
3. Colócate cerca del líder y pulsa F8 para iniciar o parar. La tecla Pause detiene todas las acciones enseguida.

Tu propia entrada de ratón o teclado en el juego lo pausa un momento. Cuando se queda quieto, su ventana de estado dice por qué. No se pueden seguir los viajes del líder por waypoint o punto de control. El botín, las habilidades, el alijo y la reaparición tienen sus propias páginas en la pestaña. Un botón o una tecla que mantienes pulsados cuentan todo el tiempo que los mantienes.

<a name="tablet-reforge"></a>

### Tablet Reforge: reforjar tabletas de una vez

1. Quédate en tu escondite con el alijo y el banco de la Forgemaster a la vista. Cierra el inventario y todos los demás paneles del juego.
2. Vacía tu bolsa de todo lo que quieras conservar encima: cuando el ciclo devuelve los resultados, pone en el alijo todos los objetos de tu bolsa.
3. En la pestaña del plugin, elige las categorías de tabletas y los modificadores que conservar.
4. Pulsa **Start automatic cycle** (Iniciar ciclo automático). No toques el ratón hasta que termine. Si el menú de POEFixer está dentro del overlay del juego, ciérralo antes de empezar; una ventana de menú separada se minimiza sola.

Esc lo detiene en cualquier momento. Las tabletas santificadas nunca se cogen. Si se para solo, la línea de estado nombra el motivo; saca las tabletas que hayan quedado en el banco antes de empezar otra vez.

<a name="settings"></a>
<a name="5-settings"></a>
<a name="1-status"></a>

## Ajustes, actualizaciones y notificaciones

**Configuración** tiene dos páginas: **Configuración** y [Notificaciones](#notifications).

![Configuración → Configuración con idioma, apariencia, rendimiento y precios](https://i.imgur.com/y8VzOCZ.png)

Los ajustes del comercio están en [Comercio → Configuración](#trade-settings).

<a name="general-settings"></a>

### Ajustes generales y de rendimiento

Todos están en **Configuración → Configuración**.

| Ajuste | Qué hace | Predeterminado |
|---|---|---|
| **No buscar el juego** | POEFixer nunca busca el juego. Para PC que solo comercian con [Packages](#packages) | desactivado |
| **Selección manual de proceso** | Eliges tú el juego en la lista. Desactivado, POEFixer toma la ventana del juego que está encima cuando se conecta | desactivado |
| **FPS de la interfaz** | Con qué frecuencia se dibujan el menú y el overlay, 30-240 | 60 |
| **Hz de consulta del juego** | Con qué frecuencia se lee el juego. Más alto reacciona más rápido, más bajo usa menos tiempo de procesador | 60 |
| **Dibujar el overlay con** | **Automático**, **Tarjeta gráfica** o **Procesador** ([congelaciones en combates](#help)). Funciona después de reiniciar | **Automático** |
| **Prioridad de GPU para el overlay** | Windows dibuja primero el overlay cuando el juego usa toda la tarjeta gráfica. Algunos controladores se vuelven inestables con esto. Funciona después de reiniciar | desactivado |
| **Mostrar overlay de FPS** | Una ventana pequeña con los FPS y la frecuencia de consulta | desactivado |
| **Siempre visible** | Mantiene el overlay visible cuando otra ventana está delante del juego | desactivado |
| **Menú en ventana separada** | El menú es una ventana propia ([más](#separate-menu-window)) | activado |
| **Modo Streamer** | Oculta las ventanas y las notificaciones de POEFixer a los programas de grabación y de compartir pantalla, como OBS o Discord. Tú las sigues viendo | desactivado |
| **Tema** | Ocho temas de color | **Medianoche** |
| **Escala de fuente** | Tamaño de todo el texto del menú | 1.0 |

<a name="updates"></a>

### Actualizaciones del programa

Cuando hay una actualización disponible, POEFixer abre una ventana con los cambios. **Más tarde** aplaza una actualización que no es obligatoria.

1. Pulsa **Actualizar** y espera a la descarga.
2. Pulsa **Iniciar la nueva versión**. POEFixer guarda tus ajustes, se cierra y se abre de nuevo en la nueva versión.

El archivo antiguo del programa se conserva junto al nuevo con la terminación .bak. Si cerraste la ventana, haz clic en la versión amarilla del extremo derecho de la fila superior para abrirla otra vez.

Con **Actualización obligatoria** no hay forma de saltárselo: esa versión ya no se puede usar. Si la descarga falla, la ventana dice por qué; pulsa **Reintentar**. Si vuelve a fallar, comprueba la conexión a internet, el espacio libre en disco y tu antivirus, o descarga el programa desde [poefixer.trade](https://poefixer.trade/download/latest?product=poe2) ([GitHub](https://github.com/POEFixer/PoeFixer/releases/latest/download/PoeFixer.zip)).

<a name="languages"></a>

### Idioma del programa y del juego

POEFixer ofrece los diez idiomas de Path of Exile 2: inglés, portugués de Brasil, ruso, tailandés, alemán, francés, español, japonés, coreano y chino tradicional. Elige el idioma del programa en **Configuración → Configuración → Idioma y apariencia**. Si antes usabas ucraniano o chino simplificado, POEFixer cambió a ruso o a chino tradicional y te lo dijo una vez.

**Un mensaje dice que falta `Resources\language\en.json` o que está dañado:** el programa no encuentra sus archivos de texto. Se inició desde dentro del archivo comprimido, o solo se copió el .exe. Descomprime todo el archivo en una carpeta normal e inicia POEFixer ahí. Si el archivo vuelve a desaparecer, añade esa carpeta a las excepciones de tu antivirus.

**Signos de interrogación en vez de letras:** elige inglés en **Idioma**, y pon en **Idioma del juego** el idioma en el que de verdad funciona tu juego. Después reinicia POEFixer.

Para añadir otro idioma, pulsa el botón redondo **+** junto al selector de idioma, elige el idioma y para qué es la traducción (el programa o un plugin), y suelta tu archivo de traducción en el formulario o haz clic para elegirlo. El archivo es un archivo JSON con las mismas claves que el inglés, y el formulario muestra dónde encontrar ese archivo. POEFixer comprueba cada texto antes de guardar nada y enumera lo que falta o está mal. Esos textos se quedan en inglés, y el idioma se añade al final de la lista. La fuente se elige automáticamente, o puedes escoger una instalada en Windows. Los idiomas que se escriben de derecha a izquierda, y las escrituras con letras unidas como el árabe o el hindi, se pueden añadir pero no se muestran correctamente.

**Idioma del juego** es el idioma en el que funciona tu juego. El texto del juego que muestra POEFixer, como nombres de buffs, contenido del Atlas y nombres de habilidades y modificadores, lo usa. **Automático** lo detecta del juego, y la línea de debajo muestra lo que encontró, por ejemplo *Detected: English (a partir del archivo de ajustes del juego)*. Elige tú un idioma solo si la detección se equivoca. Los dos idiomas pueden ser distintos: los menús de POEFixer siguen el idioma del programa, y el texto del juego sigue el idioma del juego.

<a name="game-data"></a>

### Datos del juego

Después de iniciar sesión, POEFixer descarga los datos del juego que necesitan sus funciones: iconos del mapa y de los buffs, datos del Atlas y de Runeshape, listas de modificadores y descripciones de estadísticas, texto del juego en el idioma de tu juego y los datos de compatibilidad de Aspecto visual. El primer inicio lo descarga todo una vez; los siguientes solo comprueban si hay cambios. Cada descarga se verifica antes de instalarse.

Una franja sobre las pestañas muestra **Comprobando los datos del juego…**, después **Descargando datos del juego** con las partes, el tamaño y la velocidad, después **Instalando los datos del juego…**, y desaparece cuando termina. Cuando los datos del juego cambian más adelante, por ejemplo tras un parche del juego, POEFixer los descarga y los aplica en marcha, sin actualizar el programa ni reiniciar.

Hasta que llegan sus datos, una función muestra **Esperando los datos del juego**. Si la descarga falla, la franja dice **No se pudieron descargar los datos del juego** con el motivo y un botón **Reintentar**:

- sin conexión con el servidor: comprueba tu conexión a internet, el cortafuegos o la VPN y pulsa **Reintentar**.
- los datos descargados no pasaron la verificación: no se instaló nada; pulsa **Reintentar**.
- no se pudieron escribir los archivos: comprueba el espacio libre en disco, que se pueda escribir en la carpeta de POEFixer y que tu antivirus no bloquee POEFixer.
- el servidor respondió con un error: POEFixer lo intenta de nuevo solo.

<a name="mtx-changer"></a>

### Vista previa de MTX en local

Abre **Aspecto visual → MTX Changer** y activa **Activar**; pasa el ratón por el **?** que tiene al lado para una explicación breve. Abre una MTX en la tienda del juego y pulsa EQUIP para aplicar su vista previa local. La línea de debajo del interruptor muestra el estado, por ejemplo **Listo — usa EQUIP en el juego**, **Esperando los datos del juego** hasta que lleguen sus [datos del juego](#game-data), o **No disponible para esta versión del juego** cuando la versión del juego no es compatible. El Cursor Pack no tiene botón EQUIP: elige sus cursores en la lista **Cursor**. Esta elección es temporal, y **Cursor del juego** vuelve al cursor seleccionado en el juego. Desactiva la opción para recuperar el aspecto anterior. Esto no compra cosméticos ni los añade a tu cuenta.

Si una vista previa no funciona, la línea bajo el interruptor dice qué ayuda: por ejemplo reiniciar el juego, abrir otra vez el MTX en la tienda y pulsar EQUIP, o cerrar otra copia de POE2Fixer que ya muestra MTX en este juego.

**"Las vistas previas de MTX no funcionarán hasta que reinicies el juego. Reinicia el juego."** Normalmente, el juego que está en marcha conserva todavía un cambio de una ejecución anterior de POEFixer o de otra herramienta. Desactivar el interruptor y volver a activarlo no ayuda.

1. Cierra el juego por completo. Comprueba en el Administrador de tareas que ya no está.
2. Cierra otras copias de POEFixer y otras herramientas que cambien el juego o dibujen encima de él.
3. Inicia el juego otra vez y entra con tu personaje.

Si la línea sigue ahí, pasa el ratón por ella y envía al soporte una captura de pantalla con el código de la descripción emergente, junto con el [registro](#logs).

<a name="effect-removal"></a>

### Quitar efectos visuales

Abre **Aspecto visual → Ocultar efectos**. En **Efectos que ocultar**, marca los efectos que no quieres ver y activa **Activar**. **Habilidades actuales** enumera las habilidades de tu personaje y de sus criaturas cargadas en ese momento; **Todos los efectos** enumera todos los efectos por categoría, con **Buscar** y ordenación por las cabeceras de columna. Las dos listas comparten una misma selección. **Seleccionar todo** y **Deseleccionar todo** se aplican a los resultados mostrados con la búsqueda y los filtros actuales; **Borrar selección** desmarca todo. Los efectos se ocultan solo en tu pantalla y los archivos del juego no se cambian; un efecto que comparten varias habilidades se oculta para todos los personajes. Tu selección se conserva mientras la opción está desactivada. La línea de debajo del interruptor muestra el estado, como **Listo**, **Ocultación de efectos activa**, **Esperando los datos del juego** o **No disponible para esta versión del juego**. Los efectos elegidos que no existen en esta versión del juego siguen guardados y se cuentan en una nota; los demás siguen ocultos.

![Aspecto visual → Ocultar efectos con la lista de efectos](https://i.imgur.com/iMyacOf.png)

<a name="burning-ground"></a>

### Quitar el suelo ardiente, las explosiones o un efecto molesto

**Suelo ardiente: sí.** Se puede ocultar, también en la versión gratuita. El fuego del suelo es un efecto propio. Ocultar la habilidad que lo enciende (Oil Grenade, Flameblast) no lo quita.

1. Abre **Aspecto visual → Ocultar efectos → Todos los efectos**.
2. Escribe `grd_burning` en la búsqueda. El suelo ardiente común es la entrada que termina en `grd_zones/grd_burning01.ao`. Márcala.
3. Activa **Activar**.
4. Si queda algo de fuego, marca los demás resultados uno por uno. Una habilidad con un efecto de tienda (MTX) tiene su propio fuego: su entrada tiene la categoría **Cosméticos**.

Cuidado: el suelo ardiente de los monstruos y de los mapas también puede volverse invisible, y sigue haciendo daño. El plugin gratuito Ground Effects, en cambio, dibuja un círculo alrededor del suelo peligroso.

**Cualquier otro efecto, por ejemplo un tornado (twister) o la explosión de una habilidad:**

1. Usa la habilidad, después abre **Habilidades actuales** y márcala. O busca su nombre en inglés en **Todos los efectos**.
2. Si queda una parte del efecto, está guardada con otro nombre: marca los resultados relacionados uno tras otro hasta que desaparezca.

**Cadáveres de monstruos:** no hay ningún interruptor que los oculte.

Si la línea de debajo del interruptor dice **No disponible para esta versión del juego**, espera a una actualización de POEFixer. En [Smoother](#smoother) solo se pueden elegir uno a uno los efectos de habilidades.

<a name="game-graphics"></a>

### Reducir los gráficos del juego

Abre **Aspecto visual → Juego**. En **Ajuste de calidad**, el control deslizante ofrece seis modos, desde **Original** hasta **Sin imagen**, que oculta el mundo y la interfaz del juego; cualquier modo distinto de **Original** activa **Activar reducción gráfica**. En **Mundo**, **Iluminación y pantalla** e **Interfaz** también puedes elegir por separado: ocultar el mundo o solo sus partículas, estelas, calcomanías o terreno, congelar las actualizaciones de sombras, desactivar los efectos de pantalla o el antialiasing SMAA, u ocultar la interfaz del juego. Desactiva **Activar reducción gráfica** para ver los gráficos originales; tus elecciones se conservan. POEFixer sigue visible; **Restaurar original** desactiva la reducción y borra las elecciones de esta pestaña. Los ajustes de Windows no se ven afectados. La ganancia de FPS depende de tu hardware y de la escena.

![Aspecto visual → Juego con el Ajuste de calidad y las opciones gráficas](https://i.imgur.com/5W5Juiq.png)

**"No se pudo aplicar la reducción gráfica."** POEFixer no ha podido aplicar su cambio al juego que está en marcha. Lo que has elegido en esta pestaña no es la causa. Si la línea desaparece a los pocos segundos, todo está bien. Si sigue ahí:

1. Cierra el juego por completo. Comprueba en el Administrador de tareas que ya no está.
2. Cierra otras copias de POEFixer y otras herramientas que cambien el juego o dibujen encima de él.
3. Inicia el juego otra vez y entra con tu personaje. La línea debería cambiar a **La reducción gráfica está activa.**

Si aun así sigue ahí, pasa el ratón por la línea: la descripción emergente muestra un código. Envía al soporte una captura de pantalla con ese código, porque el registro no lo contiene. Di también qué antivirus, overlays y herramientas para el juego usas.

<a name="game-text-editor"></a>

### Editar el texto del juego

Abre **Aspecto visual → Editor de texto**, entre **Juego** y **Otros**, y activa **Activar cambios de texto**. Elige una categoría como **Todo el texto**, **Modificadores**, **Objetos**, **Habilidades**, **Interfaz**, **Misiones y diálogos** o **Mundo**, y busca un texto con **Buscar texto del juego**, o usa **Añadir texto exacto** para escribirlo exactamente como lo muestra el juego. Selecciónalo y define **Color del texto**, **Negrita**, **Cursiva**, **Subrayado**, **Ajuste de tamaño**, **Fuente** o **Color del contorno**, o escribe un texto nuevo en **Sustituir texto**; conserva los marcadores de números como `{0}` donde los tenga el original. **Vista previa** muestra el contenido y el color; la fuente, el tamaño y la disposición del juego pueden ser distintos. Pulsa **Aplicar** para usar tus cambios; **Descartar borrador** descarta los cambios que aún no has aplicado. La búsqueda no distingue mayúsculas y minúsculas. Los textos se cargan cuando abres la página, y eso tarda un momento.

Un cambio se aplica en todos los sitios donde aparece el mismo texto. **Tus cambios** enumera lo que has modificado: **Restablecer este texto** quita un cambio y **Restablecer todo** los quita todos. La lista de textos sigue el idioma del juego, y un cambio que hiciste en un idioma del juego también se aplica al mismo texto en otro; un cambio sin equivalente allí queda en pausa. Los cambios solo afectan a lo que ves; los archivos del juego no se cambian.

![Aspecto visual → Editor de texto con la búsqueda de texto del juego](https://i.imgur.com/3UeiBXQ.png)

<a name="game-others"></a>

### Otros cambios visuales del juego

Abre **Aspecto visual → Otros**, justo después de **Editor de texto**. Las opciones están agrupadas en **Delirium**, **Atlas**, **Monstruos**, **Mapa de la zona**, **Clima**, **Recogida automática** e **Identificador del juego**. Los interruptores visuales de abajo están desactivados de forma predeterminada y solo afectan al juego; los ajustes de Windows no cambian.

- **Eliminar la niebla de Delirium** oculta la niebla durante Delirium. Si la niebla sigue: comprueba que esta casilla está marcada y que tu POEFixer está actualizado. Después de una actualización del juego, esta pestaña puede estar desactivada hasta que POEFixer sea compatible con la nueva versión del juego. La otra vía es el parche **Eliminar Niebla de Delirium** de [Smoother](#smoother).
- **Silenciar la música de Delirium** silencia solo la música de Delirium. La demás música y los efectos de sonido siguen sonando.
- **Eliminar la niebla del Atlas** oculta la niebla del Atlas y deja visibles los nodos de mapa y la interfaz. No muestra el Atlas entero: el juego solo envía los mapas hasta cierta distancia ([más](#atlas-hideouts)).
- **Mostrar las barras de vida de todos los monstruos** muestra barras de los monstruos vivos, incluidos aliados e invocaciones, respetando las reglas de visibilidad del juego y la distinción entre aliados y enemigos.
- **Revelar el mapa de la zona** muestra el mapa entero de la zona. Las partes sin explorar se ven más tenues. El límite azul sigue mostrando por dónde has explorado.
- **Quitar efectos climáticos** oculta la lluvia, la nieve y los efectos atmosféricos. La niebla de Delirium tiene su propia opción.

Estas opciones son independientes de las selecciones de **Ocultar efectos** y del ajuste gráfico de **Juego**. Desactiva las opciones una a una para que dejen de aplicarse desde esta pestaña, o usa **Restablecer todo** para recuperar los valores predeterminados de esta pestaña. Tus ajustes de las demás pestañas se conservan. Si no se pueden leer los ajustes guardados de esta página, todas las opciones están desactivadas hasta que pulses **Restablecer todo**.

<a name="auto-loot"></a>

### Recogida automática: recoger objetos sola

Activa **Recoger objetos automáticamente** en **Aspecto visual → Otros → Recogida automática**; está desactivado de forma predeterminada. El **Radio de recogida** se mide en casillas de la cuadrícula del juego, de 1 a 200, con **100** de forma predeterminada. Los objetos que oculta tu filtro de botín nunca se recogen, aunque **Alt** muestre sus etiquetas.

Los tres ajustes siguientes están detrás de **Más ajustes**.

**Ignorar los objetos que he soltado** está activado de forma predeterminada. Protege los objetos que tu personaje suelte y que POEFixer observe después de conectarse al juego. Los objetos que ya estaban en el suelo cuando empieza el seguimiento aún se pueden recoger. Si no se pueden distinguir objetos coincidentes, o al seguimiento le falta información, los objetos dudosos se dejan donde están mientras esta opción está activada.

Elige una tecla para activarlo y desactivarlo en **Atajos → Atajos del sistema**. No hay ninguna tecla asignada de forma predeterminada; la tecla solo funciona durante la partida con el menú de POEFixer cerrado.

**Intentos de recogida** fija el límite por objeto, de 1 a 20, con **3** de forma predeterminada. Si se envían esos intentos y el objeto sigue en el suelo, aparece en el juego un aviso de inventario lleno durante 5 segundos. Ese objeto se omite en la zona actual; la recogida continúa con los demás. Al recoger un objeto, tu personaje puede moverse hacia él.

Pulsa **Configurar aviso** para mantener visible una vista previa mientras está abierto el menú de POEFixer. Arrastra el mensaje para moverlo y usa su engranaje para cambiar su aspecto; estos ajustes se guardan. Elige **Cerrar** en el menú del engranaje o cierra el menú de POEFixer para ocultar la vista previa. Cerrar la vista previa no desactiva la recogida automática; los avisos normales siguen durando 5 segundos.

Para detener la recogida automática, desmarca **Recoger objetos automáticamente** o pulsa tu tecla.

<a name="game-identifier"></a>

### Identificador del juego: un ID de hardware aleatorio

**Aspecto visual → Otros → Identificador del juego → Usar un ID de hardware aleatorio** está desactivado de forma predeterminada. Activado, el juego lee un valor aleatorio en lugar del ID de hardware de este PC. No tiene nada que ver con tu clave de POEFixer.

- El valor se crea una vez y se guarda. Sigue igual hasta que pulses **Regenerar**.
- Un valor nuevo se usa la próxima vez que el juego lee su ID, por ejemplo en el siguiente inicio de sesión.
- **Copiar** copia el valor guardado.
- Al desactivar la opción se recupera el valor original.

**A menudo no funciona.** Tiene que coincidir con la versión exacta del juego y la actualizamos con menos frecuencia que el resto del programa, así que tras la mayoría de las actualizaciones del juego no coincide. No cuentes con ella.

POEFixer no promete nada sobre lo que esto hace para una cuenta del juego. Úsalo bajo tu propio riesgo.

<a name="separate-menu-window"></a>

### Tener el menú en su propia ventana

**Configuración → Configuración → Menú en ventana separada** está activado de forma predeterminada: el menú es una ventana normal fuera del juego, por ejemplo en un segundo monitor. El radar, las barras de vida, los overlays de los plugins y los demás overlays del juego siguen dibujándose sobre el juego por su cuenta.

- Mueve y cambia el tamaño de la ventana del menú como cualquier otra ventana. POEFixer recuerda dónde la pusiste. Siempre se abre en un monitor conectado.
- El atajo del menú y el icono de la bandeja muestran y ocultan la ventana del menú. Al minimizarla se oculta en la bandeja. Al cerrarla se cierra POEFixer.
- Para mover una ventana del overlay, como el indicador de luz del Wildwood o las barras de vida y maná, haz clic primero en la ventana del menú y después arrastra la ventana del overlay. Al hacer clic en el juego esto termina. Para colocarla fuera del juego, usa su botón de engranaje ([Colocar las ventanas de información](#info-windows)).
- Con **Siempre visible**, la ventana del menú se queda por encima de las demás. Mientras POEFixer hace clic él mismo en el juego (comercio, inicio de sesión automático), una ventana de menú que esté sobre el juego se oculta y vuelve después.
- Un plugin compilado para un POEFixer antiguo pausa en este modo su parte del juego (su overlay y lo que hace en el juego) hasta que lo actualices en el **Gestor de plugins**.

Desactiva la opción para volver a tener el menú dentro del overlay del juego.

<a name="info-windows"></a>

### Colocar las ventanas de información

Las ventanas que muestran información tienen un botón de engranaje: el contador de FPS, el indicador de luz del Wildwood, las ventanas de runas y recompensas de Expedition, las barras de vida y maná, y las ventanas de los plugins actualizados, como Runeshape, Farm Counter o Skill DPS. El engranaje está en la barra de título de la ventana, o en su esquina superior derecha cuando señalas una ventana que no la tiene. En el juego se muestra mientras puedes hacer clic en la ventana, en la mayoría de ellas mientras el menú de POEFixer está abierto.

Haz clic en el engranaje para:

- **Bloquear ventana**: la ventana ya no se puede mover ni cambiar de tamaño hasta que la desbloquees.
- **Modo overlay del juego**: activado de forma predeterminada. Desactívalo para sacar la ventana del juego. Entonces se queda por encima en cualquier sitio de tus pantallas, por ejemplo en un segundo monitor, se ve igual que en el juego y puedes arrastrarla en cualquier momento. Actívalo otra vez para devolver la ventana al juego.
- **Restablecer posición**: devuelve la ventana a su sitio predeterminado.
- **Cerrar**: oculta la ventana. Vuelve a activarla con su opción de mostrar en el menú.

Cada ventana recuerda su posición por separado dentro y fuera del juego, también después de reiniciar.

<a name="prices"></a>

### Elegir los precios correctos

Abre **Configuración → Configuración → Precios**.

1. En **Liga de precios**, elige la liga en la que de verdad juegas.
2. En **Fuente de precios preferida**, elige **poe.ninja** o **poe2scout**. Si no responde, POEFixer prueba la otra para la misma liga.
3. Mira en la línea de estado qué liga y qué fuente están cargadas ahora.

**Los precios están mal o son antiguos, o el estado nombra una fuente distinta de la que elegiste:** tu PC no puede llegar a la fuente de precios, así que POEFixer usa la otra fuente o los últimos precios que tiene. Comprueba primero la liga y después reinicia POEFixer. Si sigue igual, activa una VPN o usa otra conexión a internet.

Estos precios se usan en todas partes: en Ninja Pricer, Ritual Helper, Farm Counter, Foretold Rewards y en el radar.

Los precios se actualizan automáticamente, y la lista de ligas también: las ligas terminadas salen de ella y aparecen las nuevas. Cuando termina una liga que el programa eligió por ti, pasa a la liga nueva del mismo tipo (una liga HC a la nueva liga HC), y una línea bajo el estado nombra las dos. Una liga que elegiste tú sigue seleccionada y se muestra como no disponible cuando termina: elige una actual. Si el estado dice que los datos son de caché o que no están disponibles, puede que las estimaciones sean antiguas o falten.

<a name="notifications"></a>
<a name="13-notifications"></a>

### Recibir avisos

Abre **Configuración → Notificaciones**.

Las notificaciones de escritorio son ventanas emergentes en este PC, también sobre el juego:

- **Habilitar notificaciones de escritorio** (activado de forma predeterminada) las activa o desactiva.
- **Posición** y **Tiempo de visualización (seg)** (3-30, predeterminado 10) definen dónde y cuánto tiempo se muestran; **Habilitar sonido** añade un sonido.
- **Mostrar icono del objeto**, **Mostrar precio**, **Mostrar vendedor** y **Mostrar mods del objeto** eligen qué contiene un aviso de compra. Con **Extensión del navegador** no hay imagen del objeto.
- **Notificación de prueba** muestra una ahora.
- Un clic en una notificación abre POEFixer. Mientras el programa hace clic por sí mismo en el juego, las notificaciones dejan pasar los clics.

Cada búsqueda tiene su propia casilla **Activar notificaciones** en sus [ajustes](#search-settings).

Los avisos por Telegram y Discord necesitan una licencia de pago:

1. Pulsa **Vincular Discord** o **Vincular Telegram** y sigue los pasos.
2. Marca los eventos que quieras: **Problemas del juego durante el comercio**, **Inventario lleno**, **Pestaña del alijo llena**, **Actualización disponible**, **Límite de gasto alcanzado**, **Moneda no encontrada en el alijo**, **Comercio detenido** y los del [Intercambio de objetos](#currency-exchange).
3. Pulsa **Probar**.

Los mensajes que surgen mientras no hay conexión con nuestro servidor llegan después. Si Windows no puede abrir tu navegador para la vinculación, el programa copia el enlace: pégalo tú en un navegador.

Si el navegador dice "This Link Was Already Used or Has Expired", la última página se cargó por segunda vez o pasaron más de diez minutos hasta que confirmaste. Si el programa muestra tu cuenta de Discord, todo está hecho. Si no, pulsa **Vincular Discord** otra vez. Si dice "Too Many Attempts", espera antes 15 minutos.

¿Recibes en Discord mensajes privados que no quieres, por ejemplo con cada versión nueva? Desmarca aquí ese evento, **Actualización disponible** para las versiones nuevas; se guarda al momento y vale para Discord y Telegram. No pulses **Desvincular Discord** para eso: el rol Legend y el color del nombre vienen del Discord vinculado y de la clave de pago, no de los mensajes. El programa sigue mostrando su propia ventana de actualización. Las casillas y el Telegram vinculado pertenecen a la clave. Con una clave nueva, vincula el mismo Discord a ella: las casillas pasan desde tu clave anterior, y Telegram también si usas la clave nueva en el mismo PC. En otro PC, o en uno donde también se usó una clave con otro Discord, vincula Telegram de nuevo.

![Configuración → Notificaciones con avisos de escritorio, Discord, Telegram y eventos](https://i.imgur.com/H4RFiGK.png)

<a name="help"></a>

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| No veo el menú de POEFixer | Pulsa Insert, o la tecla de menú que hayas elegido. O haz clic en el icono de POEFixer junto al reloj de Windows. |
| El programa no se inicia, se cierra enseguida o se borró | Mira [El programa no se inicia](#does-not-start). |
| POEFixer no encuentra el juego | Mira [El programa no encuentra el juego](#game-not-found). |
| POEFixer dice que ya hay otra copia en ejecución | Mira [Dos copias](#second-copy). |
| Mis ajustes desaparecen después de reiniciar | Descomprime el programa en una carpeta normal donde Windows le permita escribir archivos, e inícialo ahí. |
| No puedo iniciar sesión | Mira [Problemas al iniciar sesión](#sign-in-problems). |
| Una función está bloqueada | La página dice por qué. Mira [Gratis, de pago y comercio por paquetes](#free-and-paid). |
| La superposición del mapa, las barras de vida o un plugin no muestran nada | Entra con tu personaje en PoE 2, activa la función y comprueba que **No buscar el juego** está desactivado en **Configuración → Configuración**. Con varias ventanas del juego, elige la correcta en **Selección manual de proceso**. Si sigue sin mostrar nada, reinicia POEFixer. Packages por sí solo no ofrece los overlays de la ventana del juego. |
| Un overlay dejó de funcionar después de una actualización del juego | Espera: vuelve con los nuevos [datos del juego](#game-data) o con una actualización de POEFixer. Deja POEFixer abierto o inícialo más tarde. |
| El overlay de un plugin está mal o falta | Pulsa **Actualizar todos** en **Plugins → Gestor de plugins**. |
| El radar no muestra Abismos ni cajas fuertes | Mira [Lo que el radar no puede mostrar](#radar-limits). |
| La búsqueda del Atlas no encuentra un mapa o una Guarida de jugador | Mira [Encontrar Guaridas de jugador](#atlas-hideouts). |
| POEFixer usa mucho procesador, o el juego va más lento | Baja **FPS de la interfaz** y **Hz de consulta del juego** en **Configuración → Configuración**, y desactiva los overlays y plugins que no necesites. Para más FPS en el juego, mira [Smoother](#smoother) y [Gráficos del juego](#game-graphics). |
| El propio overlay o el menú va lento, muy por debajo de **FPS de la interfaz** | **FPS de la interfaz** es solo un límite máximo. Desactiva los plugins uno por uno y observa **Mostrar overlay de FPS**: uno de ellos puede ser la causa. Después prueba la otra opción en **Dibujar el overlay con** y reinicia. |
| Los objetos se recogen solos | Desactiva la [recogida automática](#auto-loot) en **Aspecto visual → Otros**, o el plugin Pick My Loot. |
| El overlay se congela unos segundos en combates intensos | Abre **Configuración → Configuración** y pon **Dibujar el overlay con** en **Procesador**, después reinicia POEFixer. Si prefieres seguir con la tarjeta gráfica, activa en su lugar **Prioridad de GPU para el overlay**; algunos controladores gráficos se vuelven inestables con esto. |
| POEFixer se reinicia y dice que el controlador gráfico dejó de responder | Con **Dibujar el overlay con** en **Automático** se reinicia una vez, y el procesador dibuja el overlay durante los 7 días siguientes. Si sigue reiniciándose, elige **Procesador** en **Configuración → Configuración** y reinicia POEFixer. Actualiza también el controlador gráfico. |
| Un aviso dice que la lectura de la memoria del juego está en pausa o esperando | Deja POEFixer abierto: sigue cuando el servidor responde. Después de un parche del juego, puede que el servidor todavía no tenga los datos de la nueva versión, y el radar, las barras de vida, AutoPot y el comercio a través de la ventana del juego los esperan. Si el aviso pide una actualización, actualiza POEFixer. |
| Una función muestra **Esperando los datos del juego** | Espera a que termine la franja sobre las pestañas después de iniciar sesión. Si muestra un error, sigue su motivo y pulsa **Reintentar** ([Datos del juego](#game-data)). |
| El texto del juego está en el idioma equivocado | Comprueba **Idioma del juego** en **Configuración → Configuración** ([Idioma del programa y del juego](#languages)). |
| No se puede cambiar un ajuste | Detén las búsquedas y compras activas y vuelve a intentarlo. |
| Trade Bridge está desconectado o no está listo | Deja abiertos el navegador y POEFixer, inicia sesión en la web de comercio y mira la [guía de Trade Bridge](Trade-Bridge-ES#help). |
| El comercio dice que la sesión no es válida o que se deniega el acceso | Vuelve a iniciar sesión en la web de comercio. Si usas cookies, [copia valores nuevos](Trade-Cookies-ES). |
| Una búsqueda se queda en **Vinculando...** | Mira [Una búsqueda se queda en Vinculando](#search-does-not-connect). |
| **Fallo de Conexión** al iniciar una búsqueda | La ventana dice la causa y qué hacer. Casi siempre el sitio de comercio no aceptó tu sesión: inicia sesión en el sitio y copia un [POESESSID nuevo](Trade-Cookies-ES#copy). También puede ser que la búsqueda o la liga ya no exista, que el sitio esté caído o que una red lo bloquee. |
| **Cookies requeridas** | Escribe el **POESESSID** en **Comercio → Configuración** ([cómo](Trade-Cookies-ES)). |
| Una búsqueda muestra una cuenta atrás por límite de peticiones, o **Límite de tasa excedido** | Espera a que termine. Reconectar una y otra vez no quita el límite. Deja **Activar Límite de Peticiones** activado en **Comercio → Configuración**. Un límite solo pausa las búsquedas a las que afecta; con **Extensión del navegador** las pausa todas. |
| El personaje viaja pero no se compra nada | Pon la moneda en tu inventario, no en el alijo. Después repasa [Viaja cada vez pero nunca compra](#travels-but-does-not-buy). A menudo otro comprador fue más rápido: mira [Por qué no se compró un objeto](#trade-results). |
| No se compra ningún objeto | Con **Memoria (Modo Usuario)**, quédate en tu escondite o en una ciudad: las búsquedas se pausan en los mapas. Comprueba la liga de la búsqueda, el precio y los filtros de moneda, que el personaje esté listo, la moneda, el oro, el espacio del inventario y los Registros de comercio. |
| Packages pide un código o un personaje | Completa la petición en **Comercio → Configuración**. |
| Packages se detiene por poco oro | Repón el oro del personaje y vuelve a iniciar sesión. |
| Sin espacio para el objeto: trade detenido | Libera espacio del inventario en el juego (o activa **Auto-Almacenar**) y pulsa **Reanudar** en **Comercio → Enlaces**. |
| Un mensaje dice que el historial de compras está dañado o no se pudo abrir | El comercio sigue. Un archivo dañado se guarda como `trade_logs.db.corrupt` en `Configs\trade`, y empieza un historial nuevo. Si no se pudo abrir: cierra los programas que lo usan, comprueba el espacio libre en disco y tu antivirus, y vuelve a iniciar POEFixer. |
| Auto-Almacenar se detiene | Comprueba los nombres de las pestañas de destino, el espacio libre, las casillas protegidas y el acceso al cofre elegido. |
| Los precios parecen incorrectos | Comprueba la liga y la fuente cargada en [Precios](#prices), y si el valor es por unidad o por el montón entero. |

<a name="logs"></a>
<a name="16-logs"></a>
<a name="17-debug-poe-2"></a>

### Registros y pedir ayuda

Para un problema de compra, abre **Comercio → Enlaces**, después los registros de la búsqueda, y encuentra el objeto. Una entrada muestra qué pasó y cuánto duró cada paso. El campo de búsqueda encuentra objetos por nombre, tipo base o vendedor. **Borrar** en las páginas de estadísticas borra los propios registros de comercio, porque las estadísticas se calculan con ellos.

![Entrada de los Registros de comercio abierta para ver las etapas del ciclo de compra y los modificadores del objeto](https://i.imgur.com/7BAxg09.png)

Para un problema del programa, abre **Registros del Sistema**, el último icono de la fila superior:

- Escribe en el campo de búsqueda para encontrar un mensaje.
- **Info**, **Adv**, **Err** y **Dbg** muestran u ocultan los mensajes por importancia. El botón **Filtros de categoría** elige la parte del programa.
- Haz clic derecho en la lista y elige **Copiar Todo** para copiar el registro entero, o **Copiar Línea** para un solo mensaje.
- **Guardar en archivo** escribe los mensajes que se muestran ahora en un archivo de la carpeta `Logs` y abre esa carpeta.
- **Borrar Filtrados** borra solo los mensajes que se ven ahora, **Borrar Todo** los borra todos.
- **Separar ventana** mantiene el registro a la vista mientras usas otras pestañas.

La lista empieza vacía en cada inicio del programa, así que guárdala antes de cerrar POEFixer.

Envía al soporte:

1. La versión del programa (extremo derecho de la fila superior).
2. La función y, para el comercio, el método de escaneo y la fuente de datos de comercio.
3. Qué hiciste, qué esperabas y qué pasó.
4. La hora del problema y el texto exacto del mensaje, mejor con una captura de pantalla.
5. El registro, copiado o guardado poco después del problema.

Para un problema al iniciar sesión, envía el texto de **Copiar registro**, o una captura de la ventana de error. Para el Atlas, envía un [informe del Atlas](#atlas-report).

Pulsa **Unirse a Discord** en el extremo derecho de la fila superior para contactar con el soporte. Nunca envíes tu contraseña, tu clave de licencia ni valores de cookies, y ocúltalos en las capturas. Abre **Depuración** solo si el soporte lo pide.

[Volver al índice](#contents) · [Todos los idiomas](Home) · [Trade Bridge](Trade-Bridge-ES) · [Cookies de comercio](Trade-Cookies-ES) · [TradeNode](TradeNode-ES)
