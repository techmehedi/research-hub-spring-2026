# Fine-Tuning Experiments

This folder contains experiments related to fine-tuning large language models and evaluating their behavior after training.

The goal is not to maximize benchmark scores, but to:
- understand training stability
- study inference behavior
- document failures and limitations
- build reproducible pipelines

---

## Contents
- `unsloth_run.md`: Fine-tuning experiments using Unsloth
- `torchtune_run.md`: Fine-tuning experiments using TorchTune
- `eval.md`: Post-training evaluation and error analysis

---

## General Setup Notes
- Most experiments were run on Google Colab due to limited local GPU access.
- GPU memory constraints significantly influenced design choices.
- Evaluation is treated as part of training, not an afterthought.
