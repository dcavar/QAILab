---
title: "Quantinuum TKET and Guppy"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantinuum, tket, guppy, quantum_compiler, fault_tolerance, open_source]
excerpt: "Quantinuum's open-source stack pairs TKET, for hardware-agnostic circuit compilation, with Guppy, for fault-tolerant quantum-classical programming."
---
# Quantinuum TKET and Guppy

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Components of Quantinuum's Software Stack](#core-components-of-quantinuums-software-stack)
- [How Quantinuum's Stack Relates to Other SDKs & Platforms](#how-quantinuums-stack-relates-to-other-sdks--platforms)
- [Key Architectural Takeaways](#key-architectural-takeaways)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Quantinuum](https://www.quantinuum.com/) uses a two-generation open-source Python stack centered on **TKET (**`pytket`**)** for hardware-agnostic circuit compilation and **Guppy (**`guppylang`**)** for fault-tolerant quantum-classical programming, orchestrated through the [Quantinuum](https://www.quantinuum.com/) Nexus cloud platform. [1](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack), [2](https://www.quantinuum.com/products-solutions/nexus-developer-platform)

| | |
|---|---|
| **Developer** | [Quantinuum](https://www.quantinuum.com/) |
| **Version checked** | `pytket` 2.18.6 (16 December 2026); `guppylang` 1.3.0 (7 December 2026) |
| **Languages** | Python 3.10 or later for `pytket`, 3.12 or later for Guppy |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [Quantinuum](https://www.quantinuum.com/) H-Series and Helios; other vendors through `pytket` extensions |

While `pytket` has long served as [Quantinuum](https://www.quantinuum.com/)'s circuit compiler for System Model H1 and H2 trapped-ion processors, [Quantinuum](https://www.quantinuum.com/) introduced Guppy and the **Selene** emulator in late 2025 to power its third-generation **Helios** system and real-time quantum error correction (QEC). [1](https://www.hpcwire.com/2025/08/20/quantinuum-debuts-new-sw-stack-in-prep-for-helios/), [2](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack)


## Core Components of Quantinuum's Software Stack

- **Guppy & Guppy FT**: Detailed in the [Guppy Documentation](https://docs.quantinuum.com/guppy/), Guppy (`guppylang`) is an open-source, Python-embedded programming language built for real-time measurement-dependent control flow, loops, and linear-type qubit safety. Its **Guppy FT** extension compiles programs directly into error-corrected logical encodings (such as Steane and Iceberg codes) with GPU-accelerated real-time decoding. [1](https://docs.quantinuum.com/guppy/), [2](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack)
- **TKET (pytket)**: [Quantinuum](https://www.quantinuum.com/)'s established open-source optimizing compiler and circuit SDK. TKET focuses on gate-count reduction, qubit routing, and translating circuits across multiple hardware backends—and now acts as the low-level optimization engine underneath Guppy's HUGR (Hierarchical Unified Graph Representation) compiler. [1](https://docs.quantinuum.com/platform/), [2](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack), [3](https://arxiv.org/html/2510.12582v1)
- **Selene Emulator**: An open-source, modular emulation framework that replicates the runtime behavior of [Quantinuum](https://www.quantinuum.com/)'s Helios processor—including ion transport, dynamic qubit allocation, and mid-circuit branching—using [QuEST](/SDKs/QuEST), [Stim](/SDKs/Google%20Stim), or [NVIDIA](https://www.nvidia.com/) cuQuantum GPU backends. [1](https://www.youtube.com/watch?v=TkFGY5tHaQI&t=285), [2](https://www.hpcwire.com/2025/08/20/quantinuum-debuts-new-sw-stack-in-prep-for-helios/)
- **[Quantinuum](https://www.quantinuum.com/) Nexus**: Outlined in the [Quantinuum Nexus announcement](https://www.quantinuum.com/blog/introducing-quantinuum-nexus-our-all-in-one-quantum-computing-platform), Nexus is [Quantinuum](https://www.quantinuum.com/)'s all-in-one cloud platform (`qnexus`) that manages job submission, team storage, ShotPlot scheduling visualizations, and access to both H-Series/Helios QPUs and third-party backends. [1](https://www.quantinuum.com/blog/build-for-the-fault-tolerant-era-with-quantinuum-nexus), [2](https://www.youtube.com/watch?v=TkFGY5tHaQI&t=285), [3](https://www.quantinuum.com/blog/introducing-quantinuum-nexus-our-all-in-one-quantum-computing-platform) See [Quantinuum Nexus](/SDKs/Quantinuum%20Nexus) for the full discussion.


## How Quantinuum's Stack Relates to Other SDKs & Platforms

|Framework / Platform|Closest [Quantinuum](https://www.quantinuum.com/) Counterpart|How They Interoperate|
|---|---|---|
|**[Qiskit](/SDKs/Qiskit)**|TKET (`pytket`)|Official `pytket-qiskit` bridge converts circuits bidirectionally; Nexus also runs [Qiskit](/SDKs/Qiskit) jobs|
|**[PennyLane](/SDKs/PennyLane)**|Guppy (`guppylang`) + TKET|`pennylane-quantinuum` plugin routes via `pytket`; both target FTQC/QEC in v2/Guppy|
|**[Cirq](/SDKs/Google%20Cirq)**|TKET (`pytket`)|`pytket-cirq` extension converts circuits and runs TKET optimization passes on [Cirq](/SDKs/Google%20Cirq) circuits|
|**[Amazon Braket](/SDKs/Amazon%20Braket)**|[Quantinuum](https://www.quantinuum.com/) Nexus|Parallel cloud portals; `pytket-braket` targets [Braket](/SDKs/Amazon%20Braket) QPUs, though [Quantinuum](https://www.quantinuum.com/) QPUs are not on [Braket](/SDKs/Amazon%20Braket)|
|**[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)**|Guppy + Selene|Direct support: Helios & Nexus run [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) programs natively, and Selene uses cuQuantum|


## Key Architectural Takeaways

- **Why [Quantinuum](https://www.quantinuum.com/) built Guppy alongside TKET.** Static circuit representations (like traditional `pytket`, [Qiskit](/SDKs/Qiskit) 1.x, or [Cirq](/SDKs/Google%20Cirq) circuits) struggle to express unbounded `while` loops, real-time error-syndrome decoding, and dynamic qubit allocation. As explained in [Quantinuum](https://www.quantinuum.com/)'s [software stack overview](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack), Guppy uses a full Python compiler frontend lowered to HUGR and QIR so classical logic and quantum operations execute tightly coupled on hardware. [1](https://arxiv.org/html/2510.12582v1), [2](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack), [3](https://www.youtube.com/watch?v=TkFGY5tHaQI&t=285)
- **Seamless migration from** `pytket` **and [Qiskit](/SDKs/Qiskit).** You do not have to rewrite existing circuits from scratch: Guppy treats existing `pytket` circuits as native callable functions (`list[Qubit] -> list[Qubit]`), and `pytket` provides extension packages (`pytket-qiskit`, `pytket-cirq`, `pytket-braket`) to import circuits from other ecosystems. [1](https://arxiv.org/html/2510.12582v1)
- **Cloud access distinction.** Unlike [IonQ](https://www.ionq.com/), [IQM](https://iqm.tech/), or [Rigetti](https://www.rigetti.com/), [Quantinuum](https://www.quantinuum.com/)'s H-Series and Helios processors are **not** hosted on [Amazon Braket](/SDKs/Amazon%20Braket)—you access them either directly through [**Quantinuum Nexus**](https://www.youtube.com/watch?v=vD8P-CD9QXc) (`qnexus`) or via **[Microsoft Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK)** (using QIR, Q#, or `pytket`). [1](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack), [2](https://www.youtube.com/watch?v=TkFGY5tHaQI&t=285)


## The Pipeline

| Step | Tool |
|---|---|
| **Write** the program | Guppy with `@guppy`, or a `pytket` circuit |
| **Compile and optimize** | TKET, through the HUGR representation |
| **Emulate** | Selene |
| **Submit** | [Quantinuum](https://www.quantinuum.com/) Nexus (`qnexus`) |
| **Add** error correction | Guppy FT |


## When to Choose It

- **Choose TKET** to optimize circuits for many devices, and **Guppy** for programs with real-time control flow.
- **Look elsewhere** for a broader learning ecosystem: [Qiskit](/SDKs/Qiskit).


## Sources

- [Guppy Documentation](https://docs.quantinuum.com/guppy/)
- [Quantinuum Nexus announcement](https://www.quantinuum.com/blog/introducing-quantinuum-nexus-our-all-in-one-quantum-computing-platform)
- [software stack overview](https://www.quantinuum.com/blog/built-for-all-introducing-our-new-software-stack)
- [Quantinuum Nexus](https://www.youtube.com/watch?v=vD8P-CD9QXc)
- [Nexus Developer Platform - Quantum Programming - Quantinuum](https://www.quantinuum.com/products-solutions/nexus-developer-platform)
- [hpcwire.com / quantinuum debuts new sw stack in prep for helios](https://www.hpcwire.com/2025/08/20/quantinuum-debuts-new-sw-stack-in-prep-for-helios/)
- [Quantinuum Nexus platform — Quantinuum Documentation](https://docs.quantinuum.com/platform/)
- [GUPPY: Pythonic Quantum-Classical Programming](https://arxiv.org/html/2510.12582v1)
- [Webinar: Unpack the Stack - Intro to Quantinuum’s Next-Generation Software Stack (YouTube)](https://www.youtube.com/watch?v=TkFGY5tHaQI&t=285)
- [Build for the fault-tolerant era with Quantinuum Nexus](https://www.quantinuum.com/blog/build-for-the-fault-tolerant-era-with-quantinuum-nexus)

See also: [SDKs](/SDKs/), [Quantinuum Nexus](/SDKs/Quantinuum%20Nexus)


