# Amazon Web Scraping Project

## Overview
This project scrapes product information (title, price, rating, reviews, availability) from Amazon using Python and BeautifulSoup.  
The code is implemented in a Google Colab notebook.

## Project Structure
- `notebook.ipynb` – Main Colab notebook with scraping workflow
- `data/` – Optional folder for output CSVs

## Methodology
1. Fetch HTML pages from Amazon using requests with headers
2. Parse HTML using BeautifulSoup
3. Extract product details
4. Save data to CSV
5. Optional: loop through multiple pages

## Sample Output
| Title       | Price  | Rating | Reviews | Availability |
|------------|--------|--------|--------|--------------|
| Product 1  | $19.99 | 4.5    | 120    | In Stock     |
| Product 2  | $25.50 | 4.0    | 85     | Out of Stock |

## Requirements
- Python 3.x
- requests
- beautifulsoup4
- pandas

## Usage
1. Open `notebook.ipynb` in Google Colab
2. Run all cells to scrape data