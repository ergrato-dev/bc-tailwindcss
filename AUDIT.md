# Auditoría bc-tailwindcss — 2026-07-13

Alcance: completitud (contenido real vs. placeholders), pertinencia/relevancia, compatibilidad,
seguridad (CVEs), estándares de los repos `github.com/ergrato-dev/bc-*`, cumplimiento de
`CLAUDE.md` y actualidad del bootcamp. Repo: 12 semanas, 245 archivos `.md`, sin `package.json`
ni Python propio (curriculum HTML/CSS/TailwindCSS puro — cada estudiante crea su propio proyecto
de práctica local). Política de gestor de paquetes: **pnpm** (`npm`/`npx` prohibidos — regla
global del usuario, coherente con el resto del catálogo `bc-*`).

Estado: **aplicado** = corregido en este commit. **Identificado, no aplicado** = requiere
decisión/alcance dedicado, documentado abajo con justificación.

---

## 1. Completitud — enlaces rotos y lecciones huérfanas (aplicado)

Se escaneó de forma automática (script Python) cada enlace relativo `[...](...)` en los 245
`.md` del repo contra el sistema de archivos real. Resultado: **6 enlaces rotos**, todos en
`bootcamp/`, ninguno relacionado con placeholders de contenido (no hay `TODO`/`FIXME`/`lorem
ipsum`/`en construcción` fuera del formato pedagógico documentado en `3-proyecto/`, que es
correcto y consistente en las 12 semanas).

- **`week-03/README.md`**: la tabla de teoría referenciaba nombres de archivo que nunca
  existieron con ese nombre — `01-sistema-colores.md`, `03-escala-espaciado.md`,
  `04-combinando-colores-tipo-espacio.md` — cuando los reales (verificado por contenido, no solo
  nombre) son `01-paleta-colores.md`, `03-espaciado.md` y `05-sistema-diseno-coherencia.md`.
  Además, `04-text-overflow-y-wrapping.md` (con su propio SVG en `0-assets/`) existía en disco
  pero **no estaba enlazado en ningún lugar** — una lección completa e inaccesible desde la
  navegación del README.
- **`week-04/README.md`**: `05-group-peer-y-transiciones.md` existía (contenido real y central —
  `group`/`peer`/transiciones es tema explícito de la etapa "Core Tailwind" en
  `copilot-instructions.md`) pero no aparecía en la tabla de teoría — mismo patrón de lección
  huérfana.
- **`week-10/3-proyecto/landing-con-tema-de-marca/README.md`**: el enlace de navegación a la
  semana 11 usaba `../../week-11-.../README.md` (2 niveles) cuando la profundidad real desde esa
  carpeta requiere 3 niveles.

**Acción aplicada**: corregidos los 5 enlaces rotos, añadidas las 2 filas de lecciones huérfanas
en las tablas de teoría de week-03 y week-04.

**Verificación**: re-ejecutado el mismo script tras el fix → 0 enlaces rotos en `bootcamp/`
(solo quedaban 2, en `README.md`/`README_EN.md` apuntando a `SECURITY.md`, resueltos en la
sección 2).

---

## 2. Estándares bc-\* — `SECURITY.md` inexistente (aplicado)

`README.md`/`README_EN.md` enlazan `SECURITY.md` en la sección "📚 Documentación Adicional",
pero el archivo **nunca existió en el historial de git** de este repo (no es una regresión de la
migración de licencia `2eedd24` — ese commit eliminó `CONTRIBUTING.md`/`CODE_OF_CONDUCT.md`/
templates, que sí habían existido; `SECURITY.md` jamás se creó). De 8 repos hermanos muestreados
(`bc-astro`, `bc-html-css`, `bc-nextjs`, `bc-react`, `bc-javascript-es2023`, `bc-python`,
`bc-fastapi`, `bc-git-github`), 5 sí lo tienen.

**Acción aplicada**: creado `SECURITY.md` siguiendo el formato de `bc-html-css/SECURITY.md`,
adaptando la sección "Dependencias" — a diferencia de bc-html-css (sin dependencias), este
bootcamp sí instruye a instalar pnpm/Vite/TailwindCSS en los proyectos de práctica, así que se
documenta `pnpm audit` como práctica recomendada en vez de "sin dependencias".

---

## 3. Estándares bc-\* — `.vscode/extensions.json` inexistente (aplicado)

`docs/README.md` (línea 27) documentaba 6 extensiones de VS Code recomendadas y afirmaba
textualmente: "El repositorio incluye configuración de extensiones recomendadas en
`.vscode/extensions.json`" — pero no existía ni el archivo ni la carpeta `.vscode/`. 4/8 repos
hermanos de madurez similar sí tienen `.vscode/extensions.json` poblado (`bc-python`,
`bc-git-github`).

