# CodeAlpha_WebScraping

Automated Web Scraping, Data Cleaning, and Exploratory Data Analysis (EDA) project built for the **CodeAlpha Data Analytics Internship**.

## Data Source & Ethics
- **Source:** `https://books.toscrape.com/` (public training catalog).
- **Scope:** First 3 pages (**60 books**), including per-book category extraction.
- **Politeness:** Uses request delays (`time.sleep`) between requests.

## Workflow
1. **Scraping (`requests` + `BeautifulSoup`):** Extracts book titles, categories, prices, star ratings, availability, and URLs.
2. **Cleaning (`pandas`):** Removes duplicates, parses numeric GBP prices, maps star ratings (1–5), and standardizes stock status.
3. **EDA & Visualization (`matplotlib`):** Analyzes price distribution, top categories, rating vs. average price, price spread, and availability.

## Key Findings (60-Book Sample)
- **Average Price:** £35.00
- **Price Range:** £12.84 – £57.31
- **Top Categories:** Poetry (7), Default (7), Nonfiction (6), Fiction (4), Mystery (3)

## Visualizations
### Price Distribution
![Price Distribution](charts/01_price_distribution.png)

### Top Book Categories
![Top Categories](charts/02_top_categories.png)

### Average Price by Star Rating
![Average Price by Rating](charts/03_avg_price_by_rating.png)

### Summary Dashboard
![Summary Dashboard](charts/04_summary_dashboard.png)

## Project Structure
- `web_scraping_analysis.ipynb`: Full scraping, cleaning, EDA, and visualization workflow
- `data/books_raw.csv`: Raw scraped dataset
- `data/books_clean.csv`: Cleaned dataset ready for analysis
- `charts/`: Generated visualization images
- `requirements.txt`: Required Python packages