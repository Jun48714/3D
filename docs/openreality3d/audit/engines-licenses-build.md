# Auditoría — motores, licencias y build (rebanada 4)

Repo: `C:\\Users\\UNAS\\Downloads\\3D\\ooosplat` · rama `feat/openreality3d` · HEAD/tag `0.9.0` = `a4aa6c73839439f8239caee8fc1cbf86a178a878` · árbol limpio · 2026-11-30.
Método: lectura del código real + `git`/`node` de solo lectura + comprobaciones externas (GitHub API, Hugging Face API, ffmpeg.org). No se ejecutaron `npm ci`, builds ni tests pesados; no hay hardware macOS ni NVIDIA en este host (Windows 11 x64, Node 24.22.0, Rust 1.100.0, sin Python).

## 1. Resumen ejecutivo

1. El repo tiene una cadena de provisión de motores **muy por encima de la media**: manifests con URL+hash por plataforma, instaladores atómicos, verificación de CLI/capacidades y un verificador de licencias que pasa en este host.
2. Windows está **completamente lockeado**: FFmpeg BtbN 8.1 LGPL shared (`n8.1.3-9-g29e619e767-20260930`), COLMAP `4.2.1-runtime.2` (CUDA 13.2, Caspar, Ceres) y OOOBrush `ooo-v1.1.0`; todos con SHA-256 de archivo, inventario y binarios.
3. macOS arm64 Alpha **no está lockeado**: `engines/manifest.macos.json:21-23` tiene `archiveSha256:null`, `integritySha256:null` y `buildStatus:"pending-first-build-and-hash-lock"`; el release referenciado `engines-macos-arm64-v0.3.0` **no existe** (HTTP 404).
4. Consecuencia: en un Mac nuevo `npm run setup:engines:macos` falla por diseño (`setup-engines-macos.sh:23-27`) y `npm run verify:engines:macos` falla porque `assertHashPin` rechaza `null` (`colmap-runtime.mjs:25-27,55-57`). La única ruta es **construir los motores**: `npm run build:engines:macos` (CI: `.github/workflows/macos.yml:125-137`).
5. FFmpeg macOS se compila desde fuente 8.1.2 (LGPL-2.1-or-later, GPL/nonfree off); su `sourceSha256` **fue verificado por descarga** y coincide (`464BEB5E…`). COLMAP macOS viene del Release precompilado (Ceres CPU, sin CUDA).
6. MoGe-2: ONNX `Ruicheng/moge-2-vitb-normal-onnx` rev `2d247a12…`, SHA-256 `bbf14e07…` y tamaño 419.411.850 B **confirmados contra la API de Hugging Face** (LFS oid). Pesos originales MIT; DINOv2-base (base_model) declara Apache-2.0. El repo ONNX **no declara licencia propia**: la cadena se apoya en "pesos MIT + export oficial documentado".
7. ONNX Runtime 1.24.4 + WebGPU EP 0.6.0, MIT, wheels de pythonhosted con SHA-256 por plataforma; en Windows reutiliza el runtime MSVC del pack COLMAP licenciado.
8. Licencias de motores: FFmpeg LGPL-3.0-or-later (Windows, `--enable-version3`) y LGPL-2.1-or-later (macOS); COLMAP BSD-3-Clause; Brush/OOOBrush Apache-2.0; CUDA EULA (Attachment A, solo Windows/Linux). El proyecto es Apache-2.0 con `NOTICE` y `TRADEMARK_POLICY.md`.
9. La marca está protegida: una versión modificada **no puede llamarse OOOSplat** ni usar sus logos (`TRADEMARK_POLICY.md:18-22`); OpenReality3D debe rebrandear, declarar modificaciones y conservar `NOTICE` + avisos de terceros.
10. CI: 8 workflows; Windows/Ubuntu/macOS construyen y verifican instaladores, pero **no hay SBOM, ni attestations/SLSA, ni Dependabot**, y las Actions se referencian por tag mayor (`actions/checkout@v6`), no por SHA.
11. Cadena de suministro concentrada: `ooolabdev/ooosplat-colmap` y `ooolabdev/OOOBrush` son forks de un solo mantenedor; `inference-worker` usa `wgpu` desde un fork git personal (`ArthurBrussee/wgpu` rev `de4d137a…`, `inference-worker/Cargo.toml:25`) sin checksum posible.
12. Riesgo operativo real: `/docs/` está gitignoreado (`.gitignore:21`) → los entregables de auditoría/OpenReality3D no se pueden commitear sin `-f`; `engines/**` también se ignora y los textos de licencia de MoGe/ORT solo existen dentro del bundle generado (`engines/inference/bundle/licenses/`, `inference-bundle.py:392-399`).
13. Verificable en este Windows sin NVIDIA: `verify:licenses` (OK), `verify:colmap-lock` (OK), tests de scripts de motores (27 pass/2 skip; `colmap-macos-notices` requiere `OOOSPLAT_TEST_BASH` a Git Bash), hashes del modelo y de la fuente FFmpeg. No verificable: motores nativos, CUDA/Caspar, Metal, builds Tauri, firma/notarización.
14. Para Fase 1 en el Mac mini M4: la ruta corta es **construir motores + app** con los exports `OOOSPLAT_ENGINE_BUILD_VERIFY=1` y `OOOSPLAT_MACOS_ENGINE_ARCHIVE` (Anexo A); sin ellos `npm run tauri build` falla en `beforeBuildCommand` (`tauri.conf.json:9`, `package.json:49`).

