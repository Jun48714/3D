# Plan maestro — OpenReality3D

Documento único de intención, alcance, estado real y hoja de ruta por fases.
Última actualización: 2026-11-30 · Repo: https://github.com/Jun48714/3D · Base: OOOSplat v0.9.0 (`a4aa6c7`).

> **Resumen en 10 líneas:** queremos una plataforma open source que convierta videos y fotos
> (iPhone, celular, dron) en escenarios 3D fotorrealistas (Gaussian Splatting) **sin que el usuario
> sepa de fotogrametría**: la app analiza el material, elige parámetros, ejecuta, evalúa, se recupera
> de errores dentro de límites y muestra el resultado. Todo local, sin CUDA obligatoria, optimizado
> para un Mac mini M4 de 16 GB. El agente de IA elige entre un catálogo cerrado de acciones; sin IA
> (Modo C) la app debe funcionar igual con una política determinista. La base ya existe (OOOSplat 0.9.0);
> falta la capa de decisión/agente, la evaluación real, la velocidad medida, el español, los segmentos
> urbanos y el cierre en hardware Apple Silicon. Este documento cuenta exactamente qué hay, qué falta,
> en qué orden y cómo se decide que una fase está terminada.

---

## 1. Qué se quiere construir (la visión)

### 1.1 Producto final

**OpenReality3D** es una aplicación de escritorio open source (fork de OOOSplat, Apache-2.0) que:

1. Recibe **video y fotografías** de cámaras convencionales, celulares y drones.
2. **Analiza** el material localmente (metadatos, nitidez, movimiento, exposición, cobertura).
3. **Decide** parámetros y estrategia de reconstrucción de forma automática.
4. **Ejecuta** el pipeline: FFmpeg → COLMAP (SfM) → OOOBrush (Gaussian Splatting).
5. **Evalúa** el resultado con métricas reales y detecta zonas faltantes.
6. **Se recupera** de errores con reintentos acotados y registrados.
7. **Presenta** el entorno 3D (visor, edición, exportación).
8. **Explica** qué salió bien, qué falta y cómo volver a capturar.

El usuario solo aporta el material. No pega comandos, no elige flags de CLI, no configura COLMAP.
Todo el procesamiento ocurre en su equipo: nada de subir medios a la nube.

### 1.2 Principios innegociables

| Principio | Qué significa en la práctica |
|---|---|
| **Fidelidad al mundo real** | Si una zona no se capturó, se reporta como faltante; **no se inventa**. Los priors de geometría (MoGe-2) son ayuda, no verdad, y deben poder desactivarse. |
| **Local-first y privacidad** | Medios, modelos y logs se quedan en el equipo. Al proveedor de IA solo van métricas y logs sanitizados; imágenes solo con autorización explícita. |
| **Funciona sin IA** | Modo C determinista obligatorio para el MVP. Si no hay clave, red o cuota, la reconstrucción sigue. El LLM propone; la política valida. |
| **Catálogo cerrado de acciones** | El agente nunca ejecuta comandos libres ni escribe flags. Elige acciones con parámetros validados. |
| **Apple Silicon primero** | Mac mini M4, 16 GB, Metal. Sin CUDA obligatoria, sin Docker, sin GPU externa. |
| **Un solo motor pesado a la vez** | Presupuestos de memoria/disco y velocidad ganada reduciendo trabajo, no saturando la GPU. |
| **Open source y compatible** | Apache-2.0, licencias de terceros preservadas, sin enlazar AGPL, sin usar la marca OOOSplat. |
| **Honestidad de resultados** | Nada se declara validado sin comando, entorno y evidencia. "Compila" no es "funciona". |

### 1.3 Tipos de escena (orden de prioridad)

1. **Objetos y productos** (MVP).
2. **Habitaciones, viviendas y oficinas** (MVP).
3. **Vehículos estacionados y fachadas** (MVP ampliado).
4. **Calles cortas, parques y terrenos** (post-MVP).
5. **Barrios y entornos urbanos extensos** (Fase 6, por segmentos).

### 1.4 Usuarios

