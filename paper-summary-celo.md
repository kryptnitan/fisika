# fisika paper trading record

119 sessions over 37.1 days (109.1 hours watched), 2026-10-29T12:56:17.084Z to 2026-12-05T15:13:44.294Z. Live Celo prices on free RPCs, nothing signed.

| | |
|---|---|
| Opportunities that cleared the first check | 17160 |
| Paper fills (passed live re-quote and every risk limit) | 508 |
| Paper P&L | $169.2047 |
| P&L per watched hour | $1.5512 |
| RPC requests | 542,216 (1.38/s) |
| Venue refresh failures | {"textile":150} |

## Fills by cycle

| Cycle | Fills | Paper P&L | Median edge |
|---|---|---|---|
| USDT→COPM→USDT (uniswap-v3, textile) | 445 | $160.4689 | 40.6 bps |
| USDT→wARS→USDT (uniswap-v3, textile) | 34 | $5.9991 | 10.2 bps |
| USDT→wARS→USDT (textile, uniswap-v3) | 25 | $1.9512 | 6.8 bps |
| USDT→wARS→USDT (textile, textile) | 2 | $0.3783 | 30.5 bps |
| USDT→USAT→USDT (uniswap-v3, textile) | 1 | $0.3274 | 32.7 bps |
| USDT→wBRL→USDT (textile, textile) | 1 | $0.0798 | 8.0 bps |

## Why opportunities were skipped

- edge_bps_below_min: 15142
- inventory_exposure: 825
- edge_usd_below_min: 653
- after_requote: edge_bps_below_min: 32

## Sessions

| Start | Min | RPCs | Requests | Opps | Fills | P&L |
|---|---|---|---|---|---|---|
| 2026-12-05 14:18 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4635 | 56 | 0 | $0.0000 |
| 2026-12-05 04:19 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4541 | 57 | 0 | $0.0000 |
| 2026-12-04 22:29 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4682 | 57 | 4 | $0.5522 |
| 2026-12-04 14:45 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4571 | 88 | 0 | $0.0000 |
| 2026-12-04 05:55 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4477 | 28 | 0 | $0.0000 |
| 2026-12-03 04:57 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4526 | 2 | 0 | $0.0000 |
| 2026-12-02 04:24 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4492 | 104 | 9 | $0.4756 |
| 2026-12-01 06:50 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4886 | 80 | 0 | $0.0000 |
| 2026-11-30 15:21 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4532 | 55 | 0 | $0.0000 |
| 2026-11-30 03:25 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4839 | 0 | 0 | $0.0000 |
| 2026-11-29 21:44 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4303 | 30 | 1 | $0.1018 |
| 2026-11-29 13:19 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4861 | 55 | 1 | $0.0529 |
| 2026-11-29 03:43 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4258 | 28 | 0 | $0.0000 |
| 2026-11-28 22:46 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4300 | 47 | 1 | $0.0593 |
| 2026-11-28 16:51 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4094 | 86 | 0 | $0.0000 |
| 2026-11-28 07:43 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4833 | 83 | 0 | $0.0000 |
| 2026-11-27 23:26 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4348 | 81 | 1 | $0.0628 |
| 2026-11-27 15:01 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 5061 | 91 | 1 | $0.0511 |
| 2026-11-27 05:01 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4239 | 49 | 0 | $0.0000 |
| 2026-11-26 22:19 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4482 | 147 | 0 | $0.0000 |
| 2026-11-26 12:24 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4785 | 67 | 4 | $0.5195 |
| 2026-11-26 02:49 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4886 | 7 | 4 | $0.2874 |
| 2026-11-25 19:55 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4488 | 41 | 12 | $4.0245 |
| 2026-11-25 09:49 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 5068 | 74 | 1 | $0.0831 |
| 2026-11-25 00:40 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4512 | 47 | 0 | $0.0000 |
| 2026-11-24 15:50 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 5005 | 267 | 1 | $0.0798 |
| 2026-11-24 04:45 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4544 | 66 | 0 | $0.0000 |
| 2026-11-23 20:10 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4992 | 55 | 2 | $0.1132 |
| 2026-11-23 07:46 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4466 | 69 | 0 | $0.0000 |
| 2026-11-23 00:17 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4722 | 19 | 0 | $0.0000 |
| 2026-11-22 18:32 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4535 | 72 | 1 | $0.0567 |
| 2026-11-22 11:16 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4547 | 28 | 0 | $0.0000 |
| 2026-11-22 03:07 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4265 | 45 | 0 | $0.0000 |
| 2026-11-21 23:11 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4618 | 59 | 0 | $0.0000 |
| 2026-11-21 17:28 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4483 | 67 | 0 | $0.0000 |
| 2026-11-21 09:45 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4543 | 170 | 0 | $0.0000 |
| 2026-11-21 01:29 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4320 | 3 | 0 | $0.0000 |
| 2026-11-20 20:10 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4470 | 43 | 0 | $0.0000 |
| 2026-11-20 11:31 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4206 | 4 | 0 | $0.0000 |
| 2026-11-20 03:09 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4490 | 2 | 0 | $0.0000 |
| 2026-11-19 21:29 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4952 | 79 | 0 | $0.0000 |
| 2026-11-19 12:59 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4799 | 189 | 0 | $0.0000 |
| 2026-11-19 03:22 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4925 | 273 | 0 | $0.0000 |
| 2026-11-18 21:24 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4467 | 62 | 0 | $0.0000 |
| 2026-11-18 13:05 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4733 | 187 | 4 | $0.6481 |
| 2026-11-18 04:15 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4805 | 277 | 1 | $0.0720 |
| 2026-11-17 22:18 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4895 | 25 | 0 | $0.0000 |
| 2026-11-17 13:18 | 55 | https://forno.celo.org, https://celo-rpc.publicnode.com | 4725 | 255 | 217 | $87.7762 |