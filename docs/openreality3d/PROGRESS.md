# PROGRESS â€” OpenReality3D

Ãšltima actualizaciÃ³n: 2026-11-30 (sesiÃ³n 1) Â· Fase 1 â€” auditorÃ­a y lÃ­nea base.

> Fuente de verdad para retomar el trabajo. Si el cÃ³digo contradice este documento o el prompt, manda el cÃ³digo y se actualiza el documento.

## 1. Entorno de ejecuciÃ³n detectado (2026-11-30)

| Dato | Valor |
|---|---|
| SO | Windows 11 Pro, build 10.0.26200, x64 |
| RAM | 16 774 926 336 B (~16 GB) |
| GPU | Intel(R) UHD Graphics 770 (sin NVIDIA, sin CUDA, sin Metal) |
| Disco libre | 620.3 GB en C: |
| Node / npm | v24.22.0 / 11.19.1 |
| Rust | 1.100.0 x86_64-pc-windows-msvc (rust-toolchain.toml fija 1.100.0); tambiÃ©n stable-gnu |
| MSVC | Visual Studio 18 Community con cl.exe/link.exe, **sin Windows SDK** â†’ el enlace MSVC falla |
| C | MinGW-W64 gcc 16.2 (WinLibs UCRT) |
| git | 2.56.0.windows.4 |
| Ausentes | FFmpeg/FFprobe globales, Python, pnpm |
| Red | GitHub API y npm registry OK. BÃºsqueda web del harness no disponible (HTTP 402) |

**ConclusiÃ³n:** NO estamos en el Mac mini M4 objetivo. Todo lo que dependa de Metal, OOOBrush en macOS,
MCP local consumido por OpenCode en el mismo Mac o rendimiento real queda **no verificado en hardware objetivo**.
En Windows sÃ­ se verificaron build/tests de frontend, licencias, docs, motores oficiales y la CLI real
`splatstudio` con motores reales (FFmpeg + COLMAP CPU + OOOBrush/MoGe-2 instalados).

## 2. Repositorio y base de trabajo

- Clon: `https://github.com/ooolabdev/ooosplat.git` â†’ `<USERPROFILE>\Downloads\3D\ooosplat`
- Upstream `main` al clonar: `2b72008dbaf381db99ac0969f728071269ec4ccc` (2026-11-30).
- **Base elegida: tag `0.9.0` = `a4aa6c73839439f8239caee8fc1cbf86a178a878`** (publicado 2026-11-30T07:38Z).
- Rama local: `feat/openreality3d` desde 0.9.0. `origin` = upstream; **sin fork remoto** (sin credenciales ni autorizaciÃ³n de publicaciÃ³n).
- DesviaciÃ³n del prompt (citaba v0.7.1): ADR-001. Upstream publicÃ³ 0.8.0, 0.8.1 y 0.9.0 desde la verificaciÃ³n del prompt.
- Licencia upstream Apache-2.0; se preservan LICENSE, NOTICE, avisos de terceros e historial.
- `.gitignore` ignoraba `/docs/`; se aÃ±adiÃ³ excepciÃ³n `!/docs/openreality3d/` para versionar estos entregables (cambio mÃ­nimo, ver commit).

## 3. Fase actual: Fase 1 â€” AuditorÃ­a y lÃ­nea base

### 3.1 Verificado en esta sesiÃ³n (comando exacto + resultado + entorno)

