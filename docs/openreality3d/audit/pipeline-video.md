# AuditorÃ­a de rebanada: pipeline multimedia / geometrÃ­a

- Repo: `<USERPROFILE>\Downloads\3D\ooosplat`, rama `feat/openreality3d`, tag `0.9.0`, HEAD `a4aa6c7` (base v0.9.0). AuditorÃ­a de solo lectura: no se compilÃ³, ejecutÃ³ ni modificÃ³ el repo.
- Alcance: `src-tauri/src/video/*`, `pipeline/input*`, `feature_*`, `sfm_*`, `planner/*`, `presets/*`, `estimate.rs`, `splat_budget.rs`, `brush_*`, `training_initialization.rs`, `engines/{colmap,colmap_ba,brush,gpu_selection,health,ffmpeg,ffprobe}.rs`, `reconstruction/*`, mÃ¡s la superficie UI/MCP que los expone.

## 1. Resumen ejecutivo

1. El pipeline real es un runner monolÃ­tico en Rust con una mÃ¡quina de estados fija de 8 acciones (`work_order.rs:11-62`), checkpoints durables en `state.json` y reanudaciÃ³n por artefactos validados; no hay orquestador de agente ni motor de decisiÃ³n.
2. AnÃ¡lisis de entrada vÃ­a `ffprobe` de un Ãºnico stream `v:0` (`ffprobe.rs:65-101`): duraciÃ³n, dimensiones, FPS, frames, rotaciÃ³n, codec, `pix_fmt` y alfa. No se leen metadatos HDR/color ni profundidad de bits efectiva.
3. VFR sÃ­ se trata, y para todo video con policy â‰¥4 (default v8): se lee la tabla real de PTS con `-show_frames` y se corrigen los timestamps del plan (`panorama.rs:314-421`; `runner.rs:1740-1797`).
4. La extracciÃ³n de frames es uniforme en tiempo (filtro `fps=` o `select` por Ã­ndice exacto). No existe selecciÃ³n por movimiento, nitidez ni duplicados: grep de `blur|sharpness|motion|phash|laplacian` en `src-tauri/src` no devuelve nada aplicable.
5. FPS objetivo por calidad: 6/8/12 con rescue 9/12/15 (`config/pipeline-optimization.json:101-107,137-143,173-179`), mÃ­nimo 30 frames (`frame_plan.rs:207-219`).
6. SfM es COLMAP 4.2.1 incremental Ãºnicamente; no hay GLOMAP ni mapper global (grep `glomap` = 0). Video â†’ `sequential_matcher` (overlap 10 + loop detection con vocab tree); imÃ¡genes â†’ `exhaustive_matcher` por default (`runner.rs:711-723`, `metadata.rs:25-31`, `colmap.rs:1354-1385`).
7. CÃ¡mara Ãºnica `SIMPLE_RADIAL` para video/imÃ¡genes (`colmap.rs:1259-1271`); ERP usa `EQUIRECTANGULAR` con `init_min_tri_angle=1` (`colmap.rs:1597-1607,1676-1687`). No se usa focal EXIF (se pasa `None` en `runner.rs:4818,4833`).
8. BA local Ceres + Caspar GPU global solo si `keypointsâ‰¥2M` y `verified_matchesâ‰¥2M` y el probe real de GPU pasa (`colmap_ba.rs:64-111`); policy BA v5 (growth ratio 1.30) por feature default (`ba_policy.rs:5-33`, `Cargo.toml`).
9. MÃ©trica de reconstrucciÃ³n = solo `input_images`, `registered_images`, ratio y `points_3d` (`validator.rs:23-75`). No hay error de reproyecciÃ³n, error por vista ni componentes multi-modelo (se elige el modelo con mÃ¡s registradas, `mapper_outcome.rs:27-73`).
10. Entrenamiento con OOOBrush 1.1.0: 8k/15k/30k steps, resoluciÃ³n 1600/1920/3200â€“source, presupuesto de splats automÃ¡tico y export Ãºnico del PLY final; no hay checkpoints intermedios de entrenamiento (`brush.rs:365-424`).
11. MoGe-2 sÃ­ es real y offline (depth/normal priors, free-space, post-cull con votos) y alimenta a Brush por CLI `--geometry-*` (`reconstruction/geometry.rs:32-138`, `geometry_supervision.rs`).
12. PSNR/SSIM solo se parsean del stdout de Brush para la UI y no se persisten ni son mÃ©trica held-out (`runtime.rs:157-188`, `reference_view.rs:487-489`).
13. GPS solo aplica a imÃ¡genes (EXIF/XMP) y el refino nativo solo corre en Windows x64; en otras plataformas hace fallback visual (`gps_runner.rs:207-367`). Video no tiene GPS; no hay ARKit/poses externas.
14. La UI/MCP exponen quality, muestreo (ratio/FPS o removal FPS), toggle de geometrÃ­a, GPU y respuestas de admisiÃ³n; todo lo demÃ¡s (resoluciÃ³n SfM, matcher, mapper, steps, splat budget) estÃ¡ hardcodeado en el JSON de config embebido (`mcp/mod.rs:882-895`, `pipeline_config.rs:10-11`).
15. Base sÃ³lida para Modo C por determinismo/reanudaciÃ³n, pero faltan: capa de decisiÃ³n, API paramÃ©trica, evaluaciÃ³n de calidad, segmentaciÃ³n urbana, poses ARKit y SfM global.

