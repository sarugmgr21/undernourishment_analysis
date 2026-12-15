# Global Undernourishment Analysis and Visualixzation

A Jupyter Notebook project that scrapes country-level undernourishment statistics from Worldometer using `requests`, `BeautifulSoup`, and `lxml`, exports the dataset to `undernourishment.csv`, cleans numeric and percentage columns using Pandas and `map()`/`lambda`, and builds interactive visualizations with `plotly.graph_objects`.

## Data Source

- [Worldometer – Undernourishment](https://www.worldometers.info/undernourishment/)

## Libraries Used

- `requests`
- `beautifulsoup4` & `lxml`
- `csv` (Python standard library)
- `pandas`
- `plotly` (`plotly.graph_objects`)

## Workflow

1. **Scrape & Parse:** Fetched the undernourishment page with `requests`, parsed the table rows (`tr` / `td`) with `BeautifulSoup` and `lxml`, and extracted `Country`, `Undernourished People`, `Percent of Population`, and `Population (2018)`.
2. **Export to CSV:** Wrote the extracted rows to `undernourishment.csv` using Python's `csv` module (`UTF-8` encoding).
3. **Clean & Convert Data Types:** Loaded `undernourishment.csv` into a Pandas DataFrame and converted formatted strings into numeric lists using `map()` and `lambda`:
   - `new_total_undernourished` (`int`, stripping commas)
   - `new_total_population` (`int`, stripping commas)
   - `new_percent_people` (`float`, stripping `%` and whitespace)
4. **Visualize with Plotly (`plotly.graph_objects`):**
   - *Top 10 Countries with most undernourished people* (Bar Chart)
   - *Population (2018) of Top 10 Countries* (Pie Chart)
   - *Top 10 countries with total population* (Line / Scatter Chart)
   - *Top 20 countries with undernourished percent of population* (Line / Scatter Chart)
   - *Percent of people for Top 5 countries* (Bar Chart, `plotly_white` template)
   - *Undernourished and Total Population* (Combined Bar Chart, Top 10)
   - *Countries with different categorical value* (Combined Bar Chart, Top 5)

## Project Files
- `undernourishment_analysis.ipynb` – Jupyter Notebook containing scraping, CSV export, data cleaning, and Plotly charts
- `undernourishment.csv` – Scraped country-level dataset
- `.gitignore` – Ignores `.ipynb_checkpoints/`, Python caches, virtual environments, and local/OS files

## How to Run
```bash
pip install requests beautifulsoup4 lxml pandas plotly notebook
jupyter notebook undernourishment_analysis.ipynb
```

## Conclusion

Working through this notebook built hands-on practice in gathering data from the web, parsing structured tables, cleaning raw fields, and designing interactive charts in Python. It also made it easier to examine how population size and undernourishment rates compare from one country to another.