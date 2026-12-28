# Atomic ComfyUI workflows

All committed workflow files use ComfyUI API prompt JSON. The notebook loads them as static graphs and substitutes only the input fields documented in `manifest.json`.

| File | User action | Status |
|---|---|---|
| `01_front.json` | Generate normalized Front from text | Draft created; runtime test pending |
| `01_front_i2i.json` | Generate normalized Front from one uploaded reference image | Qwen Image 2.1 reference-image conditioning; runtime test pending |
| `02_views.json` | Generate one selected view | Draft created; runtime test pending |
| `03_reconstruction.json` | Reconstruct an untextured 3D mesh from four images with Hunyuan3D-2mv | Official ComfyUI core graph adapted to API format; runtime test pending |
| `04_rig.json` | Rig reconstructed mesh | SkinTokens API draft; outputs GLB; runtime test pending |

The Views workflow is reused for Left, Back, and Right; the notebook supplies the source Front, view-specific prompt, seed, and output prefix. The reconstruction graph consumes four saved images through four LoadImage nodes, without executing image generation again.

## Hunyuan3D-2mv reconstruction

The reconstruction workflow is based on the official ComfyUI **HY 3D 2.0 MV** template and uses native ComfyUI nodes: `ImageOnlyCheckpointLoader`, `CLIPVisionEncode`, `Hunyuan3Dv2ConditioningMultiView`, `EmptyLatentHunyuan3Dv2`, `VAEDecodeHunyuan3D`, `VoxelToMesh`, and `SaveGLB`.

Model checkpoint:

- Repository: [Comfy-Org/hunyuan3D_2.0_repackaged](https://huggingface.co/Comfy-Org/hunyuan3D_2.0_repackaged)
- File: `split_files/hunyuan3d-dit-v2-mv_fp16.safetensors` (~4.59 GB)
- Destination: `ComfyUI/models/checkpoints/hunyuan3d-dit-v2-mv_fp16.safetensors`

The native Hunyuan3D-2mv ComfyUI workflow currently generates geometry only. It outputs an untextured GLB; the Pixal3D/Trellis texture, UV and PBR-baking stages are not part of this branch's reconstruction graph. No additional custom node pack is required for Hunyuan3D.

## Rig workflow

The rig draft uses [ComfyUI-SkinTokens](https://github.com/Aero-Ex/ComfyUI-SkinTokens), pinned to commit `c02e93548cc39fd09e5156e551d171b62e9c225f`. It takes the reconstruction GLB and writes a rigged GLB directly. Existing materials and textures are preserved when present. The native node pack does not require Blender, flash-attn, transformers or diffusers. Its checkpoint is `skintokens_int8_convrot.safetensors` from [Aero-Ex/ComfyUI-SkinToken](https://huggingface.co/Aero-Ex/ComfyUI-SkinToken).

## Compatibility

All four workflows target ComfyUI API prompt JSON. Node-class availability is checked by the notebook before submission. No workflow has yet been executed on the target Colab/T4 runtime.

## Status rules

A JSON file is not considered working until it is submitted to the target ComfyUI runtime and its output file is validated. See `manifest.json` for the status and declared inputs of each workflow.

## Image-to-image Front

When `RUN_MODE="i2i"`, the notebook requests one PNG/JPG/JPEG image in an early upload cell and runs `01_front_i2i.json` instead of `01_front.json`. The workflow uses the same Qwen Image 2.1 diffusion model, text encoder and VAE as text-to-image. The source image connects to the documented `TextEncodeQwenImage21.image_1` reference input and its returned latent is sampled. Left, Back, Right, Hunyuan3D-2mv reconstruction and Rig remain unchanged.