- **Creador/particular:** quiere un splat de su cuarto u objeto sin aprender fotogrametría.
- **Profesional de inmobiliaria/arquitectura/diseño:** necesita resultados rápidos y repetibles.
- **Investigador/desarrollador:** quiere un pipeline local y extensible, con métricas y datos.
- **Agente de IA local (OpenCode):** opera la app por MCP para automatizar tareas.

### 1.5 Fuera de alcance (por decisión)

- Ciudades completas dentro de 16 GB: solo por segmentos y demostrado con pruebas.
- Generación de malla editable (OBJ/GLB/FBX) como parte del MVP: requiere etapa separada opcional.
- Reconstrucción densa PatchMatch en macOS: requiere CUDA; no disponible.
- Subida de medios a servicios externos para reconstruir.
- Enlazar o empaquetar OpenSplat (AGPL) o código con licencia de investigación.
- Rellenar zonas no capturadas con contenido inventado.

---

## 2. Cómo funciona (arquitectura objetivo)

```
┌────────────────────────────── Aplicación de escritorio (Tauri 2) ──────────────────────────────┐
│  UI React 19 + PlayCanvas                          Backend Rust + Tokio                        │
│  ─ importar / preflight / tareas / progreso       ─ TaskService (una tarea pesada a la vez)    │
│  ─ visor / edición / exportación                  ─ pipeline work order + reanudación           │
│  ─ Ajustes → IA, MCP, hardware                    ─ motores FFmpeg / COLMAP / OOOBrush          │
│  ─ chat Modo B (futuro)                           ─ evaluación + decisión (futuro)             │
└───────────────▲────────────────────────────▲──────────────────────────▲───────────────────────┘
                │ IPC Tauri                  │ MCP local (127.0.0.1)    │ capa de operaciones
                │                            │                          │ (compartida)
        ┌───────┴────────┐          ┌────────┴─────────┐        ┌────────┴─────────┐
        │ Modo C         │          │ Modo A           │        │ Modo B           │
        │ determinista   │          │ OpenCode + MCP   │        │ asistente in-app │
        │ sin LLM        │          │ (mismo Mac)      │        │ OpenCode Go      │
        └────────────────┘          └──────────────────┘        └──────────────────┘
```

### 2.1 Pipeline real (ya existe en 0.9.0)

```
materiales → admisión/preguntas → preflight (ffprobe, plan de frames, GPU)
→ PrepareInputs   FFmpeg extrae frames (+ máscaras Alpha, panoramas, VFR, rotación)
→ ExtractFeatures COLMAP SIFT (CPU o CUDA; resolución 1200/1600/3200)
→ MatchImages     sequential (video, overlap 10 + loop detection) o exhaustive (fotos)
→ Reconstruct     Mapper incremental + BA Ceres/Caspar; validación de modelo
→ Reconcile       Bridge/backfill si registro < 80 %; fallback SfM acotado
→ PrepareTraining resolución, splat budget, MoGe-2 depth/normal opcional
→ Train           OOOBrush 8k/15k/30k steps; retry OOM único al 80 %
→ Publish         transacción crash-safe → final.ply
→ (futuro) Evaluate → reporte de calidad/cobertura → recomendación de recaptura
```

### 2.2 Tres modos de operación

| Modo | Qué es | Estado |
|---|---|---|
| **C — determinista** | Reglas + métricas locales, sin LLM. Es el obligatorio del MVP y el fallback. | No existe como capa; el work order actual es fijo |
| **A — agente externo** | OpenCode corriendo en el mismo Mac, conectado al MCP de la app. | El MCP existe (14 tools); falta configurar y cerrar el ciclo |
| **B — asistente integrado** | Chat/agente dentro de la app con OpenCode Go; misma capa de operaciones que el MCP y nunca más permisos que él. Modo por defecto si hay clave. | No existe: ni UI, ni proveedor, ni bucle |

### 2.3 Ciclo del agente

`OBSERVAR → ANALIZAR → PLANIFICAR → EJECUTAR → VERIFICAR → CORREGIR → FINALIZAR`

