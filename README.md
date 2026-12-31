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
`Mincofficial/Minico-M1.1-ONNX` q4 via Transformers.js, WebGPU preferred,
WASM fallback. Each villager reply is generated locally from that villager's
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
