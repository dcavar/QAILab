---
title: "TensorFlow Quantum"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, google, tensorflow, quantum_machine_learning, hybrid_computing, python, open_source]
excerpt: "TensorFlow Quantum is Google's open-source framework for hybrid quantum-classical machine learning, combining Cirq circuits with TensorFlow and Keras models."
---

# TensorFlow Quantum


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: A Trainable Quantum Layer](#example-a-trainable-quantum-layer)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[TensorFlow Quantum](https://www.tensorflow.org/quantum) (TFQ, `pip install tensorflow-quantum`) is [Google](https://quantumai.google/)'s open-source framework for hybrid quantum-classical machine learning, combining [Cirq](/SDKs/Google%20Cirq) circuits with TensorFlow and [Keras](https://keras.io/) models.

| | |
|---|---|
| **Developer** | [Google](https://quantumai.google/) |
| **Version checked** | 0.7.6 (18 February 2026) |
| **Languages** | Python 3.10 to 3.12 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Maintained, with infrequent releases |
| **Hardware** | Mainly simulation, with qsim |

> [!warning] Platform and version limits
> TFQ is built and tested on **Linux only**. Its README specifies TensorFlow 2.19.1, TF-Keras 2.19.0 and [Cirq](/SDKs/Google%20Cirq) 1.5.0. On Windows, use WSL2 or a container, and give it its own environment.

## What It Is For

- **Circuits as tensors**: [Cirq](/SDKs/Google%20Cirq) circuits become inputs to a TensorFlow graph.
- **[Keras](https://keras.io/) layers** for parameterized circuits, trained with standard optimizers.
- **Gradients** by parameter shift, adjoint and other methods.
- **Fast batches** of medium-sized circuits, simulated with qsim.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** circuits | [Cirq](/SDKs/Google%20Cirq) |
| **Convert** them to tensors | `tfq.convert_to_tensor` |
| **Add** a quantum layer | `tfq.layers.PQC` |
| **Combine** with classical layers | [Keras](https://keras.io/) |
| **Train** | [Keras](https://keras.io/) optimizers, with quantum gradients handled by TFQ |

## Example: A Trainable Quantum Layer

```python
import cirq
import sympy
import tensorflow as tf
import tensorflow_quantum as tfq

qubit = cirq.GridQubit(0, 0)
theta = sympy.Symbol("theta")
model_circuit = cirq.Circuit(cirq.rx(theta)(qubit))

layer = tfq.layers.PQC(model_circuit, cirq.Z(qubit))
data = tfq.convert_to_tensor([cirq.Circuit(cirq.X(qubit))])
print(layer(data))
```

*Not run for this note, because TFQ does not support Windows.*

## When to Choose It

- **Choose it** if you have existing TensorFlow or [Keras](https://keras.io/) code, or want to reproduce published TFQ results.
- **Look elsewhere** for new projects: [PennyLane](/SDKs/PennyLane) and [TensorCircuit-NG](/SDKs/TensorCircuit-NG) are updated more often and support [PyTorch](https://pytorch.org/) and [JAX](https://docs.jax.dev/).

## Sources

- [TensorFlow Quantum on GitHub](https://github.com/tensorflow/quantum)
- [TFQ paper, arXiv:2003.02989](https://arxiv.org/abs/2003.02989)
- [tensorflow-quantum on PyPI](https://pypi.org/project/tensorflow-quantum/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


