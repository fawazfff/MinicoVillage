# Minico Village

Tell one villager a secret. Watch the whole village react.

Three villagers (merchant, guard, healer) share one tiny brain: **Minico M1.1**
(`Mincofficial/Minico-M1.1-ONNX`, q4) running entirely in your browser via
Transformers.js, WebGPU preferred with WASM fallback. No server, no API key.
Once loaded, your words never leave the tab.

## How it uses Minico
- Every villager reply is generated locally by Minico M1.1 with constrained
  per-villager facts, mood, trust, coins, gate state and heard rumours.
- The thinking on/off switch is exposed in the UI (`enable_thinking`).
- Model action tags (`[SELL]`, `[HEAL]`, `[OPEN_GATE]`, `[REFUSE]`) are parsed
  and validated deterministically before game state changes.
- Rumours spread between villagers and lower trust; the guard may refuse the gate.
- A clearly labelled scripted demo brain exists only as a fallback if the
  294 MB model cannot load; it is never presented as Minico.

## Run
Serve this folder statically, e.g. `python3 -m http.server`, open the page,
click **Load Minico brain**.

Model licence: LFM Open License v1.0. Built for the Minico Hackathon,
31 Dec 2026.
