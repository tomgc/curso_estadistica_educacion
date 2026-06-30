# Log de cierre — Andamiaje del sitio curso_estadistica_educacion

> **Nota de ubicación.** El encargo (Fase 6) pedía alojar este log en
> `50_documentacion/andamios/logs/`, ruta de la convención numerada de
> proyectos de datos. Este repo es un **sitio estático**, no un pipeline
> de datos numerado, así que esa ruta resultaba forzada. Por instrucción
> del propio encargo, el log se coloca en `logs/` y se deja constancia
> aquí de la decisión.

Fecha: 2026-06-30 · Modo: autónomo, secuencial, un solo turno.

---

## 1. Resumen

Andamiaje inicial del repositorio `curso_estadistica_educacion`: estructura
de carpetas, estilos compartidos copiados desde el curso hermano,
placeholders honestos de `index.html`, `glosario.html` y `datos/README.md`,
`.gitignore` mínimo, tres commits, push a `origin/main` y GitHub Pages
activado programáticamente. El sitio quedó **publicado y verificado**
(HTTP 200) en `https://tomgc.github.io/curso_estadistica_educacion/`.
No se diseñó temario ni contenido de módulos: eso queda fuera de este
encargo, para sesiones posteriores.

El encargo se ejecutó sin gates de detención. La única desviación entre lo
que decía la reconciliación del encargo y la realidad fue que la carpeta
**no estaba clonada** (no tenía `.git/`, solo el archivo del encargo); se
resolvió con `git init` local sobre el remoto vacío, sin necesidad de
clonar (ver punto 5).

## 2. Inventario de commits

| Hash | Tipo | Mensaje |
|------|------|---------|
| `504f8ca` | feat | andamiaje inicial del sitio — estructura, assets y placeholders |
| `dbb4584` | docs | incorporar encargo autonomo del andamiaje |
| _(este log)_ | docs | log de cierre del andamiaje |

Push: `git push -u origin main` exitoso. Antes de agregar este log,
`HEAD == origin/main == dbb4584` (verificado con `git rev-parse`).
El commit de este log se empuja en un push posterior, también verificado.

## 3. Cambios sustantivos (archivos creados)

```
curso_estadistica_educacion/
├── .gitignore              (.DS_Store, Thumbs.db)
├── index.html             (placeholder honesto, en construcción)
├── glosario.html          (placeholder honesto, en construcción)
├── assets/
│   └── estilos.css        (copia de curso_r_positron, 2 comentarios neutralizados)
├── datos/
│   └── README.md          (placeholder, sin CSV)
├── modulos/
│   └── .gitkeep           (carpeta vacía versionada)
├── logs/
│   └── andamiaje_curso_estadistica.md   (este log)
└── encargo_autonomo_curso_estadistica.md (provenancia; preexistente)
```

No se creó `soluciones/` (carpeta muerta en el hermano).
No se aplicó la convención numerada (`00_run_all.R`, `10_utils/`, etc.):
este repo es un sitio web, no un pipeline de R.

Detalle de `index.html`: usa las clases `.cabecera-curso`, `.fase`,
`.lista-modulos`, `.dato-clave` para paridad visual con el curso hermano;
título "Estadística descriptiva e inferencial aplicada a datos educativos";
subtítulo declara "Sitio en construcción"; sección "Estado actual";
enlace a `glosario.html`; convenciones genéricas. **No se inventaron**
número de módulos, horas ni fases temáticas.

Detalle de `glosario.html`: título "Glosario de funciones", nota de "en
construcción", enlace de vuelta al índice. Sin entradas fabricadas.

## 4. Bugs / incidencias

Ninguno. No hubo errores de parseo, push rechazado ni fallos de build.
El único matiz fue la latencia esperada del primer build de Pages
(~2 min en estado `building` antes de pasar a `built`).

## 5. Decisiones menores tomadas sin preguntar

1. **`git init` local en vez de `gh repo clone`.** La carpeta existía
   pero sin `.git/` (no era un clon real, solo contenía el encargo). El
   remoto estaba **vacío** (`isEmpty: true`, sin README). Clonar no
   aportaba nada; `git init` + `remote add` + rama `main` fue más limpio
   y sin riesgo de conflicto. Justificación: remoto vacío, sin trabajo a
   sobrescribir.
2. **Rama `main`.** El remoto estaba vacío (sin rama por defecto fijada);
   se usó `main` por paridad con `curso_r_positron`. No hubo `master` que
   renombrar.
