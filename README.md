# Minico Village

A tiny 2D village game. Three villagers share one brain: **Minico M1.1**
(350M) running entirely in your browser. No server, no API key.

**Quest:** earn Gord the Guard's trust and get through the north gate before
night falls (4 minutes). Buy an apple from Mara, gift it to Gord, be kind,
drink Hana's tea for more time, and mind what secrets you tell: rumours
travel between villagers and trust falls.

## Play
- WASD / arrow keys, tap or click to walk, joystick + TALK button on phone
- Walk up to Mara, Gord or Hana and press E (or TALK)
- Say anything in the dialogue box, or use the suggested lines
- Thinking toggle switches Minico M1.1 reasoning on/off

## How the model is used
`Mincofficial/Minico-M1.1-ONNX` q8 via Transformers.js 4.3.1 in a Web
Worker, WebGPU required (WASM q4 cannot create a GatherBlockQuantized
session). Each villager reply is generated locally from that villager's
facts, mood, trust and rumours heard. Action tags ([SELL], [HEAL],
[OPEN_GATE], [REFUSE]) are parsed and validated by game rules before any
state changes, so the model cannot cheat the quest. A clearly labelled
scripted demo brain is only a fallback to learn the village.

Built for the Minico Hackathon. Model under LFM Open License v1.0.

## Game feel and web polish

Built with the sickn33/2d-games and sickn33/web-games skills: fixed-timestep
simulation, camera look-ahead with frame-rate independent smoothing, squash
and stretch, talk input buffering, foreground parallax layer, pause when the
tab is hidden, adaptive resolution on slow devices, particle pooling, HUD
update caching, PWA meta, minimap, quest step tracker, pause/help overlay,
reduced-motion support and 44px touch targets.

## More ways to win
Apple gift, Mara's letter errand to Hana, pond herbs for Gord's knee, tea
gift, or kind words. Inventory bar, NPCs wander their homes, birds and
butterflies by day, fireflies at dusk, difficulty (Cozy/Normal/Hard), sound
and music settings, best escape time saved locally, ending score card with
copy-to-share. Rumours have teeth: trust falls and Mara raises apple prices.

## Model loading (judges)
Use the big "Play with real Minico M1.1" button. Loader: Transformers.js
4.3.1 (3.x throws Unsupported model type: lfm2; official Minico demo uses
4.3.1 q8 WebGPU) with CDN fallbacks, browser cache on, q8 WebGPU only in a
Web Worker with game rendering paused during download/compile/warmup,
aggregate MB progress, cancel button, no-progress timeout, and a one-token
warmup before play starts. Verified live: model loads, Mara replies locally.
Villagers remember recent talk per character. Prompt is built manually in the exact
M1.1 chat format (empty think block when thinking is off) because the model
card warns some Transformers.js versions ignore `enable_thinking`.

## Post-entry audit fixes
Negation-aware intent checks (saying you hate tea or did not steal no longer
triggers a purchase or rumour), confessing theft to Gord now costs trust,
repeat apple/tea gifts have diminishing trust, model [REFUSE] tags block
transactions, a dead model worker is reported honestly instead of silently
falling back to scripted replies, dialogue busy state always resets, typing
in chat no longer moves the player, accidental restart needs a second tap,
phone HUD no longer overlaps, and accessibility labels/pressed states were
added across dialogue, difficulty, inventory and download progress.

## Performance pass
Static village (ground, paths, pond, flowers, fence, gate arch) is
pre-rendered once to an offscreen layer and blitted per frame; trees, stall,
hut and well are cached sprites; offscreen villagers/props/ambient life are
culled. Adaptive quality tiers (full / balanced / low-end) scale resolution,
particles, ambient counts and minimap rate, starting lower on phones and
weak hardware and dropping further only under sustained slow frames. Title,
pause and end screens render at 30fps. Minimap background, lamp glow and
nameplate widths are cached; HUD quest steps rebuild only on change;
typewriter and model-token streaming throttle DOM writes; model inference
stays in the Web Worker. Easier play: wider talk radius, bigger tap targets,
tap-a-villager auto-walk-and-talk, pulsing TALK button, offscreen objective
arrow, faster walking.
