# Python-Basic-Survey-Feedback-Analyzer

A text-based customer feedback analysis tool built in Python using Jupyter Notebook. This project demonstrates core Python data structures, dynamic user input validation, string normalization, keyword frequency tracking, and summary analytics.

---

## 📋 Workflow & How It Works

The notebook (`Survey_Feedback_Analyzer.ipynb`) is organized into five sequential steps:

1. **Preloaded Feedbacks (`feedback_data`)**
   * Initializes a dictionary of four parallel lists (`S_No`, `Name`, `Feedback`, `Rating`) containing 10 baseline customer records.
2. **Dynamic User Input (`Add More Feedbacks`)**
   * Prompts the user for the number of new entries to add, automatically increments `S_No` from `11` onward based on current list length, validates that ratings fall strictly between `1` and `5`, and appends new records to `feedback_data`.
3. **Text Cleaning & Normalization**
   * Strips punctuation (`.`, `,`, `!`, `?`) using `.replace()`, converts all text to `.lower()`, and uses `' '.join(text.split())` to remove leading/trailing whitespace and collapse multiple spaces into a single space.
4. **Word Count Insights (`count_word_in_feedbacks`)**
   * Uses a custom case-insensitive function to count how many distinct feedback entries contain target keywords (`"good"`, `"poor"`, and `"excellent"`).
5. **Final Summary, Insights & Rating Sort**
   * Prints the full cleaned `feedback_data` dictionary.
   * Calculates the overall **average rating** (`sum()` / `len()`).
   * Identifies the **longest comment** by word count using `enumerate()`.
   * Extracts a sorted list of **unique words** across all responses using a Python `set()`.
   * *(Optional)* Combines all columns with `zip()` and sorts entries from highest to lowest rating using `sorted()`.

---

## 🛠️ Prerequisites

* **Python 3.x**
* **Jupyter Notebook** or **JupyterLab** (or VS Code with the Jupyter extension)

---

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd your-repository-name
   ```

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

3. **Run the Cells:**
   * Open `Survey_Feedback_Analyzer.ipynb`.
   * Execute Steps 1 through 5 sequentially using **Shift + Enter** (Step 2 will prompt you to enter new feedback entries).

---

## 📂 Repository Structure

```text
├── Survey_Feedback_Analyzer.ipynb         # Jupyter Notebook with code and executed outputs
├── Survey_Feedback_Analyzer_Report.docx   # Complete project report with explanations
└── README.md                              # Repository documentation
```
