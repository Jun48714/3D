# DECISIONS — OpenReality3D

ADRs cortos: contexto, opciones, decisión, consecuencias. Fecha 2026-11-30 si no se indica otra.

## ADR-001 — Base de código: tag 0.9.0 en lugar de v0.7.1

- **Contexto:** el prompt (v2.1, revisado 30-11-2026) declara verificado el estado de OOOSplat en v0.7.1. Al clonar, el upstream ya publicó v0.8.0 (12-11), v0.8.1 (15-11) y v0.9.0 (30-11-2026 07:38Z); `main` está en `2b72008`. La regla del prompt es "si el código dice otra cosa, manda el código".
- **Opciones:** (a) fijar v0.7.1 por literalidad del prompt; (b) fijar la última release estable v0.9.0; (c) seguir `main` sin tag.
- **Decisión:** (b) tag **0.9.0** = `a4aa6c73839439f8239caee8fc1cbf86a178a878`. Es una release publicada y estable, incluye los cambios que afectan al diseño (planner quality-v2, MoGe-2, Brush 1.1.0, contrato MCP actualizado) y evita auditar código ya reemplazado.
- **Consecuencias:** el prompt debe actualizarse (v0.7.1 → v0.9.0 y datos derivados) al integrar la auditoría. Algunos documentos internos siguen citando 0.7.1 como referencia de paridad de SfM (`docs/GENERATION_POLICY.md`); eso es historia del proyecto, no la base de este fork. No se reescribe historial.

## ADR-002 — Reutilizar el servidor MCP v1 existente; no crear otro

- **Contexto:** el prompt prohíbe duplicar el MCP existente y exige extenderlo con presets validados, no con comandos libres.
- **Opciones:** (a) MCP nuevo propio; (b) reutilizar `src-tauri/src/mcp/*` (rmcp + axum, Streamable HTTP en 127.0.0.1:39877) y añadir herramientas; (c) capa interna propia y MCP solo como adaptador.
- **Decisión:** (b) + (c): el MCP existente es el adaptador; la lógica de operaciones vive en Rust y se comparte con el Modo B (asistente integrado), de modo que Modo B no necesita el MCP encendido. Sin autenticación, solo loopback, apagado por defecto.
- **Consecuencias:** cada herramienta nueva exige esquema JSON, tests funcionales y de seguridad, y documentación en `docs/mcp-openreality3d.md` con el formato de `docs/mcp-v1.md`. No se exponen comandos de shell ni rutas arbitrarias.

## ADR-003 — Modo C determinista como núcleo; LLM opcional y validado

- **Contexto:** el prompt exige que el sistema funcione sin LLM (Modo C) y que el LLM (Modo A/B, OpenCode Go como proveedor principal) solo elija acciones de un catálogo cerrado con parámetros validados.
- **Opciones:** (a) agente basado en LLM desde el inicio; (b) política determinista + interfaz de proveedor abstracta con OpenCode Go por defecto y validación de esquema.
- **Decisión:** (b). El catálogo de acciones, la política determinista, las métricas locales y el registro `logs/agent-decisions.jsonl` son el núcleo. El proveedor de IA es una capa opcional (compatible OpenAI/tool calling) que propone acciones; si la respuesta no valida, decide la política. Sin clave/red, la app sigue en Modo C.
- **Consecuencias:** la Fase 4 se implementa primero en Modo C y se mide; el cliente OpenCode Go (User-Agent propio, `x-opencode-session`, control de cuota `/v1/usage`, 401/403 sin reintento, backoff solo 429/5xx) se añade después. Los IDs de modelo y niveles de razonamiento se leen de `/v1/models`, nunca se hardcodean.

## ADR-004 — Fase 1 sin hardware objetivo: verificación parcial y bloqueo documentado

- **Contexto:** la sesión corre en Windows 11 x64 (Intel UHD 770, 16 GB) y el criterio de cierre de Fase 1 exige que la app corra en el Mac mini M4 objetivo y genere un `final.ply`.
- **Opciones:** (a) declarar la fase cerrada con lo verificable en Windows; (b) declararla bloqueada y entregar plan exacto para el Mac; (c) intentar emular macOS.
- **Decisión:** (b). Se verifica todo lo posible en Windows (build frontend, 1007+8 tests, licencias, docs, scripts no-macOS, análisis estático Rust) y se marca explícitamente "no verificado en hardware objetivo" para Metal, OOOBrush macOS, MCP local con OpenCode y rendimiento. `baseline.json` queda sin mediciones reales hasta que el usuario ejecute los comandos en el Mac con su video de referencia.
- **Consecuencias:** no se fijan umbrales de calidad (p. ej. % mínimo de cámaras registradas) ni se promete rendimiento. La Fase 2 no empieza hasta el checkpoint y hasta disponer del Mac. Los datos de Windows no son comparables con el Mac y no se presentan como línea base.

## ADR-005 — Política de Git y publicación

- **Contexto:** el prompt pide `origin` = fork y `upstream` = ooolabdev/ooosplat, ramas por tipo de cambio y commits pequeños; no publicar sin autorización.
- **Opciones:** (a) crear fork y subir ahora; (b) trabajar local con `origin` apuntando al upstream y ramas locales; (c) reescribir el historial.
- **Decisión:** (b). No hay credenciales de GitHub ni autorización explícita para publicar; no se crea fork remoto ni se abren issues/PRs. `origin` queda como upstream (clon) y el trabajo vive en `feat/openreality3d`. Cuando el usuario autorice, se añadirá el fork como `origin` y el actual pasará a `upstream`, preservando el historial.
- **Consecuencias:** las contribuciones upstream se prepararán como ramas locales basadas en `upstream/main` cuando exista el fork. Nada de force-push ni reescritura del historial heredado.

