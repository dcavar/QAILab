---
title: "Legacy and Dormant Quantum SDKs"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, legacy, dormant, overview]
excerpt: "A guide to quantum SDKs that still turn up in papers, courses, and tutorials but show little or no recent release activity, with suggestions for what to use instead."
---

# Legacy and Dormant Quantum SDKs

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [ProjectQ](#projectq)
- [Paddle Quantum](#paddle-quantum)
- [Qadence](#qadence)
- [XACC](#xacc)
- [Qristal](#qristal)
- [Sources](#sources)

These SDKs still turn up in papers, courses and older tutorials, but show little or no recent release activity. They are worth recognizing; most are poor choices for a new project. Dates were checked on 22 December 2026.

| SDK | Origin | Last release found | Evidence | Consider instead |
|---|---|---|---|---|
| **ProjectQ** | [ETH Zürich](https://ethz.ch/en.html) | 0.8.0, October 2022 | No PyPI release in four years, though the repository still gets commits | [Qiskit](/SDKs/Qiskit), [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) |
| **Paddle Quantum** | Baidu | 2.4.0, April 2023 | Last commit the same day as the release | [PennyLane](/SDKs/PennyLane), [TensorCircuit-NG](/SDKs/TensorCircuit-NG) |
| **Qadence** | [Pasqal](https://www.pasqal.com/) | 1.11.5, June 2025 | README: "currently not actively maintained" | [Pasqal Pulser](/SDKs/Pasqal%20Pulser) |
| **XACC** | [Oak Ridge National Laboratory](https://www.ornl.gov/), Eclipse | Not checked | Last commit August 2024 | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) |
| **Qristal** | Quantum Brilliance | 1.8.1 (tag) | Last commit October 2025 | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) |
| **TensorCircuit** (original) | Tencent Quantum Lab | 0.12.0, March 2024 | Succeeded by the NG version | [TensorCircuit-NG](/SDKs/TensorCircuit-NG) |
| **Mr Mustard** | [Xanadu](https://www.xanadu.ai/) | 0.7.3, March 2024 | Repository archived | [Piquasso](/SDKs/Piquasso) |

[Intel Quantum SDK](/SDKs/Intel%20Quantum%20SDK) also appears dormant and has its own note. [Xanadu Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields) is already covered in this vault.

## ProjectQ

An early Python framework with a syntax close to physics notation: `H | qubit` applies a Hadamard gate. It includes a compiler, simulator, emulator for high-level operations, and a resource counter.

```python
from projectq import MainEngine
from projectq.ops import H, Measure

eng = MainEngine()
qubit = eng.allocate_qubit()
H | qubit
Measure | qubit
eng.flush()
print(int(qubit))
```

*From the project README; not run for this note.*

[Repository](https://github.com/ProjectQ-Framework/ProjectQ) · [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## Paddle Quantum

Baidu's quantum machine learning toolkit, built on the PaddlePaddle deep-learning framework, with tutorials on quantum neural networks and chemistry. It is tied to PaddlePaddle 2.2 to 2.3, which makes installation alongside current software difficult.

[Repository](https://github.com/PaddlePaddle/Quantum) · [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## Qadence

[Pasqal](https://www.pasqal.com/)'s library for **digital-analog** programs on neutral atoms: gates are combined with the natural evolution of interacting atoms, and programs are differentiable through [PyTorch](https://pytorch.org/). Its block system was inspired by [Yao.jl](/SDKs/Yao.jl.html).

[Repository](https://github.com/pasqal-io/qadence) · [Pasqal](https://www.pasqal.com/)'s own open-source license, so read the terms before reuse

## XACC

A C++ framework that compiles several quantum languages through a common intermediate representation to [IBM](https://www.ibm.com/quantum), [Rigetti](https://www.rigetti.com/) and [D-Wave](https://www.dwavequantum.com/) hardware and to simulators. It treats the quantum processor as an accelerator alongside the CPU, as [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) does.

[Repository](https://github.com/eclipse-xacc/xacc) · BSD 3-Clause

## Qristal

Quantum Brilliance's C++ and Python SDK for integrating its diamond-based quantum accelerators with classical HPC. It is distributed as source and as a Docker image.

[Repository](https://github.com/qbrilliance/qristal) · [Documentation](https://qristal.readthedocs.io/en/latest/)

## Sources

- [ProjectQ on GitHub](https://github.com/ProjectQ-Framework/ProjectQ)
- [Paddle Quantum on GitHub](https://github.com/PaddlePaddle/Quantum)
- [Qadence on GitHub](https://github.com/pasqal-io/qadence)
- [XACC on GitHub](https://github.com/eclipse-xacc/xacc)
- [Qristal on GitHub](https://github.com/qbrilliance/qristal)
- [Qristal documentation](https://qristal.readthedocs.io/en/latest/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


