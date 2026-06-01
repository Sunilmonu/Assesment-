# Task 2 — n8n Crypto Morning Brief Workflow
**Submitted by:** Sunilkumar  
**Role:** Associate Software Developer  
**Date:** June 1, 2026

---

## Overview
This n8n workflow acts as an automated **Crypto Morning Brief bot**. It runs every hour, fetches live cryptocurrency data from the CoinGecko API, enriches it with Bitcoin details, makes a decision based on price movement, and posts a digest to a Discord channel. If anything fails, an error alert is sent automatically.

---

## APIs Used

| API | Endpoint | Why |
|-----|----------|-----|
| CoinGecko (1st call) | `/coins/markets` | Free, no API key needed. Returns top 10 coins by market cap with price and 24h change |
| CoinGecko (2nd call) | `/coins/bitcoin` | Enriches the top coin with deeper data — all-time high, description, homepage |

---

## Workflow Nodes — What Each One Does

| Node | Type | Purpose |
|------|------|---------|
| Schedule Trigger | Trigger | Fires every 1 hour automatically |
| Fetch Top 10 Cryptos | HTTP Request | Calls CoinGecko markets API |
| Filter and Format Top 5 | Code | Slices top 5 coins, formats prices and % change with emojis |
| Enrich Bitcoin Details | HTTP Request | Second API call to get deep Bitcoin info |
| Extract Coin Detail | Code | Pulls ATH, description, current price from Bitcoin response |
| Price Change Above 5% | IF | Routes to Alert branch if 24h change > 5%, else Normal digest |
| Send Alert to Discord | HTTP Request | Posts urgent red alert message to Discord webhook |
| Send Digest to Discord | HTTP Request | Posts regular blue digest message to Discord webhook |
| Error Trigger | Error Trigger | Catches any workflow failure |
| Send Error to Discord | HTTP Request | Posts error notification to Discord so failures are never silent |

---

## Transformation Logic
The **Filter and Format Top 5** Code node:
- Handles CoinGecko's array response (wraps it correctly for n8n)
- Keeps only the top 5 coins by market cap
- Formats price as `$72,651`
- Formats 24h change with directional emojis: 📈 for positive, 📉 for negative, ➡️ for flat
- Passes all 5 coins as a single item to the next node

---

## IF Node — Decision Logic
- **Condition:** `price_change_percentage_24h > 5`
- **True branch (Alert):** Sends a urgent message flagging the price surge
- **False branch (Normal):** Sends the regular daily digest

---

## Error Handling
- Every HTTP Request node has **"Continue On Fail"** enabled so one bad API call does not crash the whole workflow
- A dedicated **Error Trigger** node sits separately and catches any unhandled failure
- On error, a fallback Discord message is posted immediately so the team is never left in the dark

---

## Credentials
- No API keys are required for CoinGecko (free public API)
- Discord Webhook URL is stored and referenced via n8n's node configuration (not hardcoded in any script)

---

## Sample Discord Output
```
📊 Crypto Morning Brief

Top 5 Cryptocurrencies Today:
1. Bitcoin (BTC) — $72,651 | 📉 -1.56%
2. Ethereum (ETH) — $1,982.66 | 📉 -1.81%
3. Tether (USDT) — $0.999 | ➡️ 0.02%
4. BNB (BNB) — $698.71 | 📉 -3.23%
5. XRP (XRP) — $1.30 | 📉 -2.55%

🔍 Bitcoin Spotlight
💰 Price: $72,637
🏆 All Time High: $126,080
```
