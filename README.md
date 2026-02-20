# YouTube Video Analysis — Arc Raiders Case Study

This repo contains an **exploratory analysis of 4 Arc Raiders gaming videos**, comparing **high- vs low-performing streams** to identify actionable patterns for creators.

---

## Overview

We analyze **4 videos** (2 high-performing, 2 low-performing) based on:

- Views, likes, comments, subscribers (lagging metrics)
- Description tags
- Audio patterns (variance, RMS)
- Retention / most-replayed spikes

We compute a **weighted performance score** using normalized lagging metrics:

$$\text{Performance} = \sum_{i=1}^{n} w_i \hat{M}_i$$

- $M_i$ = metric $i$ (views, likes, comments, subscribers)  
- $\hat{M}_i$ = min-max normalized value  
- $w_i$ = weight (sums to 1)  

Weights were chosen to reflect **relative importance of reach vs engagement**. This scoring provides **interpretability** and aligns with expected performance.

> With four videos, a model would overfit and add little insight. We optimized for **interpretability and actionable patterns**.

---

## Why No ML?

- Dataset is extremely small (4 videos).  
- Any model would likely **overfit** and provide little usable insight.  
- Focus is on **leading metrics and controllable signals**, so creators can improve **watchability and discoverability** during content creation.  
- Thumbnail quality strongly affects click-through rate but is excluded to avoid confounding watchability with discovery.

---

## Features Analyzed

1. **Description / Tag Analysis** — proxy for discoverability and visibility  
2. **Audio Analysis (variance & RMS)** — proxy for attention retention  
3. **Retention / Most-Replayed Spikes** — proxy for engagement in high-interest moments  

These signals are treated as **outcomes or context variables**, not causal drivers of watchability.

---

## Key Observations

- **Tags & Description:** High-performing videos include relevant tags (`arcraiders`, `reave`, `faide`). Low-performing videos have few or no tags.  
- **Audio Patterns:** Quieter, low-variance intros align with higher retention. Busy or loud intros correlate with low performance.  
- **Retention Spikes:** High-performing videos show spikes in replay/retention graphs, indicating engaging moments. Low-performing videos show flat or declining patterns.

---

## Limitations

- Extremely small sample (4 videos) — **patterns are exploratory, not generalizable**.  
- Did not consider **YouTube core metrics** like click-through rate or external promotion.  
- Audio and retention proxies are simple, first-minute approximations.  
- Insights are **actionable but not predictive** — intended for reasoning about content design.

---

## How to Run

1. Clone the repo  
2. Install Python 3 libraries:

```bash
pip install pandas numpy matplotlib seaborn librosa scipy
```

3. Run the notebook [./analytics.ipynb](`.ipynb`)
- Audio analysis uses first 60s of video audio files
- Retention spikes are estimated

4. Plots and performance scores will be generated automatically

---

## Takeaways for Creators

- Use **relevant tags** to increase discoverability.
- Keep intros **clean and quieter** to retain viewer attention.
- Introduce **engaging moments early** to boost retention.
- Focus on **leading, controllable signals** rather than trying to chase overall success metrics.
