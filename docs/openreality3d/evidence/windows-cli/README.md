# Evidencia de verificación — CLI real en Windows (proxy)

Fecha: 2026-11-30. Host: Windows 11 Pro x64 (build 10.0.26200), 16 GB RAM, Intel UHD Graphics 770
(sin NVIDIA/CUDA/Metal), Node 24.22, Rust 1.100.0. **No es el Mac mini M4 objetivo.**

Se instaló el release oficial `OOOSplat-0.9.0-x64-windows.exe` (642.8 MB, sha256 en
`installer-sha256.txt`) en una carpeta aislada y se ejecutó la CLI `splatstudio.exe` con los
motores empaquetados (FFmpeg 8.1.3, COLMAP 4.2.1 con fallback CPU, OOOBrush ooo-v1.1.0,
MoGe-2 ViT-B Normal ONNX).

## Archivos

| Archivo | Qué es |
|---|---|
| `health.json` | Salida de `splatstudio health`: motores y modelo de geometría |
| `probe.json` | Metadatos del video sintético de prueba (8 s, 1280×720, 30 fps, MPEG-4) |
| `plan-fast.json` | Plan de frames Fast a 1 fps (muestreo uniforme) |
| `generate-inspect.json` | Preflight de `generate --inspect`: política v8, GPU Intel UHD 770, plan estimado |
| `generate-failure-summary.json` | Resumen del proyecto tras el fallo real de SfM (4 intentos de Mapper) |
| `installer-sha256.txt` | SHA-256 del instalador oficial usado |

## Comandos ejecutados

```powershell
# motores reales verificados
npm run setup:engines:windows
npm run verify:engines:windows
node scripts/smoke-ffmpeg-windows.mjs

# instalación aislada del release oficial y CLI real
# (ruta local omitida; motor en <instalación>/engines)
splatstudio.exe --engine-dir <instalación>/engines health
splatstudio.exe --engine-dir <instalación>/engines probe  synthetic.mp4
splatstudio.exe --engine-dir <instalación>/engines plan   --quality fast --frame-sampling-fps 1 synthetic.mp4
splatstudio.exe --engine-dir <instalación>/engines generate --quality fast --frame-sampling-fps 1 --inspect --projects-root <proyectos> synthetic.mp4
splatstudio.exe --engine-dir <instalación>/engines generate --quality fast --frame-sampling-fps 1 --geometry-assistance false --auto-retry false --projects-root <proyectos> synthetic.mp4
```

## Resultado del pipeline real

El video sintético (patrón `testsrc2`) no tiene paralaje: COLMAP no puede crear un modelo disperso.
El pipeline mostró el comportamiento esperado de recuperación acotada: extracción FFmpeg, features,
matching, 4 intentos de Mapper (inicial + 3 reintentos) y fallo con `Failed to create any sparse model`
en 28.8 s. **No es una prueba de calidad ni de entrenamiento**; sí de que el pipeline real arranca,
usa los motores empaquetados y clasifica el fallo. Ver `generate-failure-summary.json`.

## Resumen de verificaciones del host

| Comando | Resultado |
|---|---|
| `npm ci` | OK (173 paquetes) |
| `npm run build` | OK |
| `npm test` | OK: 90 archivos / 1007 tests + 8 diagnostics |
| `npm run verify:licenses` | OK |
| `npm run verify:docs` | OK (35 Markdown) |
| `npm run test:engine-scripts` | Falla por dependencia de `/bin/bash` en tests macOS (bash resuelve a WSL; usar Git Bash/`OOOSPLAT_TEST_BASH`) |
| `cargo check` | Bloqueado: falta Windows SDK/linker MSVC en el host |
| `npm run setup:engines:windows` + `verify:engines:windows` | OK (11 archivos con hash) |
| `smoke-ffmpeg-windows.mjs` | OK |

Las métricas de línea base (tiempos, memoria, % de cámaras, PSNR/SSIM) **no** se midieron aquí:
requieren el Mac mini M4 objetivo y un video real con paralaje. Ver `MAC_HANDOFF.md` y `baseline.json`.
