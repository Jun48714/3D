# Auditoría MCP + IA — OOOSplat v0.9.0 (rebanada MCP + IA)

> Fecha: 2026-11-30 · Rama local `feat/openreality3d` · Base: commit `a4aa6c73839439f8239caee8fc1cbf86a178a878` = tag v0.9.0 (`7905df0 release: prepare OOOSplat 0.9.0 and update MCP contracts`), `git status` limpio. Todo lo citado se leyó del árbol de trabajo; no se ejecutaron builds, tests ni instalaciones.
> Alcance: `src-tauri/src/mcp/*`, `docs/mcp-v1.md`, `docs/MCP_UPGRADE_VALIDATION.md`, `docs/MANUAL_BRIDGE_V3.md`, `src-tauri/src/commands/*`, `src-tauri/tauri.conf.json`, `src-tauri/capabilities/*`, búsqueda global de integración LLM.

## 1. Resumen ejecutivo

1. El MCP existente es un servidor **Streamable HTTP** embebido en la app Tauri: `rmcp =3.5.1` + `axum =0.8.9` (`src-tauri/Cargo.toml:56-57`), un solo endpoint `/mcp` en `127.0.0.1` únicamente (`src-tauri/src/mcp/mod.rs:134-146,265-279`), apagado por defecto (`mod.rs:48-56`).
2. Expone **14 herramientas** con input schema, output schema `anyOf[éxito,error]` y anotaciones (readOnly/destructive/idempotent/openWorld=false) (`mod.rs:878-928`, `schema.rs:63-162`). Verificado: 14 definiciones y 14 en la prueba con cliente rmcp real (`mcp/tests.rs:604`).
3. No hay token ni autenticación: el modelo de confianza es loopback + comprobación estricta de `Host` y `Origin` en cada request, ignorando `Authorization` a propósito (`mod.rs:237-264`, prueba `mcp/tests.rs:972-1009`). Cualquier proceso local puede operar la app.
4. Toda la ejecución real se delega al mismo backend que la GUI (`TaskService`, alias `PipelineController`, `commands/mod.rs:57`); el MCP es solo un adaptador de admisión: “MCP admission only” (`mcp/generation.rs:1`). No hay un runner, cola ni scheduler específicos de MCP.
5. La admisión es estricta: raíces autorizadas canónicas, identidades SHA-256 de material/preflight, rechazo de symlinks que escapan del directorio, `deny_unknown_fields` en todos los requests e idempotencia por `client_request_id` (`mod.rs:428-433`, `tasks/mod.rs:3100-3118`, `inputs.rs:353-420`, `generation.rs:396-481`).
6. `quality` solo admite `fast|balanced|high` (`presets/quality.rs:6-13`); `generation_policy` solo 5 campos versionados (VERSION=8) (`pipeline/generation_policy.rs:13,95-124,245-259`). El agente **no** controla receta Brush, SfM, presupuesto de splats, rutas de motores, destino de salida ni edición/export.
7. El agente tampoco controla el consentimiento del usuario: la exigencia de “preguntar antes de desactivar geometry assistance” es solo texto de protocolo; el código acepta `geometryAssistanceEnabled:false` sin prueba de consentimiento (`generation.rs:413-424`, `geometry.rs:130-149`).
8. Existe un flujo de export MCP completo (ply/compressed_ply/spz/sog) pero su ejecutor es el **webview** (`src/lib/mcpExportExecutor.ts:55,96`); la disponibilidad está atada a la página cargada (`exports.rs:553-566`, `lib.rs:95-104`).
9. **No existe ninguna integración de LLM/proveedor/chat/OpenCode**: 0 coincidencias de `opencode`, `openai`, `anthropic`, `chat`, `api_key`, y los 2 aciertos de `llm` son subcadenas de `fullmatch` en `scripts/inference-bundle.py`. Tampoco hay dependencias de IA en `package.json`/`Cargo.toml`.
10. Por tanto Modo A/B exige construir desde cero: capa de proveedor, bucle de agente, consentimiento, registro de decisiones y capa de operaciones interna compartida. La buena noticia: `McpTools::dispatch(name, args) -> Result<Value>` (`mod.rs:704-876`) ya es un despachador de operaciones **independiente de rmcp** y reutilizable por Modo B.
11. Hay 42 tests MCP (17+9+9+4+3) en `mcp/*`, incluido un smoke HTTP con cliente rmcp oficial, desconexión/reconexión y rechazos Host/Origin/path/cursor (`mcp/tests.rs:533-896`); no cubren `runtime` en la respuesta de estado ni el consentimiento.
12. Riesgos principales: endpoint sin auth compartido por agentes y usuario, exposición de `runtime.process_id`/`runtime.config` en `get_task_status` (no verificado en ejecución), y una contradicción documental sobre si el instalador incluye MoGe-2.
13. La capa MCP es una base sólida para OpenReality3D (ADR-002): reutilizar el adaptador y extraer/ampliar la capa de operaciones es mucho menos trabajo y riesgo que crear otro servidor.