## 2. Arquitectura y flujo real

**Entrada de ejecuciÃ³n.** El path moderno de generaciÃ³n es `PipelineRunner::generate_inputs` â†’ `run_inputs` â†’ `run_inputs_with_reconstruction` (`inputs_runner.rs:1017-1060,1063-â€¦`); el entry escalar antiguo se conserva para diagnÃ³stico/import (`runner.rs:2145-2167`). La admisiÃ³n rechaza COLMAP import (`input_admission.rs:11` `COLMAP_IMPORT_ENABLED=false`), acepta video `.mp4/.mov` (`input_discovery.rs:37-42`), carpetas de imÃ¡genes y listas de imÃ¡genes (`inputs.rs:327-421`), con lÃ­mite de un Ãºnico modelo COLMAP por set.

**Flujo por etapas (evidencia):**

1. **Preflight/anÃ¡lisis** â€” `inspect_material` cachea por identidad y llama `analyze_media` (probe + detecciÃ³n de proyecciÃ³n + plan de frames) (`inputs.rs:790-818`); `probe_video_metadata` ejecuta `ffprobe -select_streams v:0 -show_streams -show_format -of json` con tope de 8 MiB (`ffprobe.rs:12,65-101`). DetecciÃ³n ERP: MP4 2:1 + metadatos Spherical; rechaza estÃ©reo, cropeado, rotado 90/270 y proyecciones no equirectangulares (`panorama.rs:49-109`).
2. **Plan de frames** â€” `QualityV2FrameSelection` calcula `initialFps`, `rescueMaxFps`, mÃ­nimo 30 y pool de candidatos (`frame_plan.rs:92-255`); `GenerationPolicy::frame_plan*` aplica ratio/FPS manual o removal FPS por material (`generation_policy.rs:261-334`).
3. **Timeline real (VFR)** â€” si `panorama || policy>=4`, se ejecuta `actual_frame_plan` (`ffprobe -show_frames -show_entries frame=best_effort_timestamp*`), se validan monotonicidad y tope 1M frames, y se corrigen timestamps/candidatos (`panorama.rs:314-439`; `runner.rs:1740-1797`). Se persiste `panorama-frame-times.json`.
4. **ExtracciÃ³n** â€” modo uniforme: `fps={sampling_fps}`, scale lanczos a 1920 o target exacto, JPEG q:v 2; con alfa: PNG RGBA + mÃ¡scara binaria por `alphaextract/lut` (`ffmpeg.rs:1004-1065`). Modo exacto (Quality v2): `select` en Ã¡rbol balanceado por Ã­ndices de origen, `-fps_mode passthrough`, `-stats_enc_pre` para mapear frame de salida â†’ Ã­ndice/PTS de origen y manifiesto `frame-extraction-map.json` (`ffmpeg.rs:886-1001,143-340,45-77`). `validate_extraction` comprueba nombres, dimensiones y espejo a `colmap_frames` (`ffmpeg.rs:1085-1190`).
5. **SfM** â€” features `SIMPLE_RADIAL`/`single_camera=1` con `max_image_size` y `max_num_features` por perfil; matching segÃºn tipo; mapper incremental; validaciÃ³n; expansiÃ³n condicional. Ver Â§3(c).
6. **ReconstrucciÃ³n multi-fuente** â€” `inputs_runner.rs` agrupa por cÃ¡mara (`camera_groups.rs:103-155`, solo por dimensiones), extrae features por grupo, genera listas de pares (secuencial cuadrÃ¡tico 1,2,4â€¦512 o bloques de 50 exhaustivos) y usa `matches_importer` para cruces (`inputs_runner.rs:3053-3099,3134-3148`), luego `map_visual`/`map_reshoot` (`inputs_runner.rs:3605-3716`).
7. **Segunda pasada condicional SfM** â€” `bridge_backfill` solo si ratio de registro < 0.8 y hay presupuesto (candidatos âˆ’ seleccionados), rellenando huecos internos/bordes con hasta +20% de frames (`bridge_backfill.rs:20-22,98-216,218-320`; `inputs_bridge.rs:1-11`), mÃ¡s `sfm_expansion` que reintenta pares no verificados vÃ­a retrieval y re-ejecuta el mapper solo si cambiÃ³ el grafo verificado (`sfm_expansion.rs:20-72,147-294`; `inputs_runner.rs:3101-3160`).
8. **GPS** â€” solo fuentes no-video; `gps::collect` lee EXIF/XMP; si la geometrÃ­a es usable, `pose_prior_mapper` refina (Sim3) y si falla vuelve al modelo visual (`gps_runner.rs:207-383`; `video/gps.rs:101-420`; `reconstruction/gps.rs:332-377`). Gate de plataforma: solo Windows x64 (`gps_runner.rs:319-330`).
9. **Dataset de entrenamiento** â€” se escribe `work/brush/dataset/{images,sparse/0}` con modelo derivado, undistort a PINHOLE, restauraciÃ³n de alfa, y para ERP caras cÃºbicas con poses nuevas; se elige una `reference` para preview (`input_dataset.rs:200-729`).
10. **GeometrÃ­a (MoGe-2)** â€” prepara dataset de depth/normales y mapa de free-space en worker WGPU separado; calibra depth con validaciÃ³n espacial cruzada contra puntos SfM (`reconstruction/geometry.rs:213-320`); post-cull por votos (`minimumVotes=2`).
11. **Brush** â€” `--total-train-iters`, `--max-resolution`, `--refine-every`, `--max-splats`, densificaciÃ³n, `--export-every total`, `--export-name final.ply.tmp`, dataset; panorama fija `--growth-start-iter 0 --sh-degree 3` (`brush.rs:365-424`); polÃ­tica de GPU/CubeCL en `brush.rs:207-339`.
12. **PublicaciÃ³n** â€” `inspect_gaussian_ply` valida header, conteo y propiedades mÃ­nimas (`ply.rs:49-90`); luego artefactos/publicaciÃ³n (`pipeline/publication.rs`).

