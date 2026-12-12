# DRC-20

**DRC-20 — 1 to 6 byte tickers, indexed from genesis (block 4,600,000).**

DRC-20 is the fungible-token convention for [Doginals](https://thedoginalsexplorer.com) on Dogecoin: JSON `deploy`, `mint` and `transfer` operations written as inscriptions. This repository is the written specification of the rules that [The Doginals Explorer](https://thedoginalsexplorer.com) and [DPAYMARKET](https://doginals.store) index and enforce, taken line by line from the reference indexer.

- Full specification: [**SPEC.md**](SPEC.md)
- Reference indexer (Rust, MIT): <https://github.com/thedoginalsexplorer/indexers> — the 1–6 byte ticker change is commit [`328660a`](https://github.com/thedoginalsexplorer/indexers/commit/328660a51997350eeba8794caa79272d549d7b4e)
- Live explorer and public API: <https://thedoginalsexplorer.com>
- Mint and trade: <https://doginals.store>

## What changed: 1–6 byte tickers

| | Legacy 4-byte | 1–6 byte |
| --- | --- | --- |
| Ticker length | exactly 4 UTF-8 bytes | **1 to 6 UTF-8 bytes** |
| Ticker characters | any | 4 bytes: any (unchanged). 1–3, 5, 6 bytes: `A–Z a–z 0–9 -` |
| Case | case-insensitive | case-insensitive (unchanged) |
| Rules per length | — | **the same standard rules for every length** |
| Indexed from | block 4,600,000 | block 4,600,000 (full replay) |

Nothing changes for existing 4-byte tokens: their deploys, mints, transfers and balances are indexed exactly as before, including tickers that contain `|`. The new rule only makes the 1–3, 5 and 6 byte deployments that were already inscribed on Dogecoin visible, mintable and tradable, as long as their tickers use `A–Z a–z 0–9 -`. That keeps out lookalikes such as `DOGI` spelled with a Cyrillic `о`, which a 4-byte-only index never had to deal with.

## Why 5-byte and 6-byte tickers

BRC-20 on Bitcoin started with 4-byte tickers and has since grown beyond them. UniSat's BRC-20 proposal [bp04 "Self Issuance Mechanism"](https://github.com/unisat-wallet/brc20-proposals/blob/main/bp04-self-mint/proposal.md) adopted **5-byte tickers** (so that indexers that are not ready simply ignore them), and BestInSlot's proposal [001 "6-byte Tickers with Limited Charset and Snipe Protection"](https://github.com/bestinslot-xyz/brc20-proposals/blob/main/001-6-byte-namespace/index.md) added **6-byte tickers** (see also the [BRC-20 protocol reference](https://docs.brc20.build/protocol/brc20), "Namespace isolation").

People were already deploying and minting 5-byte and 6-byte DRC-20 inscriptions on Dogecoin. A 4-byte-only indexer silently ignores them. DRC-20 follows the same direction as BRC-20 — longer tickers — so the Dogecoin ecosystem is at parity and those tokens are no longer invisible.

### Where DRC-20 matches BRC-20, and where it differs

| Topic | BRC-20 (UniSat / BestInSlot) | DRC-20 (1–6 byte) |
| --- | --- | --- |
| 5-byte tickers | Supported, introduced with the `self_mint` deploy option | Supported |
| 6-byte tickers | Supported, charset `^[A-Za-z0-9-]{6}$`, case-insensitive | Supported, same charset, case-insensitive |
| 1–3 and 5 byte charset | — | Same charset, `A–Z a–z 0–9 -` |
| Self-mint (`self_mint`) | Deployer-only minting; mint must be a child of the deploy | **Not part of DRC-20.** The field is ignored; minting is public |
| Pre-deploy / snipe protection (`predeploy`) | Required for 6-byte tickers, activates at a fixed height | **Not part of DRC-20.** There is no `predeploy` operation; first valid deploy wins |
| Activation | New namespaces switch on at a height | **No activation height.** One rule set, applied from the first inscription block, 4,600,000 |
| 4-byte tokens | Legacy namespace, unchanged | Unchanged |
| 1–3 byte tickers | — | Accepted under the same rules |

So DRC-20 follows UniSat/BRC-20 on the *ticker length* direction. It copies BRC-20's 6-byte charset, for every new length, and deliberately does **not** copy the 5-byte self-mint or pre-deploy mechanisms; every length uses the standard DRC-20 deploy / mint / transfer rules.

## Genesis: indexed from block 4,600,000

The reference indexer reads every Dogecoin block from height **4,600,000** (the first inscription block) and replays all DRC-20 state from there with a single rule set. State is rebuilt in shadow trees and swapped in at the chain tip. The 1–6 byte update was a full replay from genesis (≈20.7 hours on mainnet) so that results do not depend on when an indexer started.

## Verified mainnet figures

From the reference indexer's 1–6 byte replay and the live API (`GET /v1/drc20/tokens`), 2026-12-12:

| Ticker bytes | Tokens |
| ---: | ---: |
| 1 | 56 |
| 2 | 767 |
| 3 | 1,927 |
| 4 | 71,760 |
| 5 | 525 |
| 6 | 460 |
| **Total** | **75,495** |

Replay totals: **156,751,425** activity events recorded, **154,577,690** operations applied, **2,173,735** transfers settled. Mint status across all tokens: 58,423 fully minted, 13,935 minting, 3,137 unminted.

Re-check any time:

```sh
curl -s 'https://thedoginalsexplorer.com/v1/drc20/tokens?limit=1' | jq '.total, .facets'
```

## References

- UniSat BRC-20 proposal bp04, self-issuance and 5-byte tickers: <https://github.com/unisat-wallet/brc20-proposals/blob/main/bp04-self-mint/proposal.md>
- BestInSlot BRC-20 proposal 001, 6-byte tickers: <https://github.com/bestinslot-xyz/brc20-proposals/blob/main/001-6-byte-namespace/index.md>
- BRC-20 protocol reference: <https://docs.brc20.build/protocol/brc20>
- UniSat BRC-20 indexer library: <https://github.com/unisat-wallet/libbrc20-indexer>
- UniSat developer docs: <https://docs.unisat.io/>
- DRC-20 reference indexer: <https://github.com/thedoginalsexplorer/indexers>
- The Doginals Explorer: <https://thedoginalsexplorer.com> · DPAYMARKET: <https://doginals.store>

## License

[MIT](LICENSE)