**Acción aplicada**: creado `.vscode/extensions.json` con los IDs reales de las 6 extensiones ya
documentadas (`bradlc.vscode-tailwindcss`, `csstools.postcss`, `esbenp.prettier-vscode`,
`dbaeumer.vscode-eslint`, `ritwickdey.liveserver`, `formulahendry.auto-rename-tag`).

---

## 4. Estándares bc-\* — carpeta `scripts/` referenciada pero ausente (aplicado)

El commit `1cc077a` (el más reciente antes de esta auditoría) renombró `_assets/_docs/_scripts`
→ `assets/docs/scripts` en la documentación y `.gitignore`, pero el rename fue **solo textual**:
`scripts/` nunca se creó en disco, pese a estar listada como carpeta raíz existente en
`.github/copilot-instructions.md` ("📁 Carpetas Raíz"). 7/8 repos hermanos ya usan nombres planos
(`docs`/`scripts`/`assets` sin guion bajo) — bc-tailwindcss está alineado con el estándar
dominante del catálogo, solo faltaba crear la carpeta.

**Acción aplicada**: creada `scripts/.gitkeep`, igual que `bc-astro/scripts/` y
`bc-react/scripts/` (repos donde tampoco hay automatización propia todavía).

---

## 5. Cumplimiento pnpm — `npm install -g pnpm` (aplicado)

Regla global del usuario: `npm`/`npx` prohibidos, usar `pnpm` siempre. Se auditó con
`grep -P '(?<!p)npm (install|run|ci|start|test|create|dlx|exec|init|add|remove|uninstall)'`
sobre todo `.md` del repo (excluye falsos positivos de `pnpm install`).

Se encontraron **6 líneas con `npm` real**:

- `README.md:128`, `README_EN.md:128`, `docs/README.md:21`,
  `week-02-.../1-teoria/02-instalacion-vite-tailwind.md:26` — las 4 instruían instalar pnpm vía
  `npm install -g pnpm`, contradiciendo la propia política pnpm-only del repo.
- `week-12-.../1-teoria/03-daisy-ui.md:53` — ofrecía `npm install -D daisyui` como alternativa
  explícita a `pnpm add -D daisyui`.
- `week-12-.../1-teoria/04-shadcn-ui.md:32` — **falso positivo, no corregido**: es una tabla
  comparativa genérica sobre cómo funcionan las librerías tradicionales del ecosistema npm
  (`npm install ui-library` vs. `npx shadcn add button`), no una instrucción del bootcamp.

**Acción aplicada**: las 4 primeras reescritas a `corepack enable` (nativo desde Node 22+, ya
exigido como mínimo por el propio bootcamp — evita depender de npm incluso para el bootstrap de
pnpm). Eliminada la alternativa `npm` en `daisy-ui.md`, dejando solo `pnpm`.

**Verificación**: re-ejecutado el mismo grep tras el fix → solo queda el hit legítimo de
`04-shadcn-ui.md`.

---

## 6. Seguridad — CVEs y supply chain (aplicado)

El repo no versiona `package.json`/lockfile propio (curriculum puro, sin dependencias de
producción propias), por lo que **no hay superficie de CVE de dependencias de terceros que
auditar** en este repositorio — la única superficie de supply-chain es la GitHub Action de
`.github/workflows/close-prs.yml`.

- `actions/github-script` estaba fijado a `v7.1.0` (SHA `f28e40c7f34bde8b3046d885e986cb6290c5673b`,
  verificado correcto vía `gh api repos/actions/github-script/git/refs/tags/v7.1.0` — no
  comprometido, pero 2 majors por detrás de la última estable).
- El workflow ya seguía buenas prácticas: `permissions: contents: read, pull-requests: write`
  (mínimo privilegio), SHA-pin en vez de tag mutable, sin `actions/checkout` del código del PR
  (el script es estático, no interpola datos del PR sin sanitizar) — sin riesgo de inyección pese
  a usar `pull_request_target`.

**Acción aplicada**: actualizado el pin a `v9.0.0` (SHA `3a2844b7e9c422d3c10d287c895573f7108da1b3`,
verificado vía `gh api repos/actions/github-script/tags` contra el tag real). La API usada
(`github.rest.issues.createComment`, `github.rest.pulls.update`) es compatible sin cambios entre
v7 y v9. YAML validado tras el cambio.

---

## 7. Actualidad — pisos de versión mínima (aplicado parcialmente)

Comparado contra el estado real del ecosistema a julio 2026 (verificado vía búsqueda web y
GitHub releases, no memoria):

