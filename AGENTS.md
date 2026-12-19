# AGENTS.md

Este archivo complementa las reglas globales de `agent-rules` (instaladas en `~/.claude/CLAUDE.md` y `~/.gemini/GEMINI.md`) y solo contiene lo específico de este proyecto, que prevalece en lo específico; las 3 puertas (G1–G3) y lo prohibido globales no se relajan aquí.

Este repositorio implementa **LRC Studio**, una aplicación web local-first (preparada para Tauri v2) para sincronización de letras LRC/ELRC y karaoke a 60 FPS.

## 1. Fuentes de verdad

- [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md): contratos, estrategia de almacenamiento, autoguardado, catálogo y entrada táctil/teclado.
- [docs/DISENO.md](docs/DISENO.md) y [docs/wireframe/](docs/wireframe/): sistema visual «Estudio táctil», tokens, componentes UI y pantallas.
- [docs/base/lyricsync_studio_pro_2_00.tsx](docs/base/lyricsync_studio_pro_2_00.tsx): referencia de lógica de sincronización a conservar (modo línea, palabra por palabra con Pre-Roll, inspector 10 y 50 ms, karaoke 60 FPS, exportación JSON, ELRC y LRC).
- [docs/RELEASE.md](docs/RELEASE.md): versionado, cache busting, Docker, GHCR y SEO.
- [docs/BACKLOG.md](docs/BACKLOG.md): backlog planificado del sprint, dependencias y paralelismo.

Jerarquía ante conflicto: `AGENTS.md` > `docs/`.

## 2. Concreciones del proyecto

- **Gestor de paquetes:** solo `pnpm` `12.21.0`, fijado con el campo `packageManager` de `package.json` y activado con `corepack`; prohibido usar `npm`, `npx`, `yarn` o `bun`; no se versiona `package-lock.json`, `yarn.lock` ni `bun.lock`. Node mínimo `22.12` (se usa Node `24` en Docker y CI). Se instalan versiones exactas (sin caret) mediante `save-exact=true` en `.npmrc`, y el lockfile se versiona.
- **Manifiesto de dependencias (G3):** `package.json` (`dependencies` y `devDependencies`), `pnpm-lock.yaml` y `.npmrc`. `Dockerfile` y `nginx.conf` no son dependencias. Las dependencias iniciales ya están aprobadas por el usuario y listadas en [docs/DEPENDENCIAS.md](docs/DEPENDENCIAS.md); cualquier otra dependencia nueva o salto de versión mayor requiere G3.
- **Organización del código:** regla obligatoria según [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) §2 (`app` → `features` → `ui`/`storage`/`lib`/`types`, sin lógica de negocio en `app` ni acceso directo a `localStorage`/`IndexedDB`).
- **Archivos compartidos que obligan a secuenciar worktrees:** `src/storage/**`, `src/ui/**`, `src/types/**`, `tailwind.config.*`, `package.json`, `pnpm-lock.yaml`, `.npmrc`, `index.html`, `nginx.conf`, `Dockerfile`.
- **Migradores de esquema:** todo cambio de forma en datos persistidos (IndexedDB) o exportados (JSON de proyecto, respaldo) sube la versión de esquema y agrega un paso de migración desde la versión anterior con su fixture y test; los pasos y fixtures existentes nunca se borran ni se reescriben. En cada lectura de datos persistidos o importados se comprueba la versión, se migra paso a paso y se valida la forma del resultado. Si el registro está mal formado, la migración falla o la versión es futura o desconocida: nunca se borra ni se sobrescribe el original (se conserva crudo), nunca se falla en silencio (la UI muestra qué no se pudo restaurar y por qué) y el catálogo permite descargar el JSON original; eliminarlo es solo una acción explícita de la usuaria con confirmación. Detalle en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).
- **Pruebas con puertos fijos:** las pruebas E2E con Playwright usan puertos fijos; ejecutar E2E en **un worktree a la vez**.
- **Servicios locales:** `vite dev server` (puerto `5173`) y `vite preview` (puerto `4173`). Vaciar `IndexedDB` del navegador de prueba es autónomo.
- **Scripts que escriben en producción:** ninguno hoy. Publicar la imagen en GHCR es puerta **G1**.

## 3. Verificación obligatoria

En orden, todo en verde antes de integrar a `develop`:

1. `pnpm typecheck` (`tsc --noEmit`)
2. `pnpm lint`
3. `pnpm test` (Vitest, incluye `fake-indexeddb` para el adaptador, lógica de sincronización y exportadores LRC, ELRC y JSON)
4. `pnpm build` (`vite build`)
5. `pnpm test:e2e` (Playwright en viewport móvil `390x844` y escritorio `1280x800`: restaurar sesión tras recarga, autoguardado, catálogo, botón de sincronización con `pointerdown`, atajos de teclado y meta etiquetas SEO)

Para cambios exclusivos de documentación (`docs/` o `AGENTS.md`) basta con revisar el `git diff`.

## 4. Release

- **Preparado sin puerta:** rama `release/vX.Y.Z`, versión en `package.json`, actualizar `docker-compose.yml` con `scripts/bump-compose-tag.sh X.Y.Z` dentro del mismo PR hacia `main` (para que al aprobar G1 `main` quede apuntando al tag exacto de la última release), build de producción (`dist/`), imagen Docker construida y probada en local (`bash scripts/verify-docker.sh`), notas de release en español y PR hacia `main` en verde.
- **Puerta de producción (G1):** hacer merge a `main`, crear el tag `vX.Y.Z`, publicar el GitHub Release y subir el manifiesto multi-arquitectura (`linux/amd64`, `linux/arm64`) a GHCR (`ghcr.io/dylanvillacorta/lrc-studio`). Requiere el mensaje único de G1 y esperar un sí explícito del usuario.
- **Tags de imagen Docker en GHCR:** `X.Y.Z`, `X.Y`, `latest` y `<sha-corto>`.
