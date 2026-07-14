# pszn.dev

The public developer site for **PSZN** — *Pure Signal, Zero Noise* — the verification,
consent, and evidence engine at the core of the RLA Forge / NeuralForge / Garnet stack.

PSZN routes a request, scores its truth across independent models (model-free, so it works
over local open-weight models), gates consequential actions behind out-of-band human consent,
and emits a tamper-evident evidence record — before anything runs.

## What's here

A single self-contained static page (`index.html`) — zero dependencies, zero build step —
documenting:

- **The engine** — the 4-phase model-free consensus & divergence pipeline and the Forge Score.
- **Three-C identity** — Context / Consent / Credibility, the agent-authentication model.
- **The convergence** — how PSZN, Garnet, and Cryptographic Consent form one "no authority
  without evidence" layer.
- **Governed & local AI** — where verification scaffolding over local models reaches
  frontier-adequate, audit-superior quality (and, honestly, where it doesn't).
- **Status ledger** — a calibrated-honesty record of what is implemented vs. specified vs. planned.

## Deploy

Static site on Vercel — no build command, no framework, no environment variables.
Configuration lives in `vercel.json`. `index.html` is served verbatim.

The site is intentionally single-theme (dark) — an oscilloscope/signal-processing aesthetic
that embodies "pure signal, zero noise."

## License & IP

PSZN is published as an **open specification** — documented to be read, implemented, and
interoperated with. © 2026 Island Dev Crew.

## The stack

- [Garnet](https://github.com/island-dev-crew/garnet) — the capability-typed, agent-native language (Context).
- [NeuralForge.FM](https://github.com/Navigata1/NeuralForge.FM) — the verification-gated workspace.
- PSZN — the consensus engine core (Credibility) and the Three-C identity spec.
