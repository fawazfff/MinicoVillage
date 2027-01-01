# Minico Village 🏡

A tiny 2D village game where the villagers really think. Mara the merchant,
Gord the guard and Hana the healer share one brain: **Minico M1.1** running
entirely in your browser. No server, no API key.

## What is the goal?

🎯 Earn Gord the Guard's trust, get him to **open the north gate**, and walk
out of the village **before night falls**.

1. **Talk** — walk to Mara first. Tap a villager, or press **E** near them.
2. **Help** — buy an apple, run an errand, bring tea or herbs. Trust goes up.
3. **Escape** — ask Gord to open the gate, then walk north out.

⚠️ Careful: tell one villager a secret and the rumour spreads to the others.
Trust falls and Mara raises her apple price.

More ways to earn trust: gift Gord an apple, deliver Mara's letter to Hana,
pick pond herbs for Gord's knee, bring Gord warm tea, or use kind words.
Hana's tea gives you more time. Explore the bigger village (bakery, library,
barn, garden, market, lake) and find hidden sun coins for extra coins.

## How to play

- **Move:** WASD / arrow keys, tap or click to walk, joystick on phone
- **Talk:** press **E** near a villager, tap them, or tap the TALK button
- **Say anything** in the dialogue box, or use the suggested lines
- **Thinking toggle:** switches Minico M1.1 reasoning on/off (deep vs quick)
- **Music and sound** start after your first tap (browser rule). Both are
  original procedural WebAudio — no audio files, nothing copyrighted.
  Mute any time with the 🔊 / 🎵 buttons.
- Difficulty: Cozy / Normal / Hard. Best escape time is saved on your device.

## Play demo, or load the real Minico model

The first screen shows both choices clearly. Nothing is forced:

- **▶ Play demo** starts instantly with no download. Villagers use scripted
  lines so you can learn the village. It is always labelled DEMO on screen.
- **🧠 Load Minico M1.1** gives the villagers a real brain: real replies to
  your own words, memory of your recent talk, rumours and trust that change,
  and real actions (sell, heal, open the gate) checked by the game rules.

Inside the game, a big **🧠 Load Minico M1.1** button stays on the side of
the screen the whole time. Press it and a panel first explains what Minico
does in the game, then **Load now** starts the download with progress.
Cancel any time and keep playing the demo. When loading finishes, your game,
coins, trust and progress stay exactly as they are — only the villagers'
brain switches. If loading fails, the panel says why honestly and your demo
game is untouched.

First load downloads about **491MB** (q8) from Hugging Face and caches it in
your browser, so later loads are much faster. It runs locally on your device
with WebGPU — no server, no API key, your words never leave the tab. The
game clock pauses while it loads. You need **Chrome or Edge with WebGPU**
for the real model.

## How the model is used

`Mincofficial/Minico-M1.1-ONNX` q8 via Transformers.js 4.3.1 in a Web
Worker, WebGPU required (WASM q4 cannot create a GatherBlockQuantized
session). Each villager reply is generated locally from that villager's
facts, mood, trust, rumours heard and recent talk. Action tags ([SELL],
[HEAL], [OPEN_GATE], [REFUSE]) are parsed and validated by game rules before
any state changes, so the model cannot cheat the quest.

Loader details: Transformers.js 4.3.1 (3.x throws Unsupported model type:
lfm2; the official Minico demo uses 4.3.1 q8 WebGPU) with CDN fallbacks,
browser cache on, q8 WebGPU only in a Web Worker with game rendering paused
during download/compile/warmup, aggregate MB progress, cancel button,
no-progress timeout, and a one-token warmup before play. The prompt is built
manually in the exact M1.1 chat format (empty think block when thinking is
off) because the model card warns some Transformers.js versions ignore
`enable_thinking`. Verified live: model loads, Mara replies locally.

Built for the Minico Hackathon. Model under LFM Open License v1.0.

## Look, sound and performance

Pseudo-3D 2D: extruded side walls and roof shading on buildings, side-shaded
characters with brows, eyes, nose and cheeks, offset shadows, Y-sorted depth,
day-to-night tint with lamps and fireflies. The world is 2400×1500 with
garden, market, bakery, library, barn and lake areas.

Performance: static village pre-rendered once and blitted per frame (only the
visible region), cached sprites for trees/buildings, offscreen culling,
adaptive quality tiers scaling resolution/particles/ambient life, fixed
timestep, camera look-ahead, particle pooling, HUD caching, minimap, pause
when the tab is hidden, reduced-motion support. Model inference stays in the
Web Worker so talking never freezes walking.

## Audit fixes kept

Negation-aware intent checks, diminishing trust from repeat gifts, model
[REFUSE] blocks transactions, dead worker reported honestly (no scripted
reply passed off as Minico), dialogue busy state always resets, chat typing
never moves the player, accidental restart needs a second tap, phone HUD
does not overlap, accessibility labels and pressed states throughout.
