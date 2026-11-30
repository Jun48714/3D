# Auditoría frontend — OOOSplat v0.9.0 (rebanada React/PlayCanvas)

Repo: `C:\Users\UNAS\Downloads\3D\ooosplat` · rama `feat/openreality3d` · HEAD `a4aa6c7` = tag `v0.9.0` · working tree limpio · fecha 2026-11-30.
Alcance: `src/` completo (200 archivos, ~31.500 líneas), `html-viewer/`, configs de build/test; `package.json` v0.9.0, licencia Apache-2.0 (`package.json:4-5`). Sin modificar código ni ejecutar build/tests (el lead los corre). Todo lo no verificado se marca en §7.

## 1. Resumen ejecutivo

1. Stack real: Tauri 2 + React 19.2 + zustand 5 + PlayCanvas 2.21.4 (`@playcanvas/react` 0.11.5) + Vite 8 (`package.json:60-85`). Un único entry `src/main.tsx:1-17` monta `<LanguageProvider><App/></LanguageProvider>`.
2. El frontend no ejecuta el pipeline: es cliente IPC del backend Rust. `src/lib/backend.ts` (348 líneas) expone 66 `invoke()` y espera resultados vía `SharedTask` + evento `task-update` (`backend.ts:282-338`, `useSharedTasks.ts:88-102`).
3. El flujo importar→generar→progreso→visor→exportar está completo y es rico: inputs multi-fuente, preflight, GPU, cola automática, progreso por etapas+logs, editor de splats y export PLY/SPZ/SOG + MP4 + HTML.
4. No hay **nada** de IA conversacional: ningún chat, proveedor LLM, API key ni catálogo de acciones (grep `chat|assistant|opencode|LLM` en `src/`: 0 coincidencias reales; solo la etiqueta "Created by AI Agent" en `ProjectRow.tsx:52` y `SharedTaskDetail.tsx:57`).
5. Lo "agente" existente es infraestructura: servidor MCP local con toggle/puerto 39877/roots (`McpSettingsPanel.tsx:13,44-74`), tareas con `source:'mcp'` (`types/tasks.ts:18`) y un executor de exportación MCP montado al arrancar (`main.tsx:7-12`, `lib/mcpExportExecutor.ts:22-111`).
6. i18n real: solo `zh-CN` y `en`, 904 claves 1:1 + 3 extra (`i18n/index.tsx:3,6-911,915-1349,1351-1355`), paridad forzada por tipo. `toggleLocale` es binario (`1406-1411`): **no hay español** y añadirlo exige tocar tipos/código, no es data-driven.
7. Deuda i18n severa: los mensajes del backend son strings en chino y el frontend los traduce con un mapper ad-hoc de 94 regex + ~124 entradas exactas (`i18n/index.tsx:1450-1756`); 14 archivos no-test contienen CJK.
8. El visor sirve para *ver* (WASD+pointer lock, órbita/pan/zoom, vistas ortográficas, salto a cámara COLMAP, render bajo demanda) pero **no tiene fullscreen, screenshots ni LOD/carga progresiva**; solo streaming de bytes para PLY > 256 MiB (`SplatRangeSource.ts:1-4`).
9. "Recaptura" existe a nivel de proyecto: Reshoot con preflight de condición de escena y relación de cámara (`App.tsx:2005-2147`, `GenerationPreflightDialog.tsx:24-47`), pero no por zona/segmento ni con mapa de cobertura.
10. Recuperación visible existe: failure dialog con reintento/logs/reporte, resume/continue por run y relleno automático de frames "Bridge Backfill" (visible solo como logs, `i18n/index.tsx:1735-1744`).
11. Cola y borradores persistidos en localStorage, reordenables por drag/teclado y con "auto run next" (`taskQueue.ts:39-87`, `taskWorkspace.ts:124-182`, `App.tsx:2148,2529`).
12. Ajustes: 5 secciones (interface/hardware/updates/privacy/mcp) en `SettingsDialog.tsx:12-13`; "Ajustes→IA" es una 6ª sección de bajo coste (§2.5).
13. Tests: 89 archivos Vitest / ~14.080 líneas (~45% del total de `src/`) + 22 specs Playwright, **sin configuración de coverage**; porcentaje real no medido (§2.7).
14. Riesgos mayores: `App.tsx` ~2.577 líneas y `GaussianViewer.tsx` ~1.912 sin ningún `ErrorBoundary` en la app, un único `styles.css` de ~1.193 líneas, y memoria GPU acotada por `maxTextureSize²` sin LOD.
15. Conclusión: ~60-65% de la UI necesaria para OpenReality3D ya está (shell, tareas, progreso, visor, export, MCP settings); falta la capa agente/conversación, catálogo de acciones, cobertura/comparación/segmentos y ES.

