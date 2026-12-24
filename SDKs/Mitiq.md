---
title: "Mitiq"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, error_mitigation, nisq, python, open_source]
excerpt: "Mitiq is the Unitary Foundation's open-source Python toolkit for quantum error mitigation, designed to wrap around the SDK you already use."
---

# Mitiq

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Main Techniques](#main-techniques)
- [The Pipeline](#the-pipeline)
- [Example: Zero-Noise Extrapolation](#example-zero-noise-extrapolation)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Mitiq](https://mitiq.readthedocs.io) (`pip install mitiq`) is an open-source Python toolkit for quantum error mitigation, from the [Unitary Foundation](https://unitary.foundation/). It wraps around the SDK you already use: you supply a function that runs a circuit, and Mitiq returns an improved estimate of the expectation value.

| | |
|---|---|
| **Developer** | [Unitary Foundation](https://unitary.foundation/) |
| **Version checked** | 1.2.0 (21 December 2026) |
| **Languages** | Python 3.11 and 3.12 |
| **License** | GPL 3.0 |
| **Status** | Active |
| **Hardware** | Any, through the SDK you run circuits with |

> [!note] Mitigation is not correction
> Error **mitigation** reduces bias in results by running extra circuits and post-processing. Error **correction** protects logical qubits during the computation. For the latter see [Google Stim](/SDKs/Google%20Stim) and Fault-tolerant Quantum Computing.

## Main Techniques

| Technique | Module | Idea |
|---|---|---|
| **Zero-noise extrapolation** | `mitiq.zne` | Run at amplified noise levels, extrapolate back to zero |
| **Probabilistic error cancellation** | `mitiq.pec` | Sample circuits that cancel a known noise model on average |
| **Clifford data regression** | `mitiq.cdr` | Learn a correction from circuits that are easy to simulate |
| **Dynamical decoupling** | `mitiq.ddd` | Insert pulses during idle time |
| **Readout-error mitigation** | `mitiq.rem` | Correct measurement errors |
| **Quantum subspace expansion** | `mitiq.qse` | Project results back towards a valid subspace |

`mitiq.qem_methods()` lists what your installed version provides, and the calibration module helps choose among methods.

## The Pipeline

| Step | Tool |
|---|---|
| **Define** how circuits are run | Your own `execute` function |
| **Choose** a technique | The calibration module, or experience |
| **Generate** modified circuits | For example, noise-scaled circuits in `mitiq.zne` |
| **Run** them | Your existing backend |
| **Combine** the results | For example, extrapolation to zero noise |

## Example: Zero-Noise Extrapolation

```python
import cirq
from mitiq import zne, benchmarks

def execute(circuit, noise_level=0.005):
    """Ground-state probability under depolarizing noise."""
    noisy = circuit.with_noise(cirq.depolarize(p=noise_level))
    rho = cirq.DensityMatrixSimulator().simulate(noisy).final_density_matrix
    return rho[0, 0].real

circuit = benchmarks.generate_rb_circuits(n_qubits=1, num_cliffords=50)[0]

ideal = execute(circuit, noise_level=0.0)
noisy = execute(circuit)
mitigated = zne.execute_with_zne(circuit, execute)
print(f"error without ZNE: {abs(ideal - noisy):.3f}")
print(f"error with ZNE:    {abs(ideal - mitigated):.3f}")
```

Output (run with 1.2.0): error falls from `0.264` to `0.073`.

## When to Choose It

- **Choose it** for vendor-neutral mitigation you can inspect and tune.
- **Watch for**: mitigation multiplies the number of circuit runs, and the GPL license matters if you distribute software that includes it.
- **Commercial alternative**: [Q-CTRL Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal).

## Sources

- [Mitiq on GitHub](https://github.com/unitaryfoundation/mitiq)
- [Mitiq guide](https://mitiq.readthedocs.io/en/stable/guide/guide.html)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