## 2. Arquitectura y flujo real

### 2.1 Cadena de provisión (build-time)
- **Manifests**: `engines/manifest.json` (Windows, 95 líneas; FFmpeg 6-23, COLMAP 24-54, Brush 55-80, `requiredFiles` 82-94), `engines/manifest.linux.json` (45), `engines/manifest.macos.json` (80). Locks de build/runtime separados: `engines/colmap-build.json` (37) y `engines/colmap-runtime.json` (62; inventario por plataforma 27-61, vocabulario offline 22-26).
- **Despacho**: `scripts/engine-command.mjs:11-19` elige `setup/verify` por SO; `package.json:20,24` (`setup:engines`/`verify:engines`) y `36-47` (variantes `*:windows/linux/macos`).
- **Windows**: `setup-engines.ps1` instala COLMAP primero (15-18), descarga a `.cache/engines`, compara `archiveSha256` antes de extraer (90-93), exige exactamente un ancla (99-108), copia el root correcto (110-116), prepara Brush (125-128) y termina llamando a `verify-engines.ps1` (130). Éste revalida hashes (31-36), CUDA 13.2/arquitecturas/driver (25-30), `colmap-runtime.mjs release` (38) y flags del CLI Brush (49-51).
- **macOS**: `setup-engines-macos.sh` exige Apple Silicon (4-7), **rechaza instalar si los hashes del manifest son null** (23-27), admite archivo local vía `OOOSPLAT_MACOS_ENGINE_ARCHIVE` (28-36), valida SHA-256 (44-51), rechaza rutas inseguras en el tar (53-56), verifica el inventario interno (63-67), conserva `README.md`/COLMAP previos (75-83) e instala COLMAP aparte (89). El build real está en `build-engines-macos.sh`: descarga y compila FFmpeg 8.1.2 con `--disable-gpl --disable-nonfree --disable-ffplay --disable-autodetect` y `-mmacosx-version-min=15.0` (47-75), elimina headers (76), copia avisos (83-84), descarga/verifica Brush (85), empaqueta dylibs Homebrew con `install_name_tool`/`@rpath` y firma ad-hoc (91; `colmap-macos-common.sh:138-222`), genera `BUILD-INFO.json`/`BUNDLED-COMPONENTS.json`/SHA256SUMS (93-105), crea `dist-engines/ooosplat-engines-macos-arm64-v0.3.0.tar.xz` (107-114) y se auto-verifica con `OOOSPLAT_ENGINE_BUILD_VERIFY=1` (116-118). COLMAP macOS **no se compila** en ese flujo: `setup-colmap-runtime.mjs macos` descarga el Release (89).
- **COLMAP runtime**: `setup-colmap-runtime.mjs:94-150` exige 3 pins SHA-256 (97), verifica el runtime ya instalado (100), descarga con `curl` y compara hash (112-123), rechaza layouts inseguros (124-125), verifica en staging y hace swap atómico con rollback (127-149; `commitColmapRuntime` 71-92).
- **Inferencia**: `scripts/inference-bundle.py` fija modelo+wheels en `engines/inference-runtime.json` (`load_lock` 105-120; solo hosts https huggingface/raw.githubusercontent/files.pythonhosted), descarga con size+sha (123-125), comprueba procedencia de licencias de MoGe (353-369), compila el worker Rust (381), extrae DLL/dylib + licencias de los wheels (392-399), copia MSVC del pack COLMAP (196-212), adelgaza/sign-a el provider macOS (215-244), verifica todo el pack (255-316) y sustituye de forma atómica (430-441). `smoke` ejecuta inferencia CPU y (opcional) WebGPU con paridad (581-686).

