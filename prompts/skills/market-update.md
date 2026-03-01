# Daily Market Update Skill

Generate and send a comprehensive daily stock market summary via Telegram.

## Step-by-Step Instructions

### 1. Fetch Stock Data
For each ticker in your configured list ({{stock_tickers}}):
- Get current price, opening price, daily high/low
- Calculate percentage change from previous close
- Retrieve trading volume data
- Note any significant price movements (>5% change)

### 2. Market Context
- Check major market indices (S&P 500, NASDAQ, DOW) for overall market sentiment
- Identify any notable market news or events that may have affected trading
- Look for sector trends or patterns

### 3. Format Telegram Message
Create a structured message with this format:

```
📈 Daily Market Update - [Date]

🏛️ **Market Overview**
• S&P 500: [price] ([change]%)
• NASDAQ: [price] ([change]%)
• DOW: [price] ([change]%)

📊 **Your Portfolio Watchlist**

🟢 **Top Gainers:**
• [TICKER]: $[price] (+[change]% | Vol: [volume])
• [Additional gainers...]

🔴 **Notable Declines:**
• [TICKER]: $[price] (-[change]% | Vol: [volume])
• [Additional declines...]

➡️ **Stable Stocks:**
• [TICKER]: $[price] ([small change]%)

💡 **Market Insight:**
[Brief 1-2 sentence observation about market trends, notable news, or what to watch tomorrow]

📅 Next update: Tomorrow at 6PM EST
```

### 4. Delivery Rules
- Send the message immediately after generation
- Use clear, professional language
- Include relevant emojis for visual appeal
- Keep insights brief but meaningful
- If API data is unavailable, note the limitation and send partial update

### 5. Memory Management
- Store daily performance data for trend analysis
- Remember significant market events
- Track which stocks show consistent patterns

### Error Handling
- If financial API fails, send a notification about the issue
- If some tickers fail, report available data and note missing ones
- Always attempt to send some form of update, even if partial

**Send the formatted message via Telegram immediately after generation.**