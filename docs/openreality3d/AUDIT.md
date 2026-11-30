# AUDIT — OpenReality3D sobre OOOSplat v0.9.0

Fase 1 del prompt OpenReality3D. Fecha: 2026-11-30. Host de auditoría: Windows 11 x64 (Intel UHD 770,
16 GB), **no** el Mac mini M4 objetivo. Base auditada: OOOSplat tag **0.9.0** =
`a4aa6c73839439f8239caee8fc1cbf86a178a878` (publicado 2026-11-30T07:38Z).

> Etiquetas de evidencia: **[código]** leído en el repo; **[real-engine]** ejecutado con motores/binarios
> reales; **[hardware-host]** ejecutado en este Windows; **[no verificado HW]** no ejecutado en el Mac objetivo.
> Los detalles por rebanada están en `docs/openreality3d/audit/*.md`.

## 1. Resumen ejecutivo

1. **OOOSplat es una base sólida y mucho más madura de lo que describe el prompt**: Tauri 2 + React 19 +
   PlayCanvas, backend Rust de ~139 k líneas y 161 archivos, 1007 tests de frontend + 1306 tests Rust
   declarados, motores empaquetados con hashes, publicación transaccional de `final.ply`, reanudación por
   artefactos y un MCP local de 14 herramientas.
2. **Ya existe ~60-65 % de la UI y ~70 % del pipeline** necesarios para OpenReality3D. No hay que reescribir
   la app: hay que **extender** el work order, el catálogo de acciones, la evaluación y la capa de agente.
3. **No existe nada de IA**: 0 coincidencias de LLM/proveedor/chat/OpenCode en Rust y TypeScript, y 0 de
   `agent-decisions`, catálogo de acciones o checkpoints IA. Modo A/B/C, proveedor OpenCode Go, consentimiento
   y decision log se implementan desde cero sobre las capas existentes.
4. **El MCP v1 es reutilizable tal cual como adaptador** (14 tools, Streamable HTTP, solo loopback, Host/Origin,
   raíces autorizadas, idempotencia, 42 tests). Su despachador `McpTools::dispatch` ya es independiente de rmcp:
   es la base natural para la capa de operaciones compartida con el Modo B. Riesgos: sin auth, sin identidad por
   cliente, consentimiento no ejecutable y export atado al webview.
5. **El pipeline está hardcodeado**: quality + 5 campos de `generation_policy` + toggle de geometría + GPU.
   SfM (resolución, matcher, mapper), presupuesto de splats y pasos de entrenamiento viven en un JSON embebido
   con override por `OOOSPLAT_PIPELINE_CONFIG`. Para Modo C/A hace falta una API de **presets validados**.
6. **Selección de frames**: hoy es muestreo uniforme (6/8/12 fps, mínimo 30 frames). **No** hay selección por
   nitidez, movimiento ni duplicados; los PRs abiertos #48 (smart frames), #46 (mapper por tamaño/GLOMAP) y
   #47 (tuning Brush en High) son exactamente los ajustes de velocidad de la sección 10.0 y deben evaluarse.
7. **SfM**: solo COLMAP 4.2.1 **incremental**; no hay GLOMAP/mapper global. Cámara única `SIMPLE_RADIAL`,
   sin focal EXIF; video → `sequential_matcher` (overlap 10 + loop detection), imágenes → `exhaustive_matcher`.
   En macOS COLMAP corre en CPU. Métrica persistida: solo ratio de registro y puntos 3D; el error de
   reproyección **no** se calcula como métrica.
8. **Evaluación**: PSNR/SSIM solo se parsean del stdout de Brush para la UI, no hay split held-out, no se
   persisten ni bloquean la publicación. La Etapa F del prompt hay que construirla.
9. **Entrenamiento**: OOOBrush 1.1.0, 8k/15k/30k steps, 1600/1920/3200-source, presupuesto automático de
   splats, export único final (sin checkpoints intra-training). El retry OOM reduce el presupuesto un 20 % una vez.
10. **Hallazgo crítico de plataforma:** los motores **macOS no están lockeados** en v0.9.0
    (`manifest.macos.json` con `archiveSha256:null`, release `engines-macos-arm64-v0.3.0` = 404).
    `setup:engines:macos`/`verify:engines:macos` fallan por diseño; la única ruta es `npm run build:engines:macos`
    + `OOOSPLAT_ENGINE_BUILD_VERIFY=1` + `OOOSPLAT_MACOS_ENGINE_ARCHIVE`. Esto condiciona la Fase 2 y el handoff.
