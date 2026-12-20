# Social Media Algorithms Behind Excessive Scrolling: A Quality-First and Diversity-Aware Re-Ranking Framework

- **Author:** Rahul Vijay V (`212223040164`)
- **Academic Year:** 2023–2027 Batch | December 2026

> **Note:** This is the Review 2 documentation & results repository containing the project summary, evaluation tables, and generated output dashboards. The complete Python codebase and scripts will be pushed via VS Code in the next update.

## 1. Overview

Most social media feeds rank posts to maximize short-term clicks, likes, comments, shares, and watch time. Because sensational clickbait triggers fast reactions, engagement-driven ranking sidelines accurate, calm, and educational content.

This project introduces a **Quality-First and Diversity-Aware Re-Ranking Framework** that operates directly at the feed-assembly layer—shifting feeds toward informative, reliable, and topically balanced posts without relying on external screen-time nudges or app blockers.

## 2. Statement of the Problem

**Core Research Question:** *Can a quality-first re-ranking algorithm surface informative, varied content without forcing users off social media?*

- **Engagement Over-Optimization:** Short-term clicks, likes, and watch time disproportionately elevate sensational, low-value clickbait.
- **Filter Bubbles & Repetition:** Static ranking narrows topic variety and floods feeds with near-duplicate repost loops.
- **Self-Policing Burden:** Existing digital wellbeing tools act outside the feed instead of fixing how content is ranked.

## 3. Methodology

1. **Data Collection:** Gather a controlled 10-seed synthetic benchmark (500 posts/seed, 8 topics, 50 injected reposts) and the 2,000-post Kaggle viral dataset across four platforms.
2. **Preprocessing & Feature Scoring:** Clean missing fields, remove duplicate IDs, min–max normalize engagement signals to [0, 1], compute static scores (E<sub>i</sub>, Q<sub>i</sub>, I<sub>i</sub>, R<sub>i</sub>), and build the pairwise **TF-IDF cosine-similarity matrix** M[i, j].
3. **Baseline & Greedy Re-Ranking:** Evaluate Random, Engagement-Only (A), Eng.+MMR (&lambda; = 0.7), Quality-Only, and the proposed **Quality-First & Diversity-Aware Re-Ranker (B)** updating dynamic diversity (D<sub>i</sub>) and repetition penalty (P<sub>i</sub>) at every slot.
4. **Robustness & Human Validation:** Run component ablation (D = 0, P = 0), per-platform tests (Top-20), diversity-weight sensitivity sweep (w<sub>d</sub> = 0.00–0.40), personalized extension (+U<sub>i</sub>), and a blinded 3-rater human study (N = 60).
5. **Visualization:** Export comparative performance dashboards using matplotlib.

## 4. Scoring Formulas

- **Engagement-Only Baseline:**  
  <b>E<sub>i</sub> = 0.35 &middot; likes<sub>norm</sub> + 0.25 &middot; comments<sub>norm</sub> + 0.25 &middot; shares<sub>norm</sub> + 0.15 &middot; watch<sub>norm</sub></b>

- **Proposed Quality-First & Diversity-Aware Score:**  
  <b>S<sub>i</sub> = 0.40 &middot; Q<sub>i</sub> + 0.25 &middot; I<sub>i</sub> + 0.20 &middot; D<sub>i</sub> + 0.15 &middot; R<sub>i</sub> &minus; 0.20 &middot; P<sub>i</sub></b>

- **Personalized Extension (+User Interest):**  
  <b>S<sub>i</sub><sup>ext</sup> = 0.35 &middot; Q<sub>i</sub> + 0.20 &middot; I<sub>i</sub> + 0.15 &middot; D<sub>i</sub> + 0.15 &middot; R<sub>i</sub> + 0.15 &middot; U<sub>i</sub> &minus; 0.20 &middot; P<sub>i</sub></b>

- **Dynamic Diversity Bonus & Repetition Penalty:**  
  <b>D<sub>i</sub> = 1 / (1 + count(topic<sub>i</sub>))</b> &nbsp;&nbsp;|&nbsp;&nbsp; <b>P<sub>i</sub> = max<sub>j &isin; F<sub>t&minus;1</sub></sub> M[i, j]</b>

- **Engagement + MMR Baseline (&lambda; = 0.7):**  
  <b>MMR(i) = &lambda;E<sub>i</sub> &minus; (1 &minus; &lambda;) &middot; max<sub>j &isin; F<sub>t&minus;1</sub></sub> M[i, j]</b>

## 5. Datasets

