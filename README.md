# Route Recommender

A console application that recommends walking routes around Gdańsk, Gdynia and Sopot. It scores each route by weather, length and difficulty, using weights the user sets. The interface is in Polish.

**Stack:** Python, SQLite, BeautifulSoup, Matplotlib, FPDF

![Match scores for the top five routes](docs/match-scores.png)

## Features

- Filters 100 sample routes by region, length and difficulty
- Ranks the results with a weighted score (weather, length, difficulty)
- Extracts walking time, warnings, GPS points and elevation from route descriptions with regular expressions
- Labels user reviews by sentiment
- Parses route details and reviews from an HTML page
- Generates a PDF report with route pages, charts and a comparison table
- Database admin menu: statistics, integrity check and backup

## Generated PDF report

![Three pages of the report: route details, match scores and comparison table](docs/report.png)

## Run it

```bash
git clone https://github.com/Styneek/PythonRouteRecommender.git
cd PythonRouteRecommender
pip install -r requirements.txt
python src/main.py
```

Choose option `4` for recommendations. Sample weather covers 1–7 July 2023, so enter a date from that range, for example `2023-07-02`. The report is saved to `reports/rekomendacje.pdf`.

## Structure

- `src/recommenders/`: scoring and ranking
- `src/analyzers/`, `src/extractors/`: text, review and HTML parsing
- `src/repositories/`, `data/database/`: SQLite access and JSON import
- `src/reporters/`: PDF and chart generation
