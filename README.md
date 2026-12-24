# NanoGPT
[![A0 Lite Plugin](https://api.agent-zero.ai/lite/plugins/badge.svg?repo=cheeseonamonkey/nanogpt)](https://www.agent-zero.ai/p/lite/plugins/?repo=cheeseonamonkey/nanogpt)

A native A0Lite provider plugin for **NanoGPT** — a broad OpenAI-compatible model API. It extends `cheeseonamonkey/llm_wiring`'s Chat Completions transport (no transport of its own) and adds a verified catalog layer on top:

- model discovery from the provider's own roster, exact wire IDs only;
- authoritative pricing joined by exact ID — unknown prices stay unknown and make a model unselectable, never inferred;
- context windows and output limits from exact-ID metadata (provider metadata first, then OpenRouter and Models.dev, then the local cache);
- selection safety: the persisted provider + model pair is revalidated against a fresh catalog before inference, and a typed model ID is saved only when the roster currently lists it. Removed or unverified models are blocked before any request is sent, never substituted.

## Why a plugin, not just an endpoint

An OpenAI-compatible client can already be pointed at `https://api.nano-gpt.com/api/v1` with a key, and the request will work. What it cannot do is know beforehand what the call costs or how much context the model has: the bare model list carries IDs only, and the detailed document that carries pricing mixes units (prompt and completion per million tokens, cache rates per thousand), so a bare endpoint configuration has no verified price or context limit to check a selection against. This plugin normalizes that document by exact ID before inference and blocks a selection it cannot verify; the endpoint alone would send the request and find out after.

## Installation

Requires [A0 Lite](https://github.com/agent0ai/a0lite) 0.19 or newer, below 1.0. This provider extends [cheeseonamonkey/llm_wiring](https://github.com/cheeseonamonkey/llm_wiring) — the plugin manager installs that dependency automatically.

```sh
a0lite plugins install -y cheeseonamonkey/nanogpt
```

If a session is already running, use `/reload` to load the plugin.

## Usage

Set your NanoGPT API key in the environment (`NANOGPT_API_KEY`), then select the `nanogpt` provider and one of its verified models in A0Lite. Selections are checked against a fresh catalog before every inference; a model that disappeared or cannot be priced is refused before any request is sent.

The plugin itself is one annotated file: a single `Provider` class in `extensions/nanogpt.py` declaring its values as class attributes and its catalog/preflight behaviour as labelled methods on llm_wiring's decorator surface. All transport and lifecycle machinery lives in llm_wiring.

---

*by [cheeseonamonkey](https://github.com/cheeseonamonkey)*
![](https://cheeseonamonkey.goatcounter.com/count?p=/readme/nanogpt)
