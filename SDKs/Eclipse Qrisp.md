---
title: "Eclipse Qrisp"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qrisp, quantum_programming, high_level_programming, python, open_source]
excerpt: "Eclipse Qrisp is an open-source Python framework for writing quantum algorithms with typed variables, ordinary arithmetic, and automatic uncomputation instead of individual gates and qubits."
---

# Eclipse Qrisp

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [The Idea](#the-idea)
- [Main Building Blocks](#main-building-blocks)
  - [Quantum Types](#quantum-types)
  - [Automatic Uncomputation](#automatic-uncomputation)
  - [Operators and Block Encodings](#operators-and-block-encodings)
  - [Ready-Made Algorithms](#ready-made-algorithms)
  - [Jasp](#jasp)
- [The Pipeline](#the-pipeline)
- [Examples](#examples)
  - [Multiply Two Numbers](#multiply-two-numbers)
  - [Control a Whole Block](#control-a-whole-block)
  - [Solve x² = 9 with Grover's Algorithm](#solve-x²--9-with-grovers-algorithm)
  - [Estimate Resources with Jasp](#estimate-resources-with-jasp)
- [Hardware and Interoperability](#hardware-and-interoperability)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Eclipse Qrisp](https://qrisp.eu/) (`pip install qrisp`) is an open-source Python framework for writing quantum algorithms with typed variables, ordinary arithmetic and automatic uncomputation, instead of individual gates and qubits. The code still compiles to standard circuits that run on simulators and hardware.

| | |
|---|---|
| **Developer** | The [Qrisp](https://qrisp.eu/) authors, an Eclipse Foundation project |
| **Version checked** | 0.9.10 (17 October 2026) |
| **Languages** | Python 3.11 to 3.13 |
| **License** | EPL 2.0, or GPL 2.0 with Classpath exception |
| **Status** | Active, pre-1.0 |
| **Hardware** | [IQM](https://iqm.tech/), [IBM](https://www.ibm.com/quantum) and [AQT](https://www.aqt.eu/) through built-in backends |

## The Idea

In a gate-level SDK, multiplying two numbers means choosing a multiplier circuit, wiring registers and decoding bitstrings. In [Qrisp](https://qrisp.eu/) you write `a * b`. The compiler picks the circuit, manages temporary qubits and returns decoded values.

| Gate-level concept | [Qrisp](https://qrisp.eu/) equivalent |
|---|---|
| Qubit register | `QuantumVariable`, or a typed subclass |
| Bitstring results | Decoded values, such as numbers or booleans |
| Hand-built arithmetic circuit | `+`, `-`, `*` and comparisons |
| Controlled version of a circuit | `with control(q):` |
| Inverse of a circuit | `with invert():` |
| Manual ancilla cleanup | `@auto_uncompute`, or `.uncompute()` |

## Main Building Blocks

### Quantum Types

- **`QuantumFloat`**: integers and fractions with a chosen size, exponent and sign.
- **`QuantumBool`**: a single-qubit truth value, often the result of a comparison.
- **`QuantumModulus`**: integers modulo N, used in Shor's algorithm.
- **`QuantumChar`** and **`QuantumString`**: text.
- **`QuantumArray`**: a multidimensional array of any quantum type, with [NumPy](https://numpy.org/)-style slicing.

You can define your own type by subclassing `QuantumVariable` and writing a `decoder` method.

### Automatic Uncomputation

Temporary values must be returned to zero, or they stay entangled with the result and spoil interference. [Qrisp](https://qrisp.eu/) automates this with the **Unqomp** algorithm from [ETH Zürich](https://ethz.ch/en.html), which avoids some of the repeated work of simply running the computation backwards. The `recompute` option saves qubits at the cost of extra gates.

### Operators and Block Encodings

- **`QubitOperator`** and **`FermionicOperator`** describe Hamiltonians, with automatic Jordan-Wigner transformation for fermions.
- **`BlockEncoding`** supports quantum linear algebra with [NumPy](https://numpy.org/)-like operations, including matrix inversion and Hamiltonian simulation. Version 0.9 added the quantum singular value transform (QSVT).

### Ready-Made Algorithms

The package includes Shor, Grover, QAOA, VQE, quantum phase and amplitude estimation, quantum backtracking, quantum Monte Carlo integration, HHL and Lanczos methods.

### Jasp

**Jasp** is [Qrisp](https://qrisp.eu/)'s compilation route for large programs. It traces your code with **[JAX](https://docs.jax.dev/)** instead of building the circuit gate by gate in Python, and can lower it to QIR. This brings two benefits:

- **Speed**: the documentation notes that a 35-bit modular multiplication takes about 20 seconds to compile without Jasp.
- **Real-time classical logic**: measurement results can be processed while the quantum program is still running.

It also provides resource estimation, as in the last example below.

## The Pipeline

| Step | Tool |
|---|---|
| **Declare** typed variables | `QuantumFloat`, `QuantumBool`, `QuantumArray` and others |
| **Write** the algorithm | Python operators and functions, with `control` and `invert` blocks |
| **Clean up** temporary qubits | `@auto_uncompute` |
| **Compile** | `qs.compile()` for circuits, or Jasp for large and hybrid programs |
| **Estimate** resources | `count_ops` and `depth` |
| **Run** | Built-in simulator, or `get_measurement(backend=...)` |

## Examples

All four were run with [Qrisp](https://qrisp.eu/) 0.9.10 on the built-in simulator.

### Multiply Two Numbers

```python
from qrisp import QuantumFloat

a = QuantumFloat(6)
b = QuantumFloat(6)
a[:] = 3
b[:] = 4

res = a * b
print(res)                # {12: 1.0}

qc = res.qs.compile()     # the circuit behind it
print(qc.num_qubits(), qc.depth())    # 25 277
```

### Control a Whole Block

```python
from qrisp import QuantumBool, QuantumFloat, control, h, multi_measurement

q = QuantumBool()
h(q)
a = QuantumFloat(3)
a[:] = 2

with control(q):
    a += 3

print(multi_measurement([q, a]))      # {(False, 2): 0.5, (True, 5): 0.5}
```

### Solve x² = 9 with Grover's Algorithm

```python
from qrisp import QuantumFloat, auto_uncompute, z
from qrisp.grover import grovers_alg

@auto_uncompute
def oracle(x):
    z(x * x == 9)         # mark the solutions

x = QuantumFloat(3, signed=True)      # integers from -8 to 7
grovers_alg(x, oracle, winner_state_amount=2)
print(x.get_measurement())
```

The solutions 3 and -3 each appear with probability 0.47; every other value is below 0.004. The decorator uncomputes both the square and the comparison.

### Estimate Resources with Jasp

```python
from qrisp import QuantumFloat, count_ops, h, jaspify, measure

def kernel(n):
    a = QuantumFloat(n)
    b = QuantumFloat(n)
    h(a)
    b[:] = 3
    return measure(a * b)

print(jaspify(kernel)(4))                         # one random multiple of 3
print(count_ops(meas_behavior="0")(kernel)(20))   # gate counts for 20-bit inputs
```

The 20-bit version is counted without being simulated: 1,300 `t`, 1,300 `t_dg` and 8,347 `cx` gates, among others. `meas_behavior="0"` assumes that every mid-circuit measurement returns 0.

## Hardware and Interoperability

| Backend class | Target | Install |
|---|---|---|
| `IQMBackend` | [IQM](https://iqm.tech/) Resonance | `pip install "qrisp[iqm]"` |
| `QiskitBackend` | Qiskit Aer and other Qiskit-compatible backends | `pip install "qrisp[qiskit]"` |
| `QiskitRuntimeBackend` | [IBM Quantum](https://www.ibm.com/quantum) hardware | `pip install "qrisp[qiskit]"` |
| `AQTBackend` | [AQT](https://www.aqt.eu/) Arnica cloud | `pip install "qrisp[aqt]"` |

- **Other vendors**: subclass `Backend`, or export the compiled circuit as OpenQASM 2 with `qc.qasm()`.
- **[CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)**: the `qrisp[cudaq]` extra compiles [Qrisp](https://qrisp.eu/) programs for [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q).
- **Catalyst**: the `qrisp[catalyst]` extra connects Jasp to the compiler used by [PennyLane](/SDKs/PennyLane).

*The hardware backends were not run for this note, since they need accounts.*

> [!warning] Strict dependency versions
> Version 0.9.10 requires exactly `jax==0.7.1` and a [Qiskit](/SDKs/Qiskit) version below 2.6, so use a separate environment if other projects need newer releases. Intel Macs are not supported.

## When to Choose It

- **Choose it** for algorithms built on arithmetic, oracles or search, where managing temporary qubits by hand is the hard part.
- **Choose it** to estimate the resources of large algorithms without building the full circuit.
- **Look elsewhere** for pulse-level control ([Pulse-Level Control SDKs - QUA, LabOne Q and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox)) or fine control over routing ([Qiskit](/SDKs/Qiskit)).
- **Related**: [Silq](/SDKs/Silq) has uncomputation built into the language, [Classiq Platform](/SDKs/Classiq%20Platform) is a commercial high-level alternative, and [Google Qualtran](/SDKs/Google%20Qualtran) focuses on fault-tolerant cost analysis.

## Sources

- [Eclipse Qrisp website](https://qrisp.eu/)
- [Qrisp reference](https://qrisp.eu/reference/index.html)
- [Qrisp tutorials](https://qrisp.eu/general/tutorial/index.html)
- [Shor's algorithm tutorial](https://qrisp.eu/general/tutorial/Shor.html)
- [Uncomputation in Qrisp](https://qrisp.eu/reference/Core/Uncomputation.html)
- [Jasp documentation](https://qrisp.eu/reference/Jasp/index.html)
- [Backend interface](https://qrisp.eu/reference/Backend%20Interface/index.html)
- [Qrisp 0.9 changelog](https://qrisp.eu/general/changelog/0.9.html)
- [Qrisp on GitHub](https://github.com/eclipse-qrisp/Qrisp)
- [qrisp on PyPI](https://pypi.org/project/qrisp/)
- [Qrisp paper](https://arxiv.org/abs/2406.14792)
- [Eclipse Foundation project page](https://projects.eclipse.org/projects/technology.qrisp)

See also: [SDKs](/SDKs/), Eclipse Qrisp Web Clip


