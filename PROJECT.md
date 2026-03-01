# Chimera Station: Three Machines for Becoming Together

**Artist**: Wave Pongruengkiat
**Application**: ACC CREATORS 2026 Residency — Art&Tech, Production Room
**Outcome**: Installation + Performance

---

## Project Introduction

Chimera Station is a set of three interactive face-in-hole sculptures — reimagined as chimeric creatures fabricated from layered CNC-cut plywood contours. Each station has a different social configuration: one hole for solo visitors, two for couples, and five for groups. When visitors place their faces in the holes, projection mapping transforms the physical sculpture with AI-generated animal-hybrid visuals that respond to facial expressions in real-time. The creatures breathe, shift, and mutate. An AI narrator teases and provokes. After thirty seconds, the system captures a video portrait — a chimeric souvenir delivered by QR code. The oldest photo-op format meets speculative biology.

## Concept

The face-in-hole board dates to 1890s Egypt, where tourists posed as mummies through holes in plaster sarcophagi. By the 1950s, painted boards lined every British seaside town and Asian theme park. They are the original augmented reality — a physical frame that transforms your identity by merging your face with a painted body.

These boards are disappearing in the age of digital filters. But Snapchat cannot replicate their essential quality: they require physical presence, specific body positions, and — crucially — other people. A five-hole board does not work with three friends. You need all five. The board demands community to complete its creature.

Chimera Station recovers this communal ritual and extends it through projection mapping and computer vision. The sculptures are multi-layered CNC-cut plywood contours — not flat boards but dimensional chimeric forms inspired by Asian mythological hybrids. When faces appear in the holes, the projected surface transforms: animal textures ripple across layered surfaces, expressions drive visual mutations, and the creature comes alive.

The group station requires all five holes filled — if short, visitors use "proxy heads" (sculpted faces on sticks) to represent absent community members. The chimera is always a collective act. You cannot become a monster alone.

## Three Stations

### Station A — Solo (Serpentine)
- **Holes**: 1, standing height
- **Size**: ~1.2m wide × 2.2m tall
- **Experience**: One visitor becomes the head of a serpentine creature. Expression drives visual transformation — scales if you scowl, feathers if you smile.

### Station B — Couple (Double-Headed)
- **Holes**: 2, bodies intertwined
- **Size**: ~2m wide × 2m tall
- **Experience**: Two visitors must coordinate expressions. Matching smiles trigger harmonious patterns; contrasting emotions create visual tension across the shared body.

### Station C — Group (Multi-Limbed Beast)
- **Holes**: 5, varying heights and angles
- **Size**: ~3m wide × 2.5m tall
- **Experience**: Requires stacking, kneeling, leaning. If fewer than 5, visitors hold "proxy heads" (sculpted faces on sticks) in remaining holes. The chimera demands community completion.

## Technical Architecture

### Sculpture
- CNC-cut stacked plywood contours (12–20 layers per station, 18mm plywood)
- Layered construction creates topographic depth — ideal projection mapping surface
- Fabricated using ACT Studio CNC router, laser cutter, and woodworking tools

### Projection Mapping
- Dedicated short-throw projector per station (mounted overhead)
- TouchDesigner maps generative visuals onto layered surfaces
- Contour depth provides natural projection geometry

### AI Expression Detection
- Camera with MediaPipe Face Mesh at each station
- 468 face landmarks + 52 expression blendshapes per face
- Facial expressions (smile, surprise, fear, mouth open) drive real-time visual mutations
- Animal textures, fur patterns, scales, feathers blend across sculpture surface

### AI Narrator
- Text-to-speech AI reacts to detected expressions
- Teases, provokes, and narrates the transformation
- Voice character: playful and slightly ominous

### Capture & Souvenir
- 30-second chimeric portrait video recorded per encounter
- QR code displayed on small screen beside each station
- Visitors scan to download their chimeric souvenir

### Sensory Details
- Soft medical-grade foam cushion rings around each face hole
- Subtle fragrance diffusers near face openings (forest, ocean, earth)

## Production Schedule (5 months at ACC)

| Period | Activity |
|--------|----------|
| Jun 27 – Jul 15 | Arrival. Design finalization, material sourcing, CNC test cuts |
| Jul 16 – Aug 15 | CNC fabrication of all 3 stations. Assembly, sanding, surface prep |
| Aug 16 – Sep 15 | Projection mapping setup. Camera + MediaPipe integration. TouchDesigner visuals |
| Sep 16 – Oct 15 | AI narrator. Capture system (video + QR). Sensory elements. Proxy heads |
| Oct 16 – Nov 19 | Visitor testing, iteration, documentation |
| Nov 20 – Nov 29 | Exhibition. Guided group performance evenings |
| Nov 30 | De-installation |

## Budget Summary

- **Stipend**: 2,500,000 KRW
- **Project Fee**: 30,000,000 KRW (materials, projectors, computing, fabrication assistants, documentation)

## Web Prototype

A working browser prototype demonstrating the core mechanic — face-in-hole board with AI expression detection driving creature visuals.

**Live**: [wvweeratouch.github.io/please-insert-face](https://wvweeratouch.github.io/please-insert-face/)

- MediaPipe Face Landmarker (468 landmarks, 52 blendshapes)
- Fixed board layout with face hole — like a real face-in-hole board
- Expression responses: smile → golden glow, surprise → body puffs, mouth open → tiger stripes
- Single HTML file, no dependencies

## Artist's Relevant Experience

| Work | Relevance to This Project |
|------|--------------------------|
| **Data Mask** — Face mesh + generative digital masks | Direct precedent: 468-point face tracking driving real-time visual transformation |
| **CEING Experiment** — Body-tracking generative audiovisual | Proves the sensing → processing → output pipeline at browser scale |
| **Kong Interactive** — 179-iteration evolving installation | Projection mapping expertise, iterative development, multi-sensor input |
| **Khwan Dance** — Thai dance computational analysis | TouchDesigner CHOP pipeline, MediaPipe computer vision, cultural framework |
| **ACC 2025 Performance** — Prior experience at Asia Culture Center | Familiarity with venue, community, and cultural context |

## Links

- **Portfolio**: [wvweeratouch.github.io/portfolio](https://wvweeratouch.github.io/portfolio/)
- **CEING Experiment**: [wvweeratouch.github.io/ceing-experiment](https://wvweeratouch.github.io/ceing-experiment/)
- **This Prototype**: [wvweeratouch.github.io/please-insert-face](https://wvweeratouch.github.io/please-insert-face/)
- **GitHub**: [github.com/wvweeratouch](https://github.com/wvweeratouch)

## Theme Alignment: "Speculative Communities"

ACC CREATORS 2026 asks whether non-human agents can participate in communal life. Chimera Station proposes that the face-in-hole board — the humblest communal photo-op format — is already a machine for speculative community. It transforms individuals into collective chimeric beings that only exist when people show up, lean in, and hold still together. The AI adds a non-human participant: the creature has its own agency, responding to and provoking the humans who compose its body.
