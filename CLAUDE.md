# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Krita AI Diffusion is a Python plugin for [Krita](https://krita.org/) that integrates generative AI (Stable Diffusion, Flux) using [ComfyUI](https://github.com/comfyanonymous/ComfyUI) as the backend. It enables inpainting, live painting, upscaling, and more directly within Krita.

**Critical constraint**: The plugin runs inside Krita's embedded Python environment, which only has access to the Python standard library and PyQt5. External dependencies cannot be used at runtime.

## Development Commands

```bash
# Install development dependencies
pip install -r requirements.txt

# Format code
ruff format

# Lint code
ruff check

# Type checking (uses stubs in scripts/typeshed for Krita API)
pyright

# Run all tests
pytest tests

# Run specific test file
pytest tests/test_client.py

# Run tests with verbose output
pytest tests -vs

# CI test flags
pytest tests -vs --ci           # Skip tests requiring external services
pytest tests/test_server.py -vs --test-install  # Test installer functionality
```

### Testing the Installer

Download minimal models for installer testing:

```bash
python scripts/download_models.py --minimal scripts/downloads
```

Run local file server for testing (maps HuggingFace/civit.ai to localhost):

```bash
python scripts/file_server.py
HOSTMAP=1 krita  # Run Krita with URL mapping
```

## Development Setup

1. Clone with submodules: `git submodule update --init` (required for debugpy and websockets)
2. Symlink `ai_diffusion/` and `ai_diffusion.desktop` to Krita's pykrita folder:
   - Linux: `~/.local/share/krita/pykrita/`
   - Windows: `%APPDATA%\krita\pykrita\`
3. Debug: VSCode "Attach to Krita" connects to debugpy on port 5678 (auto-started in dev mode)

## Architecture

### Core Components

- **`extension.py`**: Plugin entry point. Registers `AIToolsExtension`, the Docker widget, and keyboard actions. Initializes debugpy in dev mode.

- **`root.py`**: Singleton (`root`) that maintains all plugin state. Creates a `Model` for each open Krita document, manages `Server`, `Connection`, and `FileLibrary`.

- **`model.py`**: Per-document state including workspace mode, style, generation parameters, and job queue. Orchestrates image generation workflows.

- **`connection.py`**: Manages connection to ComfyUI backend. Emits signals for client messages and model changes.

- **`client.py`**: Abstract `Client` interface for backend communication.
  - `comfy_client.py`: Local/remote ComfyUI implementation
  - `cloud_client.py`: Cloud service implementation

- **`workflow.py`**: Translates high-level generation requests into ComfyUI workflow inputs.

- **`comfy_workflow.py`**: Builds ComfyUI node graphs from workflow inputs.

### UI Layer (`ai_diffusion/ui/`)

- **`diffusion.py`**: Main `ImageDiffusionWidget` Docker panel
- **`generation.py`**, **`live.py`**, **`upscale.py`**: Workspace-specific widgets
- **`settings.py`**: Settings dialog
- **`widget.py`**: Reusable UI components

### Data Flow

1. User interaction → `Model` (stores parameters)
2. `Model.generate()` → `workflow.py` (creates `WorkflowInput`)
3. `WorkflowInput` → `comfy_workflow.py` (builds node graph)
4. Node graph → `Connection` → ComfyUI server
5. Server response → `Connection.message_received` signal → `Model` (handles results)

## Code Style

- Uses `ruff` for formatting and linting (line length: 100)
- Type annotations where types can't be inferred
- No `ALL_CAPS` constants (only exception to PEP 8)
- Ignore rule: E741 (ambiguous variable names allowed)

## Testing Constraints

- UI tests: Not implemented (requires Krita environment)
- Krita API tests: Not possible outside Krita (no comprehensive mock)
- Some tests require a running ComfyUI server
- `test_image_transfer.py` is excluded from pyright

## Localization

Language files in `ai_diffusion/language/`. Use `new_language.json.template` to create new translations. Placeholders like `{placeholder}` must remain unmodified.

## Installing ControlNet Models

Models are defined in `ai_diffusion/presets/models.json`. Download optional ControlNets:

```bash
# Download all recommended ControlNets for SD1.5
python scripts/download_models.py ~/.local/share/krita/ai_diffusion/server --controlnet --sd15

# Or for Illustrious architecture
python scripts/download_models.py ~/.local/share/krita/ai_diffusion/server --controlnet --illu
```

### Manual Download (SD 1.5 ControlNets)

Download to `models/controlnet/` in your ComfyUI installation:

| Model | URL |
|-------|-----|
| Lineart | `https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/resolve/main/control_v11p_sd15_lineart_fp16.safetensors` |
| Scribble | `https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/resolve/main/control_lora_rank128_v11p_sd15_scribble_fp16.safetensors` |
| Soft Edge | `https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/resolve/main/control_v11p_sd15_softedge_fp16.safetensors` |
| Canny | `https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/resolve/main/control_v11p_sd15_canny_fp16.safetensors` |
| Depth | `https://huggingface.co/comfyanonymous/ControlNet-v1-1_fp16_safetensors/resolve/main/control_lora_rank128_v11f1p_sd15_depth_fp16.safetensors` |

### Preprocessor Models

Download to `custom_nodes/comfyui_controlnet_aux/ckpts/lllyasviel/Annotators/`:

- `sk_model.pth`, `sk_model2.pth` (Line Art)
- `table5_pidinet.pth` (Scribble)

### Model Detection

The plugin auto-detects models via pattern matching in `ai_diffusion/resources.py` (see `search_paths` dict ~line 659).