## 2. Arquitectura y flujo real

### 2.1 Capas y contratos
- **Entry**: `main.tsx:7-12` arranca el executor MCP solo en Tauri; `14-17` carga apariencia y monta la app. Sin router: navegación por estado (`viewMode: "tasks" | "preview"`, `App.tsx:325,2357-2362`).
- **Estado**: dos stores zustand — `stores/appStore.ts` (184 líneas: fase, progreso, eventos acotados a 500 y `reduceEvents` `51-85`) y `stores/gaussianTransformStore.ts` (~272) — más decenas de `useState` locales en `App` (`291-392`).
- **IPC**: `lib/backend.ts` centraliza todo; el resultado de una generación se resuelve en `waitForSharedTask` (`282-338`) con evento + polling de respaldo a 15 s y validación de `run_id`/`revision` (falla con `STALE_RUN_ID`). Eventos: `pipeline-event`, `task-update`, `gaussian-export-progress`, `gaussian-html-export-progress`, `appearance-system-changed` (`backend.ts:171,219,231,276`; `appearance.ts:92`) y drag&drop nativo (`backend.ts:136-152`).
- **Modelo de tarea compartida**: `types/tasks.ts:5-28` — status `created|starting|running|cancelling|completed|failed|cancelled|interrupted` (`:4`), `revision` monótona, `recent_events` mergeados con límites 500/256 KiB (`lib/taskActivity.ts:8-9`), `source: 'gui' | 'mcp'` (`:18`). La misma tarea se ve como `TaskDraft` (local) o `SharedTask` (backend) según `App.tsx:393-435`.
- **Modo web vs desktop**: checks `"__TAURI_INTERNALS__" in window` (`main.tsx:7`, `backend.ts:16`, `mcpExportExecutor.ts` y `SettingsDialog`/`McpSettingsPanel`), con fallbacks para dev en navegador.

### 2.2 (a) Flujo UI importar → generar → progreso → visor → exportar
1. **Importar**: pickers `selectMaterialPaths/selectColmap*/selectVideo` (`backend.ts:18-56`), botones y menú (`App.tsx:1575-1606`), drag&drop nativo sobre el panel de materiales (`App.tsx:1607-1629`; `backend.ts:136-152`; `MaterialInputs.tsx:172,302`). Clasificación e inspección por fuente: `classify_generation_paths`, `inspect_material_inputs`, `estimate_material_inputs` (`backend.ts:33-37`) → `MaterialInputs.tsx:98-127` (metadatos, alpha, GPS, proyección, orden de imágenes `75-96`).
2. **Configurar borrador**: `createGenerationDraft` (`taskWorkspace.ts:98-108`), root de proyectos (`App.tsx:1631`), `quality` fast/balanced/high (`App.tsx:204-209,1643`), planner/auto-retry + geometry assistance (`App.tsx:1654-1687`), sampling de vídeo (`FrameSamplingControl`/`FrameFpsControl`, `App.tsx:2397-2399,2442-2457`), estimación de runtime (`backend.ts:121`, `App.tsx:377`).
3. **Preflight**: preguntas derivadas del estado (`generationPreflight.ts:5-6,54-76`: imágenes pocas, condición de reshoot, relación de cámara) en diálogo paso a paso (`GenerationPreflightDialog.tsx:10-53`) y elección de GPU (`App.tsx:621-665`, `GpuSelectionDialog.tsx`).
4. **Generar**: `generate()` (`App.tsx:1706-1831`): `claimRunGate` → preflight → GPU → `store.beginRun()` → `startInputsPipeline`/`startPipeline` (`backend.ts:38-41,153-157`) → `promoteCompletedDraft` (`App.tsx:750-769`) → `refreshCompletedProject`.
5. **Progreso**: `TaskProgress.tsx:35-89` con timeline fijo de 7 etapas (`taskPresentation.ts:18-23`), porcentaje por etapa (`progressState.ts:28-31`), mensaje (`useProgressMessage`), `RuntimePanel.tsx:36-111` (fase, iteración, steps/s, ETA, CPU/RAM/GPU, PSNR/SSIM), logs estructurados + raw (`useTaskActivityLog.ts:53-133`) y cancelación con overlay a 300 ms (`App.tsx:72,2559-2567`). Montaje en `App.tsx:2489` y `SharedTaskDetail.tsx:67`.
6. **Visor**: `previewProject` (`App.tsx:1979-2003`) → `prepareGaussianPreview` (`backend.ts:175-201`, con recuperación de edits dañados `181-193`) → `gaussianTransformStore.load` → `viewMode='preview'` → `<GaussianViewer>` lazy (`App.tsx:71,2357-2362`).
7. **Exportar**: menú del visor (`PreviewExportControls.tsx:16-52`) y barra de estado (`GaussianViewer.tsx:1871-1883`): modelos (`modelExport.ts`), vídeo y HTML de escritorio; revelar fichero en carpeta (`backend.ts:240-242`).

