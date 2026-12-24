---
title: "Munich Quantum Software Stack - MQSS"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_valley, hpc, hybrid_computing, quantum_software, open_source]
excerpt: "The Munich Quantum Software Stack is a modular, open-source ecosystem that connects high-level quantum workflows to diverse quantum hardware and HPC environments."
---

# Munich Quantum Software Stack - MQSS

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Layers & Projects](#core-layers--projects)
- [Architecture & Community](#architecture--community)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [Munich Quantum Software Stack](https://www.munich-quantum-valley.de/research/research-areas/mqss) (MQSS) is a modular, open-source hybrid quantum-classical software ecosystem developed under the [Munich Quantum Valley](https://www.munich-quantum-valley.de/) ([MQV](https://www.munich-quantum-valley.de/)) initiative (with LRZ and [Technical University of Munich](https://www.tum.de/en/) groups) to connect high-level quantum workflows to diverse hardware and HPC environments. In the commercial and research ecosystem around it, the [Munich Quantum Software Company](https://mq.sc/) (MQSC) builds production tooling, orchestration, and standards on top of these foundations. [1](https://mq.sc/), [2](https://www.munich-quantum-valley.de/research/research-areas/mqss), [3](https://github.com/Munich-Quantum-Software-Stack), [4](https://mq.sc/mqsf/), [5](https://arxiv.org/html/2509.02674v2)

| | |
|---|---|
| **Developer** | [Munich Quantum Valley](https://www.munich-quantum-valley.de/), including LRZ and [TUM](https://www.tum.de/en/) |
| **Version checked** | No single version; a stack of separately released projects |
| **Languages** | C, C++ and Python, depending on the component |
| **License** | Varies by component |
| **Status** | Active |
| **Hardware** | Superconducting, ion-trap and neutral-atom systems through [QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) |

## Core Layers & Projects

- [Munich Quantum Toolkit](https://github.com/munich-quantum-toolkit) **(MQT):** Open-source design automation tools maintained by [TUM](https://www.tum.de/en/)'s Chair for Design Automation (and supported by MQSC) for compilation, simulation, verification, benchmarking, and error correction (e.g., `mqt.core`, `mqt.qcec`, `mqt.qmap`, `mqt.ddsim`, `mqt.qecc`, `mqt.bench`). Browse repositories and PyPI packages on the [Munich Quantum Toolkit GitHub](https://github.com/munich-quantum-toolkit). [1](https://github.com/munich-quantum-toolkit), [2](https://www.cda.cit.tum.de/research/quantum/mqt/)
- [Quantum Device Management Interface](https://munich-quantum-software-stack.github.io/QDMI/) **(QDMI):** A vendor-neutral hardware-software interface (C/C++ headers and device plugins) for device discovery, constraints, telemetry, and job submission across superconducting, ion-trap, and neutral-atom backends. [1](https://www.munich-quantum-valley.de/research/research-areas/mqss), [2](https://mq.sc/), [3](https://github.com/Munich-Quantum-Software-Stack)
- **MQSS Adapters, Passes & Benchmarking:** Bridges for frameworks like [Qiskit](/SDKs/Qiskit) and [PennyLane](/SDKs/PennyLane), multi-stage compilation/lowering passes, hardware plugins, and reproducible benchmarking suites. Source code and architecture details are available via the [Munich Quantum Valley MQSS overview](https://www.munich-quantum-valley.de/research/research-areas/mqss) and the [Munich Quantum Software Stack GitHub](https://github.com/Munich-Quantum-Software-Stack). [1](https://github.com/Munich-Quantum-Software-Stack), [2](https://www.munich-quantum-valley.de/research/research-areas/mqss)
- **MQSC Orchestrator & Commercial Stack:** Commercial software aimed at treating QPUs as first-class HPC accelerator resources inside existing schedulers (such as Slurm and Kubernetes). See offerings and team details on the [MQSC website](https://mq.sc/). [1](https://mq.sc/)

## Architecture & Community

- **HPC-first integration:** Designed around hybrid classical-quantum execution loops (queueing, accounting, telemetry, and fault-tolerant considerations like mid-circuit measurements and qubit encodings) rather than standalone quantum silos. For the full pipeline design, see the paper [The Munich Quantum Software Stack on arXiv](https://arxiv.org/abs/2509.02674).
- **Ecosystem events:** The [Munich Quantum Software Forum](https://mq.sc/mqsf/) **(MQSF)** brings together researchers, HPC centers, and vendors around compilers, error correction, and runtime stacks; program info is listed on the [MQSF forum page](https://mq.sc/mqsf/). [1](https://arxiv.org/abs/2509.02674), [2](https://mq.sc/), [3](https://github.com/Munich-Quantum-Software-Stack), [4](https://mq.sc/mqsf/), [5](https://arxiv.org/html/2509.02674v2)

## The Pipeline

| Step | Tool |
|---|---|
| **Write** the program | Adapters for [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane) and other front ends |
| **Compile and optimize** | MQSS passes and the [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) |
| **Query** the device | [Munich Quantum Toolkit Quantum Device Management Interface - QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) |
| **Schedule** alongside HPC jobs | HPC schedulers such as Slurm |
| **Execute** | The device's [QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) implementation |

## When to Choose It

- **Choose it** if you run quantum hardware inside a computing center.
- **Look elsewhere** if you only need a library on your own machine: use [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) directly.
- **Related**: [Open Quantum-HPC Software Ecosystem - OpenQSE](/SDKs/Open%20Quantum-HPC%20Software%20Ecosystem%20-%20OpenQSE).

## Sources

- [Munich Quantum Software Stack](https://www.munich-quantum-valley.de/research/research-areas/mqss)
- [Munich Quantum Software Company](https://mq.sc/)
- [Munich Quantum Toolkit](https://github.com/munich-quantum-toolkit)
- [Quantum Device Management Interface](https://munich-quantum-software-stack.github.io/QDMI/)
- [Munich Quantum Software Stack GitHub](https://github.com/Munich-Quantum-Software-Stack)
- [The Munich Quantum Software Stack on arXiv](https://arxiv.org/abs/2509.02674)
- [Munich Quantum Software Forum](https://mq.sc/mqsf/)
- [The Munich Quantum Software Stack](https://arxiv.org/html/2509.02674v2)
- [MQT · Chair for Design Automation](https://www.cda.cit.tum.de/research/quantum/mqt/)

See also: [SDKs](/SDKs/)


