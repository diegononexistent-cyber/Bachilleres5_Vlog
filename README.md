# Foro Bachilleres 5 · Cd. Juárez

Sitio no oficial, hecho por y para estudiantes. Se publica con GitHub Pages y usa Firebase (inicio de sesión con Google, base de datos y almacenamiento de imágenes).

## Estructura
- `public/index.html`: la página completa (lo que se publica).
- `public/config.example.js`: plantilla de configuración. El `config.js` real NO se sube.
- `firestore.rules`: reglas de la base de datos (pégalas en Firebase).
- `storage.rules`: reglas de las imágenes (pégalas en Firebase).
- `.github/workflows/pages.yml`: publica la página y crea `config.js` desde un secreto.

## Pasos

1. **Firebase**
   - *Authentication → Sign-in method*: activa **Google**.
   - *Firestore Database*: créala en modo producción y pega `firestore.rules` en *Rules*.
   - *Storage*: requiere el plan Blaze (pide tarjeta; con un foro chico el uso suele ser gratis). Pega `storage.rules` en *Rules*.
   - *Authentication → Settings → Authorized domains*: agrega `TU_USUARIO.github.io` y tu dominio propio. Sin esto, el inicio de sesión no funciona.

2. **GitHub**
   - Crea el repositorio (público, para que GitHub Pages sea gratis) y sube esta carpeta a la rama `main`.
   - *Settings → Secrets and variables → Actions → New repository secret*: nombre `FIREBASE_CONFIG_JS`, y en el valor pega el contenido completo de tu `config.js` (incluye `ADMIN_UIDS`).
   - *Settings → Pages → Build and deployment → Source*: elige **GitHub Actions**.
   - Haz un push a `main` (o ejecuta el flujo a mano). Al terminar, la página queda en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`.

3. **Dominio propio (opcional)**
   - Compra el dominio (por ejemplo en Porkbun o Namecheap).
   - En el DNS crea un registro CNAME de `www` a `TU_USUARIO.github.io`.
   - En *Settings → Pages → Custom domain* escribe tu dominio y activa *Enforce HTTPS*.
   - Agrega el dominio a *Authorized domains* en Firebase (paso 1).

4. **Recomendado: limitar la clave**
   - En Google Cloud Console → *Credenciales*, edita la clave de API de Firebase y restríngela a tus dominios (`https://TU_USUARIO.github.io/*` y tu dominio propio).

## Notas importantes
- La clave de Firebase para web **no es secreta** por diseño: el navegador la necesita y siempre se puede ver en la página publicada. Lo que protege los datos son las reglas (`firestore.rules` y `storage.rules`). El secreto de GitHub solo evita que la clave quede escrita en el repositorio.
- Las imágenes se muestran solo después de que un moderador las aprueba (botón "Imágenes por aprobar" en el panel de moderación).
- La URL de una imagen sin aprobar existe, aunque la página no la muestre. No subas nada sensible.
- Las reglas validan la estructura y el número de publicaciones, pero no el tamaño de cada texto; el límite de caracteres lo aplica la página.
- Antes de abrirlo a todo el plantel: aviso de privacidad, pruebas con dos cuentas (publicar, responder, reportar, bloquear, borrar) y cambiar la foto tomada de Street View por una propia.
