# Krita AI Diffusion Plugin

This project is a Python plugin for [Krita](https://krita.org/) that integrates generative AI capabilities (Stable Diffusion, Flux) using [ComfyUI](https://github.com/comfyanonymous/ComfyUI) as the backend. It allows for inpainting, live painting, upscaling, and more directly within Krita.

## Project Overview

*   **Type:** Krita Python Plugin (PyQt5 based UI).
*   **Core Logic:** `ai_diffusion/` contains the plugin source code.
*   **Backend:** Connects to a local or remote ComfyUI instance.
*   **Documentation:** Astro-based site located in `docs/`.

## Directory Structure

*   **`ai_diffusion/`**: The main Python package for the plugin.
    *   `extension.py`: Entry point. Defines `AIToolsExtension`, registers the Docker widget and actions. Handles `debugpy` initialization.
    *   `ui/`: Contains the Qt-based UI widgets (`ImageDiffusionWidget`, etc.).
    *   `client.py` / `server.py`: Manages connection to the ComfyUI backend.
    *   `language/`: Localization files (`.json`).
*   **`scripts/`**: Helper scripts for packaging, testing, and translation.
    *   `download_models.py`: Helper to download models for testing.
    *   `typeshed/`: Type stubs for Krita API (used by `pyright`).
*   **`tests/`**: Pytest test suite.
*   **`docs/`**: Documentation source code (Astro project).

## Development Setup

The plugin runs inside Krita's embedded Python environment.

1.  **Clone & Init:**
    ```bash
    git clone ...
    git submodule update --init  # Important for debugpy and websockets
    ```

2.  **Install (Development):**
    Create a symlink from the `ai_diffusion` folder to Krita's `pykrita` resources folder.
    *   **Linux:** `~/.local/share/krita/pykrita/`
    *   **Windows:** `%APPDATA%\krita\pykrita\`
    *   Also symlink `ai_diffusion.desktop` to the same folder.

3.  **Debugging:**
    The plugin includes `debugpy`.
    *   VSCode: Use the provided `.vscode/launch.json` ("Attach" configuration) to connect to the running Krita instance on port 5678.
    *   Breakpoints: You can also use `import debugpy; debugpy.breakpoint()` in the code.

## Development Commands

### Python Environment
Ensure you have dependencies installed for development tools:
```bash
pip install -r requirements.txt
```

### Linting & Formatting
The project uses `ruff` for both linting and formatting.
```bash
# Format code
ruff format

# Check for linting errors
ruff check
```

### Type Checking
Uses `pyright` with stubs in `scripts/typeshed`.
```bash
pyright
```

### Testing
Tests are run with `pytest`.
```bash
# Run all tests
pytest tests

# Run specific test
pytest tests/test_client.py
```
*Note: Some tests require a running ComfyUI server. UI tests are generally not implemented.*

### Test Helpers
To download minimal models for testing the installer/server:
```bash
python scripts/download_models.py --minimal scripts/downloads
```

## Build & Release
*   **Dependencies:** `pyproject.toml` defines build tool configuration.
*   **Release:** See `.github/workflows` for CI/CD details.
