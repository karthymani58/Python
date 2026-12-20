# Survey Feedback Analyzer

Python project built in **Google Colab** that analyzes textual survey feedback using only **pure Python fundamentals**—no external libraries required.

## 📌 Overview

This notebook manages survey entries in a dictionary of lists, allows users to add new feedback interactively, cleans raw text data, and extracts basic insights such as word frequency, average ratings, longest comments, and unique vocabulary.

## ✨ Features

1. **Preloaded Data:** Starts with 10 sample survey entries (`S_No`, `Name`, `Feedback`, and `Rating`).
2. **Interactive Input:** Lets users add any number of new feedback entries via Colab input boxes, with auto-incrementing serial numbers starting from `11`.
3. **Text Cleaning:**
   * Converts all text to lowercase.
   * Removes punctuation (`.`, `,`, `!`, `?`).
   * Collapses multiple spaces into a single space and trims leading/trailing whitespace.
4. **Word Count Insights:** Includes a custom `count_word_in_feedbacks(word)` function to count how many feedbacks contain specific keywords (`"good"`, `"poor"`, `"excellent"`).
5. **Final Summary & Insights:**
   * Displays the cleaned dataset.
   * Calculates the average rating.
   * Finds the feedback with the highest word count.
   * Lists all unique words across every comment.
   * *(Optional)* Sorts and displays all entries by rating from highest to lowest using `zip()` and `sorted()`.

## 🛠️ Requirements

* A Google account (to access Google Colab)
* Python 3.x (pre-installed in Google Colab)
* No external libraries or installations needed.

## 🚀 How to Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/drive/1vYldVJsuc1VhGmynSAIJODNR6xogvUwk).
2. Upload the `.ipynb` notebook file (or create a **New Notebook** and paste the step-by-step code into separate cells).
3. Run each cell in order from top to bottom by clicking the **Play (▶)** button (or pressing `Shift + Enter`).
4. When prompted in Step 2, enter your inputs in the interactive box below the cell (or enter `0` to analyze only the preloaded data).



## 🧠 Concepts Applied

* Dictionaries & Lists
* Loops (`for`) & Conditionals (`if`)
* String Manipulation (`.lower()`, `.replace()`, `.split()`, `.join()`)
* User-Defined Functions
* Built-in Functions (`input()`, `print()`, `len()`, `sum()`, `zip()`, `sorted()`)