Cada vuelta deja un registro auditable en `<proyecto>/logs/agent-decisions.jsonl` con evidencia,
acción, parámetros, intento y resultado.

### 2.4 Proveedor de IA

- **OpenCode Go** como proveedor principal (API compatible OpenAI + tool calling).
- Roles: `decision` (DeepSeek V4.1 Flash, razonamiento máximo disponible), `rapido` (resúmenes/traducción),
  `chat` (asistente).
- IDs de modelo desde `GET /v1/models` (nunca hardcodeados); niveles de razonamiento desde metadatos;
  cuota desde `/v1/usage`; `User-Agent` propio y `x-opencode-session` estable; backoff solo 429/5xx;
  401/403 sin reintento; Modo C si falla.
- Interfaz de proveedor abstracta para poder añadir otro proveedor sin reescribir el agente.

---

## 3. Qué existe hoy (base OOOSplat 0.9.0) — resumen honesto

Auditoría completa en [AUDIT.md](AUDIT.md). Resumen por capacidad:

| Capacidad | Estado | Evidencia/nota |
|---|---|---|
| Importación multi-fuente (video/fotos/panorama) | ✅ | Copia a carpeta autorizada, originales intactos |
| Análisis de metadatos (duración, FPS, VFR, rotación, códec, pix_fmt, alpha) | ✅ parcial | No lee HDR/bit depth/color |
| Plan de frames por calidad (6/8/12 fps, mín. 30) | ✅ | **Uniforme**, no por movimiento/nitidez/duplicados |
| SfM COLMAP incremental + matcher por tipo | ✅ | CPU en macOS; sin GLOMAP/global |
| Métricas de registro y puntos 3D | ✅ | Sin error de reproyección persistido |
| Entrenamiento OOOBrush + splat budget | ✅ | Sin checkpoints intra-training |
| Publicación `final.ply` transaccional | ✅ | Crash-safe, 5 fases |
| Recuperación/resume/continue | ✅ parcial | Fallback SfM, 1 retry OOM, 4 intentos mapper; sin decision log |
| MCP local (14 tools) | ✅ | Loopback, Host/Origin, sin auth, apagado por defecto |
| Visor/edición/export (PLY/SPZ/SOG/MP4/HTML) | ✅ | Sin fullscreen/screenshots/LOD/comparación A/B |
| i18n | 🟡 | Solo zh-CN/en; backend en chino traducido con regex |
| Evaluación PSNR/SSIM held-out | ❌ | Solo se parsea del log de Brush; no se persiste ni bloquea |
| Selección inteligente de frames | ❌ | PR abierto #48 |
| Mapper global/GLOMAP | ❌ | PR abierto #46 |
| Tuning Brush por perfil | ❌ | PR abierto #47 |
| Política determinista Modo C | ❌ | 0 código |
| Catálogo de acciones + decision log | ❌ | 0 código |
| Proveedor IA / chat / OpenCode Go | ❌ | 0 código |
| Presupuestos de RAM/disco antes de etapa | ❌ | Solo observabilidad |
| Cobertura por zona + recaptura dirigida | ❌ | Reshoot existe por proyecto completo |
| Segmentos urbanos / merge / Sim(3) | ❌ | 0 código |
| Español | ❌ | 0 claves es |
| Motores macOS lockeados | ❌ | Manifest con hashes nulos; release 404 |

**Verificado en la sesión de auditoría (Windows, proxy):** `npm ci/build`, 1007 tests + 8 diagnostics,
`verify:licenses`, `verify:docs`, motores Windows instalados/verificados, release oficial instalado,
CLI `splatstudio health/probe/plan/extract/generate --inspect` OK y pipeline real fallando correctamente
en SfM con 4 intentos. **No verificado en hardware objetivo:** Metal, macOS, entrenamiento real, métricas
de calidad, rendimiento. Detalle en [PROGRESS.md](PROGRESS.md) y `evidence/windows-cli/`.

---

## 4. Qué falta — lista completa por fase

