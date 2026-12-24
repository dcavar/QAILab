---
title: "Comparison Qiskit - Cirq - PennyLane"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, comparison, qiskit, cirq, pennylane, quantum_compiler]
excerpt: "A side-by-side comparison of Qiskit, Cirq, and PennyLane for circuit compilation, hardware routing, scheduling, and differentiable workflows."
---

# Comparison Qiskit - Cirq - PennyLane

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Side-by-Side Comparison](#side-by-side-comparison)
- [Key Architectural Differences & Constraints](#key-architectural-differences--constraints)
- [Which One to Choose](#which-one-to-choose)
- [Sources](#sources)

For pure circuit compilation and hardware routing, [Qiskit](/SDKs/Qiskit) is the strongest out-of-the-box choice, while [Cirq](/SDKs/Google%20Cirq) excels at explicit moment-level scheduling and [PennyLane](/SDKs/PennyLane) focuses on tape-level transforms and differentiable compilation rather than heavy physical routing.

## Side-by-Side Comparison

|Attribute|[Qiskit](/SDKs/Qiskit)|[Cirq](/SDKs/Google%20Cirq)|[PennyLane](/SDKs/PennyLane)|
|---|---|---|---|
|**Ecosystem Role**|Full-stack compiler & hardware runner|Low-level, hardware-aware circuit builder|Differentiable QML & IR transform layer|
|**Core Compilation Engine**|StagedPassManager (6 configurable stages)|Transformers & cirq.optimize_for_target_gateset|QuantumTape transforms & Catalyst QJIT|
|**Topology & SWAP Routing**|✅ Built-in SABRE & AI-powered RL routing|⚠️ Basic GreedyRouter / RouteCQC|⚠️ Basic qml.transforms.transpile|
|**Scheduling & Timing**|✅ Dynamic delay padding & pulse timing|✅ Explicit Moment-based time slices|❌ Abstracted away to backend plugins|
|**Basis Gate Synthesis**|✅ Automatic unrolling & Clifford/KAK synthesis|✅ TargetGateset compilation passes|✅ qml.compile & Clifford+T decomposition|
|**Differentiability**|⚠️ Manual parameter binding|⚠️ External via [TensorFlow Quantum](/SDKs/TensorFlow%20Quantum)|✅ Native autograd through transforms|

## Key Architectural Differences & Constraints

- **[Qiskit](/SDKs/Qiskit)**
    - **Compilation architecture.** Uses a modular `StagedPassManager` (`init`, `layout`, `routing`, `translation`, `optimization`, `scheduling`) documented in the [IBM Quantum Transpiler Passes reference](https://quantum.cloud.ibm.com/docs/api/qiskit/transpiler_passes), allowing you to swap individual passes or choose preset optimization levels (`0`–`3`).
    - **Routing strengths.** Employs stochastic SABRE layout and SWAP routing alongside optional reinforcement-learning passes (`qiskit-ibm-transpiler`) that cut two-qubit gate counts on heavy-hex and custom coupling maps.
    - **Constraints.** Stochastic routing requires fixing `seed_transpiler` or running multiple passes to find minimum-SWAP layouts, and compiled circuits lose native autograd compatibility for classical ML loops. [1](https://towardsdatascience.com/a-practical-guide-to-choosing-the-right-quantum-sdk/), [2](https://quantum.cloud.ibm.com/docs/api/qiskit/transpiler_passes), [3](https://www.youtube.com/watch?v=k-tf-aFV0BQ), [4](https://www.youtube.com/watch?v=720cN0WUo4M&t=772), [5](https://www.youtube.com/watch?v=jHx7oZfI7jw&t=224)
    
- **[Cirq](/SDKs/Google%20Cirq)**
    - **Compilation architecture.** Organizes circuits into explicit `Moment` time slices on typed hardware coordinates (`GridQubit`, `LineQubit`), using functional `cirq.Transformer` decorators and `optimize_for_target_gateset` for gate translation.
    - **Routing strengths.** Gives you exact control over parallel gate execution, crosstalk avoidance, and [Google](https://quantumai.google/) Sycamore/Weber grid constraints when hand-tuning NISQ experiments.
    - **Constraints.** Its built-in routers (such as `RouteCQC`) are less automated for arbitrary non-grid topologies than [Qiskit](/SDKs/Qiskit)'s SABRE passes, and it lacks native hybrid gradient workflows. [1](https://medium.com/@QuarkAndCode/quantum-programming-tools-qiskit-cirq-pennylane-pymc-780fac41dade), [2](https://www.youtube.com/watch?v=7DsqnIKVnv8), [3](https://towardsdatascience.com/a-practical-guide-to-choosing-the-right-quantum-sdk/), [4](https://ijrpr.com/uploads/V6ISSUE11/IJRPR55272.pdf), [5](https://mohoushmand.com/quantum_book/foundations/qc/frameworks.html)
    
- **[PennyLane](/SDKs/PennyLane)**
    - **Compilation architecture.** Applies functional transforms (`qml.compile`, `cancel_inverses`, `single_qubit_fusion`) directly to `QuantumTape` objects, and uses Catalyst `qjit` for [MLIR](https://mlir.llvm.org/)-based hybrid compilation.
    - **Routing limitations.** While `qml.transforms.transpile` accepts NetworkX coupling maps, the [PennyLane transpile documentation](https://docs.pennylane.ai/en/stable/code/api/pennylane.transforms.transpile.html) notes that it does not support circuits measuring Hamiltonians or tensor products of observables.
    - **Practical workflow.** In practice, developers often use the [PennyLane-Qiskit plugin](https://pennylane.ai/demos/ibm_pennylane) or external compilers like [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy) to handle physical routing while keeping [PennyLane](/SDKs/PennyLane) for [PyTorch](https://pytorch.org/)/[JAX](https://docs.jax.dev/) differentiation. [1](https://docs.pennylane.ai/en/stable/code/api/pennylane.transforms.transpile.html), [2](https://pennylane.ai/demos/ibm_pennylane), [3](https://ijrpr.com/uploads/V6ISSUE11/IJRPR55272.pdf), [4](https://docs.pennylane.ai/en/stable/introduction/compiling_circuits.html)

## Which One to Choose

- **Choose [Qiskit](/SDKs/Qiskit).** Pick [Qiskit](/SDKs/Qiskit) when targeting arbitrary coupling maps (heavy-hex, heavy-square, or custom graphs) where minimizing SWAP overhead and two-qubit gate depth is your top priority. [1](https://www.youtube.com/watch?v=720cN0WUo4M&t=772), [2](https://www.youtube.com/watch?v=jHx7oZfI7jw&t=224)
- **Choose [Cirq](/SDKs/Google%20Cirq).** Pick [Cirq](/SDKs/Google%20Cirq) when your hardware topology is a 2D planar grid or when you need strict control over exact clock cycles (`Moments`) and gate scheduling. [1](https://mohoushmand.com/quantum_book/foundations/qc/frameworks.html), [2](https://medium.com/@QuarkAndCode/quantum-programming-tools-qiskit-cirq-pennylane-pymc-780fac41dade)
- **Choose [PennyLane](/SDKs/PennyLane).** Pick [PennyLane](/SDKs/PennyLane) when you are training variational circuits with [PyTorch](https://pytorch.org/) or [JAX](https://docs.jax.dev/) and only need logical gate simplification before handing routing off to a backend plugin. [1](https://pennylane.ai/demos/ibm_pennylane), [2](https://quantumacademy.com/quantum-computing/programming-frameworks/)

## Sources

- [IBM Quantum Transpiler Passes reference](https://quantum.cloud.ibm.com/docs/api/qiskit/transpiler_passes)
- [PennyLane transpile documentation](https://docs.pennylane.ai/en/stable/code/api/pennylane.transforms.transpile.html)
- [PennyLane-Qiskit plugin](https://pennylane.ai/demos/ibm_pennylane)
- [towardsdatascience.com / a practical guide to choosing the right quantum sdk](https://towardsdatascience.com/a-practical-guide-to-choosing-the-right-quantum-sdk/)
- [Qiskit Transpiler Plugin - Day 11 of 12 Days of Qiskit (YouTube)](https://www.youtube.com/watch?v=k-tf-aFV0BQ)
- [Intro to the Qiskit Transpiler Service - David Kremer - QDC24 (YouTube)](https://www.youtube.com/watch?v=720cN0WUo4M&t=772)
- [Nick Knows - Routing (YouTube)](https://www.youtube.com/watch?v=jHx7oZfI7jw&t=224)
- [medium.com / quantum programming tools qiskit cirq pennylane pymc 780fac41dade](https://medium.com/@QuarkAndCode/quantum-programming-tools-qiskit-cirq-pennylane-pymc-780fac41dade)
- [100 Coding Tips for Qiskit, Cirq, or PennyLane, a Special Event (YouTube)](https://www.youtube.com/watch?v=7DsqnIKVnv8)
- [ijrpr.com / IJRPR55272.pdf](https://ijrpr.com/uploads/V6ISSUE11/IJRPR55272.pdf)
- [Quantum Programming Frameworks — Mo Houshmand](https://mohoushmand.com/quantum_book/foundations/qc/frameworks.html)
- [Compiling circuits — PennyLane 0.45.1 documentation](https://docs.pennylane.ai/en/stable/introduction/compiling_circuits.html)
- [Qiskit vs Cirq vs PennyLane vs Q#: A Developer's Guide](https://quantumacademy.com/quantum-computing/programming-frameworks/)

See also: [Qiskit](/SDKs/Qiskit), [Google Cirq](/SDKs/Google%20Cirq), [PennyLane](/SDKs/PennyLane), [SDKs](/SDKs/)


