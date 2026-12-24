---
title: "PennyLane"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, xanadu, pennylane, quantum_machine_learning, differentiable_programming, python, open_source]
excerpt: "PennyLane is Xanadu's open-source Python framework for quantum programming, resource estimation, and quantum machine learning, with a 2.0 beta aimed at fault-tolerant quantum computing."
---

# PennyLane

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [PennyLane Classic (v0.45.1) vs. PennyLane 2.0.0 Beta](#pennylane-classic-v0451-vs-pennylane-200-beta)
- [Key Innovations in PennyLane 2.0.0 Beta](#key-innovations-in-pennylane-200-beta)
- [The Pipeline](#the-pipeline)
- [Installation & Migration Caveats](#installation--migration-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[PennyLane](https://pennylane.ai/) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed Python framework from [Xanadu](https://www.xanadu.ai/) for quantum programming, resource estimation, and quantum machine learning, with **PennyLane 2.0.0 beta (**`pennylane2==2.0.0b1`) released on December 16, 2026** as a free, opt-in upgrade tailored for utility-scale fault-tolerant quantum computing (FTQC). [1](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1), [2](https://docs.pennylane.ai/en/v2.0.0b1/index.html), [3](https://www.youtube.com/watch?v=4vcnt4UXH6U&t=285)

| | |
|---|---|
| **Developer** | [Xanadu](https://www.xanadu.ai/) |
| **Version checked** | 0.45.1 (26 June 2026); 2.0.0b1 beta (16 December 2026) |
| **Languages** | Python 3.11 or later; the 2.0 beta needs 3.12 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | Many vendors through device plugins |

In the ecosystem, PennyLane acts as a hardware-agnostic frontend and hybrid IR layer: you define quantum functions bound to a backend device via `@qml.qnode`, and PennyLane handles automatic differentiation (with [JAX](https://docs.jax.dev/), [PyTorch](https://pytorch.org/), and [NumPy](https://numpy.org/)), compilation transforms, and execution across C++ simulators (`Lightning`) or physical QPU backends. You can explore its full set of compilation transforms, inspection tools, and quantum datasets on the [PennyLane Features page](https://pennylane.ai/features). [1](https://www.youtube.com/watch?v=mm2us3c2zeE), [2](https://www.youtube.com/watch?v=4vcnt4UXH6U&t=285)

## PennyLane Classic (v0.45.1) vs. PennyLane 2.0.0 Beta

|Capability|PennyLane Classic (v0.45.1)|PennyLane 2.0.0 Beta|
|---|---|---|
|**Primary Target Era**|NISQ circuits & variational QML|Utility-scale FTQC & hybrid execution|
|**Package & Python Req.**|`pennylane` (Python 3.11+)|`pennylane2` opt-in (Python 3.12+)|
|**Compilation Architecture**|Python `QuantumTape` + opt-in Catalyst|Native Catalyst QJIT + program capture|
|**Large-Circuit Compile Speed**|Hours & ~33 GB RAM (5M gates)|~3 minutes on a standard laptop|
|**Resource Profiling**|Separate `qml.specs` / estimation tools|Unified profiling, counting & QJIT execution|
|**Real-Time Error Correction**|❌ Limited mid-circuit feedforward|✅ Native Backline QEC decoder interface|
|**Python Device Plugins**|✅ Full support ([Qiskit](/SDKs/Qiskit), [IonQ](https://www.ionq.com/), etc.)|⚠️ Not yet supported in 2.0.0b1|

## Key Innovations in PennyLane 2.0.0 Beta

- **Unified resource profiling and compilation.** As detailed in the [PennyLane 2.0.0b1 release post](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1), you can now run fast upfront resource estimates, exact gate counting, and `qjit` compilation within a single pipeline without rewriting algorithm logic when hardware budgets change.
- **Massive compilation speedups via default Catalyst capture.** PennyLane 2.0 makes [MLIR](https://mlir.llvm.org/)-based Catalyst compilation (`qjit`) and program capture the default path rather than flattening Python `QuantumTape` objects. Compiling a 51-qubit, 5-million-gate circuit drops from multiple hours and 33 GB of RAM in v0.45.1 to roughly 3 minutes on a standard laptop. [1](https://github.com/PennyLaneAI/catalyst/releases), [2](https://pluang.com/en/news-feed/xanadu-tingkatkan-platform-perangkat-lunak-kuantum-pennylane-2)
- **Backline for real-time quantum error correction (QEC).** Covered in the [MarketScreener release coverage](https://www.marketscreener.com/news/xanadu-quantum-technologies-limited-releases-pennylane-2-0-beta-ce7850dcda8bf221), the new Backline interface lets compiled quantum programs call classical error decoders running on GPUs or FPGAs mid-execution.
- **Re-architected `Operator` system and short-form math.** A redesigned `pennylane2.core.Operator` class eliminates tape decomposition bottlenecks, enables automatic backend `PauliSentence` arithmetic (`+`, `*`, `@`), and standardizes concise Pauli aliases (`I`, `X`, `Y`, `Z`). [1](https://docs.pennylane.ai/en/v2.0.0b1/news/new_opmath.html), [2](https://github.com/PennyLaneAI/catalyst/releases)
- **Consolidated control-flow APIs.** Hybrid primitives like `qjit`, `cond`, `for_loop`, `while_loop`, `adjoint`, `ctrl`, and `measure` now live directly under the top-level `pennylane2` namespace instead of requiring separate `catalyst.*` imports. [1](https://github.com/PennyLaneAI/catalyst/releases)

## The Pipeline

| Step | Tool |
|---|---|
| **Select** a device | `qml.device` |
| **Define** a circuit | A Python function with `@qml.qnode` |
| **Transform or compile** | `qml.compile`, or Catalyst with `qjit` |
| **Differentiate** | Automatic, with [JAX](https://docs.jax.dev/), [PyTorch](https://pytorch.org/) or [NumPy](https://numpy.org/) |
| **Train** | An optimizer from PennyLane or your ML library |

## Installation & Migration Caveats

- **Separate environments required.** PennyLane 2.0 is distributed as a distinct package (`pennylane2`) requiring Python 3.12 or higher. Do not install it in the same virtual environment as PennyLane Classic (`v0.45.1`).
- **Plugin compatibility gap.** Python-only third-party device plugins—such as `PennyLane-Qiskit` and `PennyLane-IonQ`—do not work with `2.0.0b1` yet, as tracked in the [PennyLane 2.0 announcement thread](https://discuss.pennylane.ai/t/announcing-pennylane-2-0-software-built-for-utility-scale-quantum-computing/9820). Keep Classic (`v0.45.1` with `pennylane-catalyst==0.15`) if your workflow relies on external Python hardware plugins. [1](https://docs.pennylane.ai/en/v2.0.0b1/index.html), [2](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1)

```bash
# Create an isolated Python 3.12+ environment and install PennyLane 2.0 beta
python3.12 -m venv pl2-env
source pl2-env/bin/activate
python -m pip install --pre pennylane2
```

## When to Choose It

- **Choose it** for quantum machine learning and other work that needs gradients.
- **Look elsewhere** for hardware-aware routing ([Qiskit](/SDKs/Qiskit)). See [Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane).

## Sources

- [PennyLane](https://pennylane.ai/)
- [PennyLane Features page](https://pennylane.ai/features)
- [PennyLane 2.0.0b1 release post](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1)
- [MarketScreener release coverage](https://www.marketscreener.com/news/xanadu-quantum-technologies-limited-releases-pennylane-2-0-beta-ce7850dcda8bf221)
- [PennyLane 2.0 announcement thread](https://discuss.pennylane.ai/t/announcing-pennylane-2-0-software-built-for-utility-scale-quantum-computing/9820)
- [PennyLane2 Documentation — PennyLane 2.0.0b1 documentation](https://docs.pennylane.ai/en/v2.0.0b1/index.html)
- [Getting Started with Pennylane with Dr Ben Lau - Xanadu ❯ 2025 QUANTUM PROGRAM (YouTube)](https://www.youtube.com/watch?v=4vcnt4UXH6U&t=285)
- [3/24/2025: PennyLane Basics (YouTube)](https://www.youtube.com/watch?v=mm2us3c2zeE)
- [Releases · PennyLaneAI/catalyst · GitHub](https://github.com/PennyLaneAI/catalyst/releases)
- [pluang.com / xanadu tingkatkan platform perangkat lunak kuantum pennylane 2](https://pluang.com/en/news-feed/xanadu-tingkatkan-platform-perangkat-lunak-kuantum-pennylane-2)
- [Updated Operators — PennyLane 2.0.0b1 documentation](https://docs.pennylane.ai/en/v2.0.0b1/news/new_opmath.html)

See also: [SDKs](/SDKs/)


