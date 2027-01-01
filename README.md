# Text-to-3D project

Google Colab notebook for a ComfyUI-based text-to-3D pipeline targeting Tesla T4.

## Development direction

The active Hunyuan3D development branch is `feature/hunyuan3d-comfyui`; the ComfyUI/Pixal3D baseline is preserved in `main`.

- **v7.6** is the known-working implementation reference for ComfyUI installation, CLI/API execution, output handling, and stage behavior.
- **v8.x layout** is the UI/organization reference: prompt and user settings at the top, grouped service functions in collapsible cells, and stage launch cells at the bottom.
- The standalone Python experiments in v8.5/v9.0 are historical references only. Their unfinished reconstruction and rigging paths are not treated as working implementations.

## Planned architecture

The notebook controls ComfyUI; all generation, image preparation, 3D reconstruction, and rigging are intended to execute as separate ComfyUI workflows.

```text
workflows/
  01_front.json
  02_views.json
  03_reconstruction.json
  04_rig.json
```

Each workflow represents one user-level action. The notebook loads the committed API workflow as-is and supplies only documented inputs (for example prompt, source image, seed, and output prefix). It does not construct or rewrite workflow graphs at runtime.

Workflow synchronization uses Git and file hashes: unchanged local workflow files are reused; changed files are replaced; deleted repository files are removed from the local workflow copy.

## Sources

- `sources/ComfyUI_Text_to_3D_v7.6.ipynb` — known-working ComfyUI reference.
- `sources/ComfyUI_Text_to_3D_v9_1.ipynb` — ComfyUI/Pixal3D baseline merged into `main`.
- `sources/ComfyUI_Text_to_3D_v9_3_Hunyuan3D.ipynb` — Hunyuan3D-2mv branch notebook v9.3 with optional per-view detail prompts; runtime validation pending.
- `sources/Text_to_3D_v9_0_Hunyuan3D_T4.ipynb` — historical reference for Hunyuan3D-2mv parameters; the current branch runs Hunyuan through native ComfyUI nodes.
- `sources/Text_to_3D_v8.5_TZ.md` — updated technical requirements.
- `sources/Text_to_3D_v8.5_Documentation.md` — updated user and architecture documentation.
- `ROADMAP.md` — implementation stages and acceptance criteria.

## Status

Requirements and architecture migration are committed. Front, Views and Rig workflows are retained from the ComfyUI baseline. Reconstruction is replaced with native ComfyUI Hunyuan3D-2mv and outputs an untextured GLB. Runtime validation on Colab/T4 is still pending. The Rig workflow uses native ComfyUI-SkinTokens and outputs rigged GLB.