## 3. Funcionalidad existente relevante

| Capacidad | DÃ³nde vive | Estado | Evidencia |
|---|---|---|---|
| (a) Metadata de video: duraciÃ³n/FPS/frames/rotaciÃ³n/codec/pix_fmt/alfa | `video/probe.rs` | Real, parcial | `probe.rs:7-19,95-165`; `ffprobe.rs:65-101` |
| (a) HDR / color / bit depth | â€” | Ausente | grep `color_primaries|color_transfer|bt2020|smpte2084|arib-std-b67` sin coincidencias en `src-tauri/src`; `pix_fmt` solo se usa para alfa (`probe.rs:150-192`) |
| (a) VFR / PTS reales | `video/panorama.rs` + `runner.rs` | Real (policy â‰¥4) | `panorama.rs:314-439`; `runner.rs:1740-1797` |
| (a) RotaciÃ³n de display | `probe.rs`, extracciÃ³n | Parcial | rotaciÃ³n leÃ­da (`probe.rs:137-148`) y dimensiones conmutadas (`probe.rs:25-39`); la extracciÃ³n no fija `-noautorotate`, autorotate se infiere de FFmpeg (no ejecutado) |
| (a) DetecciÃ³n ERP y rechazo de estÃ©reo/crop/no-ERP | `video/panorama.rs` | Real | `panorama.rs:49-109,130-220` |
| (a) ImÃ¡genes: dimensiones/alfa/mixtas; ERP por metadatos GPano | `image_sequence.rs`, `image_projection.rs` | Real | `image_sequence.rs:99-175`; `image_projection.rs:44-58,207-300,433-453` |
| (a) GPS EXIF/XMP solo imÃ¡genes | `video/gps.rs`, `gps_runner.rs` | Real, limitado | `video/gps.rs:101-420`; `gps_runner.rs:207-367`; video excluido en `inputs_runner.rs:2754-2767` |
| (b) FPS por calidad 6/8/12 (+rescue 9/12/15) y mÃ­nimo 30 | `frame_plan.rs`, config | Real | config `:101-107,137-143,173-179`; `frame_plan.rs:8-12,207-249` |
| (b) SelecciÃ³n por movimiento/nitidez/duplicados | â€” | Ausente | grep sin resultados; solo `dedup_by_key(source_frame_index)` (`frame_plan.rs:230`) |
| (b) ExtracciÃ³n uniforme + exacta con mapeo origenâ†’salida | `engines/ffmpeg.rs` | Real | `ffmpeg.rs:80-141,143-340,886-1001` |
| (b) LÃ­mites: pool rescue, budget bridge +20%, tope 1M frames | `frame_plan.rs`, `panorama.rs` | Real | `frame_plan.rs:62-69`; `panorama.rs:339,423-439` |
| (c) Matcher por tipo: video secuencial / imÃ¡genes exhaustivo | `runner.rs`, `metadata.rs` | Real | `runner.rs:711-723`; `metadata.rs:25-31`; `inputs_runner.rs:2999-3016` |
| (c) Loop detection con vocab tree (overlap 10, period 10, 50 imgs) | `engines/colmap.rs` | Real | `colmap.rs:1150-1181,1354-1385` |
| (c) Mapper: solo incremental COLMAP; sin GLOMAP/global | `engines/colmap.rs` | Real (limitaciÃ³n) | `colmap.rs:1499-1526`; grep `glomap` = 0 |
| (c) ResoluciÃ³n/features SfM por perfil 1200/1600/3200 y 4k/8k/16k | config, `quality.rs` | Real, hardcodeado | config `:193,210,227,244,261,278` y features `:103,139,175`; `quality.rs:151-155`; ERP cap `inputs_runner.rs:94-104` |
| (c) CÃ¡mara: SIMPLE_RADIAL single_camera; ERP EQUIRECTANGULAR | `colmap.rs` | Real (rÃ­gido) | `colmap.rs:1259-1271,1597-1607,1676-1687` |
| (c) Focal/EXIF como prior | â€” | Ausente | `runner.rs:4818,4833` pasan `None`; no hay lectura de focal EXIF en el slice |
| (c) Multi-modelo/componentes | `mapper_outcome.rs` | Parcial | elige el modelo con mÃ¡s registradas (`:27-73`); no hay fusiÃ³n de componentes |
| (c) BA Ceres/Caspar + policy v5 (1.30) | `colmap_ba.rs`, `ba_policy.rs` | Real | `colmap_ba.rs:40-111`; `ba_policy.rs:5-33`; features default en `Cargo.toml` |
| (c) MÃ©tricas de registro/reproyecciÃ³n | `validator.rs` | Parcial | solo `registered_ratio`/`points_3d` (`:23-75`); el error de reproyecciÃ³n solo aparece como texto de log de COLMAP, no se parsea ni persiste (`runner.rs:6939,11948-11954`) |
| (d) Steps/resoluciÃ³n por perfil 8k/15k/30k y 1600/1920/3200+ | config, `brush.rs` | Real | config `:86-95,122-131,158-167,187-288`; `brush.rs:365-424` |
| (d) Presupuesto de splats automÃ¡tico + retry OOM âˆ’20% | `splat_budget.rs`, `generation_policy.rs` | Real | `splat_budget.rs:21-44,121-127`; `generation_policy.rs:359-520` |
| (d) Checkpoints de entrenamiento | `state.json` | Parcial | flags `brush_complete`; Brush exporta solo el PLY final (`brush.rs:397-405`), no hay reanudaciÃ³n intra-training |
| (d) PSNR/SSIM separada (held-out) | `runtime.rs` | No | solo parseo de stdout para UI (`:157-188`; `RuntimePanel.tsx:106`); sin split eval (`reference_view.rs:487-489`) |
| (d) MoGe-2 depth/normal + free-space + post-cull | `geometry*.rs`, config | Real (Beta) | `reconstruction/geometry.rs:32-138,213-320`; config `:7-17`; `geometry_supervision.rs:105-200` |
| (d) Memoria/GPU: VRAM por nvidia-smi, perfiles 8/12 GiB, CubeCL | `health.rs`, `gpu_selection.rs`, `brush.rs` | Real | `health.rs:1446`; config `:60-67`; `gpu_selection.rs:26-130`; `brush.rs:207-339` |
| (e) ParÃ¡metros expuestos UI/MCP | `mcp/mod.rs`, `src/components` | Parcial | quality, sampling, geometry, autoRetry, GPU, answers (`mcp/mod.rs:880-895`); `FrameFpsControl.tsx:24-65`; `App.tsx:1429-1450` |
| (f) NÃºcleo determinista reanudable | `work_order.rs` | Real | `:11-62`; checkpoints en `state.json` |
| (f) Poses ARKit / pose priors externas | â€” | Ausente | solo `pose_priors` GPS (`reconstruction/gps.rs:332-377`; `gps_runner.rs:556`) |
| (f) SegmentaciÃ³n urbana / tiles | â€” | Ausente | grep `segment|tile|submap|urban` sin coincidencias de pipeline; solo reshoot incremental |
| (g) ProyecciÃ³n ERPâ†’caras (FOV 92Â°) y undistort | `panorama.rs`, `input_dataset.rs` | Real | `panorama.rs:19,473-479,540-543,1030+`; `input_dataset.rs:640-729,733+` |
| (g) Escala mÃ©trica | `gps_runner.rs` | Parcial | Sim3 solo GPS/imÃ¡genes/Win x64; el propio log dice "estimates, not survey guarantees" (`:365`) |

