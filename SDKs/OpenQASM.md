---
title: "OpenQASM - Open Quantum Assembly Language"
date: 2026-12-26
author: Damir Cavar
tags: [quantum_computing, openqasm, quantum_programming, programming_language, intermediate_representation, interoperability]
excerpt: "OpenQASM, the Open Quantum Assembly Language, is an open language for describing quantum circuits and the common exchange format between quantum SDKs and hardware."
---
# OpenQASM - Open Quantum Assembly Language

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [OpenQASM 2 and OpenQASM 3](#openqasm-2-and-openqasm-3)
- [Example: Bell State](#example-bell-state)
- [Example: Teleportation with Feed-Forward](#example-teleportation-with-feed-forward)
- [Getting Started in Python](#getting-started-in-python)
- [Support in SDKs and Tools](#support-in-sdks-and-tools)
- [When to Use It](#when-to-use-it)
- [Sources](#sources)

[**OpenQASM**](https://openqasm.com/) (Open Quantum Assembly Language) is an imperative language for describing quantum circuits, together with the classical logic that runs alongside them. It is a language specification, not an SDK: other tools read it, write it, and run it. It started as part of the [Qiskit](/SDKs/Qiskit) project and now has its own repository and a technical steering committee.

| | |
|---|---|
| **Maintainer** | OpenQASM project, led by a Technical Steering Committee |
| **Version checked** | Specification 3.1.0 (May 2024); Python reference parser `openqasm3` 1.0.2 (Nov 2026) |
| **File extension** | `.qasm` |
| **License** | Apache 2.0 |
| **Status** | Active |
| **Hardware** | None directly; programs run through a vendor's SDK or cloud service |


## What It Is For

- **Intermediate representation**: its main goal is to let higher-level compilers communicate with quantum hardware.
- **Exchange format**: a circuit written in one SDK can be exported as OpenQASM and loaded in another.
- **Readable by people**: programs are plain text, so they can be written by hand, published with a paper, or kept under version control.


## OpenQASM 2 and OpenQASM 3

Both versions are in use, and many tools support only one of them or only part of version 3. Check which one a tool expects before exporting.

| | OpenQASM 2.0 | OpenQASM 3.x |
|---|---|---|
| **Paper** | [arXiv:1707.03429](https://arxiv.org/abs/1707.03429) (2017) | [arXiv:2104.14722](https://arxiv.org/abs/2104.14722) (2021) |
| **Standard gate file** | `qelib1.inc` | `stdgates.inc` |
| **Declaring qubits and bits** | `qreg q[2];` `creg c[2];` | `qubit[2] q;` `bit[2] c;` |
| **Measurement** | `measure q -> c;` | `c = measure q;` |
| **Classical control** | `if` comparing a classical register with an integer | `if`/`else`, `for`, `while`, `switch` |
| **Classical data** | Bit registers | Integers, floats, angles, booleans, arrays and more |
| **Subroutines** | Gate definitions only | Gate definitions, `def` subroutines and `extern` functions |
| **Parameters** | Not available at program level | `input` and `output` variables |
| **Timing and pulses** | Not available | `duration`, `stretch`, `delay`, `box`, and `defcal` calibrations |

Hardware is allowed to support only a subset of OpenQASM 3 at run time, so a valid program may still be rejected by a particular device.


## Example: Bell State

In OpenQASM 3:

```
OPENQASM 3.0;
include "stdgates.inc";

qubit[2] q;
bit[2] c;

h q[0];
cx q[0], q[1];
c = measure q;
```

The same circuit in OpenQASM 2:

```
OPENQASM 2.0;
include "qelib1.inc";

qreg q[2];
creg c[2];

h q[0];
cx q[0], q[1];
measure q -> c;
```


## Example: Teleportation with Feed-Forward

This program uses features that are new in version 3: an `input` parameter, and corrections that depend on single measured bits while the circuit is running.

```
OPENQASM 3.0;
include "stdgates.inc";

input float[64] theta;

qubit[3] q;
bit[2] m;
bit result;

ry(theta) q[0];          // state to teleport

h q[1];                  // Bell pair on q[1], q[2]
cx q[1], q[2];

cx q[0], q[1];           // Bell measurement
h q[0];
m[0] = measure q[0];
m[1] = measure q[1];

if (m[1]) { x q[2]; }    // corrections, decided at run time
if (m[0]) { z q[2]; }

result = measure q[2];
```


## Getting Started in Python

Install the reference parser, [Qiskit](/SDKs/Qiskit) and its OpenQASM 3 importer:

```bash
pip install "openqasm3[parser]" qiskit qiskit-qasm3-import
```

Load the Bell-state program, simulate it, and export it again:

```python
from qiskit import qasm3
from qiskit.primitives import StatevectorSampler

program = """
OPENQASM 3.0;
include "stdgates.inc";
qubit[2] q;
bit[2] c;
h q[0];
cx q[0], q[1];
c = measure q;
"""

circuit = qasm3.loads(program)

result = StatevectorSampler().run([circuit], shots=1000).result()
print(result[0].data.c.get_counts())   # about half '00' and half '11'

print(qasm3.dumps(circuit))            # back to OpenQASM 3
```

For OpenQASM 2, use `qiskit.qasm2` in the same way. To work with the syntax tree instead of a circuit, call `openqasm3.parse(program)`. The reference parser checks syntax only; it does not check types or meaning.

The examples on this page were tested with Qiskit 2.2.3, `qiskit-qasm3-import` 0.6.0 and `openqasm3` 1.0.2.


## Support in SDKs and Tools

A selection; the project keeps a longer [list of implementations](https://github.com/openqasm/openqasm/blob/main/implementations.md).

| Tool | Use of OpenQASM |
|---|---|
| [Qiskit](/SDKs/Qiskit) | Import and export of versions 2 and 3; version 3 support is incomplete |
| [Amazon Braket](/SDKs/Amazon%20Braket) | Runs OpenQASM 3 programs on its simulators and QPUs; version 3 support is incomplete |
| [Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) | OpenQASM 3 support, including a VS Code extension |
| [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) | Import and export of OpenQASM 3 |
| [LabOne Q](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox) | Import of OpenQASM 3 for control electronics |
| [Graphix](/SDKs/Graphix) | Export to OpenQASM 3 |
| [Google Cirq](/SDKs/Google%20Cirq), [PennyLane](/SDKs/PennyLane) and [PyZX](/SDKs/PyZX) | Listed by the project as OpenQASM 2 implementations |
| [qBraid SDK](/SDKs/qBraid%20SDK) | Conversion between OpenQASM and other SDK formats |
| [OQpy](https://github.com/openqasm/oqpy) | Generates OpenQASM 3 and OpenPulse from Python |


## When to Use It

- **Use it** to move circuits between SDKs, to archive or publish circuits in a form that does not depend on one SDK, or to submit programs to a service that accepts it.
- **Look elsewhere** for writing large algorithms. An SDK such as [Qiskit](/SDKs/Qiskit) or a high-level language such as [Silq](/SDKs/Silq) or [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) is more convenient, and many of them can export OpenQASM.


## Sources

- [OpenQASM live specification](https://openqasm.com/)
- [OpenQASM on GitHub](https://github.com/openqasm/openqasm)
- [OpenQASM 3: A broader and deeper quantum assembly language](https://arxiv.org/abs/2104.14722)
- [Open Quantum Assembly Language](https://arxiv.org/abs/1707.03429) (version 2.0)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)
