# Papa Caliente 🥔💣

Juego de fiesta para el celular: contesta, pasa el teléfono… ¡y que no te explote!

## Archivos
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (juego, preguntas, sonidos) |
| `manifest.webmanifest` | Permite instalarla como app en el celular |
| `sw.js` | Hace que funcione sin internet |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Íconos para Android |
| `apple-touch-icon.png` | Ícono para iPhone |
| `favicon.png` | Ícono de la pestaña del navegador |

## Subir a GitHub Pages
1. Crea un repositorio nuevo, por ejemplo `papa-caliente`.
2. Sube **todos** estos archivos a la raíz del repositorio (no dentro de otra carpeta).
3. Ve a *Settings → Pages*, en *Branch* elige `main` y carpeta `/ (root)`, y guarda.
4. En un par de minutos queda en: `https://TU-USUARIO.github.io/papa-caliente/`

## Instalar en el celular
- **Android (Chrome):** abre la página → menú ⋮ → *Agregar a la pantalla principal* / *Instalar app*.
- **iPhone (Safari):** abre la página → botón Compartir → *Agregar a inicio*.

## Actualizar
Reemplaza `index.html` en GitHub con la versión nueva y, en `sw.js`, cambia `papa-caliente-v1` por `v2`, `v3`, etc. Así los celulares descargan la nueva versión.
