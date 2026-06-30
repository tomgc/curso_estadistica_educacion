# Encargo autónomo — Inicializar repo curso_estadistica_educacion

## 0. Contrato

**Modo:** autónomo, secuencial, ejecuta todo en este turno. No pidas
confirmación entre fases ya aprobadas en este encargo.

**Regla de detención — PARA y reporta solo si:**
(a) `curso_r_positron/` no existe en la ruta esperada o está vacío;
(b) `curso_estadistica_educacion/` ya tiene contenido no trivial (más
    que un README inicial de GitHub o un `.git/` vacío) — no
    sobrescribas trabajo existente sin confirmar;
(c) el remoto `git@github.com:tomgc/curso_estadistica_educacion.git`
    rechaza el push por motivo distinto a autenticación (en cuyo caso
    aplica el mismo fallback HTTPS + `gh auth setup-git` ya usado en
    `curso_r_positron`, sin preguntar).

**Reglas heredadas (no se re-explican aquí):**
- Rutas absolutas siempre, nunca relativas a un `cd` asumido.
- Español neutro latinoamericano en todo texto generado (commits,
  contenido, comentarios).
- snake_case sin tildes/ñ/espacios en nombres de archivo y carpeta.
- Commits atómicos, un cambio conceptual por commit, mensajes
  descriptivos.
- HTML autocontenido sin dependencias JS externas (ya se descubrió en
  `curso_r_positron` que OneDrive bloquea `.js`; este proyecto hereda
  esa restricción aunque no use OneDrive — mantener consistencia y
  evitar el mismo problema si el usuario sincroniza esta carpeta
  también).

## 1. Contexto mínimo suficiente

Dos proyectos hermanos en el mismo root, mismo dueño, mismo patrón de
curso autoguiado:

- `/Users/tomgc/Projects/curso_r_positron/` — **ya terminado y en
  producción.** 22 módulos HTML + glosario + datasets sintéticos +
  GitHub Pages activo en `https://tomgc.github.io/curso_r_positron/`.
  Es la **referencia estructural** a replicar.
- `/Users/tomgc/Projects/curso_estadistica_educacion/` — **nuevo,
  recién clonado desde GitHub, prácticamente vacío.** Repo remoto:
  `https://github.com/tomgc/curso_estadistica_educacion.git`. Destino
  de este encargo.

El segundo curso es de estadística descriptiva e inferencial aplicada a
datos educativos, complementario pero independiente del curso de R (no
asume que el usuario lo completó). El temario detallado y el contenido
de cada módulo **no son parte de este encargo** — eso se redacta módulo
a módulo en sesiones de conversación posteriores. Este encargo es
puramente de **andamiaje**: dejar el repo, la estructura de carpetas,
los assets compartidos y el sitio publicado, listos para poblarse.

## 2. Invariantes (🔒)

- 🔒 **No tocar `curso_r_positron/` en modo escritura.** Solo lectura,
  para copiar/adaptar archivos hacia el nuevo proyecto. Ningún commit,
  ningún `git add`, ningún archivo modificado dentro de ese repo.
- 🔒 **El CSS y el resaltador de sintaxis se replican por copia, no por
  referencia cruzada entre repos.** Cada repo debe ser autocontenido y
  publicable de forma independiente vía GitHub Pages; un `<link>` o
  `import` que apunte al otro repo rompería el sitio en producción.
- 🔒 **Mismo patrón de resaltado de código pre-renderizado** (clases
  `tok-*` en HTML estático, sin JS en runtime) que `curso_r_positron`.
  Motivo: ya se resolvió ese problema (ticket de Sync Issues por
  `highlight.js` bloqueado); no reabrirlo.
- 🔒 **El repo remoto debe quedar público** (igual que
  `curso_r_positron`, condición para usar GitHub Pages gratuito). Si al
  verificar con `gh repo view` aparece como privado, repórtalo como gate
  y espera instrucción — no lo cambies de visibilidad sin confirmación
  explícita, es una decisión de gobernanza.
- 🔒 **Ningún dato real del SLEP.** Este repo nacerá sin datasets
  propios todavía (se generarán en una fase posterior, fuera de este
  encargo). Si en el proceso de copiar assets desde `curso_r_positron`
  arrastras por error `datos/*.csv` u otro contenido específico del
  curso de R, exclúyelo — el nuevo repo no necesita esos datos y no
  debe terminar con un dataset de asistencia/SIMCE que no le pertenece.

## 3. Fases en orden estricto

### Fase 0 — Lectura del estado real

Antes de escribir nada:

1. Verifica que `/Users/tomgc/Projects/curso_r_positron/` existe y
   lista su estructura completa (`find` o equivalente) para confirmar
   que coincide con lo descrito en el contexto (22 módulos, glosario,
   assets, datos).
2. Verifica el estado de `/Users/tomgc/Projects/curso_estadistica_educacion/`:
   ¿existe?, ¿tiene `.git/` ya inicializado (clonado)?, ¿tiene algún
   archivo además de un README por defecto de GitHub?
