---
title: "Classiq Platform"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, classiq, qmod, circuit_synthesis, algorithm_design]
excerpt: "The Classiq Platform turns high-level functional descriptions of quantum algorithms into optimized, hardware-aware circuits without manual gate-level wiring."
---

# Classiq Platform

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
- [How Classiq Connects to the Rest of the Ecosystem](#how-classiq-connects-to-the-rest-of-the-ecosystem)
- [The Pipeline](#the-pipeline)
- [Licensing, Access & Practical Caveats](#licensing-access--practical-caveats)
- [From Qmod to CUDA-Q: The Qmod-to-Qmod Compiler](#from-qmod-to-cuda-q-the-qmod-to-qmod-compiler)
- [Step-by-Step Pipeline: From Qmod to Parameterized CUDA-Q Kernel](#step-by-step-pipeline-from-qmod-to-parameterized-cuda-q-kernel)
  - [Model with Symbolic Parameters & Loops in Qmod](#model-with-symbolic-parameters--loops-in-qmod)
  - [Synthesize to Low-Level Structural Qmod](#synthesize-to-low-level-structural-qmod)
  - [Translate to a CUDA-Q Kernel](#translate-to-a-cuda-q-kernel)
  - [Run GPU-Accelerated Hybrid Loops & Parse Results](#run-gpu-accelerated-hybrid-loops--parse-results)
- [End-to-End Python Example](#end-to-end-python-example)
- [Practical Benefits & Platform Caveats](#practical-benefits--platform-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [Classiq Platform](https://www.classiq.io/product) is a high-level, hardware-agnostic quantum algorithm synthesis and design platform that acts like Electronic Design Automation (EDA) software for quantum computers—automatically compiling functional intent into optimized, hardware-aware circuits without requiring manual gate-level wiring.

| | |
|---|---|
| **Developer** | [Classiq](https://www.classiq.io/) Technologies |
| **Version checked** | 1.41.0 (22 December 2026) |
| **Languages** | Python 3.10 to 3.13, and the Qmod language |
| **License** | Proprietary; the algorithm library is open source |
| **Status** | Active |
| **Hardware** | Through partners, including [Amazon Braket](/SDKs/Amazon%20Braket) and [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) |

Whereas [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and [PennyLane](/SDKs/PennyLane) ask you to build circuits gate by gate (or register by register), [Classiq](https://www.classiq.io/) sits a layer above them: you describe _what_ an algorithm should compute in **Qmod**, specify hardware constraints (such as maximum qubit width or circuit depth), and [Classiq](https://www.classiq.io/)'s constraint-based synthesis engine generates the optimal gate-level circuit and exports it to your chosen execution runtime.

## Core Architecture & Capabilities

- **Qmod Modeling Language & Python SDK**: Described in the [Classiq Qmod Reference](https://docs.classiq.io/qmod-reference) and [Classiq Qmod Tutorial](https://docs.classiq.io/getting-started/classiq_tutorial/Qmod_tutorial_part1), Qmod separates algorithmic logic from low-level qubit management. Available both as a standalone syntax in [Classiq](https://www.classiq.io/) Studio and embedded in Python (`pip install classiq` using `@qfunc`), it automates auxiliary qubit allocation, arithmetic expression synthesis, and automatic uncomputation.
- **Constraint-Based Synthesis & Qmod-to-Qmod Compiler**: Instead of relying on a single fixed decomposition for operations like multi-controlled gates or quantum arithmetic, [Classiq](https://www.classiq.io/)'s synthesizer searches across multiple valid circuit implementations to satisfy your `Constraints` (`max_width`, `optimization_parameter="depth"` vs. `"width"`). Its **Qmod-to-Qmod** architecture preserves classical loops rather than unrolling them, synthesizing massive circuits (such as 2048-bit Shor arithmetic) in seconds.
- **Fault Tolerance Engine**: Introduced in late 2026, [Classiq](https://www.classiq.io/)'s Fault Tolerance Engine translates synthesized logical programs into physical fault-tolerant execution plans—handling automated lattice surgery, surface-code qubit layout, routing, scheduling, and accumulated logical error estimation calibrated to a target hardware noise model.
- **[Classiq](https://www.classiq.io/) Studio & Agentic Quantum Engineering**: Detailed in the [Classiq Quantum Engineering Interface guide](https://docs.classiq.io/user-guide/ai/quantum-engineering-interface), [Classiq](https://www.classiq.io/) provides an interactive web IDE with hierarchical circuit block visualizers, an AI agent that turns papers or prompts into Qmod models, and plugins for external agentic editors like Cursor and Claude Code.

## How Classiq Connects to the Rest of the Ecosystem

|Platform / SDK|Integration Role|How They Work Together|
|---|---|---|
|**[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)**|Compiled GPU & HPC execution target|Exports loop-preserving `@cudaq.kernel` code; see the [Classiq + CUDA-Q integration guide](https://www.classiq.io/insights/classiq-cuda-q-faster-hybrid-quantum-workflows)|
|**[Qiskit](/SDKs/Qiskit)**|Circuit interchange & [IBM](https://www.ibm.com/quantum) QPU target|Bidirectional conversion (import [Qiskit](/SDKs/Qiskit) circuits or export synthesized Qmod to [Qiskit](/SDKs/Qiskit)/OpenQASM 3.0)|
|**[Amazon Braket](/SDKs/Amazon%20Braket)**|Multi-QPU execution & cloud hosting|Direct submission (`backend="braket/..."`) with device-aware synthesis (`emulate=True`) for [IonQ](https://www.ionq.com/), [IQM](https://iqm.tech/), [Rigetti](https://www.rigetti.com/), [AQT](https://www.aqt.eu/)|
|**[Microsoft Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK)**|Cloud hardware & academic access|Direct backend integration for [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/), and [Pasqal](https://www.pasqal.com/) targets alongside QIR/QASM workflows|
|**[PennyLane](/SDKs/PennyLane) & [Cirq](/SDKs/Google%20Cirq)**|Interoperable circuit formats|Exchanges synthesized circuits via OpenQASM 2.0/3.0 so you can combine [Classiq](https://www.classiq.io/) synthesis with external QML or scheduling|

## The Pipeline

| Step | Tool |
|---|---|
| **Model** the algorithm | Qmod, or Python with `@qfunc` |
| **Constrain** width or depth | `Constraints` |
| **Synthesize** a circuit | `synthesize`, which runs on [Classiq](https://www.classiq.io/)'s cloud service |
| **Inspect** the result | [Classiq](https://www.classiq.io/) Studio |
| **Export or execute** | OpenQASM, [Qiskit](/SDKs/Qiskit), [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) or a cloud backend |

## Licensing, Access & Practical Caveats

- **Proprietary core with open algorithm library.** Unlike [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), or [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q), [Classiq](https://www.classiq.io/)'s synthesis engine is a proprietary cloud-hosted SaaS backend (`classiq.authenticate()` is required), though its extensive algorithm catalog is open source on the [Classiq Library GitHub](https://github.com/Classiq/classiq-library).
- **Free academic vs. enterprise tiers.** Academic researchers and students can access [Classiq](https://www.classiq.io/) Studio and partner hardware free of charge through the [Classiq](https://www.classiq.io/) Academia program, while commercial teams license it via seat-based subscriptions on [AWS](https://aws.amazon.com/braket/) Marketplace or directly through [Classiq](https://www.classiq.io/).
- **When to use it vs. gate-level SDKs.** Use [Classiq](https://www.classiq.io/) when your bottleneck is designing complex quantum arithmetic, oracles, state preparation, or width-vs.-depth trade-offs—and pair it with **[Qiskit](/SDKs/Qiskit)**, **[TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)**, or **[CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)** when you need fine-grained pulse timing, custom transpiler passes, or real-time QEC decoding.


## From Qmod to CUDA-Q: The Qmod-to-Qmod Compiler

[Classiq](https://www.classiq.io/)’s Qmod-to-Qmod compiler translates high-level functional Qmod models into a lower-level, structurally intact Qmod intermediate representation rather than flattening programs into unrolled gate lists—allowing `qprog_to_cudaq_kernel()` **to emit compact, loop-preserving, parameterized** `@cudaq.kernel` **functions.**

In traditional circuit-flattening compilers, an iterative algorithm (such as QAOA with p layers, Quantum Amplitude Estimation, or Trotterized time evolution) is unrolled into one giant flat gate list before export, causing compilation time, file size, and [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) JIT overhead to scale linearly with iteration count. By keeping Qmod as both the input and output IR of synthesis, [Classiq](https://www.classiq.io/) preserves classical `repeat` loops, conditional branches, and symbolic `CReal` parameters all the way to [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q).

## Step-by-Step Pipeline: From Qmod to Parameterized CUDA-Q Kernel

### Model with Symbolic Parameters & Loops in Qmod
You write a high-level Qmod function (`@qfunc`) using symbolic parameters (`CReal`, `CArray[CReal]`), quantum types (`QArray`, `QNum`), and structured control flow (`repeat`, `if_`). Instead of hardcoding numerical angles or unrolling iterations in Python, you pass symbolic variables directly into gate rotations or arithmetic blocks.

### Synthesize to Low-Level Structural Qmod
Calling `qprog = synthesize(main, constraints=...)` runs [Classiq](https://www.classiq.io/)'s constraint solver. As detailed in the [Classiq Qmod-to-Qmod Compiler Architecture post](https://www.classiq.io/insights/qmod-to-qmod-a-new-compiler-architecture), the synthesizer resolves auxiliary qubit allocation, automatic uncomputation, and width-vs.-depth decompositions—emitting a **synthesized `QuantumProgram` that is itself valid low-level Qmod**, keeping loops rolled and symbolic parameters intact.

### Translate to a CUDA-Q Kernel
Using the `classiq[cudaq]` bridge documented in the [Classiq CUDA-Q SDK Reference](https://docs.classiq.io/sdk-reference/cudaq), you call `kernel = qprog_to_cudaq_kernel(qprog)`. Because the synthesized `QuantumProgram` retains loops and symbolic arguments, [Classiq](https://www.classiq.io/) maps Qmod `repeat` blocks directly to native [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) loops and turns symbolic `CReal` inputs into typed arguments on the returned `cudaq.PyKernel` (or sub-kernel if `is_main_kernel=False`).

### Run GPU-Accelerated Hybrid Loops & Parse Results
Inside a classical optimizer ([SciPy](https://scipy.org/), [PyTorch](https://pytorch.org/), or [JAX](https://docs.jax.dev/)), you pass updated numerical parameters directly into `cudaq.observe(kernel, spin_op, *params)` or `cudaq.sample(kernel, *params)` on an [NVIDIA](https://www.nvidia.com/) GPU target (`cudaq.set_target("nvidia")`) without re-synthesizing or re-compiling the kernel on each iteration, then decode bitstrings back into typed Qmod variables via `parse_cudaq_result(qprog, counts)`.

## End-to-End Python Example

Below is a complete workflow showing how a parameterized, looped Qmod ansatz synthesizes into a compact [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) kernel for GPU-accelerated expectation value evaluation:

```python
import cudaq
from classiq import *
from classiq.cudaq import (
    pauli_operator_to_cudaq_spin_op,
    parse_cudaq_result,
    qprog_to_cudaq_kernel,
)

# 1. Define a parameterized, loop-preserving Qmod model
@qfunc
def ansatz_layer(theta: CReal, phi: CReal, q: QArray[QBit]):
    repeat(
        count=q.len,
        iteration=lambda i: RY(theta, q[i]),
    )
    repeat(
        count=q.len - 1,
        iteration=lambda i: CX(q[i], q[i + 1]),
    )
    repeat(
        count=q.len,
        iteration=lambda i: RZ(phi, q[i]),
    )

@qfunc
def main(params: CArray[CReal, 2], q: Output[QArray[QBit, 4]]):
    allocate(q)
    # Keep a 6-layer loop rolled in the synthesized Qmod IR
    repeat(
        count=6,
        iteration=lambda _: ansatz_layer(params[0], params[1], q),
    )

# 2. Synthesize via Qmod-to-Qmod under hardware/depth constraints
qprog = synthesize(
    main,
    constraints=Constraints(optimization_parameter=OptimizationParameter.DEPTH),
)

# 3. Export to a parameterized CUDA-Q kernel (loops & args preserved)
cudaq.set_target("nvidia")
kernel = qprog_to_cudaq_kernel(qprog)

# 4. Execute fast GPU hybrid evaluations without re-compiling
hamiltonian = cudaq.spin.z(0) * cudaq.spin.z(1) + 0.5 * cudaq.spin.x(2)
energy = cudaq.observe(kernel, hamiltonian, [0.42, -1.15]).expectation()

# Or sample bitstrings and map back to typed Qmod output registers
counts = cudaq.sample(kernel, [0.42, -1.15], shots_count=2000)
df = parse_cudaq_result(qprog, counts)
```


## Practical Benefits & Platform Caveats

- **Constant-size compilation for deep iterative algorithms.** In [Classiq](https://www.classiq.io/)'s [31-qubit Iterative Quantum Amplitude Estimation (IQAE) benchmark](https://www.classiq.io/insights/classiq-cuda-q-faster-hybrid-quantum-workflows), keeping loops rolled through Qmod-to-Qmod synthesis and running on an [NVIDIA](https://www.nvidia.com/) A100 cut end-to-end synthesis and execution time from **67 minutes down to 2.5 minutes**.
- **Composable sub-kernels (`is_main_kernel=False`).** If you only want [Classiq](https://www.classiq.io/) to synthesize a complex arithmetic oracle or state-preparation block inside a larger hand-written [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) kernel, passing `is_main_kernel=False` to `qprog_to_cudaq_kernel` returns a callable sub-kernel you can invoke inside your own `@cudaq.kernel` via `apply_call()`.
- **OS & environment constraint.** As noted in the [Classiq](https://www.classiq.io/) documentation, the `classiq[cudaq]` translation extra is supported on **Linux** environments (or directly inside the browser-based [Classiq](https://www.classiq.io/) Studio IDE) where both `classiq` and `cudaq` are installed.

## When to Choose It

- **Choose it** when designing arithmetic, oracles or state preparation by hand is the bottleneck.
- **Look elsewhere** if you need an open-source tool that works offline: [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp).

## Sources

- [Classiq Platform](https://www.classiq.io/product)
- [Classiq Qmod Reference](https://docs.classiq.io/qmod-reference)
- [Classiq Qmod Tutorial](https://docs.classiq.io/getting-started/classiq_tutorial/Qmod_tutorial_part1)
- [Classiq Quantum Engineering Interface guide](https://docs.classiq.io/user-guide/ai/quantum-engineering-interface)
- [Classiq + CUDA-Q integration guide](https://www.classiq.io/insights/classiq-cuda-q-faster-hybrid-quantum-workflows)
- [Classiq Library GitHub](https://github.com/Classiq/classiq-library)
- [Classiq Qmod-to-Qmod Compiler Architecture post](https://www.classiq.io/insights/qmod-to-qmod-a-new-compiler-architecture)
- [Classiq CUDA-Q SDK Reference](https://docs.classiq.io/sdk-reference/cudaq)

See also: [SDKs](/SDKs/)