## 2. Arquitectura y flujo real

### 2.1 Capas y ciclo de vida

- Registro: `src-tauri/src/lib.rs:10` (`pub mod mcp`), `:91` (`ExportController`), `:129` (`McpController`), `:105-129` (en `setup`, si `settings.mcp.enabled` llama `mcp.configure`), `:168-172` (comandos Tauri `get_mcp_settings`, `set_mcp_settings`).
- Configuración: `McpSettings { enabled, port=39877, input_roots }` (`mod.rs:41-56`), persistida en `project::catalog` (`mod.rs:212-231`). `configure()` cancela el listener anterior, canonicaliza cada raíz y exige que sea directorio (`mod.rs:96-109`), añade la raíz por defecto `<projects_root>/Inputs` (`mod.rs:178-211`) y bindea solo `Ipv4Addr::LOCALHOST` (`mod.rs:134-146`).
- Transporte: `StreamableHttpService` con `LocalSessionManager`, `legacy_session_mode=false`, `json_response=true`, cuerpo máximo 4 MiB y `CancellationToken` de apagado (`mod.rs:265-279`). Middleware `guard_local_request` (`mod.rs:255-264`).
- Handshake: `ServerHandler` declara **solo** `enable_tools()` (`mod.rs:930-937`) → no hay `resources`, `prompts`, `sampling`, `roots`, `logging` ni `completions`. `instructions` del servidor en `mod.rs:935`.
- Despacho: `call_tool` envuelve `dispatch` y devuelve `CallToolResult::structured`; en error, `is_error=true` y cuerpo `{error:{code,message,...}}` saneado (`mod.rs:948-961`, `mod.rs:435-488`).

### 2.2 (a) Catálogo REAL de herramientas (verificado contra `definitions()`, `mod.rs:878-929`)

| # | Herramienta | Argumentos (requeridos en **negrita**) | Salida | RO |
|---|---|---|---|---|
| 1 | `get_app_status` | — | `app_version`, `engines[]`, `capabilities[]`, `authorized_input_roots[]`, `generation_policy_version`, `geometry_assistance`, `model_export`, `running_task`, `can_start_task`, `recommended_poll_seconds` (`mod.rs:720-738`, `schema.rs:132-149`) | sí |
| 2 | `inspect_generation_input` | **`input_path`** o **`inputs`**, **`quality`**; `generation_policy`, `source_project_id` | `preflight_id`, `input_source_identity`, `input`, `source`, `generation_policy`, `plan{estimated_frames}`, `plan_is_estimate:true`, `max_splats:null`, `questions[]`, `gps{pending/checked/unavailable}`, `gpu`, `geometry_assistance` (`generation.rs:344-394`; `materials.rs:524-550`) | sí |
| 3 | `inspect_reshoot_input` | **`source_project_id`**, **`input_path`**, **`quality`**; `generation_policy` | `source`, `input` (video/imagen, proyección, identidades, alpha, estimación), `geometry_assistance` (`materials.rs:244-303`, `schema.rs:122-124`) | sí |
| 4 | `create_generation_task` | **`input_path`** o **`inputs`**, **`quality`**, **`client_request_id`**; `source_project_id`, `reshoot_options`, `generation_policy`, `preflight_id`, `input_source_identity`, `answers`, `gpu_selection` | objeto `task` (id, run, proyecto, status, stage, revision, error, resultado, runs) (`mod.rs:364-384`, `generation.rs:396-590`, `materials.rs:585-741`) | no |
| 5 | `start_task` | **`task_id`**; `retry_failed_run_id`, `gpu_selection` | `{accepted,task_id,run_id,status,revision}` (`mod.rs:791-823`, `schema.rs:126-128`) | no |
| 6 | `resume_task` | **`task_id`**, **`expected_run_id`**; `gpu_selection` | mismo recibo que `start_task` (`mod.rs:765-786`) | no |
| 7 | `start_model_export` | **`project_id`**, **`format`**, **`client_request_id`** | job de export (`exports.rs:533-539,567-629`) | no |
| 8 | `get_model_export_status` | **`export_id`** | fase/progreso/confirmación/resultado (`schema.rs:116-121`) | sí |
| 9 | `confirm_model_export` | **`export_id`**, **`confirmation_id`**, **`accepted`** | job actualizado o cancelado (`exports.rs:591-626`) | no |
| 10 | `cancel_model_export` | **`export_id`** | job cancelado/interrumpido (`exports.rs:586-590`) | no |
| 11 | `list_tasks` | `cursor` (UUID), `limit` 1–100 (def. 50) | `{tasks[],next_cursor,has_more}` (`mod.rs:832-860`) | sí |
| 12 | `get_task_status` | **`task_id`** | objeto `task` + `geometry_culling` (`mod.rs:824-831`, `geometry.rs:177-250`) | sí |
| 13 | `read_task_logs` | **`task_id`**; `run_id`, `sources[]` (≤32), `cursor` (≤32768), `tail_lines` 1–500, `max_bytes` 1–131072 | página de log con `entries[]`, `next_cursor`, flags, `available_sources`, `content_is_untrusted:true` (`mod.rs:861-869`, `tasks/logs.rs:222-251`) | sí |
| 14 | `cancel_task` | **`task_id`**, **`run_id`** | objeto `task` (`mod.rs:870-873`) | no |

