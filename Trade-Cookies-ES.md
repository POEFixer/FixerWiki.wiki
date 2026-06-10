[← Home](Home)

---

# Cookies de comercio

POE2Fixer necesita dos cookies de tu sesión del navegador en `pathofexile.com` para realizar solicitudes de comercio en tu nombre:

- `POESESSID` — tu token de sesión iniciada.
- `cf_clearance` — cookie de autorización anti-bot de Cloudflare.

Se ingresan manualmente en **Configuration → Settings → Trade Cookies**. Los valores se cifran en reposo (Windows DPAPI, vinculado a la máquina) y se mantienen en memoria dentro de un `SecureString` que se borra a sí mismo al salir de la aplicación.

## Selección de navegador

Las solicitudes de comercio se hacen pasar por un navegador real, y `cf_clearance` solo funciona junto con el navegador exacto que lo emitió. **Debe estar instalado Google Chrome o Firefox** — elige uno en el selector *Browser* en la parte superior de la sección Trade Cookies y copia siempre las cookies desde ese mismo navegador en este PC. POE2Fixer adapta automáticamente su identidad de comercio a la versión instalada del navegador seleccionado (las cookies de cualquier otro navegador, por ejemplo Edge, no pasarán la verificación del sitio de comercio).

## Cómo obtenerlas

1. Instala Google Chrome o Firefox y selecciona el mismo navegador en el selector *Browser*.
2. Abre `https://www.pathofexile.com/trade2/` en ese navegador e inicia sesión. Completa la verificación de Cloudflare si aparece.
3. Presiona **F12** para abrir DevTools → pestaña **Application** (Chrome) o pestaña **Almacenamiento** (Firefox) → **Cookies** → selecciona `pathofexile.com`.
4. Encuentra la fila `POESESSID`, haz doble clic en su **Value**, presiona **Ctrl+C**.

   *(Screenshot: DevTools mostrando POESESSID resaltado)*
5. En POE2Fixer, haz clic en el botón 📋 **Paste** junto a *POESESSID* en Settings.
6. Repite para `cf_clearance`, luego presiona **Comprobar cookies**.

## Comprobación de las cookies

El botón **Comprobar cookies** carga el sitio de comercio con tus cookies y verifica si se emite un `POETOKEN`:

- **POETOKEN recibido** — las cookies pasan completamente la verificación del sitio de comercio; ya puedes empezar.
- **POETOKEN no recibido** — aun así puedes continuar (el token es opcional y el comercio funciona sin él), pero si el comercio falla, pega cookies nuevas desde el navegador seleccionado y comprueba de nuevo.

## Cuándo actualizar

- `POESESSID` expira cuando cierras sesión en pathofexile.com en tu navegador, o después de algunas semanas de inactividad. Si el comercio deja de funcionar con HTTP 401, actualiza ambas cookies.
- `cf_clearance` expira después de ~1 hora de no uso, o cuando Cloudflare decide volver a desafiarte. Si el comercio devuelve HTTP 403, actualiza `cf_clearance`.

## Seguridad

- Almacenado como un único blob DPAPI: `Configs/general/cookies.dat`. El archivo es ilegible en cualquier otra máquina.
- El archivo `config.json` **no** contiene cookies (están separados para evitar fugas a través de una configuración en texto plano).
- La interfaz de configuración no permite copiar valores hacia afuera — la visualización enmascarada usa una etiqueta no-copiable, no un campo de texto. El botón de revelación muestra el valor en su lugar solo para verificación.


---

[← Home](Home)
