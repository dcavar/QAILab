---
title: "lambeq"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantinuum, qnlp, natural_language_processing, quantum_machine_learning, python, open_source]
excerpt: "lambeq is Quantinuum's open-source Python toolkit for quantum natural language processing, turning sentences into trainable quantum circuits or tensor networks."
---

# lambeq

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [The Idea](#the-idea)
- [The Pipeline](#the-pipeline)
- [Example: Sentence to Circuit](#example-sentence-to-circuit)
- [Points to Keep in Mind](#points-to-keep-in-mind)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[lambeq](https://github.com/Quantinuum/lambeq) (`pip install lambeq`) is [Quantinuum](https://www.quantinuum.com/)'s open-source Python toolkit for quantum natural language processing (QNLP). It turns sentences into string diagrams based on their grammatical structure, then turns those diagrams into trainable quantum circuits or tensor networks.

| | |
|---|---|
| **Developer** | [Quantinuum](https://www.quantinuum.com/) |
| **Version checked** | 0.5.0 (15 May 2025) |
| **Languages** | Python 3.10 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Repository updated September 2026; no newer PyPI release than 0.5.0 |
| **Hardware** | Through [pytket](/SDKs/Quantinuum%20TKET%20and%20Guppy) and other backends |

## The Idea

lambeq follows the **DisCoCat** (distributional compositional categorical) approach to meaning:

1. **Words have types.** In pregroup grammar, a noun has type `n`, a sentence has type `s`, and a transitive verb has type `n.r @ s @ n.l`: it expects a noun on each side and yields a sentence.
2. **Grammar connects the words.** Matching types cancel, drawn as "cups" that join wires.
3. **The diagram becomes a circuit.** Each word becomes a parameterized state, and each cup becomes an entangled measurement.

Syntactic structure therefore determines circuit structure, while the word meanings are learned as rotation angles.

## The Pipeline

| Step | Tool |
|---|---|
| **Parse** a sentence | `BobcatParser`, a statistical CCG parser included with lambeq |
| **Rewrite** the diagram to simplify it | Rewrite rules |
| **Parameterize** it | An ansatz such as `IQPAnsatz` for circuits, or a tensor ansatz for classical runs |
| **Train** | Built-in models and trainers |

Simpler readers, such as `cups_reader` and `spiders_reader`, ignore full syntax and are useful as baselines.

## Example: Sentence to Circuit

This builds the diagram by hand, which shows the grammar and avoids downloading a parser model.

```python
from lambeq import AtomicType, IQPAnsatz, cups_reader, spiders_reader
from lambeq.backend.grammar import Cup, Id, Word

n, s = AtomicType.NOUN, AtomicType.SENTENCE

# "Alice loves Bob" as a pregroup diagram, written by hand
words = Word("Alice", n) @ Word("loves", n.r @ s @ n.l) @ Word("Bob", n)
diagram = words >> Cup(n, n.r) @ Id(s) @ Cup(n.l, n)

ansatz = IQPAnsatz({n: 1, s: 1}, n_layers=1)
circuit = ansatz(diagram)
print(sorted(circuit.free_symbols, key=str))
print(circuit.to_tk())
```

Run with 0.5.0, this gives eight trainable parameters (three per noun, two for the verb) and a five-qubit circuit. Those five qubits are one for each noun and three for the verb. Four are post-selected by the two cups, leaving one qubit that carries the sentence meaning.

> [!note] Extra packages
> `circuit.to_tk()` converts to a [pytket](/SDKs/Quantinuum%20TKET%20and%20Guppy) circuit. A plain `pip install lambeq` does not include what it needs, so also run `pip install discopy pytket`.

With the parser, the first half becomes shorter. *Not run for this note, since it downloads the Bobcat model.*

```python
from lambeq import BobcatParser

diagram = BobcatParser().sentence2diagram("Alice loves Bob")
diagram.draw()
```

## Points to Keep in Mind

- **Post-selection is costly.** Cups are implemented by keeping only certain measurement outcomes, so longer sentences discard more shots.
- **Experiments are small.** Typical demonstrations use short sentences and small vocabularies. They test the approach and do not compete with large language models.
- **Languages other than English** need another parser. The README mentions DepCCG for Japanese, but says that support is no longer maintained.

## When to Choose It

- **Choose it** for research on compositional semantics, syntax-aware models or QNLP teaching.
- **Related**: [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) for compiling the circuits, [PennyLane](/SDKs/PennyLane) for general quantum machine learning.

## Sources

- [lambeq documentation](https://quantinuum.github.io/lambeq-docs/)
- [lambeq on GitHub](https://github.com/Quantinuum/lambeq)
- [lambeq paper, arXiv:2110.04236](https://arxiv.org/abs/2110.04236)
- [Bobcat parser paper, arXiv:2109.10044](https://arxiv.org/abs/2109.10044)
- [Example notebooks](https://github.com/quantinuum/lambeq-docs/tree/main/docs/examples)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