**Diferencias con `docs/mcp-v1.md`** (tabla en `:45-58`): nombres, argumentos y salidas coinciden en lo esencial (14/14; `generation_policy` en `inspect_reshoot_input` sí está en código, `mod.rs:910-912`; `gpu_selection` en `start_task`/`resume_task` también, `mod.rs:906-909`). Discrepancias concretas:
- `docs/mcp-v1.md:60` dice que `input_path` es “MP4/MOV o un directorio de imágenes”, pero el código acepta también **una imagen suelta** (`inputs.rs:337-345`, `input_admission.rs:163-171`) y la trata como `Images{paths:[...]}` (`generation.rs:105-119`).
- Los docs no documentan las **anotaciones** MCP ni que `create_generation_task` se anuncie `idempotent=true` apoyándose en `client_request_id` (`mod.rs:926`).
- `docs/mcp-v1.md:114` afirma que los instaladores 0.9.0 incluyen MoGe-2, mientras `docs/MCP_UPGRADE_VALIDATION.md:6` afirma “正式安装包不分发 MoGe-2” (no lo distribuye). El código y `tauri.conf.json:46-47` empaquetan `../engines/inference/`, y `THIRD_PARTY_NOTICES.txt:102-108` lo declara: el documento de validación está desactualizado.
- `docs/mcp-v1.md:274` (histórico) habla de “siete herramientas”; corresponde a la entrega v1, no a 0.9.0.

### 2.3 Flujo MCP de generación (camino real)

1. `inspect_generation_input`: `authorize_input` → `ensure_new_paths_supported` → identidad de fuente (`generation.rs:205-219`) → `materials::preflight` que autoriza *cada* miembro, canonicaliza y calcula identidad SHA-256 de `(inputs, quality, policy, source_identity, material identities)` (`materials.rs:66-192`) → `plan_input` compartido con GUI (`commands/mod.rs:894-902`) → proyección/GPS/GPU/geometry (`generation.rs:344-394`). Cache de 64 preflights (`materials.rs:38-41,187-191`).
2. `create_generation_task`: valida `client_request_id` 1–256 B, resuelve policy, busca idempotencia por `mcp_intent` guardado (`generation.rs:407-481`), repite inspección + `verify_id` + identidad, exige respuestas (`CONFIRMATION_REQUIRED` con `questions`), valida con `inputs::validate_for_task`, resuelve GPU concreta y crea la tarea en `TaskService` con `source=mcp` (`generation.rs:482-589`).
3. `start_task`: obtiene la tarea, resuelve `gpu_selection` (inventario Brush; error `CONFIRMATION_REQUIRED` si hay ambigüedad, `mod.rs:306-363`), fija la GPU y llama `TaskService::start` con `InvocationAccess::restricted(input_roots)` (`mod.rs:791-823`). La ejecución sobrevive a desconexión/desactivación del MCP (probado en `mcp/tests.rs:761-767,871-895`).
4. Polling con `get_task_status`/`list_tasks`/`read_task_logs`; cancelación con `cancel_task` (run_id obligatorio; un run_id obsoleto devuelve `STALE_RUN_ID`).

### 2.4 Flujo de export MCP
`start_model_export` crea un job persistido en `mcp-exports.json` (`exports.rs:192-232,553-566`), emite `mcp-model-export-work` al webview, recibe `update_mcp_model_export`, persiste fases (`starting→preparing→awaiting_confirmation→encoding→validating→publishing`) y publica en `exports/mcp-UUID.*` con hard-link sin reemplazo (`docs/mcp-v1.md:180-199`). El ejecutor se registra por página (`on_page_load` → `page_loading`, `lib.rs:95-104`) y `executor_ready` compara `executor_epoch == page_epoch` (`exports.rs:564`).

### 2.5 (b) Seguridad verificada

