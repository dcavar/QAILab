---
title: "Quandela Perceval"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quandela, photonic_quantum_computing, linear_optics, python, open_source]
excerpt: "Perceval is Quandela's open-source Python framework for building linear-optical circuits, simulating them, and running them on photonic QPUs."
---
# Quandela Perceval

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Hong-Ou-Mandel Interference](#example-hong-ou-mandel-interference)
- [Related Packages](#related-packages)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Perceval](https://perceval.quandela.net) (`pip install perceval-quandela`) is [Quandela](https://www.quandela.com/)'s open-source Python framework for discrete-variable photonic quantum computing: you build linear-optical circuits, feed them single photons, simulate them, and run them on [Quandela](https://www.quandela.com/)'s photonic QPUs through its cloud.

| | |
|---|---|
| **Developer** | [Quandela](https://www.quandela.com/) |
| **Version checked** | 1.3.2 (2 December 2026) |
| **Languages** | Python 3.10 to 3.14 |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | [Quandela](https://www.quandela.com/) photonic QPUs via [Quandela Cloud](https://cloud.quandela.com/webide/) |


## What It Is For

Perceval describes computation in terms of **photons in optical modes**, not qubits and gates. That makes it the discrete-variable counterpart to [Xanadu Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields), which works with continuous-variable (squeezed-light) optics.

- **Circuit designer**: predefined components such as beam splitters and phase shifters, with numerical or symbolic parameters.
- **Source and noise modelling**: imperfect single-photon sources can be modelled as well as ideal ones.
- **Several simulation backends**, optimized in C, behind one interface.
- **Same interface for simulation and QPU**: a `Processor` is local; remote processors target the cloud.


## The Pipeline

| Step | Tool |
|---|---|
| **Design** the optical circuit | `pcvl.Circuit` and components such as `BS` |
| **Choose** a processor | Local `Processor`, or a remote one |
| **Set** the input photons | `with_input` |
| **Run** | `Sampler` |
| **Analyze** the output | Probabilities or samples of photon counts |


## Example: Hong-Ou-Mandel Interference

Two identical photons entering a 50:50 beam splitter always leave together.

```python
import perceval as pcvl

circuit = pcvl.Circuit(2) // pcvl.BS()

p = pcvl.Processor("SLOS", circuit)
p.min_detected_photons_filter(2)
p.with_input(pcvl.BasicState([1, 1]))

sampler = pcvl.algorithm.Sampler(p)
print(sampler.probs()["results"])
```

Output (run with 1.3.2): `|2,0>: 0.5` and `|0,2>: 0.5`. The `|1,1>` outcome is absent.


## Related Packages

- **[perceval-interop](https://perceval.quandela.net/interopdocs/)**: bridges to [Qiskit](/SDKs/Qiskit), [QuTiP](/SDKs/QuTiP), cQASM and myQLM. These used to be part of Perceval itself.
- **[MerLin](https://merlinquantum.ai)** (`merlinquantum`, 0.4.2): quantum neural network models built on photonic circuits. Labelled a preview by its authors.


## When to Choose It

- **Choose it** for boson sampling, linear-optical gates, photonic QML, or access to [Quandela](https://www.quandela.com/) hardware.
- **Look elsewhere** for Gaussian or squeezed-light optics ([Piquasso](/SDKs/Piquasso)) or ordinary gate-model circuits ([Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq)).


## Sources

- [Perceval on GitHub](https://github.com/Quandela/Perceval)
- [perceval-quandela on PyPI](https://pypi.org/project/perceval-quandela/)
- [MerLin on GitHub](https://github.com/merlinquantum/merlin)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


