<div align="center">

# TinyMind

### Models that learn through experience

The research lab of [TheWariend](https://thewariend.com)

[![Website](https://img.shields.io/badge/Website-thewariend.com-111111?style=flat-square)](https://thewariend.com)
[![Model](https://img.shields.io/badge/Model-Resolve--4B-2f5d50?style=flat-square)](#resolve-4b)
[![Learning](https://img.shields.io/badge/Learns%20with-Experience%20Updater-b8741a?style=flat-square)](#how-it-learns-the-experience-updater)
[![Result](https://img.shields.io/badge/New%20workflows-41%25%20%E2%86%92%2079%25-3b6ea5?style=flat-square)](#results)
[![Tokens](https://img.shields.io/badge/vs%20prompt-12%C3%97%20fewer%20tokens-3b6ea5?style=flat-square)](#results)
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

The Experience Updater is a learned network, 7.9M parameters, that turns experience into weights. From a workflow's past decisions, it writes one change into one layer of Resolve-4B, in about 2 seconds, with no training run. The original weights are never overwritten. The updater has learned how to update the model.

- **Weights, not prompts.** Past decisions become a change to the model's own layer. Every decision reads the same short prompt.
- **Learned, not hand-designed.** The updater is meta-trained across many workflows with the real model in the loss, so it adapts Resolve-4B to workflows it has never seen.
- **Private, checked, reversible.** Every change belongs to one workflow. Before it is used, the updater learns from half of the workflow's past decisions and checks on the other half to set its strength. Deleting the change restores the original model.

### Results

On 12 new decision workflows whose rules are never written down (support routing, refunds, fraud review, leave requests and more), 64 new questions each, against pasting the same past decisions into every prompt:

| Past decisions | In the prompt | In the weights | Prompt tokens per decision |
|---|---|---|---|
| None | 40.8% | 40.6% | |
| 8 | 67.2% | 47.5% | |
| 32 | 77.2% | 65.6% | ~1,530 vs **143** |
| 128 | **85.8%** | 79.3% | ~5,700 vs **143** |

On these hidden-rule workflows the prompt stays more accurate, but its cost grows with every decision. The change in the weights keeps improving with more experience while every decision reads 143 tokens. A second test with new cases and a new order of past decisions reached **79.7%**, and 75.5% on 12 further generated workflows with hidden rules.

On 53 real decision tasks held out from training by source dataset, with the same 32 past decisions in the prompt or in the weights:

| Tasks | Before | In the prompt | In the weights | Change | 95% CI | Prompt tokens per decision |
|---|---|---|---|---|---|---|
| Decision tasks | 66.1% | 70.3% | **70.5%** | **+4.5 pp** | [+1.4, +7.8] | ~2,460 vs **212** |
| Company-specific labels | 44.7% | 63.3% | **67.9%** | **+23.2 pp** | [+15.2, +31.4] | ~2,400 vs **173** |

The same accuracy as the prompt on real tasks at about 12× fewer tokens, and ahead of it on company-specific labels.

<sub>One order of past decisions per task · questions always new to the model · intervals resample tasks. Second test on new rows: decision tasks 68.6% → 71.8%, company-specific labels 41.5% → 68.9%. Learning and writing 32 past decisions takes about 2 s on an NVIDIA A100. Resolve-4B's original weights are kept.</sub>

## Paper

Mazin, M. *The Experience Updater: Models That Learn From Past Decisions.* Preprint, Zenodo, 2026. [doi:10.5281/zenodo.24841645](https://doi.org/10.5281/zenodo.24841645)

## Data

Results reported above are available in [`results/`](results/).

## Contact

For research collaboration or access, [get early access](https://thewariend.com/research/tinymind/resolve-4b/early-access).
