---
title: "Yao.jl"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, julia, quantum_simulation, differentiable_programming, algorithm_design, open_source]
excerpt: "Yao.jl is an open-source quantum computing framework written natively in Julia for fast circuit simulation, automatic differentiation, and extensible algorithm design."
---

# Yao.jl

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
  - [Quantum Block Intermediate Representation (QBIR)](#quantum-block-intermediate-representation-qbir)
  - [Constant-Memory Reversible Automatic Differentiation](#constant-memory-reversible-automatic-differentiation)
  - [Batched Registers & Native CUDA Acceleration (CuYao.jl)](#batched-registers--native-cuda-acceleration-cuyaojl)
  - [Modular Ecosystem & Tensor-Network Extensions](#modular-ecosystem--tensor-network-extensions)
- [How Yao.jl Compares to Python Frameworks](#how-yaojl-compares-to-python-frameworks)
- [The Pipeline](#the-pipeline)
- [Quick Start & OpenQASM Interoperability](#quick-start--openqasm-interoperability)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Yao.jl](https://yaoquantum.org/) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed quantum computing framework written natively in [Julia](https://julialang.org/) (**`pkg> add Yao`**) for high-speed circuit simulation, reversible automatic differentiation, and extensible quantum algorithm design.

| | |
|---|---|
| **Developer** | QuantumBFS community |
| **Version checked** | 0.9.4 (12 December 2026) |
| **Languages** | [Julia](https://julialang.org/) |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, pre-1.0 |
| **Hardware** | None directly; can export OpenQASM |

Unlike Python SDKs that wrap C++ or [Rust](https://rust-lang.org/) backends to overcome Python interpreter overhead, Yao leverages [Julia](https://julialang.org/)'s native multiple dispatch and just-in-time (JIT) compilation. It models quantum circuits as hierarchical algebraic trees called **Quantum Blocks** (`YaoBlocks`), delivering state-of-the-art simulation speed on CPUs and [NVIDIA](https://www.nvidia.com/) GPUs (`CuYao.jl`) without language-boundary friction.

## Core Architecture & Capabilities

### Quantum Block Intermediate Representation (QBIR)
As detailed in the [Yao.jl Differentiable Quantum Programming post](https://julialang.org/blog/2019/12/yao-differentiable-quantum-programming/), Yao represents both circuits and observables as composable block trees (`chain`, `kron`, `put`, `control`, `repeat`) rather than flat gate lists. Because Hamiltonians and circuits share the exact same `AbstractBlock` interface, you can differentiate, invert (`'`), or inspect matrices (`mat(...)`) on any sub-block directly.


### Constant-Memory Reversible Automatic Differentiation
Rather than relying on slow parameter-shift rules or caching every intermediate statevector during backpropagation, Yao's built-in `Yao.AD` engine exploits the **unitary reversibility of quantum gates** (documented in the [Yao.jl framework paper](https://arxiv.org/html/1912.10877v3)). During the backward pass, it uncomputes intermediate states in-place—achieving O(1) memory overhead regardless of circuit depth.


### Batched Registers & Native CUDA Acceleration (CuYao.jl)
Described in the [Yao CUDA Extension documentation](https://docs.yaoquantum.org/dev/man/cuda.html) and [CuYao package reference](https://juliapackages.com/p/cuyao), Yao supports natively batched quantum registers (`nbatch=1000`) to evaluate thousands of parallel states or shots simultaneously. Piping any register to `|> cu` moves execution onto [NVIDIA](https://www.nvidia.com/) GPUs with zero changes to your circuit code.


### Modular Ecosystem & Tensor-Network Extensions
Hosted under the [QuantumBFS Yao.jl GitHub organization](https://github.com/QuantumBFS/Yao.jl), Yao is structured as a lightweight meta-package combining `YaoArrayRegister`, `YaoBlocks`, `YaoSym` (symbolic computation via SymEngine), and `YaoToEinsum.jl` (converting circuits into tensor networks for large-qubit contraction).


## How Yao.jl Compares to Python Frameworks

|Attribute|Yao.jl|[PennyLane](/SDKs/PennyLane)|[Qiskit](/SDKs/Qiskit) / [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)|
|---|---|---|---|
|**Host Language & Engine**|100% native [Julia](https://julialang.org/) (JIT + multiple dispatch)|Python frontend + C++ Lightning / [MLIR](https://mlir.llvm.org/)|Python / C++ / [Rust](https://rust-lang.org/) compiled engines|
|**Gradient Computation**|In-place reversible backprop (O(1) memory)|Adjoint diff, backprop & parameter-shift|Parameter-shift or external autodiff|
|**Hardware Routing & QPUs**|⚠️ Simulator-focused; exports via OpenQASM|✅ Multi-QPU plugins ([Braket](/SDKs/Amazon%20Braket), [IBM](https://www.ibm.com/quantum), [IonQ](https://www.ionq.com/))|✅ Native hardware routing & QPU runtimes|
|**Custom Gate Extensions**|Overload [Julia](https://julialang.org/) methods on `PrimitiveBlock`|Subclass `Operation` + custom decomposition|C++/[Rust](https://rust-lang.org/) kernel or gate definitions|

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit from blocks | `chain`, `put` and `control` |
| **Prepare** a register | `zero_state` |
| **Apply** the circuit | The pipe operator `\|>` |
| **Measure or differentiate** | `expect`, and `expect'` for gradients |
| **Accelerate or export** | CuYao for GPUs, `qasm` for OpenQASM |

## Quick Start & OpenQASM Interoperability

- **Hardware execution workflow.** Yao does not maintain direct cloud QPU drivers for [IBM](https://www.ibm.com/quantum), [IonQ](https://www.ionq.com/), or [AWS](https://aws.amazon.com/braket/). Instead, as shown in the Yao OpenQASM Support documentation, you prototype and differentiate algorithms in [Julia](https://julialang.org/) and use `qasm(circuit)` / `parseblock(...)` to exchange circuits with [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), or [PennyLane](/SDKs/PennyLane) for hardware routing and execution.
- **Minimal [Julia](https://julialang.org/) example.** Because gates are composed as [Julia](https://julialang.org/) expressions, building a Quantum Fourier Transform (QFT) or differentiating an expectation value takes only a few lines:


```
using Yao

# 1. Build a 4-qubit Quantum Fourier Transform using Quantum Blocks
A(i, j) = control(i, j => shift(2π / (1 << (i - j + 1))))
B(n, k) = chain(n, j == k ? put(k => H) : A(j, k) for j in k:n)
qft(n) = chain(B(n, k) for k in 1:n)

# 2. Apply to a zero statevector and compute expectation value
reg = zero_state(4) |> qft(4)
energy = expect(put(4, 1 => Z), reg)

# 3. Export circuit to OpenQASM for execution in Qiskit, Cirq, or PennyLane
qasm_str = qasm(qft(4); include_header=true)
```

## When to Choose It

- **Choose it** if you work in [Julia](https://julialang.org/) and want fast, extensible simulation.
- **Look elsewhere** for Python: [Qulacs](/SDKs/Qulacs) or [PennyLane](/SDKs/PennyLane).

## Sources

- [Yao.jl](https://yaoquantum.org/)
- [Yao.jl Differentiable Quantum Programming post](https://julialang.org/blog/2019/12/yao-differentiable-quantum-programming/)
- [Yao.jl framework paper](https://arxiv.org/html/1912.10877v3)
- [Yao CUDA Extension documentation](https://docs.yaoquantum.org/dev/man/cuda.html)
- [CuYao package reference](https://juliapackages.com/p/cuyao)
- [QuantumBFS Yao.jl GitHub organization](https://github.com/QuantumBFS/Yao.jl)

See also: [SDKs](/SDKs/)


