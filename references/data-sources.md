# Data Sources Catalog

Complete reference of available financial data sources that can be integrated as MCP servers.

## Tier 1: Must-Have (Free, High Quality)

### Yahoo Finance MCP ✅ CONFIGURED
- **Repo**: github.com/Alex2Yang97/yahoo-finance-mcp
- **Cost**: Free, no API key
- **Tools**: `get_historical_stock_prices`, `get_stock_info`, `get_financial_statement`, `get_recommendations`, `get_yahoo_finance_news`, `get_holder_info`, `get_option_chain`, `get_stock_actions`
- **Coverage**: Global stocks, ETFs, crypto, forex
- **Limitation**: Unofficial API, may have rate limits or break

### SEC EDGAR (EdgarTools MCP)
- **Repo**: github.com/dgunning/edgartools (3,000+ stars, 2M+ PyPI downloads)
- **Cost**: Free, no API key (public government data)
- **Tools**: 11 tools + 7 research prompts covering 13F filings, Form 4 (insider trades), 10-K/10-Q/8-K, S-1, proxy statements
- **Why add**: Authoritative source for insider trading, hedge fund holdings, financial filings
- **Install**: `claude mcp add --transport stdio sec-edgar -- uvx edgartools-mcp`

### Tavily Search MCP ✅ CONFIGURED
- **Repo**: github.com/tavily-ai/tavily-mcp
- **Cost**: Free tier (1,000 searches/month)
- **Tools**: Real-time web + news search, extract, crawl
- **Why essential**: Current news, analyst opinions, macro events

## Tier 2: High Value (Freemium)

### Alpha Vantage MCP
- **Repo**: github.com/berlinbra/alpha-vantage-mcp (also official at mcp.alphavantage.co)
- **Cost**: Free tier (25 requests/day, 5/min)
- **Data**: Technical indicators (RSI, MACD, Bollinger, etc.), fundamentals, forex, crypto, commodities
- **Why add**: Best source for computed technical indicators

### Financial Modeling Prep (FMP) MCP
- **Repo**: github.com/cdtait/fmp-mcp-server
- **Cost**: Free tier (250 requests/day)
- **Data**: Analyst ratings, price targets, upgrades/downgrades, earnings transcripts
- **Why add**: Best free source for analyst ratings data with historical tracking

### Finnhub
- **API**: finnhub.io (60 req/min free)
- **Data**: Insider sentiment, congressional trades, ESG scores, earnings surprises
- **MCP**: github.com/sverze/stock-market-mcp-server
- **Why add**: Unique alt-data (congressional trades, ESG)

### Benzinga MCP
- **URL**: benzinga.com/apis
- **Cost**: Free news tier (headline + teaser)
- **Data**: 1,000+ articles/day, analyst ratings, newswire
- **Why add**: Real-time professional financial news

### Octagon MCP (All-in-one)
- **Repo**: github.com/OctagonAI/octagon-mcp-server
- **Cost**: Freemium
- **Data**: SEC filings + earnings transcripts + stock data + 13F holdings + private companies bundled
- **Why add**: One MCP for many data needs

## Tier 3: Specialty Sources

### Finviz MCP
- **Repo**: github.com/tradermonty/finviz-mcp-server
- **Cost**: Requires Finviz Elite (~$25/month)
- **Data**: 80+ screening filters, insider SEC filings, ETF screening, sector performance, news
- **Why add**: Best-in-class stock screener integration

### Seeking Alpha (via Apify)
- **URL**: apify.com/fortuitous_pirate/seekingalpha-stock-analysis-scraper/api/mcp
- **Cost**: ~$0.90 per 1,000 results (Apify credits)
- **Data**: Author ratings, bull/bear cases, price targets, quant ratings
- **Why add**: Deepest retail analyst coverage

### MaverickMCP
- **Repo**: github.com/wshobson/maverick-mcp
- **Data**: Pro-grade technical analysis, portfolio optimization, S&P 500 pre-seeded
- **Why add**: Computed technical analysis without needing ta-lib

## Free Sentiment Sources (No MCP, use via WebSearch or custom FastMCP)

### Reddit / WallStreetBets
- **ApeWisdom API** (apewisdom.io/api): 100% free, no key, scans WSB every 30 min
- **Tradestie API** (tradestie.com): Free top 5 WSB stocks, 20 req/min

### Insider Trading
- **OpenInsider.com**: Free Form 4 screener (web only, no API)
- **stockinsider.io**: Free real-time Form 4 + alerts

### Fund Manager Tracking
- **ARK Invest**: Free daily holdings CSV at ark-funds.com
- **Dataroma.com**: 82 curated superinvestor portfolios (free web, no API)
- **13f.info**: Free browsable 13F data

## Building Custom MCP Servers with FastMCP

If a data source doesn't have an MCP server, build one in ~50 lines of Python:

```python
from fastmcp import FastMCP
import yfinance as yf  # or any data library

mcp = FastMCP("CustomFinanceServer")

@mcp.tool
def get_insider_trades(ticker: str, days: int = 90) -> list[dict]:
    """Get recent insider trading activity for a stock."""
    # Scrape from OpenInsider or use SEC EDGAR
    ...

@mcp.tool
def get_wsb_sentiment(ticker: str) -> dict:
    """Get WallStreetBets sentiment from ApeWisdom."""
    import requests
    resp = requests.get(f"https://apewisdom.io/api/v1.0/filter/all-stocks/{ticker}")
    return resp.json()

@mcp.tool
def get_ark_trades(days: int = 7) -> list[dict]:
    """Get recent ARK Invest daily trades."""
    ...

if __name__ == "__main__":
    mcp.run()
```

Register with: `claude mcp add --transport stdio custom-finance -- uv run mcp-servers/custom/server.py`
