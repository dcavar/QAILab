---
title: "Tequila"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, variational_algorithms, quantum_chemistry, differentiable_programming, python, open_source]
excerpt: "Tequila is an open-source Python framework for variational quantum algorithms in which expectation values can be added, multiplied, differentiated, and minimized like ordinary functions."
---

# Tequila


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Minimize an Expectation Value](#example-minimize-an-expectation-value)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Tequila](https://github.com/tequilahub/tequila) is an open-source Python framework for variational quantum algorithms in which expectation values behave like ordinary mathematical functions. You can add, multiply, differentiate, and minimize them, and Tequila hands the circuits to a simulator or device.

| | |
|---|---|
| **Developer** | tequilahub open-source project |
| **Version checked** | 1.9.12 (6 October 2026) |
| **Languages** | Python 3.11 recommended |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | Through installed backends |

> [!warning] Package name
> Install it with `pip install tequila-basic`. The PyPI package called `tequila` is something else.

## What It Is For

- **Abstract objectives**: combine several expectation values and classical functions in one expression.
- **Automatic differentiation** of those objectives.
- **Interchangeable backends**: install a fast simulator such as [Qulacs](/SDKs/Qulacs) and Tequila will use it.
- **Quantum chemistry**, though some of the optional chemistry dependencies are not supported on Windows.

## The Pipeline

| Step | Tool |
|---|---|
| **Define** variables | `tq.Variable` |
| **Build** the circuit and Hamiltonian | `tq.gates` and `tq.paulis` |
| **Form** an objective | `tq.ExpectationValue`, combined with ordinary arithmetic |
| **Minimize** | `tq.minimize` |
| **Inspect** the result | `result.energy` and `result.angles` |

## Example: Minimize an Expectation Value

```python
import tequila as tq
from numpy import pi

a = tq.Variable("a")
U = tq.gates.Ry(angle=a * pi, target=0)
H = tq.paulis.X(0)
E = tq.ExpectationValue(H=H, U=U)

result = tq.minimize(objective=E, method="bfgs", initial_values={"a": 0.1}, silent=True)
print(result.energy, result.angles)
```

Output (run with 1.9.12 and [Qulacs](/SDKs/Qulacs)): energy `-1.0` at `a = -0.5`, the exact minimum.

## When to Choose It

- **Choose it** for prototyping variational algorithms such as VQE in notation close to the mathematics. See Variational quantum circuits - VQCs.
- **Compare with** [PennyLane](/SDKs/PennyLane), which integrates more deeply with machine-learning libraries.

## Sources

- [Tutorials](https://tequilahub.github.io/tequila-tutorials/)
- [Overview article, arXiv:2011.03057](https://arxiv.org/abs/2011.03057)
- [tequila-basic on PyPI](https://pypi.org/project/tequila-basic/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


