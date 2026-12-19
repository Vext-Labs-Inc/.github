# Vext Labs

**We build JUWEL, a personal AI.** [juwel.ai](https://juwel.ai) · [vextlabs.ai](https://vextlabs.ai)

JUWEL is a personal AI: one assistant that does things for you when you talk to it, and
that remembers you. It is in beta at [juwel.ai](https://juwel.ai), with a Mac app.
We are open-sourcing JUWEL the product, version 6 and later, here on GitHub. The model
behind it stays closed: its weights, training and data are not part of the release.

Nothing from that release is published yet. Repositories appear here only after a
security review of the code that runs live.

## What is public today

| Repository | What it is |
|---|---|
| [`juwel-zip`](https://github.com/Vext-Labs-Inc/juwel-zip) | A lossless file compressor driven by a small neural model. Preregistered and independently reviewed: 36–52% smaller than `xz` on 3 of 3 test files, with the model not counted. The write-up says what it does not show. Apache-2.0 |
| [`juwel-results`](https://github.com/Vext-Labs-Inc/juwel-results) | Measured results with receipts. Each note says what the result does not show. CC BY 4.0 |
| [`juwel-os-v2-shell`](https://github.com/Vext-Labs-Inc/juwel-os-v2-shell) | The JUWEL OS v2.0 shell, retired in 2026: a chat panel, a workflow canvas and a receipt strip, runnable on a simulated driver. MIT |
| [`theron-agent-sdk`](https://github.com/Vext-Labs-Inc/theron-agent-sdk) | An open-source agent SDK: a council of domain specialists, deterministic verifier kernels, and signed integrations. Any model, any provider. MIT |
| [`vext-shield`](https://github.com/Vext-Labs-Inc/vext-shield) | A detection suite for prompt injection and related attacks on AI agent skills. MIT |
| [`vext-pentest-7b`](https://github.com/Vext-Labs-Inc/vext-pentest-7b) | An older 7B model for penetration-testing workflows. Archived. Apache-2.0 |
| [`stoa`](https://github.com/Vext-Labs-Inc/stoa) | Stoa, an open specification for agent-readable SaaS, in one repository: the spec, runtime, SDKs, conformance suite and registry. Spec CC BY 4.0, code Apache-2.0 |
| [`research`](https://github.com/Vext-Labs-Inc/research) | Preprints with their LaTeX sources, figure code and experiment ledger. Papers and data CC BY 4.0, scripts Apache-2.0 |
| [`games`](https://github.com/Vext-Labs-Inc/games) | Browser and Godot game prototypes: Witchygame, SANDGAME and the Witchkind prototypes. MIT code, CC0 assets credited |
| [`securityflash_agents`](https://github.com/Vext-Labs-Inc/securityflash_agents) | The agent service of an earlier security product: an LLM-driven web and API testing agent with a scope-enforcing orchestrator. For use only on systems you own or may test. No model weights or training code. MIT |
| [`SecurityFlash_executor-orchestrator`](https://github.com/Vext-Labs-Inc/SecurityFlash_executor-orchestrator) | The Kubernetes job orchestrator of the same product: one job per task in a tenant namespace. The control plane is not included. MIT |
| [`project-spark`](https://github.com/Vext-Labs-Inc/project-spark) | The React and TypeScript front end of an earlier Vext security platform. It needs a back end that is not included. For use only on systems you own or may test. MIT |
| [`juwel-face-v1`](https://github.com/Vext-Labs-Inc/juwel-face-v1) | The first face of JUWEL, retired: the chat screen as static HTML, CSS and JavaScript. It is the interface only, with no back end. MIT |
| [`appless-trust-layer`](https://github.com/Vext-Labs-Inc/appless-trust-layer) | A fork of Thesys' AppLess generative-UI phone app with a trust layer added: URL and deep-link guards, risk-tiered actions with a receipt log and confirmation sheet, SSE stream hardening, and a GenUI scorecard. MIT; upstream notice kept |
| [`process-painting`](https://github.com/Vext-Labs-Inc/process-painting) | Three stroke-based painters (curved Hertzmann-style strokes, a bristle brush, a layered likeness variant) that turn a portrait you supply into a painting and a time-lapse video. Code only: no images, because the experiments used a press photograph we cannot license. MIT |
| [`film-engine`](https://github.com/Vext-Labs-Inc/film-engine) | A Python engine for films drawn entirely in code: a film-look post pass, procedural scenes (ray-traced Saturn, eclipse, galaxy, Mandelbrot) and a narration, score and mix toolchain. Partly verified; see its README. MIT |
| [`sentry-benchmarks`](https://github.com/Vext-Labs-Inc/sentry-benchmarks) | Claimed April 2026 scores for Sentry-78B-v4 with the HumanEval-Plus score withdrawn (re-runs: 68.3% and 61.0%), the other scores never re-verified, and the audit file so anyone can re-grade. Weights are not released. CC BY 4.0 |
| [`securityflash_frontend`](https://github.com/Vext-Labs-Inc/securityflash_frontend) | The front end of an earlier security product. It needs a back end that is not included. For use only on systems you own or may test. MIT |
| [`stoa-spec`](https://github.com/Vext-Labs-Inc/stoa-spec) and the `stoa-*` repositories | The earlier Stoa repositories (spec, SDK, bus, edge, graph, identity, conformance). Archived stubs that point to `stoa`. Spec CC BY 4.0, code Apache-2.0 |
| [`wifipineapplepager-themes`](https://github.com/Vext-Labs-Inc/wifipineapplepager-themes) | A fork of the Hak5 theme repository. Archived |

## Research

We publish measured results, negative ones included, and we say what each one does not
show.

- Notes with receipts: [`juwel-results`](https://github.com/Vext-Labs-Inc/juwel-results)
  and the [`juwel-zip`](https://github.com/Vext-Labs-Inc/juwel-zip) preregistration and review.
- Preprints with DOIs, CC BY 4.0: the
  [Vext Labs community on Zenodo](https://zenodo.org/communities/vext-labs).
- More at [vextlabs.ai/research](https://vextlabs.ai/research).

## Contact

Write to **juwel@vextlabs.ai**. It is the one inbox listed on
[vextlabs.ai/contact](https://vextlabs.ai/contact). For a bug or a question about code
here, open an issue on that repository.
