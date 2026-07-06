# Dossier Académico — Dra. Nayeli Salgado Granados

Sitio estático (bilingüe EN/ES) del dossier académico, listo para GitHub Pages.

## Archivos

| Archivo        | Para qué sirve                                                        |
|----------------|-----------------------------------------------------------------------|
| `index.html`   | El dossier completo. Un solo archivo autocontenido (HTML + CSS + JS). |
| `.nojekyll`    | Le dice a GitHub Pages que sirva los archivos tal cual, sin procesarlos con Jekyll. **No lo borres.** |
| `404.html`     | Página que se muestra si alguien entra a una URL inexistente.         |
| `README.md`    | Este archivo (no se publica en el sitio).                             |

## Cómo publicarlo en GitHub Pages

### Opción A — Repositorio de usuario (recomendada: URL nsalgado86.github.io)
1. Crea (o usa) un repositorio llamado **`nsalgado86.github.io`**.
2. Sube todos los archivos de esta carpeta a la **raíz** del repositorio.
3. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
4. En 1–2 minutos el sitio queda en **https://nsalgado86.github.io/**

### Opción B — Repositorio de proyecto (URL con subruta)
1. Sube los archivos a cualquier repo, p. ej. `dossier`.
2. Activa Pages igual que arriba.
3. La URL será **https://nsalgado86.github.io/dossier/**

### Subir por la web (sin usar Git)
En el repositorio → botón **Add file → Upload files** → arrastra todos los archivos → **Commit changes**.

## Editar el contenido después

Todo el texto vive dentro de `index.html`. Ábrelo con cualquier editor (o el lápiz ✏️ de GitHub) y busca el texto a cambiar.

- El sitio es **bilingüe**. Cada texto traducible aparece dos veces:
  `<span data-en>English text</span><span data-es hidden>Texto en español</span>`
  Cambia el texto **entre** las etiquetas, sin tocar `data-en` / `data-es` / `hidden`.
- Los **botones** de evidencia se ven así:
  `<a class="doc-btn" href="https://drive.google.com/drive/my-drive" ...>Etiqueta<span class="arrow">↗</span></a>`
  - Para **enlazar** un botón: reemplaza la URL dentro de `href="..."` por el enlace real de Google Drive.
  - Para **renombrar**: cambia el texto antes de `<span class="arrow">`.
  - Para **quitar**: borra todo el `<a ...>...</a>`.
- Guarda siempre con codificación **UTF-8** (para acentos y ñ). El editor de GitHub ya lo hace.

## Enlazar los documentos probatorios

Por ahora todos los botones apuntan a una carpeta genérica de Drive
(`https://drive.google.com/drive/my-drive`). Sustituye cada `href` por el enlace
público de cada documento (constancia, diploma, PDF, etc.). Recuerda poner los
archivos de Drive como **"Cualquier persona con el enlace: Lector"** para que se
puedan abrir desde el sitio.