### 2.2 Consumo en runtime (Rust)
- Descubrimiento: `src-tauri/src/engines/health.rs:403-459` — `OOOSPLAT_ENGINE_DIR` (408), `Resources/engines` en macOS (424-427) y sufijo `macos/arm64` (443-446); overrides `OOOSPLAT_FFMPEG/FFPROBE/BRUSH` (381-396). `pipeline/runner.rs:8721-8725` construye `EnginePaths`.
- CLI headless: `src-tauri/src/bin/splatstudio.rs:54-114` (`health`, `probe`, `plan`, `extract`, `generate`); `generate` crea tarea en `.cli-task-records`, la ejecuta y emite progreso por stderr y el JSON final por stdout (428-481). Es la vía de "pipeline de referencia" sin GUI.
- Empaquetado Tauri: `src-tauri/tauri.conf.json:9` (`beforeBuildCommand=npm run build:bundle`), recursos de licencias 46-64; por plataforma `tauri.windows.conf.json:4-10`, `tauri.macos.conf.json:3-19` (recursos de motores 5-14, `minimumSystemVersion 15.0` 17, `signingIdentity:null` 18), `tauri.linux.conf.json:6-27`. Capacidades mínimas: `capabilities/default.json:6-13` (clipboard write, dialog open/save/confirm, reveal-item; sin shell).
- `build.rs:10-27` embebe el manifest de inferencia y `28-44` **exige** `config/telemetry-endpoint.txt` no vacío (hoy `https://www.ooolab.cn/api/telemetry/event`); cualquier build falla si falta.

### 2.3 Licencias y build (pipeline de release)
- `package.json:49` `build:bundle` = limpiar recursos + html-viewer + `verify:bundle-resources` + `verify:engines` + `verify:licenses` + `prepare:inference` + `verify:inference` + build frontend. `package:windows:51` añade NSIS + colector.
- `scripts/verify-licenses.mjs` (332 líneas): exige archivos (33-53), `LICENSE` Apache sin modificar (60-64), mapping de motores (143-147,159-186), MoGe MIT + procedencia hasheada (164-165), coherencia macOS (223-249), textos LGPL (292-298). Pasa en este host (exit 0).
- Avisos: `licenses/THIRD_PARTY_NOTICES.txt` (204 líneas; FFmpeg 26-49, COLMAP 51-71, CUDA 73-80, Brush 82-100, MoGe/ORT 102-120, JS 122-203); textos en `licenses/`; `NOTICE` (10) y `TRADEMARK_POLICY.md` (40).

### 2.4 macOS Alpha: estado real
- Requisitos: macOS **15.0+**, Apple Silicon arm64 únicamente (`manifest.macos.json:5-6`; `README_EN.md:107-109`), Node ≥22.12 (`README_EN.md:295`; CI usa Node 24), Rust `1.100.0` (`rust-toolchain.toml:2`), Xcode CLT, Homebrew, Python 3.11 solo para empaquetar (`README_EN.md:378`).
- Distribución: app/DMG **sin firmar ni notarizar**; Gatekeeper puede bloquear y macOS 15+ ya no permite el bypass con clic-derecho (`README_EN.md:107-114`). El DMG incorpora el acuerdo de licencia Apache del repo (CI lo acepta con `hdiutil attach <<< 'Y'`, `macos.yml:213-216`).
- `engines/README.md:34-37,186-219` documenta que el flujo normal solo compila FFmpeg, prepara Brush y descarga COLMAP; el archivo mezclado se consume desde el Release solo cuando está lockeado — hoy no lo está.

