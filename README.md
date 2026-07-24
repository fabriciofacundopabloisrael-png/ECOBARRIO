# EcoBarrio JLO — APK + página de descarga

Este repositorio contiene:

- **`android/`** — un proyecto Android mínimo (WebView) que al abrirse carga directamente:
  `https://maestro-limpio-fase-3-ubicacion-credibilidadzip--renemarcosan71.replit.app/mapa`
- **`.github/workflows/build-apk.yml`** — compila el APK automáticamente en los servidores de GitHub (no aquí) cada vez que subes cambios, y lo publica en una release llamada `latest`.
- **`index.html`** — la página que se ve en GitHub Pages, con el botón de descarga. Detecta sola la última APK publicada, no hay que editar enlaces a mano.

## Puesta en marcha (una sola vez)

1. Crea un repositorio nuevo y vacío en GitHub (público).
2. Sube todo el contenido de esta carpeta a la rama `main`:
   ```bash
   git init
   git add .
   git commit -m "EcoBarrio JLO: app + página de descarga"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   git push -u origin main
   ```
3. Antes de que corra, ve a **Settings → Actions → General → Workflow permissions** y marca **"Read and write permissions"**. Guarda. (Sin esto, el workflow no puede crear la release.)
4. Entra a la pestaña **Actions** del repo en GitHub. El workflow "Build APK" se dispara solo con el push y compila el `.apk` (tarda 2–4 minutos la primera vez).
4. Cuando termine, revisa la pestaña **Releases**: debe existir una release `latest` con `app-debug.apk` adjunto.
5. Activa **GitHub Pages**: Settings → Pages → Source: rama `main`, carpeta `/ (root)`. Guarda.
6. Tu página de descarga queda en `https://TU-USUARIO.github.io/TU-REPOSITORIO/` — el botón va a encontrar la APK solo, porque `index.html` lee la última release vía la API pública de GitHub.

## Si cambias el link al que redirige la app

Edita la línea `targetUrl` en:
`android/app/src/main/java/com/fustamanteca/maestrolimpio/MainActivity.kt`

y vuelve a hacer push a `main` — el workflow recompila y actualiza la release automáticamente.

## Por qué se compila en GitHub y no en este chat

Generar un `.apk` real requiere el Android SDK y las dependencias de Google
(varios GB, descargados desde servidores de Google), algo a lo que este
entorno de chat no tiene acceso de red. Los runners de GitHub Actions sí
tienen acceso completo a internet, así que ahí se hace la compilación real
— es gratis para repos públicos y queda automatizado para siempre.

## Firma de la APK

El workflow genera un **debug APK**, firmado con la keystore de debug
estándar de Android. Se instala perfectamente en cualquier teléfono con
"orígenes desconocidos" permitido, pero si más adelante quieres publicarla
en Google Play vas a necesitar firmarla con una keystore de release propia
(eso si requiere pasos adicionales que no cubre este setup).
