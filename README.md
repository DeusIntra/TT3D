# Text-to-3D project

Google Colab notebook for a standalone Python text-to-3D pipeline targeting Tesla T4.

## Sources

- `sources/Text_to_3D_v8_5_Pixal3D_T4.ipynb` — current v8.5 notebook.
- `sources/ComfyUI_Text_to_3D_v7.6.ipynb` — unchanged reference notebook.
- `sources/Text_to_3D_v8.5_TZ.md` — current technical specification and implementation status.
- `sources/Text_to_3D_v8.5_Documentation.md` — usage and architecture documentation.
- `sources/PixelArtistry_Qwen2.1_Turnaround_to_Pixal3D_Multiview_api.json` — original turnaround workflow reference.

The v8.5 runtime is standalone Python. It does not use a ComfyUI server, API, CLI, workflow runner, or custom nodes. `comfy-kitchen` is used only for the NoctQ INT8 linear kernel. Generated images and 3D artifacts are stored in Google Drive, not in this repository.

## Current status

- Stage 1: implemented.
- Stage 2: Pixal3D sampling completes; decoder upsampling still has an unresolved empty-sparse-coordinate failure.
- Stage 3: UniRig adapter is experimental and requires a separately prepared Python 3.11 environment.