### 2.3 (b) i18n: idiomas reales y cómo se añaden
- `Locale = "zh-CN" | "en"` (`i18n/index.tsx:3`); diccionarios literales `zhCN` (`6-911`) y `en: Record<TranslationKey,string>` (`915-1349`), 904 claves cada uno, más 3 en `Object.assign(en,{...})` (`1351-1355`). Paridad asegurada por TS, no por test.
- Detección: `localStorage["ooo-splat-language"]` → `navigator.language`; `zh*` → zh-CN, **todo lo demás → en** (`1357-1371`). Se fija `document.documentElement.lang` (`1400`), pero `index.html:2` declara `lang="zh-CN"`.
- Utilidades: `t`, `formatNumber`, `formatDate`, `formatDuration` (`1380-1448`), con fallback si no hay provider.
- **Añadir idioma (p. ej. es)**: (1) ampliar `Locale`; (2) crear diccionario completo de 904 claves; (3) reescribir `toggleLocale` (`1406-1411`, hoy alterna zh↔en; el botón topbar usa `language.target`, `App.tsx:2370`); (4) ampliar `detectSystemLocale` (`1360-1363`); (5) decidir `localizePipelineMessage`; (6) revisar formateos hardcodeados (`formatDuration` `1417-1424`, `taskStatusLabel` `taskPresentation.ts:4-9`, `Nonlocalized "MCP"` `SettingsDialog.tsx:70,86`).
- Deuda concreta en producción: `McpSettingsPanel.tsx` (25 líneas con `zh ? '' : ''`), `appStore.ts:88` ("正在创建项目"), `useSharedTasks.ts:79,97`, `workers/gaussianImport.worker.ts:81-86`, `backend.ts:181` (detecta errores de edición por substrings chinos), `InputAdoptionWarning.tsx:11-14` (clasifica warnings por prefijo chino), `SharedTaskDetail.tsx:57,63`, `ProjectRow.tsx:52`, `NewTaskRow.tsx:33`.
- El texto de pipeline/CLI llega en chino del backend: `localizePipelineMessage` (`1628-1756`) mantiene `activityLabels` (`1580-1626`), `exactPipelineEnglish` (~124) y 94 regex. Es el mayor coste de localización a ES.

### 2.4 (c) Visor PlayCanvas: navegación, trayectorias, capturas, LOD y límites
- **Montaje**: `<Application autoRender={false} deviceTypes={previewDeviceTypes()}>` (`GaussianViewer.tsx:1827-1828`; WebGPU→WebGL2 en `PreviewBackend.ts:3-7`), forzando CPU sort por blending incorrecto en GPU (`PreviewBackend.ts:9-13`), con `PreviewRenderScheduler` (render bajo demanda) y `PreviewSortCoordinator` (espera frame ordenado con timeout: `GaussianViewer.tsx:729,866`).
- **Órbita/pan/zoom/ortográfico**: `ViewerControls.ts:53-812` — drag izquierdo orbita, botón derecho desplaza, rueda zoom, `alignOrthographic` side/front/top (`334-404`), `fit` con occupancy 0.85 y transición 320 ms (`9,420-468`), nivelado de roll y clip planes dinámicos (`643-678`).
- **WASD**: `onKeyDown` (`560-579`, solo en perspectiva, foco en canvas, sin drag) y `roam` (`612-641`): W/S sobre la línea de visión, A/D strafe horizontal, Shift ×3, 15% de altura visible por segundo (`13`). Pointer lock con fallback si se deniega (`ViewerPointerLock.ts:6-111`), Esc libera (`561-566`). Texto de ayuda localizado (`viewer.roamHint`).
- **Fullscreen**: **no existe** (grep `fullscreen|requestFullscreen` en `src/`: 0). Solo paneles redimensionables y zoom de UI (`App.tsx:2494-2519,2551-2558`).
- **Trayectorias de cámara**: no hay keyframes editables. Hay (i) animación fija reveal 5 s + shockwave 8 s + órbita 10 s (`PreviewAnimation.ts:1-6`, GLSL `94-210`); (ii) `locateView` que salta a la cámara de un frame de entrenamiento COLMAP (`TrainingReferenceView.ts:7-14`, `ViewerControls.ts:243-303`, botón `GaussianViewer.tsx:1804-1806`); (iii) persistencia de vista por proyecto en localStorage (`PreviewViewState.ts:4-32`).
- **Capturas**: no hay screenshot PNG del viewport (sin `toDataURL/toBlob`). "Capture" = recorte con guía 9:16/16:9 (`PreviewCapture.ts:13-50`, `captureGuideSize` `GaussianVideoExport.ts:26-32`) y **vídeo MP4 fijo** 1080×1920 (o invertido), 30 fps, 23 s, watermark OOOSplat, vía WebCodecs+mediabunny (`GaussianVideoExport.ts:14-24,48-73,109-189`).
- **Export**: modelos ply/compressedPly/spz/sog (`PreviewExportControls.tsx:46-49`, `lib/modelExport.ts`), diálogo de progreso/cancelación/ajuste SPZ (`PlyExportDialog.tsx`, `GaussianViewer.tsx:1316-1373`); HTML standalone reutilizando `ViewerControls`+GLSL (`html-viewer/viewer.ts:1-15`, ~175 líneas; labels zh/en hardcodeados), construido por `npm run build:html-viewer` (`package.json:17`).
- **LOD/carga progresiva**: **no hay LOD**. Solo streaming por rangos para PLY > 256 MiB en chunks de 1000 KiB por el tope del asset protocol de Tauri (`SplatRangeSource.ts:1-4,33-140`, uso en `GaussianViewer.tsx:316-334`); el asset se decodifica completo y vive en GPU. Límite duro: `splatCount ≤ maxTextureSize²` (`SplatLoadPolicy.ts:5-13`, error en `GaussianViewer.tsx:1025`) y validación de tamaño de textura para vídeo (`806`). Context loss/timeout de init tratados (`viewer.contextLost`, `i18n/index.tsx:1352-1354`).