## 4. Reutilizar tal cual / extender / implementar desde cero

**Reutilizar tal cual (bajo riesgo):**
- `video/probe.rs` + `engines/ffprobe.rs` (con topes y diagnÃ³stico) y `prepared_video_dimensions` para escalado/rotaciÃ³n.
- Planificador de frames (`frame_plan.rs` + `generation_policy.rs:261-334`) y su lectura de PTS reales (VFR) con validaciÃ³n monotÃ³nica.
- ExtracciÃ³n FFmpeg (uniforme y exacta) con manifiesto de mapeo origenâ†’salida y validaciÃ³n de espejo (`ffmpeg.rs:143-340,1085-1190`).
- Envoltorios COLMAP (features/matchers/mapper/BA) y selecciÃ³n Ceres/Caspar (`colmap.rs`, `colmap_ba.rs`), incluido el manejo de rutas no-ASCII vÃ­a ruta relativa ASCII (`runner.rs:4770-4775`).
- MÃ¡quina de estados reanudable (`work_order.rs:11-62`) y checkpoints/validadores de artefactos; `ReconstructionValidator` como gate bÃ¡sico.
- Envoltorio Brush (`brush.rs:365-424`) con presets y polÃ­tica GPU; `splat_budget.rs` como techo determinista.
- Pipeline MoGe-2 (si el caso es pinhole/ERP) y su calibraciÃ³n cross-validated (`reconstruction/geometry.rs:213-320`).
- Lector GPS EXIF/XMP y `pose_prior_mapper` (base directa para ARKit/EXIF priors).
- `estimate.rs` calibrado por histÃ³rico para planificaciÃ³n de Modo C.

