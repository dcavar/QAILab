---
title: "Google Cirq"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, google, cirq, quantum_circuits, nisq, python, open_source]
excerpt: "Cirq is Google's open-source Python framework for building, optimizing, and running quantum circuits on near-term quantum processors and simulators."
---

# Google Cirq

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Ecosystem Stack](#core-ecosystem-stack)
- [The Pipeline](#the-pipeline)
- [Hardware Execution & Constraints](#hardware-execution--constraints)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Google](https://quantumai.google/)’s primary quantum software development kit is [Cirq](https://quantumai.google/cirq), an open-source Python framework designed to build, manipulate, optimize, and run quantum circuits on near-term noisy intermediate-scale quantum (NISQ) processors and simulators. [1](https://quantumai.google/cirq), [2](https://quantumai.google/software)

|                     |                                                                           |
| ------------------- | ------------------------------------------------------------------------- |
| **Developer**       | [Google Quantum AI](https://quantumai.google/)                                                         |
| **Version checked** | 1.8.0 (15 December 2026)                                                  |
| **Languages**       | Python 3.12 or later                                                      |
| **License**         | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)                                                                |
| **Status**          | Active                                                                    |
| **Hardware**        | [Google](https://quantumai.google/) processors for approved partners; other vendors through extensions |

## Core Ecosystem Stack

Rather than a single monolithic package, [Google Quantum AI](https://quantumai.google/) maintains a modular [open-source software stack](https://quantumai.google/software) anchored by Cirq: [1](https://quantumai.google/software)

|Tool / Library|Ecosystem Role|Primary Function & Use Case|
|---|---|---|
|**[Cirq](https://quantumai.google/cirq)**|Core Circuit SDK|Gate-level circuit construction (`Moments`), hardware topology constraints, and local wave function/density matrix simulation.|
|[qsim](https://quantumai.google/qsim/overview)|High-Speed Simulator|C++-accelerated state-vector simulator that integrates directly with Cirq for fast multi-core or GPU circuit execution.|
|[Qualtran](https://qualtran.dev/)|Fault-Tolerant & Algorithm Abstraction|High-level library for representing, analyzing, and compiling complex fault-tolerant quantum algorithms and resource estimates.|
|**[TensorFlow Quantum](https://www.tensorflow.org/quantum)**|Quantum Machine Learning|Integrates Cirq circuits into TensorFlow and [Keras](https://keras.io/) for hybrid quantum-classical neural network training.|
|[OpenFermion](https://quantumai.google/openfermion)|Chemistry & Materials|Translates molecular and materials science Hamiltonians into quantum circuits executable via Cirq.|

## The Pipeline

| Step | Tool |
|---|---|
| **Place** qubits | `GridQubit` or `LineQubit` |
| **Build** the circuit | `cirq.Circuit`, organized into `Moment` time slices |
| **Compile** for a gate set | Transformers and `cirq.optimize_for_target_gateset` |
| **Simulate** | Cirq's simulators, qsim, or the Quantum Virtual Machine |
| **Run** on hardware | `cirq_google.Engine` |

## Hardware Execution & Constraints

- **Cloud Access (`cirq_google`).** Cirq acts as the sole supported client for [Google](https://quantumai.google/)'s [Quantum Engine API](https://quantumai.google/cirq/google/engine) via the `cirq_google.Engine` interface, which manages batch jobs, parameter sweeps, and calibration data.
- **Access Restrictions.** Public access to [Google](https://quantumai.google/)’s physical processors (such as Sycamore and Willow) via the Quantum Engine API remains restricted to approved research partners.
- **Local Emulation.** Without hardware access, developers use the **Quantum Virtual Machine (QVM)** inside Cirq to emulate specific [Google](https://quantumai.google/) processor topologies and realistic noise models locally.
- **Installation.** The core framework installs via standard Python package management (`pip install cirq`). [1](https://quantumai.google/cirq/google/engine), [2](https://quantumai.google/), [3](https://github.com/quantumlib/cirq), [4](https://quantumai.google/cirq)

## When to Choose It

- **Choose it** for explicit control of timing and for [Google](https://quantumai.google/)'s wider stack.
- **Look elsewhere** for automatic routing on arbitrary topologies ([Qiskit](/SDKs/Qiskit)). See [Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane).

## Sources

- [Cirq](https://quantumai.google/cirq)
- [open-source software stack](https://quantumai.google/software)
- [qsim](https://quantumai.google/qsim/overview)
- [Qualtran](https://qualtran.dev/)
- [TensorFlow Quantum](https://www.tensorflow.org/quantum)
- [OpenFermion](https://quantumai.google/openfermion)
- [Quantum Engine API](https://quantumai.google/cirq/google/engine)
- [Google Quantum AI](https://quantumai.google/)
- [GitHub - quantumlib/Cirq: Python framework for creating, editing, and running Noisy Intermediate-Scale…](https://github.com/quantumlib/cirq)

See also: [SDKs](/SDKs/)


