---
title: "Pulse-Level Control SDKs - QUA, LabOne Q and Qblox"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, pulse_control, control_electronics, quantum_hardware, qua, labone_q, qblox]
excerpt: "An overview of QUA, LabOne Q, and the Qblox tools: SDKs from the makers of the control electronics that generate the pulses driving qubits in quantum labs."
---

# Pulse-Level Control SDKs - QUA, LabOne Q and Qblox

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [The Pipeline](#the-pipeline)
- [QUA (Quantum Machines)](#qua-quantum-machines)
- [LabOne Q (Zurich Instruments)](#labone-q-zurich-instruments)
- [Qblox and Quantify](#qblox-and-quantify)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

These SDKs come from the makers of control electronics: the instruments that generate the microwave and flux pulses driving the qubits. You need them if you run a quantum lab, not if you submit circuits to a cloud QPU. [Qibo](/SDKs/Qibo) and [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) can also work with some of this hardware.

| | |
|---|---|
| **Developer** | [Quantum Machines](https://www.quantum-machines.co/), [Zurich Instruments](https://www.zhinst.com/), Qblox and the Quantify project |
| **Version checked** | Listed for each SDK in the table below |
| **Languages** | Python |
| **License** | Mostly open source; see the table below |
| **Status** | Active |
| **Hardware** | Each vendor's own control electronics |

| SDK | Vendor and hardware | Version checked | Python | License |
|---|---|---|---|---|
| **QUA** (`qm-qua`) | [Quantum Machines](https://www.quantum-machines.co/), OPX controllers | 1.6.0 (27 November 2026) | 3.10 to 3.14 | BSD 3-Clause |
| **LabOne Q** (`laboneq`) | [Zurich Instruments](https://www.zhinst.com/) | 26.10.1 (6 November 2026) | 3.10 or later | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) plus proprietary parts |
| **qblox-scheduler** | Qblox | 1.1.1 (9 December 2026) | 3.10 or later | BSD 3-Clause |
| **quantify-scheduler** | Quantify project | 0.28.1 (19 June 2026) | 3.9 or later | BSD 3-Clause |

## The Pipeline

| Step | Tool |
|---|---|
| **Describe** the setup | Configuration of instruments, qubits and resonators |
| **Define** pulses and gates | Calibrated waveforms |
| **Write** the experiment | A QUA `program()`, a LabOne Q experiment, or a Qblox or Quantify schedule |
| **Compile and run** | The vendor's compiler and controller |
| **Analyze and recalibrate** | Fit the data, then update the configuration |

## QUA (Quantum Machines)

QUA is a **pulse-level language embedded in Python**. Loops, variables and conditions inside a `program()` block run on the controller itself, which allows feedback while the qubits are still coherent.

```python
from qm.qua import (align, declare, declare_stream, demod, fixed, for_, measure,
                    play, program, save, stream_processing, wait)

with program() as rabi:
    n = declare(int)
    a = declare(fixed)
    I = declare(fixed)
    I_st = declare_stream()

    with for_(n, 0, n < 1000, n + 1):              # averaging
        with for_(a, 0.0, a < 1.0, a + 0.05):      # pulse amplitude
            play("pi", "qubit", amplitude_scale=a)
            align("qubit", "resonator")
            measure("readout", "resonator", demod.full("cos", I))
            save(I, I_st)
            wait(25_000, "resonator")              # let the qubit relax

    with stream_processing():
        I_st.buffer(20).average().save("I")
```

This Rabi experiment builds correctly with 1.6.0. Running it needs an OPX and a configuration that defines `qubit`, `resonator` and their pulses.

> [!note] Deprecation
> 1.6.0 warns that `declare_stream()` will be removed in 2.0.0 in favor of `declare_output_stream()`.

## LabOne Q (Zurich Instruments)

LabOne Q describes experiments as sections of pulses on named signals, then compiles them for the connected instruments. Stable versions come out quarterly. The separate [applications library](https://github.com/zhinst/laboneq-applications) provides ready-made experiments and analysis.

## Qblox and Quantify

`qblox-scheduler` and `quantify-scheduler` share a **hybrid gate-pulse model**: one schedule can mix gates such as `X90` with explicit pulses and exact timing. Their package descriptions are nearly identical. For Qblox hardware, start with the vendor's own package, which is the newer and more recently updated of the two.

## When to Choose It

- **Your hardware decides.** Each vendor's SDK is the natural choice for its own instruments.
- **For a vendor-neutral layer** above the instruments, look at Qibolab in [Qibo](/SDKs/Qibo).
- **For pulse design** rather than execution, see Boulder Opal in [Q-CTRL Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal).
- **For neutral atoms**, pulse control means lasers: see [Pasqal Pulser](/SDKs/Pasqal%20Pulser) and [QuEra Bloqade](/SDKs/QuEra%20Bloqade).

## Sources

- [QUA documentation](https://docs.quantum-machines.co/) and [paper, arXiv:2303.03816](https://arxiv.org/abs/2303.03816)
- [LabOne Q on GitHub](https://github.com/zhinst/laboneq)
- [Qblox documentation](https://docs.qblox.com)
- [quantify-scheduler documentation](https://quantify-os.org/docs/quantify-scheduler/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


