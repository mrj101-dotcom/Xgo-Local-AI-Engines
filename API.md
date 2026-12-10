# Garland Local AI Engines — API Guide

**Version: 1.3.0 — December 2026**

This guide itself makes **one** live connection, and only when you
start it: the My setup page calls Ollama on your own computer at
`http://localhost:11434`. Everything else in the file works with no
API. The APIs below are the correct real APIs for going live with
the engines it explains. A buyer supplies their own hardware, model,
and key. No key is included here, and no connection is made to any
other server.

## Ollama — local, OpenAI-compatible

- Base URL (local): `http://localhost:11434`
- API — real Ollama endpoints, used by the My setup page:
  - `GET /api/tags` — lists the models installed on your computer.
    This is what "Check my setup" calls. Response shape:
    `{"models": [{"name": "llama3.2:latest", "size": 0, ...}]}`.
    If Ollama is not running, the request fails and the page says
    so — it never invents a model list.
  - `POST /api/generate` — generate a completion from a model.
    Body: `{"model": "llama3.2", "prompt": "Hello", "stream": false}`.
    Needs a model that is already pulled.
  - `POST /api/chat` — chat completions, Ollama's own format.
  - OpenAI-compatible: `POST /v1/chat/completions` at the same base
    URL, so OpenAI-compatible tools can use Ollama without a key.
- Auth: none, locally. It only listens on your own computer unless
  you deliberately expose it — do not expose it to the internet.
- Buyer needs: Ollama installed from ollama.com, Ollama running
  (`ollama serve` if it is not already running), and a model pulled,
  e.g. `ollama pull llama3.2`, then `ollama run llama3.2`. Without
  Ollama installed and a model pulled, there is nothing live to
  connect to — and the My setup page will tell you that.

## LM Studio — local, OpenAI-compatible

- Base URL (local): `http://localhost:1234`
- API: OpenAI-compatible `POST /v1/chat/completions`.
- Auth: none, locally.
- Buyer needs: LM Studio installed, a model loaded in the app, and
  the local server started in LM Studio.

## llama.cpp — local server

- Base URL (local): `http://localhost:8080` (example; you set it).
- API: `llama-server` — `POST /v1/chat/completions`
  (OpenAI-compatible), plus its own completion endpoint.
- Auth: none, locally, unless you add it.
- Buyer needs: a `llama-server` binary and a GGUF model file.

## vLLM — server, OpenAI-compatible

- Base URL: your own server, e.g. `http://your-server:8000`
- API: OpenAI-compatible `POST /v1/chat/completions`,
  `POST /v1/completions`.
- Auth: your own server's auth, if you set one. Do not leave a
  production server open with no auth.
- Buyer needs: a Linux server with NVIDIA / AMD GPUs, vLLM installed,
  and a Safetensors model.

## SGLang — server, OpenAI-compatible

- Base URL: your own server, e.g. `http://your-server:30000`
- API: OpenAI-compatible `POST /v1/chat/completions`.
- Auth: your own server's auth, if you set one.
- Buyer needs: a Linux server with GPUs, SGLang installed, and a
  Safetensors model.

## TensorRT-LLM, ExLlamaV3, MLX LM, MLC LLM, KTransformers

- These are engines / libraries, not hosted APIs. Each has its own
  local server or Python interface — check that project's own docs.
- MLX LM runs on Apple Silicon, on the Mac itself, with no server.
- Buyer needs: the project's own install, and hardware that matches
  its docs.

## OpenAI-compatible endpoint (general)

- Any server that speaks the OpenAI chat-completions format can be
  used with the same client code. You supply the endpoint and your
  own key, kept in an environment variable or in your own config
  file — never in code, and never shared.

## What this file does not do

- Apart from the My setup page's local Ollama check (which you start
  yourself), it makes **no** live API calls, includes **no** keys, and
  connects to **no** engine. It reports no fake models and no fake
  tokens-per-second. All of the above are for the buyer to set up,
  on their own hardware, with their own accounts and keys.
