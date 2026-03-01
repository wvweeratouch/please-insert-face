# Please Insert Face

Interactive face-in-hole web prototype for **ACC CREATORS 2026** residency application.

## Concept

A digital face-in-hole board: the creature body stays fixed on screen while your face appears through the hole. AI detects your facial expressions and the creature responds — smile and it glows golden, look surprised and it puffs up, open your mouth and tiger stripes appear.

This prototype demonstrates the core mechanic of a proposed physical installation where visitors insert their faces into sculptural boards with projection-mapped creature bodies that react to expressions in real-time.

## Try It

**Live**: [wvweeratouch.github.io/please-insert-face](https://wvweeratouch.github.io/please-insert-face/)

1. Click **Begin**
2. Allow camera access
3. Position your face in the oval hole
4. Make expressions — the creature responds

Press `d` for debug overlay (FPS + expression values).

## Tech

- **MediaPipe Face Landmarker** — 468 face landmarks + 52 expression blendshapes
- **HTML5 Canvas** — creature body drawn with bezier curves, expression-driven colors/animations
- **Single file** — no build step, no dependencies, just `index.html`

## Expression Responses

| Expression | Detection | Visual |
|---|---|---|
| Smile | `mouthSmileLeft/Right` | Golden glow, ears perk, tail wags |
| Surprise | `browInnerUp + eyeWide` | Body puffs up, teal color shift |
| Mouth open | `jawOpen` | Tiger stripes appear, body breathes |

## Artist

**Wave Pongruengkiat** ([@wvweeratouch](https://github.com/wvweeratouch))

Part of *Please Insert Face* — a proposed interactive installation for ACC CREATORS 2026 (Asia Culture Center, Gwangju).
