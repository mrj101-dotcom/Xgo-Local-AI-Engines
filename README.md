# Garland Local AI Engines — Which One Should You Use?

**Price: US$49 one-off — By Joel Garland — Garland AI**
**Version: 1.3.0 — December 2026**

## What's new in v1.3.0 (Dec 2026)

- Navy / teal / gold theme, larger 18px text, cleaner layout, version badge in the header. No external requests — the only live connection is still the local Ollama check you start yourself on the My setup page.
- Chooser fixed: a small team (2–10 people) now gets the right pick for their hardware — vLLM on a GPU PC or server, LM Studio's local server on a Mac, Ollama server mode on CPU-only hardware — instead of a single-user desktop pick. Many-users picks on a Mac or CPU-only machine now say plainly that vLLM needs a separate Linux GPU server.
- My setup hardened: model names from Ollama are now escaped before display, model sizes show in GB when they are 1 GB or larger, a failed or unreadable Ollama reply is reported as its own case instead of looking like "not running", and every check shows the time it was checked.
- New **Reset my answers** button on the Chooser, all buttons wired with no inline handlers, and the footer no longer floats over the content.

A professional, realistic, single-file guide and chooser app for local AI
engines — inspired by the video "Every Local AI Engine Explained: Which
One Should You Use?" by RepoChad, written in original words, and made
better with a working hardware chooser, a comparison table, and 5 use
cases. It does not copy the video script or text.

## Settings, help, privacy & offline mode

- **Settings:** change the example endpoints and chooser defaults in `config.example.json` (copy it to `config.json` and edit it). No code editing needed for everyday changes.
- **Help:** in-app Help screen, plus this README. Every screen and button is labelled in plain English.
- **Privacy:** the guide works offline, no account, no tracking, nothing sent anywhere. The only live connection is the one you start yourself on the My setup page, to Ollama on your own computer.
- **Offline mode:** everything except the My setup check runs with no internet connection and no API key.

## What it is

`local-ai-engines.html` is a single-file HTML app, no external
requests, no account. Eight pages: Home, The 5 layers, Engines, Compare,
Chooser, My setup, Use cases, Help.

- **The 5 layers** — model weights (GGUF / Safetensors), the inference
  engine, batching and memory (KV cache, PagedAttention, continuous
  batching), the API and server, and the app on top.
- **Engines explained** — llama.cpp, Ollama, LM Studio, vLLM, SGLang,
  TensorRT-LLM, ExLlamaV3, MLX LM, MLC LLM, KTransformers, FreeToken,
  Colibrì — each in plain words, with what it is, what it is best for,
  and what hardware it suits.
- **Comparison table** — engine, what it is, best for, hardware, format.
- **Chooser** — answer 3 questions (hardware, how many users, how much
  setup) and get one main pick and one backup, with the reason why.
- **My setup (v1.3.0, real-life)** — tap "Check my setup" and the page
  really tries to reach Ollama on your own computer at
  `http://localhost:11434/api/tags`. If Ollama is running, it lists
  your real installed models. If it is not running, it says so plainly
  — no fake connection, no fake models, no fake speed numbers. It also
  reads your real browser hardware (`navigator.hardwareConcurrency` /
  `navigator.deviceMemory`, where your browser reports them) and shows
  it, or says "Not reported by this browser" when it is not available.
  A browser does not report your GPU model, so no GPU is listed.
- **5 use cases** — private chat on a laptop, coding assistant, team
  chatbot on a server, RAG / agents, and a big model on one GPU or a Mac.

## The short answer

- One person, one computer: **Ollama** or **LM Studio**.
- Many people, one server: **vLLM** or **SGLang**.
- Apple Silicon Mac: **MLX LM**, or **LM Studio**.
- Odd hardware, or CPU only: **llama.cpp**.
- Maximum NVIDIA speed, with setup: **TensorRT-LLM**.

Ollama, LM Studio, and Jan all sit on top of llama.cpp. Picking between
them is a user-interface decision. Picking between Ollama and vLLM is an
architecture decision.

## How to use it

1. Unzip the pack and open `local-ai-engines.html` in a browser.
2. Start on Home, then tap Chooser and answer the 3 questions.
3. Tap My setup, then "Check my setup", to see if Ollama is really
   running on your own computer and which models you really have.
4. Read the engine page for your pick, then check that engine on its
   own website before you install it.

No setup, no account, no key. It works offline.

## What it does NOT do

- It does **not** run a model itself or include any model files. The
  only live connection it makes is the one you start yourself on the
  My setup page, to Ollama on your own computer
  (`http://localhost:11434`). It makes no connection to any other
  server, includes no fake models, and reports no fake
  tokens-per-second. You need your own hardware, your own model, and
  the engine you choose.
- It does **not** claim Garland beats Ollama, vLLM, SGLang, TensorRT-LLM,
  or any other engine on speed or scale. Those are far bigger systems,
  built by far bigger teams. Garland wins on being small, simple,
  readable, cheap, and yours.
- Speed numbers online are usually the project's own numbers, on their
  hardware, with their model. For one person, the speed difference
  between desktop tools is small. For many users, the architecture
  matters far more than the brand name.
- Educational guide only — it explains engines; running a model needs
  Ollama (or the engine you choose) installed on your own computer,
  with a model pulled. Always check the engine's own docs before
  you install it. No guarantee, and no claim to beat any big platform
  on capability.

## Files in this pack

- `local-ai-engines.html` — the guide / chooser app (single file)
- `README.md` — this file
- `API.md` — the correct APIs for going live with a local engine
- `config.example.json` — example settings only. Copy it to
  `config.json` and edit it. **No real keys in it.**

## Buyer needs

- A web browser. That is all, to use the guide.
- To run a model for real: their own computer, their own model, and
  the engine they choose — installed from that engine's own website,
  following its own docs.

## How Garland compares — honestly

- **Simple:** one file a buyer can read, open, and use. No install,
  no hidden service, no 100-file setup.
- **Offline, no subscription:** works with no account, no API key, and
  no internet connection. One-off price, no monthly fee.
- **Yours to keep:** the file is the buyer's to run and change.
- **Honest limits, in writing:** this file says what it does not do.

We do **not** claim to outperform Ollama, vLLM, SGLang, or any big
platform on capability, speed, or scale.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.0. The version is in this README and in a comment
  at the top of the HTML file. v1.3.0 restyles the app in the navy /
  teal / gold theme, fixes the Chooser for small teams, and hardens
  the My setup page (escaped model names, GB sizes, a separate
  message for an unreadable Ollama reply, and a check time); the UI
  carries no demo badges.
- **How to run it:** open `local-ai-engines.html` in a browser. If the
  pages, the Chooser, and the My setup check work, the product works.
  The My setup check needs no Ollama to pass as a product test —
  with no Ollama running it must show the honest "not running"
  message, and with Ollama running it must list your real models.
- **How to update it:** edit the HTML, re-test the Chooser with each
  hardware choice, then re-zip. Keep the price and the honest limits
  the same unless you deliberately change them.
- **If an engine changes:** engines move fast. If a project changes
  its name, licence, or default port, update that engine's paragraph
  and the comparison table, and re-test. The Chooser logic is in one
  function, `chooseEngine()`, so it is easy to change.
- **No API keys included:** no key, token, password, or account is
  included. Any live connection needs the buyer's own key/token.