## ADR-006 — Dependencias experimentales y licencias

- **Contexto:** el prompt clasifica proyectos complementarios (Brush/OOOBrush, COLMAP, COLMAP-Metal, SplatX, OpenSplat AGPL, LingBot-Map, VGGT-Long, Hierarchical 3D Gaussians con licencia de investigación) y prohíbe volver obligatoria una dependencia experimental sin verificar licencia (código y pesos), memoria/disco, macOS ARM64 y beneficio medido.
- **Opciones:** (a) adoptar OpenSplat/Metal o modelos grandes ya; (b) mantener OOOBrush + COLMAP fijados y tratar lo demás como referencia/experimento tras ADR y medición.
- **Decisión:** (b). Se mantiene el OOOBrush fijado por OOOSplat (v1.1.0 en 0.9.0). OpenSplat (AGPL-3.0) no se enlaza ni empaqueta; como mucho proceso externo instalado por el usuario y solo tras ADR específico. Hierarchical 3D Gaussians es solo referencia de ideas (licencia de investigación, sin uso comercial). MoGe-2 (nuevo en 0.9.0) requiere revisar licencia de pesos y runtime ONNX antes de distribuir.
- **Consecuencias:** cualquier adopción nueva necesita ADR con licencia verificada, consumo medido y comparación contra la línea base. Los pesos y modelos no se descargan sin aclarar su licencia.

## ADR-007 — Motores macOS sin lock: Fase 2 empieza construyéndolos

- **Contexto:** `engines/manifest.macos.json` de v0.9.0 declara `archiveSha256:null`, `integritySha256:null` y `buildStatus:"pending-first-build-and-hash-lock"`; el release `engines-macos-arm64-v0.3.0` devuelve 404. `setup:engines:macos` y `verify:engines:macos` fallan por diseño. La app oficial macOS sí se publica porque su CI construye los motores antes de empaquetar.
- **Opciones:** (a) depender del DMG oficial y no construir motores; (b) construir los motores macOS con `build:engines:macos` y lockear el `.tar.xz` con `OOOSPLAT_ENGINE_BUILD_VERIFY=1` + `OOOSPLAT_MACOS_ENGINE_ARCHIVE`; (c) sustituir COLMAP/Brush por builds propios sin lock.
- **Decisión:** (b). Es la única ruta reproducible desde código en macOS y la que usa el CI. El DMG oficial queda como atajo para medir la línea base antes de construir (Camino A del handoff).
- **Consecuencias:** la Fase 2 incluye construir y verificar FFmpeg 8.1.2 (fuente, LGPL), COLMAP Release CPU y OOOBrush, y registrar los hashes del archivo generado. Sin ese lock, cualquier build local no es reproducible ni verificable. Si el lock resulta útil, se prepara contribución upstream por separado (sin publicar sin autorización).

## ADR-008 — Puertas de cumplimiento antes de distribuir

- **Contexto:** la auditoría de licencias detectó tres huecos: (1) `TRADEMARK_POLICY.md` prohíbe usar la marca OOOSplat en versiones modificadas; (2) los pesos MoGe-2 son MIT y DINOv2-base Apache-2.0, pero el repo ONNX no declara licencia propia; (3) el aviso de CUDA EULA en el bundle es de 19 líneas, sin texto completo. Además FFmpeg LGPL exige avisos y oferta de fuente en distribución dinámica.
- **Opciones:** (a) distribuir ya con los avisos actuales; (b) tratar estas puertas como bloqueantes de release y resolverlas antes de publicar binarios.
- **Decisión:** (b). OpenReality3D puede desarrollar y probar localmente, pero **no publicar binarios** hasta: rebrandear (nombre/logo propios, sin marca OOOSplat), completar NOTICE/avisos y declarar modificaciones Apache-2.0; obtener revisión legal de MoGe-2/ONNX/DINOv2; completar el texto de la EULA CUDA si se redistribuye; y documentar la oferta de fuente LGPL de FFmpeg.
- **Consecuencias:** la Fase 7 (publicación) queda condicionada a estas puertas. Los binarios de prueba locales se etiquetan como no distribuibles. MoGe-2 se mantiene por defecto en el upstream, pero en OpenReality3D debe poder desactivarse (ya existe el toggle de geometría) hasta cerrar la revisión legal.

## ADR-009 — Evidencia separada por host y prohibición de mezclar métricas

- **Contexto:** la Fase 1 exige una línea base en el Mac mini M4, pero la sesión corre en Windows x64 con Intel UHD 770. Es fácil presentar tiempos de Windows como si fueran del objetivo.
- **Opciones:** (a) rellenar `baseline.json` con lo medido en Windows; (b) dejar `baseline.json` vacío hasta el Mac y registrar Windows solo como evidencia de que el pipeline arranca.
- **Decisión:** (b). `baseline.json` solo acepta mediciones del hardware objetivo y del video de referencia. Las mediciones de Windows se registran como `proxyMeasurements`/verificaciones con etiqueta `[real-engine]`/`[hardware-host]`, nunca como línea base ni como umbrales.
- **Consecuencias:** no se fijan umbrales de calidad (registro mínimo, PSNR, tiempos) hasta medir en el Mac. Cualquier comparación de rendimiento futura usará el mismo video, perfil y hardware.
