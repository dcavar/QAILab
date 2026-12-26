---
title: "Quantinuum Nexus Developer Platform"
date: 2026-12-26
author: Damir Cavar
tags: [quantum_computing, sdk, quantinuum, nexus, qnexus, guppy, cloud_computing, qpu_access, fault_tolerance]
excerpt: "Quantinuum Nexus is the developer platform for writing, emulating, running and managing quantum programs on Quantinuum's Helios and H2 systems."
---
# Quantinuum Nexus Developer Platform

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What Belongs to the Platform](#what-belongs-to-the-platform)
- [What Nexus Console Provides](#what-nexus-console-provides)
- [Execution Targets](#execution-targets)
- [The Pipeline](#the-pipeline)
- [Example: From Local Emulation to Helios](#example-from-local-emulation-to-helios)
- [Cost Control](#cost-control)
- [Access](#access)
- [Roadmap](#roadmap)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [Quantinuum Nexus Developer Platform](https://www.quantinuum.com/products-solutions/nexus-developer-platform) is [Quantinuum](https://www.quantinuum.com/)'s environment for building hybrid quantum-classical applications. Programs are written in Guppy, encoded for fault tolerance with Guppy FT, emulated with Selene, and run through Nexus Console, the hosted service. Nexus launched in 2024 as a platform for managing cloud-based quantum workflows. The name now covers the whole developer layer between Quantinuum's hardware and its applications. [1](https://docs.quantinuum.com/platform/), [2](https://www.quantinuum.com/blog/build-for-the-fault-tolerant-era-with-quantinuum-nexus)

| | |
|---|---|
| **Developer** | [Quantinuum](https://www.quantinuum.com/) |
| **Version checked** | `qnexus` 0.52.0 (30 November 2026); platform release v26.2 |
| **Languages** | Python 3.10 or later for `qnexus`; 3.12 or later for Guppy |
| **License** | `qnexus` client and Guppy toolkit: open source; Nexus Console: hosted service that requires an account |
| **Status** | Active |
| **Hardware** | [Quantinuum](https://www.quantinuum.com/) Helios and System Model H2 (trapped ions), and their emulators |


## What Belongs to the Platform

Quantinuum's [platform map](https://docs.quantinuum.com/platform/) divides Nexus into three parts:

| Part | Component | Role |
|---|---|---|
| **Guppy toolkit** | Guppy | Quantum programming language embedded in Python, with measurement-dependent control flow |
| | Guppy FT | Encodes a Guppy program with an error correction code, such as the Steane code |
| | Guppy Algorithms | 21 open-source building blocks for block encoding, phase estimation, arithmetic and measurement |
| | TKET | Circuit SDK and optimizing compiler |
| | Selene | Emulator for hybrid programs; installed with `guppylang` |
| | Guppy4H2 | Compiles Guppy to QIR, so that programs can run on System Model H2 |
| **Nexus Console** | Systems support | Submitting, costing and monitoring jobs |
| | Emulators | Cloud-hosted emulators of Quantinuum systems |
| | Guppy Playpond | [Guppy in the browser](https://play.guppylang.org), with nothing to install |
| **Hybrid workflows** | [Hybrid Workflow Runtime](https://docs.quantinuum.com/tierkreis/) | Runs graphs of quantum and classical tasks, including on HPC systems |

The Guppy toolkit and the Hybrid Workflow Runtime are open source. The language and compiler are discussed in [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy); this page concentrates on the platform.

Two applications sit on top of Nexus in the platform map: [InQuanto](https://www.quantinuum.com/products-solutions/inquanto) for computational chemistry, and Quantum Origin for quantum randomness.


## What Nexus Console Provides

- **Projects**: every job belongs to a project, which keeps programs, jobs and results together and can be shared with a team.
- **Three ways in**: the [web portal](https://nexus.quantinuum.com/), the `qnexus` Python client, and hosted notebooks.
- **[Nexus Lab](https://docs.quantinuum.com/nexus/user_guide/concepts/lab.html)**: a hosted JupyterHub with quantum and scientific packages already installed, cloud storage, Git integration, and automatic sign-in to Nexus.
- **Execution insight**: real-time metrics and Shotplot, a view of individual shots, help to find problems in a run.
- **Error handling with Helios access**: error suppression reduces memory and leakage errors, and Iceberg error detection flags shots in which it finds an error, so that they can be dropped.
- **Administration**: organization administrators have [their own guide](https://docs.quantinuum.com/nexus/admin_guide/accessing_org_page.html).


## Execution Targets

A backend configuration object selects where a job runs:

| Target | Configuration in `qnexus` | Notes |
|---|---|---|
| Helios and its emulators | `HeliosConfig` | Programmed with Guppy; `Helios-1E` is the noisy emulator |
| System Model H2 and its emulators | `QuantinuumConfig` | Programmed with `pytket`, or with Guppy compiled to QIR |
| Selene, hosted on Nexus | `SeleneConfig` | Emulation of Guppy programs, for example noiseless statevector simulation |
| [Qiskit](/SDKs/Qiskit) Aer, hosted on Nexus | `AerConfig` | Circuit simulation |
| [Qulacs](/SDKs/Qulacs), hosted on Nexus | `QulacsConfig` | Circuit simulation |

Nexus-hosted emulators and simulators use a Nexus quota and a first-in, first-out queue. Jobs for Quantinuum-hosted systems are passed to the queue of that system and use Hardware Quantum Credits (HQC). [1](https://docs.quantinuum.com/nexus/user_guide/concepts/backends.html)

[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) can also target Quantinuum systems.


## The Pipeline

| Step | Tool |
|---|---|
| **Write** the program | Guppy, or a `pytket` circuit |
| **Encode** it for fault tolerance, if needed | Guppy FT |
| **Emulate** locally | Selene |
| **Upload** and estimate the cost | `qnx.hugr.upload`, `qnx.hugr.cost_confidence` |
| **Run** on a hosted emulator, then on hardware | `qnx.start_execute_job` |
| **Read** results | `qnx.jobs.results`, or the web portal |


## Example: From Local Emulation to Helios

This example is adapted from Quantinuum's [Helios workflow](https://docs.quantinuum.com/workflows/run-on-helios/). Install both packages with `pip install guppylang qnexus`.

The program entangles two qubits, measures the first, and uses the outcome to correct the second:

```python
from guppylang import guppy
from guppylang.std.builtins import output
from guppylang.std.quantum import cx, h, measure, qubit, x

@guppy
def program() -> None:
    q1, q2 = qubit(), qubit()
    h(q1)
    cx(q1, q2)
    outcome = measure(q1).read()
    output("q1", outcome)
    if outcome:
        x(q2)
    output("q2", measure(q2).read())

program.check()

# Local emulation with Selene; no account needed
shots = program.emulator(n_qubits=2).stabilizer_sim().with_seed(0).with_shots(100).run()
print(shots.collated_counts())
```

Run with `guppylang` 1.3.0, this gives `q1 = 0` in 59 shots and `q1 = 1` in 41. `q2` is always 0, because the conditional `x` corrects it.

The same program can then be sent to the noisy Helios emulator in Nexus:

```python
import qnexus as qnx

qnx.login()  # opens a browser window; not needed in Nexus Lab
project = qnx.projects.get_or_create(name="Helios-Samples")
qnx.context.set_active_project(project)

ref = qnx.hugr.upload(program.compile(), name="first-helios-program")

[(max_cost, confidence)] = qnx.hugr.cost_confidence(
    programs=[ref], n_shots=[100], system_name="Helios-1"
)

config = qnx.models.HeliosConfig(
    system_name="Helios-1E",
    emulator_config=qnx.models.HeliosEmulatorConfig(
        simulator=qnx.models.StatevectorSimulator(),
    ),
)
job = qnx.start_execute_job(
    programs=[ref],
    n_shots=[100],
    backend_config=config,
    name="first-helios-program",
    max_cost=max_cost,
    n_qubits=2,
)

qnx.jobs.wait_for(job)
result = qnx.jobs.results(job)[0].download_result()
print(result.collated_counts())
```

To run on hardware, change `system_name` to a Helios system available to your organization.

> [!note] What was tested
> The local part was run for this page. The Nexus part needs an account and was not submitted; its calls were checked against `qnexus` 0.52.0 and Quantinuum's documentation.


## Cost Control

Guppy programs can loop and branch on measurement results, so the cost of a Helios job is only known at run time. Each submission therefore needs a `max_cost`, and a program that exceeds it is stopped. [1](https://docs.quantinuum.com/systems/trainings/helios/getting_started/costing.html)

The documented estimate for a Helios program is:

```text
HQC = 5 + (shots / 5000) * (N1q + 10 * N2q + 5 * Nm)
```

`N1q` and `N2q` are the numbers of physical one-qubit and two-qubit gates, and `Nm` counts measurements, resets and initializations. Each is the maximum over a 10-shot simulation. Quantinuum warns that the estimate is unreliable for programs with complex control flow, and that it is not an upper bound.


## Access

- **Without an account**: Guppy Playpond in the browser, or `guppylang` with Selene on your own machine.
- **With a Nexus account**: hosted notebooks, simulators and emulators, within your quota. Accounts are [by application](https://nexus.quantinuum.com/signup).
- **Hardware**: access is arranged through your organization. Eligible startups can apply for complimentary access through the [Startup Partner Program](https://www.quantinuum.com/startup-partner-program).


## Roadmap

On 5 November 2026, Quantinuum published a [multi-year roadmap](https://www.quantinuum.com/blog/build-for-the-fault-tolerant-era-with-quantinuum-nexus) that ties Nexus to its hardware generations: Helios today, Sol in 2027, and Apollo, a universal fault-tolerant computer, in 2029. Nexus is meant to take over more of the work of fault-tolerant development along the way. Guppy FT and Guppy Algorithms, released in September 2026, are the first steps. The later dates are plans, not available products. [1](https://quantumcomputingreport.com/quantinuum-unveils-nexus-roadmap-to-automate-fault-tolerant-application-deployment-through-2029/)


## When to Choose It

- **Choose it** to run on [Quantinuum](https://www.quantinuum.com/) hardware, to write programs with real-time control flow, or to experiment with error-corrected programs without implementing the codes yourself.
- **Look elsewhere** to reach QPUs from many vendors through one account: [Amazon Braket](/SDKs/Amazon%20Braket) or the [qBraid SDK](/SDKs/qBraid%20SDK). [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) is a multi-vendor service that also offers Quantinuum targets.


## Sources

- [Nexus Developer Platform (product page)](https://www.quantinuum.com/products-solutions/nexus-developer-platform)
- [Quantinuum Nexus platform map](https://docs.quantinuum.com/platform/)
- [Nexus Console documentation](https://docs.quantinuum.com/nexus/)
- [Getting started with qnexus](https://docs.quantinuum.com/nexus/trainings/notebooks/basics/getting_started.html)
- [Write, emulate and run a program on Helios](https://docs.quantinuum.com/workflows/run-on-helios/)
- [Backends and batching](https://docs.quantinuum.com/nexus/user_guide/concepts/backends.html)
- [Helios job costing](https://docs.quantinuum.com/systems/trainings/helios/getting_started/costing.html)
- [qnexus on GitHub](https://github.com/quantinuum/qnexus)
- [Build for the fault-tolerant era with Quantinuum Nexus](https://www.quantinuum.com/blog/build-for-the-fault-tolerant-era-with-quantinuum-nexus)
- [Quantum Computing Report on the Nexus roadmap](https://quantumcomputingreport.com/quantinuum-unveils-nexus-roadmap-to-automate-fault-tolerant-application-deployment-through-2029/)

See also: [SDKs](/SDKs/), [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy)
