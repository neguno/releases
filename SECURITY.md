# Security Policy

## Supported Versions & Architecture

Neguno runs local model inference, file tools, terminal commands, and a loopback web UI/API on the user's own machine.

### Security Model & Boundaries
- **Loopback-only HTTP server:** `chat_server.py` and the `/v1` OpenAI-compatible API (`openai_api.py`) bind exclusively to `127.0.0.1` and validate request `Origin` headers. Do not expose the server directly on `0.0.0.0` or through a public reverse proxy.
- **No silent phone-home:** Local chat history (`chats.json`) and benchmark metrics (`benchmarks.sqlite3`) remain on the local disk. Outbound requests occur only when explicitly triggered (update checks, model/dependency downloads after confirmation, Web tools when enabled, browser voice dictation, or optional BYOK Cloud Planner when Web is `Allow`).
- **Project-confined file tools:** Agent file tools require an open project root, reject outside-project and symlink paths, enforce a 1 MiB UTF-8 file limit (`MAX_FILE_BYTES`), use atomic writes (`write_text_atomic`), and respect per-capability permissions (`read`, `write`, `delete`, `command`, `web`).
- **Terminal command boundaries (`run_command`):**
  - **macOS:** Uses best-effort `sandbox-exec` filesystem restrictions (`terminal_sandbox.py`), confining writes to the opened project root, temp directories, and `/dev`, while blocking reads/writes of sensitive credential paths—**with no network confinement**.
  - **Windows & Linux:** Terminal commands are **unsandboxed** and run under the server user's OS privileges. Never rely on `run_command` for network isolation, and only enable automatic terminal approval for trusted projects and models.
- **Web tool SSRF protections:** `fetch_url` (`web_tools.py`) blocks private, loopback, link-local, reserved, and cloud-metadata IP ranges, rejects nonstandard ports and credentials in URLs, refuses redirects (`Allow` redirects require separate inspection), pins validated DNS resolutions, verifies HTTPS certificates, and caps response size (512 KiB) and timeout (15s).
- **Browser preview (`preview_page`):** Blocks access to Neguno's own UI origin and protected workspace/credential files, capturing rendered output via headless Chromium/Playwright.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via GitHub Security Advisories on our public releases repository:
- https://github.com/neguno/releases/security/advisories/new

Include reproduction steps, affected platform (macOS/Windows/Linux and source vs desktop build), and potential impact. We will acknowledge reports promptly and coordinate a fix before public disclosure.
