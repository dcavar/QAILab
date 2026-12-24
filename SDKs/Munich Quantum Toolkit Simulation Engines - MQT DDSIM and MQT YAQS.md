---
title: "Munich Quantum Toolkit Simulation Engines - MQT DDSIM and MQT YAQS"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, quantum_simulation, decision_diagrams, tensor_networks, open_quantum_systems]
excerpt: "MQT DDSIM and MQT YAQS are the Munich Quantum Toolkit's main simulation engines, using decision diagrams for structured circuits and tensor networks for noisy, open quantum systems."
---

# Munich Quantum Toolkit Simulation Engines - MQT DDSIM and MQT YAQS

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Side-by-Side Comparison](#side-by-side-comparison)
- [MQT DDSIM: Decision-Diagram Circuit Simulation](#mqt-ddsim-decision-diagram-circuit-simulation)
- [MQT YAQS: Open Systems, Noise & Analog–Digital Dynamics](#mqt-yaqs-open-systems-noise--analogdigital-dynamics)
- [Picking Between Them in Practice](#picking-between-them-in-practice)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

MQT DDSIM and MQT YAQS are the two primary classical simulation engines in the [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)—DDSIM compresses structured quantum circuits with decision diagrams, while **YAQS** simulates open quantum systems, noisy circuits, and hardware dynamics using tensor networks and stochastic trajectories. [1](https://www.nature.com/articles/s41467-025-66846-x), [2](https://mqt.readthedocs.io/projects/yaqs/latest/), [3](https://github.com/munich-quantum-toolkit/yaqs), [4](https://github.com/munich-quantum-toolkit/ddsim), [5](https://arxiv.org/pdf/2405.17543)

| | |
|---|---|
| **Developer** | Chair for Design Automation, [Technical University of Munich](https://www.tum.de/en/), with MQSC |
| **Version checked** | DDSIM 2.7.0 (12 October 2026); YAQS 0.7.0 (13 October 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None; simulation only |

## Side-by-Side Comparison

|Dimension|MQT DDSIM (`mqt.ddsim`)|MQT YAQS (`mqt.yaqs`)|
|---|---|---|
|****Core representation****|Decision diagrams (built on [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s C++ DD engine)|Tensor networks (e.g., MPS/MPO) + Monte Carlo / trajectory unraveling|
|****Primary strengths****|Structured circuits with amplitude redundancy (GHZ, QFT, Grover, unitaries, exact expectations)|Open quantum systems, noisy digital/analog/hybrid evolution, hardware-realistic Hamiltonians|
|****Inputs & formats****|[Qiskit](/SDKs/Qiskit) `QuantumCircuit`, OpenQASM 2/3, QIR (Base/Adaptive)|[Qiskit](/SDKs/Qiskit) circuits, OpenQASM 2 (and optional OpenQASM 3), custom Hamiltonians & noise models|
|****Outputs & primitives****|Counts, Sampler V2, uncollapsed statevectors, unitaries, exact `DDEstimator` / sampled Estimator V2|Expectation trajectories, shot-based readout, memory/noise characterization, equivalence checks|
|****Best fit when****|You want exact/compact circuit verification or fast sampling without \(2^{n}\) dense arrays|You care about Lindblad dissipation, decoherence, analog-digital pulses, or digital twins|

## MQT DDSIM: Decision-Diagram Circuit Simulation

DDSIM shines when a circuit's state or unitary has enough symmetry/redundancy to collapse exponentially many entries into shared decision-diagram nodes. [1](https://mqt.readthedocs.io/projects/ddsim/latest/simulation.html), [2](https://dl.acm.org/doi/full/10.1145/3491246), [3](https://arxiv.org/pdf/2405.17543)

- **Typical usage:** Install with `uv pip install mqt.ddsim` (or `pip install mqt-ddsim`), then either drive `CircuitSimulator` directly or plug into [Qiskit](/SDKs/Qiskit) (`SamplingSimulatorBackend`, `Sampler V2`, `DDEstimator`).
- **Caveat:** High-entanglement, random-looking circuits blow up DD sizes—at which point dense or tensor-network methods usually win. Also note that v3 docs highlight [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s DD engine for sampling, statevectors, unitaries, and QIR, while legacy v2 lines carried extra specialized/noise modes.
- **Docs & code:** [MQT DDSIM documentation](https://mqt.readthedocs.io/projects/ddsim) and [munich-quantum-toolkit/ddsim on GitHub](https://github.com/munich-quantum-toolkit/ddsim). [1](https://github.com/munich-quantum-toolkit/ddsim), [2](https://github.com/munich-quantum-toolkit/ddsim/blob/main/docs/installation.md?plain=true), [3](https://mqt.readthedocs.io/projects/ddsim/stable/simulators/CircuitSimulator.html), [4](https://mqt.readthedocs.io/projects/ddsim/latest/simulation.html), [5](https://pypi.org/project/mqt-ddsim/), [6](https://mqt.readthedocs.io/projects/ddsim)

## MQT YAQS: Open Systems, Noise & Analog–Digital Dynamics

YAQS (pronounced "yaks") is built around **tensor jump / trajectory methods** for Lindbladian open-system dynamics—including work scaling spin/lattice models to large counts via parallelized trajectories and MPS compression. [1](https://mqt.readthedocs.io/projects/yaqs/latest/), [2](https://www.nature.com/articles/s41467-025-66846-x), [3](https://github.com/munich-quantum-toolkit/yaqs)

- **Typical usage:** Install `mqt.yaqs`, define a `State`, a `Hamiltonian` (analog) or `QuantumCircuit` (digital/hybrid), a `NoiseModel`, and `AnalogSimParams` / `StrongSimParams` (with presets like `"fast"` to balance accuracy and runtime).
- **Beyond raw simulation:** Includes tools for environmental memory characterization, noise learning, circuit equivalence under noise, and experimental non-Markovian surrogates.
- **Docs & code:** [MQT YAQS documentation](https://mqt.readthedocs.io/projects/yaqs/latest/) and [munich-quantum-toolkit/yaqs on GitHub](https://github.com/munich-quantum-toolkit/yaqs). [1](https://github.com/munich-quantum-toolkit/yaqs), [2](https://mqt.readthedocs.io/projects/yaqs/latest/), [3](https://pypi.org/project/mqt-yaqs/), [4](https://qcrepository.org/2607.77352)

## Picking Between Them in Practice

1. **Exact unitary / noiseless algorithm check on moderate-to-large structured circuits:** Start with **DDSIM**.
2. **1D/quasi-1D spin chains, pulse/Hamiltonian drives, or T₁/T₂-style open-system studies:** Reach for **YAQS**.
3. **[QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) / HPC pipelines:** Use DDSIM when you need a fast DD-backed QIR/circuit device target in [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), and YAQS offline/alongside for noise calibration and digital-twin modeling. [1](https://qcrepository.org/2607.77352), [2](https://github.com/munich-quantum-toolkit/yaqs), [3](https://github.com/munich-quantum-toolkit/ddsim), [4](https://www.nature.com/articles/s41467-025-66846-x), [5](https://mqt.readthedocs.io/projects/yaqs/latest/), [6](https://mqt.readthedocs.io/projects/ddsim/latest/simulation.html), [7](https://dl.acm.org/doi/full/10.1145/3491246), [8](https://arxiv.org/pdf/2405.17543)

## The Pipeline

| Step | Tool |
|---|---|
| **Load** a circuit or Hamiltonian | [Qiskit](/SDKs/Qiskit) or OpenQASM; YAQS also takes a `Hamiltonian` |
| **Add** noise, if needed | `NoiseModel` in YAQS |
| **Choose** the engine | DDSIM for structured circuits, YAQS for open systems |
| **Run** | Decision diagrams (DDSIM) or tensor-network trajectories (YAQS) |
| **Read** results | Counts and statevectors (DDSIM) or expectation values over time (YAQS) |

## When to Choose It

- **Choose DDSIM** for structured circuits, and **YAQS** for noise and continuous dynamics.
- **Look elsewhere** for dense simulation ([Qulacs](/SDKs/Qulacs), [QuEST](/SDKs/QuEST)) or small open systems ([QuTiP](/SDKs/QuTiP)).

## Sources

- [MQT DDSIM documentation](https://mqt.readthedocs.io/projects/ddsim)
- [munich-quantum-toolkit/ddsim on GitHub](https://github.com/munich-quantum-toolkit/ddsim)
- [MQT YAQS documentation](https://mqt.readthedocs.io/projects/yaqs/latest/)
- [munich-quantum-toolkit/yaqs on GitHub](https://github.com/munich-quantum-toolkit/yaqs)
- [Client Challenge](https://www.nature.com/articles/s41467-025-66846-x)
- [arxiv.org / 2405.17543](https://arxiv.org/pdf/2405.17543)
- [Simulation - MQT DDSIM 3.0.0.dev0 documentation](https://mqt.readthedocs.io/projects/ddsim/latest/simulation.html)
- [dl.acm.org / 3491246](https://dl.acm.org/doi/full/10.1145/3491246)
- [ddsim/docs/installation.md at main · munich-quantum-toolkit/ddsim · GitHub](https://github.com/munich-quantum-toolkit/ddsim/blob/main/docs/installation.md?plain=true)
- [Circuit Simulator - MQT DDSIM 2.7.0 documentation](https://mqt.readthedocs.io/projects/ddsim/stable/simulators/CircuitSimulator.html)
- [Client Challenge](https://pypi.org/project/mqt-ddsim/)
- [Client Challenge](https://pypi.org/project/mqt-yaqs/)
- [MQT YAQS · Tool · QCR](https://qcrepository.org/2607.77352)

See also: [SDKs](/SDKs/)


