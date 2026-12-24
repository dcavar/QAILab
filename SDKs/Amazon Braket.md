---
title: "Amazon Braket"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, aws, cloud_computing, qpu_access, hybrid_computing]
excerpt: "Amazon Braket is AWS's managed quantum computing service, giving SDKs such as Qiskit, PennyLane, and Cirq access to QPUs from several vendors and to cloud simulators through a single account."
---

# Amazon Braket

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What Amazon Braket Provides](#what-amazon-braket-provides)
  - [Multi-Vendor QPU Access](#multi-vendor-qpu-access)
  - [Managed Cloud & Local Simulators](#managed-cloud--local-simulators)
  - [Hybrid Jobs & Priority Queueing](#hybrid-jobs--priority-queueing)
  - [Program Sets & Braket Direct](#program-sets--braket-direct)
- [How Braket Relates to Other SDKs & Platforms](#how-braket-relates-to-other-sdks--platforms)
- [The Pipeline](#the-pipeline)
- [Practical Workflow & Pricing Model](#practical-workflow--pricing-model)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)


[Amazon Braket](https://aws.amazon.com/braket/getting-started/) is [AWS](https://aws.amazon.com/braket/)'s fully managed cloud quantum computing service and hardware-agnostic execution layer, sitting underneath front-end SDKs like [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), [Google Cirq](/SDKs/Google%20Cirq), and the [Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework) to route jobs to multiple third-party quantum processors (QPUs) and cloud simulators through a single [AWS](https://aws.amazon.com/braket/) account.

| | |
|---|---|
| **Developer** | Amazon Web Services |
| **Version checked** | `amazon-braket-sdk` 1.128.2 (23 November 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) for the SDK; the cloud service is paid |
| **Status** | Active |
| **Hardware** | [IonQ](https://www.ionq.com/), [AQT](https://www.aqt.eu/), [IQM](https://iqm.tech/), [Rigetti](https://www.rigetti.com/) and [QuEra](https://www.quera.com/) devices through [AWS](https://aws.amazon.com/braket/) |

Unlike [IBM Quantum](https://www.ibm.com/quantum) (which ties [Qiskit](/SDKs/Qiskit) primarily to [IBM](https://www.ibm.com/quantum)'s superconducting hardware) or standalone algorithm SDKs (like [PennyLane](/SDKs/PennyLane) or [Wolfram](/SDKs/Wolfram%20Quantum%20Framework)), [AWS](https://aws.amazon.com/braket/) does not manufacture its own commercial QPU—instead, Braket acts as a unified cloud broker, simulator host, and hybrid classical-quantum job orchestrator.

## What Amazon Braket Provides

### Multi-Vendor QPU Access
Connects one [AWS](https://aws.amazon.com/braket/) API to diverse hardware modalities listed in the [Amazon Braket Supported Devices documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html), including trapped-ion systems ([IonQ](https://www.ionq.com/) Forte/Forte-Enterprise, [AQT](https://www.aqt.eu/) IBEX-Q1), superconducting processors ([IQM](https://iqm.tech/) Garnet/Emerald, [Rigetti](https://www.rigetti.com/) Cepheus-1-108Q), and neutral-atom analog simulators ([QuEra Aquila](/SDKs/QuEra%20Aquila)). [1](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html), [2](https://aws.amazon.com/braket/quantum-computers/), [3](https://builder.aws.com/content/3GaxVTZeaL9pWzjXj3k7tMynzbI/a-developers-field-guide-to-amazon-braket)

### Managed Cloud & Local Simulators
Offers free local simulators (`braket_sv`, `braket_dm`, `braket_ahs`) alongside three on-demand cloud simulators detailed in the [AWS Braket Simulation guide](https://aws.amazon.com/blogs/quantum-computing/simulating-quantum-circuits-with-amazon-braket/): SV1 (state-vector up to 34 qubits), DM1 (noisy density-matrix up to 17 qubits), and TN1 (tensor-network up to 50 qubits). [1](https://aws.amazon.com/braket/faqs/), [2](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html), [3](https://aws.amazon.com/blogs/quantum-computing/simulating-quantum-circuits-with-amazon-braket/)

### Hybrid Jobs & Priority Queueing
Using `@hybrid_job` as explained in the [Amazon Braket Hybrid Jobs guide](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs.html), Braket spins up containerized EC2 classical compute next to QPUs and grants priority QPU queue access for iterative VQE, QAOA, and QML training loops. [1](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs.html), [2](https://docs.aws.amazon.com/braket/latest/developerguide/braket-hybrid-job-decorator.html)

### Program Sets & Braket Direct
Bundles up to 100 circuits or parameter settings into a single payload via [Amazon Braket Program Sets](https://aws.amazon.com/blogs/quantum-computing/amazon-braket-introduces-program-sets-enabling-customers-to-run-quantum-programs-up-to-24x-faster/) for up to 24x faster execution, while Braket Direct lets researchers reserve dedicated QPU time blocks. [1](https://aws.amazon.com/blogs/quantum-computing/amazon-braket-introduces-program-sets-enabling-customers-to-run-quantum-programs-up-to-24x-faster/), [2](https://www.youtube.com/watch?v=4gHzaKHdqMI&t=331)

## How Braket Relates to Other SDKs & Platforms

| Framework / Platform              | Primary Ecosystem Role                                 | How It Connects to Amazon Braket                                          |
| --------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------- |
| **Amazon Braket SDK**             | [AWS](https://aws.amazon.com/braket/)-native circuit builder & OpenQASM 3.0 runner       | Direct native API (`AwsDevice`, `LocalSimulator`, `@hybrid_job`)          |
| **[Qiskit](/SDKs/Qiskit)**                    | Deep circuit compilation, SABRE routing & [IBM](https://www.ibm.com/quantum) cloud    | Compiles locally, then submits via `qiskit-braket-provider` (`to_braket`) |
| **[PennyLane](/SDKs/PennyLane)**                 | Differentiable QML, Catalyst QJIT & resource profiling | First-class plugin (`amazon-braket-pennylane-plugin`) & Hybrid Jobs       |
| **[Google Cirq](/SDKs/Google%20Cirq)**               | Grid-level Moment scheduling & [Google](https://quantumai.google/) hardware         | Indirect via OpenQASM 3.0 export or cross-SDK tools like `qBraid`         |
| **[Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework)** | Symbolic computer algebra & open-system physics        | Built-in remote job submission directly to Braket QPUs/simulators         |
| **[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)**             | C++/Python GPU-accelerated hybrid HPC kernels          | Official integration for GPU-accelerated Hybrid Jobs & QPUs               |

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit or analog program | Braket SDK, or another SDK through a plugin or provider |
| **Test** it locally for free | `LocalSimulator` |
| **Scale up** the simulation | SV1, DM1 or TN1 cloud simulators |
| **Run** on hardware | `AwsDevice` with the device's ARN |
| **Iterate** with classical code beside the QPU | Hybrid Jobs (`@hybrid_job`) |

## Practical Workflow & Pricing Model

- **Where Braket sits in your stack.** You typically do _not_ replace [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), or [Wolfram](/SDKs/Wolfram%20Quantum%20Framework) with the Braket SDK unless you want raw OpenQASM 3.0 or [QuEra](https://www.quera.com/) analog Hamiltonian control. Instead, you build and optimize circuits in your preferred SDK (for example, using [Qiskit](/SDKs/Qiskit)'s SABRE router or [PennyLane](/SDKs/PennyLane)'s autograd) and swap the execution backend to a Braket device ARN. [1](https://github.com/amazon-braket/amazon-braket-examples/blob/main/README.md), [2](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html), [3](https://docs.aws.amazon.com/braket/latest/developerguide/hybrid.html), [4](https://www.youtube.com/watch?v=xqb5i8RxmwE&t=1623)
- **Pay-as-you-go billing.** As detailed on the [Amazon Braket Pricing page](https://aws.amazon.com/braket/pricing/), cloud simulators are billed per minute of runtime (with a 1-hour monthly [AWS](https://aws.amazon.com/braket/) Free Tier for the first 12 months), whereas QPUs charge a flat per-task fee (around $0.30) plus a hardware-specific per-shot fee—with optional account-level spending limits to prevent runaway variational loops. [1](https://aws.amazon.com/braket/pricing/), [2](https://aws.amazon.com/blogs/quantum-computing/managing-the-cost-of-your-experiments-in-amazon-braket/), [3](https://docs.aws.amazon.com/braket/latest/developerguide/braket-pricing.html)

## When to Choose It

- **Choose it** to reach several hardware vendors through one [AWS](https://aws.amazon.com/braket/) account.
- **Look elsewhere** for [Quantinuum](https://www.quantinuum.com/) hardware ([Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) or [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy)) or for converting between SDKs ([qBraid SDK](/SDKs/qBraid%20SDK)).

## Sources

- [Amazon Braket](https://aws.amazon.com/braket/getting-started/)
- [Amazon Braket Supported Devices documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-devices.html)
- [AWS Braket Simulation guide](https://aws.amazon.com/blogs/quantum-computing/simulating-quantum-circuits-with-amazon-braket/)
- [Amazon Braket Hybrid Jobs guide](https://docs.aws.amazon.com/braket/latest/developerguide/braket-jobs.html)
- [Amazon Braket Program Sets](https://aws.amazon.com/blogs/quantum-computing/amazon-braket-introduces-program-sets-enabling-customers-to-run-quantum-programs-up-to-24x-faster/)
- [Amazon Braket Pricing page](https://aws.amazon.com/braket/pricing/)
- [quantum-computers](https://aws.amazon.com/braket/quantum-computers/)
- [A Developer's Field Guide to Amazon Braket - AWS Builder Center](https://builder.aws.com/content/3GaxVTZeaL9pWzjXj3k7tMynzbI/a-developers-field-guide-to-amazon-braket)
- [Amazon Braket FAQ - Amazon Web Services](https://aws.amazon.com/braket/faqs/)
- [Run your local code as a hybrid job - Amazon Braket](https://docs.aws.amazon.com/braket/latest/developerguide/braket-hybrid-job-decorator.html)
- [AWS re:Invent 2024 - Accelerate R&D in quantum computing with Amazon Braket & NVIDIA CUDA-Q (QTC202) (YouTube)](https://www.youtube.com/watch?v=4gHzaKHdqMI&t=331)
- [amazon-braket-examples/README.md at main · amazon-braket/amazon-braket-examples · GitHub](https://github.com/amazon-braket/amazon-braket-examples/blob/main/README.md)
- [Using PennyLane with Amazon Braket - Amazon Braket](https://docs.aws.amazon.com/braket/latest/developerguide/hybrid.html)
- [AWS re:Invent 2025 - Quantum Computing with Amazon Braket: From Exploration to Enterprise (CMP411) (YouTube)](https://www.youtube.com/watch?v=xqb5i8RxmwE&t=1623)
- [Managing the cost of your experiments in Amazon Braket - AWS Quantum Technologies Blog](https://aws.amazon.com/blogs/quantum-computing/managing-the-cost-of-your-experiments-in-amazon-braket/)
- [Cost tracking and saving - Amazon Braket](https://docs.aws.amazon.com/braket/latest/developerguide/braket-pricing.html)

See also: [SDKs](/SDKs/)


