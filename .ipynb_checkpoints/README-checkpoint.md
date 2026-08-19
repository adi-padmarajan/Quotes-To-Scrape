# Quotes Web Scraping

A simple Python web scraping exercise using [Quotes to Scrape](https://quotes.toscrape.com/).

## Overview

This project scrapes quote data from all 10 pages of the website and saves the raw HTML of each page locally.

The saved HTML files are then parsed using BeautifulSoup to:

- Extract quotes and their authors
- Extract the tags associated with each quote
- Filter for quotes containing the `life` tag
- Store the matching authors and quotes in a Pandas DataFrame

## Tools Used

- Python
- Requests
- BeautifulSoup
- Pandas
- lxml

## Project Structure

```text
.
├── quotes.ipynb
└── scraped_data/
    ├── data1.html
    ├── data2.html
    ├── ...
    └── data10.html