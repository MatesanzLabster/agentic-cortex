# 0001. Declarative Graph Activity Engine with 3D Scene and 2D Glass Layer

Labster needs to author interactive learning activities much faster than traditional Unity simulations while keeping them strictly verifiable by AI agents and eventually embeddable in the TypeScript Portal. We decided to build Agentic Cortex in strict TypeScript around a pure, UI-agnostic core (typed Activity Graph + deterministic Verifier) paired with a React + Three.js web player that stacks a declarative 2D Glass Layer (supporting both Screen-Anchored and World-Anchored UI Blocks) over a 3D Scene canvas from day one.

## Considered Options

- **Generated per-activity code (React/HTML micro-apps)**: Rejected because free-form code makes deterministic verification of reachability, solvability, and valid answers unreliable.
- **Pure 2D player first, 3D added later**: Rejected because long-term activities mix 3D cinematics/scenes with 2D interactive overlays, and retrofitting a 3D canvas plus World-Anchored projection later is costly.
- **Rust/WASM core + TypeScript player**: Rejected for the MVP because the core bottleneck is semantic and state-graph verification rather than CPU performance, and maintaining two toolchains adds friction without solving content or graph verification.
- **Built-in LLM pedagogical/scientific verifier**: Excluded from this tool's scope because scientific and pedagogical review happens upstream during course and Learning Objective planning; this repo enforces deterministic structural and logical soundness.

## Consequences

- The core engine, schema, and Verifier run headlessly in Node with zero React or Three.js dependencies, enabling fast unit, property-based, and CI verification.
- Every Activity must reference Assets through a closed Asset Catalog resolved via an `AssetResolver` interface (local in the MVP, swappable for an external CMS or asset service later).
- Authoring is exposed via a deterministic CLI wrapped by a thin MCP server plus a live-reloading local preview, allowing a Product Manager to author and iterate using only Claude without a custom chat UI.
