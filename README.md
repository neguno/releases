# Neguno

**A hardware-aware, all-in-one local AI coding workbench for GGUF (`llama.cpp`), Apple Silicon MLX, Splash, and Strata — no Ollama or Docker required.**

Neguno pairs local multi-engine model inference with a unified coding workspace (**Neguno Nucleus**), conservative RAM/VRAM admission planning, FP16 / 8-bit (`q8_0`) / 4-bit (`q4_0`) KV cache controls, speculative decoding telemetry, and consolidated diff review with guarded undo.

---

## Why Neguno?

- **Four inference engines in one desktop app:**
  - **GGUF (`llama.cpp`)** — Apple Silicon Metal, Windows Vulkan/AVX2 CPU, Linux CPU/CUDA/Vulkan, plus compact sliding-window KV, MLA accounting, and automatic discrete GPU/RAM MoE splitting.
  - **MLX** — Native Apple Silicon (`mlx-lm` / `mlx-vlm`) execution with prefill memory modeling.
  - **Splash** *(optional, Apple Silicon M3+ / macOS 26.4+)* — DFlash2 speculative decoding.
  - **Strata** *(optional, macOS / Windows / Linux)* — Multi-tier GPU/RAM/SSD offloading for large MoE models.
- **Built-in coding workbench (Neguno Nucleus):** Project file explorer & CodeMirror editor, consolidated **Inspector** (*Agent Edits* Unified/Split diffs + Accept/Revert), interactive **Terminal** with Tab completion, and integrated **Web Browser** + headless SwiftShader WebGL verification (`preview_page`).
- **Memory & prompt-cache discipline:** Hardware-checked RAM/VRAM headroom before loading, static-first prompt ordering, single-sequence prefix reuse, bounded SHA-256 disk KV cache, 80% context renewal, and dynamic per-request output/thinking budgets.
- **Hardware & speculative telemetry:** Live **Session** vitals and SQLite benchmark recordings tracking TTFT, prompt prefill tok/s, decode tok/s, cache reuse %, peak RSS/physical footprint, and speculative acceptance rate / tokens-per-step.
- **Multimodal & local-first extras:** Vision support (`mmproj`, MLX-VLM, Splash, Strata), optional Apple Silicon local image generation (Z-Image Turbo), modular `/skill` workflows, keyless public web lookup/weather (opt-in), optional BYOK Cloud Planner, and a loopback `/v1` OpenAI-compatible API.

---

## Download (Public Beta — Unsigned Builds)

Download installers from [**Releases**](https://github.com/neguno/releases/releases).

> **Note on unsigned beta builds:** Current preview installers are unsigned/ad-hoc signed while we fund Apple Developer ID notarization (\$99/yr) and Windows EV signing. See below to open them on macOS and Windows.

### macOS (Apple Silicon)
1. Download `Neguno_<version>_aarch64-unsigned.dmg` and drag **Neguno.app** into **Applications**.
2. On first launch, macOS Gatekeeper may warn that the developer cannot be verified.
3. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway**, and confirm (or clear quarantine in Terminal: `xattr -dr com.apple.quarantine /Applications/Neguno.app`).

### Windows (x64)
1. Download and run `Neguno_<version>_x64-unsigned-setup.exe`.
2. If Windows Defender SmartScreen displays *"Windows protected your PC"*, click **More info → Run anyway**.

---

## Privacy & Security Boundaries

- **Loopback-only local server:** Inference, chat history, and benchmark telemetry remain on your machine.
- **Explicit network actions only:** Outbound traffic happens only for update checks, model downloads you confirm, opt-in Web tools (`web_search` / `fetch_url` / Open-Meteo weather), browser voice dictation, or optional BYOK Cloud Planner.
- **Terminal execution:** On macOS, agent `run_command` applies best-effort `sandbox-exec` filesystem restrictions (no network isolation); on Windows and Linux, terminal commands are **unsandboxed**. Use `Allow` terminal permissions only in trusted projects. See [SECURITY.md](SECURITY.md) for full details and private vulnerability reporting.

---

## Support Neguno

Neguno is an independent project. Sponsorships directly fund:
1. **Apple Developer ID notarization (\$99/yr)** — removes macOS Gatekeeper warnings on install.
2. **Windows EV code signing** — removes SmartScreen warnings.
3. **Dedicated test GPUs & automated release CI** — broader CUDA/Vulkan/Apple Silicon hardware verification.

---

## License & Third-Party Notices

- Neguno binaries are provided free for evaluation and personal/internal work under an All Rights Reserved End-User License Agreement — see [LICENSE](LICENSE).
- Bundled third-party open-source components and licenses (`llama.cpp`, `Tauri`, `CodeMirror`, `marked`, `DOMPurify`, `Inter`, `Geist Mono`, `CPython`, and Python dependencies) are documented in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) and [NOTICE](NOTICE).
- Model weights, Blender, Splash, and Strata are downloaded separately at user discretion under their own licenses.
