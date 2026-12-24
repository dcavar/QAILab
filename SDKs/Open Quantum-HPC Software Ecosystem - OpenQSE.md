---
title: "Open Quantum-HPC Software Ecosystem - OpenQSE"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, openqse, hpc, hybrid_computing, standards, open_source]
excerpt: "openQSE is a community-driven initiative, led by Oak Ridge National Laboratory, that defines vendor-neutral interfaces between HPC systems and quantum computers."
---

# Open Quantum-HPC Software Ecosystem - OpenQSE

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Ecosystem Role: What openQSE Is (and Isn't)](#ecosystem-role-what-openqse-is-and-isnt)
- [Core Architectural Layers & Building Blocks](#core-architectural-layers--building-blocks)
- [Practical Capabilities & Constraints](#practical-capabilities--constraints)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [Open Quantum-HPC Software Ecosystem](https://openqse.org/) ([openQSE](https://openqse.org/)) is an open-source, community-driven standards and reference-architecture initiative that defines vendor-neutral interfaces between classical high-performance computing (HPC) systems and quantum computers. Led by [Oak Ridge National Laboratory](https://www.ornl.gov/) ([ORNL](https://www.ornl.gov/)) alongside national labs, universities, and industry vendors, it acts as the architectural glue that allows HPC centers to integrate heterogeneous quantum hardware without locking into a single proprietary software stack. [1](https://openqse.org/), [2](https://www.olcf.ornl.gov/2026/08/24/openqse-workshop-advances-hybrid-quantum-hpc-software-ecosystem/), [3](https://github.com/openQSE)

| | |
|---|---|
| **Developer** | Community initiative led by [Oak Ridge National Laboratory](https://www.ornl.gov/) |
| **Version checked** | No stable release; specification v0.1 planned for mid-2027 |
| **Languages** | Varies by component |
| **License** | Open source; varies by component |
| **Status** | Early stage |
| **Hardware** | Vendor-neutral, through [QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) and QRMI |

## Ecosystem Role: What openQSE Is (and Isn't)

- **A Standards & Interface Layer, Not a Monolithic SDK.** Unlike [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), or [Cirq](/SDKs/Google%20Cirq), [openQSE](https://openqse.org/) does not replace existing quantum programming frameworks. Instead, it defines clean boundary contracts so different compilers, runtimes, workload managers, and quantum hardware backends can be mixed and matched.
- **NISQ-to-FTQC Continuity.** The architecture is designed to support current noisy intermediate-scale quantum (NISQ) workflows while scaling to future fault-tolerant quantum computing (FTQC) systems without requiring rewrites to upper-layer scientific applications. [1](https://arxiv.org/abs/2604.20912), [2](https://github.com/openQSE)

## Core Architectural Layers & Building Blocks

Rather than building everything from scratch, [openQSE](https://openqse.org/) assembles a modular reference implementation from existing open-source tools and lightweight adapters: [1](https://github.com/openQSE), [2](https://www.amd.com/en/developer/resources/technical-articles/2026/an-open-software-stack-to-connect-quantum-computers-and-supercom.html)

| Layer                                | Function                                                                                                                         | Key Tools & Adapters in the Stack                                                                                                                            |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Workflow & Orchestration**         | Sequences hybrid classical–quantum application stages and manages data movement.                                                 | Tierkreis, StreamFlow, Prefect, and [openQSE](https://openqse.org/)'s **QFw** (Quantum Workflow Infrastructure).                                                                     |
| **Workload Management & Scheduling** | Allocates classical compute nodes alongside quantum processing units (QPUs) via simultaneous or interleaved reservations.        | **Slurm** (with Flux planned), extended via `qfw-slurm`, `qhw-admission`, `qhw-scheduler`, and [NVIDIA](https://www.nvidia.com/)'s Hierarchical Resource Scheduling (HRES).             |
| **Compiler Infrastructure**          | Translates high-level quantum intent into hardware-agnostic intermediate representations (IR) before hardware-specific lowering. | [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), and specialized FTQC compiler pipelines.                                                                                        |
| **Quantum Resource Interface**       | Provides a unified hardware abstraction shim to query device capabilities, submit jobs, and retrieve results.                    | Sits above **[QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI)** (Quantum Device Management Interface) and **QRMI** (Quantum Resource Management Interface) to reach [IBM](https://www.ibm.com/quantum), [IQM](https://iqm.tech/), [Pasqal](https://www.pasqal.com/), and [Amazon Braket](/SDKs/Amazon%20Braket). |
| **Runtime & Control Electronics**    | Manages real-time low-latency feedback, mid-circuit measurements, and error correction execution.                                | Low-level device controllers (e.g., Qblox, Riverlane) and distributed execution frameworks (**DEFw**).                                                       |

## Practical Capabilities & Constraints

- **Execution Modes.** Supports both _staged workflows_ (loose coupling where classical pre/post-processing and quantum execution happen in distinct phases) and _co-scheduled execution_ (tight reservation binding across HPC and quantum nodes). [1](https://www.youtube.com/watch?v=i0bDWgjPmjg&t=328), [2](https://www.amd.com/en/developer/resources/technical-articles/2026/an-open-software-stack-to-connect-quantum-computers-and-supercom.html)
- **Maturity & Caveats.** Initiated in 2025 with its reference architecture published in the [openQSE arXiv survey](https://arxiv.org/abs/2604.20912) and demonstrated at SC26, [openQSE](https://openqse.org/) is still an evolving v0.1 ecosystem rather than a turnkey production suite. Formal specification v0.1 is targeted for mid-2027, meaning facilities adopting it today are working with early reference repositories on [GitHub](https://github.com/openQSE) rather than frozen APIs. [1](https://www.supercomputing.news/quantum/sc26-quantum-hpc-software-workshop-openqse-pathfinder), [2](https://github.com/openQSE), [3](https://arxiv.org/abs/2604.20912), [4](https://www.linkedin.com/company/openqse)
- **Broad Industry Backing.** Over 30 institutions actively contribute across six technical working groups, including [ORNL](https://www.ornl.gov/), Argonne, NERSC, [TUM](https://www.tum.de/en/)/[Munich Quantum Valley](https://www.munich-quantum-valley.de/), RIKEN, [IBM](https://www.ibm.com/quantum), [AWS](https://aws.amazon.com/braket/), [NVIDIA](https://www.nvidia.com/), AMD, HPE, [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/), [Pasqal](https://www.pasqal.com/), and [IQM](https://iqm.tech/). [1](https://www.olcf.ornl.gov/2026/08/24/openqse-workshop-advances-hybrid-quantum-hpc-software-ecosystem/), [2](https://openqse.atlassian.net/wiki/spaces/oQSEO/overview), [3](https://www.amd.com/en/developer/resources/technical-articles/2026/an-open-software-stack-to-connect-quantum-computers-and-supercom.html)

## The Pipeline

| Step | Tool |
|---|---|
| **Orchestrate** the workflow | QFw, Tierkreis, StreamFlow or Prefect |
| **Reserve** resources | Slurm with quantum extensions |
| **Compile** | [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), [Qiskit](/SDKs/Qiskit) or [PennyLane](/SDKs/PennyLane) |
| **Reach** the device | [QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) or QRMI |
| **Run** with fast feedback | Device controllers and the DEFw framework |

## When to Choose It

- **Choose it** if you help run a computing center and want to follow or shape the standards.
- **Look elsewhere** for something to deploy today: [Munich Quantum Software Stack - MQSS](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS).

## Sources

- [openQSE arXiv survey](https://arxiv.org/abs/2604.20912)
- [GitHub](https://github.com/openQSE)
- [OpenQSE - openQSE](https://openqse.org/)
- [olcf.ornl.gov / openqse workshop advances hybrid quantum hpc software ecosystem](https://www.olcf.ornl.gov/2026/08/24/openqse-workshop-advances-hybrid-quantum-hpc-software-ecosystem/)
- [An Open Software Stack to Connect Quantum Computers and Supercomputers](https://www.amd.com/en/developer/resources/technical-articles/2026/an-open-software-stack-to-connect-quantum-computers-and-supercom.html)
- [Open QHPC Software Ecosystem (openQSE) Updates (YouTube)](https://www.youtube.com/watch?v=i0bDWgjPmjg&t=328)
- [openQSE Aims a First Quantum-HPC Prototype at ORNL for SC26](https://www.supercomputing.news/quantum/sc26-quantum-hpc-software-workshop-openqse-pathfinder)
- [Open QHPC Software Ecosystem (OpenQSE) - LinkedIn](https://www.linkedin.com/company/openqse)
- [Confluence](https://openqse.atlassian.net/wiki/spaces/oQSEO/overview)

See also: [SDKs](/SDKs/)