### 2.5 (d) Ajustes existentes y dónde insertar Ajustes→IA
- `SettingsDialog.tsx:12-13`: `sections = ["interface","hardware","updates","privacy","mcp"]`; tablist vertical con navegación por teclado (`54-64,74-87`) y paneles `89-133`.
  - **interface**: apariencia light/dark/system (`appearance.ts:5,50-129`) + toggle runtime panel.
  - **hardware**: GPU por defecto y "preguntar si hay varias" (`41-52,109-126`).
  - **updates**: `UpdateSettingsRow`/`UpdateNoticeDialog` (`App.tsx:2570`, `lib/updates.ts:7-14`).
  - **privacy**: consentimiento de telemetría bloqueante (`App.tsx:2569`, `TelemetryPreferences.tsx:42-72`).
  - **mcp**: `McpSettingsPanel.tsx` completo (toggle, puerto, roots, snippets cliente/Codex, aviso de localhost para agentes cloud `:70`).
- **Inserción de "IA"**: añadir `"ai"` a `SettingsSection` y `sections` (`:12-13`), icono y botón de nav (`:75-86`, hoy ternario de 4 ramas — conviene refactor a `Record<SettingsSection, TranslationKey>`), sección `id="settings-panel-ai"` (`:127`) y componente nuevo. Patrón de estado get/set/busy/error reutilizable: `McpSettingsPanel.tsx:16-33`. Un chat persistente **no** debe ser modal: el guard `inputModalOpen` y las cadenas de exclusión del render (`App.tsx:392,2570-2575`) asumen diálogos mutuamente excluyentes; el chat encaja como panel del layout de dos columnas.

### 2.6 (e) Tareas/drafts/cola, recuperación y errores
- **Drafts**: `TaskDraft` (`taskWorkspace.ts:7-51`) con `kind: generation|reshoot`, inputs, analyses, plan, estimate, error; persistencia `ooo-splat-task-workspace-v1` con validadores de restauración y reparaciones (`3,71-96,124-182`).
- **Cola**: `autoRunNext` (`App.tsx:351,560-565,2529`), `checkQueueInputs` (`693-725`), `continueAutoQueue` (`2148-2180`), `queuedDraftIds`/`displayStatusForDraft` (`taskQueue.ts:39-55,79-87`); reordenación por drag (`App.tsx:862-939`) y teclado (`847-861`) con `reorderDrafts`/`moveDraft` (`taskQueue.ts:58-77`).
- **Vista**: tres grupos colapsables nuevas/completadas/incompletas (`App.tsx:2521-2546`), resumen (`2523`), selección unificada `draft|project|task` (`taskWorkspace.ts:5`, `App.tsx:393-435`).
- **Recuperación visible**: `FailureGuidanceDialog` (`App.tsx:157-203`, montado `2568`) con copy por `failureKind` y tips (`lib/failureGuidance.ts:14-34`), reintento (`App.tsx:2210`), abrir logs (`2271`), continuar (`resume` `1833-1904`; `continueTaskPipeline` `backend.ts:271-274`), por fila (`ProjectRow.tsx:63-69`, `SharedTaskDetail.tsx:64-66`). Clasificación heurística señalada al usuario (`SharedTaskDetail.tsx:63`). Reporte de error con preview exacto y consentimiento (`ErrorReportDialog.tsx:12-95`; `backend.ts:169-170`).
- **Errores de UI**: banners inline con prioridad de fuentes (`App.tsx:81-84,2317-2320`), `CompactError`+`FailureContext`, errores por proyecto (`App.tsx:380`) y error de sync de tareas (`useSharedTasks.ts:79`). Sin toasts.
- **Logs**: paginados por cursor desde fichero (`backend.ts:340-348`) con rebase de cursor y fallback a eventos en memoria (`useTaskActivityLog.ts:116-129`); retención 500 eventos/256 KiB (`taskActivity.ts:8-9`).