Leyenda de esfuerzo: **S** (días), **M** (1–2 semanas), **L** (2–4 semanas), **XL** (1–2 meses),
siempre orientativo y dependiente de validación.

### Fase 1 — Auditoría y línea base (estado: 🟡 casi cerrada)
- [x] Auditoría de arquitectura, reutilización, huecos, riesgos y licencias.
- [x] Build/tests/licencias/docs + motores y CLI real en Windows (proxy).
- [x] Esquema de `baseline.json`, ADRs, handoff del Mac.
- [ ] **Baseline real en Mac mini M4 con el video de referencia** (bloqueada por hardware y video).
- [ ] Umbrales de calidad iniciales derivados de esa baseline.
- **Cierre:** la app original corre en el Mac y genera `final.ply`; o bloqueo documentado (hoy es el caso).

### Fase 2 — Compatibilidad Apple Silicon (estado: ⬜, bloqueada por Mac)
- [ ] **Construir y lockear motores macOS** (`build:engines:macos` + `OOOSPLAT_ENGINE_BUILD_VERIFY=1`
      + `OOOSPLAT_MACOS_ENGINE_ARCHIVE`). Hoy `setup/verify:engines:macos` fallan por diseño. **M**
- [ ] Build reproducible desde cero (deps Homebrew fijadas, Rust 1.100, Python 3.11). **M**
- [ ] Confirmar Metal en OOOBrush (logs/Instruments) y CPU fallback de COLMAP/MoGe-2. **S/M**
- [ ] `npm test`, `cargo test`, `cargo clippy` verdes en macOS. **S**
- [ ] Abrir la app sin firmar sin desactivar Gatekeeper global. **S**
- **Cierre:** build reproducible documentado + evidencia de Metal + tests verdes.

### Fase 3 — Integración MCP / Modo A (estado: ⬜)
- [ ] Configurar OpenCode en el Mac con `http://127.0.0.1:39877/mcp`. **S**
- [ ] Ciclo real: crear, supervisar, cancelar, reanudar y exportar una tarea con el video de referencia. **M**
- [ ] Registrar la sesión y sus resultados. **S**
- **Cierre:** OpenCode completa el ciclo real y queda registrado.

### Fase 4 — Velocidad + Modo C + Modo B (estado: ⬜)
**Velocidad (sección 10.0 del prompt), todo medido contra baseline:**
- [ ] Selección inteligente de frames (calidad + redundancia + movimiento). **L** · candidato PR #48
- [ ] Matching secuencial para video (ya existe) y exhaustivo solo para fotos; revisar reglas. **S**
- [ ] Resolución SfM reducida y configurable por preset validado. **M**
- [ ] Mapper global/GLOMAP con `view_graph_calibrator` cuando sea viable; medir vs incremental. **L** · candidato PR #46
- [ ] Dos pasadas: preview Fast → decisión de Detailed. **M**
- [ ] Presupuesto de entrenamiento por hardware + "Modo silencioso". **M**
- [ ] Poses ARKit/Nerfstudio (experimental; no en urban sin refinar). **L** · investigación
- [ ] Guía de captura antes de grabar. **S**

**Modo C (núcleo):**
- [ ] Catálogo cerrado de acciones con JSON Schema y validación. **L**
- [ ] Política determinista (reglas + métricas) que envuelve el work order. **L**
- [ ] Análisis local de frames (laplaciano, hash perceptual, flujo óptico, histogramas). **M**
- [ ] Clasificación de escena (objeto/interior/exterior/recorrido) con heurísticas. **M**
- [ ] Evaluación de registro/reproyección/componentes + interpretación de logs. **M**
- [ ] Control de recursos (RAM/disco/GPU) antes de cada etapa. **M**
- [ ] Recuperación limitada (máx. 3 intentos/etapa, sin repetir estrategia). **M**
- [ ] `agent-decisions.jsonl` append-only con evidencia. **S**