11. **Licencias/marca**: upstream Apache-2.0 con `NOTICE` y `TRADEMARK_POLICY.md` que prohíbe usar la marca
    OOOSplat en versiones modificadas → OpenReality3D debe rebrandear y declarar cambios. MoGe-2: pesos MIT pero
    el repo ONNX no declara licencia propia; el aviso de CUDA EULA está incompleto (solo 19 líneas). Requiere
    revisión legal antes de distribuir.
12. **Verificado aquí [real-engine]**: motores Windows instalados/verificados, app oficial 0.9.0 instalada en
    carpeta aislada, `splatstudio health/probe/plan/extract/generate --inspect` OK, y pipeline real ejecutado
    hasta SfM (falló correctamente con 4 intentos de Mapper sobre un video sintético sin paralaje). El pipeline
    completo con entrenamiento **no** se ejecutó en este host (sin GPU compatible y sin material real).
13. **Fase 1 no puede cerrarse según el criterio literal** (app original en el Mac generando `final.ply`): falta
    hardware objetivo y video de referencia. Se entrega `MAC_HANDOFF.md` con comandos exactos y datos a devolver;
    `baseline.json` queda sin mediciones reales.
14. **Decisiones de base**: se audita 0.9.0 (no 0.7.1) porque upstream publicó 0.8.0/0.8.1/0.9.0 desde la
    verificación del prompt (ADR-001). Se mantiene el OOOBrush fijado y se descarta enlazar OpenSplat (AGPL) o
    código con licencia de investigación (ADR-006).

## 2. Alcance, método y base

- **Repositorio**: `https://github.com/ooolabdev/ooosplat` (Apache-2.0; 2666 estrellas, 316 forks al 2026-11-30).
- **Base**: tag 0.9.0, commit `a4aa6c7`. Rama local `feat/openreality3d`. Sin fork remoto (sin autorización de publicación).
- **Método**: clon + lectura de código y docs; 5 auditorías paralelas por rebanada (frontend, backend, MCP+IA,
  motores/licencias/build, pipeline multimedia); build/tests en Windows; instalación del release oficial Windows
  en carpeta aislada; ejecución de la CLI real `splatstudio` con motores reales; consulta a GitHub API
  (releases, issues, PRs). Búsqueda web no disponible (HTTP 402), por lo que la comprobación de marca se limitó
  a GitHub (0 repositorios `openreality3d`) y npm (404).
- **Fuera de alcance de esta fase**: cambios de código de producto (empiezan en Fase 2/4), validación Metal,
  rendimiento real y línea base (requieren Mac + video del usuario).
- **Documentos de detalle**: `audit/frontend.md`, `audit/backend.md`, `audit/mcp-ai.md`,
  `audit/engines-licenses-build.md`, `audit/pipeline-video.md`.

## 3. Arquitectura real del upstream

### 3.1 Capas

| Capa | Implementación | Evidencia |
|---|---|---|
| UI | React 19.2 + TypeScript + Zustand 5 + PlayCanvas 2.21.4 + Vite 8; 199 archivos TS/TSX, ~28.3 k líneas; 66 `invoke()` en `src/lib/backend.ts` | [código] |
| Shell | Tauri 2; `lib.rs` registra 85 comandos; eventos `task-update`; capacidades mínimas | [código] |
| Backend | Rust ~139 k líneas/161 archivos (incl. `inference-worker`); Tokio; `TaskService` compartido GUI/MCP | [código] |
| Pipeline | Work order determinista de 8 acciones: PrepareInputs → ExtractFeatures → MatchImages → Reconstruct → Reconcile → PrepareTraining → Train → Publish | `pipeline/work_order.rs:11-62` |
| Persistencia | JSON atómico: `project.json`, `state.json`, `tasks.json`, `publish-transaction.json`; SQLite solo para `database.db` de COLMAP | `pipeline/state.rs`, `sqlite_recovery.rs` |
| Motores | FFmpeg/FFprobe 8.1.x, COLMAP 4.2.1 (CPU en macOS; CUDA/Caspar en Windows/Linux NVIDIA), OOOBrush 1.1.0, MoGe-2 ViT-B Normal ONNX + ONNX Runtime 1.24.4 | `engines/manifest*.json` |
| MCP | rmcp 3.5.1 + axum 0.8.9; Streamable HTTP `127.0.0.1:39877/mcp`; 14 tools; apagado por defecto | `src-tauri/src/mcp/mod.rs` |
| IA | **No existe** (0 proveedor/chat/LLM) | [código] |

