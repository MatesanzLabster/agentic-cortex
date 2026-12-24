# Agentic Cortex

A declarative, verifiable authoring and runtime system for creating interactive Labster learning activities in physics, biology, and chemistry.

## Language

### Curriculum and Pedagogy

**Unit**:
A thematic module within a course that groups related **Learning Objectives** and **Activities**.
_Avoid_: Chapter, module, week

**Learning Objective**:
A measurable skill or concept a student is expected to master within a **Unit**, linked to one or more **Activities**.
_Avoid_: Goal, outcome, topic, LO (in prose)

**Stage**:
The educational role an **Activity** plays in Labster's mixed-immersion progression: `Know It`, `Get It`, `Do It`, `Apply It`, or `Prove It`.
_Avoid_: Phase, Bloom level, tier

**Activity**:
A self-contained, assignable interactive learning experience defined declaratively, targeting one or more **Learning Objectives** at a given **Stage**.
_Avoid_: Exercise, task, mini-lab, game, simulation (reserve "simulation" for legacy Unity virtual labs)

**Score**:
A minimal numeric measure of student performance tracked across an **Activity** and emitted upon completion.
_Avoid_: Grade, points, XP

### Graph and Runtime

**Activity Graph**:
The directed state graph of typed **Nodes** and transitions that governs the deterministic flow and branching of an **Activity**.
_Avoid_: Flow, script, timeline, tree

**Node**:
A single typed step inside an **Activity Graph** (such as a question, branch, feedback, scene interaction, or completion step) with explicit inputs, state transitions, and exit rules.
_Avoid_: Step, screen, card, state

**Scene**:
The 3D world rendered beneath the **Glass Layer**, containing camera presets, lighting, animations, and placed **Assets**.
_Avoid_: Canvas, viewport, stage, environment

**Glass Layer**:
The 2D presentation layer stacked in front of the **Scene** camera, composed of declarative **UI Blocks** that are either **Screen-Anchored** or **World-Anchored**.
_Avoid_: HUD (for the whole layer), overlay layer, DOM layer

**UI Block**:
A reusable, declarative 2D presentation primitive (such as a layout, panel, text, choice list, slider, readout, or button) composed by **Nodes** inside the **Glass Layer**.
_Avoid_: Widget, component, element

**Screen-Anchored**:
A **UI Block** positioned relative to the viewport, independent of 3D coordinates in the **Scene**.
_Avoid_: Fixed UI, static overlay

**World-Anchored**:
A **UI Block** bound to a 3D object or coordinate in the **Scene** and projected into 2D screen pixels each frame.
_Avoid_: 3D label, floating tag, billboard

### Assets and Verification

**Asset**:
An external media resource referenced by ID in an **Activity**, including 3D models, images, and audio files.
_Avoid_: File, mesh, media, resource

**Asset Catalog**:
The closed, typed registry of available **Assets** that an **Activity** is allowed to reference, resolved through an externalizable boundary.
_Avoid_: Asset folder, library, manifest

**Verifier**:
The deterministic checker that proves an **Activity** is structurally and logically sound (reachability, solvability without dead ends, valid references, and **Learning Objective** coverage) before rendering.
_Avoid_: Linter, validator, AI reviewer
