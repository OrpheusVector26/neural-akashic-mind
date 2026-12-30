# Layer 1 — BCI / Neural Decoding

Part of Neural-Akashic Mind v1.0 (Cortex Field). Research and simulation only. No clinical, diagnostic, or therapeutic claims.

## Purpose
Turn recorded or simulated EEG into clean, labeled features the rest of the stack can use — without pretending a decoded signal is a thought, a diagnosis, or a person's intent.

## Flow
EEG source (simulated first) -> LSL stream -> MNE-Python preprocessing -> feature extraction / decoding (Braindecode, snn-eeg) -> labeled feature record for Layer 2

## Candidate tools
- OpenBCI — hardware path only; not required for simulation work
- MNE-Python — preprocessing, filtering, artifact handling
- Braindecode — deep-learning decoding models for EEG
- snn-eeg — spiking approaches to EEG classification

## Boundaries
- Simulation, recorded public datasets, hardware, and live human data are four different things. Every result must say which one it came from.
- No live human data without ethics/IRB review and informed consent. That gate is not optional and is not waived by this repo.
- Decoding accuracy is reported only from a named dataset and a reproducible run. No invented performance numbers.
- Confidence labels on claims: HIGH / MEDIUM / LOW / SPECULATIVE.

## License awareness
Check each dependency's license before embedding or redistributing it. Flag GPL/AGPL components explicitly; do not paste GPL code into this repo.

## Verification before anything is called "working"
1. A simulated or public-dataset run completes end to end.
2. Inputs, preprocessing steps, and labels are recorded with the output.
3. The same run repeated produces the same result, or the difference is explained.

## Open questions
- Which public EEG dataset is the first reference set?
- What feature record format does Layer 2 accept as its contract?
# Layer 2 — SNN / Neuromorphic

Part of Neural-Akashic Mind v1.0 (Cortex Field). Research and simulation only. No clinical, diagnostic, or therapeutic claims.

## Purpose
Process Layer 1's labeled features with spiking neural networks, so timing — not just values — carries information. This layer is where the stack tests whether spike-based processing earns its complexity over a conventional model.

## Flow
Labeled feature record (Layer 1) -> spike encoding -> SNN simulation or training -> NIR export -> neuromorphic hardware path OR simulation result -> event record for Layers 3–4

## Candidate tools
- snnTorch, SpikingJelly — PyTorch-based SNN training
- Nengo, Brian2 — simulation-first modeling
- BindsNET — biologically oriented SNN components
- NIR — interchange format toward neuromorphic hardware (e.g. Loihi/Lava)

## Three paths, kept separate
- A. Simulation only (Brian2 / Nengo) — the default. Runs anywhere, proves the model logic.
- B. PyTorch SNN (snnTorch / SpikingJelly) — training at scale, still not hardware.
- C. Hardware (Loihi/Lava) — requires explicit authorization and actual hardware access. A simulation result is never reported as a hardware result.

## Boundaries
- A conventional (non-spiking) baseline must exist before any claim that the SNN is better, faster, or more efficient.
- Energy and latency claims require measurement on the named target, not citation by analogy.
- Confidence labels on claims: HIGH / MEDIUM / LOW / SPECULATIVE.

## License awareness
Check each dependency's license before embedding or redistributing it. Flag GPL/AGPL components explicitly; do not paste GPL code into this repo.

## Verification before anything is called "working"
1. The SNN and the non-spiking baseline run on the same Layer 1 features.
2. Encoding scheme, timestep, and seed are recorded with the output.
3. NIR export, if claimed, is validated by re-importing it — not just by writing the file.

## Open questions
- Which encoding (rate, latency, delta) is the reference scheme?
- What event record format do Layers 3 and 4 accept as their contract?
# Layer 3 — Brain Twins / Connectome Models

Part of Neural-Akashic Mind v1.0 (Cortex Field). Research and simulation only. No clinical, diagnostic, or therapeutic claims. A model of a brain system is not that system, and is never presented as a copy of a person.

## Purpose
Hold structured models — connectomes, region-level dynamics, organism models — that Layers 1–2 events can be mapped onto and tested against, so hypotheses about structure can be checked in simulation before anyone claims they mean something.

## Flow
Event record (Layer 2) -> mapping onto a named model -> simulated dynamics -> comparison against the model's own published behavior -> annotated result for Layer 4

## Candidate tools / models
- The Virtual Brain (TVB) — whole-brain network simulation
- Digital Twin Brain — twin-model research direction
- Allen Institute V1 model — visual cortex circuit model
- CONFLY / Drosophila models — whole-organism connectome-scale simulation

## Boundaries
- Every model is named with its source, species, scale, and version. A fly connectome result says nothing direct about a human brain, and the write-up must not imply it does.
- "Twin" means a parameterized model for testing, not a replica of an individual. No personal data is fitted into a model in this repo.
- Agreement between simulation and a published result is reported with the difference, not rounded into a match.
- Confidence labels on claims: HIGH / MEDIUM / LOW / SPECULATIVE. Cross-species or cross-scale inferences start at SPECULATIVE until evidence moves them.

## License awareness
Models and datasets carry their own licenses and use terms, separate from code. Check both before embedding or redistributing; flag GPL/AGPL and non-commercial restrictions explicitly.

## Verification before anything is called "working"
1. The model loads from its named source and version, unmodified, first.
2. A published reference behavior is reproduced or the gap is documented.
3. Any parameter changed from the source model is listed with the reason.

## Open questions
- Which model is the first reference target — TVB, or a smaller organism model?
- What annotation format does Layer 4 store so a result can be traced back to model + version + parameters?
# Layer 4 — Akashic Memory / Knowledge Graph / Agents

Part of Neural-Akashic Mind v1.0 (Cortex Field). Research and simulation only. No clinical, diagnostic, or therapeutic claims.

## Purpose
Store what the other layers produce so it can be traced, questioned, and reused: every feature record, event, and model result kept with its source, confidence, and the exact run that made it. Memory here means provenance, not mysticism — if a claim cannot be traced to its evidence, it is labeled that way.

## Flow
Records from Layers 1–3 -> Memorose L0–L3 storage -> knowledge-graph linking (entities, relations, evidence) -> agent retrieval with citations -> Akashik Field sync (design stage)

## Candidate components
- Memorose — tiered memory storage (L0–L3)
- Akashik Protocol / Field sync — synchronization design; specified before it is built
- Knowledge graph — claims as nodes, evidence and derivation as edges
- Agents — retrieval and synthesis that must cite the records they used

## Boundaries
- Every stored claim carries: source, layer, run ID, timestamp, and confidence label (HIGH / MEDIUM / LOW / SPECULATIVE).
- An agent answer that cannot point to stored records is marked as ungrounded, not smoothed over.
- Simulation results, public-dataset results, hardware results, and live data are stored as different record types and never merged into one.
- No personal or health data is stored in this layer. If that ever changes, it needs its own consent and security design first — not a commit.

## License awareness
Check each dependency's license before embedding or redistributing it. Flag GPL/AGPL components explicitly; do not paste GPL code into this repo.

## Verification before anything is called "working"
1. A record written by one layer is read back by another with provenance intact.
2. Deleting or correcting a source record marks dependent claims instead of leaving them standing.
3. An agent query returns citations that resolve to real stored records.

## Open questions
- What is the minimum record schema all four layers share?
- Is Field sync needed before the single-node memory is proven? (Default answer: no.)
