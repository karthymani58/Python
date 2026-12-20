# Data Analysis using NumPy and Pandas


Data analysis completed in **Google Colab**, covering core operations in **NumPy** (1D/2D arrays, vectorization, slicing) and **Pandas** (Series, DataFrames, filtering, grouping, and data manipulation).

---

## 📋 Overview

This notebook is divided into three sections:

1. **NumPy Array Operations**
   - Create and inspect a 1D array of Week 1 daily temperatures (°C).
   - Convert Celsius to Fahrenheit using vectorized math: $F = (C \times \frac{9}{5}) + 32$.
   - Compute summary statistics (`max`, `min`, `mean`).
   - Slice the first 3 days, weekend (last 2 days), and middle 3 days.
   - Build and inspect a 2D array combining Week 1 and Week 2 data, then slice individual weeks and weekends.

2. **Pandas Series**
   - Create a custom-indexed Series (`marks`) for student ranks (`Rank1` to `Rank5`).
   - Access elements using positional indexing, `.loc`, `.iloc`, and boolean masking (`marks > 90`).
   - Update values, drop the last rank entry, and compute CGPA (`marks / 10`).

3. **Pandas DataFrame**
   - Construct a `transactions` DataFrame with `TransactionID`, `ProductCategory`, `Region`, and `Amount`.
   - Explore the dataset (`head`, `tail`, `shape`, `columns`, `dtypes`).
   - Select specific columns, slice the last 3 columns, filter rows (`Region == 'North'` and `Amount > 200`), inspect value counts/unique values, and group by `Region` to compute the mean `Amount`.
   - Modify values, add a calculated `Discount` column (10%), drop row `TransactionID == 109`, and remove the `Discount` column.

---

## 🚀 How to Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/drive/1jEmbm7SQsikxjWCnQ4WoQG7yXUJSVhq2#scrollTo=nmId6Pn6bS3b).
2. Create a **New Notebook** (or upload your `.ipynb` file).
3. *(Optional)* Add a **Text cell** at the top of the notebook and paste this README content.
4. Paste the Python solution into **Code cells** (split by section if preferred).
5. Run all cells using **Runtime → Run all** (or `Ctrl + F9` / `Cmd + F9`).

> **Note:** `numpy` and `pandas` come pre-installed in Google Colab—no extra installation is required.

---

## 🛠️ Tech Stack

- **Python 3**
- **NumPy** (`import numpy as np`)
- **Pandas** (`import pandas as pd`)
- **Google Colab**
