---
title: "Origin Quantum QPanda3"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, origin_quantum, qpanda, superconducting_qubits, cpp, python]
excerpt: "QPanda3 is Origin Quantum's programming framework, with a C++ core and Python bindings, and the route to its superconducting processors, including Origin Wukong."
---

# Origin Quantum QPanda3

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Bell State](#example-bell-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[QPanda3](https://qcloud.originqc.com.cn/document/qpanda-3/index.html) (`pip install pyqpanda3`) is [Origin Quantum](https://originqc.com.cn/en/)'s quantum programming framework, with a C++ core and Python bindings. [Origin Quantum](https://originqc.com.cn/en/) is a Chinese full-stack company, and the framework is the route to its superconducting processors, including Origin Wukong.

| | |
|---|---|
| **Developer** | [Origin Quantum](https://originqc.com.cn/en/) (本源量子) |
| **Version checked** | 0.5.1 (26 October 2026) |
| **Languages** | Python, with a C++ core |
| **License** | Apache (as listed on PyPI) |
| **Status** | Active |
| **Hardware** | Origin's quantum cloud, including Origin Wukong |

> [!note] QPanda 2 or QPanda 3
> The older `pyqpanda` package (QPanda 2) last released in May 2025. Use `pyqpanda3` for new work. Many tutorials still use the older API.

## What It Is For

- **Simulators**: statevector, density matrix, matrix product state and single- or partial-amplitude, with noise models. GPU use needs a [CUDA](https://developer.nvidia.com/cuda-zone) build.
- **Transpilation**: layout, routing, basis conversion and optimization.
- **Intermediate formats**: import and export of OriginIR and OpenQASM.
- **Variational circuits and Hamiltonian tools**.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a program | `QProg` and gates |
| **Import** existing code | OriginIR or OpenQASM |
| **Transpile** | `pyqpanda3.transpilation` |
| **Simulate** | `CPUQVM`, or `GPUQVM` in [CUDA](https://developer.nvidia.com/cuda-zone) builds |
| **Run** on hardware | `pyqpanda3.qcloud` |

## Example: Bell State

```python
from pyqpanda3.core import CNOT, CPUQVM, H, QProg, measure

prog = QProg()
prog << H(0) << CNOT(0, 1) << measure(0, 0) << measure(1, 1)

qvm = CPUQVM()
qvm.run(prog, 1000)
print(qvm.result().get_counts())
```

One run with 0.5.1 gave `{'00': 524, '11': 476}`.

## When to Choose It

- **Choose it** to use [Origin Quantum](https://originqc.com.cn/en/) hardware, or to follow work from the Chinese quantum ecosystem.
- **Watch for**: some documentation is only in Chinese. The developers [report faster compilation than Qiskit](https://arxiv.org/html/2504.02455v2); that is their own benchmark.
- **Related**: [China Telecom Cqlib](/SDKs/China%20Telecom%20Cqlib).

## Sources

- [pyqpanda3 on PyPI](https://pypi.org/project/pyqpanda3/)
- [pyqpanda3 documentation](https://qcloud.originqc.com.cn/document/pyqpanda3-docs/zh/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


