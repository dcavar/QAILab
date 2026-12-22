---
layout: post
title: "New Documentation: An Overview of Quantum SDKs and Platforms"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantum_programming, quantum_software, documentation]
excerpt: "We added a new documentation section covering the most relevant quantum SDKs, programming environments, and software projects from around the world, with a guide to choosing among them and a list of tools to avoid for new projects."
---

We have added a new section to our website: [Quantum SDKs and Platforms](/SDKs/). Its 59 pages give a detailed overview of the most relevant software development kits (SDKs), programming environments, and quantum computing software projects internationally.

Quantum software is spread across many companies, universities, and national laboratories, and it changes quickly. The new pages are meant to help students, researchers, and developers see what exists, what each tool is good for, and whether it is still maintained. Versions and project status were checked on December 22, 2026.


## What the Documentation Covers

Most pages describe one SDK or project: who develops it, the version we checked, supported languages, license, status, and the hardware it targets, along with guidance on when to choose it and links to sources. The [overview page](/SDKs/) groups them by area:

| Area | Examples |
|---|---|
| General-purpose frameworks | [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), [PennyLane](/SDKs/PennyLane), [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q), [Yao.jl](/SDKs/Yao.jl.html) |
| High-level languages and algorithm design | [Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK), [Classiq](/SDKs/Classiq%20Platform), [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp), [TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy), [Silq](/SDKs/Silq) |
| Cloud platforms and portability | [Amazon Braket](/SDKs/Amazon%20Braket), [qBraid](/SDKs/qBraid%20SDK) |
| Hardware vendor SDKs | [D-Wave Ocean](/SDKs/D-Wave%20Ocean%20SDK), [Rigetti pyQuil](/SDKs/Rigetti%20pyQuil), [IQM](/SDKs/IQM%20SDK), [QPanda3](/SDKs/Origin%20Quantum%20QPanda3), [QpiAI](/SDKs/QpiAI%20Quantum%20SDK) |
| Neutral atoms | [Bloqade](/SDKs/QuEra%20Bloqade), [Pulser](/SDKs/Pasqal%20Pulser) |
| Photonics | [Perceval](/SDKs/Quandela%20Perceval), [Piquasso](/SDKs/Piquasso) |
| Quantum machine learning | [TensorCircuit-NG](/SDKs/TensorCircuit-NG), [MindQuantum](/SDKs/MindSpore%20MindQuantum), [TensorFlow Quantum](/SDKs/TensorFlow%20Quantum), [lambeq](/SDKs/lambeq) |
| Chemistry and variational algorithms | [OpenFermion](/SDKs/Google%20OpenFermion), [Tequila](/SDKs/Tequila), [QURI SDK](/SDKs/QunaSys%20QURI%20SDK) |
| Compilation, optimization, and verification | [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), [BQSKit](/SDKs/Berkeley%20Quantum%20Synthesis%20Toolkit%20-%20BQSKit), [Superstaq](/SDKs/Infleqtion%20Superstaq), [PyZX](/SDKs/PyZX) |
| Fault tolerance and error handling | [Stim](/SDKs/Google%20Stim), [Qualtran](/SDKs/Google%20Qualtran), [Mitiq](/SDKs/Mitiq), [Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal) |
| Simulators | [Qulacs](/SDKs/Qulacs), [QuEST](/SDKs/QuEST), [QuTiP](/SDKs/QuTiP) |
| Control electronics and HPC integration | [QUA, LabOne Q, and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox), [Munich Quantum Software Stack](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS), [openQSE](/SDKs/Open%20Quantum-HPC%20Software%20Ecosystem%20-%20OpenQSE) |

The projects come from North America, Europe, and Asia. Alongside the widely known tools from [IBM](https://www.ibm.com/quantum), [Google](https://quantumai.google/), and [Microsoft](https://quantum.microsoft.com/), the pages cover work from Germany, France, Finland, Hungary, Switzerland, China, India, and Japan, among others.


## Where to Start

The best tool depends on what you want to do. A few starting points from the overview:

- **Learning and general circuit work:** [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and [PennyLane](/SDKs/PennyLane). A [side-by-side comparison](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane) explains how they differ.
- **Writing algorithms without wiring individual gates:** [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) or [Classiq](/SDKs/Classiq%20Platform).
- **Checking that a compiled circuit still matches the original:** the [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT).
- **Research on quantum error correction:** [Stim](/SDKs/Google%20Stim) for fast simulation of stabilizer circuits.
- **Estimating the resources a fault-tolerant algorithm needs:** the [Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK).
- **Controlling neutral-atom devices:** [Bloqade](/SDKs/QuEra%20Bloqade) for QuEra or [Pulser](/SDKs/Pasqal%20Pulser) for Pasqal.
- **Quantum natural language processing:** [lambeq](/SDKs/lambeq), which turns sentences into trainable quantum circuits.


## Tools to Avoid for New Projects

Older papers and tutorials often rely on software that is no longer maintained. The overview therefore lists [outdated SDKs](/SDKs/#outdated-sdks-and-environments) separately, with the reason for each and a suggested replacement. [Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields), for example, was archived in January 2026, and [Piquasso](/SDKs/Piquasso) and [Perceval](/SDKs/Quandela%20Perceval) are suggested instead. The original TensorCircuit has been replaced by [TensorCircuit-NG](/SDKs/TensorCircuit-NG).

The overview also lists packages that have been renamed, such as `pyqpanda`, which is now `pyqpanda3`. This is a common reason why the code in an older tutorial no longer runs.


## A Snapshot of a Moving Field

The list is not exhaustive, and details such as version numbers will go out of date. Please check a project's own documentation before you commit to it. If you notice an error or a missing project, let us know.

Start here: [Quantum SDKs and Platforms](/SDKs/)


[Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).