**Modo B (asistente integrado):**
- [ ] Cliente OpenCode Go (models/usage, User-Agent propio, sesión estable, errores, cuota, tope de gasto). **M**
- [ ] Ajustes → IA: modelo por rol, razonamiento, temperatura, timeout, max tokens, "Probar conexión". **M**
- [ ] Bucle de agente con tool calling y validación de esquema; Modo C si falla. **L**
- [ ] Chat in-app (streaming, historial, cancelación, contexto del proyecto). **L**
- [ ] Los 5 puntos de control de la sección 8.4 (pre-plan, post-COLMAP, eventos de entrenamiento, reporte final, chat). **M**
- [ ] i18n español (904 claves + mensajes de backend estructurados, no regex). **M/L**
- **Cierre:** el video de referencia se procesa más rápido que la baseline sin bajar el % de cámaras;
  los casos de error de la §18.2 producen recuperación/mensaje esperado con y sin API; DeepSeek V4.1 Flash
  completa una reconstrucción real tomando las decisiones de la §8.4.

### Fase 5 — Evaluación automática (estado: ⬜)
- [ ] Split held-out de vistas en la preparación de datos. **M**
- [ ] PSNR/SSIM reales sobre held-out; LPIPS opcional evaluando memoria. **M/L**
- [ ] Persistir métricas por run + comparación de configuraciones. **M**
- [ ] Cobertura de vistas (poses + nube dispersa) y mapa de zonas faltantes. **L**
- [ ] Recomendaciones de recaptura concretas por zona ("falta el lado norte, recorre a 2 m"). **M**
- [ ] Reporte de calidad final para el usuario (ES/EN) y gate de publicación. **M**
- **Cierre:** reporte con métricas reales para el video de referencia + recomendaciones verificables.

### Fase 6 — Urban Reconstruction (estado: ⬜, post-MVP)
- [ ] Segmentación automática del recorrido con solape suficiente. **L**
- [ ] Reconstrucción por segmento y reanudación independiente. **L**
- [ ] Identificación de regiones compartidas entre segmentos. **M**
- [ ] Alineación geométrica con Sim(3) cuando la escala sea ambigua. **L**
- [ ] Optimización global de poses, cierre de bucles y corrección de deriva. **XL**
- [ ] GPS opcional (solo con permiso; dato personal, nunca al LLM). **M**
- [ ] `segments.json` versionado (id, fuentes, transformación, escala métrica/relativa, vecinos, estado, artefactos). **M**
- [ ] Fusión, gestión espacial, LOD y visualización progresiva. **XL**
- **Cierre:** habitación → edificio → calle corta, en ese orden, con estabilidad demostrada en cada paso.

### Fase 7 — Optimización y publicación (estado: ⬜)
- [ ] Rendimiento contra baseline (antes/después por etapa). **M**
- [ ] Corrección de regresiones y deuda (doble ejecutor legacy/moderno, god objects). **L**
- [ ] Rebranding (nombre/logo propios, sin marca OOOSplat) y textos de licencia. **M**
- [ ] Puertas legales: MoGe-2/ONNX/DINOv2, EULA CUDA completa, oferta de fuente LGPL. **M (legal)**
- [ ] SBOM, attestations y Dependabot; Actions por SHA. **M**
- [ ] Documentación de usuario y de contribución; releases firmadas/notarizadas si aplica. **L**
- [ ] Contribuciones upstream pequeñas preparadas (no enviadas sin autorización). **M**
- **Cierre:** release reproducible, documentación completa, licencias en orden, sin regresiones.

---

## 5. Hoja de ruta y dependencias

```
Fase 1 (auditoría) ──✅ documentación
      │
      ├── necesita Mac + video ──► Fase 1 cierre (baseline real)
      │                                   │
      ▼                                   ▼
Fase 2 (Apple Silicon: motores lock, Metal, build, tests)
      │
      ▼
Fase 3 (Modo A: OpenCode + MCP ciclo real)
      │
      ▼
Fase 4 (velocidad + Modo C + Modo B/OpenCode Go + ES)
      │
      ├──────────────► Fase 5 (evaluación + recaptura)
      │                        │
      ▼                        ▼
Fase 6 (urban por segmentos) ◄── requiere Fase 5 para validar cobertura/calidad
      │
      ▼
Fase 7 (optimización, licencias, publicación)
```

