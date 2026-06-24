# Netflix Content Analysis — Exploratory Data Analysis

A structured EDA project that investigates Netflix's content library to uncover trends across media types, release years, content ratings, genres, and geographic distribution.

---

## Project Overview

This Google Colab notebook performs a full exploratory data analysis (EDA) pipeline on the `netflix_titles.csv` dataset. It covers data loading, cleaning, querying, visualization, and insight generation — providing a comprehensive view of how Netflix has grown and diversified its content library over time.

---

## Dataset

- **Source:** `archive.zip` containing `netflix_titles.csv`
- **Contents:** Titles on Netflix with attributes such as type, country, director, cast, rating, release year, date added, duration, and genre

> Upload `archive.zip` to the Colab runtime before executing the notebook.

---

## Project Structure

```
Untitled1.ipynb
├── Step 1: Load & Inspect the Data
├── Step 2: Clean the Data
├── Step 3: Exploratory Data Analysis (EDA)
├── Step 4: Visualizations (6 Charts)
└── Step 5: Insights Report
```

---

## Steps

### Step 1 — Load & Inspect the Data
- Extracts the dataset from `archive.zip`
- Loads it into a pandas DataFrame
- Prints shape, column info, null counts, and duplicate counts

### Step 2 — Clean the Data
- Converts `date_added` to datetime
- Fills missing values in `country`, `director`, `cast`, and `rating` with `'Unknown'` / `'Not Rated'`
- Extracts a `year_added` feature from the date column
- Documents all cleaning decisions with rationale for both dummy and real dataset scenarios

### Step 3 — Exploratory Data Analysis
Answers five key analytical questions:

| # | Question |
|---|----------|
| 1 | What are the most frequent content types (Movie / TV Show)? |
| 2 | Which release years have the most content? |
| 3 | What are the top 10 countries producing Netflix content? |
| 4 | What is the average duration for movies and TV shows? |
| 5 | How does the volume of added content change over time? |

### Step 4 — Visualizations
Six charts built with `matplotlib` and `seaborn`:

| Chart | Type | Description |
|-------|------|-------------|
| 1 | Bar Chart | Distribution of Movies vs TV Shows |
| 2 | Line Chart | Content added to Netflix over time |
| 3 | Histogram | Distribution of original release years |
| 4 | Scatter Plot | Release year by content category |
| 5 | Pie Chart | Top 5 content-producing countries |
| 6 | Heatmap / Summary | Correlation matrix / descriptive statistics |

### Step 5 — Insights Report
Synthesizes findings from the analysis into strategic observations about Netflix's content acquisition patterns, regional focus, and production timeline trends.

---

## Requirements

Install the following libraries (pre-installed on Google Colab):

```bash
pip install pandas matplotlib seaborn
```

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, and querying |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `os`, `zipfile` | File handling and extraction |

---

## How to Run

1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Upload `archive.zip` (containing `netflix_titles.csv`) to the Colab runtime files panel
3. Run all cells in order (`Runtime → Run all`)

---

## Key Findings

- Netflix's library is predominantly composed of **Movies** over TV Shows
- Content additions accelerated significantly in the **mid-to-late 2010s**
- The **United States, India, and the United Kingdom** are the top content-producing countries
- The most common ratings are **TV-MA** and **TV-14**, indicating a focus on mature audiences
- The majority of content was originally produced after **2000**, with a strong spike post-2015

---

## Author

Project 01 — EDA & Insights Report  
Exploratory Data Analysis on Netflix Titles Dataset
