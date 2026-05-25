# Crunchyroll Anime Content Scraper

A Python-based web scraper for extracting anime content information from Crunchyroll, including titles, episodes, metadata, and details.

## Features

- Extract anime titles and series information
- Scrape episode details (title, description, release date)
- Retrieve anime metadata (genres, ratings, studios)
- Handle pagination for large datasets
- Error handling and retry logic
- Export data to JSON/CSV formats

## Requirements

- Python 3.8+
- requests
- beautifulsoup4
- selenium (for JavaScript-heavy pages)
- pandas (for data export)

## Installation

```bash
git clone https://github.com/praveenshiv2008-code/crunchyroll-.git
cd crunchyroll-
pip install -r requirements.txt
```

## Usage

```python
from scraper import CrunchyrollScraper

scraper = CrunchyrollScraper()
anime_data = scraper.get_anime_list()
scraper.export_to_json(anime_data, 'anime_data.json')
```

## License

MIT License

## Disclaimer

This tool is for educational purposes only. Please respect Crunchyroll's Terms of Service and robots.txt.
