# kingdomoakcapital.com

Public website for KingdomOak Capital Inc. and the Trading in Progress channel, served by GitHub Pages.

- `index.html` – the page. It reads `data.json` on load.
- `data.json` – public performance figures, written by `scripts/fetch_performance.py` from an IBKR Flex Query every 2 hours (`.github/workflows/update-performance.yml`). It holds percentages and counts only, never dollar amounts.
- Returns are time-weighted: deposits and withdrawals are taken out using the Flex Query's Cash Transactions (Deposits & Withdrawals) section.

Repository secrets needed: `FLEX_TOKEN`, `FLEX_QUERY_ID`.
