---
title: "MindSpore MindQuantum"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, mindspore, quantum_machine_learning, quantum_simulation, variational_algorithms, python]
excerpt: "MindQuantum is a hybrid quantum-classical framework from the MindSpore community that combines a fast circuit simulator with automatic differentiation for NISQ algorithms."
---

# MindSpore MindQuantum

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Expectation Value and Gradient](#example-expectation-value-and-gradient)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[MindQuantum](https://www.mindspore.cn/mindquantum/docs/en/master/index.html) (`pip install mindquantum`) is a hybrid quantum-classical framework from the [MindSpore](https://www.mindspore.cn/en) community, combining a fast circuit simulator with automatic differentiation. It targets NISQ algorithms: quantum machine learning, chemistry simulation, and optimization.

| | |
|---|---|
| **Developer** | [MindSpore](https://www.mindspore.cn/en) community ([MindSpore](https://www.mindspore.cn/en) is [Huawei](https://www.huawei.com/en/)'s deep-learning framework) |
| **Version checked** | 0.13.0 (26 November 2026) |
| **Languages** | Python 3.9 to 3.12 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | Simulation is the main focus |

## What It Is For

- **Parameterized circuits** with a compact chained syntax: `Circuit().h(0).rx("theta", 1)`.
- **Gradients from the simulator**: `get_expectation_with_grad` returns the expectation value and its derivative together.
- **[MindSpore](https://www.mindspore.cn/en) integration** for training quantum neural networks as model layers. The circuit and gradient features below ran without installing [MindSpore](https://www.mindspore.cn/en).

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a parameterized circuit | `Circuit` |
| **Define** the observable | `Hamiltonian` with a `QubitOperator` |
| **Select** a simulator | `Simulator("mqvector", n)` |
| **Compute** value and gradient | `get_expectation_with_grad` |
| **Train** | [MindSpore](https://www.mindspore.cn/en), or another optimizer |

## Example: Expectation Value and Gradient

```python
from mindquantum.core.circuit import Circuit
from mindquantum.core.operators import Hamiltonian, QubitOperator
from mindquantum.simulator import Simulator

circuit = Circuit().h(0).rx("theta", 1).x(1, 0)   # x(target, control) is a CNOT
ham = Hamiltonian(QubitOperator("Z0 Z1"))

sim = Simulator("mqvector", 2)
grad_ops = sim.get_expectation_with_grad(ham, circuit)
value, gradient = grad_ops([0.5])
print(value.real, gradient.real)
```

Output (run with 0.13.0): `0.8776` and `-0.4794`, which are cos(0.5) and -sin(0.5).

> [!warning] Argument order
> Controlled gates take the **target first**, then the control: `x(1, 0)` is a CNOT controlled by qubit 0. This is the reverse of [Qiskit](/SDKs/Qiskit) and [Cirq](/SDKs/Google%20Cirq).

## When to Choose It

- **Choose it** for variational work inside the [MindSpore](https://www.mindspore.cn/en) ecosystem.
- **Look elsewhere** if your models are in [PyTorch](https://pytorch.org/) or [JAX](https://docs.jax.dev/): see [PennyLane](/SDKs/PennyLane) or [TensorCircuit-NG](/SDKs/TensorCircuit-NG).

## Sources

- [MindQuantum on GitHub](https://github.com/mindspore-ai/mindquantum)
- [mindquantum on PyPI](https://pypi.org/project/mindquantum/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


