# Expressive Park Guests (OpenSGolf Custom Head Pack)

A clean-room, RCT-inspired 12-expression head pack for **OpenSGolf**, authored across four 3-frame `140×420` Indexed 8-bit `.pcx` strips (three `140×140` frames stacked top to bottom) using palette index `255` (`#FF00FF`, RGB `255, 0, 255`) for transparency.

Built to plug straight into OpenSGolf's custom face loader introduced in [PR #315](https://github.com/crspytopgn/opensgolf/pull/315), while staying backward-compatible with older builds.

---

## Directory Layout

Files follow OpenSGolf's `docs/MODDING.md` filename convention (relative to a pack's `gfx/` folder):

```text
Heads/
  M_zParkGuest.pcx              # Base face strip (S1: ecstatic, neutral, rage)
  Expressions/
    M_zParkGuest_2.pcx          # Strip 2 (S2: excited, unimpressed, grumpy)
    M_zParkGuest_3.pcx          # Strip 3 (S3: content, bored/tired, exhausted)
    M_zParkGuest_4.pcx          # Strip 4 (S4: furious, queasy, nauseous)
proposals/
  expressions.toml              # Design reference only (not loaded by PR #315)
LICENSE                         # MIT License
README.md
```

### Why the `z` prefix and `Expressions/` subfolder?
* **Safe save-game indexing:** OpenSGolf stores a golfer's face by its alphabetical position in the Customise Golfer picker. Starting the filename with `z` (`M_zParkGuest.pcx`) places it after stock heads so existing saves keep their original faces.
* **Backward compatibility:** Versions before `0.9.28` read only `.pcx` files directly inside `Heads/` and ignore `Heads/Expressions/`, so the base strip works on older builds with no `api` line required.
* **Partial-pack fallback:** If any of `_2.pcx`, `_3.pcx`, or `_4.pcx` is omitted, OpenSGolf falls back automatically to the base strip's happy (`0`), neutral (`1`), or upset (`2`) frame.

---

## Expression Map & Behavior

| Slot | Index | File & Row | PR #315 Label & Live Behavior | Proposed 3-Class Update (ref PR #315) |
| :--- | :---: | :--- | :--- | :--- |
| **S1E1** | `0` | `M_zParkGuest.pcx` (Top) | `ecstatic` — happy (`attitude == 0`), `mood >= 8` | **Happiness #1** (happiest) |
| **S2E1** | `3` | `M_zParkGuest_2.pcx` (Top) | `excited` — happy, `mood 5..=7` | **Happiness #2** |
| **S3E1** | `6` | `M_zParkGuest_3.pcx` (Top) | `content` — happy, `mood <= 4` | **Happiness #3** |
| **S1E2** | `1` | `M_zParkGuest.pcx` (Middle) | `neutral` — neutral baseline | **Happiness #4** |
| **S2E2** | `4` | `M_zParkGuest_2.pcx` (Middle) | `unimpressed` — neutral, `mood <= 2` | **Happiness #5** |
| **S2E3** | `5` | `M_zParkGuest_2.pcx` (Bottom) | `grumpy` — upset (`attitude == 2`), `mood >= 3` | **Happiness #6** |
| **S4E1** | `9` | `M_zParkGuest_4.pcx` (Top) | `furious` — upset, `mood 1..=2` | **Happiness #7** |
| **S1E3** | `2` | `M_zParkGuest.pcx` (Bottom) | `rage` — upset, `mood <= 0` (peak raging-red head) | **Happiness #8** (least happy / leaving) |
| **S3E2** | `7` | `M_zParkGuest_3.pcx` (Middle) | `bored` — upset on `DULL_NEXT_SHOT` / `SLOW_PLAY` | **Energy #1** — tired (`fatigue 160..=199`) |
| **S3E3** | `8` | `M_zParkGuest_3.pcx` (Bottom) | `exhausted` — `NEEDS_BENCH` or neutral `fatigue > 159` | **Energy #2** — exhausted (`fatigue >= 200`) |
| **S4E2** | `10` | `M_zParkGuest_4.pcx` (Middle) | `queasy` — `hunger` or `thirst` `16..=23` | **Hunger/Thirst #1** — `hunger > 15` or `thirst > 15` |
| **S4E3** | `11` | `M_zParkGuest_4.pcx` (Bottom) | `nauseous` — `hunger` or `thirst` `>= 24` | **Hunger/Thirst #2** — severe `thirst >= 24` only |

> **Upset polarity note:** `S1E3` (`2`, `rage` — the raging-red head) is the most extreme upset face, sitting one tier below `S4E1` (`9`, `furious`), which matches PR #315's existing `mood <= 0 => 2`, `1..=2 => 9` mapping.

### About the Proposed 3-Class Update
The follow-up spec commented on PR #315 keeps simulation and saves untouched (UI-side cosmetic state only) while refining how the 12 frames respond:
* **Happiness (primary layer, 8 faces):** Gradual need drag before bottoming out plus proportional game-tick positive (`57–230` ticks) and negative (`57–690` ticks, ~5–60 s at 87 ms/tick) spikes scaled by pre-stimulus mood.
* **Energy (`S3E2` / `S3E3`) vs. Hunger/Thirst (`S4E2` / `S4E3`):** Tracked separately so a drink eases `S4E3` → `S4E2` if a golfer is still hungry, with normalized bottom-out competition and visual recovery synced directly to `gg.pause` on benches and at snack bars.

---

## Installation

1. Copy the `Heads/` folder (`Heads/M_zParkGuest.pcx` and `Heads/Expressions/M_zParkGuest_2.pcx`–`_4.pcx`) into your OpenSGolf mod pack's `gfx/` directory so the final paths match `gfx/Heads/M_zParkGuest.pcx` and `gfx/Heads/Expressions/M_zParkGuest_2.pcx`–`_4.pcx`.
2. Enable the pack in OpenSGolf (`0.9.28+` / PR #315 build for all 12 expressions; earlier builds display `M_zParkGuest.pcx` alone).
3. Pick the head in **Customise Golfer**.

---

## About `proposals/expressions.toml`

`proposals/expressions.toml` is kept in this repo strictly as an early design reference. OpenSGolf PR #315 loads expression strips directly by filename convention and does not parse TOML expression configs.

---

## Technical Specs

* **Dimensions:** `140×420` per strip (3 vertical `140×140` frames)
* **Format:** Indexed 8-bit `.pcx`
* **Transparency:** Palette index `255` (`#FF00FF`)
* **Gameplay impact:** Cosmetic only—zero effect on simulation rules, saves, or multiplayer sync

---

## License

Released under the [MIT License](LICENSE).
