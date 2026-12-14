# Vision

## Where this came from

A 2016 Nissan X-Trail (T32, CVT) at ~260,000 km started to feel *loose*: some free play before power gets through, small shunts when coming on or off the throttle, faint noise and vibration, and softer brakes. No single part had failed. The car was wearing out everywhere at once: engine and gearbox mounts, CV joints, bushings, possibly the CVT and the 4WD coupling.

Working out which part does what, how each one wears, and how to tell them apart led to the question behind this project: **why isn't there a place where you can open up any machine and actually understand it?**

## The idea

Today this knowledge is split across several kinds of source:

- repair databases (deep, closed, aimed at professional workshops)
- repair guides (open, but organised around procedures rather than understanding)
- engineering textbooks (principles, but no particular machine)
- simulation libraries (physics, but no repair context)

`engines` joins them around one shared model:

```
system → subsystem → component → function → failure mode → symptom → test → repair
```

### Machines share their parts

Bicycles, motorcycles, cars, trucks and tractors are built from the same families of parts: bearings, gears, springs, bushings, seals, clutches and couplings. They also rely on the same physics: torque, friction, vibration and damping, fatigue, heat transfer, hydraulics and control.

So the knowledge is modelled **once**, as component families, and each machine is described as a set of **instances** of those families. A page about how a rubber bushing ages serves an X-Trail's control arm and a truck's cab mount equally well.

```
engineering core (physics · materials · mechanics)
        ↓
component families (bearing, gear, bushing, CV joint …)
        ↓
subsystems (driveline, brakes, suspension, cooling, control …)
        ↓
machine classes (bicycle, motorcycle, car, truck, tractor …)
        ↓
make → model → year → variant → one owner's machine
```

### Diagnosis is the most valuable part

A symptom such as a *shunt when lifting off and reapplying the throttle* maps to a short list of suspects (mounts, CV joints, CVT). Each suspect comes with **differential tests** that tell it apart from the others. The diagnosis graph is built from relations between parts, failure modes, symptoms and test results. Any AI assistance has to reason over that graph and its cited sources, not guess.

### Your own machine, alongside the general model

Every owner's vehicle gets its own record: mileage, service history, replaced parts, recorded noises, OBD-II reports and the state of wear. That record is kept separate from the general knowledge about the model, and real findings flow back to test whether the diagnosis graph was right.

## Data and rights

**This is the hardest problem, harder than any of the code.**

- Factory service manuals, parts catalogues and commercial repair databases are copyrighted and licensed. Being public is not the same as being licensed for reuse.
- Some open repair content carries non-commercial licences.
- So the generic layer is written here from first principles and openly licensed. The specific layer (exact specs and procedures for a particular model) is added only where the rights are clear, and every fact carries its source and its terms of use.

## Why start with one car, not everything

The temptation is to start wide. The plan is the reverse:

1. **One symptom on one real car** (driveline slack on the X-Trail). The car will get a real inspection, so the diagnosis tree can be checked against what the mechanic actually finds.
2. **Extract the component families** that slice needed.
3. **A second, very different machine** (a bicycle) to prove that the knowledge really carries over.
4. Only then, the **knowledge factory**: an AI-assisted pipeline from source to extraction to drafting to expert review to publication.

## Non-goals (for now)

- Replacing professional repair: safety-critical work stays with qualified mechanics
- Precise 3D models of real parts
- Republishing licensed manufacturer data
- A business model: prove the knowledge model first
