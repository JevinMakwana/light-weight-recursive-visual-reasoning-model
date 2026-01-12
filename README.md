# Lightweight Recursive Visual Counting Model

This project explores a simple idea for **counting objects in images** using a **recursive approach**, instead of relying only on a single large CNN.
in other words, **lightweight recursive visual reasoning model** inspired by **Tiny Recursive Models (TRM)**. The project explores how **structured scene decomposition and parameter reuse** can outperform a flat convolutional baseline for visual counting tasks, while keeping the model compact.


The main goal is to compare:
- a **normal CNN** that looks at the full image at once, and
- a **recursive model** that breaks the image into parts, counts locally, and adds the results.

Even with a very small model, the recursive approach works surprisingly well.

---

## What is the idea?

Instead of asking:
> “How many objects are in this image?”

We ask:
> “How many objects are in each part of the image?”

The image is split into **four quadrants**, the same small model is applied to each quadrant, and the predictions are **added together** to get the final count.

This makes the model easier to understand and reduces the need for a large network.

---

## Models Used

### 1. Baseline CNN
- A regular CNN that looks at the **whole image**
- Directly predicts the exact object count (`0–5`)
- No splitting or recursion

### 2. Recursive Model
- Splits the image into **four parts**
- Uses the **same small CNN** for each part
- Each part predicts `0`, `1`, or `2+` objects
- Final count is obtained by summing local predictions

---

## Dataset

- Synthetic dataset generated using code
- Image size: `64 × 64`
- Objects are small square blocks
- Number of objects per image: `0–5`
- Patch-level labels are computed directly from pixels

Since the data is synthetic, everything is fully controlled and easy to debug.

---

## Results

### Comparison Between Models

| Model | MAE | Accuracy (±1) |
|------|-----|---------------|
| Baseline CNN | ~2.09 | ~43% |
| Recursive Model | ~**0.41** | ~**95%** |

### What this means

- The normal CNN struggles to count correctly, even though it has more parameters.
- The recursive model gives much better results by **breaking the problem into smaller pieces**.
- Being off by at most one object happens in ~**95% of test images** for the recursive model.

---

## Why this is interesting

- Shows that **structure can matter more than model size**
- Recursive reasoning helps with counting tasks
- Easier to understand compared to a large CNN
- Good starting point for more complex visual reasoning problems

---

## Tools Used

- Python
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

---
