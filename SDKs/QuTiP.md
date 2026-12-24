---
title: "QuTiP"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qutip, open_quantum_systems, quantum_simulation, quantum_dynamics, python, open_source]
excerpt: "QuTiP, the Quantum Toolbox in Python, is the standard open-source library for simulating the dynamics of open quantum systems."
---

# QuTiP


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Rabi Oscillation with Decay](#example-rabi-oscillation-with-decay)
- [Alternative: Dynamiqs](#alternative-dynamiqs)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[**QuTiP**](https://qutip.org) (`pip install qutip`), the Quantum Toolbox in Python, is the standard open-source Python library for simulating the dynamics of open quantum systems. It works with Hamiltonians, states and dissipation, one level below circuits and gates.

| | |
|---|---|
| **Developer** | QuTiP open-source community |
| **Version checked** | 5.4.0 (14 December 2026) |
| **Languages** | Python 3.12 or later |
| **License** | BSD 3-Clause |
| **Status** | Active |
| **Hardware** | None; simulation only |

## What It Is For

- **Time evolution**: Schrödinger equation (`sesolve`), Lindblad master equation (`mesolve`) and Monte Carlo trajectories (`mcsolve`).
- **Quantum objects**: the `Qobj` class handles states, operators and superoperators, with tensor products and partial traces.
- **Hardware physics**: qubit decay, cavity-qubit coupling, driven systems and noise.

QuTiP is a common simulation layer under other tools. In this vault, [Pasqal Pulser](/SDKs/Pasqal%20Pulser) uses it to simulate pulse sequences.

## The Pipeline

| Step | Tool |
|---|---|
| **Define** the system | `Qobj` operators such as `sigmax()` |
| **Set** the starting state | `basis` |
| **Add** dissipation | Collapse operators |
| **Solve** over time | `sesolve`, `mesolve` or `mcsolve` |
| **Read** the outcome | `result.expect` and `result.states` |

## Example: Rabi Oscillation with Decay

```python
import numpy as np
import qutip as qt

H = 2 * np.pi * 0.1 * qt.sigmax()
psi0 = qt.basis(2, 0)
times = np.linspace(0, 10, 50)
c_ops = [np.sqrt(0.05) * qt.sigmam()]   # energy relaxation

result = qt.mesolve(H, psi0, times, c_ops, e_ops=[qt.sigmaz()])
print(result.expect[0][:5])
```

Output (run with 5.4.0): `[1.  0.947  0.834  0.668  0.461]`, rounded.

## Alternative: Dynamiqs

[**Dynamiqs**](https://www.dynamiqs.org/) (`pip install dynamiqs`, 0.3.7, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)) solves the same kinds of equations on **[JAX](https://docs.jax.dev/)**. It adds GPU acceleration and gradients through the solver, which suits pulse optimization and parameter fitting.

| | QuTiP | Dynamiqs |
|---|---|---|
| **Foundation** | [NumPy](https://numpy.org/) / [SciPy](https://scipy.org/) | [JAX](https://docs.jax.dev/) |
| **GPU and gradients** | Not the core focus | Built in |
| **Maturity** | Long established | Newer, pre-1.0 |

## When to Choose It

- **Choose it** to model physical devices, decoherence or continuous-time control.
- **Look elsewhere** for gate-model circuits ([Qiskit](/SDKs/Qiskit), [Qulacs](/SDKs/Qulacs)).

## Sources

- [QuTiP documentation](https://qutip.readthedocs.io/en/stable/)
- [QuTiP on GitHub](https://github.com/qutip/qutip)
- [Dynamiqs on GitHub](https://github.com/dynamiqs/dynamiqs)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


