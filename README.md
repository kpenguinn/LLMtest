# Personal LLM Training Workspace

This workspace is for experimenting with a personal LLM. The most important
choice is whether the goal is educational training from scratch or a useful
personal assistant.

## Recommendation

Use the referenced project as a learning implementation:

<https://github.com/FareedKhan-dev/train-llm-from-scratch>

It is a good example for understanding tokenization, Transformer internals,
next-token pretraining, supervised fine-tuning, reward modeling, DPO/PPO/GRPO,
evaluation, and chat serving. It is not the most practical route to a capable
personal assistant unless you have substantial GPU compute and a large dataset.

For useful personal results, start with an existing open model and customize it:

1. Run a small quantized model locally for inference.
2. Add retrieval over personal documents for private knowledge.
3. Fine-tune with LoRA only if the model needs to learn a repeatable style,
   format, or narrow task behavior.
4. Train from scratch only for learning or for a very small domain model.

## Local Hardware Constraint

This machine is an Apple M4 MacBook Air with 16 GB unified memory. That is fine
for small experiments, smoke tests, tiny Transformer models, and local inference
with small quantized models. It is not appropriate for training a useful
billion-parameter LLM from scratch.

## Practical Tracks

### Track A: Learn from scratch

Use the reference repo outside this project or in a temporary `vendor/`
directory:

```bash
git clone https://github.com/FareedKhan-dev/train-llm-from-scratch.git vendor/train-llm-from-scratch
cd vendor/train-llm-from-scratch
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[all]"
```

Start with the repo's smoke configs before running any larger job. The goal is
to verify the full pipeline on tiny data before spending time or cloud GPU
budget.

### Track B: Build a useful personal model

For a private assistant, the recommended first architecture is:

```text
local quantized model + document index/RAG + optional LoRA fine-tune
```

This gets useful behavior much sooner than pretraining. It also lets the model
use personal files without needing to memorize them in model weights.

### Track C: Small custom model from scratch

If the requirement is truly "from scratch," target a small model first:

```text
10M-50M parameters -> personal/domain corpus -> next-token pretraining -> eval
```

Expected output quality will be toy-level at first. The value is control and
learning, not ChatGPT-level capability.

## Suggested Next Step

Decide which first milestone you want:

1. Run the reference repo smoke pipeline locally.
2. Set up a local model with retrieval over your own documents.
3. Build a tiny from-scratch Transformer directly in this repo.

For this machine, milestone 2 is the best path for a useful personal assistant;
milestone 1 is the best path for learning how LLM training works.

## Current Smoke Run

A 13.36M parameter pretraining smoke run has been completed using the reference
repo under `vendor/train-llm-from-scratch`.

Artifacts:

```text
.context/llm-smoke/data/train.h5
.context/llm-smoke/data/dev.h5
.context/llm-smoke/checkpoints/base_13m_smoke.pt
.context/llm-smoke/train.log
```

Run summary:

```text
Model parameters: 13,356,928 (~13M)
Device: mps
Train steps: 100
Batch/context: 4 sequences x 256 tokens
Initial loss: 11.0449
Step 50 eval loss: train 7.4509 / dev 7.4523
Step 80 train loss: 6.5451
Checkpoint size: 155 MB
```

The generated text is still rough because this was a tiny proof run on a tiny
repetitive corpus, but the training loop, loss reduction, checkpoint save, and
checkpoint load/generation path all work.

## TinyStories Run

The next 13.36M parameter run used a real TinyStories slice:

```text
.context/tinystories-13m/data/train.h5
.context/tinystories-13m/data/dev.h5
.context/tinystories-13m/checkpoints/base_13m_tinystories.pt
.context/tinystories-13m/train.log
.context/tinystories-13m/test_outputs_5000.txt
```

Prepared corpus:

```text
Train tokens: 5,000,000
Dev tokens: 500,000
```

Run summary:

```text
Model parameters: 13,356,928 (~13M)
Device: mps
Total train steps: 5,000
Batch/context: 4 sequences x 256 tokens
Initial loss: 11.0181
Step 200 eval loss: train 5.6110 / dev 5.5675
Best observed dev loss: 3.9806 at step 3,500
Final observed eval loss: train 4.0262 / dev 4.0159 at step 4,500
Checkpoint size: 155 MB
```

The final model generates TinyStories-like fragments with names, dialogue, and
simple story structure, but it is still a very small base model and remains
incoherent over longer generations.