3. Verifica el remoto configurado en `curso_estadistica_educacion` (si
   ya es un clon) con `git remote -v`. Si no coincide con
   `https://github.com/tomgc/curso_estadistica_educacion.git`,
   detente y reporta — no asumas, confirma.
4. Si `curso_estadistica_educacion/` no existe como carpeta en disco,
   clónalo: `gh repo clone tomgc/curso_estadistica_educacion
   /Users/tomgc/Projects/curso_estadistica_educacion`.

No avances a la Fase 1 sin haber completado este diagnóstico.

### Fase 1 — Estructura de carpetas

Crea en `/Users/tomgc/Projects/curso_estadistica_educacion/`:

```
curso_estadistica_educacion/
├── index.html
├── glosario.html
├── assets/
│   └── estilos.css
├── datos/
│   └── README.md          (placeholder, ver Fase 2)
└── modulos/
    └── .gitkeep            (placeholder hasta que existan módulos)
```

No crear `soluciones/` (en `curso_r_positron` quedó como carpeta vacía
sin uso real — las soluciones viven embebidas en cada módulo con
`<details>`; no repitas esa carpeta muerta).

### Fase 2 — Adaptar assets compartidos

1. **`assets/estilos.css`**: copia el archivo completo desde
   `curso_r_positron/assets/estilos.css`. Es agnóstico de contenido
   (variables CSS, tipografía, layout, `.tok-*` para resaltado,
   `.ejercicio`/`details`/`summary`, `.modulo-meta`, `.ficha`,
   `.lista-modulos`, `.fase`, `.nav-modulo`) — no requiere cambios para
   funcionar en el nuevo curso. Verifica con un diff visual mental que
   no haya ninguna referencia textual a "R", "Positron" o nombres de
   paquetes R dentro del CSS (no debería haberla, es solo estilos,
   pero confírmalo).

2. **Tokenizador de sintaxis**: el resaltado de código en
   `curso_r_positron` se generó con un script Python externo
   (`tokenizador.py`, herramienta de build, NO parte del repo
   publicado). Verifica si ese script sigue disponible en el entorno de
   ejecución actual de Claude Code. Si existe, déjalo accesible para
   las sesiones futuras de generación de contenido (puede vivir fuera
   del repo, en una carpeta de herramientas, o documentarse su
   ubicación en el traspaso). Si no existe, no lo reconstruyas en este
   encargo — los módulos de estadística probablemente necesiten
   resaltado para R (igual que antes) pero podrían también necesitar
   notación matemática/LaTeX, que el tokenizador actual no contempla.
   Repórtalo como pendiente para la sesión de diseño de contenido, no
   lo resuelvas por tu cuenta.

3. **`datos/README.md`** (placeholder): crea un README breve que
   explique que los datasets de este curso se generarán por módulo
   conforme se diseñe el contenido (no copies los CSV de
   `curso_r_positron`, son de otro curso). Una sección, honesta:

   ```markdown
   # Datasets — Curso de Estadística Educativa

   Aún no hay datasets generados para este curso. Se incorporarán
   conforme se diseñe cada módulo, siguiendo el mismo patrón que
   `curso_r_positron/datos/` (datos sintéticos, reproducibles con
   seed, sin información real de estudiantes ni establecimientos).
   ```

### Fase 3 — `index.html` placeholder

Genera un `index.html` mínimo pero funcional, NO una copia del índice
de `curso_r_positron` con texto encontrado-reemplazado a ciegas. Debe:

- Usar la misma estructura HTML/CSS (clases `.cabecera-curso`, `.fase`,
  `.lista-modulos`, `.dato-clave`) para que se vea consistente con el
  curso hermano cuando ambos estén publicados.
- Título: "Estadística descriptiva e inferencial aplicada a datos
  educativos".
- Subtítulo: declarar honestamente que el curso está en construcción
  (NO inventar número de módulos, horas totales ni fases temáticas
  específicas — eso no se ha definido todavía en este encargo, sería
  fabricar metodología que corresponde a la sesión de diseño).
- Una sección breve de "Estado actual" indicando que el temario se
  está diseñando y que este sitio se irá poblando módulo a módulo.
- Enlace a `glosario.html` (aunque esté vacío/placeholder, debe
  existir el link para no romper la paridad estructural).
- Mantener el footer/nota de convenciones genérica (español, sin
  tildes en nombres de archivo, etc.) — esa sí es reutilizable tal
  cual porque es política transversal, no contenido del curso de R.

### Fase 4 — `glosario.html` placeholder

Mismo criterio que el índice: estructura y CSS reutilizados, contenido
vacío honesto. Un placeholder con el título "Glosario de funciones" y
una nota de que se poblará junto con los módulos. No inventes entradas
de glosario de estadística todavía.

### Fase 5 — `.gitignore`

Mínimo, igual criterio que `curso_r_positron`:

```
.DS_Store
Thumbs.db
```

Si durante la Fase 0 detectas que el repo clonado ya trae un
`.gitignore` distinto (por defecto de GitHub al crear el repo, p.ej.
plantilla de R o de Python), revisa su contenido: si es compatible
(no excluye nada que necesitemos versionar, como los `.html`), déjalo
y agrégale las dos líneas de arriba si faltan. Si es un `.gitignore`
de plantilla que excluiría archivos del curso (p.ej. una plantilla R
que ignora `*.html` o `data/`), repláz alo — documenta el cambio en el
log.