**Extender (cambios acotados):**
- Exponer por config/API: `sfmMaxImageSize`, `sfmMaxFeatures`, matcher/overlap/loop, mapper flags, steps/resoluciÃ³n, splat budget, geometrÃ­a por vista.
- Generalizar la segunda pasada: hoy `bridge_backfill` es reactiva y limitada a +20%; convertirla en "pass 2" configurable (coarse SfM â†’ submuestreo â†’ SfM denso) reutilizando `sfm_expansion.rs`.
- AÃ±adir evaluaciÃ³n held-out post-training usando `reference_view`/cÃ¡maras registradas y render de Brush (PSNR/SSIM/LPIPS) y persistirla como artefacto.
- AÃ±adir ingesta de poses externas (ARKit/ARCore/EXIF focal) escribiendo `pose_priors`/cÃ¡mara inicial en la DB COLMAP (ya existe el camino GPS).
- Pre-filtro de frames por nitidez/movimiento/duplicados antes del plan (hoy no existe).
- SegmentaciÃ³n: orquestar mÃºltiples proyectos por tile sobre `reshoot`/snapshot v3 (ya hay fusiÃ³n incremental con poses fijas), no hay soporte real de stitching.

**Implementar desde cero:**
- Capa de decisiÃ³n/agente (Modo A/B/C) y tool surface MCP para parÃ¡metros del pipeline y segmentos (fuera de esta rebanada: ver auditorÃ­a MCP).
- SfM global/GLOMAP o mapper jerÃ¡rquico; hoy solo incremental.
- MÃ©trica de calidad geomÃ©trica (reproyecciÃ³n, error por vista, completitud/cobertura) y gate de calidad.
- EvaluaciÃ³n de fidelidad con ground truth y gestiÃ³n de color/HDR.
- Estrategia urbana por segmentos (planificaciÃ³n de cobertura, solape, merge, georreferencia multi-segmento).
- Poses ARKit y escala mÃ©trica fuera de imÃ¡genes/Windows.