3. **Neutralización de 2 comentarios en `estilos.css`.** El CSS copiado
   traía en comentarios "Curso de R y Positron — Estilos" (línea 2) y
   "Syntax highlighting (R)" (línea 203). Se reescribieron a
   "Curso de Estadistica Educativa — Estilos" y "Syntax highlighting"
   para que ningún archivo nuevo arrastrara branding del curso de R. Solo
   comentarios; cero impacto funcional.
4. **Carpeta `logs/` en vez de `50_documentacion/andamios/logs/`** (ver
   nota de ubicación al inicio).
5. **Commitear el encargo `.md`** (commit `dbb4584`) por provenancia y
   transparencia para el revisor. No se sirve como página; solo reside en
   el repo. Es nativo de esta carpeta, no arrastrado del hermano.

## 6. Auto-auditoría

- **`grep -ri` residual** sobre archivos nuevos (positron, rstudio,
  tidyverse, dplyr, ggplot, shiny, quarto, flextable, lme4, "22 modulos",
  "117 h", etc.): dos coincidencias, **ambas intencionales**, ninguna es
  residuo de copiar-y-no-limpiar:
  - `datos/README.md` → `curso_r_positron/datos/`: texto que el propio
    encargo (Fase 2.3) manda incluir como referencia de patrón.
  - `index.html` → "complementario al curso de R y Positron, pero
    independiente": encuadre honesto exigido por el contexto del encargo.
  - Ningún archivo arrastra nombres de paquetes R, "Positron" como
    entorno, ni referencias a módulos 1–22.
- **Parseo HTML**: `index.html` y `glosario.html` validados con
  `html.parser` → tags balanceados, sin etiquetas sin cerrar.
- **Verificación en producción**: HTTP 200 en raíz, `glosario.html` y
  `assets/estilos.css` (sitio autocontenido, el CSS carga).

## 7. Verificación de invariantes 🔒 (PASA/FALLA)

| Invariante | Resultado | Evidencia |
|-----------|-----------|-----------|
| No tocar `curso_r_positron/` en escritura | **PASA** | Solo lecturas (`cat`, `cp` origen, `find`). Cero `git add`/commit/edición en ese repo. |
| CSS y resaltado por **copia**, no por referencia cruzada | **PASA** | `cp` del `estilos.css`; el `<link>` apunta a `assets/estilos.css` local. Ningún `<link>`/`import` al otro repo. |
| Mismo patrón de resaltado pre-renderizado (clases `tok-*`, sin JS) | **PASA** | CSS copiado conserva las reglas `.tok-*`; HTML sin JS en runtime. (Aún no hay módulos con código resaltado; el andamiaje no introduce JS.) |
| Repo remoto **público** | **PASA** | `gh repo view` → `"visibility":"PUBLIC"`. No se modificó visibilidad. |
| Ningún dato real del SLEP | **PASA** | No se copió ningún `*.csv`; `datos/` solo tiene `README.md` placeholder. `find` confirma cero datasets. |

## 8. Estado de GitHub Pages

Activado **programáticamente** vía `gh api -X POST .../pages`
(`source: main / root`, `build_type: legacy`, `public: true`,
`https_enforced: true`). Build seguido por polling hasta `status: built`.
URL **activa y verificada**: `https://tomgc.github.io/curso_estadistica_educacion/`
(HTTP 200). **No quedó ningún paso manual pendiente** para Pages.

## 9. Pendientes abiertos

1. **Tokenizador de sintaxis** (Fase 2.2): el script `tokenizador.py`
   **no se encontró** en el entorno de ejecución (búsqueda con `find`
   bajo `/Users/tomgc/Projects` y `/Users/tomgc`). No se reconstruyó (el
   encargo lo prohíbe). Pendiente para la sesión de diseño de contenido:
   recuperarlo o reconstruirlo, considerando que los módulos de
   estadística probablemente necesiten resaltado de R **y además**
   notación matemática/LaTeX, que el tokenizador previo no contemplaba.
2. **Temario detallado**: número de módulos, horas, fases y contenido de
   cada módulo. Fuera de este encargo; es el trabajo principal de la
   próxima sesión.

## 10. Notas para el revisor

- El sitio es deliberadamente mínimo y honesto: los placeholders **no
  fabrican** metodología (módulos/horas/fases) que aún no existe.
- Para verificar localmente: abrir `index.html` en un navegador; el enlace
  al glosario y los estilos deben funcionar offline (sitio autocontenido).
- El `index.html` incluye un `.fase`/`.lista-modulos` con un único ítem
  placeholder ("Los módulos aparecerán aquí…") solo para mostrar la
  estructura; debe reemplazarse por los módulos reales cuando se diseñe
  el temario.
- Verificación de paridad estructural con `curso_r_positron`: misma hoja
  de estilos, mismas clases de layout, misma política de HTML
  autocontenido sin JS externo.
