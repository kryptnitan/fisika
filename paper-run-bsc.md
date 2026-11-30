# fisika PAPER run — BNB Chain

2026-11-30T12:23:23.667Z · block 136613609 · gas 0.05 gwei · BNB $550.9273 · rpc 2/2 vetted

RPC requests (pool discovery + two full refreshes, batched): 10. Batch stats: {"aggregates":10,"fallbacks":0,"reads":136,"lastError":""}

v3 pools discovered: uniswap-v3 4, pancake-v3 7. Textile: yes. Graph edges: 21.

| Venue | Pass 1 | Pass 2 |
|---|---|---|
| uniswap-v3 | 4 edges | 8 edges, 4297 ms |
| pancake-v3 | 6 edges | 11 edges, 4296 ms |
| textile | 2 edges | 2 edges, 577 ms |

## FX board

Rate = output per 1 unit of input at that size, after venue fees, before the fisika service fee. "—" = no route has the depth.

| Corridor | $10 | $100 | $1000 | Venues ($100) | Execution ($100) |
|---|---|---|---|---|---|
| USDT→cNGN | 1449.46 | 1449.46 | 1449.46 | textile | textile-direct |
| cNGN→USDT | 0.000690 | 0.000690 | 0.000690 | textile | textile-direct |

<details><summary>Route breakdown per corridor and size</summary>

- USDT→cNGN $10: textile[USDT→cNGN 10→14494.561132]
- USDT→cNGN $100: textile[USDT→cNGN 100→144945.611327]
- USDT→cNGN $1000: textile[USDT→cNGN 1000→1449456.113277]
- cNGN→USDT $10: textile[cNGN→USDT 14494.561133→10.001667295847990098]
- cNGN→USDT $100: textile[cNGN→USDT 144945.611327→100.009797278107366127]
- cNGN→USDT $1000: textile[cNGN→USDT 1449456.11327→1000.091387332404001373]

</details>

## Arbitrage scan (PAPER)

1 cycle(s) with positive net profit on graph prices.

| Cycle | Size | Net bps | Net $ | Txs | Indicative legs |
|---|---|---|---|---|---|
| USDT→cNGN→USDT via textile,textile | $1000 | 0.74 | 0.0743 | 2 | 2 |

Engine tick (live re-quote of each leg, then risk gate):

- skipped (edge_bps_below_min): net 0.74 bps / $0.0743