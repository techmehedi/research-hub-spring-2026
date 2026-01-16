# Progress Report — January 16, 2026

## Summary
This report documents my progress since the December meetings, focusing on execution rather than reading alone. The main emphasis has been on building and running full pipelines, encountering real system issues, and identifying next steps based on failures.

---

## Work Completed

### Fine-tuning and post-training
- Ran an end-to-end fine-tuning workflow using TorchTune on Colab.
- Encountered GPU out-of-memory issues during training and switched model from Llama 3.1 to Llama-3.2-3B-Instruct.
- Documented failure modes instead of treating them as setup problems.
- Began exploring Unsloth as an alternative fine-tuning framework.

### Reinforcement Learning
- Completed Unit 1 of the HuggingFace Deep RL course.
- Trained a PPO agent on LunarLander.
- Completed Bonus Unit 1. Introduction to Deep Reinforcement Learning with Huggy
- Uploaded trained artifacts to HuggingFace and GitHub.
- Gained hands-on experience with training, logging, and evaluation loops.

### Reading and synthesis
- Read and summarized JaxMARL and related MARL evaluation papers. Read YETI, Social Intelligence papers.
- Revised meeting notes from Dec 9, Dec 24, and Dec 30.
- Shifted focus from reading breadth to execution depth.

---

## Key Issues Encountered
- GPU memory limits in Colab during fine-tuning.
- Tradeoffs between model size, batch size, and training stability.
- Difficulty in evaluating results beyond simple metrics.

These issues reinforced the importance of efficiency, evaluation realism, and failure analysis.

---

## Current Focus
- Stabilizing one fine-tuning pipeline with proper evaluation.
- Starting hands-on experiments with JaxMARL environments.
- Designing evaluation metrics that capture failures, not just success.

---

## Next Steps
- Complete a successful Unsloth fine-tuning run.
- Add inference-time evaluation and error analysis.
- Begin JaxMARL replication experiments.
- Continue Huggface course with code 
- Produce a small but complete experimental report.

---

## Reflection
Progress has been slower than expected due to system-level issues, but this has been valuable. Running into real constraints clarified the gap between theoretical understanding and deployable systems.
