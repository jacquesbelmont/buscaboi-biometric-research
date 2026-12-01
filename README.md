# BuscaBoi | Mobile Bovine Biometric Research

**Research proposal · Computer vision · MobileNetV3 · Metric learning · Animal identification**

Research proposer: **Jacques Yves Silva Belmont**. Status: experimental research proposal, work in progress. No validated results, published paper, DOI or institutional affiliation is claimed.

## Research objective

Investigate whether lightweight MobileNetV3 adaptations can produce discriminative bovine muzzle embeddings suitable for on-device identification. The proposed evaluation considers lighting, pose and capture distance, generalization to unseen animals, and computational efficiency on mobile devices.

## Proposed research workflow

```mermaid
flowchart LR
 A[Image capture] --> B[Preprocessing]
 B --> C[Lightweight neural network]
 C --> D[Metric learning embeddings]
 D --> E[Identity evaluation]
 D --> F[Mobile inference benchmark]
```

The diagram represents the planned experimental design, not a validated deployed system.

## Research documentation

| Resource | Purpose |
|---|---|
| [Proposal](paper/proposta.md) | Research question, abstract and introduction |
| [Literature](literature/referencias.md) | Initial references |
| [Protocol](experiments/protocolo.md) | Experimental design |
| [Dataset governance](datasets/README.md) | Data handling and documentation |
| [iOS inference plan](mobile/ios/README.md) | Mobile deployment experiments |
| [Roadmap](ROADMAP.md) | Planned milestones |
| [Research policy](RESEARCH_POLICY.md) | Publication and reproducibility |

## Repository structure

```text
paper/                 Manuscript and proposal
literature/            References
datasets/              Data protocols
src/preprocessing/     Image processing
src/models/            Reference architectures
src/metric_learning/   Representation learning
src/training/          Training
src/evaluation/        Biometric metrics
experiments/           Protocols and configurations
benchmarks/            Mobile performance
mobile/ios/            Experimental inference
tests/                 Tests
results/               Verifiable results
```

## Reproducibility and scope

Review the experimental protocol and dataset policy before attempting reproduction. The research repository is separate from the commercial BuscaBoi product and does not contain proprietary product code, private datasets or redistributed weights. The structure is not evidence of biometric accuracy.

## Citation and license

Use [CITATION.cff](CITATION.cff) to cite the proposal. Licensing of future components remains subject to ownership and dependency review, as stated in the research policy. No open-source license is implied.

[Researcher's GitHub profile](https://github.com/jacquesbelmont)