## 5. Huecos y riesgos concretos

**TÃ©cnicos**
- **Fidelidad/relleno inventado**: MoGe-2 impone depth/normales estimadas y free-space supervision en el entrenamiento (`reconstruction/geometry.rs:32-138`); en zonas sin textura/reflectantes puede "inventar" superficie o carvar estructuras finas con el post-cull (`minimumVotes=2`). El propio repo lo marca Beta.
- **Sin evaluaciÃ³n real**: PSNR/SSIM provienen del log de Brush sobre sus vistas de evaluaciÃ³n internas, no de un split held-out; no se persisten ni bloquean publicaciÃ³n (`runtime.rs:157-188`; `reference_view.rs:487-489`; `docs/FINE_SPLAT_BUDGET.md:35,51`).
- **CÃ¡mara rÃ­gida**: una `SIMPLE_RADIAL` compartida para todo el video/imÃ¡genes; mezclar focales/zoom o recortes rompe la calibraciÃ³n. El agrupado de cÃ¡maras solo compara dimensiones (`camera_groups.rs:103-155`).
- **Sin HDR/color management**: `pix_fmt` 10-bit se acepta pero la salida JPEG/PNG y Brush trabajan en 8-bit sin tone mapping; riesgo de clipping en material HDR (inferido, no ejecutado).
- **Registro como Ãºnica mÃ©trica**: `registered_ratio â‰¥ 0.8` cuenta imÃ¡genes, no calidad; un set fÃ¡cil puede pasar con poses malas. El error de reproyecciÃ³n de COLMAP no se computa ni persiste como mÃ©trica (solo texto de log, `runner.rs:6939,11948-11954`).
- **Bridge limitado**: la segunda pasada solo actÃºa bajo 0.8 de registro, con presupuesto +20% y sin re-mapper global; videos con huecos grandes quedan fuera.
- **Sin checkpoints de entrenamiento**: Brush exporta solo al final (`--export-every total`), un crash pierde horas de GPU; el retry OOM baja `max_splats` (âˆ’20% del confirmado) y puede reducir detalle.
- **ERP**: SfM sobre ERP reducido (2048/3072/4096) y luego 6 caras de 92Â° FOV; costuras, polos y re-derivaciÃ³n de intrÃ­nsecos son fuentes de error no medidas.
- **EstimaciÃ³n**: ETA es heurÃ­stica con anclas de benchmark 2026-09-27 y calibraciÃ³n histÃ³rica (`estimate.rs:250-350`), no una mediciÃ³n del run.
- **Config por env**: `OOOSPLAT_PIPELINE_CONFIG` se lee en runtime y sustituye el JSON embebido (validado con `deny_unknown_fields`) (`pipeline_config.rs:10-11,233-256`); en producciÃ³n es una superficie de cambio no versionada por tarea.
- **Superficie MCP mÃ­nima**: 13 herramientas y ningÃºn parÃ¡metro de SfM/entrenamiento (`mcp/mod.rs:891-905`); insuficiente para Modo A/C paramÃ©trico.
- **Import COLMAP deshabilitado**: `COLMAP_IMPORT_ENABLED=false` (`input_admission.rs:11`), lo que bloquea reutilizar reconstrucciones externas (relevante para urban/GT).

