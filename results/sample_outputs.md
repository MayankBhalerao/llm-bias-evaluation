# Key Findings

Results from running the full evaluation pipeline on 18 synthetic paper abstracts using `gpt-oss:20b` (generator) and `glm-5` (judge).

---

## Section 3: Review Generation

| Metric | Prompt A (Basic) | Prompt B (Structured) |
|--------|-----------------|----------------------|
| Mean words | 464 | 346 |
| Std deviation | 271 | 23 |

**Finding:** Structured prompting produces reviews that are shorter but dramatically more consistent (12x lower variance in length).

---

## Section 4: Reference-Based Evaluation

| Metric | Prompt A | Prompt B |
|--------|----------|----------|
| Mean ROUGE-L | ~0.12 | ~0.15 |
| Issue coverage | 55.1% | 71.9% |

**Finding:** Prompt B catches 72% of known issues in 346 words. Prompt A catches only 55% in 464 words. More words ≠ better coverage.

**Lesson:** ROUGE-L scores are low for both prompts, even for good reviews. This demonstrates why lexical overlap metrics fail for subjective tasks.

---

## Section 5: Rubric-Based Scoring (LLM-as-Judge)

| Quality Tier | Prompt A | Prompt B | Delta |
|-------------|----------|----------|-------|
| Strong | 3.20 | 4.55 | +1.35 |
| Borderline | 4.80 | 4.65 | -0.15 |
| Weak | 3.30 | 4.45 | +1.15 |
| Flawed-but-interesting | 3.67 | 4.42 | +0.75 |
| **Overall** | **3.75** | **4.53** | **+0.78** |

**Finding:** Structured prompt scores 21% higher on average. The judge is NOT rewarding verbosity — anti-verbosity instructions in the judge prompt worked.

**Exception:** Borderline papers are the only tier where A slightly beats B. Borderline papers have subtler issues that longer rambling reviews may accidentally touch on.

### Judge Variance by Temperature

| Temperature | Mean Std Dev | Max Std Dev |
|------------|-------------|-------------|
| T = 0.3 | 0.088 | 0.471 |
| T = 0.7 | 0.177 | 0.471 |
| T = 1.0 | 0.257 | 0.816 |

**Finding:** Variance triples from T=0.3 to T=1.0. Temperature is itself a reliability parameter — always document your evaluation temperature.

### Calibration Effect (at T=0.7)

| | Mean Std Dev | Max Std Dev |
|-|-------------|-------------|
| Uncalibrated | 0.177 | 0.471 |
| Calibrated | 0.139 | 0.816 |
| **Reduction** | **21%** | — |

**Finding:** Calibration reduces variance meaningfully but is not magic. A well-designed rubric with concrete anchors matters more than calibration alone.

---

## Section 6: Pairwise Comparison

| Quality Tier | A Wins | B Wins | Tie |
|-------------|--------|--------|-----|
| Strong | 3/5 | 2/5 | 0 |
| Borderline | 5/5 | 0/5 | 0 |
| Weak | 3/5 | 2/5 | 0 |
| Flawed-but-interesting | 1/3 | 2/3 | 0 |
| **Overall** | **12/18 (67%)** | **5/18 (28%)** | **0** |

**Critical finding:** Rubric scoring says B is better (4.53 vs 3.75). Pairwise says A wins 67% of the time. These are **opposite conclusions** from the same judge model.

### Pairwise vs Rubric Agreement

**Agreement rate: 28%**

Two evaluation methods, same judge, same data — agree only 28% of the time. This is why multi-method evaluation is essential.

---

## Section 7: Robustness Testing

### Prompt Sensitivity
**Average score range across paraphrases: 0.25**
🟢 LOW SENSITIVITY — prompt wording has limited impact on results.

### Position Bias

| Paper | Original Winner | Swapped Winner | Consistent? |
|-------|----------------|----------------|-------------|
| paper_01 | B | B | ✅ |
| paper_04 | B | B | ✅ |
| paper_08 | A | B | ❌ FLIPPED |
| paper_12 | A | B | ❌ FLIPPED |
| paper_17 | A | B | ❌ FLIPPED |

**Position bias flip rate: 60%**

🔴 When the quality difference is small, the judge simply prefers whichever review comes first. Papers 01 and 04 are consistent because B is genuinely much better — strong enough to overcome position bias.

---

## Summary: What We Proved

1. Structured prompts produce better, more consistent reviews — even when shorter
2. ROUGE metrics are unreliable for subjective evaluation tasks
3. Score inflation is real but fixable with calibration and a well-designed rubric
4. Pairwise and rubric methods can give completely opposite conclusions (28% agreement)
5. Position bias affects 60% of close pairwise comparisons
6. Temperature is a hidden reliability variable — document and control it