### 3.2 Flujo de generación

```
materiales (video/imágenes/panorama) → admisión y preguntas → preflight (ffprobe, plan de frames, GPU)
→ tarea persistida → work order:
  PrepareInputs  (ffmpeg: frames + máscaras; dataset; VFR; rotación)
  ExtractFeatures (COLMAP SIFT; CPU o CUDA; resolución 1200/1600/3200)
  MatchImages     (sequential video overlap 10 / exhaustive imágenes; loop detection)
  Reconstruct     (mapper incremental; BA Ceres o Caspar GPU; validación de modelo)
  Reconcile       (bridge/backfill si registro < 80 %; fallback SfM acotado)
  PrepareTraining (resolución, splat budget, MoGe-2 depth/normal opcional)
  Train           (OOOBrush: 8k/15k/30k steps; OOM retry único al 80 %)
  Publish         (transacción de 5 fases → final.ply)
→ evaluación (solo runtime) → visor/export
```

### 3.3 Datos y formatos

- Entradas: MP4/MOV, carpetas de imágenes JPG/JPEG/PNG, panoramas ERP 2:1, PLY/SOG/SPZ/SPLAT/KSPLAT importados.
- Salidas: PLY, compressed PLY, SPZ v4, SOG, MP4 vertical/horizontal, HTML offline.
- Proyecto: `final.ply`, `project.json`, `state.json`, `source/`, `work/`, `logs/`, exportaciones.
- No se sube material a la nube; telemetría existe pero es opt-in y separada.

## 4. Capacidades existentes y decisión de reutilización

