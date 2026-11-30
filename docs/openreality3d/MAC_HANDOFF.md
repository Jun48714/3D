# MAC HANDOFF — ejecución en el Mac mini M4 (hardware objetivo)

Este documento existe porque la sesión de auditoría corrió en **Windows 11 x64 con Intel UHD 770**,
no en el Mac mini M4. Todo lo que sigue debe ejecutarse **en el Mac objetivo** para cerrar la Fase 1
(línea base real) y preparar la Fase 2 (compatibilidad Apple Silicon).

> Reglas: no desactivar Gatekeeper a nivel de sistema (solo `xattr` sobre esa app). No subir material del
> usuario a ningún servicio. El MCP de la app solo escucha en loopback y está apagado por defecto.

> **Hallazgo importante de la auditoría:** en v0.9.0 los motores de macOS **no están lockeados**.
> `engines/manifest.macos.json` tiene `archiveSha256:null`, `integritySha256:null` y
> `buildStatus:"pending-first-build-and-hash-lock"`; el release `engines-macos-arm64-v0.3.0` no existe (404).
> Por eso **`npm run setup:engines:macos` y `npm run verify:engines:macos` fallan por diseño** hasta que
> alguien construya y lockee los motores. La ruta real es `npm run build:engines:macos` + exports
> `OOOSPLAT_ENGINE_BUILD_VERIFY=1` y `OOOSPLAT_MACOS_ENGINE_ARCHIVE`.

## 0. Datos que debes devolver

Copia la salida de cada bloque. Sin esto no se puede completar `baseline.json` ni comparar contra el hardware objetivo.

```bash
sw_vers
uname -a
uname -m
sysctl -n machdep.cpu.brand_string
sysctl -n hw.memsize
system_profiler SPDisplaysDataType | sed -n '1,40p'
df -h /
node --version; npm --version; python --version; rustc -V; cargo -V; git --version
```

Del repo (Camino B): `git rev-parse HEAD` debe ser `a4aa6c73839439f8239caee8fc1cbf86a178a878`
(`git checkout 0.9.0`), y hay que devolver exit codes y tails de `build:engines:macos`,
`verify:engines:macos`, `verify:licenses`, `verify:colmap-lock`, `test:inference-bundle` y del build Tauri.

## 1. Video de referencia (imprescindible)

Graba con tu iPhone **una habitación**, 30–60 s, recorrido lento alrededor del espacio, buena luz,
sin giros bruscos, empezando y terminando en el mismo punto. Copia el archivo al Mac, fuera del repo.
Anota: modelo de iPhone, HEVC/HDR, resolución y FPS si los conoces. El video de referencia debe tener
**paralaje real** (no un patrón sintético): de él salen todas las comparaciones.

Casos sintéticos para errores (con el FFmpeg incluido; no requieren material real):

```bash
# ajusta ENG a la ruta que muestre la app en Ajustes → Motores
ENG="$HOME/Library/Application Support/ooosplat/engines"
FF="$ENG/ffmpeg/ffmpeg"
mkdir -p ~/or3d-test && cd ~/or3d-test
"$FF" -y -f lavfi -i testsrc2=size=1280x720:rate=30 -t 8 -c:v mpeg4 -q:v 3 valid.mp4
"$FF" -y -f lavfi -i color=c=gray:size=1280x720:rate=30 -t 8 -c:v mpeg4 static.mp4
"$FF" -y -f lavfi -i testsrc2=size=640x360:rate=30 -t 0.5 -c:v mpeg4 short.mp4
head -c 200000 valid.mp4 > corrupt.mp4
```

## 2. Camino A (rápido, recomendado para la línea base): app oficial 0.9.0

El `.dmg` oficial incluye los motores ya construidos por CI; sirve para medir sin compilar.
Es Alpha y no está firmado ni notarizado.

```bash
cd ~/Downloads
curl -L -O https://github.com/ooolabdev/ooosplat/releases/download/0.9.0/OOOSplat-0.9.0-arm64-macos.dmg
shasum -a 256 OOOSplat-0.9.0-arm64-macos.dmg
hdiutil attach OOOSplat-0.9.0-arm64-macos.dmg
cp -R "/Volumes/OOOSplat/OOOSplat.app" /Applications/
hdiutil detach "/Volumes/OOOSplat"
xattr -dr com.apple.quarantine /Applications/OOOSplat.app
open /Applications/OOOSplat.app
```

Si Gatekeeper la bloquea: `xattr -dr com.apple.quarantine` **o** Ajustes del Sistema → Privacidad y
Seguridad → "Abrir igualmente" (macOS 15 no permite clic-derecho). **No** ejecutes `spctl --master-disable`.

Configura una carpeta de proyectos fuera del repo (p. ej. `~/OpenReality3D/projects`) y:
1. Importa el video de referencia.
2. Ejecuta **Fast**, luego **Balanced**, luego **Detailed**, de uno en uno (una tarea pesada a la vez).
3. Anota tiempo por etapa, % de cámaras registradas, error de reproyección, tamaño de `final.ply` y pico de memoria.
4. Guarda capturas del progreso y del resultado.

