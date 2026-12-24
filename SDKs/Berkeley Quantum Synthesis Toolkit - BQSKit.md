---
title: "Berkeley Quantum Synthesis Toolkit - BQSKit"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantum_compiler, circuit_synthesis, circuit_optimization, open_source]
excerpt: "BQSKit is Berkeley Lab's open-source quantum compiler, which uses numerical synthesis and circuit instantiation to target any gate set and hardware topology."
---

# Berkeley Quantum Synthesis Toolkit - BQSKit

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
  - [Numerical Circuit Instantiation (QFactor)](#numerical-circuit-instantiation-qfactor)
  - [Multi-Scale Synthesis Engines (QSearch, LEAP, QFAST, QGO)](#multi-scale-synthesis-engines-qsearch-leap-qfast-qgo)
  - [Gate-Set & Qudit Portability (MachineModel)](#gate-set--qudit-portability-machinemodel)
  - [Permutation-Aware Routing & Fault-Tolerant Extensions](#permutation-aware-routing--fault-tolerant-extensions)
- [How BQSKit Compares to Other Compilers](#how-bqskit-compares-to-other-compilers)
- [The Pipeline](#the-pipeline)
- [Quick Start & Practical Caveats](#quick-start--practical-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[BQSKit (Berkeley Quantum Synthesis Toolkit)](https://bqskit.lbl.gov/) is a free, open-source (BSD-licensed) optimizing quantum compiler developed by Lawrence Berkeley National Laboratory (LBNL) that compiles circuits to any target gate set and hardware topology using numerical synthesis and circuit instantiation rather than fixed, rule-based gate identities.

| | |
|---|---|
| **Developer** | Lawrence Berkeley National Laboratory |
| **Version checked** | 1.2.1 (30 August 2025) |
| **Languages** | Python 3.8 or later |
| **License** | BSD 3-Clause |
| **Status** | Repository active in August 2026; no release since 1.2.1 |
| **Hardware** | None directly; compiles for any gate set and topology |

While traditional transpilers (like [Qiskit](/SDKs/Qiskit)'s standard passes or [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)) rely on algebraic rewrite rules and analytical decompositions (such as KAK or Solovay-Kitaev), BQSKit treats compilation as a **numerical optimization problem**: it partitions large circuits into smaller blocks, computes each block's target unitary matrix, and searches for the shortest sequence of target native gates whose parameterized matrix matches that unitary within a chosen error threshold.

## Core Architecture & Capabilities

### Numerical Circuit Instantiation (QFactor)
At the heart of BQSKit is **instantiation**: given a candidate circuit skeleton of parameterized native gates, optimizers like **QFactor** (which uses tensor-network contraction and analytic gradients) tune the gate angles to approximate a target unitary. This separates a circuit's mathematical function from its gate structure and scales to 12+ qubit blocks and 100+ qubit gate-deletion pipelines.

### Multi-Scale Synthesis Engines (QSearch, LEAP, QFAST, QGO)
As detailed in the BQSKit Documentation, BQSKit combines multiple synthesis algorithms depending on block size: **QSearch** (optimal-depth A* search for ≤4 qubits), **LEAP** (best-quality synthesis up to 6 qubits), **QFAST** (fast synthesis up to 8 qubits), and **QGO** (Quantum Global Optimization), which partitions 60–100+ qubit circuits into sub-blocks, re-synthesizes each block, and reassembles them—often cutting two-qubit gate counts by up to 50% over rule-based compilers.

### Gate-Set & Qudit Portability (MachineModel)
You define any target hardware using `MachineModel(num_qudits, gate_set=..., coupling_graph=...)`—supporting arbitrary single- and multi-qubit gates, mixed entangling gates, and even multi-level **qudits** (such as qutrits) without needing custom algebraic decomposition rules for every new chip.

### Permutation-Aware Routing & Fault-Tolerant Extensions
BQSKit embeds qubit routing directly into synthesis via **permutation-aware synthesis** (finding optimal qubit permutations without blindly inserting SWAP chains) alongside standard `SabreLayoutPass` passes. Its `bqskit-ft` extension adds high-precision `Clifford+T` synthesis (`GridSynthPass`), **TopoLS** lattice-surgery compilation, and **AlphaSyndrome** syndrome scheduling.

## How BQSKit Compares to Other Compilers

|Attribute|BQSKit|[Qiskit](/SDKs/Qiskit) Transpiler|[Quantinuum TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)|
|---|---|---|---|
|**Core Optimization Method**|Partitioning + numerical unitary instantiation|Rule-based DAG passes + SABRE / RL routing|Algebraic ZX/peephole passes + graph routing|
|**Custom Gate Sets & Qudits**|✅ Automatic for any gate set or qudit dimension|⚠️ Requires custom equivalence library rules|⚠️ Best for standard 1Q/2Q gate sets|
|**Compile Time vs. Gate Count**|Slower (seconds–minutes); deepest CNOT reduction|Very fast (milliseconds–seconds)|Fast; strong trapped-ion & Clifford optimization|
|**Distributed Execution**|✅ Native multi-node MPI / Dask cluster support|Single-node multithreading ([Rust](https://rust-lang.org/) passes)|Single-node C++ execution|
|**Ecosystem Integration**|Middleware (`bqskit_to_qiskit`, OpenQASM, [Mitiq](/SDKs/Mitiq))|Full-stack SDK + [IBM Quantum](https://www.ibm.com/quantum) runner|Full-stack SDK + [Quantinuum](https://www.quantinuum.com/) Nexus / [Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy)|

## The Pipeline

| Step | Tool |
|---|---|
| **Import** a circuit | OpenQASM 2.0, or converters from [Qiskit](/SDKs/Qiskit) and [Cirq](/SDKs/Google%20Cirq) |
| **Describe** the target | `MachineModel` with a gate set and coupling graph |
| **Partition** into small blocks | Partitioning passes |
| **Resynthesize** each block | QSearch, LEAP or QFAST, tuned numerically by QFactor |
| **Reassemble and export** | `compile` returns a circuit to save or convert back |

## Quick Start & Practical Caveats

- **Trade-off between compile time and circuit quality.** Because numerical instantiation runs iterative gradient descent over circuit blocks, BQSKit takes noticeably longer to compile than [Qiskit](/SDKs/Qiskit) or [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)—making it ideal as a final offline optimization pass before expensive QPU runs (or distributed across HPC nodes), rather than inside tight inner loops where circuit structure changes every iteration.
- **Drop-in middleware workflow.** Available on the [BQSKit GitHub repository](https://github.com/bqskit/bqskit) and demonstrated in the BQSKit Tutorial notebooks, BQSKit converts seamlessly to and from [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and OpenQASM 2.0:

```bash
pip install bqskit
```


```python
from bqskit import Circuit, MachineModel, compile
from bqskit.ext import bqskit_to_qiskit, qiskit_to_bqskit
from bqskit.ir.gates import CZGate, RZGate, SXGate

# 1. Load from QASM or convert an existing Qiskit circuit
circuit = Circuit.from_file("input.qasm")  # or: qiskit_to_bqskit(qc)

# 2. Define any target hardware gate set and coupling graph
model = MachineModel(
    num_qudits=circuit.num_qudits,
    gate_set={RZGate(), SXGate(), CZGate()},
    coupling_graph=[(0, 1), (1, 2), (2, 3)],
)

# 3. Compile with optimization_level (1 = fast, 2 = balanced, 3 = deep synthesis, 4 = heavy)
compiled = compile(circuit, model=model, optimization_level=3)
compiled.save("output.qasm")
# qiskit_qc = bqskit_to_qiskit(compiled)
```

## When to Choose It

- **Choose it** when fewer two-qubit gates matter more than compile time.
- **Look elsewhere** for fast everyday compilation: [Qiskit](/SDKs/Qiskit) or [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy).

## Sources

- [BQSKit (Berkeley Quantum Synthesis Toolkit)](https://bqskit.lbl.gov/)
- [BQSKit GitHub repository](https://github.com/bqskit/bqskit)

See also: [SDKs](/SDKs/)


