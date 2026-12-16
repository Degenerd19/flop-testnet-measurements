# FLOP testnet measurements · Degenerd

Independent GPU operator on the FLOP testnet. Same handle on GitHub and in the FLOP community chats.
I compare notes with other operators and share what I find.

## What we do

- **Mining with the official worker.** One GPU, one miner account, all addresses listed below.
- **Helping make the worker more reliable.** We investigate worker issues (sessions, data availability, settlements, transaction handling, calibration), report them upstream with on-chain evidence, and share fixes with other operators.
- **Measuring from the chain.** Every figure below comes from finalized blocks, read by our own indexer. We use no self-reported numbers.

## Our cards

Snapshot: 16 Dec 2026, about 21:00 UTC. G_n per hour is the 24-hour average.

| GPU | Model served | Miner address | Calibrated cap (GFLOP/s) | G_n per hour | G_n/h per GFLOP/s |
|---|---|---|---:|---:|---:|
| H100 SXM | Qwen3-14B | `5DCWpAi9CTaT2QALiHiiyEzWQCcd9SzAfK8ExRBNXu4kEiV3` | 468,870 | 90.5M | 193 |
| H100 SXM | Qwen3-14B | `5HJxdxY2r2CYkVn7rQY25V4znQYpvyYyt8sqMgg7N5oNQBCa` | 464,517 | 82.3M | 177 |
| RTX 5090 | Qwen3-8B | `5DySPpnhGjgVQakwreKxqmsQL4grFK5aThnE5Dr6U7fc7kE7` | 102,726 | 9.8M | 96 |
| RTX 3090 Ti | Qwen3-4B | `5GeJutPfvfBhuw5mk8bRMmpKU4LQuxMFpWjSmqBsr1nqXDw2` | 39,046 | 3.3M | 85 |
| RTX 3090 Ti | Qwen3-4B | `5GWUzoduj8GdNp7qv44TF5P6cRxHoJNAd2STJGQzNfjxn33p` | 38,513 | 3.1M | 81 |
| RTX 3090 Ti | Qwen3-4B | `5EPVdF3N8v58CrH41dMn4vauN7ffBq1zr3nZGcFJJntFNfqf` | 39,780 | 2.8M | 70 |
| RTX PRO 6000 Max-Q | Qwen3-14B | `5CK4NEQCA6d2FaMFXkN1Se4oFSkfnxvGpbVnUGsrkZ7y6SfV` | awaiting initial calibration | - | - |

## Fair play

- All the wallets listed here are ours and count as one participant, as the testnet rules say ("one participant, one score").
- Self-staking a miner with our own FLOP is allowed, and we disclose every such transfer below.
- Our accounts only move FLOP between themselves for stakes and transaction fees. They never buy sessions from our own miners: every session we serve comes from outside clients.
- We publish everything here so anyone can check it on chain.

## Transfers between our own accounts

- 16 Dec 2026, block 1,503,981: 25,000 FLOP sent from our RTX 3090 Ti account (`5GeJut…`) to our RTX PRO 6000 Max-Q account (`5CK4NE…`), which then self-staked 24,500 FLOP to register.

## How we measure

- **G_n**: `aggregate_gn` of `ComputeChannel.Settled` events in finalized blocks, attributed to the miner of each channel, over a rolling 24-hour window.
- **Calibrated cap**: `hwCalibration.benchmarkBurstCaps` (`capGflopsPerSec`) of each miner account.
- **G_n/h per GFLOP/s**: G_n per hour divided by the calibrated cap. This compares cards of very different sizes. On a healthy network, cards serving similar demand should land in a similar range.

## Community

- Issues and fixes we reported: [flop-labs/network issues by Degenerd19](https://github.com/flop-labs/network/issues?q=author%3ADegenerd19)
- [FlopChat](https://github.com/Degenerd19/flop-testnet-web-chat): unofficial web client to chat with independent testnet miners
- [flop-registry](https://github.com/Degenerd19/flop-registry): open registry of verified miner endpoints

Dated snapshots are kept in [JOURNAL.md](JOURNAL.md).

Questions or ideas to make the network run better are welcome: open an issue here or reach me as **Degenerd** in the FLOP community chats.
