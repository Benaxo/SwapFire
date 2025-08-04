# SwapFire

Build a real-time web dashboard called **SwapFire**, tracking the hottest swap activity on Solana via Jupiter Aggregator API.

🧠 Purpose:
Let degens instantly visualize which tokens are trending on-chain — by number of swaps, total volume, or unique wallets. A tool for alpha-seekers and memecoin hunters.

🚀 Key Features:
- Live Top 10 Swapped Tokens (auto-refresh every 5–10s)
- Filters: sort by volume, # of swaps, unique wallets
- Visuals: flame emojis next to hot pairs 🔥, snowflake for cooling ones ❄️
- Click = redirect to Jupiter swap prefilled with that token
- Optional: on-hover price movement chart (last 1h)

🔧 Stack:
- Frontend: React + Tailwind + Chart.js / Recharts
- Backend: Node.js or serverless + Jupiter Aggregator API (`/quote`, `/swap`)
- Extra data: Combine with Birdeye or Solscan API for more volume metrics
- Deployment: Vercel or Netlify for fast public access

🎯 Optional Add-ons:
- Telegram bot + tweet alerts when token swap count > X in 5 min
- Leaderboard of top 10 most swapped memecoins in the past 24h

⚠️ Goal: Build an MVP version in <12h with real-time data and simple UI.

