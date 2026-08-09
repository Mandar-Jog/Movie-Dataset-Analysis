# Movie Dataset Analysis

Exploratory data analysis of a movie dataset using **Python, Pandas, Matplotlib, and Seaborn**.

The project investigates movie budgets, box-office performance, ratings, genres, release years, and lead actors through data cleaning, aggregation, and visualization.

## Dataset

The original dataset contains approximately 1 million movie records and is too large for GitHub's standard file upload limits.

This repository therefore includes a **50,000-row reproducible sample**:

`movies_dataset_sample.csv`

The sample was created using:

```python
df.sample(n=50000, random_state=42)
```

This keeps the project small enough to clone and run while preserving a substantial dataset for exploratory analysis.

## Questions Explored

- What does the movie dataset look like?
- Are there missing or duplicate records?
- How are budgets and box-office revenues distributed?
- Which genres, countries, directors, and actors appear most frequently?
- Is movie budget associated with global box-office revenue?
- How closely are IMDb and Rotten Tomatoes ratings related?
- How does average box-office performance vary by genre and year?
- Which lead actors have the highest average IMDb ratings in the sample?

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
movie-dataset-analysis/
├── Movie_dataset_analysis.ipynb
├── movies_dataset_sample.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

Clone the repository and install the dependencies:

```bash
pip install -r requirements.txt
```

Then open:

```text
Movie_dataset_analysis.ipynb
```

in Jupyter Notebook, JupyterLab, or VS Code and run the cells from top to bottom.

## Analysis Workflow

1. Load the dataset
2. Inspect the dataset structure and data types
3. Check for missing values and duplicates
4. Explore numerical distributions
5. Analyze categorical variables
6. Examine budget vs. global box office
7. Compare IMDb and Rotten Tomatoes scores
8. Analyze genre and release-year trends
9. Rank lead actors by average IMDb rating
10. Summarize the findings

## Key Findings

Using the full dataset during analysis, the project found:

- The dataset contains approximately **1 million movie records**.
- No missing values or duplicate rows were identified in the analyzed data.
- Budget and global box-office revenue show a strong positive relationship.
- IMDb and Rotten Tomatoes scores also show a strong positive relationship.
- Genre-level box-office performance varies considerably across the dataset.
- Actor-level rankings should be interpreted as results for this dataset rather than definitive rankings of actors.

## Important Note

The repository uses a 50,000-row sample so that the project remains practical to host on GitHub.

Results may differ slightly from analyses performed on the complete dataset because the notebook runs on the included sample.

## Author

Mandar Jog
