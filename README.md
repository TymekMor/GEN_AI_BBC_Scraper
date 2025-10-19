# BBC News Web Scraper with AI Summarization

A Python-based web scraper for extracting article information from BBC News, combined with AI-powered summarization to analyze and digest the collected news data.

## 📋 Description

This project consists of two main modules:

1. **BBC Scraper** - Collects article data from BBC News pages
2. **AI Summarizer** - Uses OpenAI's GPT models to analyze and summarize the collected articles

The scraper is designed to work with BBC's structured HTML and can extract articles from multiple sections and sub-pages. The AI summarizer then processes this data to create insightful summaries, identify trends, and generate digestible reports.

### What It Does

**Scraping Module:**
- Scrapes article titles, descriptions, URLs, and metadata
- Works on multiple BBC sections (news, business, culture, innovation, travel)
- Handles different URL formats automatically
- Avoids duplicate articles
- Exports data to structured formats (CSV, JSON, Excel)

**AI Summarization Module:**
- Generates overall news summaries
- Creates category-based summaries
- Identifies trending topics and themes
- Produces individual article summaries
- Exports comprehensive reports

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
- OpenAI API key (for AI summarization)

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

3. Set up your API key (for AI summarization):
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your OpenAI API key
# OPENAI_API_KEY=your-api-key-here
```

### Usage

#### Step 1: Scrape BBC News

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `bbc_scraper.ipynb` in your browser

3. Run all cells sequentially (Cell → Run All)

4. The scraper will save data to `bbc_articles.csv`

#### Step 2: Generate AI Summaries

1. Open `ai_summarizer.ipynb` in Jupyter

2. Make sure `bbc_articles.csv` exists in the same directory

3. Run all cells to generate summaries

4. Review the generated reports:
   - `news_summary_report.json` - Machine-readable data
   - `news_summary_report.txt` - Human-readable report
   - `article_summaries.csv` - Individual article summaries

#### Running as Python Scripts

You can also convert the notebooks to Python scripts:
```bash
# Convert notebooks
jupyter nbconvert --to script bbc_scraper.ipynb
jupyter nbconvert --to script ai_summarizer.ipynb

# Run them
python bbc_scraper.py
python ai_summarizer.py
```

## 📁 Project Structure

```
bbc-news-scraper/
├── bbc_scraper.ipynb      # Web scraping module
├── ai_summarizer.ipynb    # AI summarization module
├── README.md              # This file
├── requirements.txt       # Python dependencies
├── .env.example          # Example environment variables
├── .gitignore            # Git ignore file
├── bbc_articles.csv      # Scraped data (generated)
└── news_summary_report.* # AI-generated reports (generated)
```

## 🔧 Configuration

### Changing the Target Section

In `bbc_scraper.ipynb`, modify the `root_url` variable:

```python
# For business news
root_url = "https://www.bbc.com/business"

# For culture
root_url = "https://www.bbc.com/culture"

# For innovation
root_url = "https://www.bbc.com/innovation"
```

### Choosing AI Model

In `ai_summarizer.ipynb`, you can select different models:

```python
MODEL = "gpt-4o-mini"     # Fast and cost-effective
# MODEL = "gpt-4o"        # Higher quality
# MODEL = "gpt-3.5-turbo" # Cheapest option
```

### Adding Delays Between Requests

For respectful scraping, add delays in `bbc_scraper.ipynb`:

```python
import time

# Add after each request
time.sleep(1)  # Wait 1 second between requests
```

## 📊 Example Output

### Scraped Data

| title | description | url | is_live | category | section |
|-------|-------------|-----|---------|----------|---------|
| Breaking News Story | Article description... | https://www.bbc.com/news/... | False | World | Top Stories |
| Live: Major Event | Live coverage of... | https://www.bbc.com/news/... | True | Politics | Latest Updates |

### AI-Generated Summary

```
OVERALL NEWS SUMMARY
================================================================================
Today's news landscape is dominated by international relations and climate 
action. Multiple articles focus on diplomatic tensions in the Middle East, 
with particular attention to peace negotiations. Meanwhile, environmental 
coverage highlights new renewable energy initiatives across Europe...
```

## 💰 Cost Considerations

### OpenAI API Pricing (Approximate)

- **GPT-4o-mini**: ~$0.15 per 1M input tokens, ~$0.60 per 1M output tokens
- **GPT-4o**: ~$2.50 per 1M input tokens, ~$10 per 1M output tokens

**Expected costs for 50 articles:**
- GPT-4o-mini: $0.01 - $0.05
- GPT-4o: $0.10 - $0.50

### Free Alternatives

- **Ollama** - Run Llama 3 or Mistral locally (free)
- **Hugging Face** - Use BART or T5 models (free)
- **Anthropic Claude** - Free tier available

## ⚠️ Important Notes

### Legal and Ethical Considerations

- **Acceptable Use:** BBC News does not prohibit web scraping for academic and research purposes
- **Rate Limiting:** Always use reasonable delays between requests to avoid overloading servers
- **User-Agent:** The scraper identifies itself with a browser user-agent
- **Terms of Service:** Review BBC's terms of service before extensive scraping
- **API Security:** Never commit your API keys to Git! Use environment variables

### Technical Considerations

- **HTML Structure:** BBC may update their HTML structure, requiring selector adjustments
- **Dynamic Content:** Some content may be loaded dynamically via JavaScript (not captured by this scraper)
- **Hidden Elements:** The scraper filters out duplicate articles that are hidden with CSS
- **API Costs:** Monitor your OpenAI usage to avoid unexpected charges

## 🛠️ Troubleshooting

### Scraping Issues

**No Articles Found:**
- Check if the BBC website structure has changed
- Verify your internet connection
- Ensure the target URL is accessible

**Import Errors:**
```bash
# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

### AI Summarization Issues

**API Key Error:**
```bash
# Set your API key as an environment variable
export OPENAI_API_KEY='your-key-here'

# Or use a .env file
echo "OPENAI_API_KEY=your-key-here" > .env
```

**Rate Limiting:**
- Add delays between API calls
- Use a smaller batch size
- Consider upgrading your OpenAI plan

**High Costs:**
- Use GPT-4o-mini instead of GPT-4o
- Reduce the number of articles processed
- Implement caching to avoid re-summarizing

## 🤝 Contributing

Contributions are welcome! Here are some ways you can help:

- Add support for more news sources
- Implement additional AI models
- Improve error handling
- Add data visualization features
- Create a web interface

**To contribute:**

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
- OpenAI for the GPT API
- BeautifulSoup and requests library maintainers
- The open-source community

## 🔮 Future Enhancements

Potential features to add:

- [ ] Sentiment analysis of articles
- [ ] Topic modeling with LDA
- [ ] Web dashboard for viewing summaries
- [ ] Automated scheduling (daily news digest)
- [ ] Multi-language support
- [ ] Email notifications with summaries
- [ ] Integration with more news sources
- [ ] Data visualization and charts

---

**Disclaimer:** This project is for educational and research purposes only. Always respect website terms of service, implement respectful scraping practices, and secure your API keys.