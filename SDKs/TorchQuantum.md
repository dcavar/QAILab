---
title: "TorchQuantum"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, pytorch, quantum_machine_learning, quantum_simulation, gpu_acceleration, python, open_source]
excerpt: "TorchQuantum is an open-source PyTorch library from the MIT HAN Lab for simulating and training quantum circuits with batching, GPU execution, and automatic gradients."
---

# TorchQuantum


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Batched, Differentiable Circuit](#example-batched-differentiable-circuit)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[TorchQuantum](https://torchquantum.org) is an open-source [PyTorch](https://pytorch.org/) library for simulating and training quantum circuits, from the [MIT HAN Lab](https://hanlab.mit.edu/). Circuits behave like [PyTorch](https://pytorch.org/) modules, with batching, GPU execution and gradients through autograd.

| | |
|---|---|
| **Developer** | [MIT HAN Lab](https://hanlab.mit.edu/) |
| **Version checked** | 0.1.8 on PyPI (21 February 2024) |
| **Languages** | Python |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | No PyPI release since February 2024; repository last updated July 2026. GitHub has a v0.2.0 (June 2025) that is not on PyPI |
| **Hardware** | [IBM](https://www.ibm.com/quantum) devices through [Qiskit](/SDKs/Qiskit), according to the README |

> [!warning] Current installs are broken
> On 22 December 2026, `pip install torchquantum` with Python 3.12 on Windows installed, but `import torchquantum` failed. Version 0.1.8 relies on undeclared and since-removed parts of older [Qiskit](/SDKs/Qiskit) releases. Adding `qiskit-ibm-runtime` 0.20 and an older `setuptools` was not enough, because it then failed on `qiskit.providers.aer`. Expect to pin a 2024-era environment, or try the source install that the README recommends (not tested here).

## What It Is For

- **Quantum neural networks** mixed freely with classical [PyTorch](https://pytorch.org/) layers.
- **Batched simulation**: many input states are processed at once.
- **Dynamic graphs**, so circuits can be debugged like normal [PyTorch](https://pytorch.org/) code.
- **Export** to OpenQASM and deployment to [IBM](https://www.ibm.com/quantum) devices through [Qiskit](/SDKs/Qiskit).

## The Pipeline

| Step | Tool |
|---|---|
| **Allocate** a batch of states | `tq.QuantumDevice` |
| **Apply** gates | Methods such as `qdev.h`, or modules such as `tq.RX` |
| **Measure** | `expval_joint_analytical`, or sampling |
| **Backpropagate** | [PyTorch](https://pytorch.org/) autograd |
| **Export** | OpenQASM |

## Example: Batched, Differentiable Circuit

```python
import torchquantum as tq
from torchquantum.measurement import expval_joint_analytical

qdev = tq.QuantumDevice(n_wires=2, bsz=4, device="cpu")
qdev.h(wires=0)
qdev.cnot(wires=[0, 1])
tq.RX(has_params=True, trainable=True, init_params=0.5)(qdev, wires=0)

expval = expval_joint_analytical(qdev, "ZZ")
expval.sum().backward()
print(expval)
```

*Based on the project README. It did **not** run in my test; see below.*

## When to Choose It

- **Choose it** to reproduce published TorchQuantum research, or for small [PyTorch](https://pytorch.org/)-native experiments.
- **Look elsewhere** for long-lived projects: [PennyLane](/SDKs/PennyLane) has a [PyTorch](https://pytorch.org/) interface and [TensorCircuit-NG](/SDKs/TensorCircuit-NG) has a [PyTorch](https://pytorch.org/) backend, and both are released regularly.

## Sources

- [TorchQuantum on GitHub](https://github.com/mit-han-lab/torchquantum)
- [torchquantum on PyPI](https://pypi.org/project/torchquantum/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