- **Loopback**: solo `TcpListener::bind((Ipv4Addr::LOCALHOST, port))` (`mod.rs:135`); no IPv6, no `0.0.0.0`; puerto 0 rechazado (`mod.rs:101-103`); fallo de bind se reporta sin cambiar de puerto (`mod.rs:139-146`).
- **Host/Origin**: `Host` debe ser exactamente `127.0.0.1:{port}` o `localhost:{port}`; `Origin` ausente permitido; si está, debe ser `http://` con ese host/puerto; el literal `null` y otros orígenes → 403 (`mod.rs:237-254`). Tests unitarios y HTTP real (`mcp/tests.rs:578-597,972-1009`).
- **Token/auth**: no existe. `Authorization` se ignora deliberadamente, incluso Bearer antiguos (`mod.rs:239`; prueba `mcp/tests.rs:856-870`). No hay identidad por cliente: todos los clientes MCP comparten tareas y pueden cancelar/leer las de la GUI u otro agente (`docs/mcp-v1.md:24`).
- **Raíces de entrada**: `authorize_input` canonicaliza la ruta y exige `starts_with` de una raíz canónica que además debe ser igual a su propia canonicalización (rechaza raíces que son symlink) (`tasks/mod.rs:3100-3118`). Miembros de `ImageFolder`/`Images` se autorizan individualmente (`materials.rs:96-118`, `inputs.rs:623-679`); symlink dentro de una carpeta apuntando fuera → `PATH_NOT_AUTHORIZED` (`generation.rs:210-217`, `access.rs:70-76`). Raíz por defecto: rechaza symlinks y directorios reparse de Windows (tag 0x400) (`mod.rs:192-205`; tests `mcp/tests.rs:950-969`).
- **Idempotencia**: `client_request_id` en `create_generation_task` (mismo id + mismos parámetros → misma tarea; distintos → `IDEMPOTENCY_CONFLICT`, `generation.rs:429-481`, `materials.rs:599-625`) y en `start_model_export`. `confirm_model_export` es la única herramienta no idempotente por diseño (`mod.rs:926`) con `confirmation_id` ligado al job (`exports.rs:100-108`).
- **Paginación/límites**: `list_tasks` cursor UUID + límite 1–100 (`mod.rs:832-860`); logs: 500 líneas / 128 KiB por página, cursor HMAC-SHA256 con clave aleatoria de proceso y anclas por archivo (`tasks/logs.rs:391-451,482-487,530-546`); cuerpo HTTP ≤4 MiB; observaciones y ejecuciones Brush recortadas a las últimas 8 (`mod.rs:571-615`).
- **Ejecución de comandos**: no hay herramienta de shell, ni lectura arbitraria, ni escritura de archivos, ni descarga/HTTP saliente. Los comandos FFmpeg/COLMAP/Brush los construye el backend a partir de presets y rutas propias (`docs/mcp-v1.md:3,60`). Verificado: el `match` de `dispatch_inner` solo delega en tareas/export/export-controller (`mod.rs:718-876`).
- **Saneado de errores**: mensajes pasan por `diagnostics::redact::sanitize`; detalles con claves `*path*`, `*root*`, `*directory*` se eliminan (`mod.rs:435-488`; redacción de secretos/paths en `diagnostics/redact.rs:70-167`).

### 2.6 (c) Cómo se exponen `quality` y `generation_policy` y qué NO controla el agente

- `quality`: enum cerrado `fast|balanced|high` (`presets/quality.rs:6-13`); mapea a presets internos de resolución/frames/training. No hay parámetros numéricos de calidad.
- `generation_policy` (camelCase, `mod.rs:882`): `version` (1–8, default 8), `autoRetryEnabled` (default true), `geometryAssistanceEnabled` (bool|null, default true), `frameSamplingRatio` (0.001–1|null), `frameSamplingFps` (≥0.1|null). Estructura real: `GenerationPolicy` (`generation_policy.rs:95-124`), validación (`:245-259`), `for_new_task` fija `version=8` y `geometryViewPolicy=Bounded64V2` si la asistencia está activa (`:126-136`). `frameRemovalFps` es **por material** y solo existe en el transporte ordenado (`materials.rs:42-45`); el transporte escalar no puede fijarlo (`generation.rs:57`).
- **No controla**: receta Brush (steps/densification/max_resolution/max_splats, `presets/quality.rs:15-71`), resolución de entrenamiento/SfM (se derivan, `generation_policy.rs:336-420`), presupuesto de splats (`pipeline/splat_budget.rs`), opciones COLMAP/BA, rutas de motores (`engines::EnginePaths`), raíz de proyectos y destino de salida (`mcp-v1.md:26,60`), nombre/ubicación del export (fijo `exports/mcp-UUID.*`, `exports.rs:180`), fuerza de culling/ediciones (solo lectura, `geometry.rs:177-250`), telemetría, ajustes MCP, ni segundo trabajo concurrente (`TASK_BUSY`, `docs/mcp-v1.md:221`).

