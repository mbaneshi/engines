# 0001 — Karbaft's stack, as a karb-shaped module in its own repo · two-way

**Decision.** engines uses the same stack as [Karbaft](https://github.com/mbaneshi/karbaft):

- **Server:** Rust (edition 2024): axum, SQLite via sqlx, minijinja for server-rendered public pages
- **Frontend:** SvelteKit 2 / Svelte 5 / Vite, built and embedded into **one binary** with rust-embed. No Node and no database server at runtime
- **Tooling:** `just` (`check` = fmt, clippy `-D warnings`, `cargo test`, web check and test); pnpm for the web side; Playwright for end-to-end tests
- **AI:** the same pattern as Karbaft's `ai` capability: providers behind a trait, failover, a local model, and redaction of personal data before every call

engines lives in **its own repo** but is shaped like a karb module: the same manifest, entity-store and command contracts, so that pieces can move into Karbaft later. It does **not** depend on karb crates for now.

**Why.** Karbaft's kernel rule is "two to enter, three to freeze", and none of its primitives is admitted (frozen) yet. Its SDK boundary is still expected to change in H1. Depending on it now would tie engines to a moving interface, and folding engines into Karbaft would pull a second product into a platform focused on small Iranian businesses. Copying the patterns keeps both projects free, and keeping the karb shape keeps the way back open.

**What engines builds that Karbaft lacks.** Each item is parked in Karbaft's `PARKING.md` ("Knowledge-site archetype", mbaneshi/karbaft#322):

| Capability | Likely second consumer in Karbaft |
|---|---|
| Typed relations between entities (graph edges) | CRM contact ↔ company; shop product ↔ accessory |
| Citations on individual fields (source + licence) | `knowledge` module; agent answers |
| Persian + English content | any business with non-Persian customers |
| Interactive island blocks in server-rendered pages | calculators, maps, multi-step forms |
| Git content importer (files → commands → event log) | the parked MDX importer |
| Diagnosis engine (symptom → suspects → differential tests) | none: stays in engines |

When a Karbaft site needs one of these, that site is the second consumer, and the capability is proposed for the kernel from the engines implementation.

**Content.** Knowledge is written as files in git (Markdown or YAML), reviewed through PRs, and compiled into SQLite at build time. Persian and English from day one.

**Licences.** Code: AGPL-3.0, as in Karbaft, so code can move between the two freely. Knowledge content: CC BY-SA 4.0.

**Consequences.** Some short-term duplication with Karbaft (auth, event log, deploy) if engines needs them before they move. Reviews should check that engines' module contracts don't drift from karb's. Revisit this decision when Karbaft admits its first kernel primitive, or when one of the five capabilities gets its second consumer.