### 2.7 (f) Tests frontend y cobertura aproximada
- Vitest 3 + jsdom; `include: ["src/**/*.test.{ts,tsx}","html-viewer/**/*.test.{ts,tsx}"]`, sin setup file y **sin coverage** (`vitest.config.ts:7-10`). Entorno por anotación `// @vitest-environment jsdom` (`i18n/index.test.tsx:1`).
- 89 archivos / ~14.080 líneas: GaussianViewer 28, components 21, lib 21, app 14 (`App.preview` ~2.968, `App.log` ~601, `App.updates` 105), stores 2, i18n 1, types 1, styles 1.
- E2E Playwright (`playwright.config.ts`): 22 specs en `tests/e2e/specs` (lifecycle, materials, reshoot, geometry, admission, appearance…), 1 worker, 0 retries. `npm test` = `vitest run` + diagnostics node-test (`package.json:52-57`).
- Cobertura no medible sin ejecutar (no la corrí): cualitativamente alta en lógica pura (`lib/`), `ViewerControls` (~889 líneas de test, WASD/pointer-lock/clip planes) y flujos de `App` vía render tests. Sin test homónimo: `types/pipeline.ts`, `workers/*`, `appearance.ts`, `taskPresentation.ts`, `FrameFpsControl.tsx`, `RoamPreferences.ts`.

## 3. Funcionalidad existente relevante

| Capacidad | Dónde vive | Estado | Evidencia |
|---|---|---|---|
| Shell de dos paneles + zoom UI + apariencia | `App.tsx:2365-2375,2494-2558`; `styles.css:1-45` | listo | tokens CSS y `--ui-scale`; tema `data-theme` |
| Materiales multi-fuente (vídeo, carpetas, imágenes sueltas, COLMAP) | `MaterialInputs.tsx:98-172`; `types/inputs.ts:2-52` | listo | inspector por item, metadatos, orden de imágenes |
| Detección de proyección (perspectiva/ERP) y matching | `generationPreflight.ts:47-53`; `MaterialInputs.tsx:75-96` | listo | pregunta inline >100 imágenes |
| Preflight de generación | `GenerationPreflightDialog.tsx:10-53`; `generationPreflight.ts:54-76` | listo | wizard accesible con foco atrapado |
| Selección de GPU | `GpuSelectionDialog.tsx`; `App.tsx:621-665` | listo | persistencia `HardwareSettings` |
| Cola automática + reordenación | `taskQueue.ts:39-87`; `App.tsx:2148,2529` | listo | validación de insumos antes de encolar |
| Persistencia de borradores | `taskWorkspace.ts:124-182` | listo | migración de política v4→v8 |
| Progreso por etapas + runtime + logs | `TaskProgress.tsx`; `RuntimePanel.tsx`; `useTaskActivityLog.ts` | listo | 7 etapas fijas, journal + raw |
| Recuperación/reintento/continuación | `App.tsx:157-203,1833,2210`; `failureGuidance.ts` | listo | por `run_id`, clasificación de fallo |
| Runner de frames automático ("Bridge Backfill") | backend, surfaced en `i18n/index.tsx:1735-1744` | listo (solo logs) | sin UI de estado/control |
| Consumo de tareas MCP | `useSharedTasks.ts`; `SharedTaskDetail.tsx` | listo (observador) | badge "Created by AI Agent", start/cancel |
| Servidor MCP local (settings) | `McpSettingsPanel.tsx:44-74` | listo | puerto 39877, roots, snippets |
| Executor de exportación pedido por MCP | `lib/mcpExportExecutor.ts:22-111`; `main.tsx:7-12` | listo | canal `mcp-model-export-work/control` |
| Visor: WASD, órbita, pan, zoom, ortográfico, reference view | `ViewerControls.ts:53-812`; `GaussianViewer.tsx:1804` | listo | tests dedicados |
| Export modelos PLY/PLY comprimido/SPZ/SOG | `PreviewExportControls.tsx:46`; `lib/modelExport.ts` | listo | progreso y cancelación |
| Export vídeo MP4 (23 s fijos, watermark) | `GaussianVideoExport.ts:109-189` | listo (rígido) | sin keyframes ni duración libre |
| Export HTML standalone | `html-viewer/viewer.ts` | listo | reutiliza ViewerControls+GLSL |
| Recaptura (reshoot) por proyecto | `App.tsx:2005-2147`; `backend.ts:162-167` | listo | condición de escena + relación de cámara |
| Reporte de error + telemetría | `ErrorReportDialog.tsx`; `TelemetryPreferences.tsx` | listo | consentimiento previo obligatorio |
| Chat / agente / proveedor LLM | — | ausente | 0 componentes, 0 settings |
| Catálogo de acciones y decision log visible | solo logs/copy de fallo | ausente | `recent_events` no es un plan |
| Cobertura por zona / recaptura dirigida | solo `registeredRatio<0.8` + `InputAdoptionWarning.tsx:47-60` | parcial | umbral 80% (`App.tsx:2477`) |
| Comparación lado a lado (antes/después, A/B) | — | ausente | un único visor montado (`App.tsx:2357`) |
| Segmentos urbanos / tiles | — | ausente | sin conceptos de segmento en `src/` |
| Fullscreen y screenshot del viewport | — | ausente | grep 0 coincidencias |
| Español (u otro idioma) | `i18n/index.tsx:3` | ausente | solo zh-CN/en |