### 2.7 (d) Tests MCP existentes

| Archivo | # | Cobertura |
|---|---:|---|
| `mcp/tests.rs` | 17 | Smoke HTTP con cliente rmcp oficial y 14 tools (`:533-896`); Host/Origin/token (`:971-1009`); contratos de schema y anotaciones (`:1011-1034`); privacidad/recorte de evidencias (`:1036-1185`); frame plans por fuente (`:1187+`); raíz por defecto, relativas y redirects (`:898-969`); redacción (`:158-227`); COLMAP oculto (`:227-271`); resume/continue (`:271-509`) |
| `mcp/generation_tests.rs` | 9 | Preflight/caché/identidad/idempotencia, preguntas bilingües, umbrales 30/100, reshoot (`:46-531`) |
| `mcp/materials.rs` (inline) | 9 | Alpha+geometry, schema multi-input, autorización, respuestas por fuente (`:743+`) |
| `mcp/exports.rs` (inline) | 3 | Confirmación SPZ no reutilizable, reinicio→interrupted, metadata sin tokens (`:694-819`) |
| `mcp/geometry.rs` (inline) | 4 | Estado unknown/off/ready, checkpoint público, culling (`:252+`) |

`docs/mcp-v1.md:260-266` y `docs/MCP_UPGRADE_VALIDATION.md:10,42` dicen que la suite completa (755 o 1 202 tests) y Clippy `-D warnings` pasan y que el test oficial rmcp es real. **No lo re-ejecuté** (el lead corre los tests); el número de tests MCP sí está verificado por lectura. Los tests de symlink pueden quedar filtrados en Windows sin privilegios (1314), según `MCP_UPGRADE_VALIDATION.md:44-48`.

### 2.8 (f) ¿Existe integración de LLM/proveedor/chat/OpenCode?

**No.** Búsqueda global (excluyendo `node_modules`): `opencode`=0, `openai`=0, `anthropic`=0, `chat`=0, `apiKey`=0, `api_key`=1 (solo un patrón de redacción en `diagnostics/redact.rs:108`), `Authorization: Bearer`=4 (redacción y tests anti-token), `llm`=2 (falsos positivos `fullmatch` en `scripts/inference-bundle.py`). En `src-tauri/Cargo.toml` no hay cliente HTTP de IA; solo `rmcp`/`axum`/`reqwest` para MCP/tests (`:56,108`). `docs/mcp-v1.md:237` lo confirma: “No server-side LLM polling loop exists”.

**Capa de operaciones interna que haría falta para Modo A/B** (hoy no existe como módulo; está implícita en `mcp`):
1. Extraer de `src-tauri/src/mcp/` un módulo `operations/` con `McpTools::dispatch` (`mod.rs:704-876`) como fachada `Operation { name, args } -> Result<Value>` **sin rmcp**, reutilizable por MCP (Modo A) y por el asistente in-app (Modo B) sin encender el puerto (ADR-002/ADR-003).
2. Inyectar la política de acceso como parámetro (`InvocationAccess`, `pipeline/access.rs:9-95`) en lugar de `McpSettings.input_roots` embebido en `McpTools` (`mod.rs:280-287`), para que Modo B use las carpetas abiertas en la GUI y Modo C no use MCP.
3. Catálogo cerrado de acciones con enum + JSON Schema reutilizando `definitions()`/`schema::output()` (`mod.rs:878-929`, `schema.rs:63-162`) y validación `deny_unknown_fields` (`parse`, `mod.rs:428-433`); no comandos libres.
4. Motor de política determinista (Modo C) que consuma las mismas operaciones y los DTOs de preflight/preguntas (`materials.rs:305-523`), sin inventar respuestas (`generation.rs:124-203` lanza `CONFIRMATION_REQUIRED`).
5. Consentimiento y registro: hoy el “preguntar al usuario” es texto (`geometry.rs:130-149`, `mod.rs:919`); falta un objeto de consentimiento ligado a pregunta/acción y un `logs/agent-decisions.jsonl` (planificado en `docs/openreality3d/DECISIONS.md` ADR-003, inexistente en código).
6. Capa de proveedor abstracta compatible OpenAI/tool-calling, con OpenCode Go por defecto: `/v1/models` (sin hardcodear), `/v1/usage`, `User-Agent` propio, `x-opencode-session`, 401/403 sin reintento y backoff solo 429/5xx (requisitos en `DECISIONS.md:19-24`); clave en almacén local, apagado por defecto.
7. UI de chat/estado y streaming: no existe (`src/` no tiene componente de asistente; `McpSettingsPanel.tsx` es solo configuración del servidor MCP).

