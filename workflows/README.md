# Atomic ComfyUI workflows

All committed workflow files use ComfyUI API prompt JSON. The notebook loads them as static graphs and substitutes only the input fields documented in `manifest.json`.

| File | User action | Status |
|---|---|---|
| `01_front.json` | Generate normalized Front | Draft created; runtime test pending |
| `02_views.json` | Generate one selected view | Draft created; runtime test pending |
| `03_reconstruction.json` | Reconstruct 3D from four images | Draft created; runtime test pending |
| `04_rig.json` | Rig reconstructed mesh | SkinTokens API draft; outputs GLB; runtime test pending |

The Views workflow is reused for Left, Back, and Right; the notebook supplies the source Front, view-specific prompt, seed, and output prefix. The reconstruction graph consumes four saved images through four LoadImage nodes, without executing image generation again.

## Rig workflow

The rig draft uses [ComfyUI-SkinTokens](https://github.com/Aero-Ex/ComfyUI-SkinTokens), pinned to commit `c02e93548cc39fd09e5156e551d171b62e9c225f`. It takes the reconstruction GLB and writes a rigged GLB directly. The native node pack does not require Blender, flash-attn, transformers or diffusers. Its checkpoint is `skintokens_int8_convrot.safetensors` from [Aero-Ex/ComfyUI-SkinToken](https://huggingface.co/Aero-Ex/ComfyUI-SkinToken).

## Compatibility

All four workflows target ComfyUI API prompt JSON. Node-class availability is checked by the notebook before submission. No workflow has yet been executed on the target Colab/T4 runtime.

## Status rules

A JSON file is not considered working until it is submitted to the target ComfyUI runtime and its output file is validated. See `manifest.json` for the status and declared inputs of each workflow.
