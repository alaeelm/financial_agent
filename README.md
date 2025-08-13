

🗞️ Financial Agent Team

A multi-agent AI system for professional financial analysis and news reporting.  
This project uses advanced AI agents to search the web, analyze financial data, and generate comprehensive financial news reports.

## Features

- **Web Agent:** Searches and summarizes the latest financial news.
- **Finance Agent:** Analyzes market data, trends, and company performance.
- **Lead Editor:** Coordinates agents and combines insights into a structured report.
- **Supports streaming responses and markdown formatting.**
- **Easy to extend with new agents or tools.**

## Installation

Install all dependencies with:

```
pip install  duckduckgo-search yfinance agno python-dotenv
```

## Usage

1. Clone this repository.
2. Add your API keys to a .env file if required by any tools.
3. Run the main script:

```
python financial.py
```

Example queries handled by the agent team:

- Summarize analyst recommendations and share the latest news for NVDA
- What's the market outlook and financial performance of AI semiconductor companies?
- Analyze recent developments and financial performance of TSLA

## Advanced Queries

Try these prompts for deeper analysis:

- Compare the financial performance and recent news of major cloud providers (AMZN, MSFT, GOOGL)
- What's the impact of recent Fed decisions on banking stocks? Focus on JPM and BAC
- Analyze the gaming industry outlook through ATVI, EA, and TTWO performance
- How are social media companies performing? Compare META and SNAP
- What's the latest on AI chip manufacturers and their market position?

## File Structure

- financial.py — Main script with agent and team definitions.

## Requirements

- Python 3 
- Internet connection for web search and financial data

