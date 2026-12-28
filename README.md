# 🚀 apps-hub

Lanzador central de aplicaciones web personales y familiares. Diseñado bajo una filosofía minimalista: **un único archivo estático**, sin frameworks, sin dependencias npm y sin paso de compilación.

🔗 **URL en producción:** [https://ahc-apps.vercel.app/](https://ahc-apps.vercel.app/)

## ✨ Características

* **Arquitectura cero-dependencias:** Todo vive en un único `index.html` (HTML5 + CSS3 + JavaScript puro).

* **Grid dinámico y responsivo:** Las tarjetas de las aplicaciones se renderizan automáticamente desde el array de configuración `APPS`.

* **Modo claro/oscuro automático:** Se adapta a las preferencias del sistema mediante `prefers-color-scheme: dark`.

* **Buscador inteligente:** Filtrado en tiempo real sin distinción de tildes ni mayúsculas. Se muestra automáticamente cuando hay más de 3 aplicaciones registradas (`APPS.length > 3`).

* **Favicon integrado:** Icono SVG en línea (`data:image/svg+xml`) para evitar peticiones HTTP adicionales.

## 📱 Aplicaciones actuales

| Aplicación | Categoría (`tag`) | 
| ----- | ----- | 
| **MisCromos** | `Familia` | 
| **Visor LEGO** | `Hobby` | 
| **Matrículas** | `Juego` | 

## 🛠️ Cómo añadir o editar una aplicación

Para gestionar las aplicaciones del hub, solo tienes que editar el array `APPS` dentro del bloque `<script>` de `index.html`.

Cada objeto del array sigue esta estructura:

```js
{
  name: "Nombre de la App",        // Título visible en la tarjeta
  description: "Breve descripción", // Texto explicativo
  url: "https://mi-app.vercel.app", // Enlace de destino
  icon: "🧩",                       // Emoji o icono representativo
  tag: "Categoría",                 // Etiqueta (ej. Familia, Hobby, Juego)
  color: "#3b82f6",                 // Color de acento en formato hex
  newTab: true                      // true para abrir en nueva pestaña, false en la misma
}
```

Una vez guardado el cambio y hecho `push` a la rama `main`, el sitio se actualizará automáticamente.

## 🚀 Despliegue

El proyecto está desplegado en **Vercel** ([ahc-apps.vercel.app](https://ahc-apps.vercel.app/)) con integración continua desde la rama `main` de GitHub (`ahernandezcampoy/apps-hub`).

Configuración en Vercel:

* **Framework Preset:** `Other`

* **Build Command:** *(vacío)*

* **Output Directory:** `.`

## 🗺️ Posibles mejoras futuras

* [ ] Filtros interactivos por etiqueta (`tag`).

* [ ] Conversión a PWA (`manifest.json` + service worker) para poder instalarlo como app en el móvil.

* [ ] Accesos rápidos por teclado o favoritos fijados.

* [ ] Selector manual de tema (Claro / Oscuro / Sistema).

*Mantenido en `ahernandezcampoy/apps-hub`.*