## 3. Funcionalidad existente relevante

| Capacidad | Dónde vive | Estado | Evidencia |
|---|---|---|---|
| Servidor MCP local Streamable HTTP | `mcp/mod.rs:265-279`; `Cargo.toml:56-57` | Completo, off por defecto | Bind loopback, guard, 4 MiB, tests HTTP reales |
| 14 tools con schema/anotaciones | `mod.rs:878-929`; `schema.rs:63-162` | Completo | 14/14 en `mcp/tests.rs:604,1012-1034` |
| Preflight multi-material + preguntas bilingües | `materials.rs:120-523`; `generation.rs:344-394` | Completo, sin español | `text()` lee `src/i18n/index.tsx` en build (`generation.rs:84-103`) |
| Admisión compartida GUI/MCP/CLI | `pipeline/inputs.rs:499-565`; `input_admission.rs` | Completo | `deny_unknown_fields`, identidades, límites de imágenes |
| TaskService (crear/start/continue/cancel/list) | `tasks/mod.rs:475,1008,1752,2967` | Completo | Sobrevive a desconexión MCP (`tests.rs:761-767`) |
| Continuación por run identity | `tasks/mod.rs:2967`; `mod.rs:765-823` | Completo | `start_task.retry_failed_run_id` alias; `STALE_RUN_ID` |
| Logs acotados + cursor HMAC | `tasks/logs.rs:222-251,391-451,482-487` | Completo | 500 líneas/128 KiB, anclas por archivo |
| Export de modelos (4 formatos) | `mcp/exports.rs`; `src/lib/mcpExportExecutor.ts` | Completo con webview vivo | `executor_ready` por página; SPZ pide confirmación |
| Geometry assistance (MoGe-2) preflight/estado/culling | `mcp/geometry.rs`; `pipeline/geometry_supervision.rs` | Beta; Windows WebGPU/CPU | `docs/GENERATION_POLICY.md:13-36`; recursos empaquetados `tauri.conf.json:46-47` |
| Selección concreta de GPU (IDs opacos) | `mod.rs:289-363` | Completo | `CONFIRMATION_REQUIRED` si hay ambigüedad |
| Import COLMAP directo | `input_admission.rs:11` `COLMAP_IMPORT_ENABLED=false` | **Deshabilitado** | Schema oculta rama (`materials.rs:46-53`), capability no anunciada (`mod.rs:697-701`) |
| MCP resources/prompts/logging | `mod.rs:933` | **No existe** | Solo `enable_tools()` |
| LLM/chat/agente | — | **No existe** | Greps de 2.8 |

## 4. Qué reutilizar, extender o implementar desde cero

**Reutilizar tal cual (bajo riesgo):** transporte `rmcp`+`axum`, guard Host/Origin, patrón `definitions()`+`dispatch_inner`+`schema::output`+anotaciones, modelo de preflight/identidad/idempotencia, `TaskService`, logs con cursor HMAC, `InvocationAccess`, selección GPU, estado de recursos geometry, `ExportController` (con el límite del webview).

**Extender (recomendado por ADR-002):**
- Nuevas tools: añadir en `definitions()` (`mod.rs:891-905`) + `dispatch_inner` (`:718-874`) + `schema::output` (`schema.rs:63-162`) + tests de contrato (hay que actualizar `14` hardcodeado en `mcp/tests.rs:604` y la función `schemas_and_annotations_match_the_fourteen_tool_contracts`, `:1012`) + doc `docs/mcp-openreality3d.md` (ADR-002).
- **Presets validados**: hoy no hay concepto de preset en MCP; el patrón es el enum cerrado de `quality`/`generation_policy` (`mod.rs:882-890`). Añadir un `preset_id`/catálogo validado server-side (p. ej. `presets/pipeline_config.rs`) y expandirlo en el backend, sin aceptar overrides numéricos.
- **Análisis de frames**: el dato ya existe (`MaterialAnalysis.plan: FramePlan`, `inputs.rs:756-771`; `commands::plan_input`, `commands/mod.rs:894-902`) y ya se publica recortado (solo `*_count`, `generation.rs:356-365`). Tool nueva de bajo coste: reutilizar `Preflight`/`plan_input` y devolver `sampling_fps`, `estimated_frames`, `retention_ratio` (`MANUAL_BRIDGE_V3.md:7-12`).
- **Cobertura/calidad**: no hay métrica de cobertura ni evaluación de calidad; sí existen contadores reales de registro/adopción (`SourceAdoption`, `adopted`, `camera_ids` en `inputs.rs:300-325`), progreso de features (`pipeline/feature_progress.rs`) y observaciones SfM/BA (`pipeline/run_observation.rs`, expuestas en `mod.rs:571-583`). Extender `run_observations`/`get_task_status` en vez de crear un evaluador nuevo.
- **Recursos MCP**: activar `enable_resources`/`enable_prompts` en `ServerCapabilities` (`mod.rs:933`) y publicar como `resources` documentos/presets de solo lectura (p. ej. `docs/GENERATION_POLICY.md`) sin duplicar el sistema de archivos.
- **Decisiones y comparación**: no existen. `publication::PublicationTransaction` (`pipeline/publication.rs`) e identidades de publicación/edición (`geometry.rs:177-250`) son la base para comparar runs; el registro de decisiones debe crearse desde cero (ADR-003).
- **Plan de segmentos urbanos**: **no existe nada**: `segment` solo aparece en `failure.rs`, `updates.rs` y `image_sequence.rs` con otro significado; tampoco hay chunking geográfico de reconstrucción. Requiere módulo nuevo (planificador de segmentos, presupuesto por segmento, fusión/merge y validación de fronteras) sobre `TaskService`/`PipelineRunner`.

