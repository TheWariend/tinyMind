<div align="center">

# TinyMind

### Models that learn through experience

The research lab of [TheWariend](https://thewariend.com)

[![Website](https://img.shields.io/badge/Website-thewariend.com-111111?style=flat-square)](https://thewariend.com)
[![Model](https://img.shields.io/badge/Model-Resolve--4B-2f5d50?style=flat-square)](#resolve-4b)
[![Learning](https://img.shields.io/badge/Learns%20with-Experience%20Updater-b8741a?style=flat-square)](#how-it-learns-the-experience-updater)
[![Result](https://img.shields.io/badge/Real%20tasks-75.1%25%20vs%20prompt%2070.3%25-3b6ea5?style=flat-square)](#results)
[![History](https://img.shields.io/badge/1%2C024%20past%20decisions-90.9%25-3b6ea5?style=flat-square)](#results)
[![JevBench](https://img.shields.io/badge/JevBench-202%2F231-555555?style=flat-square)](#jevbench)

</div>

## Resolve-4B

**A model that changes its weights through experience.**

Models are trained once, then frozen. Everything they meet after that, every decision and every outcome, is lost to them. Resolve-4B keeps learning: a workflow's past decisions are written into its weights.

Give Resolve-4B a piece of evidence, a question, and the answers it may give. It returns a decision with a calibrated probability for each answer. It is post-trained from [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) and runs locally on a MacBook Air.

| | |
|---|---|
| Parameters | 4B |
| Input | Evidence, a question, allowed answers |
| Output | A decision, with a probability per answer |
| Learns from | Your workflow's past decisions |

### JevBench

| Benchmark | Resolve-4B | Jev 1.13.0 | Qwen3.5-4B |
|---|---|---|---|
| [JevBench](https://github.com/fstandhartinger/jevbench/tree/fd54ea7dc02bbe29c6ac8f6e015a54cdcff26805/datasets/public), 231 public tasks | **202** | [200](https://github.com/fstandhartinger/jevbench/blob/609a664e81f46e03731600bd7bd9f1b7a61257c5/results/v1.2/jevbench-v1.2-per-task.json) | 185 |

On 2,359 held-out decisions, its stated probabilities match its observed accuracy to within 1.2 percentage points on average.

## How it learns: the Experience Updater

![Past decisions flow into the Experience Updater, which writes a change into one layer of Resolve-4B; the original weights are kept](figures/experience-updater.png)

The Experience Updater is a learned network, 7.9M parameters, that turns experience into weights. From a workflow's past decisions, it writes one change into one layer of Resolve-4B, in seconds, with no training run. The original weights are never overwritten. The updater has learned how to update the model.

- **Weights, not prompts.** Past decisions become a change to the model's own layer. Every decision reads the same short prompt.
- **Learned, not hand-designed.** A trained network reads how the model's answer scores respond to each past decision and decides the change. It is meta-trained across many workflows with the real model in the loss, so it adapts Resolve-4B to workflows it has never seen.
- **Private, checked, reversible.** Every change belongs to one workflow. Before it is used, the updater learns from half of the workflow's past decisions and checks on the other half to set its strength. Deleting the change restores the original model.

### Results

On 53 real decision tasks held out from training by source dataset, with the same 32 past decisions in the prompt or in the weights:

| Tasks | Before | In the prompt | In the weights | Weights − prompt | 95% CI |
|---|---|---|---|---|---|
| Decision tasks (53) | 66.1% | 70.3% | **75.1%** | **+4.9 pp** | [+0.8, +9.1] |
| Company-specific labels (27) | 44.7% | 63.3% | **69.9%** | **+6.6 pp** | [+2.3, +11.2] |

On 12 decision workflows whose rules are never written down (support routing, refunds, fraud review, leave requests and more), 64 new questions each:

| Past decisions | In the prompt | In the weights |
|---|---|---|
| None | 40.8% | 40.8% |
| 32 | 77.2% | 71.7% |
| 128 | 85.8% | **91.3%** |

It keeps improving as experience grows. On 6 new workflows:

| Past decisions | 32 | 128 | 512 | 1,024 |
|---|---|---|---|---|
| In the weights | 50.8% | 70.6% | 87.5% | **90.9%** |

<sub>Same past decisions in the same order and the same new questions for both ways of learning · intervals are paired and resample tasks · Resolve-4B's original weights are checked unchanged after every run.</sub>

## Paper

Mazin, M. *The Experience Updater: Models That Learn From Past Decisions.* Preprint, Zenodo, 2026. [doi:10.5281/zenodo.24991657](https://doi.org/10.5281/zenodo.24991657)

## Data

Results reported above are available in [`results/`](results/).

## Contact

For research collaboration or access, [get early access](https://thewariend.com/research/tinymind/resolve-4b/early-access).
