# TorchTune Fine-Tuning Run

## Goal
Evaluate TorchTune as a fine-tuning framework and document real system constraints.

---

## Setup
- Platform: Google Colab
- Framework: TorchTune
- GPU: limited VRAM (Colab default)
- Dataset: small instruction dataset

---

## Failure Encountered
- Training failed due to GPU out-of-memory errors.
- Reducing batch size and model size partially helped but did not fully resolve the issue.

---

## What This Failure Taught Me
- TorchTune assumes more generous GPU resources.
- Framework choice strongly affects feasibility.
- System constraints shape research direction.

---

## Takeaway
This failure was not wasted effort. It directly informed:
- framework selection
- model size decisions
- evaluation of real deployment constraints

---

## Next Steps
- Revisit TorchTune with smaller models or paid GPU.
- Use Unsloth for near-term experiments.
- Keep TorchTune as a reference point for scalability limits.
