# Expressive Park Guests (OpenSGolf Custom Head Pack)

A clean-room, RCT-inspired 12-expression head pack for **OpenSGolf**, authored across four 3-frame `140×420` Indexed 8-bit `.pcx` strips using palette index `255` (`#FF00FF`) for transparency.

## Directory Layout

- `Heads/M_ParkGuest_Strip1.pcx` — Vanilla-compatible core strip (`ecstatic`, `neutral`, `rage`)
- `Heads/M_ParkGuest_Strip2.pcx` — Secondary reactions (`excited`, `unimpressed`, `grumpy`)
- `Heads/M_ParkGuest_Strip3.pcx` — Energy & stamina states (`content`, `bored`, `exhausted`)
- `Heads/M_ParkGuest_Strip4.pcx` — Extreme & nausea states (`furious`, `queasy`, `nauseous`)
- `art_sources/` — Raw PNG expression strips (`Facial Expression Strip 1.png` – `4.png`)
- `proposals/expressions.toml` — Proposed v2.0.0 multi-strip state-machine mapping

## Technical Spec

- **Canvas:** `140×420` px (three `140×140` frames stacked vertically)
- **Format:** Indexed 8-bit `.pcx`, no dithering
- **Transparency Key:** Palette index `255` locked to `#FF00FF`

## Current Usage

- **Vanilla OpenSGolf:** Copy `Heads/M_ParkGuest_Strip1.pcx` into the game's `Heads` directory (and rename to `M_ParkGuest.pcx` if your build expects the base filename).
- **v2.0.0 Proposal:** `proposals/expressions.toml` outlines how an engine-side state machine can address all four strips without breaking existing single-sheet mods.