## 4. Qué reutilizar tal cual / extender / implementar desde cero

### 4.1 Reutilizar tal cual
- **Contrato IPC y modelo de tarea**: `lib/backend.ts` + `SharedTask` + `waitForSharedTask` (`:282-338`) ya resuelven carreras de run/revision; sirve para cualquier agente que cree tareas.
- **Shell, paneles, apariencia, i18n runtime, zoom, accesibilidad**: reutilizables sin cambios; el patrón de diálogos (focus trap, Escape, `aria-modal`) está repetido y probado.
- **Visor y export**: PlayCanvas viewer, `ViewerControls`, edición de splats, export de modelos/vídeo/HTML. Para comparación A/B y revisión de calidad es base directa.
- **Runner de cola + borradores persistidos**: base del "Modo C" determinista (pasos fijos, validación de insumos, continuaciones).
- **MCP settings + executor**: base del "Modo A" (OpenCode/MCP) ya operativa en la UI.

### 4.2 Extender
- **Ajustes**: nueva sección `ai` (`SettingsDialog.tsx:12-13,75-86,127`) con proveedor/modelo/endpoint/API key y toggles por modo (C/A/B). Refactor del ternario de etiquetas a `Record`.
- **i18n**: pasar de 2 diccionarios estáticos a catálogo (mantener tipado) + `toggleLocale` cíclico/selector; mover `localizePipelineMessage` a claves estructuradas emitidas por el backend, o al menos tabla por idioma.
- **Recuperación**: `FailureGuidanceDialog` y `InputAdoptionWarning` como punto de anclaje del "reporte de cobertura/recaptura" (ya calculan `registered/prepared` por fuente).
- **Visor**: añadir fullscreen, screenshot PNG y playback de cámara (reutilizando `ViewerControls.locate` + `PreviewAnimation`) para comparación lado a lado y revisión de segmentos.
- **TaskProgress/timeline**: la lista de 7 etapas (`taskPresentation.ts:18-23`) debe admitir etapas nuevas (evaluación de calidad, segmentación, stitching) sin romper la posición/porcentaje.
- **Paneles**: el layout de dos columnas admite un tercer panel (chat/decision log) si se deja de asumir `inputModalOpen` para overlays.

