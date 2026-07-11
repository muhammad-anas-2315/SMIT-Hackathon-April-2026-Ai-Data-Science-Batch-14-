# AI Data Analysis Assistant — Track A (Explorer)

A simple AI-powered Data Analysis Assistant built in Python. It loads a CSV
dataset, displays a summary, answers natural-language questions, generates a
chart, and explains the results in plain language.

## Features

- **Step 1 — Load Dataset:** Reads a CSV file and shows row/column counts,
  column names, data types, and missing values.
- **Step 2 — Analyze Dataset:** Calculates totals, averages, max/min for
  numeric columns and frequency distributions for categorical columns.
- **Step 3 — Answer Questions:** A lightweight rule-based NLQ engine matches
  keywords in a question (e.g. "highest", "average", "orders") to the right
  column and operation, so it works fully offline.
- **Step 4 — Generate Chart:** Produces a labeled, readable bar chart (title,
  axis labels, colors, value labels) saved to `charts/chart.png`.
- **Step 5 — Explain Result:** Turns the top finding into a short, friendly
  explanation. If an `ANTHROPIC_API_KEY` environment variable is set, it makes
  **one** call to the Claude API for a natural-language explanation; otherwise
  it falls back to a built-in rule-based explanation so the app always runs.

## Project Structure

```
project/
├── main.py            # Entry point: orchestrates the full flow
├── analysis.py         # CSV loading, summary, and statistics
├── visualization.py     # Chart generation
├── dataset.csv          # Sample dataset (sales data)
├── requirements.txt
├── README.md
└── charts/              # Generated chart(s) saved here
```

## Setup

```bash
pip install -r requirements.txt
```

Optional (for AI-generated explanations instead of the offline fallback):

```bash
export ANTHROPIC_API_KEY="your-key-here"
```

## Run

```bash
python main.py dataset.csv
```

If no path is given, it defaults to `dataset.csv` in this folder.

## Sample Dataset

`dataset.csv` contains 30 sample sales records with the columns:
`OrderID, Product, Category, City, CustomerAge, Sales, Quantity, Date`.

## Judge Questions Supported

The rule-based engine is designed to answer questions like:
- "Which product generated the highest sales?"
- "What is the average age of customers?"
- "Which city has the maximum orders?"
- "Which category appears most frequently?"

Any similarly-phrased question about a max/highest value, an average, or a
most-frequent category in the dataset will be matched automatically.

## Notes

- The program runs correctly with **no internet connection and no API key**
  (Step 5 simply uses the offline explanation).
- Only one LLM API call is ever made, and only when Step 5 explanation is
  generated with a key present, per the competition rules.