### 2.5 CI (8 workflows)
- `windows.yml` (210): checks frontend/licencias (96-108), instala y verifica motores (110-118), Rust/clippy (120-146), NSIS + inspección + smoke de inferencia (155-189).
- `ubuntu.yml` (245): análogo + integración FFmpeg CLI (171-180) + DEB (182-214).
- `macos.yml` (250): checks frontend/licencias (105-114), `setup-macos-build-deps.sh` (125-126), `build:engines:macos` + exports (128-137), Rust/clippy (139-173), app+DMG ad-hoc `APPLE_SIGNING_IDENTITY="-"` (182-186), verificación del bundle empaquetado y del DMG (188-216).
- `colmap-engines.yml` (manual, 130): construye solo COLMAP (Win/Linux con CUDA 13.2; macOS CPU) y sube artefactos; no publica.
- `macos-engines.yml` (62), `docs.yml` (62), `playwright-e2e.yml` (36), `rust-stable-canary.yml` (58).

## 3. Funcionalidad existente relevante

| Capacidad | Dónde vive | Estado | Evidencia |
|---|---|---|---|
| Lock FFmpeg Windows (BtbN LGPL shared 8.1) | `engines/manifest.json:6-23,83-91` | Lockeado; URL/asset vivos | GitHub API release `autobuild-2026-09-30-13-08` con el asset exacto |
| Lock FFmpeg macOS (fuente 8.1.2) | `engines/manifest.macos.json:28-36` | Fuente lockeada, binario no | SHA-256 verificado por descarga = `464BEB5E…` |
| Lock COLMAP runtime.2 (3 plataformas) | `colmap-runtime.json:27-61`; `colmap-build.json` | Fijado; no descargado aquí | `verify:colmap-lock` exit 0 |
| Lock OOOBrush 1.1.0 (3 plataformas) | `manifest.json:55-80`; `manifest.macos.json:53-70`; `manifest.linux.json:27-44` | Fijado | API de Releases con los 3 assets |
| Setup Windows con verificación fuerte | `setup-engines.ps1:15-130`; `verify-engines.ps1:21-52` | Implementado, no ejecutado aquí | Código + `engine-archive.test.mjs` |
| Setup Linux (COLMAP+Brush; FFmpeg sistema) | `setup-engines-linux.sh`; `verify-engines-linux.sh` | Alpha | `ubuntu.yml:122-126` |
| Setup macOS descarga | `setup-engines-macos.sh` | **BLOQUEADO** (hash null + release 404) | L23-27; GitHub API 404 |
| Build macOS FFmpeg/Brush + bundle dylibs + ad-hoc sign | `build-engines-macos.sh:47-118`; `colmap-macos-common.sh:138-222` | Implementado (CI) | `macos.yml:128-137` |
| Build COLMAP (Win/Linux CUDA; macOS CPU) | `build-colmap-*.{ps1,sh}`; `colmap-engines.yml` | Implementado (manual) | Workflow |
| Lock MoGe-2 ONNX + ORT 1.24.4/WebGPU 0.6.0 | `inference-runtime.json:3-74` | Fijado; hash del modelo confirmado | HF API `lfs.oid`=`bbf14e07…`; size 419411850 |
| Prepare/verify/smoke del bundle de inferencia | `inference-bundle.py:255-316,372-444,581-686` | Implementado; no ejecutado (sin Python) | `package.json:26-28` |
| Verificador de licencias y avisos | `verify-licenses.mjs` (332) | **PASA** | Ejecutado, exit 0 |
| Enforcement de licencias en bundle macOS | `colmap-macos-common.sh:95-136`; `verify-engines-macos.sh:107-114` | Implementado | 6/6 tests con Git Bash |
| Recursos Tauri por plataforma | `tauri.*.conf.json` | Coherente | `verify-bundle-resources.mjs` |
| Firma ad-hoc macOS (local y CI) | `local-tauri.mjs:30-46`; `macos.yml:185` | Implementado | Código |
| CLI headless health/probe/plan/extract/generate | `splatstudio.rs:54-114,428-481` | Implementado | Código |
| MCP server (rmcp 3.5.1) | `src-tauri/Cargo.toml:56`; `docs/mcp-v1.md` | Existe (otra rebanada) | Cargo.toml |
| Política Apache-2.0 + NOTICE + marca | `LICENSE`, `NOTICE`, `TRADEMARK_POLICY.md` | Completa | `verify:licenses` |
| Generación de salidas sin herencia de licencia | `GENERATED_OUTPUTS.md` | Documentada | Empaquetada en el bundle (`tauri.conf.json:63`) |

