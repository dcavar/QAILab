---
title: "Munich Quantum Toolkit QMAP - MQT QMAP"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, quantum_compiler, qubit_mapping, circuit_optimization, open_source]
excerpt: "MQT QMAP is the Munich Quantum Toolkit's library for compiling, mapping, and optimizing quantum circuits for superconducting, neutral-atom, and photonic hardware."
---

# Munich Quantum Toolkit QMAP - MQT QMAP

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Capabilities](#core-capabilities)
- [The Pipeline](#the-pipeline)
- [Python Quickstart (Qiskit Integration)](#python-quickstart-qiskit-integration)
- [Practical Caveats & Resources](#practical-caveats--resources)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

MQT QMAP (`mqt.qmap`) is the [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s open-source C++20 and Python library for compiling, mapping, and optimizing quantum circuits across superconducting, neutral-atom, and photonic hardware architectures. It slots directly into [Qiskit](/SDKs/Qiskit) (v2.1+) workflows to lower logical circuits onto physical device constraints. [1](https://github.com/munich-quantum-toolkit/qmap), [2](https://github.com/munich-quantum-toolkit/qmap/blob/main/docs/index.md)

| | |
|---|---|
| **Developer** | Chair for Design Automation, [Technical University of Munich](https://www.tum.de/en/), with MQSC |
| **Version checked** | 3.11.0 (12 October 2026) |
| **Languages** | C++20 and Python 3.11 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None directly; compiles for superconducting, neutral-atom and photonic devices |

## Core Capabilities

|Module / Feature|What It Does|Techniques & Constraints|
|---|---|---|
|****Superconducting Circuit Mapping****|Assigns logical qubits to physical qubits and inserts SWAPs to satisfy coupling maps|**Exact** (MaxSAT/SMT via Z3; SWAP-optimal up to ~8 qubits / ~1,000 gates) and **Heuristic** (A*-search for larger devices)|
|****Clifford Synthesis & Optimization****|Synthesizes circuits from stabilizer/destabilizer tableaus or compresses existing Clifford blocks|SAT-based depth/gate-optimal synthesis, plus a heuristic layer splitter (`split_size`) for larger circuits|
|****Neutral-Atom Compilation****|Compiles logical state preparation and zoned neutral-atom layouts with atom shuttling|Routing-aware placement across storage and entanglement zones|
|****Photonics Compilation****|Compiles subcircuits tailored to photonic hardware architectures|Hardware-specific subcircuit mapping and decomposition|

## The Pipeline

| Step | Tool |
|---|---|
| **Load** a circuit | [Qiskit](/SDKs/Qiskit) `QuantumCircuit` |
| **Describe** the device | A [Qiskit](/SDKs/Qiskit) backend or coupling map |
| **Map** qubits and insert SWAPs | Exact (MaxSAT) or heuristic (A*) mapper |
| **Optimize** Clifford blocks | `optimize_clifford` |
| **Check** the outcome | [Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC) |

## Python Quickstart (Qiskit Integration)

Install via `pip install mqt-qmap` (or `uv pip install mqt.qmap`). Here is a compact original example mapping a circuit and optimizing a Clifford block: [1](https://github.com/munich-quantum-toolkit/qmap), [2](https://pypi.org/project/mqt-qmap/)

```python
from qiskit import QuantumCircuit
from qiskit.providers.fake_provider import GenericBackendV2
from mqt.qmap.plugins.qiskit.sc import compile
from mqt.qmap.plugins.qiskit.clifford_synthesis import optimize_clifford

backend = GenericBackendV2(num_qubits=4, coupling_map=[[0, 1], [1, 2], [2, 3]])
mapped_qc, _ = compile(QuantumCircuit(3), arch=backend)
opt_qc, _ = optimize_clifford(mapped_qc, heuristic=True)
```

## Practical Caveats & Resources

- **Solver scaling:** Exact MaxSAT mapping guarantees minimal SWAP counts, while heuristic A* mapping scales to larger backends where Z3 times out.
- **Destabilizer tracking:** When optimizing standalone Clifford subcircuits inside a larger non-Clifford program, keep `include_destabilizers=True` so full unitary behavior is preserved rather than just stabilizer state preparation.
- **Docs & source:** Check the [MQT QMAP documentation](https://mqt.readthedocs.io/projects/qmap) for guides on superconducting mapping, [Clifford synthesis](https://mqt.readthedocs.io/projects/qmap/stable/synthesis.html), and neutral-atom compilers, or inspect the [MQT QMAP GitHub repo](https://github.com/munich-quantum-toolkit/qmap). [1](https://mqt.readthedocs.io/projects/qmap/stable/synthesis.html), [2](https://github.com/munich-quantum-toolkit/qmap), [3](https://arxiv.org/html/2301.11935v1)

## When to Choose It

- **Choose it** for provably minimal SWAP counts on small circuits, or for zoned neutral-atom compilation.
- **Look elsewhere** for quick routing of large circuits: [Qiskit](/SDKs/Qiskit)'s SABRE.

## Sources

- [MQT QMAP documentation](https://mqt.readthedocs.io/projects/qmap)
- [Clifford synthesis](https://mqt.readthedocs.io/projects/qmap/stable/synthesis.html)
- [MQT QMAP GitHub repo](https://github.com/munich-quantum-toolkit/qmap)
- [qmap/docs/index.md at main · munich-quantum-toolkit/qmap · GitHub](https://github.com/munich-quantum-toolkit/qmap/blob/main/docs/index.md)
- [Client Challenge](https://pypi.org/project/mqt-qmap/)
- [MQT QMAP: Efficient Quantum Circuit Mapping](https://arxiv.org/html/2301.11935v1)

See also: [SDKs](/SDKs/)


