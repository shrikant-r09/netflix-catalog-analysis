# Netflix Catalog Analysis

This project explores 8,790 Netflix titles using Python and Jupyter. Movies account for 6,126 titles (69.7%) and TV shows for 2,664 (30.3%). The most common release year is 2018, with 1,146 titles. Release year refers to a title’s original release, so this trend describes the catalog rather than the schedule of Netflix additions.

![Dashboard showing the distribution of movies and TV shows](Charts/task2_content_type_dashboard.png)

## Interactive Plotly charts

Download either HTML file using **Download raw file** on GitHub, then open it in a browser to explore the values. The images below preview the same charts.

| Ratings by content type | Most common genre tags |
|---|---|
| ![Content ratings for movies and TV shows](Charts/05_ratings_by_content_type.png) | ![Ranking of the most frequent genre tags](Charts/05_top_genre_tags.png) |
| [Interactive ratings chart](Charts/05_ratings_by_content_type.html) | [Interactive genre chart](Charts/05_top_genre_tags.html) |

## Explore the notebooks

| Notebook | Question or output |
|---|---|
| [01 · Data cleaning](01_data_cleaning.ipynb) | How were missing values, duplicates, and inconsistent formatting handled? Produces [the cleaned dataset](Dataset_cleaned.csv). |
| [02 · Content types](02_content_type_analysis.ipynb) | What proportion of the catalog consists of movies versus TV shows? |
| [03 · Countries](03_country_analysis.ipynb) | Which countries appear most frequently in the catalog? See the [top 10 countries](Charts/task3_top_10_countries.png). |
| [04 · Release years](04_release_year_analysis.ipynb) | Which release years are most represented? See the [yearly title counts](Charts/task4_titles_by_release_year.png). |
| [05 · Ratings and genres](05_rating_genre_analysis.ipynb) | How do content ratings vary between movies and TV shows, and which genre tags occur most often? |

[Browse all charts](Charts/) · [View screenshots from the completed tasks](Screenshots/)

## Run the analysis

Open the repository folder in VS Code or Jupyter. In your Python environment, install the notebook dependencies:

```sh
python -m pip install jupyter pandas matplotlib seaborn plotly nbformat
```

Select that environment as the notebook kernel. Run notebook 01 from top to bottom to generate Dataset_cleaned.csv from Dataset.csv, or use the included cleaned CSV to start with notebooks 02–05. Keep the CSV files in the same directory as the notebooks.
