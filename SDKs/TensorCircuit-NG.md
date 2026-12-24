---
title: "TensorCircuit-NG"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, tensor_networks, quantum_machine_learning, quantum_simulation, differentiable_programming, python, open_source]
excerpt: "TensorCircuit-NG is an open-source quantum framework built on tensor networks and machine-learning backends, and the maintained successor to Tencent's TensorCircuit."
---

# TensorCircuit-NG


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Compiled Gradient](#example-compiled-gradient)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[TensorCircuit-NG](https://tensorcircuit-ng.readthedocs.io/) (`pip install tensorcircuit-ng`) is an open-source quantum framework built on tensor networks and modern machine-learning backends ([JAX](https://docs.jax.dev/), TensorFlow and [PyTorch](https://pytorch.org/)). It is the maintained successor to Tencent's [TensorCircuit](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs), led by the original development team, and is designed as a drop-in replacement.

| | |
|---|---|
| **Developer** | The original [TensorCircuit](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) development team |
| **Version checked** | 1.11.0 (25 November 2026) |
| **Languages** | Python 3.9 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | Supported, according to the README; simulation is the main focus |

## What It Is For

- **Differentiable simulation**: automatic differentiation, just-in-time compilation and vectorized batches come from the ML backend.
- **Tensor-network contraction**, which can handle some shallow or weakly entangled circuits too large for a full statevector.
- **Many simulator types** behind similar interfaces: noisy (`DMCircuit`), Clifford (`StabilizerCircuit`), approximate (`MPSCircuit`), analog (`AnalogCircuit`), qudit and fermionic.

## The Pipeline

| Step | Tool |
|---|---|
| **Select** an ML backend | `tc.set_backend` |
| **Build** a circuit | `tc.Circuit`, or a noisy, Clifford or MPS variant |
| **Compute** expectation values | `expectation_ps` |
| **Differentiate and compile** | `tc.backend.value_and_grad` and `tc.backend.jit` |
| **Optimize** | An optimizer from the ML library |

## Example: Compiled Gradient

```python
import tensorcircuit as tc

tc.set_backend("jax")

def energy(theta):
    c = tc.Circuit(2)
    c.h(0)
    c.cnot(0, 1)
    c.rx(1, theta=theta)
    return tc.backend.real(c.expectation_ps(z=[0, 1]))

value_and_grad = tc.backend.jit(tc.backend.value_and_grad(energy))
print(value_and_grad(tc.array_to_tensor(0.3, dtype="float32")))
```

Output (run with 1.11.0): `0.9553` and `-0.2955`, which are cos(0.3) and -sin(0.3).

> [!note] Install a backend separately
> [JAX](https://docs.jax.dev/) is not installed automatically. Use `pip install tensorcircuit-ng jax`. The import name is still `tensorcircuit`.

## When to Choose It

- **Choose it** for variational algorithms and QML where gradient speed matters.
- **Compare with** [PennyLane](/SDKs/PennyLane), which has a larger community and more hardware plugins.

## Sources

- [TensorCircuit-NG on GitHub](https://github.com/tensorcircuit/tensorcircuit-ng)
- [Relation to the original TensorCircuit](https://tensorcircuit-ng.readthedocs.io/en/latest/faq.html#what-is-the-relation-between-tensorcircuit-and-tensorcircuit-ng)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


