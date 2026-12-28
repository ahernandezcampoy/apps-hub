# 🚀 apps-hub

Lanzador central de aplicaciones web personales y familiares. Diseñado bajo una filosofía minimalista: **sin frameworks, sin dependencias npm y sin paso de compilación**.

🔗 **URL en producción:** <https://ahc-apps.vercel.app/>

## ✨ Características

* **Arquitectura cero-dependencias:** HTML5 + CSS3 + JavaScript puro, desplegado directamente como archivos estáticos.
* **PWA instalable y soporte offline:** Incluye `manifest.webmanifest`, iconos adaptativos (`any` y `maskable`), `apple-touch-icon` y un Service Worker mínimo (`sw.js`) con estrategia *network-first* para el HTML (priorizando siempre la lista `APPS` actualizada) y *stale-while-revalidate* para recursos propios.
* **Grid dinámico y responsivo:** Las tarjetas de las aplicaciones se renderizan automáticamente desde el array de configuración `APPS`.
* **Modo claro/oscuro automático:** Se adapta a las preferencias del sistema mediante `prefers-color-scheme: dark` y sincroniza el `theme-color` de la barra del navegador.
* **Buscador inteligente:** Filtrado en tiempo real sin distinción de tildes ni mayúsculas. Se muestra automáticamente cuando hay más de 3 aplicaciones registradas (`APPS.length > 3`).
* **Favicon integrado:** Icono SVG en línea (`data:image/svg+xml`) para evitar peticiones HTTP adicionales en pestañas de escritorio.

## 📁 Estructura del proyecto

```text
├── index.html             # Interfaz, estilos, lógica y registro del SW
├── manifest.webmanifest   # Metadatos de la PWA ("Apps Hub" / "Hub")
├── sw.js                  # Service Worker mínimo para caché offline
├── vercel.json            # Cabeceras HTTP (MIME del manifiesto y caché)
└── icons/                 # Iconos PNG para instalación en Android, escritorio e iOS
    ├── apple-touch-icon.png      (180×180, opaco)
    ├── icon-192.png              (192×192, any)
    ├── icon-512.png              (512×512, any)
    ├── icon-192-maskable.png     (192×192, maskable)
    └── icon-512-maskable.png     (512×512, maskable)
```

## 📱 Aplicaciones actuales

| Aplicación | Categoría (`tag`) |
| ----- | ----- |
| **MisCromos** | `Familia` |
| **Visor LEGO** | `Hobby` |
| **Juego de Matrículas** | `Juego` |

## 🛠️ Cómo añadir o editar una aplicación

Para gestionar las aplicaciones del hub, solo tienes que editar el array `APPS` dentro del bloque `<script>` de `index.html`.

Cada objeto del array sigue esta estructura:

```js
{
  name: "Nombre de la App",         // Título visible en la tarjeta
  description: "Breve descripción", // Texto explicativo
  url: "https://mi-app.vercel.app", // Enlace de destino
  icon: "🧩",                       // Emoji o icono representativo
  tag: "Categoría",                 // Etiqueta (ej. Familia, Hobby, Juego)
  color: "#3b82f6",                 // Color de acento en formato hex
  newTab: false                     // true para abrir en nueva pestaña, false en la misma
}
```

> **Nota sobre la caché:** Al añadir o editar tarjetas en `APPS` **no** necesitas tocar `sw.js`. Solo incrementa `CACHE_NAME` (p. ej., `apps-hub-v2`) si algún día sustituyes los iconos o cambias la lista `PRECACHE_URLS`.

Una vez guardado el cambio y hecho `push` a la rama `main`, el sitio se actualizará automáticamente.

## 🚀 Despliegue

El proyecto está desplegado en **Vercel** ([ahc-apps.vercel.app](https://ahc-apps.vercel.app/)) con integración continua desde la rama `main` de GitHub (`ahernandezcampoy/apps-hub`).

Configuración en Vercel:

* **Framework Preset:** `Other`
* **Build Command:** *(vacío)*
* **Output Directory:** `.`

El archivo `vercel.json` asegura `Content-Type: application/manifest+json` para `/manifest.webmanifest` y `Cache-Control: public, max-age=0, must-revalidate` en el HTML y en `sw.js` para evitar cachés obsoletas.

## 🗺️ Hoja de ruta

* [x] Conversión a PWA (`manifest.webmanifest` + `sw.js` + iconos) para poder instalarlo como app en móvil y escritorio.
* [ ] Filtros interactivos por etiqueta (`tag`).
* [ ] Accesos rápidos por teclado o favoritos fijados.
* [ ] Selector manual de tema (Claro / Oscuro / Sistema).

*Mantenido en `ahernandezcampoy/apps-hub`.*