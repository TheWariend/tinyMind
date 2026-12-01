<div align="center">

# TinyMind

### Models that learn through experience

The research lab of [TheWariend](https://thewariend.com)

[![Website](https://img.shields.io/badge/Website-thewariend.com-111111?style=flat-square)](https://thewariend.com)
[![Model](https://img.shields.io/badge/Model-Resolve--4B-2f5d50?style=flat-square)](#resolve-4b)
[![Learning](https://img.shields.io/badge/Learns%20with-Experience%20Updater-b8741a?style=flat-square)](#how-it-learns-the-experience-updater)
[![Result](https://img.shields.io/badge/Unseen%20tasks-%2B2.86%20pp-3b6ea5?style=flat-square)](#results)
[![JevBench](https://img.shields.io/badge/JevBench-202%2F231-555555?style=flat-square)](#jevbench)

</div>

## Resolve-4B

**A model that changes its weights through experience.**

Models are trained once, then frozen. Everything they meet after that, every decision and every outcome, is lost to them. Resolve-4B keeps learning: as a workflow reports how its decisions turned out, those outcomes are written into its weights.

Give Resolve-4B a piece of evidence, a question, and the answers it may give. It returns a decision with a calibrated probability for each answer. It is post-trained from [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) and runs locally on a MacBook Air.

| | |
|---|---|
| Parameters | 4B |
| Input | Evidence, a question, allowed answers |
| Output | A decision, with a probability per answer |
| Learns from | Outcomes your workflow reports |

### JevBench

| Benchmark | Resolve-4B | Jev 1.13.0 | Qwen3.5-4B |
|---|---|---|---|
| [JevBench](https://github.com/fstandhartinger/jevbench/tree/fd54ea7dc02bbe29c6ac8f6e015a54cdcff26805/datasets/public), 231 public tasks | **202** | [200](https://github.com/fstandhartinger/jevbench/blob/609a664e81f46e03731600bd7bd9f1b7a61257c5/results/v1.2/jevbench-v1.2-per-task.json) | 185 |

On 2,359 held-out decisions, its stated probabilities match its observed accuracy to within 1.2 percentage points on average.

## How it learns: the Experience Updater

![Outcomes pass through the Experience Updater and a guard, and become weight changes in the top layers of Resolve-4B](figures/experience-updater.png)

The Experience Updater is a learned network that turns experience into weights. Given what Resolve-4B saw and how it turned out, it writes a change directly into the model's layers. The original weights are never overwritten. The updater has learned how to update the model.

- **Weights, not prompts.** Experience becomes a change to the model's own layers, computed in seconds. Nothing is added to the context.
- **Learned, not hand-designed.** The update rule is itself trained, end to end, on how much the adapted model improves, across many tasks, so it adapts Resolve-4B to tasks it has never seen.
- **Private, guarded, reversible.** Every adaptation belongs to one workflow, is bounded in size, and is kept only if it improves on the most recent outcomes. A reset restores the original model at once.

### Results

On 53 decision tasks held out from training by source dataset, a workflow reports 32 outcomes. The updater adapts Resolve-4B from the older 24 and keeps the adaptation only if it improves the newest 8.

| Reported outcomes | Resolve-4B | Resolve-4B, adapted | Change | 95% CI |
|---|---|---|---|---|
| All correct | 66.33% | 69.19% | **+2.86 pp** | [+1.14, +5.01] |
| 1 in 5 wrong | 66.33% | 68.67% | **+2.33 pp** | [+0.54, +4.45] |

<sub>53 unseen tasks · 64 questions per task · 4 training runs, all improved · 2 feedback draws per task · intervals resample tasks.</sub>

## Data

Results reported above are available in [`results/`](results/).

## Contact

For research collaboration or access, reach us through [thewariend.com](https://thewariend.com/research/tinymind/resolve-4b/book).
