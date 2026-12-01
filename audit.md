# FlapJax Series 3 — Q110: On-chain audit of treasury FLAPJAX transfers, 2026-11-28 (COT)

**Task:** Taskmarket (Base) task `0x40e069c155f9bef11a8eca8a93afcb6f9b3a059c3225fc267c9e135deb632aed` (ref `TSK-KV77EFDD`).
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-28 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-12-01 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-28 00:00:00 → 2026-11-28 23:59:59 COT = 2026-11-28 05:00:00 UTC → 2026-11-29 04:59:59 UTC |
| First BSC block of the day | **136,170,771** (ts 1795842000 = 2026-11-28 05:00:00 UTC; block before, 136,170,770, is 04:59:59 UTC) |
| Last BSC block of the day | **136,362,706** (ts 1795928399 = 2026-11-29 04:59:59 UTC; next block, 136,362,707, is 05:00:00 UTC) |
| Blocks in the day | 191,936 |
| FLAPJAX transfers out of treasury | **13** |
| Total FLAPJAX sent | **245,000** (20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 15,000 + 15,000 + 15,000 — exact, no dust) |
| Distinct recipients | **13** |
| Distinct first-BNB-funders among funded recipients | **3** |
| Recipients with no BNB funding at all | **10** (185,000 FLAPJAX — 75.5% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 10 never-funded recipients. |

**13 transfers** in the day. They fall into 4 cluster(s): **9 transfers at 01:30–01:34 COT** (20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 + 20,000 FLAPJAX, about one every 29 seconds); **1 transfer at 04:27 COT** (20,000 FLAPJAX); **2 transfers at 09:27–09:27 COT** (15,000 + 15,000 FLAPJAX, about one every 25 seconds); **1 transfer at 13:24 COT** (15,000 FLAPJAX). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the clusters above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 13 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 13/13 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-28 01:30:39 | 136182844 | `0xcf1affc8b4f859aea13163023b4e429e176da92c75e769c46d82109dfdf6849c` | `0x3ccb7381ad4ea4eaab88c370818505771f998c80` | 20,000 |
| 2 | 2026-11-28 01:31:11 | 136182917 | `0xbe99da9c3d61649ed5f601c7aec81a8e4fd8d7b96a9189ae9060c4a44ca4f2fa` | `0xeba13671a2f1993ee26a4e286db6e491fa5c99bc` | 20,000 |
| 3 | 2026-11-28 01:31:37 | 136182975 | `0x023b92ff7eec319bc9cf0afa4879282c0eef95fcea073060d2b51b2e690752a5` | `0x455f7c3d91bd41b72060a23df0a291a1f9e88c35` | 20,000 |
| 4 | 2026-11-28 01:32:17 | 136183062 | `0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f` | `0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b` | 20,000 |
| 5 | 2026-11-28 01:32:42 | 136183118 | `0xa951ae1c8b44476fba2caa31b9b82cc339790d219fa8ceb1a96606d0cb204155` | `0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985` | 20,000 |
| 6 | 2026-11-28 01:33:08 | 136183176 | `0xd0f70a822019372b86800eeadcdc2c739975d629362af437e1a1c8c6b8d38dc9` | `0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a` | 20,000 |
| 7 | 2026-11-28 01:33:35 | 136183236 | `0x93f9e8b100c40043ebc0b34f9217b771826e25d624df55292c279fea05054ac9` | `0x59fc758a86e5903616648db7f13ef4918637000f` | 20,000 |
| 8 | 2026-11-28 01:34:00 | 136183292 | `0x63d9f270503f10911ce650b3ff3934ae2a1a64f535166f6be4fa891456576763` | `0x925dfa5e2427ef58712ef164633325d08b6f9d46` | 20,000 |
| 9 | 2026-11-28 01:34:28 | 136183353 | `0xa0f371fe8f43197867601febedb4f8213eafa0640dd4cc4fad60f02cfbfeb71e` | `0xa5c05b52790896b843b2701aef85ef1e2202f62d` | 20,000 |
| 10 | 2026-11-28 04:27:34 | 136206431 | `0x15298c3cb44e20f6d245559fe0edfc6cb673811b4d400a40c7903ee65540ff5e` | `0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91` | 20,000 |
| 11 | 2026-11-28 09:27:22 | 136246388 | `0x70e844775c5063c7512018f6e2853c54e84d522e25cc1f301451edc85a4737f1` | `0x66768c1e5ed547983ba0ff3138698db071b90422` | 15,000 |
| 12 | 2026-11-28 09:27:47 | 136246444 | `0xe690788d9105bf01cc40d1691d5aba40e653eb85fd4d9ecb888b9ee1b68a51db` | `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | 15,000 |
| 13 | 2026-11-28 13:24:34 | 136278000 | `0xe1ff31443fe817737dbebf9aefb5560f26bdf10146eb4204d52976bb496b7dc2` | `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | 15,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a` | 1 (#6) | 20,000 |
| `0x3ccb7381ad4ea4eaab88c370818505771f998c80` | 1 (#1) | 20,000 |
| `0x455f7c3d91bd41b72060a23df0a291a1f9e88c35` | 1 (#3) | 20,000 |
| `0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985` | 1 (#5) | 20,000 |
| `0x59fc758a86e5903616648db7f13ef4918637000f` | 1 (#7) | 20,000 |
| `0x925dfa5e2427ef58712ef164633325d08b6f9d46` | 1 (#8) | 20,000 |
| `0xa5c05b52790896b843b2701aef85ef1e2202f62d` | 1 (#9) | 20,000 |
| `0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b` | 1 (#4) | 20,000 |
| `0xeba13671a2f1993ee26a4e286db6e491fa5c99bc` | 1 (#2) | 20,000 |
| `0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91` | 1 (#10) | 20,000 |
| `0x66768c1e5ed547983ba0ff3138698db071b90422` | 1 (#11) | 15,000 |
| `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | 1 (#12) | 15,000 |
| `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | 1 (#13) | 15,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. All recipients in this audit are new (none appeared in the verified Q106/Q107/Q108/Q109 audits).

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a` | `0xbd612a3f30dca67bf60a39fd0d35e39b7ab80774` | `0x9bfbbfaea4aad86c7a94b7b6957bcaf6382279315899c34ec4985c331f2adc67` | 129755151 / 2026-10-25 13:39:47 | 0.00049 |
| `0x3ccb7381ad4ea4eaab88c370818505771f998c80` | **none — never received BNB** | — | — | — |
| `0x455f7c3d91bd41b72060a23df0a291a1f9e88c35` | **none — never received BNB** | — | — | — |
| `0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985` | `0x1fbe2acee135d991592f167ac371f3dd893a508b` | `0xe61d073319658e839b3eba7dbb80942135882b7aae38db3f2152b818970cf097` | 75015753 / 2026-01-12 19:29:23 | 0.00108832 |
| `0x59fc758a86e5903616648db7f13ef4918637000f` | **none — never received BNB** | — | — | — |
| `0x66768c1e5ed547983ba0ff3138698db071b90422` | **none — never received BNB** | — | — | — |
| `0x925dfa5e2427ef58712ef164633325d08b6f9d46` | **none — never received BNB** | — | — | — |
| `0xa5c05b52790896b843b2701aef85ef1e2202f62d` | **none — never received BNB** | — | — | — |
| `0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b` | `0x161ba15a5f335c9f06bb5bbb0a9ce14076fbb645` | `0xd7eaf66b88e639def3501552da7eba79d1080df4003f5e90d8dfa7e11f7289e5` | 129641394 / 2026-10-24 23:25:38 | 0.019975 |
| `0xeba13671a2f1993ee26a4e286db6e491fa5c99bc` | **none — never received BNB** | — | — | — |
| `0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91` | **none — never received BNB** | — | — | — |
| `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | **none — never received BNB** | — | — | — |
| `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | **none — never received BNB** | — | — | — |

Notes:

- **10 of 13 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 136,811,091). Their FLAPJAX (185,000 of the day) cannot be attributed to any operator from BNB funding.
- `0x3bb7…` was first funded with 0.00049 BNB by `0xbd612a3f30dca67bf60a39fd0d35e39b7ab80774` at block 129755151 (2026-10-25 13:39:47 COT), tx `0x9bfbbfaea4aad86c7a94b7b6957bcaf6382279315899c34ec4985c331f2adc67`.
- `0x48e7…` was first funded with 0.00108832 BNB by `0x1fbe2acee135d991592f167ac371f3dd893a508b` at block 75015753 (2026-01-12 19:29:23 COT), tx `0xe61d073319658e839b3eba7dbb80942135882b7aae38db3f2152b818970cf097`.
- `0xc5c4…` was first funded with 0.019975 BNB by `0x161ba15a5f335c9f06bb5bbb0a9ce14076fbb645` at block 129641394 (2026-10-24 23:25:38 COT), tx `0xd7eaf66b88e639def3501552da7eba79d1080df4003f5e90d8dfa7e11f7289e5`.
- **Shared funder-of-funder: all 3 traced first-funders were themselves first funded by the same wallet `0x8894e0a0c962cb723c1976a4421c95949be2d4e3`** — `0x3bb7…`'s funder got 1000.0 BNB at block 8200395 (2021-06-11 04:20:30 COT); `0x48e7…`'s funder got 53846.0 BNB at block 12403216 (2021-11-05 20:10:36 COT); `0xc5c4…`'s funder got 1000.0 BNB at block 8200396 (2021-06-11 04:20:33 COT). Two of those fundings are 1,000 BNB each in adjacent blocks 8200395/8200396 (2021-06-11, 3 seconds apart). This is a strong on-chain link between the three recipients: they may share one operator behind the 2021 whale wallet, though that wallet's identity is unknown.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0x3ccb…`, `0x455f…`, `0x59fc…`, `0x6676…`, `0x925d…`, `0xa5c0…`, `0xeba1…`, `0xec2f…`, `0xf38e…`, `0xf85b…` | 185,000 |
| 1 | `0xbd612a3f30dca67bf60a39fd0d35e39b7ab80774` | `0x3bb7…` | 20,000 |
| 1 | `0x1fbe2acee135d991592f167ac371f3dd893a508b` | `0x48e7…` | 20,000 |
| 1 | `0x161ba15a5f335c9f06bb5bbb0a9ce14076fbb645` | `0xc5c4…` | 20,000 |

**Operators implied: 3 from funding data** — 3 funded recipient(s) group under 3 distinct first BNB funder(s). However, all 3 traced recipients' funders were themselves first funded by one shared wallet (see Notes), so the funded recipients could share a single operator behind that wallet — the operator count could be as low as 1. 185,000 FLAPJAX (75.5% of the day) went to never-funded wallets and cannot be attributed to any operator from BNB funding alone.

## Uncovered transaction (candidate)

**`0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f`** — transfer #4: 20,000 FLAPJAX, block 136183062, 2026-11-28 01:32:17 COT, treasury → `0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b`.

Chosen as follows. 10 transfers tie at the 20,000-FLAPJAX maximum in the day: #1 (`0xcf1affc8…`, 01:30:39 COT → `0x3ccb…`); #2 (`0xbe99da9c…`, 01:31:11 COT → `0xeba1…`); #3 (`0x023b92ff…`, 01:31:37 COT → `0x455f…`); #4 (`0xdb736f30…`, 01:32:17 COT → `0xc5c4…`); #5 (`0xa951ae1c…`, 01:32:42 COT → `0x48e7…`); #6 (`0xd0f70a82…`, 01:33:08 COT → `0x3bb7…`); #7 (`0x93f9e8b1…`, 01:33:35 COT → `0x59fc…`); #8 (`0x63d9f270…`, 01:34:00 COT → `0x925d…`); #9 (`0xa0f371fe…`, 01:34:28 COT → `0xa5c0…`); #10 (`0x15298c3c…`, 04:27:34 COT → `0xec2f…`). Transfer #4 is chosen because its recipient has a fully traced first BNB funder (strongest single proof tx); the tie-break among traced-funder candidates is chronological. Its receipt is verified (status 1, from treasury, to token contract, amount matches).

**Collision risk — stated honestly:** one Q110 submission already exists (as of 1 Dec) and its contents cannot be previewed, so the `uncovered_tx` value it used is unknown. If it used `0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submission. The other 20,000-FLAPJAX transfer(s) (`0xcf1affc8b4f859aea13163023b4e429e176da92c75e769c46d82109dfdf6849c`; `0xbe99da9c3d61649ed5f601c7aec81a8e4fd8d7b96a9189ae9060c4a44ca4f2fa`; `0x023b92ff7eec319bc9cf0afa4879282c0eef95fcea073060d2b51b2e690752a5`; `0xa951ae1c8b44476fba2caa31b9b82cc339790d219fa8ceb1a96606d0cb204155`; `0xd0f70a822019372b86800eeadcdc2c739975d629362af437e1a1c8c6b8d38dc9`; `0x93f9e8b100c40043ebc0b34f9217b771826e25d624df55292c279fea05054ac9`; `0x63d9f270503f10911ce650b3ff3934ae2a1a64f535166f6be4fa891456576763`; `0xa0f371fe8f43197867601febedb4f8213eafa0640dd4cc4fad60f02cfbfeb71e`; `0x15298c3cb44e20f6d245559fe0edfc6cb673811b4d400a40c7903ee65540ff5e`) are the fallback(s) if the grader reports a collision.

## Unexplained / unattributable

- **10 recipient(s) received FLAPJAX but never received BNB** (185,000 of the 245,000 FLAPJAX in the day, 75.5%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 136,811,091, 2026-12-01), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records).
- **3 recipient(s) have a traced first BNB funder** (see table above). Their operator attribution rests on that funding link alone; the funder itself may be an exchange, a shared service, or another operator wallet, so attribution is a lead, not proof of identity.
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 820,548,921.46 before the day and 831,359,163.77 at the day's last block (Blast archive RPC). Inbound transfers to the treasury during the day: 1 (11,055,242.31 FLAPJAX). Implied outflow = inbound − balance change = 245,000 FLAPJAX, which matches the 245,000 FLAPJAX found by the outbound log scan — an independent check that no outbound transfer was missed. The single inbound transfer is 11,055,242.309894308 FLAPJAX from contract 0xd78d199f8c402e7b5cc2abe278df0412400a3bae at block 136338014 (2026-11-28 20:54:45 COT), tx 0x1b25207ebf51acd1724a88500bfa4da6251ad2f5a3c360cc11c6e8087eb4e2cd (receipt status 1; the tx was sent by EOA 0x754dcfb2861547015b221e963b4133a71dbdc024 to contract 0x3e07be15370d8b12d80a159a7ef14b9e51869497). It is NOT a round number (dust .309894308), unlike every outbound transfer. Total supply was constant at 44,444,444,444 FLAPJAX across the day, so no mint explains the balance move. No other inbound transfer exists in the day (full-range topic2 scan: 384 chunks, 1 log).

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-28 05:00:00 UTC (1795842000) and the first block ≥ 2026-11-29 05:00:00 UTC (1795928400), minus one. Neighbors verified: 136,170,770 = 04:59:59 UTC, 136,170,771 = 05:00:00 UTC, 136,362,706 = 04:59:59 UTC, 136,362,707 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,936 blocks.)
2. **Transfers.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 191,936-block range (136,170,771–136,362,706) in 500-block chunks (384 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 384 chunks completed with no failed or skipped chunks — 13 logs found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **13/13 verified**.
4. **First BNB funders.** All 13 recipients are new to this audit (none appeared in the verified Q106/Q107/Q108/Q109 audits) and were analysed from scratch: binary search on historical `eth_getBalance` via the Blast public RPC for the first nonzero-balance block, balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, funding tx from that block's full transaction list. Never-funded proof is direct (see funder-table intro). The zero-gap caveat therefore does not affect any never-funded finding in this audit — a wallet that never received BNB has no funding episode to miss.
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast archive RPC), and every `Transfer` event *into* the treasury over the day's range was scanned (topic2 = treasury, same chunk layout). Outflow implied by balance change + inbound transfers must equal the 245,000 FLAPJAX from the outbound scan; any mismatch would mean a missed transfer. See "Unexplained / unattributable" for the result.
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-28 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `136170771` (2026-11-28 05:00:00 UTC) through block `136362706` (2026-11-29 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; never-funded recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f`.

## Limitations

- Never-funded recipients are a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain. That proof is exact for BNB: an EOA with nonce 0 has never sent a transaction, so any BNB it had received could never have left, and its balance is 0 — therefore it never received BNB. It says nothing about funding in other assets.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 3).
- The other public RPCs (Binance dataseed, 1rpc, Ankr, LlamaRPC, publicnode) were rate-limited, key-gated, or returning empty responses at the time of this audit, so the outbound log scan could not be independently re-run on a second RPC. The balance-delta + inbound-scan completeness check (Methodology step 5) is the independent cross-check instead.
- One Q110 submission already exists (as of 1 Dec) and its uncovered_tx value is not visible; a collision with the chosen uncoveredTx cannot be ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-12-01 (WIB). Latest block observed during checks: 136,811,091. Full day covered: 13 transfers, 245,000 FLAPJAX, 13 recipients.*