Reglas de orden:
- No se empieza una fase sin cerrar la anterior (o documentar su bloqueo).
- Fase 2 y el cierre de Fase 1 requieren el **Mac mini M4** y el **video de referencia**.
- Fase 4 no se mide sin baseline (Fase 1) y sin app funcionando en el Mac (Fase 2).
- Fase 6 no se intenta hasta que Fase 5 pueda decir qué zonas faltan.
- La publicación (Fase 7) está bloqueada por las puertas legales de [DECISIONS.md](DECISIONS.md) ADR-008.

---

## 6. Qué falta ahora mismo (próximas acciones concretas)

| # | Acción | Quién | Bloquea |
|---|---|---|---|
| 1 | Ejecutar [MAC_HANDOFF.md](MAC_HANDOFF.md) §2 o §3 en el Mac mini M4 | Usuario | Fase 1/2 |
| 2 | Grabar y entregar el video de referencia (iPhone, habitación, 30–60 s, paralaje) | Usuario | Baseline y todas las comparaciones |
| 3 | Decidir si se crea fork/publicación definitiva y si se instala VS Build Tools + Windows SDK en el host Windows | Usuario | Verificación Rust local (opcional) |
| 4 | Revisión legal de MoGe-2/ONNX/DINOv2 y de la EULA CUDA | Usuario/proyecto | Publicación (Fase 7) |
| 5 | Confirmar el nombre provisional OpenReality3D (búsqueda de marcas completa) | Usuario | Rebranding |
| 6 | Construir y lockear motores macOS | Agente (con Mac) | Fase 2 |
| 7 | Implementar Modo C (catálogo + política + decision log) | Agente | Fase 4 |
| 8 | Implementar evaluación held-out | Agente | Fase 5 |

**Nada de esto se puede hacer bien sin el Mac y el video.** Mientras tanto, en Windows se puede avanzar
en el catálogo de acciones, la política Modo C, el cliente OpenCode Go y la UI (tests de frontend ya verdes).

---

## 7. Criterios de aceptación del MVP

El MVP (Fases 1–5) está terminado cuando:

- [ ] Importa un video local sin modificar el original.
- [ ] Lo procesa con el pipeline existente (FFmpeg → COLMAP → OOOBrush).
- [ ] Genera un Gaussian Splat válido (`final.ply` verificable).
- [ ] Se explora en el visor y se exporta en al menos PLY/SPZ/SOG/HTML.
- [ ] El agente consulta y supervisa tareas reales (MCP v1 y/o Modo B).
- [ ] Existe una política de recuperación verificable con `agent-decisions.jsonl`.
- [ ] Funciona sin conexión a la API (Modo C completo).
- [ ] Las claves están protegidas y no se filtran en logs.
- [ ] Se conservan licencias, créditos y avisos de terceros.
- [ ] Hay baseline medida en el Mac y umbrales derivados de ella.
- [ ] Están documentadas las limitaciones y las pruebas realmente ejecutadas, con etiqueta
      `[sim]` / `[real-engine]` / `[hardware]`.
- [ ] Español e inglés funcionan en la UI y en los mensajes del backend.

La reconstrucción urbana extensa (Fase 6) **no** bloquea el MVP.

---

## 8. Cómo se mide el éxito

| Métrica | Dónde se mide | Umbral |
|---|---|---|
| % de cámaras registradas | COLMAP/validator | Se fija tras baseline; no antes |
| Error de reproyección medio | COLMAP (hay que persistirlo) | Se fija tras baseline |
| PSNR / SSIM held-out | Fase 5 | Se fija tras baseline |
| Tiempo por etapa (import/análisis/frames/SfM/training/export) | logs + baseline.json | Mejorar vs baseline, sin bajar registro |
| Pico de memoria / presión | memory_pressure/vm_stat | No provocar swap severo en 16 GB |
| Tamaño de salida | final.ply | Informativo |
| Tasa de recuperación | agent-decisions.jsonl | Casos §18.2 con resultado esperado |
| Cobertura de vistas | Fase 5 | Zonas faltantes reportadas, no rellenadas |

