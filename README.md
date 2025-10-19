# BBC News Web Scraper

A Python-based web scraper for extracting article information from BBC News and other BBC sections.

## 📋 Description

This project provides a comprehensive web scraper that collects article data from BBC News pages. The scraper is designed to work with BBC's structured HTML and can extract articles from multiple sections and sub-pages.

### What It Does

- Scrapes article titles, descriptions, URLs, and metadata
- Works on multiple BBC sections (news, business, culture, innovation, travel)
- Handles different URL formats automatically
- Avoids duplicate articles
- Exports data to structured formats (CSV, JSON, Excel)

### Data Collected

For each article, the scraper collects:

- **Title** - Article headline
- **Description** - Article summary/preview
- **URL** - Full link to the article
- **Live Status** - Whether it's a live feed
- **Last Update** - Timestamp of the most recent update
- **Category** - Thematic classification
- **Section** - Page section where the article appears
- **Page URL** - Source page of the article

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/bbc-news-scraper.git
cd bbc-news-scraper
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

### Usage

#### Running the Jupyter Notebook

1. Start Jupyter Notebook:
```bash
jupyter notebook
or
python -m jupyter lab
```

2. Open `bbc_scraper.ipynb` in your browser

3. Run all cells sequentially (Cell → Run All)

#### Running as a Python Script

You can also convert the notebook to a Python script:
```bash
jupyter nbconvert --to script bbc_scraper.ipynb
python bbc_scraper.py
```

### Exporting Data

The scraper stores data in a pandas DataFrame. To export:

```python
# To CSV
df.to_csv('bbc_articles.csv', index=False, encoding='utf-8')

# To JSON
df.to_json('bbc_articles.json', orient='records', indent=2)

# To Excel
df.to_excel('bbc_articles.xlsx', index=False)
```

## 📁 Project Structure

```
bbc-news-scraper/
├── bbc_scraper.ipynb    # Main Jupyter notebook
├── README.md            # This file
├── requirements.txt     # Python dependencies
└── .gitignore          # Git ignore file
```

## 🔧 Configuration

### Changing the Target Section

To scrape a different BBC section, modify the `root_url` variable:

```python
# For business news
root_url = "https://www.bbc.com/business"

# For culture
root_url = "https://www.bbc.com/culture"

# For innovation
root_url = "https://www.bbc.com/innovation"
```

### Adding Delays Between Requests

For respectful scraping, add delays between requests:

```python
import time

# Add after each request
time.sleep(1)  # Wait 1 second between requests
```

## 📊 Example Output

| title | description | url | is_live | category | section |
|-------|-------------|-----|---------|----------|---------|
| Breaking News Story | Article description... | https://www.bbc.com/news/... | False | World | Top Stories |
| Live: Major Event | Live coverage of... | https://www.bbc.com/news/... | True | Politics | Latest Updates |

## ⚠️ Important Notes

### Legal and Ethical Considerations

- **Acceptable Use:** BBC News does not prohibit web scraping for academic and research purposes
- **Rate Limiting:** Always use reasonable delays between requests to avoid overloading servers
- **User-Agent:** The scraper identifies itself with a browser user-agent
- **Terms of Service:** Review BBC's terms of service before extensive scraping

### Technical Considerations

- **HTML Structure:** BBC may update their HTML structure, requiring selector adjustments
- **Dynamic Content:** Some content may be loaded dynamically via JavaScript (not captured by this scraper)
- **Hidden Elements:** The scraper filters out duplicate articles that are hidden with CSS

## 🛠️ Troubleshooting

### No Articles Found

- Check if the BBC website structure has changed
- Verify your internet connection
- Ensure the target URL is accessible

### Import Errors

```bash
# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

### HTTP Errors

- Add delays between requests
- Check if your IP has been rate-limited
- Verify the URL is correct

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is provided for educational and research purposes. Please respect BBC's terms of service and use responsibly.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

## 🙏 Acknowledgments

- BBC News for providing structured, accessible content
- BeautifulSoup and requests library maintainers
- The open-source community

---

**Disclaimer:** This scraper is for educational and research purposes only. Always respect website terms of service and implement respectful scraping practices.
