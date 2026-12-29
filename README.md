<h1 align="center">aligned-mesh-forge</h1>

<p align="center">
  <a href="https://github.com/Omiisama/aligned-mesh-forge"><img src="https://img.shields.io/github/stars/Omiisama/aligned-mesh-forge?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/Omiisama/aligned-mesh-forge/commits"><img src="https://img.shields.io/github/last-commit/Omiisama/aligned-mesh-forge" alt="Last commit"></a>
  <a href="https://github.com/Omiisama/aligned-mesh-forge/issues"><img src="https://img.shields.io/github/issues/Omiisama/aligned-mesh-forge" alt="Open issues"></a>
  <a href="https://github.com/Omiisama/aligned-mesh-forge"><img src="https://img.shields.io/github/languages/top/Omiisama/aligned-mesh-forge" alt="Top language: Python"></a>
</p>

<p align="center">
  Single-image 3D generation with surface-aligned PBR textures, mirrored from SUPRA-Tex.
</p>

## Table of Contents

- [About](#about)
- [What It Does](#what-it-does)
- [Features](#features)
- [Pretrained Models](#pretrained-models)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and Credits](#provenance-and-credits)

## About

`aligned-mesh-forge` is a GitHub repository that mirrors the Python project
[Supra-3D/SUPRA-Tex](https://github.com/Supra-3D/SUPRA-Tex), a 3D generation system
that produces textured, relightable assets with super-aligned textures. The code,
configuration files, and model-loading scripts in this repository follow the upstream
project's layout. This README describes that project as documented upstream; it does
not add features of its own.

## What It Does

SUPRA-Tex generates textured 3D assets from a single image while preserving details
such as lettering, patterns, and material boundaries. In the pipeline, the system:

1. Predicts PBR materials in the reference view.
2. Encodes those materials as surface-aligned 3D observations.
3. Completes unseen regions with an **Interleaved Flow Transformer**.

The output is a relightable GLB with base color, metallic, and roughness textures.

![Example SUPRA-Tex output](assets/supratex_fighter_preview.png)

## Features

| Capability | Description |
| --- | --- |
| Image-aligned textures | Uses visible surface observations to guide 3D material generation and keep input details. |
| Complete PBR assets | Generates materials for unseen surfaces and exports textures for rendering under new lighting. |
| Image-to-3D | Creates a textured asset from one input image. |
| Mesh texturing | Textures an existing mesh using matching camera and material observations. |
| Depth pre-filter | Default-on for single-view image-to-3D, intended to reduce texture leakage near occlusion boundaries. |
| Fast inference presets | Resolution-specific YAML presets under `configs/inference/` and `configs/service/`. |
| Background removal option | `--with-rmbg` prepares RMBG-2 for opaque RGB inputs; alpha-channel images do not need it. |

## Pretrained Models

The upstream project publishes its weights on Hugging Face.

| Model | Parameters | Purpose |
| --- | --- | --- |
| SUPRA-Tex 3D Completion | 2.1B | Completes unseen regions of the 3D asset. |
| SUPRA-Tex Material Adapter | 33.6M trainable | Predicts PBR materials in the reference view. |

The image-to-3D pipeline also uses Meta's DINOv3 model, which requires access approval
on its Hugging Face model page.

## Quick Start

```bash
git clone https://github.com/Omiisama/aligned-mesh-forge.git
cd aligned-mesh-forge
conda create -n supra-tex python=3.10 -y
conda activate supra-tex
python scripts/install_runtime.py --conda
hf auth login
python scripts/prepare_models.py
```

## Installation

### Requirements

- Linux with an NVIDIA GPU
- CUDA 12.4 toolkit, including `nvcc`
- Git and a C++ compiler
- Python 3.10 (installed through Conda in the steps above)

The installer creates a Python 3.10 Conda environment with PyTorch 2.6.0 and the native
CUDA extensions.

### Optional: FlashAttention

For faster attention, install FlashAttention:

- FlashAttention-2 on Ampere, Ada, or Hopper GPUs
- FlashAttention-3 on Hopper GPUs

Without it, inference uses PyTorch SDPA. Once installed, FlashAttention is selected
automatically.

### Tested Hardware

The full image-to-3D pipeline has been tested on an NVIDIA RTX 3090 (24 GB), where CPU
offload is enabled automatically.

### Alternative Setups

The upstream documentation covers `venv` setup, manual installation, and memory options
for other GPUs. Those guides live in the upstream repository's `docs/` folder and are not
part of this mirror's tracked files.

## Usage

### 1. Prepare the models

Log in to Hugging Face and download the models into `ckpts/ready`:

```bash
hf auth login
python scripts/prepare_models.py
```

To reuse an existing Hugging Face hub cache instead of downloading again, point the script
at the hub cache (`HF_HUB_CACHE`, not `HF_HOME`):

```bash
python scripts/prepare_models.py --cache-dir ~/.cache/huggingface/hub
```

`ckpts/ready` then links to that cache, so keep the cache in place.

### 2. Optional: background removal

For opaque RGB inputs, prepare RMBG-2. It also requires access approval on Hugging Face.

```bash
python scripts/prepare_models.py --with-rmbg
```

To avoid RMBG-2, the upstream README points to the public BiRefNet model as an alternative.

### Input and output

- **Input:** a single image. Images with a foreground alpha channel do not need RMBG-2.
- **Mesh texturing:** an existing mesh plus matching camera and material observations.
- **Output:** a relightable GLB with base color, metallic, and roughness textures.

## Configuration

Preset files are stored under `configs/`:

| Path | Contents |
| --- | --- |
| `configs/inference/` | Inference presets: `sprint_512.yml`, `sprint_1024.yml`, `sprint_g512_m1024.yml`. |
| `configs/service/` | Resident-service presets by resolution, with `_faces500k` variants and `profiles.yml`. |
| `configs/pipeline.json` | Pipeline configuration. |
| `configs/inference_model.json` | Inference model configuration. |
| `configs/partial_normalization.json` | Partial normalization configuration. |

The upstream README notes that its default Colab notebooks use faster presets, so their
results can differ from the full pipeline.

## Project Structure

```text
aligned-mesh-forge/
├── app.py              # Application entry point in the upstream tree
├── assets/             # Example images, previews, and an example pitcher_plant asset
├── configs/            # Inference, service, and pipeline configuration files
├── deployment/         # Vendored runtime code: geometry, MoGe, NAF, Qwen, CUDA voxel extensions
├── AGENTS.md           # Agent guidance for working in this repository
├── LICENSE             # Source code license
├── MODEL_LICENSE       # Model weights license
└── THIRD_PARTY_NOTICES.md
```

The `deployment/` tree contains the largest share of tracked files: it bundles the
geometry pipeline (`pixal3d`), the MoGe and NAF runtimes, a Qwen-based material model, and
precompiled voxel extension binaries.

## Development

Clone the repository and set up the environment as shown in [Installation](#installation).
Then, inside the activated `supra-tex` environment, prepare the models:

```bash
conda activate supra-tex
python scripts/prepare_models.py
```

Agents and contributors should read [AGENTS.md](AGENTS.md) before changing the code.

Dependency notes for the vendored runtime are in
[deployment/docs/DEPENDENCIES.md](deployment/docs/DEPENDENCIES.md).

## Contributing

Contributions are welcome through the standard GitHub workflow:

```bash
git clone https://github.com/Omiisama/aligned-mesh-forge.git
cd aligned-mesh-forge
git checkout -b my-change
# edit files, then:
git add -A
git commit -m "Describe your change"
git push -u origin my-change
```

Then open a pull request on GitHub. Describe what changed and how you tested it.

## License

- **Source code:** MIT, as stated in [LICENSE](LICENSE).
- **Model weights:** see [MODEL_LICENSE](MODEL_LICENSE).
- **Third-party components:** see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the
  license files under `deployment/`.

## Provenance and Credits

This repository mirrors the upstream project **SUPRA-Tex** by Supra-3D
(`Supra-3D/SUPRA-Tex`). The SUPRA-Tex research and code are the work of its authors,
who are credited in the upstream README. The upstream project was accepted to ICLR 2027.

The git history of this repository has been re-authored to its current owner,
Omiisama. Commits here do not reflect the upstream author history.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Omiisama/aligned-mesh-forge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Omiisama/aligned-mesh-forge star, fork and clone history" src="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Omiisama/aligned-mesh-forge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Omiisama/aligned-mesh-forge sponsor" src="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Omiisama/aligned-mesh-forge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
