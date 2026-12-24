---
title: "China Telecom Cqlib"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, china_telecom, cloud_computing, rust, python, open_source]
excerpt: "Cqlib is a quantum SDK with a Rust core and Python and C bindings, associated with China Telecom's quantum cloud."
---

# China Telecom Cqlib

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Parameterized Circuit](#example-parameterized-circuit)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Cqlib](https://qc.zdxlz.com/) (`pip install cqlib`) is a quantum SDK with a [Rust](https://rust-lang.org/) core and bindings for Python and C, associated with [China Telecom](https://www.chinatelecom-h.com/en/)'s quantum cloud. Version 2 is recent, and its API differs from 1.x.

| | |
|---|---|
| **Developer** | Cqlib development team, [China Telecom](https://www.chinatelecom-h.com/en/) |
| **Version checked** | 2.0.0 (3 December 2026) |
| **Languages** | Python 3.11 or later, [Rust](https://rust-lang.org/) and C |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active; new major version |
| **Hardware** | [China Telecom](https://www.chinatelecom-h.com/en/)'s quantum cloud |

## What It Is For

- **Circuits** with symbolic parameters.
- **Compilation**: gate decomposition, layout, routing and scheduling over a multi-level intermediate representation.
- **Device models** with calibration data, noise and connectivity.
- **Error mitigation**: zero-noise extrapolation and virtual distillation are built in.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | `Circuit`, with `Parameter` for symbols |
| **Bind** values | `assign_parameters` |
| **Compile** for a device | Decomposition, layout, routing and scheduling passes |
| **Simulate** with noise | Device models |
| **Mitigate** errors | Zero-noise extrapolation or virtual distillation |

## Example: Parameterized Circuit

```python
from cqlib import Circuit, Parameter

theta = Parameter("theta")
qc = Circuit(2)
qc.h(0)
qc.cx(0, 1)
qc.rx(1, theta)

bound = qc.assign_parameters({"theta": 0.5})
print(bound.to_matrix().round(3))
```

Run with 2.0.0, this prints the circuit's 4×4 unitary matrix.

## When to Choose It

- **Choose it** if you use the associated cloud platform, or want one SDK callable from [Rust](https://rust-lang.org/), Python and C.
- **Watch for**: 2.0.0 was released this month, so expect few third-party tutorials. Code for 1.x needs migration.
- **Related**: [Origin Quantum QPanda3](/SDKs/Origin%20Quantum%20QPanda3).

## Sources

- [Cqlib on GitHub](https://github.com/cq-lib/cqlib)
- [Cqlib whitepaper](https://arxiv.org/abs/2611.29983)
- [cqlib on PyPI](https://pypi.org/project/cqlib/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


