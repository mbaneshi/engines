# engines

**An interactive engineering knowledge base for machines — open them up digitally, see how they work, understand how they wear out, and learn how to diagnose and fix them.**

> Every machine people build should be something you can take apart on screen, understand part by part, simulate, diagnose, and learn to repair.

`engines` starts from one real problem — a 2016 Nissan X-Trail (T32) at ~260,000 km that has lost the tightness of its driveline — and builds outward from there. The long-term goal is a shared language for describing machines, so that knowledge about a bearing, a gear or a bushing is written once and reused across bicycles, motorcycles, cars, trucks and industrial equipment.

## Status

🌱 **Phase 0 — Foundations.** Nothing runnable yet. See the [roadmap](ROADMAP.md) and the [vision](docs/VISION.md).

## The core idea

Every machine is described with the same chain:

```
system → subsystem → component → function → failure mode → symptom → test → repair
```

Two layers, kept strictly apart:

| Layer | What it holds | Example | Source |
|---|---|---|---|
| **Generic** | Physics, function, wear and failure modes of a *kind* of part | How a CV joint works and why a worn one clunks under load | Engineering first principles — written here, openly licensed |
| **Specific** | Data about a *particular* make, model, year, variant — or one owner's vehicle | Torque specs for the T32 rear driveshaft; this car's service history | Only with clear rights to use it |

The generic layer is the reusable core. The specific layer is added only where we have the right to use the data.

## What a component page holds

Identity · location · structure · function · connections · wear mechanisms · symptoms · diagnostic tests · repair · specifications · maintenance · references

## First slice: driveline slack

Before going wide, `engines` goes deep on one symptom: **slack and shunt in the driveline** (= free play, then a jolt when power comes on or off). That means:

- a **diagnosis tree** from symptom → candidate parts (engine/gearbox mounts, CV joints, CVT, 4WD coupling, bushings) → differential tests
- an **interactive backlash simulator** that makes "free play before power transfers" visible
- a **vehicle health log** for one real car, with inspection findings recorded as ground truth

## Data and licensing

Being publicly available is not the same as being licensed for reuse. This repository does **not** contain factory service manual content, copied parts-catalogue data, or third-party repair guides. Every fact in the specific layer must carry its source and its terms of use. See [docs/VISION.md § Data and rights](docs/VISION.md#data-and-rights).

## Stack

Rust (axum, SQLite, minijinja) and Svelte 5, shipped as one binary: the same stack as [Karbaft](https://github.com/mbaneshi/karbaft). engines is built as a karb-shaped module in its own repo. See [ADR 0001](docs/adr/0001-stack-karbaft-hybrid.md).

## Licence

Code: [AGPL-3.0](LICENSE). Knowledge content: [CC BY-SA 4.0](LICENSE-CONTENT.md). Content is written in Persian and English.

## Safety

`engines` is for learning and for structured diagnosis. It is not a substitute for a qualified mechanic. Brakes, steering and anything load-bearing need a professional inspection — if a brake pedal feels softer or travels further than before, have it checked before driving.

## Contributing

Early days — ideas, critique and questions are welcome in [Discussions](https://github.com/mbaneshi/engines/discussions). Work is tracked in [Issues](https://github.com/mbaneshi/engines/issues) and on the project board.

Branch model: `dev` is the integration branch; `main` moves only via release tags (`scripts/promote vX.Y.Z`). After cloning, run `scripts/setup-hooks`.