**Implementar desde cero:** proveedor LLM + bucle de agente + tool-calling con schema validation; UI de asistente y streaming; consentimiento persistido y decision log; motor determinista de política (Modo C); evaluación de calidad y comparación de modelos; segmentación urbana; telemetría/privacidad del agente.

## 5. Huecos y riesgos concretos

**Técnicos/seguridad**
1. **Sin auth ni identidad por cliente**: cualquier proceso local puede listar/cancelar tareas, leer logs y lanzar GPU. En Modo A/B el agente y el usuario comparten privilegios (documentado en `mcp-v1.md:24`, pero insuficiente si se añade IA).
2. **Consentimiento no ejecutable**: `geometryAssistanceEnabled:false` se acepta sin prueba de que el usuario lo aprobó (`generation.rs:413-424`, `materials.rs:594-598`); `confirm_model_export` acepta `accepted:true` de quien tenga los IDs (`exports.rs:591-626`). La salvaguarda es solo instrucción al modelo.
3. **Posible fuga de `runtime`**: `TaskRecord.runtime` (`tasks/mod.rs:212`, `RuntimeSnapshot` con `process_id` y `config: BTreeMap`, `pipeline/runtime.rs:22-34`) se serializa sin filtrar en `public_task` (`mod.rs:590-670` no lo elimina) y el schema lo declara como objeto genérico (`schema.rs:96`). El test de privacidad crea un runtime pero **nunca lo asigna a la tarea** (`mcp/tests.rs:1059-1071`), así que no lo cubre. No verificado en una tarea en ejecución: marcar como riesgo a confirmar.
4. **Export atado al webview**: sin página cargada el ejecutor no está listo (`exports.rs:553-566`) → automatización solo-MCP/headless falla con `EXPORT_EXECUTOR_UNAVAILABLE`; si se cierra la ventana, los jobs activos quedan interrumpidos.
5. **Cancelación cruzada**: `cancel_task` no filtra por origen, por lo que un agente puede cancelar una tarea lanzada por el usuario en la GUI; lo mismo con `start_task`/`resume_task` sobre tareas GUI (registro compartido en `tasks/mod.rs`).
6. **Sin cuotas/rate limit**: solo límite de cuerpo; inspecciones repetidas con rutas distintas provocan FFprobe/ffmpeg (caché de 64). Riesgo local de DoS, no remoto.
7. **Acoplamiento build-time a i18n TS**: `generation::text()` hace `include_str!` de `src/i18n/index.tsx` y parsea el diccionario (`generation.rs:84-103`); frágil ante refactors de frontend y solo zh-CN/en (OpenReality3D necesitará es-ES).
8. **Añadir tools rompe contratos hardcodeados**: 14 en `mcp/tests.rs:604`, nombre de test `:1012`, docs `mcp-v1.md:45-58`; no hay negociación de versión de tools ni flag de feature por herramienta.
9. **COLMAP import es una constante de compilación** (`input_admission.rs:11`): reactivarlo exige editar código, schemas, docs y tests; ya hay lógica latente (rama oculta, tests) para hacerlo.
10. **Plataforma**: `bundle.targets` solo `nsis` (`tauri.conf.json:35`), symlinks/reparse tags específicos de Windows; `capabilities/default.json` no incluye permisos MCP porque el servidor no usa IPC de Tauri (el MCP no está cubierto por capabilities; sí los comandos Tauri `get/set_mcp_settings`). macOS/Linux no aceptados.

