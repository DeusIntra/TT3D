# Atomic ComfyUI workflows

All committed workflow files use ComfyUI API prompt JSON. The notebook loads them as static graphs and substitutes only the input fields documented in `manifest.json`.

| File | User action | Status |
|---|---|---|
| `01_front.json` | Generate normalized Front | Draft created; runtime test pending |
| `02_views.json` | Generate one selected view | Draft created; runtime test pending |
| `03_reconstruction.json` | Reconstruct 3D from four images | Draft created; runtime test pending |
| `04_rig.json` | Rig reconstructed mesh | Draft created; runtime test pending |

The Views workflow is reused for Left, Back, and Right; the notebook supplies the source Front, view-specific prompt, seed, and output prefix. The reconstruction graph consumes four saved images through four LoadImage nodes, without executing image generation again.

## Compatibility

The rig draft is based on the public ComfyUI-UniRig node pack and its `unirig_humanoid` example. The node pack is not yet installed or tested on the target Colab/T4 runtime. Its example exports FBX; final GLB export remains unresolved.

## Status rules

A JSON file is not considered working until it is submitted to the target ComfyUI runtime and its output file is validated. See `manifest.json` for the status and declared inputs of each workflow.
