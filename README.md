# 🔬 LLM Bias Evaluation Framework

> *A rigorous, model-agnostic pipeline for measuring and mitigating bias in LLM-as-a-Judge evaluation systems*

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Models](https://img.shields.io/badge/Models-Ollama%20%7C%20OpenAI%20%7C%20Gemini%20%7C%20Groq-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## What This Is

Most people use LLMs as judges and trust the scores. This project shows you why you shouldn't — and what to do instead.

This framework systematically **finds, measures, and mitigates** four known biases in LLM-based evaluation:

| Bias | What It Means | What We Found |
|------|--------------|---------------|
| **Verbosity Bias** | Judge rewards longer answers | Prompt A (464 words) beats B (346 words) in pairwise despite B scoring higher on rubric |
| **Score Inflation** | Judge defaults to high scores | Raw judge gives 4.9/5 to everything — calibration spreads scores across 1-5 |
| **Position Bias** | Judge prefers whichever answer comes first | 60% of close pairwise comparisons flip when order is swapped |
| **Method Disagreement** | Different eval methods give opposite conclusions | Rubric scoring and pairwise comparison agree only 28% of the time |

These are not theoretical — **we found all four in a live pipeline**, documented every result, and built mitigations for each.

---

## Key Results

```
📊 Structured prompt catches 72% of known issues vs 55% for basic prompt
📊 Rubric scores: Structured (4.53) vs Basic (3.75) — 21% higher
📊 Pairwise agreement with rubric: 28% — opposite conclusions from same judge
📊 Position bias flip rate: 60% in close comparisons
📊 Judge variance triples from T=0.3 to T=1.0
📊 Calibration reduces variance by 21% without forcing score distributions
```

---

## What's Inside

```
llm-bias-evaluation/
├── 📓 notebook/llm_bias_evaluation.ipynb   ← Full pipeline (run in Colab or Jupyter)
├── 📊 data/peer_review_dataset.json         ← 18 synthetic papers, 4 quality tiers
├── 💾 cache/                                ← Pre-computed results (run without API key)
├── 📑 slides/llm_bias_evaluation_slides.pptx
├── 📄 docs/
│   ├── presenter_guide.docx                 ← Cell-by-cell explanation for instructors
│   ├── framework_comparison.md              ← Eval landscape: HELM vs RAGAS vs LLM-as-Judge
│   └── references.md                        ← All citations with links
└── 📈 results/sample_outputs.md             ← Key findings with charts
```

---

## The Evaluation Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Section 0: Setup      →   Model-agnostic config (swap in 1 line)  │
│  Section 2: Dataset    →   18 papers × 4 quality tiers             │
│  Section 3: Generate   →   Prompt A (basic) vs Prompt B (structured)│
│                                         │                           │
│              ┌──────────────────────────┘                           │
│              ▼                                                       │
│  Section 4: Reference-Based  →  ROUGE-L + keyword coverage         │
│  Section 5: Rubric Scoring   →  LLM-as-Judge + calibration         │
│  Section 6: Pairwise         →  Head-to-head comparison            │
│  Section 7: Robustness       →  Prompt sensitivity + position bias  │
│              │                                                       │
│              ▼                                                       │
│  Section 8: Cross-Method Comparison  →  Do methods agree? (28%)    │
│  Section 9: Bring Your Own Task      →  Reusable template          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Quick Start

### Option 1: Run with pre-computed results (no API key needed)

```bash
git clone https://github.com/MayankBhalerao/llm-bias-evaluation.git
cd llm-bias-evaluation
pip install -r requirements.txt
# Open notebook/llm_bias_evaluation.ipynb
# Make sure USE_CACHED = True (default)
# Run all cells
```

### Option 2: Run live with your own API key

```bash
# In notebook cell 0.2, set:
OLLAMA_API_KEY = "your_key_here"   # Get free key at ollama.com
USE_CACHED = False
# Run all cells — takes ~15 minutes
```

### Option 3: Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MayankBhalerao/llm-bias-evaluation/blob/main/notebook/llm_bias_evaluation.ipynb)

---

## Models Used

| Role | Model | Provider | Why |
|------|-------|----------|-----|
| **Generator** | `gpt-oss:20b` | Ollama Cloud (OpenAI open-weight) | Generates peer reviews |
| **Judge** | `glm-5` | Ollama Cloud (Zhipu AI) | Different model family = avoids self-evaluation bias |

Using different model families for generation vs judging is a deliberate design choice — it avoids the self-preference bias documented in [Panickssery et al., 2024](https://arxiv.org/abs/2404.13076).

**Supported providers:** Ollama Cloud · OpenAI · Gemini · Groq — swap with one config change.

---

## The Evaluation Task: Peer Review Assistant

We evaluate an LLM acting as an academic peer reviewer. This task is ideal for studying bias because:

- There is **no single correct review** — multiple valid reviews exist
- Quality is **multidimensional** (correctness, insight, completeness, constructiveness)
- The task is **subjective** — making reference-based metrics brittle
- It is a **real problem** — AI-assisted peer review is actively deployed

We use 18 synthetic paper abstracts across four quality tiers (strong, borderline, weak, flawed-but-interesting), each with documented known issues as ground truth.

---

## Evaluation Patterns

### Pattern 1: Reference-Based (Section 4)
ROUGE-L scores + keyword coverage. Establishes baseline and demonstrates why lexical overlap metrics fail for subjective tasks.

### Pattern 2: Rubric-Based Scoring (Section 5)
LLM-as-Judge with a 4-criteria rubric (correctness, insightfulness, completeness, constructiveness). Each criterion has concrete, countable anchors at all 5 levels. Includes:
- Uncalibrated vs calibrated judge comparison
- Temperature sensitivity analysis (T=0.3 / 0.7 / 1.0)
- Variance measurement across 3 independent runs

### Pattern 3: Pairwise Comparison (Section 6)
Direct head-to-head comparison. Reveals that rubric scoring and pairwise comparison reach opposite conclusions 72% of the time — a core finding motivating multi-method evaluation.

### Pattern 4: Robustness Testing (Section 7)
- **Prompt sensitivity:** Do paraphrased prompts change scores? (Low sensitivity — good)
- **Position bias:** Does swapping order change the winner? (60% flip rate — significant concern)

---

## Research Foundations

This project is grounded in recent evaluation research:

1. **Zheng et al. (NeurIPS 2023)** — LLM judges achieve ~80% agreement with humans, but the remaining 20% includes systematic biases. [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html)

2. **Wang et al. (ACL 2024)** — Position bias can flip evaluation outcomes; order of presentation systematically affects LLM judges. [Paper](https://aclanthology.org/2024.acl-long.511/)

3. **Sainz et al. (EMNLP 2023)** — Benchmark contamination is endemic; custom evaluation on new data is increasingly necessary. [Paper](https://aclanthology.org/2023.findings-emnlp.722/)

4. **Panickssery et al. (NeurIPS 2024)** — LLMs recognize and favor their own outputs, motivating cross-model judging. [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/7f1f0218e45f5414c79c0679633e47bc-Abstract-Conference.html)

---

## Who This Is For

- **Researchers** building custom evaluation pipelines for NLP/LLM tasks
- **Engineers** deploying LLM-as-Judge in production who need to understand reliability
- **PhD students** learning evaluation methodology beyond accuracy metrics
- **Anyone** who has used an LLM to evaluate text and wondered if they should trust the scores

---

## Bring Your Own Task

Section 9 of the notebook includes a reusable template:

```python
# Plug in your own dataset, rubric, and models
my_samples = [{"input": "...", "known_issues": [...]}]
my_rubric = {"criterion_1": {"description": "...", "scale": {5: "...", 1: "..."}}}
outputs = [call_generator(format_prompt(s)) for s in my_samples]
scores = [call_judge(build_judge_prompt(s, o, my_rubric)) for s, o in zip(my_samples, outputs)]
```

---

## Citation

If you use this work, please cite:

```bibtex
@misc{bhalerao2025llmbias,
  author = {Bhalerao, Mayank},
  title  = {LLM Bias Evaluation Framework},
  year   = {2025},
  url    = {https://github.com/MayankBhalerao/llm-bias-evaluation}
}
```

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

*Built as part of a PhD-level workshop on LLM evaluation methodology.*
*Questions or feedback: open an issue or reach out on [LinkedIn](https://linkedin.com/in/MayankBhalerao).*