| Herramienta | Documentado (antes) | Estable actual (jul-2026) | Acción |
|---|---|---|---|
| pnpm | 9+ | 11.x (pnpm 10 abr-2026, pnpm 11 abr-2026) | **Aplicado**: piso subido a `10+` |
| Next.js | 15+ | 16.2.7 | **Aplicado**: piso subido a `16+` |
| Vite | 6+ | 8.0 (Rolldown, mar-2026) | **Identificado, NO aplicado** — ver justificación |
| Node.js | 22+ | 22 LTS mantenimiento, 24 LTS activo, 26 Current | Sin cambio — 22+ sigue siendo un piso válido |
| React | 19+ | 19.2.7 | Sin cambio — mismo major vigente |
| TailwindCSS | 4+ | 4.3.2 | Sin cambio — mismo major vigente |
| PostCSS | 8+ | 8.x | Sin cambio — mismo major desde hace años |

**Por qué no se subió el piso de Vite**: Vite 8 (marzo 2026) reescribe el bundler sobre Rolldown
(Rust) — es un cambio de arquitectura interna, no solo un bump de versión menor. Ninguno de los
comandos documentados en el bootcamp fija una versión de Vite (`pnpm create vite@latest` siempre
instala la última), así que el piso es puramente informativo, pero subirlo a ciegas sin validar
que ningún ejemplo de configuración (`vite.config.js`, plugin `@tailwindcss/vite`) depende de
comportamiento específico de Vite 6/7 es más riesgo que beneficio para un fix mecánico. Se deja
documentado aquí como recomendación para una revisión dedicada.

**Archivos modificados**: `README.md`, `README_EN.md`, `docs/README.md`,
`.github/copilot-instructions.md`.

---

## 8. `CLAUDE.md` — cumplimiento de catálogo (sin hallazgo)

Ninguno de los 8 repos `bc-*` muestreados (`bc-astro`, `bc-html-css`, `bc-nextjs`, `bc-react`,
`bc-javascript-es2023`, `bc-python`, `bc-fastapi`, `bc-git-github`) tiene `CLAUDE.md` propio —
todos usan `.github/copilot-instructions.md` como fuente única de instrucciones para asistentes
de IA. bc-tailwindcss ya tiene un `copilot-instructions.md` completo (693 líneas, cubre stack,
estructura, convenciones, accesibilidad, evaluación) — **no crear `CLAUDE.md` no es una brecha**,
es coherente con el estándar mayoritario del catálogo.

---

## Fuera de alcance (identificado, no aplicado)

- **`.github/instructions/*.instructions.md` + `.github/prompts/*.prompt.md`**: patrón visto en
  repos `bc-*` más nuevos del catálogo (según auditoría reciente de `bc-react`, que referencia
  `bc-tanstack` como ejemplo). Fabricar contenido nuevo de convenciones específico para Tailwind
  no es un fix mecánico de auditoría — se deja como mejora recomendada, no como hallazgo
  obligatorio.
- **Revalidación visual de los 54 SVG**: ya se corrigieron viewBox/width en el commit `e3f10d2`
  anterior a esta auditoría. Se verificó integridad de enlaces (todos los SVG referenciados
  existen y viceversa) pero no se re-renderizó visualmente cada uno — fuera de alcance de una
  auditoría basada en texto.

---

## Resumen de archivos modificados en esta auditoría

- `bootcamp/week-03-colores_tipografia_y_espaciado/README.md` — 3 enlaces corregidos + 1 fila
  añadida
- `bootcamp/week-04-borders_shadows_sizing_y_estados/README.md` — 1 fila añadida
- `bootcamp/week-10-.../3-proyecto/landing-con-tema-de-marca/README.md` — profundidad de enlace
  corregida
- `SECURITY.md` — creado
- `.vscode/extensions.json` — creado
- `scripts/.gitkeep` — creado
- `README.md`, `README_EN.md`, `docs/README.md`,
  `bootcamp/week-02-.../02-instalacion-vite-tailwind.md`,
  `bootcamp/week-12-.../03-daisy-ui.md` — `npm install -g pnpm` → `corepack enable`
- `.github/workflows/close-prs.yml` — `actions/github-script` `v7.1.0` → `v9.0.0` (SHA pinneado)
- `README.md`, `README_EN.md`, `docs/README.md`, `.github/copilot-instructions.md` — pnpm `9+` →
  `10+`, Next.js `15+` → `16+`

## Pendiente de decisión (no aplicado, ver secciones 7 y "Fuera de alcance")

- Revisión dedicada del piso de Vite (6+ → 7+/8+), validando que ningún ejemplo de configuración
  dependa de comportamiento específico de versión.
- Adopción de `.github/instructions/` + `.github/prompts/` como en repos hermanos más recientes.
