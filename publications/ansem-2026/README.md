# Ansem Wallet Incident

*Cross-Chain Fund Flow Reconstruction & Behavioral Analysis*

Independent Financial Crime Research

November 24–25, 2026 · Solana → Arbitrum → Bitcoin

**Research as of December 2, 2026**

**[Read the Visual Research Report](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/)**

**[Explore the Interactive Fund Flow Map](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/map/)**

**[Research Map Dataset](evidence/datasets/MAP_DATASET_V7.json)**

## 01. Incident Overview

On November 24, 2026, at 09:55 UTC, on-chain analytics account [Lookonchain reported on X](https://x.com/lookonchain/status/2125166373362102312) that large-scale token sales and fund movements from a Solana wallet associated with crypto trader Ansem suggested a possible wallet compromise. At the time, approximately 2.15 million USDC was reported to have moved to Arbitrum.

Later that day, [Ansem stated that his wallet had been compromised](https://www.coindesk.com/markets/2026/11/24/a-wallet-linked-to-popular-crypto-trader-ansem-sold-usd2-million-in-memecoins-as-his-namesake-token-cratered). He suspected unauthorized access to his Bullpen trading account, into which he had imported his Solana wallet's private key.

The reconstructed route shows existing USDC and assets obtained through memecoin sales moving via intermediary addresses and Relay into an aggregation address on Arbitrum. Approximately 2.57 million USDC in Bridgers swap requests corresponded to 42.24 BTC in payouts. Funds from four Bitcoin recipient addresses subsequently converged at a single address.

**This study reconstructs the fund movements from Solana through Arbitrum to Bitcoin and evaluates the supporting transaction records and cross-chain associations.**

## 02. Incident Scale and Market Activity

![Incident Exposure](figures/incident-exposure.png)

INCIDENT EXPOSURE

Observed Arbitrum USDC inflow

[2,566,426 USDC](https://arbiscan.io/address/0xac33748aad09cea8e50484cc0fa168dc23531b4d)

Exact inflow: 2,566,426.526045 USDC · transaction records ↗

Bitcoin payouts · [42.238839 BTC](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/#s08) · [14 payout outputs · contract records ↗](https://arbiscan.io/address/0xc1d13492285eb664951e201bf7c80c7c6318a1b5)

Final consolidated balance

[43.86959895 BTC](https://mempool.space/address/bc1pgxwl0mj9y3k7znz7zaax9yystymk473g72mqnn66ss6klky6z3kqe5fczj)

As of December 2 · includes additional inputs ↗

OBSERVED SELLING PRESSURE

### Concentrated selling activity

**97.44%** · Sell share of incident-day DEX activity

● 1,447 sells · 38 buys ●

Tokens involved · **221**

Daily DEX activity vs. prior seven days · **547.1×**

Protocol families identified · **10**

Own analysis · Bitquery MCP data · DEX activity counts

On the incident date, the wallet's trading direction shifted from buying to concentrated selling. Sales across multiple tokens and liquidity pools introduced sell pressure and warrant attention because of their potential implications for liquidity and price formation. This study does not separately quantify the realized price impact.

Observed USDC inflows and BTC balances are not confirmed incident losses. The final consolidated balance includes additional inputs.

## 03. Fund Movement Patterns

![Cross Chain Flow](figures/cross-chain-flow.png)

CROSS-CHAIN FUND FLOW OVERVIEW

**Figure data**

- Key fund movements from Solana to Bitcoin
- Conceptual route from the Solana wallet through Relay to the Arbitrum aggregation address, then through direct and intermediary routes to Bridgers, Bitcoin payouts and final consolidation, including separate BTC inputs.
- 01 / SOLANA
- 02 / ARBITRUM
- 03 / BITCOIN
- Subject wallet
- GV6UUm…dC52
- Asset transfers
- USDC · SOL / intermediaries
- Relay deposit
- Cross-chain settlement
- Aggregation 0xAC33…
- 2.566M USDC
- Direct route
- 1,066,426 USDC
- 3 intermediaries
- 1,499,995 USDC
- Bridgers · 14 Swap events
- 2,566,421 USDC requested
- BTC payouts
- 42.238839 BTC
- hvzh…
- 17.553
- n9qs…
- 8.240
- r3tt…
- 8.225
- sayt…
- 8.222
- 4 recipient addresses · BTC
- Consolidation address
- 43.86959895 BTC
- Other BTC inputs · fees included
- Balance is not confirmed loss

[View original visualization](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/)

Principal same-chain routes · Cross-chain association · BTC linkage

[Explore full map ↗](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/map/)

Conceptual overview of key nodes. The complete transaction map provides the individual records and evidence grades.

The observed structure includes repeated transfers, intermediary forwarding, cross-chain settlement, asset conversion and reconsolidation.

| Observed pattern | Research relevance |
| --- | --- |
| Small preceding transfers | Examine relation to later large transfers |
| Repeated amounts | Analyze amount regularity |
| Rapid intermediary forwarding | Analyze dwell time and network structure |
| Cross-chain movement | Verify settlement across distinct ledgers |
| Asset conversion | Changes in asset controls and liquidity |
| Distribution and reconsolidation | Analyze connections between routes |

### Comparison with historical financial crime cases

| Case | Comparison dimension | Evidence / source |
| --- | --- | --- |
| Binance 2026 | Multiple addresses and subsequent movements | [Own research · comparison candidate](https://github.com/Sellina95/independent-financial-crime-research/tree/main/publications/binance-2026) |
| Bybit 2025 | Distribution, asset exchange and multiple networks | [FBI external report](https://www.ic3.gov/psa/2025/psa250226) |
| Atomic Wallet 2023 | Personal wallet outflows and Bitcoin conversion | [Elliptic investigation](https://www.elliptic.co/insights/35-million-atomic-wallet-hacker-funnels-crypto-to-north-korea-s-favored-mixer/) |
| Harmony Horizon 2022 | Intermediary addresses and fund movement structure | [Elliptic investigation](https://www.elliptic.co/insights/the-100-million-horizon-hack-following-the-trail-through-tornado-cash-to-north-korea/) |
| Ronin Bridge 2022 | Subsequent movement patterns comparable to Harmony | [Elliptic comparative research](https://www.elliptic.co/insights/money-laundering-from-crypto-bridge-hacks-how-your-compliance-team-can-identify-the-risks/) |

Historical comparisons are qualitative and draw on external investigations and prior research. They do not establish a common actor.

### Implications for financial crime investigation

Asset distribution, intermediary routing, cross-chain movement and asset conversion have also been reported in historical crypto theft investigations. Their presence in this case highlights the value of examining network-wide connections and deviations from prior behavior alongside individual transactions.

## 04. Trading Behavior Analysis — How did activity differ from the baseline?

![Trading Behavior](figures/trading-behavior.png)

The Solana wallet associated with Ansem belongs to the trading context of multiple tokens, with DEX activity, asset transfers and account-related events. Aggregate transfer-event counts alone do not capture changes in trading behavior. This analysis separates ledger events from DEX activity and compares trading direction and frequency on the incident date with the preceding seven days.

Seven days before the incident

**19**

19 buys · 0 sells

Incident date

**1,485**

38 buys · 1,447 sells

| Metric | Seven days before the incident | Incident date |
| --- | --- | --- |
| Buys | 19 | 38 |
| Sells | 0 | 1,447 |
| Total DEX activity | 19 | 1,485 |
| Daily average DEX activity | 2.71 | 1,485 |
| Sell share | 0% | 97.44% |

Increase in average daily activity

### **547.1×**

1,485 ÷ (19 ÷ 7)

The observed buy-oriented pattern shifted sharply toward concentrated selling on the incident date.

The distinguishing feature was not simply higher activity: the change in trading direction coincided with external fund movements. Changes in direction and frequency provide useful investigative signals.

Source: Bitquery MCP trader_profile DEX activity counts; distinct from all transfer events or unique transaction signatures.

## 05. Solana — Initial Fund Movements and Trading Patterns

![Solana Initial Movements](figures/solana-initial-movements.png)

![Solana Repeated Transfers](figures/solana-repeated-transfers.png)

On November 24, 2026, at 06:46:32 UTC, 515,278.644795 USDC moved from the subject wallet to an external address. Seven seconds later, 404.668859642 SOL was sent to the same recipient. Subsequent observations include intermediary USDC transfers, concentrated DEX activity and Relay deposits.

SOLANA · INITIAL FUND MOVEMENTS

24 November 2026 · UTC

06:46:32

### 515,278.644795 USDC

First major USDC movement · G1hBw…yw96k

[Transaction record ↗](https://solscan.io/tx/ghxzcDR5nkt1kcPH7WvwJGPCzUK7gHkP94qo7ZkKbQF2d8DUQRBApwaV213eyB3KtbRh2dgTB9iaQdFejo8pW2x)

06:46:39

### 404.668859642 SOL

Additional transfer to the same address seven seconds later

[Transaction record ↗](https://solscan.io/tx/5y6KTGvUohg832WroYNLhN6Azr4VUiPoL8Cs55qcX6Q9qszDWXHdsTirtmkU8cHJ4JuncV3fts5wa54yEzEKBGiG)

07:52:48–07:54:01

### USDC forwarded through intermediaries

A preceding 1 USDC transfer followed by 515,277.644795 USDC

08:33:55–11:02:26

### Concentrated DEX trading

1,485 DEX activity records · 1,447 sells · 221 tokens

09:01:56–10:10:55

### Repeated SOL transfers of equal size

12 transfers of 2,000 SOL · 24,000 SOL

Time windows may overlap; the amounts at each stage are not necessarily attributable in full to the same funds.

### Protocols identified in the trading records

PumpSwap · Meteora · Raydium · Orca Whirlpool · Pump.fun · Manifest · ZeroFi · Scorch · GoonFi · BisonFi

Ten protocol families identified in the research data. This list does not represent each protocol's share of sales.

REPEATED SOL TRANSFERS · TRANSACTION LEVEL

Direct transfers to Relay · **29 transfers**

Direct transfer volume (SOL) · **26,810.40**

Repeated 2,000 SOL · **12 transfers**

**Figure data**

- 09:00
- 09:15
- 09:30
- 09:45
- 10:00
- 10:15
- 09:01:56 UTC · 2,000 SOL
- 09:04:02 UTC · 2,000 SOL
- 09:06:08 UTC · 2,000 SOL
- 09:08:14 UTC · 2,000 SOL
- 09:10:19 UTC · 2,000 SOL
- 09:25:07 UTC · 2,000 SOL
- 09:27:13 UTC · 2,000 SOL
- 09:29:18 UTC · 2,000 SOL
- 09:31:26 UTC · 2,000 SOL
- 09:33:34 UTC · 2,000 SOL
- 10:08:48 UTC · 2,000 SOL
- 10:10:55 UTC · 2,000 SOL
- 5 transfers
- 2 transfers
- 2026-11-24 · UTC · Each dot represents one transfer

[View original visualization](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/)

Share of direct transfer volume in repeated 2,000 SOL transfers · **89.5%**

24,000 / 26,810.399322795 SOL, based on 29 direct transfers from the subject wallet to Relay. This differs from the V6 map scope of 22 Relay SOL deposits (28,311.53 SOL, including intermediary routes).

Repeated transfers formed three temporal clusters of five, five and two transactions. Amount regularity and temporal concentration informed the subsequent cross-chain settlement investigation.

## 06. Relay — Cross-Chain Fund Movement

![Relay Settlement](figures/relay-settlement.png)

In the studied route, Relay connects assets deposited on Solana with USDC payouts on Arbitrum. The study links source and destination transactions to identify where assets crossed network boundaries.

Solana deposit

**SOL · USDC**

Source network

Relay

**Cross-chain**

Deposit-to-payout linkage

Arbitrum payout

**USDC**

Destination network

Solana deposit records and Arbitrum payout records reside on separate ledgers. The research methodology details the reconciliation of order identifiers and transaction hashes.

## 07. Arbitrum — USDC Aggregation and Distribution

![Arbitrum Payouts](figures/arbitrum-payouts.png)

USDC inflows and outflows were reconstructed around the following Arbitrum address.

Aggregation Address · Arbitrum

0xac33748aad09cea8e50484cc0fa168dc23531b4d

[View on Arbiscan](https://arbiscan.io/address/0xac33748aad09cea8e50484cc0fa168dc23531b4d)

| Category | USDC |
| --- | --- |
| Observed cumulative inflow | 2,566,426.526045 |
| V6 verified outflow | 2,566,426.017013 |
| Difference within scope | 0.509032 |

DIRECT RELAY SETTLEMENT · 17 ASSOCIATIONS

120-second settlement delay · **9 cases**

121-second settlement delay · **8 cases**

Associated USDC total · **1,832,902.12**

**Figure data**

- 09:01:39 · 21194.669429 USDC · 300 SOL
- 09:01
- 09:03:57 · 141116.041331 USDC · 2000 SOL
- 09:03
- 09:06:03 · 140982.928724 USDC · 2000 SOL
- 09:06
- 09:08:09 · 140756.433054 USDC · 2000 SOL
- 09:08
- 09:10:15 · 140666.743476 USDC · 2000 SOL
- 09:10
- 09:12:20 · 140580.59823 USDC · 2000 SOL
- 09:12
- 09:27:07 · 140762.198512 USDC · 2000 SOL
- 09:27
- 09:29:13 · 140820.661083 USDC · 2000 SOL
- 09:29
- 09:31:18 · 141090.728757 USDC · 2000 SOL
- 09:31
- 09:33:26 · 141032.995595 USDC · 2000 SOL
- 09:33
- 09:35:34 · 140957.047605 USDC · 2000 SOL
- 09:35
- 09:37:39 · 87955.282694 USDC · 1247.36859571 SOL
- 09:37
- 09:39:46 · 11149.954466 USDC · 158.036358437 SOL
- 09:39
- 09:41:53 · 11088.646309 USDC · 156.870960956 SOL
- 09:41
- 09:44:01 · 10974.887024 USDC · 155.306407692 SOL
- 09:44
- 10:10:49 · 140939.981722 USDC · 2000 SOL
- 10:10
- 10:12:55 · 140832.320298 USDC · 2000 SOL
- 10:12

[View original visualization](https://sellina95.github.io/independent-financial-crime-research/ansem-2026/)

Payout amounts in USDC for 17 direct Relay associations. Bars follow transaction order, not proportional time intervals.

**Detailed table: 17 deposit–payout associations**

| Solana UTC | Arbitrum UTC | SOL | USDC | Delay | Evidence |
| --- | --- | --- | --- | --- | --- |
| 08:59:38 | [09:01:39](https://arbiscan.io/tx/0x2149c13be0de57cacb2704f43f3a210f4784cdcae23fc78e3734d70b4989c4d2) | 300 | 21194.669429 | 121 s | Order ID |
| 09:01:56 | [09:03:57](https://arbiscan.io/tx/0xc6382fd62f7c851e2b2bbb1e4e9e378651e1558e2a07f596a4220a9b6a1cbaee) | 2000 | 141116.041331 | 121 s | Fill hash |
| 09:04:02 | [09:06:03](https://arbiscan.io/tx/0x973bfd570482dea19ad0a420b058900b5c01127f4f1a0a5c66a3b9a02c6fc043) | 2000 | 140982.928724 | 121 s | Fill hash |
| 09:06:08 | [09:08:09](https://arbiscan.io/tx/0x4aa7b93c17dcf032e573d14437103646844af78c6936aefa818e34b0fa413d0a) | 2000 | 140756.433054 | 121 s | Order ID |
| 09:08:14 | [09:10:15](https://arbiscan.io/tx/0xde44bd96c210b19761f0481062bced9b9039a4b2136398970defc8607d63b4dd) | 2000 | 140666.743476 | 121 s | Order ID |
| 09:10:19 | [09:12:20](https://arbiscan.io/tx/0x1eeb78b963a930aff8b4439bc7ffb4f4be128c0fbc6a4132554c3dfa96f0f69a) | 2000 | 140580.59823 | 121 s | Order ID |
| 09:25:07 | [09:27:07](https://arbiscan.io/tx/0xb6db781303e0a7ce2eba5bdb5fbfa9760c2899048c3f4a4b2759ab3362594cc8) | 2000 | 140762.198512 | 120 s | Order ID |
| 09:27:13 | [09:29:13](https://arbiscan.io/tx/0xf99ec2934278f09dbd54adc81d588c855eaba18b59648b081ded8c01757edc97) | 2000 | 140820.661083 | 120 s | Order ID |
| 09:29:18 | [09:31:18](https://arbiscan.io/tx/0x96bce6b9fb23258a2a2ab3d96a66f04ea70e503f3329038ae9b141e084628d80) | 2000 | 141090.728757 | 120 s | Order ID |
| 09:31:26 | [09:33:26](https://arbiscan.io/tx/0x9305f1bd23385459f0e367c51de99ca2f3fa35bc53ed7d5ae8079e713e2b7708) | 2000 | 141032.995595 | 120 s | Order ID |
| 09:33:34 | [09:35:34](https://arbiscan.io/tx/0x47f717a02e6930059c56bff50ba786aa8e7544613186b52c6a1fb56108a95c30) | 2000 | 140957.047605 | 120 s | Order ID |
| 09:35:39 | [09:37:39](https://arbiscan.io/tx/0x78a3b8ae025ba652689079fee31ea154386bb62557164da566ad15e5fdff323c) | 1247.36859571 | 87955.282694 | 120 s | Order ID |
| 09:37:46 | [09:39:46](https://arbiscan.io/tx/0xd4988aeea7db252c60b310cfa05d543b9c2c4419ac53cbc27716e6fa0952eb0b) | 158.036358437 | 11149.954466 | 120 s | Order ID |
| 09:39:53 | [09:41:53](https://arbiscan.io/tx/0x25ecbb5b9334f823b04aec04953ddfac1e7096c34b4429ba7f1fd334884476d4) | 156.870960956 | 11088.646309 | 120 s | Order ID |
| 09:42:00 | [09:44:01](https://arbiscan.io/tx/0x227475f70f782da5e4833136842a72078ab540abf6cc63b43d6f698cc3f78402) | 155.306407692 | 10974.887024 | 121 s | Order ID |
| 10:08:48 | [10:10:49](https://arbiscan.io/tx/0x1b56b1ddf705e963817aea8456dfa74da8391a897edd255df856602812898139) | 2000 | 140939.981722 | 121 s | Order ID |
| 10:10:55 | [10:12:55](https://arbiscan.io/tx/0xf269d187b72e8c3454190eec57dbfb3cf09936318c9653fadf631b18d1e8318a) | 2000 | 140832.320298 | 120 s | Order ID |

The 120–121 second interval is the observed deposit-to-payout delay, not the interval between successive transfers or proof of automation.

Principal outflows followed two routes.

Direct Bridgers route

**1,066,426 USDC**

Route through three intermediaries

**1,499,995 USDC**

USDC amounts recorded in Bridgers Swap events

Direct and intermediary transfers include successive movements of funds. Intermediate transaction volumes are not added together as losses.

## 08. Bridgers — Bitcoin Conversion

The core follow-up verification reconciled Arbitrum smart contract events with actual Bitcoin payout transactions.

Ordinary token transfer records establish that USDC arrived at the Bridgers address but do not, on their own, establish the cross-chain payout.

Using Bitquery MCP’s `arbitrum_tx_events` function, the study retrieved `Swap` events containing the requested asset and Bitcoin destination address.

### **Observed event structure**

```text
Event: Swap

fromToken: USDC
toToken: BTC
sender: Arbitrum source address
destination: Bitcoin address
fromAmount: USDC amount
minReturnAmount: Minimum return parameter
```

Events from 14 transactions were extracted and compared with Bitcoin payout records.

| BTC recipient address | Swap count | Requested USDC | Actual BTC payout |
| --- | --- | --- | --- |
| bc1qhvzh…hvv0 | 5 | 1,066,426 | 17.552916 |
| bc1qn9qs…7c27 | 3 | 499,998 | 8.239567 |
| bc1qr3tt…fxyh | 3 | 499,998 | 8.224581 |
| bc1qsayt…nm0m | 3 | 499,999 | 8.221775 |
| **Total** | **14** | **2,566,421** | **42.238839** |

### **Verification results**

| Verification item | Result |
| --- | --- |
| Swap event retrieval | 14/14 |
| Unique Arbitrum transactions | 14/14 |
| Bitcoin destination address set | Match |
| Order and payout output counts per address | Match |
| BTC payout UTXO verification | 14/14 |
| One-to-one order-to-output attribution | Unresolved |
| Independent Arbitrum receipt verification | Incomplete |

These results support address-level payout correspondence across the two networks.

Interpreting `minReturnAmount` in eight-decimal BTC units gives a total of 42.526159 BTC, exceeding actual payouts by 0.287320 BTC. The parameter semantics and the cause of this difference remain unresolved; it is not established as a fee or loss.

## 09. Bitcoin — Final Consolidation

The 14 principal Bitcoin payout outputs were subsequently spent through four recipient addresses into a single Taproot consolidation address.

Bitcoin Consolidation Address

bc1pgxwl0mj9y3k7znz7zaax9yystymk473g72mqnn66ss6klky6z3kqe5fczj

Verified balance as of December 2, 2026

### **43.86959895 BTC**

Confirmed unspent outputs

### **6**

BTC spent from this address

### **0 BTC**

[View on Bitcoin Explorer](https://mempool.space/address/bc1pgxwl0mj9y3k7znz7zaax9yystymk473g72mqnn66ss6klky6z3kqe5fczj)

The final balance comprises more than the Bridgers payouts. Prior and other small BTC inputs are included, with network fees deducted during consolidation.

| Component | BTC |
| --- | --- |
| Principal Bridgers-associated payouts | 42.23883900 |
| Separate prior inflow | 1.58549506 |
| Other UTXOs | 0.04530982 |
| Direct small deposit | 0.00000333 |
| Consolidation transaction fees | -0.00004826 |
| **Final balance** | **43.86959895** |

The entire final balance is therefore not attributed to direct losses in the Ansem incident.

## 10. Incident Timeline

1. **November 24 — Initial fund movements** — External report and own observations Existing USDC began moving to an external address.
2. **November 24, morning — Large-scale token sales** — Trading behavior analysis Concentrated selling and asset movements differed from the prior observed trading pattern.
3. **November 24 — Relay bridge movements**Cross-chain research SOL and USDC moved via Relay toward the Arbitrum aggregation address.
4. **November 24 — Public incident reporting**Lookonchain · Ansem · CoinDesk Unusual activity was reported publicly and Ansem stated that his wallet may have been compromised.
5. **November 24, evening — Bridgers swaps**14 Swap events Approximately 2.566 million USDC was associated with Bitcoin swap requests.
6. **November 24–25 — Bitcoin payouts and consolidation**UTXO tracing Funds paid to four BTC recipient addresses converged at one consolidation address.
7. **November 27 — PublicAML follow-up report**External investigation PublicAML reported the Bitcoin consolidation route and a balance of approximately 43.87 BTC.
8. **December 2 — Own follow-up verification**Bitquery MCP · Mempool.space · Python Swap events, BTC payout outputs, address-level correspondence and final balance were re-examined.

## 11. Research & Verification

![Verification Coverage](figures/verification-coverage.png)

This study reconstructs publicly reported fund movements using blockchain records and evaluates reproducibility through distinct data sources and verification methods.

This study used [Bitquery MCP](https://bitquery.io/) as its primary data collection tool to analyze publicly available blockchain transaction records independently. Prior investigations by [Bitquery](https://bitquery.io/investigations/ansem-solana-wallet-drain) and [PublicAML](https://publicaml.org/ansem-wallet-drain/) served as comparison material. Own observations are distinguished from external reporting.

### 11.1 Research Tools and Data Sources

**Bitquery MCP**

Multi-chain transaction retrieval, wallet profiling, trading behavior analysis and smart contract event extraction.

**Independent RPC**

Cross-checking original transactions, receipts, instruction data and order identifiers within the verified scope.

**Python**

Ledger reconstruction, normalization, deduplication, reconciliation and SHA-256 evidence integrity management.

**Relay Explorer**

Solana deposit and Arbitrum settlement associations and order information.

**Mempool.space**

Cross-checking Bitcoin transactions, UTXO spending relationships and final address balances.

### 11.2 Verification Coverage

V6 base transfer records

**105**

Base map scope

Solana–Arbitrum associations

**24**

By evidence grade

Independent Order ID matches

**15**

Cross-ledger reconciliation

Bridgers Swap

**14**

Unique events

BTC payout UTXOs

**14/14**

Spending relationships

BTC destinations

**4/4**

Address-set reconciliation

**Solana–Arbitrum evidence breakdown**

| Evidence grade | Count |
| --- | --- |
| INDEPENDENT_ONCHAIN_ORDER_ID_MATCH | 15 |
| RETAINED_FULL_FILL_HASH_MATCH | 2 |
| INTERMEDIARY_ROUTE_LINKED | 5 |
| RETAINED_ROUTE_ASSOCIATION | 2 |

Of the 24 associations, 15 have independent Order ID matches. The remainder have distinct evidence grades.

### 11.3 Methodology and Evidence Management

| Research principle | Application |
| --- | --- |
| Raw data preservation | Stored API requests and responses |
| Reproducibility | Python extraction and validation code |
| Data integrity | SHA-256 Manifest |
| Deduplication | Transaction hashes and event identifiers |
| Amount accuracy | Integer arithmetic in minimum token units |
| Independent verification | RPC and separate Bitcoin data cross-checks |
| Attribution boundaries | Separate address linkage from ownership inference |
| Evidence classification | Observed, reported, inferred and unknown |

### 11.4 Evidence Classification

**OBSERVED — Direct observation**

Facts directly observed in ledger, contract event, token transfer or UTXO data.

**REPORTED — External reporting**

Statements from parties involved, news outlets or external blockchain research organizations.

**INFERRED — Evidence-based inference**

Conclusions supported by associations between observations but not directly established.

**UNKNOWN — Unresolved**

Information that cannot be determined from the available evidence.

## 12. Research Limitations

The available records support reconstruction of the studied fund routes and cross-chain relationships but do not establish the following.

- Identity of the individual or organization executing the transactions.
- The specific mechanism of the suspected Bullpen account or private key compromise.
- Economic ownership and incident attribution of all transferred funds.
- Complete one-to-one mapping between individual Bridgers orders and BTC payout outputs.
- Independent Arbitrum RPC receipt verification of Bridgers Swap events.
- Cause of the difference between `minReturnAmount` and actual BTC payouts.
- Original provenance of the separate BTC inflows included in the final address.
- Complete Ethereum and Hyperliquid routes described in external reports.

The Arbitrum-to-Bitcoin follow-up was conducted after reviewing PublicAML's report. It is therefore a replication and verification exercise rather than a blind destination-discovery test.

## 13. Conclusion

![Conclusion Metrics](figures/conclusion-metrics.png)

The study reconstructed changes in the trading behavior of the Ansem-associated wallet and fund movements across three networks on and after November 24, 2026.

Arbitrum cumulative inflow

**2,566,426.526045**

USDC

Bridgers swap requests

**2,566,421**

USDC

Corresponding BTC payouts

**42.238839**

BTC

Final consolidated balance

**43.86959895**

BTC · includes other inputs

**Key finding:** Cross-chain settlement and reconsolidation illustrate why fund-flow research must consider the transaction network rather than individual addresses alone.

The final balance is not a confirmed loss amount and does not establish an actor's identity or criminal liability.

## 14. References

- [Lookonchain](https://lookonchain.com/feeds/83961)
- [CoinDesk](https://www.coindesk.com/markets/2026/11/24/a-wallet-linked-to-popular-crypto-trader-ansem-sold-usd2-million-in-memecoins-as-his-namesake-token-cratered)
- [Bitquery](https://bitquery.io/investigations/ansem-solana-wallet-drain)
- [PublicAML](https://publicaml.org/ansem-wallet-drain/)
- [Relay Explorer](https://relay.link/)
- [Mempool.space](https://mempool.space/)

This report does not allege criminal conduct, negligence or legal liability by any named individual or organization.
