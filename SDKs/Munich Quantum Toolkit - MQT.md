---
title: "Munich Quantum Toolkit - MQT"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, design_automation, quantum_compiler, circuit_verification, quantum_simulation, open_source]
excerpt: "The Munich Quantum Toolkit is an open-source suite of quantum design automation software for simulation, compilation, verification, and error correction."
---

# Munich Quantum Toolkit - MQT

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Backbone: MQT Core](#backbone-mqt-core)
- [Key Tools Across the Stack](#key-tools-across-the-stack)
- [How MQT Fits with MQSS and QDMI](#how-mqt-fits-with-mqss-and-qdmi)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

MQT (the Munich Quantum Toolkit) is an open-source suite of quantum design automation software developed primarily by the Chair for Design Automation at the [Technical University of Munich](https://www.tum.de/en/) ([TUM](https://www.tum.de/en/)) with support from Munich Quantum Software Company (MQSC) as part of the [Munich Quantum Valley](https://www.munich-quantum-valley.de/) ([MQV](https://www.munich-quantum-valley.de/)) ecosystem. Instead of focusing on a single SDK, it treats quantum software engineering like electronic design automation (EDA)—covering simulation, compilation, verification, error correction, physical design, and benchmarking. [1](https://mqt.readthedocs.io/), [2](https://github.com/cda-tum/mqt-core), [3](https://www.munich-quantum-valley.de/research/research-areas/mqss), [4](https://www.cda.cit.tum.de/research/quantum/mqt/), [5](https://mqt.readthedocs.io/en/latest/overview.html)

| | |
|---|---|
| **Developer** | Chair for Design Automation, [Technical University of Munich](https://www.tum.de/en/), with MQSC |
| **Version checked** | `mqt-core` 4.2.1 (15 November 2026); tools are versioned separately |
| **Languages** | C++20 and Python 3.11 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | Through [QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) devices and SDK adapters |

### Backbone: MQT Core

**MQT Core** is the shared C++20 and Python foundation under the toolkit. In its v4 generation, it centers on: [1](https://github.com/lsschmid/mqt-core), [2](https://github.com/cda-tum/mqt-core)]

- **MQT Compiler Collection ([MLIR](https://mlir.llvm.org/)/[LLVM](https://llvm.org/)):** Structured compiler representations, passes, and format exchange ([Qiskit](/SDKs/Qiskit), OpenQASM, QIR, `jeff`).
- **Data structures & core engines:** Decision diagrams (DDs), ZX-calculus helpers, and SAT-based methods.
- **[QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) & HPC hooks:** Client/driver layers for discovering devices, submitting jobs, and integrating with external SDKs and schedulers. [1](https://github.com/munich-quantum-toolkit/core/blob/main/docs/glossary.md), [2](https://mqt.readthedocs.io/projects/core), [3](https://github.com/cda-tum/mqt-core), [4](https://www.munich-quantum-valley.de/research/research-areas/mqss), [5](https://www.cda.cit.tum.de/flyers/mqt_flyer.pdf), [6](https://www.emergentmind.com/topics/munich-quantum-toolkit-mqt)

### Key Tools Across the Stack

|Layer|Package / Tool|What It Does|
|---|---|---|
|****Backbone****|**MQT Core** (`mqt.core`)|[MLIR](https://mlir.llvm.org/)/[LLVM](https://llvm.org/) compiler collection, DDs, QIR/[QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) integration, and benchmarks|
|****Simulation****|**[MQT DDSIM](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS)** & **[MQT YAQS](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS)**|Decision-diagram circuit simulation; open-quantum-system and noisy hardware simulation|
|****Compilation****|**[MQT QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP)** & **MQT Predictor**|Qubit mapping/routing and Clifford synthesis; selecting compilation options|
|****Verification****|**[MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC)** & **MQT Debugger**|Equivalence checking (including parameterized circuits) and circuit debugging|
|****Error Correction****|**[MQT QECC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Error-Correction%20Codes%20-%20MQT%20QECC)**|Quantum error-correcting codes, decoding, and fault-tolerant tooling|
|****Hardware-Specific****|**MQT IonShuttler**, **MQT Qudits**, **MQT SyReC**|Ion-trap shuttling schedules, qudit compilation, and reversible circuit/oracle synthesis|
|****Benchmarks & Apps****|**MQT Bench** & **MQT ProblemSolver**|Multi-level circuit benchmark suites and problem-solving workflows|

### How MQT Fits with MQSS and QDMI

- **MQT** supplies the algorithms, IRs, simulators, compilers, and verifiers.
- **[MQSS](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS) (Munich Quantum Software Stack)** is the broader hybrid/HPC deployment architecture (for instance at LRZ) that wires frontends, compilers, schedulers, and hardware together.
- **[QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI)** is the C11 hardware-management interface inside that stack so compilers and runtimes can query devices and run jobs without vendor lock-in. [1](https://www.munich-quantum-valley.de/research/research-areas/mqss), [2](https://mqt.readthedocs.io/), [3](https://github.com/munich-quantum-toolkit/core/blob/main/docs/glossary.md), [4](https://www.cda.cit.tum.de/research/quantum/mqt/), [5](https://arxiv.org/abs/2509.02674), [6](https://www.alphaxiv.org/abs/2509.02674)

For a full index and guides, see [The MQT Handbook](https://mqt.readthedocs.io/), the [MQT Core GitHub repository](https://github.com/cda-tum/mqt-core), or the [Munich Quantum Valley MQSS overview](https://www.munich-quantum-valley.de/research/research-areas/mqss). [1](https://github.com/cda-tum/mqt-core), [2](https://mqt.readthedocs.io/), [3](https://www.munich-quantum-valley.de/research/research-areas/mqss)

## The Pipeline

| Step | Tool |
|---|---|
| **Load** a circuit | MQT Core, from [Qiskit](/SDKs/Qiskit), OpenQASM or QIR |
| **Map** it to a device | [Munich Quantum Toolkit QMAP - MQT QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP) |
| **Verify** the result | [Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC) |
| **Simulate** it | [Munich Quantum Toolkit Simulation Engines - MQT DDSIM and MQT YAQS](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS) |
| **Protect** it with error correction | [Munich Quantum Toolkit Quantum Error-Correction Codes - MQT QECC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Error-Correction%20Codes%20-%20MQT%20QECC) |

## When to Choose It

- **Choose it** for provably correct or optimal compilation steps, used one at a time or together.
- **Look elsewhere** for a single all-in-one SDK: [Qiskit](/SDKs/Qiskit).

## Sources

- [The MQT Handbook](https://mqt.readthedocs.io/)
- [MQT Core GitHub repository](https://github.com/cda-tum/mqt-core)
- [Munich Quantum Valley MQSS overview](https://www.munich-quantum-valley.de/research/research-areas/mqss)
- [MQT · Chair for Design Automation](https://www.cda.cit.tum.de/research/quantum/mqt/)
- [mqt.readthedocs.io / overview.html](https://mqt.readthedocs.io/en/latest/overview.html)
- [GitHub - lsschmid/mqt-core: MQT Core - The Backbone of the Munich Quantum Toolkit · GitHub](https://github.com/lsschmid/mqt-core)
- [core/docs/glossary.md at main · munich-quantum-toolkit/core · GitHub](https://github.com/munich-quantum-toolkit/core/blob/main/docs/glossary.md)
- [MQT Core 4.2.1 documentation](https://mqt.readthedocs.io/projects/core)
- [cda.cit.tum.de / mqt_flyer.pdf](https://www.cda.cit.tum.de/flyers/mqt_flyer.pdf)
- [Munich Quantum Toolkit (MQT)](https://www.emergentmind.com/topics/munich-quantum-toolkit-mqt)
- [-2509.02674- The Munich Quantum Software Stack: Connecting End Users, Integrating Diverse Quantum…](https://arxiv.org/abs/2509.02674)
- [The Munich Quantum Software Stack: Connecting End Users, Integrating Diverse Quantum Technologies,…](https://www.alphaxiv.org/abs/2509.02674)

See also: [SDKs](/SDKs/)