1. **Controlled Synthetic Suite:** 500 posts/seed &times; 10 random seeds (0..9), 8 topics (Technology, Science, Health, Education, Finance, Entertainment, Lifestyle, Sports), 35% clickbait / 35% informative / 30% balanced + 50 injected near-duplicate reposts per seed.
2. **Real-World Kaggle Dataset:** 2,000 viral posts across 6 topics and 4 platforms — Instagram (539), TikTok (477), X (485), and YouTube Shorts (499).  
   Source: [Social Media Viral Content & Engagement Metrics (Kaggle)](https://www.kaggle.com/datasets/aliiihussain/social-media-viral-content-and-engagement-metrics)

## 6. Key Results & Output Dashboards

### Summary Table (Top-30 Feeds)

| Metric | Synthetic (A: Eng.) | Synthetic (B: Re-Rank) | Kaggle (A: Eng.) | Kaggle (B: Re-Rank) |
| --- | :---: | :---: | :---: | :---: |
| **Mean Quality (Q<sub>i</sub>)** | 0.2737 | **0.9262 (+238%)** | 0.5013 | **0.9334 (+86.2%)** |
| **Informative Share (I<sub>i</sub>)** | 0.0000 | **0.9933** | 0.0333 | **0.7333** |
| **Mean Engagement (E<sub>i</sub>)** | 0.7394 | **0.1088 (&minus;85.3%)** | 0.7473 | **0.3700 (&minus;50.5%)** |
| **Topic Entropy (H)** | 0.9376 | **0.9840** | 0.9270 | **0.9714** |
| **Repetition Rate** | 0.1167 | **0.0500** | 0.0333 | 0.1667 |

### Benchmark Comparison (Synthetic & Kaggle, Top-30)
<table><tr><td><img src="Output%201.png" alt="Benchmark Comparison Dashboard" width="100%"></td></tr></table>

### Per-Platform Evaluation (Instagram, TikTok, X & YouTube Shorts, Top-20)
<table><tr><td><img src="Output%202.png" alt="Per-Platform Evaluation Dashboard" width="100%"></td></tr></table>

### Sensitivity Sweep & Component Ablation Study
<table><tr><td><img src="Output%203.png" alt="Sensitivity Sweep and Ablation Study Dashboard" width="100%"></td></tr></table>

### Blinded Human Evaluation (N = 60, 3 CS Student Raters, 1–5 Scale)
<table><tr><td><img src="Output%204.png" alt="Blinded Human Evaluation Dashboard" width="100%"></td></tr></table>

- **Re-Ranking (B):** 3.3556 &plusmn; 0.3602 vs. **Engagement (A):** 2.3111 &plusmn; 0.7108
- **Gain:** +1.0444 (95% CI [0.7556, 1.3222], Mann–Whitney U = 812.0, p = 5.39 &times; 10<sup>&minus;8</sup>)
- **Perceived Informative Share (&ge; 3.5 / 5.0):** 6.7% &rarr; 46.7% (**7&times; higher**)
- **Inter-Rater Agreement:** Krippendorff’s &alpha; = 0.5255
- **Pooled Correlations:** I<sub>i</sub> (r = 0.8602, &rho; = 0.8846), Q<sub>i</sub> (r = 0.7874, &rho; = 0.7202), E<sub>i</sub> (r = &minus;0.6136)

## 7. Environment & Repository Contents

- **OS:** Windows 11 | **Python:** 3.12.10 | **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`
- `Output 1.png` — Benchmark Comparison Dashboard (Top-30)
- `Output 2.png` — Per-Platform Evaluation Dashboard (Top-20)
- `Output 3.png` — Diversity-Weight Sensitivity Sweep & Ablation Dashboard
- `Output 4.png` — Blinded Human Evaluation & Correlation Dashboard
- `requirements.txt` — Python package dependencies
- *(Full modular Python source code & benchmark scripts coming via VS Code push)*

## 8. Future Work

- **Semantic Embeddings:** Replace metadata-only proxies and TF-IDF with transformer embeddings (e.g., **SBERT**) to catch paraphrased duplicates and evaluate raw post text directly.
- **Multimodal Content Scoring:** Extend quality and informativeness estimation to images, short-form videos, and audio cues.
- **Adaptive Personalization:** Add user-controllable sliders balancing relevance (U<sub>i</sub>), quality (Q<sub>i</sub>), and diversity (D<sub>i</sub>) alongside session-fatigue cues.
- **Live User Trials:** Validate real-world reductions in passive scrolling time and user satisfaction through multi-session controlled trials and A/B experiments.


## 9. Conclusion

This work demonstrates that tackling clickbait and repetitive scrolling directly at the ranking layer substantially improves feed quality and topical balance. Replacing engagement-only sorting with a composite quality-first, diversity-aware greedy Top-K objective lifts mean quality by **+238%** (synthetic) and **+86.2%** (Kaggle), raises informative share from **0.0% to 99.3%** (synthetic) and **3.3% to 73.3%** (Kaggle), and cuts engagement reliance by **85.3%** and **50.5%**, respectively. Blinded human evaluation (N = 60) independently confirms these gains, rating the re-ranked feed **+1.0444 points higher** on a 1–5 scale with statistically significant separation (p = 5.39 &times; 10<sup>&minus;8</sup>).
