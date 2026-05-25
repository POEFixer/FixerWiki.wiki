[← Home](Home)

---

# Cookies de comercio

POE2Fixer necesita dos cookies de tu sesión del navegador en `pathofexile.com` para realizar solicitudes de comercio en tu nombre:

- `POESESSID` — tu token de sesión iniciada.
- `cf_clearance` — cookie de autorización anti-bot de Cloudflare.

Se ingresan manualmente en **Configuration → Settings → Trade Cookies**. Los valores se cifran en reposo (Windows DPAPI, vinculado a la máquina) y se mantienen en memoria dentro de un `SecureString` que se borra a sí mismo al salir de la aplicación.

## Cómo obtenerlas

1. Abre `https://www.pathofexile.com` en tu navegador habitual (Chrome, Edge o Firefox) e inicia sesión. Completa la verificación de Cloudflare si aparece.
2. Presiona **F12** para abrir DevTools.
3. Ve a la pestaña **Application** (Chrome / Edge) o **Storage** (Firefox) → **Cookies** → selecciona `pathofexile.com`.
4. Encuentra la fila `POESESSID`, haz doble clic en su **Value**, presiona **Ctrl+C**.

   *(Screenshot: DevTools mostrando POESESSID resaltado)*
5. En POE2Fixer, haz clic en el botón 📋 **Paste** junto a *POESESSID* en Settings.
6. Repite para `cf_clearance`.

## Cuándo actualizar

- `POESESSID` expira cuando cierras sesión en pathofexile.com en tu navegador, o después de algunas semanas de inactividad. Si el comercio deja de funcionar con HTTP 401, actualiza ambas cookies.
- `cf_clearance` expira después de ~1 hora de no uso, o cuando Cloudflare decide volver a desafiarte. Si el comercio devuelve HTTP 403, actualiza `cf_clearance`.

## ¿Por qué no hay un navegador integrado?

Las versiones anteriores usaban un Microsoft Edge WebView2 integrado para extraer estas cookies automáticamente. Eso añadía ~250 MB de runtime, dependía de un WebView2 Runtime instalado por separado y complicaba la compatibilidad anti-trampa. La entrada manual es una configuración única; los valores se almacenan cifrados y nunca abandonan tu máquina.

## Seguridad

- Almacenado como un único blob DPAPI: `Configs/general/cookies.dat`. El archivo es ilegible en cualquier otra máquina.
- El archivo `config.json` **no** contiene cookies (están separados para evitar fugas a través de una configuración en texto plano).
- La interfaz de configuración no permite copiar valores hacia afuera — la visualización enmascarada usa una etiqueta no-copiable, no un campo de texto. El botón de revelación muestra el valor en su lugar solo para verificación.


---

[← Home](Home)
