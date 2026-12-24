---
title: "Google Qualtran"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, google, qualtran, fault_tolerance, resource_estimation, python, open_source]
excerpt: "Qualtran is Google Quantum AI's open-source Python library for expressing, simulating, and analyzing large-scale fault-tolerant quantum algorithms through building blocks called Bloqs."
---

# Google Qualtran

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
  - [Hierarchical Bloqs & Linear Soquet Typing](#hierarchical-bloqs--linear-soquet-typing)
  - [Symbolic & Call-Graph Resource Counting](#symbolic--call-graph-resource-counting)
  - [Expansive Fault-Tolerant Algorithm Standard Library](#expansive-fault-tolerant-algorithm-standard-library)
  - [Multi-Modal Verification & Tensor Contraction](#multi-modal-verification--tensor-contraction)
- [How Qualtran Relates to Other Frameworks](#how-qualtran-relates-to-other-frameworks)
- [The Pipeline](#the-pipeline)
- [Quick Start Example](#quick-start-example)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Google Qualtran](https://quantumai.google/qualtran) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed Python library (**`pip install qualtran`**, Python 3.12+) from [Google Quantum AI](https://quantumai.google/) for expressing, simulating, and analyzing large-scale fault-tolerant quantum algorithms through hierarchical building blocks called Bloqs.

| | |
|---|---|
| **Developer** | [Google Quantum AI](https://quantumai.google/) |
| **Version checked** | 0.7.0 (22 January 2026) |
| **Languages** | Python 3.12 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, pre-1.0 |
| **Hardware** | None; analyzes algorithms and does not run them on hardware |

Unlike gate-level circuit SDKs (such as [Cirq](/SDKs/Google%20Cirq) or [Qiskit](/SDKs/Qiskit)) that flatten programs into flat lists of individual gates, Qualtran represents algorithms as **typed, composable subroutine graphs**—enabling symbolic gate counting (`T` and `Toffoli` counts), call-graph visualization, and physical surface-code resource estimation on algorithms with billions of logical operations without unrolling them in memory.

## Core Architecture & Capabilities

### Hierarchical Bloqs & Linear Soquet Typing
Documented in the [Qualtran Bloq API Reference](https://qualtran.readthedocs.io/en/latest/reference/qualtran/Bloq.html), every operation—from a single `TGate` up to modular exponentiation (`ModExp`) or block encoding—inherits from the `Bloq` base class. Subroutines wire typed input/output registers (`LEFT`, `RIGHT`, `THRU`) using `Soquet` handles that enforce quantum no-cloning and no-deleting rules at construction time.

### Symbolic & Call-Graph Resource Counting
Instead of flattening a billion-gate circuit to count non-Clifford gates, `qualtran.resource_counting` traverses the `Bloq` call graph using `get_cost_value(bloq, QECGatesCost())`. It supports `SymPy` symbolic parameters (such as bit sizes n or precision ε), generating analytical formulas for `T`, `Toffoli`, and Clifford counts alongside surface-code wall-clock time and physical qubit estimates (detailed in the [Qualtran research paper](https://research.google/pubs/expressing-and-analyzing-quantum-algorithms-with-qualtran/)).

### Expansive Fault-Tolerant Algorithm Standard Library
Listed in the [Qualtran Bloqs Library](https://qualtran.dev/getting-started), Qualtran ships hundreds of pre-built, peer-reviewed fault-tolerant primitives—including **quantum chemistry** (Sparse, Single/Double Factorization, Tensor Hypercontraction, First Quantization), **cryptography** (Shor's `ModExp`, Elliptic Curve Cryptography), **arithmetic** (fixed-point math, Galois field `GF(2)` arithmetic, unary iteration), and **block encodings**.

### Multi-Modal Verification & Tensor Contraction
Even when a full algorithm is too large to simulate directly, Qualtran lets you verify individual subroutines via classical reversible simulation (`call_classically`), dense tensor-network contraction (`tensor_contract` backed by `Quimb`), and interactive call-graph/circuit diagrams (`show_bloq` in Jupyter or the [Qualtran visual web explorer](https://qualtran.dev/)).

## How Qualtran Relates to Other Frameworks

|Framework / Tool|Primary Focus|How It Relates to Qualtran|
|---|---|---|
|**[Cirq](/SDKs/Google%20Cirq)**|NISQ circuit building & Moment scheduling|Built-in bidirectional interop (`bloq.as_cirq_op()`, `CirqGateAsBloq`) to lower Bloqs to [Cirq](/SDKs/Google%20Cirq) circuits|
|**[PennyLane](/SDKs/PennyLane)**|QML, QJIT compilation & resource profiling|First-class bridge (`qml.FromBloq`, `qml.to_bloq`) lets you mix Qualtran Bloqs in [PennyLane](/SDKs/PennyLane) circuits|
|**[Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) (qdk.qre)**|Q# programming & physical FTQC sizing|Complementary: Qualtran excels at symbolic algorithm call graphs; `qdk.qre` models detailed magic-state factories|
|**[Classiq Platform](/SDKs/Classiq%20Platform)**|Automated constraint-based circuit synthesis|[Classiq](/SDKs/Classiq%20Platform) automatically synthesizes gate implementations from constraints; Qualtran gives explicit white-box control|
|**[Google Stim](/SDKs/Google%20Stim)**|Fast Clifford QEC syndrome sampling|Adjacent layers: Qualtran estimates logical algorithm costs, while [Stim](/SDKs/Google%20Stim) simulates physical QEC thresholds|

## The Pipeline

| Step | Tool |
|---|---|
| **Express** the algorithm | `Bloq` classes, ready-made or your own |
| **Decompose** into subroutines | `decompose_bloq()` |
| **Verify** small parts | `call_classically` and tensor contraction |
| **Count** gates | `get_cost_value` with `QECGatesCost` |
| **Estimate or export** | Surface-code resource models, or conversion to [Cirq](/SDKs/Google%20Cirq) |

## Quick Start Example

Available on the [Qualtran GitHub repository](https://github.com/quantumlib/Qualtran), you can compute exact or symbolic `T`/`Toffoli` gate counts and inspect decompositions in a few lines of Python:


```bash
pip install qualtran
```


```python
import sympy
from qualtran.bloqs.cryptography.rsa import ModExp
from qualtran.resource_counting import QECGatesCost, get_cost_value

# 1. Instantiate a modular exponentiation Bloq with a symbolic register bit-size 'n'
n = sympy.Symbol("n")
modexp = ModExp(base=4, mod=15, exp_bitsize=3, x_bitsize=n)

# 2. Compute symbolic fault-tolerant gate costs without unrolling the circuit
cost = get_cost_value(modexp, QECGatesCost())
print("Symbolic FTQC gate cost:", cost)

# 3. Decompose one level down into constituent Bloqs
composite_bloq = modexp.decompose_bloq()
```

## When to Choose It

- **Choose it** to work out what a fault-tolerant algorithm would cost.
- **Look elsewhere** for physical-layer estimates with detailed factories ([Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK)) or QEC sampling ([Google Stim](/SDKs/Google%20Stim)).

## Sources

- [Google Qualtran](https://quantumai.google/qualtran)
- [Qualtran Bloq API Reference](https://qualtran.readthedocs.io/en/latest/reference/qualtran/Bloq.html)
- [Qualtran research paper](https://research.google/pubs/expressing-and-analyzing-quantum-algorithms-with-qualtran/)
- [Qualtran Bloqs Library](https://qualtran.dev/getting-started)
- [Qualtran visual web explorer](https://qualtran.dev/)
- [Qualtran GitHub repository](https://github.com/quantumlib/Qualtran)

See also: [SDKs](/SDKs/)


