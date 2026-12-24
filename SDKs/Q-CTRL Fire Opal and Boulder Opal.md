---
title: "Q-CTRL Fire Opal and Boulder Opal"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, q_ctrl, error_suppression, quantum_control, pulse_control, python]
excerpt: "Q-CTRL offers two products for noisy quantum hardware: Fire Opal suppresses errors automatically when circuits run, and Boulder Opal designs control pulses for hardware teams."
---

# Q-CTRL Fire Opal and Boulder Opal


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [The Pipeline](#the-pipeline)
- [Fire Opal](#fire-opal)
- [Boulder Opal](#boulder-opal)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Q-CTRL](https://q-ctrl.com) sells two Python-accessible products for getting better results from noisy quantum hardware: Fire Opal, which automatically suppresses errors when you run circuits, and Boulder Opal, which designs control pulses for people who build or operate the hardware.

| | |
|---|---|
| **Developer** | Q-CTRL |
| **Version checked** | Fire Opal 13.3.0 (17 December 2026); Boulder Opal 7.0.1 (18 December 2026) |
| **Languages** | Python 3.12 and 3.13 |
| **License** | Proprietary service; account required |
| **Status** | Active |
| **Hardware** | [IBM](https://www.ibm.com/quantum), [IonQ](https://www.ionq.com/) and [Amazon Braket](/SDKs/Amazon%20Braket) devices (Fire Opal); your own hardware (Boulder Opal) |

| | Fire Opal | Boulder Opal |
|---|---|---|
| **For** | Algorithm developers | Hardware and control teams |
| **Works at** | Circuit level | Pulse and Hamiltonian level |
| **Package** | `fire-opal` | `boulder-opal` |

> [!warning] Proprietary service
> Both packages are clients for Q-CTRL's service and need an account. Circuits are sent to Q-CTRL for processing, which matters for confidential work.

## The Pipeline

| Step | Tool |
|---|---|
| **Write** the circuit | OpenQASM, from any SDK |
| **Authenticate** | `authenticate_qctrl_account` and provider credentials |
| **Check** the circuit | `fireopal.validate` |
| **Run** with error suppression | `fireopal.execute` |
| **Design** pulses, if you control the hardware | Boulder Opal |

## Fire Opal

You submit ordinary circuits as OpenQASM strings, and Fire Opal applies its error-suppression pipeline before sending them to the hardware provider.

- **Credential helpers** in 13.3.0 cover IBM Cloud, [Amazon Braket](/SDKs/Amazon%20Braket) and [IonQ](https://www.ionq.com/). `show_supported_devices` lists what your account can use.
- **Beyond `execute`**: `estimate_expectation`, `solve_qaoa`, `simulate_dynamics`, and tools for Monte Carlo integration.

```python
import fireopal as fo

fo.authenticate_qctrl_account("YOUR_QCTRL_API_KEY")
credentials = fo.credentials.make_credentials_for_ibm_cloud(
    token="YOUR_IBM_TOKEN", instance="YOUR_IBM_INSTANCE"
)

bell = """
OPENQASM 2.0;
include "qelib1.inc";
qreg q[2]; creg c[2];
h q[0]; cx q[0], q[1];
measure q -> c;
"""

job = fo.execute(
    circuits=[bell], shot_count=1000,
    credentials=credentials, backend_name="YOUR_BACKEND",
)
print(job.result())
```

*Function names and arguments were checked against the installed 13.3.0 package, but the example was not run, since it needs paid credentials.*

## Boulder Opal

Boulder Opal is used to characterize devices, optimize robust control pulses and automate calibration. Q-CTRL also documents integrations with control electronics from Qblox and [Quantum Machines](https://www.quantum-machines.co/); see [Pulse-Level Control SDKs - QUA, LabOne Q and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox).

## When to Choose It

- **Choose Fire Opal** for better hardware results without tuning mitigation yourself.
- **Choose Boulder Opal** if you control the pulses on your own device.
- **Open-source alternatives**: [Mitiq](/SDKs/Mitiq) for mitigation; [QuTiP](/SDKs/QuTiP) or [Dynamiqs](/SDKs/QuTiP) for simulating control.

## Sources

- [Fire Opal documentation](https://docs.q-ctrl.com/fire-opal)
- [fire-opal on PyPI](https://pypi.org/project/fire-opal/)
- [boulder-opal on PyPI](https://pypi.org/project/boulder-opal/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


