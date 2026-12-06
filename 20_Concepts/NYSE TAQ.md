---
type: concept
aliases: [TAQ, Trade and Quote, NYSE Trade and Quote, TAQ data]
tags: [concept, dataset]
---
# NYSE TAQ

## Definition
The NYSE Trade and Quote database: time-stamped trades and best quotes (prices and sizes) for US-listed stocks across exchanges, commonly accessed through WRDS. It is Level I data: best bid and ask only, no deeper book and no order IDs.

## Why it matters for LOB / transfer learning
It is broad (thousands of US stocks over decades) but shallow (top of book only). That suits features built from the best quotes, such as [[Order Flow Imbalance]], and cross-stock studies. It can't feed models that need 10 levels, unlike [[LOBSTER]] or [[FI-2010]].

## Papers
- [[2026-12-06_cont_price-impact-of-order-book-events]]: consolidated TAQ quotes and trades (aggregated to NBBO) for 50 random S&P 500 stocks, April 2010.

## Related concepts
[[LOBSTER]] · [[FI-2010]] · [[Limit Order Book]] · [[Order Flow Imbalance]]