## 4. Reutilizar / extender / desde cero

**Reutilizar tal cual**
- Toda la infraestructura de manifests + `colmap-runtime.mjs` + `setup-colmap-runtime.mjs` + `verify-licenses.mjs` como *trust anchor* de OpenReality3D (añadir motores nuevos al mismo patrón, no inventar otro).
- `inference-bundle.py` completo (lock, procedencia MoGe, bundle relocalizable, smoke CPU/WebGPU) y `brush-runtime.mjs` (identidad, firmas macOS, dependencias).
- Recetas CI de `.github/workflows/macos.yml:125-137,182-216` y `windows.yml:110-189` para Fase 1/2.
- `splatstudio generate` como pipeline de referencia determinista y `health` como gate de preflight.
- `GENERATED_OUTPUTS.md`, `NOTICE` y textos de `licenses/` (obligatorios al redistribuir).

**Extender**
- `manifest.macos.json`: rellenar `archiveSha256`/`integritySha256`, publicar `engines-macos-arm64-v0.3.0` y usar `lock-engine-archive.mjs` para promover; hoy no se puede reproducir el flujo "download".
- Verificadores: añadir `python3` como fallback (hoy `package.json:26-28` invoca `python`), SBOM (CycloneDX) y attestations de build.
- CI: pinear Actions por SHA, añadir Dependabot/renovate para npm/Cargo y un job que compare hashes de motores en release.
- Documentación: sacar `/docs/` del `.gitignore` (`.gitignore:21`) o usar `-f`; los ADR/auditorías de OpenReality3D deben versionarse.
- macOS: notarización + hardened runtime si se quiere distribución sin fricción (hoy ad-hoc).

**Implementar desde cero (no existe en esta rebanada)**
- Rebranding completo (productName, identifier, iconos, `NOTICE`, marca) y declaración de modificaciones (Apache §4(b)).
- Agente (Modo A/B/C), evaluación de calidad, recuperación de errores y segmentación urbana: no hay nada en motores/build; solo existe el transporte MCP (rmcp) y la CLI.
- Sustitución/validación de licencias si se adoptan motores nuevos (p. ej. OpenSplat AGPL está prohibido por ADR-006, `DECISIONS.md:44`).

## 5. Huecos y riesgos concretos

