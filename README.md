# FlapJax Series 3 — Q110 audit (2026-11-28 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-28 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0x40e069c155f9bef11a8eca8a93afcb6f9b3a059c3225fc267c9e135deb632aed`
(ref `TSK-KV77EFDD`).
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 13 transfers, 245,000 FLAPJAX, 13 distinct
recipients, 3 distinct first-BNB-funder(s) evidenced.
Uncovered tx:
`0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f`.