### 4.3 Implementar desde cero
- **Chat Modo B** (asistente con OpenCode Go): no hay canal, streaming, historial, cancelación ni selección de contexto. Debe vivir como panel, con estado en store propio y streaming por eventos Tauri nuevos.
- **Catálogo de acciones** (intents → llamadas backend) y **decision log visible**: hoy no existe representación de "plan/acción/decisión" en el modelo; `recent_events` son logs de pipeline.
- **Guía de captura interactiva**: solo hay 5 tips estáticos (`i18n/index.tsx:719-724`, tooltip `App.tsx:86-104`) y gate de <30 imágenes (`generationPreflight.ts:43-46`).
- **Reporte de cobertura/recaptura**: requiere datos por zona/frame desde backend (poses+registro), mapa/minimapa y acción "recapturar esta zona" (el reshoot actual es por proyecto completo).
- **Segmentos urbanos** (dividir, reconstruir, unir): sin UI, sin modelo de datos, sin visualización de tiles.
- **Comparación lado a lado**: hoy un solo visor; hace falta multi-instancia de preview (el backend ya libera por `projectId`, `App.tsx:1938-1977`) y sincronización de cámara.

## 5. Huecos y riesgos concretos

**Técnicos**
- `App.tsx` ~2.577 líneas con 48 `useState` y 41 `useRef` y render monolítico (`2365-2576`); `GaussianViewer.tsx` ~1.912. Cualquier feature transversal (chat, IA, cobertura) toca estos dos archivos.
- **Sin ErrorBoundary** en toda la app (grep `ErrorBoundary|componentDidCatch`: 0): un throw de render deja pantalla en blanco; el visor solo cubre context-loss.
- El estado de UI se duplica entre `TaskDraft` local y `SharedTask` remoto con reconciliación manual (`App.tsx:393-435`, `mergeTask` `types/tasks.ts:39-63`); añadir entidades nuevas (planes, decisiones, segmentos) multiplica esa lógica.
- i18n no data-driven y mensajes del backend en chino: ES exige ~904 claves nuevas + 94 regex/~124 strings del mapper + strings hardcodeados en 14 archivos.
- `index.html:2` fija `lang="zh-CN"`; `toggleLocale` binario; formateos de duración propios por idioma (`i18n/index.tsx:1417-1424`).
- `backend.ts:181` e `InputAdoptionWarning.tsx:11-14` dependen de substrings chinos para decidir comportamiento: frágil ante cualquier cambio de copy/localización del backend.
- Sin cobertura medida ni test de los dos archivos más grandes por nombre: regresiones de layout se detectan tarde (E2E nativo es opt-in).

**UI/rendimiento/memoria**
- Visor sin LOD: PLY completo en GPU; tope por `maxTextureSize²` (`SplatLoadPolicy.ts:5-13`) y error visible (`GaussianViewer.tsx:1025`). Modelos urbanos grandes fallarán o irán al límite; el streaming por rangos (`SplatRangeSource`) solo acelera I/O, no reduce resident set.
- Vídeo de export fijo 1080×1920×23 s con readback por frame (`GaussianVideoExport.ts:109-189`): caro en GPU/CPU; cancelable pero sin control de duración/calidad.
- CPU sort forzado (`PreviewBackend.ts:9-13`) por bug de blending GPU: coste O(n log n) por frame en modelos grandes.
- `styles.css` único de ~1.193 líneas con selectores globales y `--ui-scale` transformando el frame (`App.tsx:2366`); añadir un panel de chat/IA sin sistema de layout puede desalinear el zoom escalado.
- Muchos overlays modales con exclusión manual (`App.tsx:392,2570-2575`): riesgo de estados imposibles al añadir un panel persistente de chat.
- Reduced-motion cubierto (`styles.css:671,821,1031`), pero no verifiqué contraste/zoom de texto ni comportamiento con `uiScale` ≠100 en todos los diálogos.

**Licencias / plataforma**
- Apache-2.0 en `package.json:5`, pero existen `NOTICE` y `TRADEMARK_POLICY.md` (no auditados en esta rebanada): marca "OOOSplat" y watermark incrustado en vídeo (`GaussianVideoExport.ts:75-107`) son una restricción a revisar antes de rebrandear a OpenReality3D.
- Dependencias de visor/export con licencias propias pendientes de revisión en esta rebanada: PlayCanvas, `@playcanvas/splat-transform`, `mediabunny`; `licenses/` existe en el repo sin auditar aquí.
- Plataforma: build target `chrome105` WebView2 (`vite.config.ts:30-32`); comentarios específicos de WebKitGTK (`GaussianVideoExport.ts:56-59`) y ramas macOS (`gpu.reasonCode === "macOsCpuOnly"` `App.tsx:2417`) indican comportamiento desigual; WebGPU es requisito para calidad y hay fallback WebGL2 (`PreviewBackend.ts:3-7`). No verifiqué comportamiento real en Linux/macOS.
- Todo el "Modo A" depende de MCP en localhost (`McpSettingsPanel.tsx:70` avisa que agentes cloud no lo alcanzan): para OpenCode en la nube hará falta túnel/proxy, no cubierto por la UI actual.