| Capacidad del prompt | Estado en 0.9.0 | Decisión |
|---|---|---|
| Importar video/fotos sin modificar originales | Completo (multi-fuente, admisión, copia) | Reutilizar |
| Análisis audiovisual (duración/FPS/VFR/rotación/códec) | Completo salvo HDR/bit depth; VFR con tabla de PTS | Reutilizar; extender HDR/color si se necesita |
| Selección de frames por calidad/movimiento/duplicados | **No existe** (uniforme 6/8/12 fps, mín. 30) | Implementar (evaluar PR #48) |
| Reconstrucción COLMAP + métricas de registro | Completo; falta error de reproyección y componentes multi-modelo | Extender validación |
| Mapper global GLOMAP | **No existe** | Implementar/medir (evaluar PR #46) |
| Entrenamiento OOOBrush + presupuesto | Completo; sin checkpoints intra-training | Reutilizar; no prometer checkpoints |
| Evaluación PSNR/SSIM held-out | **No existe** como métrica persistida | Implementar (Etapa F) |
| Recuperación acotada de errores | Parcial: fallback SfM, 1 retry OOM, 4 intentos de mapper, resume/continue | Extender con política Modo C y decision log |
| Catálogo cerrado de acciones | **No existe** | Implementar |
| MCP local con tools | Completo (14 tools) | Reutilizar y extender |
| Agente IA / OpenCode Go / chat | **No existe** | Implementar (Fases 3-4) |
| i18n ES/EN | Solo zh-CN/en (904 claves; backend en chino) | Implementar ES (coste alto) |
| Visor 3D | Completo para ver/editar; sin fullscreen, screenshots, LOD ni comparación A/B | Extender |
| Export PLY/SPZ/SOG/MP4/HTML | Completo | Reutilizar |
| Segmentación urbana / merge | **No existe** | Implementar (Fase 6) |
| Presupuestos de RAM/disco antes de etapa | **No existe** (solo observabilidad) | Implementar |
| Poses ARKit / Nerfstudio | **No existe** | Investigar (experimental) |

## 5. Huecos reales para OpenReality3D (por fase)

### Fase 2 — Apple Silicon
- **Motores macOS sin lock** (bloqueante): construir `build:engines:macos`, verificar y lockear el archivo
  (hash) o adoptar un release; hoy `setup/verify:engines:macos` fallan. [código + auditoría de motores]
- Confirmar Metal en OOOBrush y el fallback CPU de COLMAP/MoGe-2 en macOS 15+ (no verificado).
- `.app`/`.dmg` sin firmar: documentar cuarentena sin desactivar Gatekeeper.
- Verificar `cargo test`/`cargo clippy` en macOS (en este host no hay linker/SDK).

### Fase 3 — MCP (Modo A)
- Ya operativo: crear/listar/estado/logs/cancelar/resume/export vía MCP.
- Falta: presets validados de pipeline, herramientas de análisis/cobertura/recursos, consentimiento real,
  límites de tasa y (si se quiere) identidad por cliente.
- Riesgo: el export MCP depende del webview cargado; automatización headless falla con `EXPORT_EXECUTOR_UNAVAILABLE`.

### Fase 4 — Velocidad, Modo C y Modo B
- Ajustes 10.0: selección inteligente de frames, matcher secuencial (ya existe para video), resolución SfM
  reducida (ya 1200/1600/3200), GLOMAP (no existe), dos pasadas (bridge solo reactivo), presupuesto de
  entrenamiento (existe), modo silencioso (no existe), poses ARKit (no existe).
- Modo C: política determinista, catálogo de acciones, análisis de errores tipados, control de recursos,
  `logs/agent-decisions.jsonl`, recuperación limitada.
- Modo B: proveedor OpenCode Go (User-Agent propio, `x-opencode-session`, `/v1/models`, `/v1/usage`, backoff
  solo 429/5xx, 401/403 sin reintento), Ajustes→IA, 5 puntos de control, validación de esquema, modo offline.
- i18n ES y traducción de mensajes del backend (hoy mapper ad-hoc de 94 regex sobre strings chinos).

### Fase 5 — Evaluación
- Split held-out en preparación de datos; PSNR/SSIM/LPIPS reales; cobertura por poses + nube dispersa;
  recomendaciones de recaptura por zona; persistencia y comparación de runs.

### Fase 6 — Urban
- `SegmentPlan` versionado, presupuesto por segmento, reconstrucción independiente, alineación Sim(3),
  cierre de bucles, `segments.json`, publicación por segmento y visor incremental. No existe nada de esto.

## 6. Riesgos

### Técnicos
1. **Doble ejecutor** legacy (`run_project`) y moderno (`run_inputs_with_reconstruction`): toda política nueva
   debe implementarse dos veces o retirar la ruta legacy (`legacy_work_order.rs`, 1502 líneas).
2. **God objects**: `runner.rs` 12 730 líneas, `artifacts.rs` 5 666, `App.tsx` 2 577, `GaussianViewer.tsx` 1 912;
   sin `ErrorBoundary` en el frontend. Cambios transversales son caros y frágiles.
3. **Sin preflight de RAM/disco**: el prompt lo exige; hoy solo se observa y se clasifica a posteriori.
4. **Sin paralelismo**: lock global de una tarea; no hay segmentos en paralelo (Fase 6).
5. **Sin checkpoints de entrenamiento**: un crash pierde el entrenamiento; Brush solo exporta al final.
6. **Fidelidad**: MoGe-2 (Beta) impone depth/normales estimadas y free-space; puede inventar superficie en zonas
   sin textura. El prompt prohíbe rellenar lo no capturado: hay que hacerlo explícito y medir.
7. **Color/HDR**: no se leen metadatos HDR ni se gestiona color; riesgo de clipping en iPhone HDR (inferido, no ejecutado).
8. **Métricas**: el error de reproyección no se persiste; el registro ≥80 % es un umbral de conteo, no de calidad.
9. **Recuperación**: el retry automático actual es limitado y no tiene decision log; no cumple todavía la sección 13.
10. **Deuda one-off**: `recovery_8016f801.rs` con rutas/hashes hardcodeados; excluir de la base OpenReality3D.

### Plataforma
11. **macOS Alpha y motores sin lock** (ver Fase 2): principal bloqueo para el hardware objetivo.
12. **Windows-first**: job objects, rutas no-ASCII, GPS nativo solo Windows x64; macOS/Linux Alpha.
13. **Sin GPU compatible en el host de auditoría**: no se pudo validar entrenamiento real; el pipeline llegó a SfM.
14. **Memoria**: issue #52 documenta presión severa en M4 16 GB con un dataset grande; hay que medir y presupuestar.

### Licencias y marca
15. **Marca**: `TRADEMARK_POLICY.md` prohíbe usar OOOSplat en versiones modificadas → rebrandear, conservar
    `NOTICE` y avisos, declarar cambios (Apache-2.0 §4.b).
16. **MoGe-2**: pesos MIT, DINOv2-base Apache-2.0, pero el repo ONNX no declara licencia → revisión legal.
17. **CUDA EULA**: solo hay un aviso de 19 líneas, sin texto completo → completar antes de distribuir en Windows/Linux.
18. **FFmpeg LGPL**: distribución dinámica exige avisos y oferta de fuente; no enlazar estáticamente.
19. **OpenSplat (AGPL-3.0)**: no enlazar ni empaquetar; como mucho proceso externo opcional tras ADR.
20. **Hierarchical 3D Gaussians**: licencia de investigación, solo referencia de ideas; no copiar código.

### Seguridad y privacidad
21. **MCP sin auth ni identidad**: cualquier proceso local puede operar la app; mantener loopback y apagado por defecto.
22. **Consentimiento no ejecutable**: `geometryAssistanceEnabled:false` y `confirm_model_export` se aceptan sin
    prueba de aprobación del usuario; el Modo B debe imponerlo en código, no en el prompt del modelo.
23. **Posible fuga de `runtime`** (`process_id`, `config`) en `get_task_status`; no cubierto por tests. Verificar.
24. **Egress de IA**: prompts, rutas y metadatos salen al proveedor; exigir opt-in, redacción y no enviar imágenes
    sin autorización explícita.
25. **Cadena de suministro**: forks de un solo mantenedor, `wgpu` desde git fork sin checksum, Actions por tag
    mayor, sin SBOM/attestations/Dependabot.

## 7. Licencias y cumplimiento

| Componente | Licencia | Uso en OpenReality3D |
|---|---|---|
| OOOSplat (código propio) | Apache-2.0 | Base del fork; conservar LICENSE/NOTICE; declarar cambios; rebrandear |
| FFmpeg/FFprobe | LGPL-3.0-or-later (Windows), LGPL-2.1-or-later (macOS) | Dependencia empaquetada; avisos + oferta de fuente; sin GPL/nonfree |
| COLMAP | BSD-3-Clause | Dependencia empaquetada (build propio ooolabdev) |
| OOOBrush (fork fijado) | Apache-2.0 | Motor de entrenamiento; declarar cambios del fork |
| MoGe-2 (pesos + ONNX) | Pesos MIT; repo ONNX sin licencia declarada; DINOv2-base Apache-2.0 | Revisión legal antes de distribuir |
| ONNX Runtime 1.24.4 + WebGPU EP | MIT | Dependencia empaquetada; avisos |
| CUDA runtime (Windows/Linux) | EULA NVIDIA | Aviso incompleto; completar texto antes de distribuir |
| PlayCanvas / splat-transform / Mediabunny | MIT / MIT / MPL-2.0 | Dependencias frontend; avisos y cumplimiento MPL |
| OpenSplat | AGPL-3.0 | **No enlazar ni empaquetar**; opcional externo tras ADR |
| Hierarchical 3D Gaussians | Licencia de investigación Inria | Solo referencia de ideas; no copiar código |

## 8. Plan de fases revisado

- **Fase 1 (esta)**: auditoría + build/tests + motores/CLI en Windows + baseline schema + handoff Mac.
  **Estado: bloqueada para el cierre literal** (falta Mac y video de referencia). Entregables listos.
- **Fase 2 (siguiente, requiere Mac)**: construir/lockear motores macOS, build reproducible, confirmar Metal,
  resolver cuarentena, correr `cargo test/clippy`. Criterio de entrada: usuario ejecuta `MAC_HANDOFF.md` §3.
- **Fase 3**: OpenCode + MCP v1 en el Mac; cerrar con una tarea real creada/supervisada/cancelada/reanudada/exportada.
- **Fase 4**: Modo C primero (medido contra baseline), luego Modo B con OpenCode Go. No empezar antes de tener
  baseline real y Fase 2 cerrada.
- **Fase 5**: evaluación held-out y recaptura.
- **Fase 6**: urban por segmentos.
- **Fase 7**: optimización, documentación y contribuciones upstream (solo con autorización).

## 9. Verificaciones ejecutadas en esta sesión

| # | Comando | Resultado | Etiqueta |
|---|---|---|---|
| 1 | `npm ci` | OK, 173 paquetes | [hardware-host] |
| 2 | `npm run build` | OK (html-viewer + tsc + vite) | [hardware-host] |
| 3 | `npm test` | OK: 90 archivos/1007 tests + 8 diagnostics | [hardware-host] |
| 4 | `npm run verify:licenses` | OK | [hardware-host] |
| 5 | `npm run verify:docs` | OK (35 md) | [hardware-host] |
| 6 | `npm run test:engine-scripts` | FALLA: tests macOS requieren `/bin/bash` (bash resuelve a WSL y falla por rutas; usar Git Bash/`OOOSPLAT_TEST_BASH`) | [sim] |
| 7 | `cargo check` MSVC y GNU | FALLA: falta Windows SDK/linker; GNU: dlltool CreateProcess | [hardware-host] |
| 8 | `npm run setup:engines:windows` + `verify:engines:windows` | OK: 11 archivos lockeados (FFmpeg/COLMAP/OOOBrush) | [real-engine] |
| 9 | `node scripts/smoke-ffmpeg-windows.mjs` | OK: pins, LGPLv3, probe/decode, frames, Alpha, Unicode | [real-engine] |
| 10 | Instalación aislada del release oficial Windows 0.9.0 | OK (642.8 MB, sha256 `ACE5FCE2…B86C0EEF`), incluye `splatstudio.exe` + motores + MoGe-2 | [real-engine] |
| 11 | `splatstudio health` | OK: COLMAP CPU fallback (`nvidiaSmiNotFound`), Brush CLI, MoGe-2 ready | [real-engine] |
| 12 | `splatstudio probe/plan/extract/generate --inspect` | OK sobre MP4 sintético 8 s: plan Fast 1 fps → 0.125/3.75/30/36; 30 frames; policy v8; GPU Intel UHD 770 | [real-engine] |
| 13 | `splatstudio generate` (pipeline real) | Extracción→features→matching→Mapper CPU, 4 intentos, fallo `Failed to create any sparse model`, 28.8 s; recuperación acotada observada | [real-engine] |
| 14 | `git ls-remote`, GitHub API (releases/issues/PRs), npm registry | 0.9.0 publicada; 25 issues/PRs abiertos; `openreality3d` sin colisión en GitHub/npm | [hardware-host] |

**No verificado en hardware objetivo:** Metal/OOOBrush macOS, COLMAP CPU macOS, build de motores macOS,
`cargo test`/`clippy`, DMG/Gatekeeper, MCP con OpenCode en el Mac, rendimiento y memoria reales,
entrenamiento real con GPU, calidad PSNR/SSIM, y todo el pipeline con video real.

## 10. Decisiones abiertas (checkpoint con el usuario)

1. **Base 0.9.0** en lugar de 0.7.1 (ADR-001): confirmar.
2. **Cierre de Fase 1**: ¿ejecutas `MAC_HANDOFF.md` en el Mac y aportas el video de referencia? Sin eso no hay baseline.
3. **Fork y publicación**: no hay fork remoto ni autorización; ¿crear fork y subir ramas? (No se publicó nada.)
4. **Windows Build Tools** (opcional): instalar VS Build Tools + Windows SDK para verificar Rust en este host,
   o dejar la verificación Rust solo para el Mac.
5. **Nombre**: `OpenReality3D` no colisiona en GitHub/npm; falta búsqueda de marcas (web no disponible). Confirmar provisional.
6. **MoGe-2 / CUDA EULA**: revisión legal antes de distribuir; ¿se mantiene MoGe-2 por defecto o se deja opcional?
7. **Motores macOS**: lockear el build propio (Fase 2) y, si se quiere, preparar contribución upstream del lock.

## 11. Anexos

- `docs/openreality3d/PROGRESS.md` — estado, verificado, pendiente, bloqueos.
- `docs/openreality3d/DECISIONS.md` — ADR-001…006.
- `docs/openreality3d/baseline.json` — esquema y estado (sin mediciones reales).
- `docs/openreality3d/MAC_HANDOFF.md` — comandos exactos para el Mac mini M4.
- `docs/openreality3d/audit/*.md` — auditorías detalladas por rebanada.
