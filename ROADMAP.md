# Roadmap

Go deep on one real problem first; go wide only once the knowledge model has proven it can be reused.

Each phase is tracked as a **Phase** field on the project board. Issues carry the phase they belong to.

---

## Phase 0 — Foundations

Decide what we're building and how knowledge is shaped before writing any product code.

- [ ] Product spec: scope, users, the first slice, non-goals
- [ ] Knowledge model: the `system → subsystem → component → function → failure → symptom → test → repair` schema, with generic vs specific layers
- [ ] Component page template (the "engineering ID card")
- [ ] Data provenance and licensing policy: every specific fact carries a source and its terms of use
- [ ] Stack decision (RFC): data store, UI, simulation, AI/RAG

**Exit:** a spec and a schema that the Phase 1 slice can be built against.

## Phase 1 — Driveline slack (Nissan X-Trail T32, 2016)

One symptom, end to end, on one real car.

- [ ] Diagnosis tree: slack / shunt / vibration → mounts, CV joints, CVT, 4WD coupling, bushings → differential tests
- [ ] Generic component pages for the parts in that tree
- [ ] Interactive backlash simulator
- [ ] Vehicle health log: mileage, service history, replaced parts, symptoms, OBD-II reports
- [ ] Record the real inspection findings and compare them with the tree's prediction

**Exit:** the tree points to the right parts on a real car, and the findings are recorded.

## Phase 2 — Component library

The "periodic table" of engineering parts: bearing, gear, spring, bushing, seal, damper, CV joint, clutch, coupling, pump, piston/cylinder…

- [ ] Each family: principle, materials, geometry, lubrication, loading, life, failure modes, tests
- [ ] More simulators: damper, CVT ratio, brake hydraulics

**Exit:** Phase 1 pages rebuilt on top of shared component families, with no duplicated knowledge.

## Phase 3 — Second machine: bicycle

Prove the model works across machines.

- [ ] Model a bicycle using the same component families
- [ ] Measure how much of the bicycle reuses existing generic knowledge versus how much is new

**Exit:** most of the bicycle reuses existing generic pages.

## Phase 4 — Knowledge factory

Scale content without losing correctness.

- [ ] Pipeline: discover sources → extract parts and relations → map them to the component families → draft → expert review → publish
- [ ] Provenance on every fact; human sign-off on anything safety-critical
- [ ] Persian and English content

## Phase 5 — Expansion

More models and brands, motorcycles, trucks, agricultural and construction machinery, a public API.

---

### Out of scope until proven necessary

- Precise 3D models of real parts (need verified data and rights)
- Factory repair procedures and torque specs (need a licence)
- Monetisation
