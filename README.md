<div align="center">

# Scribe

**A local model that rewrites any text in *your* writing style.**

Feed it your writing · it trains on your infrastructure · paste text, get your voice back

Built on [ray-unsloth](https://github.com/arjungoray/ray-unsloth) · runs on Modal L4 (~$0.50/train) or your own GPU · deploys to Ollama/llama.cpp

</div>

---

## What it does

```text
IN:  The deployment was completed on Friday evening. The new monitoring
     dashboard is now available to all engineering teams. Initial feedback
     indicates that response times have improved significantly. There are
     still two minor issues related to the notification system, which will
     be addressed in the next sprint.

OUT: The deployment wrapped Friday evening. New monitoring dashboard is live
     for all engineers. The hot path of metrics has visibly improved — two
     things still wrong with the notification system, which will go into the
     next sprint.
```

Same facts, your cadence. The model learns **style transfer**, not topic mimicry:
each of your passages is paraphrased into plain, neutral prose by the base model,
and the model trains on the inverse mapping — `rewrite(neutral) → your original`.
The identical prompt template serves at inference, so pasting arbitrary text *is*
the training task.

## Quickstart

```bash
pip install "scribe-voice @ git+https://github.com/arjungoray/scribe.git"

# 1. Point it at a folder of your writing (.txt/.md; 10-50k words is the sweet spot)
ray-unsloth --config configs/scribe-modal.yaml scribe pipeline ~/my-writing/

# 2. Paste anything
ray-unsloth --config configs/scribe-modal.yaml scribe rewrite \
  --text "The quarterly results were mixed, with revenue up and margins down."

# 3. Take it fully local
ray-unsloth --config configs/scribe-modal.yaml scribe export   # → GGUF + Ollama Modelfile
```

The pipeline: **ingest → style fingerprint → neutralization pairs → SFT →
rubric-scored GRPO → gated eval → export**, every stage recorded, resumable, and
visible in the ray-unsloth control plane (`ray-unsloth serve-ui`).

## How the style is measured

Your corpus gets a **style fingerprint** across framework-grounded feature groups —
stylometry, readability, register, tone, discourse, cognitive style — rendered as a
readable card:

```
Stylometry: leans on 'the'; lexically varied. Readability: dense prose (51 Flesch).
Register: active and agentive; contractions rare; states things directly.
Cognitive: starts many sentences as commands; sentence rhythm varies sharply.
```

RL then optimizes a six-term rubric: style classifier (adversarially refreshed each
round), fingerprint distance, **content preservation** (rewrites must keep the
source's meaning — hard override if they don't), fluency, length-ratio, and an
anti-copy tripwire. Every term is logged per-rollout; an eval gate between rounds
reverts any round that hurts held-out distinguishability.

## Privacy

Your corpus never leaves machines you control: a local GPU via `provider:
local-ray`, or your own Modal workspace. Every reward and judge model is
self-hosted. The deployed artifact is a local GGUF you can copy or delete.

## Honest limitations

- A 1.2B model embellishes small specifics ("a handful" → "a dozen"). Bigger
  corpus + the 4B preset tighten this.
- Reference numbers from the verified run (2.2k-word corpus, LFM2.5-1.2B, L4):
  content preservation 0.45, style distance 0.65 vs base 0.74, held-out AUC 0.99.
  A 10-50k word corpus is expected to do substantially better.

Apache 2.0.