**Técnicos**
1. macOS sin lock: `setup:engines:macos` y `verify:engines:macos` **fallan** en un clon limpio; el release de motores referenciado no existe. Fase 1 debe compilar (`build:engines:macos`).
2. Los binarios no están en Git (`engines/**` ignorado): sin red o con Releases caídos no hay build. `ooolabdev/ooosplat-colmap`/OOOBrush son forks de un solo mantenedor.
3. FFmpeg Windows depende de un build mensual de BtbN retenido ~2 años (`engines/README.md:8-15`): la URL caduca; no hay fallback silencioso.
4. `inference-worker` usa `wgpu` de `github.com/ArthurBrussee/wgpu` rev fija (`inference-worker/Cargo.toml:25`) sin checksum; `ort` 2.0.0-rc.12 (pre-release).
5. Homebrew pin por commit de `homebrew/core` (`67A856E0…`, verificado que existe) + botellas: frágil ante cambios de imagen del runner; requiere red y `brew update --force`.
6. Firma: app ad-hoc, sin notarizar; `signingIdentity:null` (`tauri.macos.conf.json:18`); reemplazar dylibs para LGPL invalida la firma ad-hoc (fricción de relink).
7. 16 GB RAM: Brush puede agotar memoria en calidad alta (issue upstream #52 citado en `PROGRESS.md:68`); el flujo tiene reintento OOM pero no garantía.
8. Python 3.11 es obligatorio para empaquetar y **no está** en este host (alias de Microsoft Store); `prepare:inference`/`verify:inference`/`test:inference-bundle` no se pueden verificar aquí.
9. `test:engine-scripts` depende de bash POSIX: con el bash WSL de este host fallan 3 tests de `colmap-macos-notices`; con `OOOSPLAT_TEST_BASH`=Git Bash pasan 6/6.

**Licencias**
10. **LGPL**: FFmpeg Windows es LGPL-3.0-or-later (incluye términos GPLv3) y macOS LGPL-2.1-or-later; se distribuyen DLL/dylibs sin modificar y se citan fuentes/build scripts (`THIRD_PARTY_NOTICES.txt:26-49`), pero no hay oferta escrita de fuente ni verificación de relink en el bundle firmado. Revisar §4/§6 LGPLv3 (instalación, reemplazo de bibliotecas).
11. **CUDA**: solo se incluye un aviso de 19 líneas con URL al EULA (`licenses/NVIDIA-CUDA-Runtime.txt`); confirmar si el EULA exige incluir el texto completo y las notas de Attachment A.
12. **MoGe-2**: pesos MIT + código MIT, pero el repo ONNX **no declara licencia**; DINOv2-base (base_model) declara Apache-2.0 en HF. La cadena "pesos MIT + export oficial documentado" está bien argumentada (`inference-bundle.py:353-369`) pero **requiere firma legal** antes de distribuir (ADR-006 ya lo exige, `DECISIONS.md:44-45`).
13. **Brush/OOOBrush**: Apache-2.0; al ser fork modificado (headless, renombrado) hay que declarar cambios y conservar atribución a `ArthurBrussee/brush` (los avisos lo hacen, `THIRD_PARTY_NOTICES.txt:82-100`); verificar que el `NOTICE` del fork viaje en el bundle (no inspeccionado).
14. **Mediabunny MPL-2.0**: biblioteca modificada/empaquetada requiere disponibilidad de fuente; se cubre con URL al paquete npm (`THIRD_PARTY_NOTICES.txt:171-179`), pero no hay mecanismo automatizado de oferta.
15. **Marca**: Apache-2.0 no concede la marca; OpenReality3D debe rebrandear y declarar modificaciones (`TRADEMARK_POLICY.md:18-22`); conservar `NOTICE` y avisos.

**Plataforma / cadena de suministro**
16. macOS 15+ arm64 only (sin Intel/Universal); Linux solo Ubuntu 24.04 x64 Alpha; Windows requiere driver NVIDIA ≥580 y CC ≥7.5 para CUDA (CPU fallback existe).
17. Sin SBOM, sin `npm audit`/Dependabot, sin attestations; Actions por tag mayor; caches de CI (inference, engines) no firmadas.
18. `/docs/` ignorado: los entregables de OpenReality3D no entran en git ni en `docs.yml` (que solo vigila docs trackeados).

## 6. Verificaciones realizadas (solo lectura)

| # | Comando / comprobación | Resultado |
|---|---|---|
| 1 | `git status --short; git rev-parse HEAD; git describe --tags` | limpio; `a4aa6c7…`; tag `0.9.0` |
| 2 | `git check-ignore -v docs/openreality3d/audit/…` | ignorado por `.gitignore:21` |
| 3 | `node scripts/verify-licenses.mjs` | **OK** (exit 0) |
| 4 | `node scripts/verify-colmap-lock.mjs` | **OK** (exit 0) |
| 5 | `python scripts/inference-bundle.py check-lock` | **no ejecutable** (Python ausente, exit 9009) |
| 6 | `node --test scripts/ffmpeg-release-policy.test.mjs scripts/engine-archive.test.mjs scripts/colmap-runtime.test.mjs` | 29 tests: 27 pass, 0 fail, 2 skip (PowerShell 7 ausente) |
| 7 | `node --test scripts/colmap-macos-notices.test.mjs` (bash WSL) | 3 fail por `/bin/bash` WSL con rutas Windows |
| 8 | mismo con `OOOSPLAT_TEST_BASH=C:\\Program Files\\Git\\bin\\bash.exe` | 6/6 pass |
| 9 | Descarga `ffmpeg-8.1.2.tar.xz` + `Get-FileHash` | `464BEB5E…B524C`, 11.710.924 B = `manifest.macos.json:32` |
| 10 | HF API tree del ONNX rev `2d247a12…` | `model.onnx` lfs oid `bbf14e07…`, size 419.411.850 = lock |
| 11 | HF API tree de pesos originales rev `ca5f0e07…` | `model.pt` lfs oid `16b8110e…`, size 419.110.160 = lock |
| 12 | HF API model cards | original: `license:mit`; ONNX: **sin license**; dinov2-base: `apache-2.0` |
| 13 | `microsoft/MoGe` LICENSE (commit `eccc6179…`) | MIT (Microsoft) + Apache-2.0 (12.500 B); `docs/onnx.md` lista `Ruicheng/moge-2-vitb-normal-onnx` |
| 14 | GitHub API `ooolabdev/ooosplat-colmap` tag `colmap-4.2.1-runtime.2` | existe; assets win/linux/macOS + sha256 (publicado 2026-11-29) |
| 15 | GitHub API `ooolabdev/OOOBrush` tag `ooo-v1.1.0` | existe; 3 assets + SHA256SUMS |
| 16 | GitHub API `ooolabdev/ooosplat` releases `engines-macos-arm64-v0.3.0` / `0.9.0` | **404** / OK (DMG macOS, DEB, EXE) |
| 17 | GitHub API commits `Homebrew/homebrew-core@67A856E0…` y `colmap/colmap@bd1fcf65…` | ambos existen (2026-08-25 / 2026-09-29) |
| 18 | HEAD `ffmpeg.org/releases/ffmpeg-8.1.2.tar.xz` y `OOOBrush-aarch64-apple-darwin.tar.gz` | 200; 11.710.924 B / 121.514.032 B |
| 19 | `package-lock.json` / Tauri CLI instalado | lockfileVersion 3, 257 paquetes; `@tauri-apps/cli 2.11.4` |
| 20 | Presencia de motores/bundle locales | `engines/inference/bundle` y `engines/macos/arm64/bin` **ausentes** |

## 7. Preguntas abiertas / no verificado

1. **No verificado en hardware objetivo**: macOS/Metal, OOOBrush macOS, build de motores macOS, app/DMG, Gatekeeper, firma/notarización, rendimiento y memoria en M4 16 GB.
2. **No recomputados** los SHA-256 de los archivos Windows/Linux/macOS de FFmpeg/COLMAP/Brush (solo se comprobó que los assets existen); no se descargaron (COLMAP/Brush pesan cientos de MB).
3. **No ejecutados**: `npm ci`, `npm run build`, `npm test`, `cargo test`, `npm run setup:engines`, `prepare:inference`, builds Tauri. (El lead los corre; `PROGRESS.md:43-49` registra build/tests OK en este host.)
4. No se confirmó si `npm run setup:engines:macos` falla exactamente como predice el análisis estático (requiere Mac); tampoco si `npm run tauri build` con los exports produce el DMG esperado.
5. No se validó la resolución de `python` en macOS (los scripts invocan `python`, no `python3`); el handoff propone un shim.
6. No se inspeccionó el contenido del `NOTICE`/`BUILDINFO` del fork OOOBrush ni sus obligaciones de "state changes" (no se descargó el archivo).
7. Licencia exacta de los pesos DINOv2-base más allá de la model card de HF (`apache-2.0`): falta revisión legal de los términos de Meta/DINOv2.
8. No se verificó si el runtime COLMAP `4.2.1-runtime.2` funciona en macOS 26 (Tahoe) ni la matriz de drivers NVIDIA real.
9. No hay SBOM ni inventario de dependencias transitivas Windows/Linux (el propio aviso lo dice, `THIRD_PARTY_NOTICES.txt:15-16`); no se evaluó `npm audit`/licencias de las 257 dependencias npm.
10. Discrepancia menor con `PROGRESS.md:48`: allí "bash inexistente"; aquí `bash` resuelve a WSL y falla por rutas, no por ausencia. Mismo efecto práctico (usar Git Bash).

## Anexo A — Handoff Mac mini M4 16 GB (Fase 1): comandos exactos

> Ejecutar en Terminal, Apple Silicon con macOS 15+ y ~20 GB libres. Copiar/pegar por bloques y **devolver la salida** de cada uno.

```bash
# A. Prerrequisitos del sistema
xcode-select --install                     # si no está instalado
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
brew install node python@3.11
node -v; npm -v                            # esperado Node >= v22.12 (CI: 24)
mkdir -p ~/.local/bin
ln -sf "$(brew --prefix python@3.11)/bin/python3.11" ~/.local/bin/python
export PATH="$HOME/.local/bin:$PATH"; python --version   # esperado 3.11.x
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
source "$HOME/.cargo/env"; rustc -V; cargo -V  # esperado 1.100.0 (rust-toolchain.toml)

# B. Repo y dependencias
cd ~ && git clone https://github.com/ooolabdev/ooosplat.git && cd ooosplat
git checkout 0.9.0 && git rev-parse HEAD    # esperado a4aa6c73839439f8239caee8fc1cbf86a178a878
npm ci

# C. Dependencias de build Homebrew fijadas (brew core pinneado)
bash scripts/setup-macos-build-deps.sh

# D. Motores macOS: FFmpeg 8.1.2 desde fuente + Brush + COLMAP Release
npm run build:engines:macos                 # 10-30 min; termina con verify interno
export OOOSPLAT_ENGINE_BUILD_VERIFY=1
export OOOSPLAT_MACOS_ENGINE_ARCHIVE="$PWD/dist-engines/ooosplat-engines-macos-arm64-v0.3.0.tar.xz"
ls -l "$OOOSPLAT_MACOS_ENGINE_ARCHIVE" "$OOOSPLAT_MACOS_ENGINE_ARCHIVE.sha256"
shasum -a 256 "$OOOSPLAT_MACOS_ENGINE_ARCHIVE"

# E. Verificación (los exports son obligatorios: sin lock en manifest.macos.json)
npm run verify:engines:macos
npm run verify:licenses
npm run verify:colmap-lock
npm run test:inference-bundle               # requiere python 3.11; no descarga

# F. Frontend y app (build formal = antes ejecuta build:bundle: verifica motores,
#    descarga MoGe-2 419 MB + ONNX Runtime y compila el worker Rust)
npm run build
APPLE_SIGNING_IDENTITY="-" npm run tauri -- build --bundles app,dmg
# esperado: src-tauri/target/release/bundle/macos/OOOSplat.app
#           src-tauri/target/release/bundle/dmg/OOOSplat_0.9.0_aarch64.dmg
open src-tauri/target/release/bundle/macos/OOOSplat.app
```

Si la app viene de un DMG descargado (cuarentena) y Gatekeeper la bloquea: `xattr -dr com.apple.quarantine /Applications/OOOSplat.app` **o** Ajustes del Sistema → Privacidad y Seguridad → "Abrir igualmente" (macOS 15 no permite clic-derecho). Alternativa rápida si falla el build formal: `npm run build:local` (firma ad-hoc, sin bundle de inferencia; usar "depth/normal assistance" desactivado) o el DMG oficial `OOOSplat-0.9.0-arm64-macos.dmg` del Release `0.9.0`.

```bash
# G. Pipeline de referencia headless (usar un video real propio de 30-60 s,
#    p. ej. recorrido de habitación con paralaje; NO un patrón sintético)
mkdir -p ~/ooosplat-projects ~/ooosplat-samples
cp /ruta/a/tu/video.mp4 ~/ooosplat-samples/ref.mp4
BIN=./src-tauri/target/release/splatstudio
$BIN health    > ~/ooosplat-health.json   ; echo "health=$?"
$BIN probe  ~/ooosplat-samples/ref.mp4
$BIN plan   ~/ooosplat-samples/ref.mp4 --quality fast
$BIN generate ~/ooosplat-samples/ref.mp4 --quality fast \
  --projects-root ~/ooosplat-projects 2> ~/generate.log | tee ~/generate.json
find ~/ooosplat-projects -name final.ply -exec ls -l {} \;
```

**Salida que debe devolver el usuario**: `sw_vers`; `uname -m`; `node -v`; `rustc -V`; `python --version`; `git rev-parse HEAD`; hash del tar.xz de motores; exit codes de `verify:engines:macos`/`verify:licenses`/`verify:colmap-lock`/`test:inference-bundle`; tails de log de `build:engines:macos` y del build Tauri; `~/ooosplat-health.json` (motores "ready" y `geometryModel.state`); `~/generate.json` + ruta/tamaño de `final.ply`; duración total de cada paso y cualquier error textual. Si algo falla, devolver el log completo del paso que falló.

---
*No se modificó código fuente del repo; este informe se escribió en `docs/openreality3d/audit/engines-licenses-build.md` (directorio gitignoreado por `.gitignore:21`).*
