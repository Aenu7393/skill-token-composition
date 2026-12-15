# Skill Token Composition
### Robot motion generation through continuous Skill Token activation

**DAIGO NAMIKI** · Yamada Laboratory, Graduate School of Information Sciences, Tohoku University  
**Research in progress** · Snapshot: 2026-12-15

[Video demonstrations](https://daigo-skill-token-stacking.netlify.app/) · [Japanese](README.md) · [Experiments](docs/experiments.md) · [Method](docs/method.md)

## Overview

Different robot behaviors may share finer motion components. This project investigates learnable Skill Tokens as candidate components, controlled by independently predicted continuous activation coefficients. The goal is to study shared motion representations, activation interventions and reuse across behaviors.

Skill information and activation strength play different roles. In the LIBERO M5 variant, activations gate the Skill Token input and projected Attention Values, while Skill Token representations are updated within the decoder.

![Basic LIBERO M5 framework](assets/libero_m5_framework.svg)

This diagram describes the LIBERO variant. Historical D3IL models have different architectures and training procedures; their results are not presented as evidence from the same model.

## Evidence and current status

- **D3IL Stacking:** motion-conditioned activation statistics, response consistency across layouts, single-coefficient interventions and saved parent-bank swap videos.
- **Descriptive motion classification:** balanced accuracy averaged over three seeds is 13.2% for one selected coefficient, 48.2% for all36 coefficients and 51.5% for State history. Classifiers were fitted and evaluated on the same DEV100 data. These are in-sample descriptive results, not held-out generalization.
- **LIBERO-Long pilot:** the basic M1 obtains26/50 successes (52%) and M5 obtains17/50 (34%) under our frozen-encoder protocol. This does not demonstrate an overall success-rate advantage for M5. Full M1–M5 results and conditions are in [the experiment record](docs/experiments.md).
- **In progress:** performance exploration and parent-bank holding experiments.
- **Planned:** learning new tasks by adding a small number of Skill Tokens while preserving existing behavior, and evaluating held-out semantic combinations.

[View the parent-activation swap videos](https://daigo-skill-token-stacking.netlify.app/). The featured D3IL v28 example uses the same receiver State with different saved parent activations; it is one representative example among10 intervention conditions, not evidence of universal semantic transfer.

## Release scope

This initial repository contains original research descriptions, analysis figures, video links and completed pilot-result snapshots. Training/evaluation code and checkpoints are being prepared for release. No installation or reproduction command is claimed for code that is not yet included.

The LIBERO pilot uses20 demonstrations per task, one training seed, five rollouts per task, history10, an8-Action prediction and2-Action execution interval. It is not an official STAR or QueST paper reproduction. Unused demonstrations of known tasks are not treated as unseen tasks.

See [release status](docs/release_status.md), [provenance](results/provenance.json), [the roadmap](docs/roadmap.md) and [references](docs/references.md).

README organization was informed by the official [STAR](https://github.com/iLearn-Lab/ICML25-STAR) and [QueST](https://github.com/pairlab/QueST) repositories. Text and diagrams were prepared for this project. The research uses [D3IL](https://github.com/ALRhub/d3il) and [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO).
