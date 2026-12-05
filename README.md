# Task 5: Operation Blackout — Decoding the Hidden Message

## Overview
This repository contains my solution for **Operation Blackout**, where an encoded 1D NumPy array is inspected, reshaped into a square matrix, transformed, and visualized using Matplotlib to uncover the hidden pixel pattern.

## Methodology & Transformations
1. **Data Inspection (`np.load`, `.shape`, `.size`)**:
   - Loaded `operation_blackout_encoded (1).npy` and verified that it contains **144 binary values** (`0` and `1`) in a flat 1D shape `(144,)`.
2. **Reshaping into a Square Matrix (`.reshape((12, 12))`)**:
   - Since $12 \times 12 = 144$, reshaped the 1D array into a **12 × 12** 2D square matrix.
3. **Matrix Transformations (`.T` and `[::-1]`)**:
   - Experimented with **negative-step slicing (`[::-1]`)** to test vertical (`grid[::-1, :]`) and horizontal (`grid[:, ::-1]`) flips.
   - Applied **transpose (`grid.T`)** to swap rows and columns, standing the pixel pattern upright.
4. **Visualization (`plt.imshow`)**:
   - Rendered the transformed matrices in grayscale (`cmap='gray'`) using Matplotlib to reveal the decoded visual pattern.

## Decoded Output
![Decoded Output](operation_blackout_decoded.png)

## Files in This Repository
- `Untitled0.ipynb` — Jupyter Notebook with all code steps and visual outputs.
- `operation_blackout_encoded (1).npy` — Original encoded 144-element NumPy dataset.
- `operation_blackout_decoded.png` — Comparison visualization of the reshaped, transposed, and flipped matrices.