**Licencias**
- FFmpeg/FFprobe: build BtbN `win64-lgpl-shared 8.1.3`, LGPL-3.0-or-later con cÃ³decs GPL deshabilitados (`engines/manifest.json`). DistribuciÃ³n dinÃ¡mica exige avisos y oferta de fuente.
- COLMAP: BSD-3-Clause, pero es un build propio de `ooolabdev` (`colmap-4.2.1-runtime.2`, commit `bd1fcf65`) con CUDA + Caspar; el manifiesto no declara licencia de Caspar â†’ **verificar**.
- OOOBrush: Apache-2.0 segÃºn manifiesto (`ooo-v1.1.0`, binario fijado por SHA); el check de salud exige `brush-cli 1.0.0` (`health.rs:590-599`), discrepancia de etiqueta a vigilar.
- MoGe-2: MIT declarado en `engines/inference-runtime.json:12`, con enlace separado a la licencia de pesos originales â†’ **verificar tÃ©rminos de pesos**.
- Modelo/COLMAP/Caspar: componentes de terceros empaquetados; auditar `licenses/` y obligaciones de redistribuciÃ³n.

**Plataforma**
- Windows x64 es la plataforma primaria; macOS arm64 y Ubuntu 24.04 son Alpha, COLMAP CPU-only en macOS (`health.rs:782-836`); GPS nativo solo Windows (`gps_runner.rs:319-330`); MoGe WebGPU verificado en Windows, CPU en Linux/macOS (`docs/GENERATION_POLICY.md:17,30-32`).
- CUDA exige driver â‰¥580.00 y compute â‰¥7.5 (`engines/manifest.json`); detecciÃ³n de GPU vÃ­a `nvidia-smi` (`health.rs:1446`), sin path AMD/Intel para COLMAP.
- Rutas no-ASCII/UNC en Windows resueltas solo por ruta relativa ASCII hacia COLMAP (`runner.rs:4770-4775`); verificar en escenarios reales.
- Rendimiento: mapper incremental CPU-bound; el estimador asume un orden de magnitud, no hay paralelizaciÃ³n por segmentos.

## 6. Verificaciones realizadas

