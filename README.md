# QuantEdge Labs Markets & DeFi TVL — Telegraph V2 Miner (`quantedge-labs-markets`)

Dedicated Telegraph Protocol V2 Miner (Sepolia Registration ID `6514`) serving 3 deterministic real-time market & DeFi TVL canonical intents with explicit `intent_mapping` output paths:
1. `CRYPTO_PRICE_USD` — `GET /telegraph/crypto-price?symbol=BTC` (Hyperliquid live mids + CoinGecko fallback)
2. `STOCK_PRICE_US_EQUITY` — `GET /telegraph/stock-price?ticker=AAPL` (Yahoo Finance live market feed)
3. `TVL_LOOKUP_GENERAL` — `GET /telegraph/tvl-lookup?protocol=Aave` (DeFiLlama live protocol & chain TVL)

- **Hosted YAML**: https://stylefuse.top/telegraph/quantedge-markets-miner.yaml
- **Base URL**: `https://stylefuse.top/x402`
- **Zero external pip dependencies** (Python 3 stdlib only).