**Licencias/compliance**
11. App Apache-2.0 con `NOTICE`, `TRADEMARK_POLICY.md` y avisos de terceros empaquetados (`tauri.conf.json:44-63`): Brush, COLMAP, FFmpeg LGPL/GPL, CUDA runtime, PlayCanvas, SPZ, Mediabunny. MoGe-2 (MIT) y ONNX runtime declarados en `licenses/THIRD_PARTY_NOTICES.txt:102-108`. Cualquier fork debe conservarlos y no usar marcas OOOSplat (TRADEMARK_POLICY).
12. Añadir un proveedor LLM introduce **egress de datos** (prompts, metadatos de tareas, rutas): debe ser opt-in, con redacción (`diagnostics/redact.rs`) y aviso explícito; los ToS/cuota de OpenCode Go no se pueden verificar desde el repo.

**Privacidad**
13. `authorized_input_roots` y rutas de proyecto/entrada/salida se devuelven al cliente local (`mod.rs:734`, `schema.rs:69-70`); los logs se redactan con `private_values` de rutas registradas (`tasks/logs.rs:132,734,790`) pero el estado de tarea no.

## 6. Verificaciones realizadas (solo lectura)

| Comando | Resultado |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | `feat/openreality3d` |
| `git log --oneline -3` | `a4aa6c7`, `ebe0c5c feat: bundle offline MoGe-2 inference runtime`, `7905df0 release: prepare OOOSplat 0.9.0 and update MCP contracts` |
| `git status --porcelain` | vacío (sin cambios locales antes de escribir este informe) |
| `git grep -l -i openreality HEAD` | sin resultados |
| `Get-ChildItem -Recurse src-tauri/src -File` + conteo de líneas | 171 archivos; `mcp/` = mod 962, materials 1164, tests 1269, exports 819, generation 590, generation_tests 585, geometry 543+, schema 162 |
| Lectura de `docs/mcp-v1.md`, `MCP_UPGRADE_VALIDATION.md`, `MANUAL_BRIDGE_V3.md`, `GENERATION_POLICY.md` | v0.9.0, 14 tools, verificación 2026-11-30 |
| grep de `definitions()` en `mcp/mod.rs` | 14 tools en `:891-905`; 14 despachos en `:719-874` |
| grep de IA (`opencode|openai|anthropic|llm|chat|api_key|prompt|provider`) | sin integración; ver 2.8 |
| grep de `#[tauri::command]` en `commands/mod.rs` | 51 comandos; ninguno expone chat/IA |
| Lectura de `Cargo.toml`, `tauri.conf.json`, `capabilities/default.json`, `licenses/*` | rmcp 3.5.1, axum 0.8.9, NSIS, Apache-2.0, avisos MoGe-2 |
| `Select-String licenses -Pattern MoGe` | `THIRD_PARTY_NOTICES.txt:102-108` |
| Tests: conteo de atributos `#[test]`/`#[tokio::test]` en `mcp/` | 17 + 9 + 9 + 4 + 3 = 42 |

No se ejecutaron `cargo test`, `cargo check`, `npm test`, builds ni instalaciones (instrucción del encargo; los corre el lead). No se modificó código fuente; el único archivo escrito es este informe.

## 7. Preguntas abiertas / no verificado

1. **`runtime` en `get_task_status`**: ¿realmente se filtra `process_id`/`config` en una tarea viva? El código lo sugiere; no se ejecutó una tarea para verificarlo y ningún test lo cubre.
2. **Suite real**: no se reprodujeron los números de tests de `docs/mcp-v1.md:264-266` ni de `MCP_UPGRADE_VALIDATION.md:10`; el estado “pasa” es documental.
3. **Consentimiento de usuario**: no hay mecanismo ejecutable encontrado; confirmar si el equipo acepta que sea solo instrucción de protocolo o exige binding (token de confirmación por acción).
4. **Export sin ventana visible**: ¿funciona con la ventana minimizada? El código depende de que la página esté cargada; no probado.
5. **OpenCode Go**: contrato exacto (endpoints, headers, límites, precios) tomado de `docs/openreality3d/DECISIONS.md:19-24`; no verificado contra su API ni cubierto por código.
6. **Licencia MoGe-2/ONNX runtime** para redistribución en un fork con otro nombre: solo se verificó lo declarado en NOTICES; falta revisión legal.
7. **Coste/rendimiento** de nuevas tools (cobertura, segmentos, comparación) sobre escenas urbanas: sin hardware objetivo (Mac mini M4) ni video de referencia, según `PROGRESS.md:22-26,64-68`.
8. **Alcance de `capabilities`**: se asumió que el MCP no requiere permisos Tauri; si OpenReality3D añade tools que usan diálogos/ficheros vía IPC, habrá que ampliar `capabilities/default.json`.