Toda comparación usa **el mismo video, el mismo perfil y el mismo hardware**. Los datos de Windows
no son comparables con el Mac y nunca se presentan como baseline (ADR-009).

---

## 9. Riesgos principales y mitigación

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Motores macOS sin lock (hoy) | Bloquea Fase 2 | Construir+lockear; ADR-007 |
| M4 16 GB se queda sin memoria (issue #52) | Crashes/swap | Presupuestos RAM/disco, modo silencioso, medir presión |
| COLMAP CPU es el cuello de botella en macOS | Lentitud | Menos frames, SfM a menor resolución, matcher secuencial, GLOMAP medido |
| MoGe-2 inventa geometría | Fidelidad | Beta, toggle, evaluación, documentar límites |
| Sin evaluación real | No se puede decir "bueno" | Fase 5 antes de prometer calidad |
| MCP sin auth / consentimiento no ejecutable | Seguridad | Loopback, apagado por defecto, consentimiento en código |
| Licencias (MoGe-2, CUDA) y marca OOOSplat | No se puede publicar | Puertas legales ADR-008 |
| Complejidad del runner (12k líneas, doble ejecutor) | Deuda y bugs | Refactor incremental, tests, no reescribir todo |
| Segmentos urbanos subestimados | Fase 6 falla | Orden habitación→edificio→calle; criterios medibles |
| Dependencia de un proveedor de IA | Bloqueo | Modo C obligatorio, interfaz abstracta, offline |

---

## 10. Decisiones ya tomadas (ver ADRs)

- **ADR-001:** base 0.9.0 (no 0.7.1).
- **ADR-002:** reutilizar el MCP existente; capa de operaciones compartida.
- **ADR-003:** Modo C determinista como núcleo; LLM opcional validado.
- **ADR-004/009:** Fase 1 sin hardware objetivo; métricas separadas por host.
- **ADR-005:** Git local sin publicar hasta autorización (ya autorizado el push a este repo).
- **ADR-006:** OOOBrush fijado; no AGPL; experimentos solo tras ADR y medición.
- **ADR-007:** Fase 2 empieza construyendo/lockeando motores macOS.
- **ADR-008:** puertas de licencias/marca antes de distribuir.

Decisiones pendientes del usuario: video de referencia, ejecución en el Mac, revisión legal, nombre definitivo,
y si se quiere fork/publicación formal.

---

## 11. Glosario rápido

- **Gaussian Splatting:** representación 3D de puntos gaussianos que se renderiza fotorrealista.
- **SfM (Structure from Motion):** estimar poses de cámara y nube dispersa desde imágenes (COLMAP).
- **BA (Bundle Adjustment):** optimización conjunta de poses y puntos.
- **MCP:** Model Context Protocol; aquí, servidor local que permite a un agente operar la app.
- **Modo A/B/C:** agente externo / asistente integrado / determinista.
- **Sim(3):** transformación de similitud (rotación + traslación + escala); clave en urban.
- **GLOMAP:** mapper global; alternativa más rápida al incremental en algunos casos.
- **Held-out:** vistas reservadas, no usadas en entrenamiento, para medir calidad real.
- **Splat budget:** número máximo de gaussianas por presupuesto de memoria/calidad.
- **Decision log:** registro append-only de cada decisión del agente con evidencia.

---

## 12. Enlaces

- [AUDIT.md](AUDIT.md) — auditoría técnica completa.
- [PROGRESS.md](PROGRESS.md) — estado verificado, pendiente y bloqueos.
- [DECISIONS.md](DECISIONS.md) — ADR-001…009.
- [MAC_HANDOFF.md](MAC_HANDOFF.md) — comandos para el Mac mini M4.
- [baseline.json](baseline.json) — esquema de métricas (sin mediciones reales aún).
- [audit/](audit/) — auditorías por rebanada.
- [evidence/windows-cli/](evidence/windows-cli/) — evidencia de la CLI real en Windows.
- Repo del fork: https://github.com/Jun48714/3D