| # | Comando | Resultado | Etiqueta |
|---|---|---|---|
| 1 | `npm ci --no-audit --no-fund` | OK, 173 paquetes, 16 s | [hardware-host] |
| 2 | `npm run build` | OK (exit 0): html-viewer + `tsc -b` + `vite build`; solo warnings de chunks >500 kB y `node:*` externalizados | [hardware-host] |
| 3 | `npm test` | OK: **90 archivos / 1007 tests** vitest (36.06 s) + **8 tests** diagnostics (exit 0) | [hardware-host] |
| 4 | `npm run verify:licenses` | OK: metadatos de licencia y avisos de motores Windows/Linux/macOS, PlayCanvas y Mediabunny | [hardware-host] |
| 5 | `npm run verify:docs` | OK: 35 archivos Markdown | [hardware-host] |
| 6 | `npm run test:engine-scripts` | **FALLA** (exit 1): los tests `colmap-macos-notices.test.mjs` invocan `/bin/bash` (bash resuelve a WSL y falla por rutas); requieren Git Bash/`OOOSPLAT_TEST_BASH`. LimitaciÃ³n del host, no del cÃ³digo | [sim] |
| 7 | `cargo check` (MSVC 1.100.0) | **FALLA**: `linker link.exe not found` (VS 18 sin Windows SDK). Con toolchain GNU: `dlltool.exe: CreateProcess` error. La verificaciÃ³n Rust queda bloqueada en este host; se harÃ¡ en el Mac | [hardware-host] |
| 8 | `npm run setup:engines:windows` | OK: FFmpeg n8.1.3 (BtbN LGPL), COLMAP 4.2.1 (CUDA+Caspar, fallback CPU), OOOBrush ooo-v1.1.0; 11 archivos con hash verificado | [real-engine] |
| 9 | `npm run verify:engines:windows` | OK: "Verified 11 locked engine files; COLMAP CUDA and Brush CLI are valid" | [real-engine] |
| 10 | `node scripts/smoke-ffmpeg-windows.mjs` | OK: pins de ejecutables/DLL, LGPLv3, probe/decode MP4, frames JPG, RGBA y Alpha mask en directorio Unicode | [real-engine] |
| 11 | Instalador oficial `OOOSplat-0.9.0-x64-windows.exe` (642.8 MB, sha256 `ACE5FCE2â€¦B86C0EEF`) instalado en carpeta aislada `3D\ooosplat-release` | OK: incluye `ooo-splat.exe`, `splatstudio.exe`, motores y modelo MoGe-2 ViT-B Normal ONNX | [real-engine] |
| 12 | `splatstudio.exe --engine-dir <inst>\engines health` | OK: FFmpeg/FFprobe arrancan; COLMAP 4.2.1 con **CPU fallback** (`nvidiaSmiNotFound`); Brush CLI arranca; modelo MoGe-2 `ready` | [real-engine] |
| 13 | `splatstudio.exe probe` / `plan` / `extract` / `generate --inspect` sobre MP4 sintÃ©tico 8 s 1280Ã—720 30 fps | OK: metadatos correctos; plan Fast 1 fps â†’ `retentionRatio 0.125`, `samplingFps 3.75`, `estimatedFrames 30`, `rescueMaxFrames 36`; 30 frames extraÃ­dos; inspect con policy v8, GPU Intel UHD 770 (integrated, `colmapCompatible:false`) | [real-engine] |
| 14 | `splatstudio.exe generate` (pipeline real) sobre MP4 sintÃ©tico sin paralaje | EjecutÃ³ extracciÃ³n â†’ features â†’ matching â†’ Mapper CPU con **4 intentos** (inicial + 3 reintentos) y fallÃ³ con `Failed to create any sparse model`; proyecto `status: failed`, duraciÃ³n 28.8 s. Evidencia de recuperaciÃ³n acotada, **no** de calidad | [real-engine] |

### 3.2 Pendiente de la Fase 1

- [x] Detectar entorno y elegir base (tag 0.9.0).
- [x] Build + tests frontend + licencias/docs + motores reales + CLI real en Windows.
- [x] Integrar las auditorÃ­as de cÃ³digo (frontend, backend, MCP+IA, motores/licencias/build, pipeline) en `AUDIT.md` (5 informes en `audit/`).
- [ ] `baseline.json` con mediciones reales del Mac y del video de referencia (bloqueado; ver Â§3.3).
- [x] `MAC_HANDOFF.md` con comandos exactos para el Mac y datos a devolver.
- [ ] Presentar el checkpoint de Fase 1 al usuario y **detenerse** antes de la Fase 2.

### 3.3 Bloqueos

1. **Hardware objetivo ausente.** No hay Mac mini M4 16 GB: no se puede cumplir el cierre literal de Fase 1 ("la app corre en el Mac y genera `final.ply`"), ni validar Metal/OOOBrush macOS, MCP con OpenCode local, ni medir la lÃ­nea base real. `MAC_HANDOFF.md` define cÃ³mo cerrarlo.
2. **Sin video de referencia del usuario** (iPhone, habitaciÃ³n, 30â€“60 s): `baseline.json` sin valores; no se fijan umbrales de calidad.
3. **Sin GPU compatible en el host**: Intel UHD 770 (issues upstream #81, #28, #58; #52 documenta presiÃ³n de memoria en M4 16 GB). El pipeline real de Windows solo llegÃ³ a SfM, no a entrenamiento.
4. **VerificaciÃ³n Rust bloqueada en el host**: falta Windows SDK/linker MSVC (o un toolchain GNU funcional). `cargo test`/`cargo clippy` deben correr en el Mac o tras instalar Build Tools (decisiÃ³n del usuario).
5. **BÃºsqueda web no disponible** (402) para marcas; GitHub (`openreality3d` â†’ 0 repos) y npm (`openreality3d` â†’ 404) consultados. Falta bÃºsqueda de marcas antes de fijar el nombre.
6. **Motores macOS sin lock en v0.9.0**: `engines/manifest.macos.json` tiene `archiveSha256:null` y el release `engines-macos-arm64-v0.3.0` da 404. `setup/verify:engines:macos` fallan por diseÃ±o; la Fase 2 debe construir los motores con `build:engines:macos` + exports y lockear el archivo (ADR-007).

## 4. PrÃ³ximos pasos (despuÃ©s del checkpoint de Fase 1)

1. **En el Mac mini M4:** ejecutar `MAC_HANDOFF.md`; con las salidas se completa `baseline.json` real y se cierra la Fase 1.
2. **Fase 2 (Apple Silicon):** construir/lockear motores macOS (ADR-007), build reproducible desde cero, confirmar Metal en OOOBrush (logs/Instruments), resolver firma/cuarentena del `.app` sin desactivar Gatekeeper global, y correr `cargo test`/`clippy` en el Mac.
3. **Fase 3:** OpenCode en el Mac contra `http://127.0.0.1:39877/mcp` (MCP apagado por defecto, solo loopback).
4. **Host Windows:** mantener build+tests como red de seguridad de frontend/scripts; para backend Rust instalar Visual Studio Build Tools + Windows SDK o usar el Mac.