### Medición de memoria (otra terminal, mientras corre)

```bash
while true; do
  date -u +%H:%M:%S
  memory_pressure | tail -n 2
  vm_stat | grep -E 'Pages free|Pages active|Pages wired|Swapouts|Swapins'
  sleep 5
done | tee ~/or3d-test/memory-samples.txt
```

### Qué devolver por perfil

```json
{
  "profile": "fast|balanced|high",
  "video": "ruta y sha256 del video",
  "wallTimeSeconds": null,
  "stageTimesSeconds": {"import": null, "analysis": null, "frames": null, "sfm": null, "training": null, "export": null},
  "peakMemoryMB": null,
  "finalPlyBytes": null,
  "registeredCameras": null,
  "totalCameras": null,
  "registrationPct": null,
  "meanReprojectionErrorPx": null,
  "psnr": null,
  "ssim": null,
  "notes": ""
}
```

Los nulos se quedan nulos: no se inventan. Si la app no expone una métrica, se documenta como no disponible.

## 3. Camino B (build desde cero, para Fase 2)

Requisitos: macOS 15+, Apple Silicon, Xcode CLT, Homebrew, Node ≥22.12 (CI usa 24), Rust 1.100.0
(lo fija `rust-toolchain.toml`), Python 3.11 y ~20 GB libres.

```bash
# A. Prerrequisitos
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
brew install node python@3.11
mkdir -p ~/.local/bin
ln -sf "$(brew --prefix python@3.11)/bin/python3.11" ~/.local/bin/python
export PATH="$HOME/.local/bin:$PATH"; python --version   # los scripts invocan "python"
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
source "$HOME/.cargo/env"; rustc -V                  # esperado 1.100.0

# B. Repo
cd ~ && git clone https://github.com/ooolabdev/ooosplat.git && cd ooosplat
git checkout 0.9.0 && git rev-parse HEAD             # esperado a4aa6c7...
npm ci

# C. Dependencias de build Homebrew fijadas
bash scripts/setup-macos-build-deps.sh

# D. Motores macOS: FFmpeg 8.1.2 desde fuente + Brush + COLMAP Release CPU
npm run build:engines:macos                          # 10-30 min
export OOOSPLAT_ENGINE_BUILD_VERIFY=1
export OOOSPLAT_MACOS_ENGINE_ARCHIVE="$PWD/dist-engines/ooosplat-engines-macos-arm64-v0.3.0.tar.xz"
shasum -a 256 "$OOOSPLAT_MACOS_ENGINE_ARCHIVE"

# E. Verificación (los exports son obligatorios: no hay lock en manifest.macos.json)
npm run verify:engines:macos
npm run verify:licenses
npm run verify:colmap-lock
npm run test:inference-bundle                        # requiere python 3.11

# F. Build de la app
npm run build
APPLE_SIGNING_IDENTITY="-" npm run tauri -- build --bundles app,dmg
open src-tauri/target/release/bundle/macos/OOOSplat.app
```

Alternativa si falla el bundle de inferencia: `npm run build:local` (firma ad-hoc, sin bundle de
inferencia; usar depth/normal assistance desactivado).

Verificaciones de calidad del código en el Mac:

```bash
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
npm run verify:docs
```

### Pipeline de referencia headless (para medir sin UI)

```bash
BIN=./src-tauri/target/release/splatstudio
$BIN health > ~/ooosplat-health.json; echo "health=$?"
$BIN probe ~/ooosplat-samples/ref.mp4
$BIN plan ~/ooosplat-samples/ref.mp4 --quality fast
$BIN generate ~/ooosplat-samples/ref.mp4 --quality fast \
  --projects-root ~/ooosplat-projects 2> ~/generate.log | tee ~/generate.json
find ~/ooosplat-projects -name final.ply -exec ls -l {} \;
```

Confirma Metal en OOOBrush (Fase 2): ejecuta una tarea pequeña y revisa los logs de
`<proyecto>/logs/` (línea de inicialización del backend); opcionalmente con Instruments (Metal System Trace)
o `log stream --predicate 'process == "brush_app"'`. Adjunta la evidencia.

## 4. MCP y OpenCode (Fase 3, no ahora)

Ajustes → MCP → activar, puerto 39877, y en el **mismo Mac** configurar OpenCode con
`http://127.0.0.1:39877/mcp`. Un agente en la nube no puede alcanzarlo. No exponer fuera de loopback.

## 5. Registro de resultados

Pega las mediciones en `docs/openreality3d/baseline.json` (sustituye los `null`, cambia `status` a
`measured`) o envíalas para integrarlas. Adjunta logs del proyecto; si contienen rutas personales,
recorta el nombre de usuario.
