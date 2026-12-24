# nanogpt

NanoGPT provider for A0 Lite, running on [a0-llm-wiring](https://github.com/cheeseonamonkey/a0-llm-wiring) — installing this brings the wiring along.

NanoGPT's own model list is just IDs; the prices and limits live in a separate document with mixed units. The plugin joins them by exact ID before anything is sent. A model that's gone or can't be priced is refused, not guessed at.

Needs A0 Lite 0.19 or newer.

```sh
a0lite plugins install -y cheeseonamonkey/nanogpt
```

Set `NANOGPT_API_KEY`, then pick the `nanogpt` provider and a model. `/reload` if a session is already running.

![](https://cheeseonamonkey.goatcounter.com/count?p=/readme/nanogpt)
