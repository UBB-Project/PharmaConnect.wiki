## Project Structure
```
scrapper/
├── main.py                 # Main file that calls the scraper
├── pharmacy_data.json      # Output file after scraping
└── providers               # Scraper Logic Modules
    ├── base.py             # Abastract Base Class and Data Models
    ├── dr_max.py           # Dr Max specific logic
    ├── ducfarm.py          # Ducfarm specific logic
    ├── product_config.py   # Configuration list of all products and URLs to track
    └── tei.py              # Tei specific logic
```
## How to run

First you need a virtual environment

```
python3 -m venv venv
sourve venv/bin/activate
```

And install the dependencies:

```
pip install curl-cffi selectolax
```

Then it is as simple as running:

```
python3 main.py
```