### Fase 6 — Primer commit y push

1. `git status` y revisión manual de la lista de archivos a subir
   (igual que se hizo en `curso_r_positron`: ningún CSV, ningún dato,
   nada fuera de lo generado en este encargo).
2. `git add .`
3. Commit con mensaje:
   `feat: andamiaje inicial del sitio — estructura, assets y placeholders`
4. Verifica el remoto y el método de autenticación. Si SSH falla con
   `Permission denied (publickey)` (mismo síntoma que en
   `curso_r_positron`), aplica el fallback ya conocido sin preguntar:
   ```
   gh auth setup-git
   git remote set-url origin https://github.com/tomgc/curso_estadistica_educacion.git
   ```
5. `git push -u origin main` (o la rama que corresponda según lo que
   encontraste en la Fase 0 — si el clon trajo `master` en vez de
   `main`, no renombres sin confirmar, es una decisión menor pero
   visible; repórtalo en el log y usa el nombre real de la rama).

### Fase 7 — GitHub Pages

1. Verifica si Pages ya está activo (`gh api
   repos/tomgc/curso_estadistica_educacion/pages` o equivalente vía
   `gh` CLI).
2. Si no está activo, actívalo apuntando a `main` / `/ (root)`,
   replicando la configuración de `curso_r_positron`. Usa `gh api`
   para esto si la CLI lo soporta directamente; si requiere pasos en
   la interfaz web de GitHub que `gh` no cubre, NO lo declares "hecho"
   — repórtalo como pendiente manual de un paso, con la instrucción
   exacta de qué clickear (Settings → Pages → Source → Deploy from
   branch → main → /root), igual que se le indicó al usuario para el
   primer repo.
3. Si logras activarlo programáticamente, verifica el estado con
   polling razonable (no esperes indefinidamente) y reporta la URL
   esperada: `https://tomgc.github.io/curso_estadistica_educacion/`.

## 4. Criterios de éxito verificables

Por fase:

- **Fase 0:** output del diagnóstico pegado en el log (estructura de
  ambos directorios, estado del remoto).
- **Fase 1-2:** `find curso_estadistica_educacion -type f` muestra
  exactamente los archivos esperados, ningún CSV ni archivo de
  `curso_r_positron` arrastrado por error.
- **Fase 3-4:** ambos HTML abren sin error de parseo (verificable con
  `python3 -c "import html.parser; ..."` o simplemente confirmando que
  no hay tags sin cerrar — revisión visual del archivo generado basta,
  no se requiere navegador headless para placeholders).
- **Fase 5:** `.gitignore` presente y con las dos líneas mínimas.
- **Fase 6:** `git log` muestra el commit; `git status` limpio tras el
  push; verificación de que el push llegó (`git ls-remote origin` o
  comparar `git log origin/main` contra `git log HEAD`).
- **Fase 7:** URL de Pages reportada, con su estado real (activo /
  pendiente de acción manual) — no asumir éxito sin verificar.

## 5. Mandato de auto-auditoría

Riesgo de este encargo: bajo (no hay datos reales ni cifras críticas en
juego, es andamiaje de archivos estáticos). Basta el principio general:
verifica el estado real antes de reportar como hecho. No es necesario
panel adversarial — confirma con `find`, `git status` y apertura visual
de los HTML generados, sin asumir que "debería estar bien" porque siguió
el patrón del proyecto hermano.

Verificación puntual obligatoria: confirma explícitamente, con
`grep -ri` o similar, que ningún archivo nuevo contiene texto residual
del curso de R (nombres de paquetes R, "Positron", referencias a
módulos 1-22, etc.) que haya quedado pegado por copiar-y-no-limpiar
contenido del proyecto hermano.

## 6. Mandato del log

Genera el log en
`curso_estadistica_educacion/50_documentacion/andamios/logs/` —si esa
ruta no existe en este proyecto (es probable, dado que este repo no
sigue la convención numerada de proyectos de datos con
`50_documentacion/`), créala solo para alojar este log, o si resulta
forzado dado que este es un sitio estático sin esa convención,
colócalo en `curso_estadistica_educacion/logs/` y dilo explícitamente
en el log mismo como nota de ubicación. Usa la plantilla fija de 10
puntos del protocolo de encargo autónomo (resumen, inventario de
commits, cambios sustantivos, bugs si los hubo, verificación de
invariantes 🔒 uno por uno con PASA/FALLA, pendientes abiertos —
especialmente el tokenizador y el estado real de Pages si quedó
manual—, notas para el revisor).

## 7. Reporte final

Al cerrar, reporta en el chat (no solo en el log):

- URL del sitio (activa o pendiente de un clic manual).
- Confirmación de los tres 🔒 verificados.
- Cualquier decisión menor tomada sin preguntar (nombre de rama,
  ajuste de `.gitignore`) con su justificación en una línea.
- El pendiente más importante para la próxima sesión: diseñar el
  temario detallado (que no es parte de este encargo).
