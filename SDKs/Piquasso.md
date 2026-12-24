---
title: "Piquasso"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, photonic_quantum_computing, quantum_simulation, python, open_source]
excerpt: "Piquasso is an open-source Python and C++ library for simulating photonic quantum computers, developed by the Budapest Quantum Computing Group."
---

# Piquasso

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Sampling a Squeezed State](#example-sampling-a-squeezed-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Piquasso](https://piquasso.com) (`pip install piquasso`) is an open-source Python and C++ library for simulating photonic quantum computers, developed by the [Budapest Quantum Computing Group](https://github.com/Budapest-Quantum-Computing-Group). It is an actively maintained option for the kind of work once done in [Xanadu Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields).

| | |
|---|---|
| **Developer** | [Budapest Quantum Computing Group](https://github.com/Budapest-Quantum-Computing-Group) |
| **Version checked** | 8.1.0 (23 November 2026) |
| **Languages** | Python 3.10 to 3.14 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active; the README calls it a research project where bugs can be expected |
| **Hardware** | None; simulation only |

## What It Is For

- **Continuous-variable optics**: squeezing, displacement, beam splitters and photon-number measurement on Gaussian states.
- **Familiar syntax**: programs use a `with pq.Program()` block and the `pq.Q(modes) | gate` pattern, close to [Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields).
- **Separate program and simulator**: the program is defined once and handed to a simulator, such as `GaussianSimulator`.

## The Pipeline

| Step | Tool |
|---|---|
| **Define** a program | `with pq.Program()` |
| **Apply** optical gates | `pq.Q(modes)` with gates such as `Squeezing` |
| **Add** a measurement | `ParticleNumberMeasurement` |
| **Choose** a simulator | For example, `GaussianSimulator` |
| **Execute** and read samples | `simulator.execute` and `result.samples` |

## Example: Sampling a Squeezed State

```python
import numpy as np
import piquasso as pq

with pq.Program() as program:
    pq.Q(0) | pq.Squeezing(r=1.0)
    pq.Q(0, 1) | pq.Beamsplitter(theta=np.pi / 4, phi=0)
    pq.Q(0, 1) | pq.ParticleNumberMeasurement()

simulator = pq.GaussianSimulator(d=2, config=pq.Config(hbar=2, seed_sequence=42))
result = simulator.execute(program, shots=10)
print(result.samples)
```

Run with 8.1.0, this returns ten photon-count pairs, mostly `(0, 0)` with some `(1, 1)`. The total is always even, because squeezing creates photons in pairs.

## When to Choose It

- **Choose it** for simulating Gaussian and photon-number experiments, or for moving off [Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields).
- **Look elsewhere** if you need photonic hardware access ([Quandela Perceval](/SDKs/Quandela%20Perceval)).

## Sources

- [Piquasso on GitHub](https://github.com/Budapest-Quantum-Computing-Group/piquasso)
- [Documentation](https://piquasso.readthedocs.io/)
- [piquasso on PyPI](https://pypi.org/project/piquasso/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


