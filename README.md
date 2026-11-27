# Netflix Catalog Analysis

This Auspify internship project uses five Python notebooks to trace how the Netflix catalog in the supplied dataset is composed. It examines the balance between movies and TV shows, how that balance varies by country and year, and which audience ratings and genre tags occur most often. Each result counts titles in this catalog snapshot. The dataset contains no viewing or subscriber figures.

## Dataset

[Dataset.csv](Dataset.csv) contains **8,790 titles and 10 columns**, with one row per title and original release years from **1925 through 2021**. Notebook 01 produces [Dataset_cleaned.csv](Dataset_cleaned.csv), which the other four notebooks use.

| Columns | Meaning |
|---|---|
| `show_id`, `title`, `type` | Unique catalog identifier, title name, and format (Movie or TV Show). |
| `director`, `country` | Director and country recorded for the title. Some records lack these details. |
| `date_added`, `release_year` | Date the title joined the catalog and year it was originally released. These answer different questions about time. |
| `rating`, `duration` | Audience classification and running length, measured in minutes for movies and seasons for TV shows. |
| `listed_in` | Comma-separated catalog categories. A title can have several tags. |

## Analysis steps and outcomes

| Notebook | Steps performed | Outcome |
|---|---|---|
| [01 · Data cleaning](01_data_cleaning.ipynb) | Checked missing values, duplicate rows, and repeated IDs. Trimmed whitespace, converted `Not Given` in director and country to missing values, and standardized dates to YYYY-MM-DD. Reloaded the export to verify dimensions, unique IDs, missing counts, and dates. | All **8,790 titles** were retained. Director is missing for 2,588 titles and country for 287. Titles with missing countries still contribute to the overall catalog totals. |
| [02 · Content types](02_content_type_analysis.ipynb) | Counted each format, calculated its percentage of all titles, then grouped additions by the year of `date_added` to compare the mix from 2017 to 2020. | **6,126 movies (69.69%)** and **2,664 TV shows (30.31%)**. TV additions rose from 349 in 2017 to 411 in 2018, yet their share fell from 29.45% to 24.94% because movie additions grew faster. |
| [03 · Countries](03_country_analysis.ipynb) | Ranked countries across the 8,503 titles with a recorded country, then compared movie and TV counts within the leading countries. | The **United States (3,240)**, **India (1,057)**, and **United Kingdom (638)** accounted for 58.0% of those titles. Movies made up 92.3% of India's titles, while TV shows made up 83.1% of Pakistan's. [Country ranking](Charts/task3_top_10_countries.png) |
| [04 · Release years](04_release_year_analysis.ipynb) | Grouped titles by original release year, measured year-to-year changes, and broke down the trend by format. | **2018** was the most represented release year, with **1,146 titles**. The snapshot contains 592 titles released in 2021. Movies accounted for 490 of the 554-title difference between those years. [Release-year chart](Charts/task4_titles_by_release_year.png) |
| [05 · Ratings and genres](05_rating_genre_analysis.ipynb) | Compared rating percentages within each format, split the genre tags into individual categories, and ranked tags by title count. Built interactive Plotly charts for both comparisons. | **TV-MA or TV-14** appeared on **5,362 titles (61.0%)**. TV-MA was more common among TV shows (42.91%) than movies (33.66%). The leading tags were **International Movies (2,752)**, **Dramas (2,426)**, and **Comedies (1,674)**. Tag counts overlap because titles can carry multiple tags. |

![Dashboard showing the distribution of movies and TV shows](Charts/task2_content_type_dashboard.png)

## Interactive Plotly charts

Download either HTML file using **Download raw file** on GitHub, then open it in a browser to explore the values. The images below preview the same charts.

| Ratings by content type | Most common genre tags |
|---|---|
| ![Content ratings for movies and TV shows](Charts/05_ratings_by_content_type.png) | ![Ranking of the most frequent genre tags](Charts/05_top_genre_tags.png) |
| [Interactive ratings chart](Charts/05_ratings_by_content_type.html) | [Interactive genre chart](Charts/05_top_genre_tags.html) |

[Browse all charts](Charts/) · [View screenshots from the completed tasks](Screenshots/)

## Run the analysis

Open the repository folder in VS Code or Jupyter. In your Python environment, install the notebook dependencies:

```sh
python -m pip install jupyter pandas matplotlib seaborn plotly nbformat
```

Select that environment as the notebook kernel. Run notebook 01 from top to bottom to generate Dataset_cleaned.csv from Dataset.csv, or use the included cleaned CSV to start with notebooks 02–05. Keep the CSV files in the same directory as the notebooks.

