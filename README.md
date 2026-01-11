# Lightweight Recursive Visual Reasoning Model (TRM-style)

This small repository presents a **lightweight recursive visual reasoning model** inspired by **Tiny Recursive Models (TRM)**. The project explores how **structured scene decomposition and parameter reuse** can outperform flat convolutional baselines for visual counting tasks, while keeping the model compact and interpretable.

Instead of relying on large networks, the model recursively decomposes an image into spatial quadrants and applies the **same small neural network** to each region, aggregating local predictions to form a global count.

---

## Motivation

Visual counting is a task that requires **global reasoning** rather than purely local pattern recognition. Standard CNNs struggle with this when objects overlap or vary spatially.

This project investigates the hypothesis that:
> **Recursive structure and parameter sharing can enable effective visual reasoning without large models.**

This aligns with the philosophy behind **Tiny Recursive Models**, where *structure replaces scale*.

---

## Method Overview

### Key Ideas
- **Hierarchical scene decomposition**: Images are split into spatial quadrants.
- **Parameter reuse**: The same compact CNN is applied to all regions.
- **Recursive aggregation**: Local predictions are summed to produce the global count.
- **Aligned supervision**: Patch-level labels are derived directly from pixel-level ground truth.

### Model Design
- A lightweight CNN predicts object counts for each quadrant.
- Predictions are aggregated in a single-level recursive manner.
- The approach avoids over-parameterization while retaining reasoning capability.

---

## Dataset

- **Synthetic visual counting dataset**
- Images of size `64×64`
- Objects represented as small square blobs
- Ground truth counts range from 1 to 5
- Dataset is generated programmatically for full control and interpretability

---

## Results

| Metric | Value |
|------|------|
| Mean Absolute Error (MAE) | **0.38** |
| Accuracy within ±1 | **97%** |

These results demonstrate that a **recursive, structured model** can achieve strong performance using significantly fewer parameters than flat CNN baselines.

---

## Why This Matters

- Shows how **recursive reasoning** improves counting performance
- Demonstrates the importance of **matching training supervision with inference structure**
- Provides a clean, interpretable example of **TRM-style modeling**
- Serves as a foundation for extending recursive models to more complex visual reasoning tasks

---

## Tech Stack

- Python
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

---
<!--
## Project Status

✅ Completed  
This project is intended as a **research-oriented mini-project** and a proof-of-concept exploration of lightweight recursive visual reasoning.

---
-->
## Future Work

- Extend recursion depth adaptively
- Apply the model to compositional reasoning tasks
- Evaluate on structured benchmarks such as CLEVR
- Explore integration with vision-language models

---
<!--
## Author

**Jevin Makwana**  
M.Tech (Computational & Data Science)  
Indian Institute of Science (IISc), Bangalore

---
-->

<!--
## Acknowledgements

This work is inspired by the ideas behind **Tiny Recursive Models (TRM)** and ongoing research in efficient and structured visual reasoning.
-->
