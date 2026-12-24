---
title: "Additional Quantum SDKs - Overview"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, overview, quantum_software]
excerpt: "An index of additional quantum SDKs, from vendor stacks and photonics to machine learning, compilation, and simulation, with the status of each as checked in December 2026."
---

# Additional Quantum SDKs - Overview

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Vendor and Full-Stack SDKs](#vendor-and-full-stack-sdks)
- [Photonic Quantum Computing](#photonic-quantum-computing)
- [Quantum Machine Learning](#quantum-machine-learning)
- [Algorithms and Chemistry](#algorithms-and-chemistry)
- [Compilation, Portability and Languages](#compilation-portability-and-languages)
- [Error Mitigation and Hardware Control](#error-mitigation-and-hardware-control)
- [Simulators](#simulators)
- [Older Projects](#older-projects)
- [Found but Not Given a Note](#found-but-not-given-a-note)
- [Quick Guide by Goal](#quick-guide-by-goal)


This page indexes quantum SDKs and complements [SDKs](/SDKs/). Versions, licenses, and activity were checked against PyPI and GitHub on 22 December 2026.

The list aims to cover the SDKs you are most likely to meet. It is not exhaustive, because new ones appear every year.


## Vendor and Full-Stack SDKs

| Note | What it is | Status |
|---|---|---|
| [Rigetti pyQuil](/SDKs/Rigetti%20pyQuil) | Quil programs for [Rigetti](https://www.rigetti.com/)'s superconducting QPUs | Active |
| [IQM SDK](/SDKs/IQM%20SDK) | Client and [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) and [Qrisp](/SDKs/Eclipse%20Qrisp) adapters for [IQM](https://iqm.tech/) machines | Active |
| [Origin Quantum QPanda3](/SDKs/Origin%20Quantum%20QPanda3) | Framework for [Origin Quantum](https://originqc.com.cn/en/)'s hardware (China) | Active |
| [China Telecom Cqlib](/SDKs/China%20Telecom%20Cqlib) | [Rust](https://rust-lang.org/)-core SDK for Python and C (China) | Active |
| [QpiAI Quantum SDK](/SDKs/QpiAI%20Quantum%20SDK) | SDK for [QpiAI](https://qpiai.tech/)'s hardware (India), open-sourced in July 2026 | Active, new |
| [Intel Quantum SDK](/SDKs/Intel%20Quantum%20SDK) | C++ with an [LLVM](https://llvm.org/)-based compiler | Appears dormant |

## Photonic Quantum Computing

| Note | What it is | Status |
|---|---|---|
| [Quandela Perceval](/SDKs/Quandela%20Perceval) | Single-photon circuits and photonic QPUs | Active |
| [Piquasso](/SDKs/Piquasso) | Photonic simulator; a possible successor to [Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields) work | Active |

## Quantum Machine Learning

| Note | What it is | Status |
|---|---|---|
| [lambeq](/SDKs/lambeq) | **Quantum natural language processing** | Active, slower releases |
| [TensorCircuit-NG](/SDKs/TensorCircuit-NG) | Differentiable tensor-network simulation on [JAX](https://docs.jax.dev/), TensorFlow or [PyTorch](https://pytorch.org/) | Active |
| [MindSpore MindQuantum](/SDKs/MindSpore%20MindQuantum) | Hybrid framework in the [MindSpore](https://www.mindspore.cn/en) ecosystem | Active |
| [TensorFlow Quantum](/SDKs/TensorFlow%20Quantum) | [Cirq](/SDKs/Google%20Cirq) circuits as [Keras](https://keras.io/) layers | Maintained |
| [TorchQuantum](/SDKs/TorchQuantum) | Quantum circuits in [PyTorch](https://pytorch.org/) | PyPI release currently fails to import |

## Algorithms and Chemistry

| Note | What it is | Status |
|---|---|---|
| [Google OpenFermion](/SDKs/Google%20OpenFermion) | Fermionic Hamiltonians mapped to qubits | Active |
| [Tequila](/SDKs/Tequila) | Variational algorithms as differentiable objectives | Active |
| [QunaSys QURI SDK](/SDKs/QunaSys%20QURI%20SDK) | Portable algorithms and resource estimation | Active |

## Compilation, Portability and Languages

| Note | What it is | Status |
|---|---|---|
| [PyZX](/SDKs/PyZX) | Circuit optimization with the ZX-calculus | Active |
| [Graphix](/SDKs/Graphix) | Measurement-based quantum computing | Active |
| [qBraid SDK](/SDKs/qBraid%20SDK) | Converts between SDKs and submits jobs to many providers | Active |
| [Silq](/SDKs/Silq) | High-level language with automatic uncomputation | Active |

## Error Mitigation and Hardware Control

| Note | What it is | Status |
|---|---|---|
| [Mitiq](/SDKs/Mitiq) | Open-source error mitigation | Active |
| [Q-CTRL Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal) | Commercial error suppression and pulse design | Active |
| [Pulse-Level Control SDKs - QUA, LabOne Q and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox) | Programming the control electronics | Active |

## Simulators

| Note | What it is | Status |
|---|---|---|
| [QuTiP](/SDKs/QuTiP) | Open-system dynamics; also covers [Dynamiqs](/SDKs/QuTiP) | Active |
| [Qulacs](/SDKs/Qulacs) | Fast Python/C++ circuit simulator | Active |
| [QuEST](/SDKs/QuEST) | Exact simulation on GPUs and clusters | Active |

## Older Projects

[Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) covers [ProjectQ](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), [Paddle Quantum](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), [Qadence](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), [XACC](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), [Qristal](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), the original [TensorCircuit](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) and [Mr Mustard](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs).

## Found but Not Given a Note

These are narrower tools rather than general SDKs:

| Tool | Purpose |
|---|---|
| [pyGSTi](https://www.pygsti.info) | Gate set tomography and device characterization |
| [Quantum Metal](https://qiskit-community.github.io/qiskit-metal/) (formerly Qiskit Metal) | Superconducting chip design |
| [scqubits](https://scqubits.readthedocs.io) | Energy levels of superconducting qubits |
| [PyMatching](https://github.com/oscarhiggott/PyMatching) | Decoder for error correction, used with [Google Stim](/SDKs/Google%20Stim) |
| [quimb](https://quimb.readthedocs.io/) | Tensor networks and many-body physics |
| [Qrack / PyQrack](https://github.com/vm6502q/pyqrack) | GPU-accelerated circuit simulator |
| [Quantum++](https://github.com/softwareQinc/qpp) and [staq](https://github.com/softwareQinc/staq) | C++ simulator library and C++ compiler toolkit |
| [Covalent](https://github.com/AgnostiqHQ/covalent) | Workflow orchestration across quantum and classical resources |
| [DeepQuantum](https://github.com/TuringQ/deepquantum) | TuringQ's quantum computing library |
| [UCC](https://pypi.org/project/ucc/) | Compiler collection that works across several frameworks |

## Quick Guide by Goal

| Goal | Start with |
|---|---|
| Connect language and quantum computing | [lambeq](/SDKs/lambeq) |
| Program real photonic hardware | [Quandela Perceval](/SDKs/Quandela%20Perceval) |
| Get less noisy results from current QPUs | [Mitiq](/SDKs/Mitiq) |
| Set up a chemistry problem | [Google OpenFermion](/SDKs/Google%20OpenFermion) |
| Lower T-count for fault tolerance | [PyZX](/SDKs/PyZX) |
| Model decoherence and pulses | [QuTiP](/SDKs/QuTiP) |
| Convert code between SDKs | [qBraid SDK](/SDKs/qBraid%20SDK) |
| Train circuits with [JAX](https://docs.jax.dev/) | [TensorCircuit-NG](/SDKs/TensorCircuit-NG) |


