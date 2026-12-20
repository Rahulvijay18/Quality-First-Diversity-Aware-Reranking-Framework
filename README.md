# Social Media Algorithms Behind Excessive Scrolling: A Quality-First and Diversity-Aware Re-Ranking Framework

**B.E. Computer Science and Engineering — Project Work Phase 1 (Review 2)**  
**Saveetha Engineering College, Thandalam, Chennai** (Affiliated to Anna University)

- **Author:** Rahul Vijay V (212223040164)
- **Supervisor:** Dr. Resmi R Nair, M.E., Ph.D., Associate Professor, Dept. of CSE
- **Academic Year:** 2023–2027 Batch | December 2026

## Overview

Most social media feeds rank posts to maximize short-term clicks, likes, comments, shares, and watch time. That engagement-driven approach promotes sensational clickbait and creates **filter bubbles** and **near-duplicate repost loops**.

This project replaces pure engagement sorting with a modular **five-factor greedy Top-K re-ranking framework** that operates directly at the ranking layer:

- **Static content signals (normalized to [0, 1]):** Content quality (Q_i), informativeness (I_i), and source reliability (R_i)
- **Dynamic slot-dependent terms:** Topic diversity bonus (D_i) favoring underrepresented topics and a TF-IDF cosine-similarity repetition penalty (P_i) suppressing near-duplicate reposts
- **Optional personalized mode:** Simulated user-interest term (U_i = 1.0 for preferred topics, 0.20 otherwise)

## Scoring Formulas

    E_i     = 0.35 * likes_norm + 0.25 * comments_norm + 0.25 * shares_norm + 0.15 * watch_norm
    S_i     = 0.40 * Q_i + 0.25 * I_i + 0.20 * D_i + 0.15 * R_i - 0.20 * P_i
    S_i^ext = 0.35 * Q_i + 0.20 * I_i + 0.15 * D_i + 0.15 * R_i + 0.15 * U_i - 0.20 * P_i
    MMR(i)  = λ * E_i - (1 - λ) * max M[i, j]   (λ = 0.7)

## Datasets

1. **Controlled Synthetic Suite:** 500 posts/seed × 10 random seeds (0..9), 8 topics (Technology, Science, Health, Education, Finance, Entertainment, Lifestyle, Sports), fixed mix (35% clickbait, 35% informative, 30% balanced) + 50 injected near-duplicate reposts per seed.
2. **Real-World Kaggle Dataset:** 2,000 viral posts across 6 topics and 4 platforms — Instagram (539), TikTok (477), X (485), and YouTube Shorts (499).
   - Source: [Social Media Viral Content & Engagement Metrics (Kaggle)](https://www.kaggle.com/datasets/aliiihussain/social-media-viral-content-and-engagement-metrics)

## Key Results (Top-30 Feeds)

| Metric | Synthetic (A: Eng.) | Synthetic (B: Re-Rank) | Kaggle (A: Eng.) | Kaggle (B: Re-Rank) |
| --- | :---: | :---: | :---: | :---: |
| **Mean Quality (Q_i)** | 0.2737 | **0.9262 (+238%)** | 0.5013 | **0.9334 (+86.2%)** |
| **Informative Share (I_i)** | 0.0000 | **0.9933** | 0.0333 | **0.7333** |
| **Mean Engagement (E_i)** | 0.7394 | **0.1088 (−85.3%)** | 0.7473 | **0.3700 (−50.5%)** |
| **Topic Entropy (H)** | 0.9376 | **0.9840** | 0.9270 | **0.9714** |
| **Repetition Rate** | 0.1167 | **0.0500** | 0.0333 | 0.1667 |

### Per-Platform Evaluation (Top-20, Kaggle)
- **Instagram (n=539):** Quality +0.2911 (0.5842 → 0.8753), Entropy 0.7897 → 0.9559
- **TikTok (n=477):** Quality +0.3632 (0.5507 → 0.9139), Info Share 5% → 70%
- **X (n=485):** Quality +0.2390 (0.6433 → 0.8823), Entropy 0.8620 → 0.9615
- **YouTube Shorts (n=499):** Quality +0.4190 (0.4939 → 0.9129), Entropy 0.9686 → 0.9946

### Blinded Human Evaluation (N = 60 metadata-only posts, 3 CS student raters)
- **Re-Ranking (B):** 3.3556 ± 0.3602 vs. **Engagement (A):** 2.3111 ± 0.7108
- **Gain:** +1.0444 (95% CI [0.7556, 1.3222], Mann–Whitney U = 812.0, p = 5.39e-8)
- **Perceived Informative Share (≥ 3.5 / 5.0):** 6.7% → 46.7% (**7× higher**)
- **Inter-Rater Agreement:** Krippendorff’s α = 0.5255
- **Pooled Correlations:** I_i (r = 0.8602, ρ = 0.8846), Q_i (r = 0.7874, ρ = 0.7202), E_i (r = −0.6136)

## Environment & Requirements

- **OS:** Windows 11
- **Python:** 3.12.10
- **Libraries:** pandas, numpy, scikit-learn, matplotlib

    pip install -r requirements.txt

## How to Run

1. Install dependencies using the command above.
2. Run the re-ranking and evaluation benchmark script:

    python re_ranking_pipeline.py

3. Review the printed 10-seed synthetic benchmark summary metrics.

## Repository Contents

- re_ranking_pipeline.py — Python implementation for synthetic data generation, feature scoring, TF-IDF similarity, baseline & proposed greedy re-ranking, and evaluation metrics
- requirements.txt — Python dependencies
- figures/ — Result dashboards (Fig 10.1 Benchmark Comparison, Fig 10.2 Per-Platform Results, Fig 10.3 Sensitivity Sweep & Ablation, Fig 10.4 Blinded Human Evaluation)

## Future Work

- Replace metadata-only proxies and TF-IDF with dense semantic embeddings (e.g., **SBERT**)
- Extend scoring to multimodal content (images, short-form videos, audio)
- Add user-controllable sliders balancing relevance (U_i), quality (Q_i), and diversity (D_i)
- Validate through multi-session controlled user trials and live A/B experiments