Comandos de solo lectura (sin build/test/install):
- `git log --oneline -3; git status --short; git branch --show-current; git describe --tags` â†’ `a4aa6c7`, rama `feat/openreality3d`, tag `0.9.0`, Ã¡rbol limpio.
- `Get-ChildItem src-tauri/src -Recurse -Filter *.rs` + conteo de lÃ­neas de ~45 archivos de la rebanada (p. ej. `runner.rs` â‰ˆ 12k, `inputs_runner.rs` 4059, `colmap.rs` 3851, `panorama.rs` 2194, `image_sequence.rs` 2316).
- `Select-String`/grep sobre `src-tauri/src`: `glomap` â†’ 0; `blur|sharpness|motion|phash|laplacian` â†’ solo dedup por Ã­ndice; `psnr|ssim` â†’ `runtime.rs` + frontend; `segment|tile|submap|urban` â†’ sin pipeline; `pose_prior|arkit` â†’ solo GPS.
- Lectura Ã­ntegra o dirigida de: `video/{probe,frame_plan,panorama,image_sequence,image_projection,gps}.rs`; `pipeline/{inputs,input_discovery,generation_policy,splat_budget,estimate,work_order,camera_groups,bridge_backfill,sfm_expansion,inputs_bridge,gps_runner,validator,input_dataset}.rs` (secciones); `engines/{ffmpeg,ffprobe,colmap,colmap_ba,brush,gpu_selection,health}.rs` (secciones); `presets/{quality,pipeline_config,panorama_training}.rs`; `reconstruction/{geometry,reference_view,ply,mapper_outcome}.rs`; `config/pipeline-optimization.json`; `engines/manifest.json`; `Cargo.toml`; `mcp/mod.rs` (definiciones); `src/components/{RuntimePanel,FrameFpsControl}.tsx`; `docs/{GENERATION_POLICY,FINE_SPLAT_BUDGET}.md`.
- `Cargo.toml`: `default = ["sfm-ba-130-default","sfm-retrieval-cache","sfm-match-delta"]` â†’ BA policy v5.
- No se ejecutÃ³ ningÃºn binario, test, `npm install` ni build; no se abriÃ³ la app.

## 7. Preguntas abiertas / no verificado

1. **RotaciÃ³n en extracciÃ³n**: no se verificÃ³ por ejecuciÃ³n si FFmpeg aplica autorotate y si el target de escala ya rotado coincide; el cÃ³digo no pasa `-noautorotate`.
2. **Split de evaluaciÃ³n de Brush**: el CLI fijado no expone en el repo su schedule de evaluaciÃ³n; no se sabe si PSNR/SSIM son train-views o held-out (solo se parsea el log).
3. **Caspar**: licencia, cobertura de arquitecturas CUDA y comportamiento exacto del fallback Ceres no verificados desde el binario; solo por manifiesto y cÃ³digo.
4. **Mapper CPU-only**: no se comprobÃ³ si el build fijado usa GPU para el mapper incremental (tÃ­picamente CPU); Caspar solo acelera BA global.
5. **macOS/Linux**: capacidades reales Alpha (COLMAP CPU, Brush Metal/Vulkan, MoGe CPU) no ejecutadas.
6. **Licencia de pesos MoGe-2**: el manifiesto apunta a MIT pero tambiÃ©n a un README de pesos; no se descargÃ³ ni leyÃ³.
7. **`OOOSPLAT_PIPELINE_CONFIG` en release**: se lee sin `cfg(debug_assertions)`; no se verificÃ³ si el instalador lo documenta como superficie soportada.
8. **PrecisiÃ³n numÃ©rica ERPâ†’caras** (focal, seam, polos): no ejecutada; solo lectura de `panorama.rs:473-543`.
9. **Comportamiento con focales mixtas**: el cÃ³digo agrupa por dimensiones; no se probÃ³ un dataset real con zoom para confirmar el fallo esperado.
10. **Calidad del estimador** (`estimate.rs`): los anclas y exponentes no se recalibraron; no se comparÃ³ contra runs reales.
11. **Uso de `pipeline/runner.rs` legacy vs `inputs_runner.rs`**: se confirmÃ³ el dispatch moderno (`runner.rs:2145-2167`), pero no se trazÃ³ cada rama de recuperaciÃ³n/continuaciÃ³n antigua.
12. **MÃ©tricas no calculables hoy**: PSNR/SSIM held-out, LPIPS, error de reproyecciÃ³n persistido, error de pose, completitud/cobertura, artefactos flotantes, exactitud de escala geogrÃ¡fica (GPS solo estima) y accuracy geomÃ©trica contra GT. Ninguna existe como artefacto medible en este slice.