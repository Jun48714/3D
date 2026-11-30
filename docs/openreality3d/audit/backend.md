# Auditoría backend / orquestación — OOOSplat 0.9.0

- **Rebanada:** `src-tauri/src/{pipeline,tasks,project,commands,process}`, `failure.rs`, `error.rs`, `lib.rs`.
- **Base:** rama `feat/openreality3d`, tag `0.9.0` = `a4aa6c73839439f8239caee8fc1cbf86a178a878`; árbol limpio.
- **Método:** lectura estática del código Rust real (149 archivos, 137 563 líneas). No se ejecutaron builds ni tests (los corre el lead).
- **Convención:** `ruta:línea` relativa a `ooosplat/`. `[verificado]` = leído en código; `[no verificado]` = no ejecutado.

## 1. Resumen ejecutivo

1. El backend **no orquesta por etapas** sino por un **work order determinista de acciones** (`GenerationAction`, `pipeline/work_order.rs:11-20`); `next_action` (`work_order.rs:31-62`) decide el siguiente paso leyendo checkpoints persistidos. `PipelineStage` (`pipeline/state.rs:5-19`) es solo la vista de progreso/IPC.
2. Hay **tres ejecutores**: legacy single-source `run_project` (`runner.rs:4458-5143`), moderno multi-input `run_inputs_with_reconstruction` (`inputs_runner.rs:1063-2681`) y reshoot incremental (`runner.rs:3828+`). GUI y MCP crean tareas con `inputs` → ruta moderna (`tasks/mod.rs:2163-2170`); el comando legacy `start_pipeline` sigue expuesto (`commands/mod.rs:2034-2080`, `lib.rs:159`).
3. La persistencia es **JSON atómico**, no SQLite: `project.json`, `state.json`, `tasks.json`, `publish-transaction.json`. SQLite (`rusqlite`) se usa solo para el `database.db` de COLMAP y su recuperación (`pipeline/sqlite_recovery.rs:50-80`).
4. `resume`/`continue` no reinician recetas: releen `state.json`, recomputan `Readiness` validando artefactos en disco y conservan allowances consumidas (`runner.rs:2628-2692`, `2751-2772`, `tasks/mod.rs:2965-2982`).
5. Los reintentos automáticos son **acotados y tipados**: fallback de reconstrucción/training (`execution_plan.rs:78-100`, `inputs_runner.rs:3791-3833`) y un único retry de OOM de Brush al 80 % del fallo confirmado (`generation_policy.rs:504-520`).
6. Concurrencia: **una sola tarea pesada** por proceso mediante `generation.lock` con `try_lock` (`tasks/mod.rs:1989-2000`) más chequeo en memoria (`tasks/mod.rs:1816`). No hay paralelismo intra-tarea: las etapas son secuenciales.
7. Cancelación **cooperativa** por `CancellationToken` (`process/mod.rs:407-413`); el proceso hijo se mata con job objects/grupos (`process/mod.rs:26-56`, `155-189`). Un crash deja tareas `Interrupted` al recargar (`tasks/mod.rs:817-875`).
8. Logs: por motor en `<project>/logs/*.log` con lecturas acotadas y cursor (`tasks/logs.rs:14-27`); journal de eventos `activity-<run>.log` JSONL (`tasks/activity.rs:19-35`); `recent_events` capado a 500 (`tasks/mod.rs:2524-2526`).
9. Errores tipados con clasificación versionada (`error.rs:33-68`, `failure.rs:9-31`, `207-218`); solo `InputAdmission`/`GeometryUnavailable` tienen IPC estructurado, el resto viaja como string (`error.rs:147-169`).
10. Publicación de `final.ply` es **transaccional y crash-safe**: 5 fases y reconciliación (`publication.rs:26-39`, `180-232`, `297+`; `runner.rs:3172-3313`).
11. Métricas existentes: ratio de registro, puntos 3D, splat count y warning de calidad (`reconstruction/validator.rs:10-75`); PSNR/SSIM solo en runtime vivo (`pipeline/runtime.rs:182-186`), no se persisten como evaluación.
12. **No existe ningún código de agente/IA**: 0 coincidencias de `jsonl`, `agent-decisions`, `openai`, `opencode` en `src-tauri/src`. Modo A/B/C, catálogo de acciones, decision log, checkpoints IA y presupuestos de hardware hay que construirlos.
13. Lo reutilizable tal cual es el esqueleto determinista (work order + checkpoints + transacción de publicación + MCP v1); lo que falta es la capa de política/evaluación/segmentación.
14. Deuda mayor: `runner.rs` (12 730 líneas) y `artifacts.rs` (5 666) como God objects, doble ejecutor legacy/moderno, versionado `v1..v8` de políticas y `recovery_8016f801.rs` (recuperación one-off con rutas `D:\`/`E:\` hardcodeadas).
15. Riesgo de plataforma: el código es Windows-first (job objects, `creation_flags`, workaround de rutas no-ASCII en COLMAP `runner.rs:4770-4775`); macOS/Linux están en Alpha y no se verificaron aquí.

## 2. Arquitectura y flujo real

### 2.1 Mapa de módulos

- `lib.rs:61-129`: builder Tauri 2, single-instance, `PipelineController`, `McpController`, arranque de `tasks.initialize()`/`import_projects()`. `lib.rs:130-222`: superficie IPC (~90 comandos).
- `pipeline/`: orquestación. `runner.rs` (12 730 líneas) es el ejecutor; `inputs_runner.rs` (4 105) el ejecutor multi-input; `work_order.rs` (165) el planificador; `artifacts.rs` (5 666) normaliza/valida artefactos; `publication.rs` (1 289) publica; `generation_policy.rs` (1 353), `execution_plan.rs` (296), `reshoot*.rs`, `geometry*.rs`, `splat_budget.rs`, `estimate.rs`.
- `tasks/`: `TaskService` (registro de tareas/runs, arranque, cancelación, logs, activity journal, notificaciones).
- `project/`: `manager.rs` (paths + escritura atómica), `metadata.rs` (`ProjectMetadata`, `PipelineStateFile`), `catalog.rs` (índice de proyectos y settings), `creation.rs`.
- `process/`: `ProcessManager` (spawn, streaming, cancelación, job objects, sampler de recursos).
- `commands/`: adaptadores IPC; `mcp/`: servidor MCP v1 (rmcp+axum, loopback).

### 2.2 Cadena de entrada [verificado]

1. IPC/MCP → `TaskService::start` (`tasks/mod.rs:1752-1766`) o `continue_identified` (`:2967-2982`).
2. `start_inner` (`:1780-2338`): valida estado de tarea, `expected_run`, input identities (`:1903-1975`), toma `generation.lock` (`:1989-2000`), crea `run_id`, construye `PipelineRunner` (`:2121-2183`), persiste y lanza `tokio::spawn` (`:2265-2334`).
3. Despacho: `project_id` → `runner.resume(project)` (`:2288-2289`); `source_project_id` → `generate_incremental_reshoot` (`:2290-2302`); si no → `runner.generate(input, quality, root)` (`:2304-2309`).
4. `generate_with_manager` (`runner.rs:2145-2225`): si hay `inputs` → `generate_inputs` (`inputs_runner.rs:867-1015`) → `execute_project`; si no, crea proyecto legacy (`ProjectManager::create`, `runner.rs:2203`).
5. `execute_project` (`runner.rs:3315-3337`) → `execute_work_order` (`:3339-3371`, reinstala `state.configuration`) → `execute_configured_work_order` (`:3373-3696`).
6. `execute_configured_work_order` hace, **antes** de cualquier motor: `restore_source_metrics`, `reconcile_publish_transaction` (`:3403`), recuperación de candidato legacy/collection (`:3416`, `:3446`), `legacy_bridge_recovery` (`:3475`), `prepare_continuation` (`:3497`, `:3567`), migración reshoot V2 (`:3499`), `recover_work_order_database` (`:3512`), normalización de artefactos (`:3517-3554`), fast-path de candidato Brush (`:3571-3594`) y luego despacha a `run_inputs` / `run_incremental_reshoot_project` / `run_project` (`:3665-3679`).

### 2.3 Secuencia exacta de acciones y funciones que las ejecutan (a)

Orden canónico en `work_order.rs:31-62` y bucle en `inputs_runner.rs:1132-2680`:

| # | `GenerationAction` | Quién ejecuta | Evidencia |
|---|---|---|---|
| 1 | `PrepareInputs` | `run_inputs`/`prepare_frames`/`prepare_images`; import COLMAP directo | `inputs_runner.rs:1171-1799`; `runner.rs:1681`, `1900` |
| 2 | `ExtractFeatures` | `collection_features` → `colmap::extract_features*` | `inputs_runner.rs:1800-1809`, `2824+` |
| 3 | `MatchImages` | `collection_matches` → `colmap::match_exhaustive/sequential` | `inputs_runner.rs:1810-1823`, `3101+` |
| 4 | `Reconstruct` | `collection_mapper` → `colmap::map_visual` | `inputs_runner.rs:1824-1900`, `3605+` |
| 5 | `ReconcileReconstruction` | validación/reconciliación de modelo autoritativo | `inputs_runner.rs:1996-2020`; `runner.rs:4970-5087` |
| 6 | `PrepareTraining` | dataset de entrenamiento + budget de splats | `inputs_runner.rs:2051-2447`; `runner.rs:5146-5214` |
| 7 | `Train` | `train_brush_with_oom_retry` → `engines::brush` | `inputs_runner.rs:2509-2533`; `runner.rs:5215+` |
| 8 | `Publish` | `publish_work_order` → `publication::publish_candidate` | `inputs_runner.rs:2633-2677`; `runner.rs:2999-3170` |

- La ruta legacy (`runner.rs:4458-5143`) implementa el mismo orden con `state.features_complete/matching_complete/reconstruction_complete/brush_complete` y delega training a `handoff_legacy_training` (`:5099`) si no está completo; si no puede, devuelve `UNRESTORABLE_RECIPE` (`:5111-5113`).
- `Readiness` es **invocation-local** y se reconstruye validando artefactos (`work_order.rs:22-29`); no hay flags durables de "hecho" para el scheduler.

### 2.4 Máquina de estados task/run y persistencia (b)

- `TaskStatus`: `Created/Starting/Running/Cancelling/Completed/Failed/Cancelled/Interrupted` (`tasks/mod.rs:42-51`); `can_continue` solo `Failed|Cancelled|Interrupted` (`:66-68`). `TaskRecord` (`:158-226`) incluye `task_id`, `run_id`, `project_id`, `stage`, `revision`, `sequence`, `runs`, `error`, `result`, `recent_events`. `TaskRun` (`:88-110`) aísla evidencia por ejecución (`logs`, `error`, `brush_executions`, `run_observations`).
- `PipelineStage` es la vista de progreso con transiciones forward estrictas y `Failed/Cancelled` desde cualquier estado activo (`state.rs:22-40`); el mapa de progreso global está en `progress.rs:3-18`. **No es la fuente de verdad**: `normalize_checkpoints` recalcula `state.stage` desde flags + artefactos (`runner.rs:7954-7988`, `checkpoint_stage` `:7255-7274`).
- Persistencia por proyecto: `project.json` (`ProjectMetadata`, `metadata.rs:246-298`) y `state.json` (`PipelineStateFile`, `:470-550`); rutas en `ProjectPaths` (`manager.rs:47-67`). Escritura atómica con temp+fsync+rename y substeps diagnosticables (`manager.rs:812-1023`, `1228`).
- Registro global: `tasks.json` en app data (`catalog.rs:332-345` → `SplatStudio`), escrito atómicamente (`tasks/mod.rs:701-706`) y cada 2 s mientras hay tarea activa (`:3063-3076`). Al recargar, tareas activas pasan a `Interrupted` y se reconcilia publicación (`:817-875`).
- Publicación: `publish-transaction.json` con fases `Prepared → OutputInstalled → Committed → ProjectViewsReconciled → Reconciled` (`publication.rs:26-39`). Un Commit verificado es la única prueba de proyecto completado (`:251-295`); `catalog::project_is_durably_completed` lo consulta (`catalog.rs:315-330`).
- No hay base de datos de aplicación: SQLite solo en `artifacts.rs`/`sqlite_recovery.rs` para el DB de COLMAP (`Cargo.toml:72`).

### 2.5 Resume / continue, allowances y qué se reutiliza (c)

- `resume` (`runner.rs:2628-2692`): invalida el `ArtifactRecorder` en memoria, relee índice, `project.json` y `state.json` vía `PreparationContext` con operaciones tipadas (`retry_preparation.rs:28-115`), y entra al **mismo** `execute_work_order`.
- `continue_identified` (`tasks/mod.rs:2965-2982`) exige `expected_run`; `retry_failed` es alias (`:1767-1778`). Un run viejo no puede reiniciar dos veces (`STALE_RUN_ID`, `:1797-1803`).
- Antes de reutilizar: `prepare_continuation` escribe la **barrera durable** `retry_cache_pending` y archiva caches (`runner.rs:2751-2772`, `retry_archive.rs`); `normalize_checkpoints` degrada flags si falta DB/modelo/candidato (`runner.rs:7954-7989`). `prepared_frames_from_checkpoint` reutiliza frames solo si `colmap_input_version`, conteos, formato y resolución coinciden (`:7991-8117`).
- Se **reutiliza**: frames extraídos, features/matches (DB válida), modelo disperso, candidato Brush validado, `validated_output` y publicación comprometida; se **recalcula**: `Readiness`, dataset de entrenamiento si cambió la identidad, plan de ejecución/fallback y presupuesto fino de splats.
- Allowances durables: `FallbackPolicy.reconstruction_fallbacks_used/training_fallbacks_used` (`execution_plan.rs:78-100`), `BrushTrainingCheckpoint.oom_retry_used/oom_retry_started` (`metadata.rs:366-398`), `generation_policy.auto_retry_enabled` (`generation_policy.rs:97-111`). `apply_execution_plan_fallback` solo actúa si `allow_algorithm_fallback` y reconstruye el `ExecutionPlan` (`inputs_runner.rs:3791-3833`); `prepare_collection_reconstruction_retry` deja la reconstrucción como pendiente para no saltarla tras un crash (`:3839-3852`).
- OOM: un solo retry, cap = 80 % del fallo confirmado, y solo si no se consumió (`generation_policy.rs:233-244`, `504-520`; uso en `runner.rs:5215-5549`).

### 2.6 Recursos, concurrencia, cancelación e interrupciones (d)

- Una tarea pesada: lock de fichero OS `generation.lock` (`tasks/mod.rs:498-500`, `1989-2000`), chequeo de otra tarea activa (`:1816`), `gate` mutex para el registro (`:1788`). CLI comparte el lock vía `with_run_lock` (`:520-524`). No hay paralelismo de etapas ni de segmentos.
- Muestreo de recursos cada 2 s: CPU/RAM del proceso con `sysinfo` y GPUs con `nvidia-smi` (`process/resources.rs:100-144`), adjunto a `RuntimeSnapshot.resources` (`runtime.rs:22-34`). Es **observabilidad, no control**: no se usa para throttling ni para decidir.
- Presupuestos existentes son estáticos por VRAM: perfiles High por memoria (`presets/quality.rs:285-295`), cap de splats por memoria en panoramas (`presets/panorama_training.rs:111-125`), `ResolvedHardwarePlan` (`engines/gpu_selection.rs:119`), `splat_budget.rs`. **No hay presupuesto de RAM ni de disco**; el único rastro de disco es la clasificación `disk_space_low` del informe de errores (`diagnostics/mod.rs:799`), no un preflight.
- Cancelación: `PipelineRunner::cancel` propaga el token (`runner.rs:1558-1560`); `TaskService::cancel` marca `Cancelling`, persiste y llama `runner.cancel` (`tasks/mod.rs:2841-2880`). `ProcessManager::run` aborta al inicio si el token ya está cancelado (`process/mod.rs:431-433`) y el hijo se mata con guardas (`:26-56`, `155-189`). Las operaciones `spawn_blocking` comprueban cancelación en bucles, pero no son interrumpibles a mitad de syscall.
- Interrupción: al arrancar, `load_locked` reconcilia publicación comprometida o marca `Interrupted` y actualiza `project.json` (`tasks/mod.rs:827-875`); `ExecutionCleanup` cancela el runner al salir del task (`:3222-3232`).

### 2.7 Logs y errores tipados (e)

- Logs por motor: `<project>/logs/{ffprobe,ffmpeg,colmap,brush,brush-retry,...}.log` (`runner.rs:4481`, `5335-5339`; `colmap_log` `:4706`); registro por run en `TaskRun.logs` (`tasks/logs.rs:14-27`), lectura acotada a 128 KiB y cursor opaco (`:14`, `MAX_BYTES`), con validación anti-symlink y pertenencia (`:40-110`).
- Journal de actividad: `activity-<run>.log` con header/footer JSON y eventos `PipelineEvent` sin `runtime`/`acceleration` (`tasks/activity.rs:19-35`, `74-90`); cola con límite de 512 KiB (`:37-38`).
- `PipelineEvent` (`pipeline/event.rs:48-76`) lleva `revision`, `sequence`, `operation{id,attempt}`, `stage`, `substage`, `engine`, progreso global y de etapa, `elapsed_ms` y `runtime`; `EventSink` serializa la secuencia y los intentos (`runner.rs:288-630`).
- Errores: `SplatError` con `Cancelled`, `EngineMissing/EngineStart`, `InvalidVideo/InvalidPath`, `Process`, `EngineProcess(Box<EngineProcessFailure>)`, `BrushOutOfMemory`, `BrushDeviceLost`, `Io`, `Json` (`error.rs:33-68`). `EngineProcessFailure` guarda `termination` nativa, `classification.kind` (`brush_out_of_memory|brush_resource_limit|colmap_crash|mapper_source|mapper_storage|brush_dataset|brush_device_lost|brush_gpu`), `heuristic`, evidencia acotada e intentos previos (`failure.rs:11-31`, `207-218`). `TaskError` replica código/mensaje/stage/engine/exit/classification/termination/failure_id/log_sources (`tasks/mod.rs:71-86`).
- La persistencia de fallo terminal es best-effort y **no sustituye** el error original (`terminal_persistence.rs:1-3`, `142-173`).

### 2.8 Evaluación de métricas y publicación final.ply (g)

- Reconstrucción: `ReconstructionReport{input_images, registered_images, registered_ratio, points_3d, quality}` (`reconstruction/validator.rs:23-31`); `Good/Warning` según `good_registration_ratio` configurable (`:10-14`, `63-67`). Un `Warning` **solo emite aviso y continúa** (`runner.rs:5073-5087`).
- Salida: `ProjectOutput{final_ply, file_size, splat_count, input_images, registered_images, registered_ratio, points_3d}` (`metadata.rs:189-199`), calculada con `inspect_gaussian_ply` y validada contra el candidato antes de publicar (`runner.rs:3015-3020`, `5118-5128`).
- Calidad de entrenamiento: PSNR/SSIM se parsean de las líneas de Brush a `TrainingRuntime` (`runtime.rs:10-20`, `182-186`) y viajan en `PipelineEvent.runtime`; **no** se guardan en `project.json`/`state.json` ni se usan como gate.
- `PlannerEffectivenessSnapshot` (frame plan, bridge, brush, duraciones, resultado final) se acumula en memoria y **solo** va a telemetría opt-in (`pipeline/effectiveness.rs:272-307`; `tasks/mod.rs:2093-2104`). No hay registro local de evaluación.
- Publicación: valida PLY y hash del candidato, verifica geometría si aplica, escribe transacción `Prepared` e instala+commit con verificación del output (`publication.rs:180-232`); `reconcile_publication` repara crashes en cualquier fase (`:297+`); `runner.rs:3172-3313` reconcilia y reescribe vistas (`state.json`, `project.json`), y `tasks/mod.rs:708-830` reconcilia la tarea.
- `final.ply` vive en la raíz del proyecto (`runner.rs:3112`, `5119`); el candidato es `work/brush/**/final.ply.tmp` (`runner.rs:8139-8147`).

## 3. Funcionalidad existente relevante

| Capacidad | Dónde vive | Estado | Evidencia |
|---|---|---|---|
| Scheduler determinista por acciones | `pipeline/work_order.rs` | Completo, reutilizable | `work_order.rs:11-62` |
| Checkpoint durable por proyecto | `project/metadata.rs`, `project/manager.rs` | Completo | `metadata.rs:470-550`; `manager.rs:812-1023` |
| Registro de tareas/runs + recuperación al arranque | `tasks/mod.rs` | Completo | `:158-226`, `:701-706`, `:817-880` |
| Lock de ejecución única | `tasks/mod.rs` | Completo (limita segmentos) | `:1989-2000` |
| Continue/resume con allowances preservadas | `tasks/mod.rs`, `pipeline/runner.rs` | Completo | `:2965-2982`; `runner.rs:2628-2692` |
| Fallbacks automáticos acotados (SfM/training) | `pipeline/execution_plan.rs`, `inputs_runner.rs` | Completo para reshoot | `execution_plan.rs:78-100`; `inputs_runner.rs:3791-3833` |
| Retry OOM de Brush (una vez, 80 %) | `pipeline/generation_policy.rs`, `runner.rs` | Completo | `generation_policy.rs:233-244`, `504-520` |
| Normalización de artefactos y caches | `pipeline/artifacts.rs` | Muy completo, complejo | `runner.rs:7954-7989`; `artifacts.rs:1098-1144` |
| Recuperación de DB COLMAP interrumpida | `pipeline/sqlite_recovery.rs` | Completo | `:50-80` |
| Publicación transaccional de final.ply | `pipeline/publication.rs` | Completo y robusto | `publication.rs:26-39`, `180-232`, `297+` |
| Logs acotados + journal de actividad | `tasks/logs.rs`, `tasks/activity.rs` | Completo | `logs.rs:14-27`; `activity.rs:19-35` |
| Errores tipados + clasificación | `error.rs`, `failure.rs` | Completo v1 | `error.rs:33-68`; `failure.rs:11-31` |
| Muestreo CPU/RAM/GPU | `process/resources.rs` | Solo observabilidad | `:100-144` |
| Presupuesto por VRAM / splats | `presets/quality.rs`, `panorama_training.rs`, `splat_budget.rs` | Parcial (sin RAM/disco) | `quality.rs:285-295`; `panorama_training.rs:111-125` |
| Métricas de reconstrucción | `reconstruction/validator.rs` | Parcial (sin gate) | `:23-75` |
| PSNR/SSIM | `pipeline/runtime.rs` | Solo runtime, no persistido | `:182-186` |
| MCP v1 (create/start/resume/cancel/list/logs/status/export) | `mcp/mod.rs` | Completo para Modo A | `:673-702`, `:704-876`, `:878-928` |
| Control de acceso a inputs por invocación | `pipeline/access.rs` | Completo | `:10-95` |
| Reconstrucción urbana por segmentos | — | **No existe** | Sin `Segment`/`tile` en `src-tauri/src` |
| Política Modo C / catálogo de acciones / decision log | — | **No existe** | 0 coincidencias `jsonl|agent-decisions` |
| Proveedor IA (OpenCode Go) / Modo B | — | **No existe** | 0 coincidencias `openai|opencode|llm` |
| Evaluación de calidad persistida y gate | — | **No existe** (solo Warning) | `runner.rs:5073-5087` |

## 4. Reutilizar / extender / implementar desde cero

### 4.1 Reutilizar tal cual

- `work_order.rs` completo: `GenerationAction` + `Readiness` + `next_action` como **punto único de decisión**.
- Modelo de persistencia: `state.json`/`project.json`/`tasks.json`/`publish-transaction.json` con escritura atómica; no introducir otra DB para estado.
- `TaskService`: arranque, identidad `task_id+run_id`, continue, cancel, logs, `tasks.json`.
- `publication.rs` y `sqlite_recovery.rs` (correctitud crash-safe ya probada por tests inline).
- `error.rs`/`failure.rs` y el esquema `PipelineEvent` (revision/sequence/operation) como canal de observación.
- MCP v1 (transporte y esquemas) para Modo A; `InvocationAccess` como frontera de seguridad.

### 4.2 Extender

- `GenerationAction` (añadir `EvaluateQuality`, `PlanSegment`, `SplitSegment`, `MergeSegments`, `AskOperator`…): mantiene el determinismo y el catálogo cerrado.
- `ExecutionPlan`/`FallbackPolicy`: añadir `QualityGate`, `BudgetPolicy` y contadores por acción.
- `RunObservations` (`run_observation.rs:233-249`): añadir presión de RAM/disco, métricas de calidad y resultado por segmento.
- `publication.rs`: publicar artefactos por segmento y un `final.ply` agregado (hoy 1 proyecto = 1 salida).
- `mcp/mod.rs`: nuevas tools de plan/aprobación/evaluación; Modo B puede llamar a `TaskService` directamente sin MCP.
- `tasks/mod.rs`: `with_run_lock` por segmento o cola con presupuesto, si se quiere paralelismo controlado.

### 4.3 Implementar desde cero

- Motor de **política Modo C**: módulo nuevo (p. ej. `pipeline/policy.rs`) que envuelva `next_action` y produzca una decisión tipada con justificación y presupuesto.
- **Catálogo de acciones** con JSON Schema + validador (hoy las acciones son un enum Rust sin esquema externo).
- **`agent-decisions.jsonl`**: append-only, fsync, una línea por decisión con `task_id/run_id/state.revision/event.sequence`, acción, parámetros, evidencia y resultado. No existe nada parecido (0 coincidencias).
- **Checkpoints IA**: campo `agent: Option<AgentCheckpoint>` en `PipelineStateFile`; es seguro porque el struct **no** usa `deny_unknown_fields` (`metadata.rs:468-470`), a diferencia de `GenerationPolicy` (`generation_policy.rs:96`).
- **Presupuestos por hardware**: `Budget` con RAM/disco/VRAM/tiempo; muestrear RAM (sysinfo ya es dependencia, `Cargo.toml:76`) y espacio libre; preflight en `commands::plan_input` (`commands/mod.rs:894`) y `start_inner` (`tasks/mod.rs:1780`).
- **Proveedor OpenCode Go** (Modo A/B) con tool-calling y validación de esquema; nada existe.
- **Planificador/merger de segmentos** urbanos: `GenerationInputs::Materials` ordenado, `camera_groups.rs` y `bridge_backfill` son los primitivos más cercanos, pero no hay concepto de segmento.
- **Evaluación local persistida** (PSNR/SSIM, ratio de registro, integridad de PLY, presupuesto de splats) con umbrales y decisión de re-shoot/segmentar.

### 4.4 (f) Dónde insertar exactamente cada pieza

| Pieza | Punto de inserción | Evidencia |
|---|---|---|
| Política determinista Modo C | envolver `next_action` y sustituir la llamada de `inputs_runner.rs:1169` (y equivalentes en `run_project`) | `work_order.rs:31-62`; `inputs_runner.rs:1169` |
| Catálogo de acciones | extender `GenerationAction`; publicarlo en `generation_capabilities()` | `work_order.rs:11-20`; `mcp/mod.rs:673-702` |
| Decision log `agent-decisions.jsonl` | `<project>/logs/` junto a `activity-<run>.log`; writer con patrón `activity.rs:74-90` pero síncrono/auditable | `tasks/activity.rs:19-90`; `tasks/logs.rs:40-110` |
| Checkpoints IA | campo nuevo en `PipelineStateFile`, escrito junto a `state.json` | `metadata.rs:470-550`; `manager.rs:812-1023` |
| Observación para el agente | `PipelineEvent` + `RunObservations` + `TaskRecord.recent_events` | `event.rs:48-76`; `run_observation.rs:233-249`; `tasks/mod.rs:2524-2526` |
| Presupuestos por hardware | `ResolvedHardwarePlan` + `ProcessResources` + preflight de `plan_input`/`start_inner` | `gpu_selection.rs:119`; `process/resources.rs:17-36`; `commands/mod.rs:894` |
| Modo A (MCP) | `McpTools::dispatch_inner` + `definitions()` | `mcp/mod.rs:704-876`, `:878-928` |
| Modo B (asistente) | comando Tauri que reutiliza `TaskService`/`PipelineRunner` (sin MCP) | `tasks/mod.rs:1752-1778`; `lib.rs:130-222` |
| Segmentación urbana | nuevo `SegmentPlan` + acciones + publicación por segmento | `execution_plan.rs:84-100`; `publication.rs:56-76` |

## 5. Huecos y riesgos concretos

**Técnicos**

1. Doble ejecutor (legacy `run_project` vs moderno `run_inputs`): cualquier política nueva debe implementarse dos veces o retirar la ruta legacy; `legacy_work_order.rs` (1 502 líneas) y `handoff_legacy_training` (`runner.rs:5099`) son deuda activa.
2. God objects: `runner.rs` 12 730 líneas y `artifacts.rs` 5 666 dificultan revisión y tests; `impl PipelineRunner` ocupa `runner.rs:725-6707`.
3. Versionado acumulativo (`GenerationPolicy.version` 1..8, `camera_grouping_policy_version`, `ordinary_image_preparation_version`, `ba_policy_version`): una política nueva no debe reinterpretar work orders viejas; el coste de compatibilidad crece con cada campo.
4. Sin preflight de disco ni de RAM: un proyecto puede llenar disco en frames/DB/dataset; solo se clasifica `disk_space_low` a posteriori (`diagnostics/mod.rs:799`).
5. Sin paralelismo: el lock global impide reconstruir segmentos urbanos en paralelo; además `gate` y `active` son por proceso, no por recurso.
6. Cancelación cooperativa: `spawn_blocking` (FFmpeg/COLMAP/hash/validación PLY) solo comprueba el token entre iteraciones; una cancelación puede tardar.
7. Publicación de un único `final.ply` por proyecto: no hay modelo de artefactos multi-segmento ni merge.
8. Evaluación ausente: no hay gate de calidad ni decisión automática de re-shoot; `Warning` continúa (`runner.rs:5073-5087`). PSNR/SSIM no se persisten.
9. `recovery_8016f801.rs` (1 067 líneas) es una recuperación one-off con rutas `D:\`/`E:\` y hashes hardcodeados; debe quedar fuera de la base OpenReality3D.
10. Estado JSON de escritor único: corrupción o pérdida de disco deja la tarea `Interrupted`/artifact-unavailable sin reparación automática (`tasks/mod.rs:835-846`).

**Licencias / dependencias**

11. Upstream Apache-2.0 (`LICENSE`, `NOTICE`), con marca restringida (`TRADEMARK_POLICY.md`): el fork debe conservar LICENSE/NOTICE/avisos y no usar la marca OOOSplat.
12. Motores y pesos (OOOBrush, COLMAP, MoGe-2/ONNX, fork `wgpu` de `inference-worker`) tienen licencias propias fuera de esta rebanada; **no verificadas aquí**. Ver ADR-006 en `docs/openreality3d/DECISIONS.md`.
13. Añadir un proveedor IA (OpenCode Go) introduce términos de servicio/telemetría ajenos al repo; el diseño Modo C sin red es la mitigación correcta.

**Plataforma**

14. Windows-first: job objects y `CREATE_NO_WINDOW` (`process/mod.rs:155-189`, `156`), atributos de fichero Windows en `retry_archive.rs:25-46`, workaround de rutas no-ASCII para COLMAP (`runner.rs:4770-4775`). macOS/Linux Alpha; Metal/OOOBrush macOS no verificados.
15. MCP sin autenticación, solo loopback y apagado por defecto (`mcp/mod.rs:237-280`); el contenido de logs se trata como dato no confiable en las instrucciones (`:934`). Un agente que lea logs debe mantener esa frontera.

## 6. Verificaciones realizadas (solo lectura)

| # | Comando | Resultado |
|---|---|---|
| 1 | `git rev-parse --abbrev-ref HEAD` | `feat/openreality3d` |
| 2 | `git log -1 --format='%H %ci %s'` | `a4aa6c73839439f8239caee8fc1cbf86a178a878 2026-11-30 13:04:39 +0800 fix(ci): accept bundled license for macOS DMG inspection` |
| 3 | `git describe --tags --always` | `0.9.0` |
| 4 | `git status --porcelain` | vacío (árbol limpio) |
| 5 | `Get-ChildItem -Recurse -File src-tauri/src -Filter *.rs` | 149 archivos Rust |
| 6 | suma `(Get-Content).Count` por archivo | 137 563 líneas Rust |
| 7 | `Select-String '^(pub )?(async )?fn|struct|enum|impl'` en `runner.rs` | 12 730 líneas; `impl PipelineRunner` en 725-6707 |
| 8 | idem en `inputs_runner.rs` | 4 105 líneas; `run_inputs_with_reconstruction` 1063-2681 |
| 9 | idem en `tasks/mod.rs` | 3 265 líneas; `start_inner` 1780-2338 |
| 10 | `Select-String 'jsonl|agent-decisions|decision_log|DecisionLog'` en `src-tauri/src` | **0 coincidencias** |
| 11 | `Select-String 'openai|opencode|llm|agent|anthropic'` (case-insensitive) | solo falsos positivos ("completion", "agent" en comentarios); **sin código de IA** |
| 12 | `Select-String 'disk_space|available_space|GetDiskFreeSpace|statvfs'` | solo `diagnostics/mod.rs:799` (`disk_space_low` en informe); sin preflight |
| 13 | `Select-String 'psnr|ssim'` | solo `runtime.rs:182-186` y tests; no persistencia |
| 14 | `Select-String 'rusqlite|CREATE TABLE'` | `rusqlite` solo en `imports.rs`, `artifacts.rs`, `sqlite_recovery.rs` (DB COLMAP) |
| 15 | `Select-String '#\[test\]|#\[tokio::test\]'` en módulos escaneados | 957 atributos de test inline |
| 16 | `git ls-files src-tauri/tests` | 0 archivos (no hay tests de integración; todo inline) |
| 17 | `Get-Content LICENSE -TotalCount 12` | Apache License 2.0 |
| 18 | `Get-ChildItem docs/openreality3d -Recurse` | `baseline.json`, `DECISIONS.md`, `PROGRESS.md`, `audit/` (vacío al inicio) |
| 19 | `Select-String 'recent_events'` | cap 500 en `tasks/mod.rs:2524-2526` |
| 20 | `Select-String 'with_inputs'` | único wiring en `tasks/mod.rs:2163-2170` |
| 21 | `Select-String 'rmcp|axum|VERSION'` en Cargo y policy | `rmcp =3.5.1`, `axum =0.8.9` (`Cargo.toml:56-57`); `GenerationPolicy::VERSION = 8` (`generation_policy.rs:13`) |

**No ejecutado (fuera de alcance de esta rebanada):** `cargo check/test`, `npm ci/build/test`, arranque de la app, generación real, MCP contra OpenCode. Todo lo que dependa de ejecución queda como `[no verificado]`.

## 7. Preguntas abiertas / no verificado

1. **Ruta efectiva del frontend**: GUI usa `start_gui_inputs` (moderna) y `start_pipeline` (legacy) sigue expuesto; no verifiqué qué botón/estado llama a cada una ni si queda algún flujo de usuario en legacy.
2. **Alcance real de `resume` sobre proyectos legacy**: `resume` siempre entra al executor compartido, pero `run_project` legacy exige `handoff_legacy_training` para training; no verifiqué cuántos proyectos viejos quedan en ese camino.
3. **Comportamiento macOS/Linux**: el código tiene ramas `cfg` y CI, pero no ejecuté nada; Metal, OOOBrush macOS y rutas Unicode/APFS quedan sin verificar.
4. **Licencias de motores y pesos**: OOOBrush, COLMAP, MoGe-2/ONNX y el fork de `wgpu` no se auditaron aquí; ver ADR-006.
5. **Límites reales de RAM/disco**: no hay código que los imponga; falta medir en el Mac mini M4 (Fase 2) para fijar presupuestos.
6. **Concurrencia multi-proceso**: `generation.lock` es un lock OS; no verifiqué comportamiento en red/UNC ni con dos instancias de escritorio.
7. **Estabilidad del esquema `tasks.json`**: sin `deny_unknown_fields` en `TaskRecord`; no verifiqué downgrades de versión ni migraciones.
8. **Recuperación tras pérdida de disco** (caso `recovery_8016f801`): existe un script one-off, no un procedimiento general; no se probó.
9. **Contrato MCP con OpenCode Go**: `docs/mcp-v1.md` documenta el contrato actual, pero no se probó un cliente real; el modo B (asistente integrado) no existe todavía.
10. **Uso de `state.stage` como fuente de verdad por la UI**: el backend lo recalcula; no verifiqué si la UI asume monotonía o confía en el valor persistido.
