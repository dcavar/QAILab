---
title: "Google OpenFermion"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, google, openfermion, quantum_chemistry, python, open_source]
excerpt: "OpenFermion is an open-source Python package that turns problems about fermions, especially in quantum chemistry, into qubit operators."
---

# Google OpenFermion

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Mapping Fermions to Qubits](#example-mapping-fermions-to-qubits)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[OpenFermion](https://quantumai.google/openfermion) (`pip install openfermion`) is an open-source Python package for turning problems about fermions, especially quantum chemistry, into qubit operators. It is part of [Google](https://quantumai.google/)'s `quantumlib` family, alongside [Google Cirq](/SDKs/Google%20Cirq), [Google Stim](/SDKs/Google%20Stim) and [Google Qualtran](/SDKs/Google%20Qualtran).

| | |
|---|---|
| **Developer** | [Google Quantum AI](https://quantumai.google/) and contributors (`quantumlib`) |
| **Version checked** | 1.8.1 (17 July 2026) |
| **Languages** | Python 3.10 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | None; prepares operators for other SDKs |

## What It Is For

Electrons are fermions, and qubits are not. OpenFermion provides the translation:

- **Operators**: build Hamiltonians from creation and annihilation operators.
- **Fermion-to-qubit mappings**: Jordan-Wigner, Bravyi-Kitaev and others.
- **Model systems** such as the Fermi-Hubbard model.
- **Chemistry plugins**: [PySCF](https://github.com/quantumlib/OpenFermion-PySCF) and [Psi4](https://github.com/quantumlib/OpenFermion-Psi4) compute the molecular integrals.

## The Pipeline

| Step | Tool |
|---|---|
| **Define** the molecule or model | `fermi_hubbard`, or a chemistry plugin |
| **Compute** integrals | PySCF or Psi4, through plugins |
| **Express** it with fermions | `FermionOperator` |
| **Map** to qubits | `jordan_wigner` or `bravyi_kitaev` |
| **Solve or simulate** | Sparse solvers for small cases, or a circuit SDK such as [Cirq](/SDKs/Google%20Cirq) |

## Example: Mapping Fermions to Qubits

```python
import openfermion as of

# Hopping term between two fermionic modes, plus its conjugate
hop = of.FermionOperator("0^ 1", 0.5)
hop += of.hermitian_conjugated(hop)

print(of.jordan_wigner(hop))
print(of.bravyi_kitaev(hop))

# 2-site Fermi-Hubbard model, exact ground-state energy
hubbard = of.fermi_hubbard(2, 1, tunneling=1.0, coulomb=4.0)
energy, state = of.get_ground_state(of.get_sparse_operator(hubbard))
print(energy)
```

Output (run with 1.8.1):

- **Jordan-Wigner**: `0.25 [X0 X1] + 0.25 [Y0 Y1]`
- **Bravyi-Kitaev**: `0.25 [X0] - 0.25 [X0 Z1]`
- **Energy**: `-1.0`, the minimum over all particle numbers

> [!note] Windows
> The package itself runs on Windows, but the project says its electronic-structure plugins support only macOS and Linux. It provides a Docker image as a workaround.

## When to Choose It

- **Choose it** as the front end for chemistry and materials simulation.
- **Related**: [Tequila](/SDKs/Tequila) and [QunaSys QURI SDK](/SDKs/QunaSys%20QURI%20SDK) build chemistry workflows at a higher level. Converting sigma model Hamiltonian into a circuit covers the step that follows the mapping.

## Sources

- [OpenFermion on GitHub](https://github.com/quantumlib/OpenFermion)
- [Release paper](https://doi.org/10.1088/2058-9565/ab8ebc)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


