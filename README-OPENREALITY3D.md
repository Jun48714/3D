# 3D — OpenReality3D (Fase 1)

Este repositorio contiene el fork de trabajo de **OpenReality3D** sobre
[OOOSplat](https://github.com/ooolabdev/ooosplat), más la **auditoría y planificación de la Fase 1**.

- **Base auditada:** OOOSplat tag `0.9.0` = `a4aa6c73839439f8239caee8fc1cbf86a178a878` (2026-11-30).
- **Contenido de esta rama:** historial upstream completo + commit de documentación de Fase 1.
- **Estado:** Fase 1 auditada y verificada parcialmente en Windows x64 (proxy). La línea base real y la
  Fase 2 (Apple Silicon/Metal) están pendientes del Mac mini M4 y del video de referencia del usuario.
- **No hay código de agente/IA implementado todavía** (Modos A/B/C son trabajo de fases posteriores).
- **No es una distribución de OOOSplat**: la marca y los créditos pertenecen al upstream; ver
  `TRADEMARK_POLICY.md` y `NOTICE`. Licencia del código: Apache-2.0.

## Documentación de Fase 1

| Documento | Contenido |
|---|---|
| [docs/openreality3d/MASTER_PLAN.md](docs/openreality3d/MASTER_PLAN.md) | **Plan maestro completo**: visión, arquitectura, qué hay, qué falta por fases y criterios de cierre |
| [docs/openreality3d/AUDIT.md](docs/openreality3d/AUDIT.md) | Arquitectura real, reutilización, huecos, riesgos y licencias |
| [docs/openreality3d/PROGRESS.md](docs/openreality3d/PROGRESS.md) | Entorno, verificado, pendiente y bloqueos |
| [docs/openreality3d/DECISIONS.md](docs/openreality3d/DECISIONS.md) | ADR-001…009 (base 0.9.0, MCP, Modo C, licencias, Git…) |
| [docs/openreality3d/MAC_HANDOFF.md](docs/openreality3d/MAC_HANDOFF.md) | Comandos exactos para el Mac mini M4 y datos a devolver |
| [docs/openreality3d/baseline.json](docs/openreality3d/baseline.json) | Esquema de línea base (sin mediciones reales todavía) |
| [docs/openreality3d/evidence/windows-cli/](docs/openreality3d/evidence/windows-cli/) | Evidencia `[real-engine]` de la CLI en Windows |
| [docs/openreality3d/audit/](docs/openreality3d/audit/) | Auditorías detalladas por rebanada |

## Reproducir en Windows (host de auditoría)

```powershell
git clone https://github.com/Jun48714/3D.git
cd 3D
npm ci
npm test          # 1007 tests + 8 diagnostics
npm run build
npm run verify:licenses
npm run verify:docs
```

Para el pipeline con motores reales en Windows: `npm run setup:engines:windows`,
`npm run verify:engines:windows` y usar la CLI `splatstudio` como se documenta en
`docs/openreality3d/evidence/windows-cli/README.md`.

## Qué NO se subió

Por límites de GitHub (100 MB por archivo) y para no inflar el repositorio: instaladores (`.exe`/`.dmg`),
motores empaquetados (`engines/`), `node_modules/`, `target/`, binarios de la app instalada y capturas
personales del usuario. Todo eso se regenera con los scripts del repo; los modelos/licencias se obtienen
de sus fuentes fijadas.