## 6. Verificaciones realizadas (solo lectura)

| Comando | Resultado |
|---|---|
| `git rev-parse --abbrev-ref HEAD` / `git log --oneline -3` | `feat/openreality3d`; HEAD `a4aa6c7 fix(ci)…` |
| `git rev-parse v0.9.0` | `v0.9.0` (tag presente en el commit base) |
| `git status --porcelain` | vacío (working tree limpio antes de esta auditoría) |
| Conteo de líneas de `src/` | 200 archivos, ~31.500 líneas; mayores: `App.preview.test.tsx` ~2.968, `App.tsx` ~2.577, `GaussianViewer.tsx` ~1.912, `i18n/index.tsx` 1.756, `styles.css` ~1.193 |
| `Select-String "#\[tauri::command\]"` en `src-tauri/src/**/*.rs` | 72 coincidencias (solo referencial) |
| Conteo de tests | 89 archivos `.test.ts(x)` / ~14.080 líneas; 0 config de coverage |
| `Get-ChildItem tests/e2e/specs` | 22 specs Playwright |
| Conteo de claves i18n (parse de `i18n/index.tsx`) | 904 zh + 904 en + 3 `Object.assign` |
| Conteo del mapper de mensajes | 94 regex + ~124 entradas exactas (`localizePipelineMessage`) |
| Grep `fullscreen|requestFullscreen|toDataURL|toBlob|createImageBitmap` en `src/` | 0 coincidencias |
| Grep `toDataURL|toBlob|screenshot` en `GaussianViewer/` | 0 capturas de viewport |
| Grep `chat|assistant|opencode|LLM|prompt` en `src/` | 0 UI de chat/agente (solo textos "prompt" de estilos/drop) |
| Grep `ErrorBoundary|componentDidCatch` en `src/` | 0 coincidencias |
| Grep CJK en `src/**/*.ts(x)` no-test | 14 archivos con líneas CJK |
| Lectura dirigida | `main.tsx`, `App.tsx`, `backend.ts`, `i18n/index.tsx`, `GaussianViewer.tsx`, `ViewerControls.ts`, `SettingsDialog.tsx`, `McpSettingsPanel.tsx`, `TaskProgress.tsx`, `GenerationPreflightDialog.tsx`, `MaterialInputs.tsx`, `ProjectRow.tsx`, `SharedTaskDetail.tsx`, `taskQueue/taskWorkspace/preflight`, `appStore`, `types/*`, `html-viewer/viewer.ts` |

No se ejecutaron `npm install`, `vitest`, `tsc`, `vite build` ni Playwright (instrucción del lead).

## 7. Preguntas abiertas / no verificado

1. **Cobertura real de tests**: sin config de coverage y sin ejecutarlos, el % es desconocido; solo tengo conteos y mapa de archivos.
2. **Comportamiento runtime del visor** en modelos urbanos grandes (VRAM, FPS, estabilidad de context loss) no medido; solo leído el código.
3. **Licencias**: no revisé `licenses/`, `NOTICE`, `TRADEMARK_POLICY.md` ni las licencias de PlayCanvas/mediabunny/splat-transform; impacto de rebranding sin evaluar.
4. **Plataformas**: ramas macOS/Linux/WebKitGTK existen en código (`gpu.reasonCode`, comentarios WebKitGTK, `build:*` scripts), pero no verifiqué que la UI (overlays, zoom `--ui-scale`, pointer lock, WebCodecs) funcione igual fuera de Windows/WebView2.
5. **Modo B/OpenCode Go**: no hay nada en el repo sobre el proveedor, protocolo o formato de streaming esperado; no puedo confirmar qué backend/servicio lo expondrá ni si usará MCP, SSE o IPC propio.
6. **Catálogo de acciones y decision log**: no existe contrato de datos; no verifiqué si el backend previsto (fuera de esta rebanada) ya emite un plan estructurado o solo logs.
7. **Segmentos urbanos**: no hay modelo de datos ni API en frontend; no verifiqué si `src-tauri`/servicio ya tiene noción de `segment`/`tile` (fuera de mi rebanada).
8. **Si el backend emite nuevos idiomas**: el texto de pipeline sigue siendo chino; no verifiqué si existe un plan para claves estructuradas en el servicio Rust.
9. **Accesibilidad completa**: no ejecuté axe ni pruebas con lector de pantalla; solo revisé roles/aria/foco por código.
10. **Métricas de arranque/bundle**: no medí tamaño de bundle ni tiempo de carga del HTML standalone.
11. No verifiqué el contenido de `docs/` (fuera de `docs/openreality3d/audit`), ni README/ROADMAP, ni los tests E2E (no ejecutados).
