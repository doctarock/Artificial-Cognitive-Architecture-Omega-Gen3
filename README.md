# Artificial Cognitive Architecture — Omega Gen3

A different kind of LLM, evolved.

Omega is a cognitive architecture (Global Workspace + ACT-R + SOAR +
predictive processing) that runs as a long-lived daemon, with language
models only filling the gaps the architecture itself cannot. This
repository ships **compiled builds only**: the `omega-acad` server and the
Omega Mind Map client. No source code is included.

The previous generation, with source, is at
[Artificial-Cognitive-Architecture-Omega-Gen2](https://github.com/doctarock/Artificial-Cognitive-Architecture-Omega-Gen2).

## Download

Grab the files from the [latest release](../../releases/latest):

| File | Contents |
|---|---|
| `omega-gen3-windows-x64.zip` | server (`omega-acad.exe`) + client + `start.bat` |
| `omega-viz-linux-x86_64.zip` | Mind Map client for Linux |
| `omega-viz-macos.zip` | Mind Map client for macOS (unsigned) |

The server is currently built for Windows x64 only.

## Run (Windows)

1. Unzip `omega-gen3-windows-x64.zip` anywhere.
2. Optional: copy `server\.env.example` to `server\.env` and point it at
   your own model servers (any Ollama- or OpenAI-compatible endpoint).
3. Double-click `start.bat`. It starts the server in its own window, then
   opens the client.

With no `.env` at all, the server still starts: it creates a fresh local
database (`server\omega.sqlite3`), listens on `127.0.0.1:8787`, and uses
built-in fallbacks (a deterministic embedding stub and a placeholder
deliberate-tier reply) so you can see it come up before wiring in any
models.

The client connects to `http://127.0.0.1:8787`, so run it on the same
machine as the server.

### Ports

| Port | Bound to | Purpose |
|---|---|---|
| 8787 (`OMEGA_API_PORT`) | `127.0.0.1` | HTTP + WebSocket API the client uses |
| 8788 (`OMEGA_MCP_PORT`) | `OMEGA_MCP_HOST`, default `0.0.0.0` | MCP surface for other agents on your network |

Set `OMEGA_MCP_HOST=127.0.0.1` in `.env` if you don't want the MCP surface
reachable from other machines.

## Optional: entailment judge model

The server can run a small local cross-encoder as a shadow entailment judge.
It is not bundled (it is ~284 MB). To enable it, download these files from
the public [`cross-encoder/nli-deberta-v3-xsmall`](https://huggingface.co/cross-encoder/nli-deberta-v3-xsmall)
repository on Hugging Face:

```text
config.json
tokenizer.json
onnx/model.onnx   -> save as model.onnx
```

and place them in `server\models\nli-deberta-v3-xsmall\`. The server loads
it automatically when the folder is present; set
`OMEGA_NLI_MODEL_DIR=off` to disable it, or point that variable at another
folder.

## Your data

Everything Omega learns lives in the SQLite database next to the server
(`OMEGA_DB_PATH`). It is yours and stays on your machine; nothing is sent
anywhere except to the model endpoints you configure yourself.
