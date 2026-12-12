# DRC-20

**DRC-20 — 4-byte tickers from genesis (block 4,600,000); 1, 2, 3, 5 and 6 byte tickers from activation height 6,495,900.**

DRC-20 is the fungible-token convention for [Doginals](https://thedoginalsexplorer.com) on Dogecoin: JSON `deploy`, `mint` and `transfer` operations written as inscriptions. This repository is the written specification of the rules that [The Doginals Explorer](https://thedoginalsexplorer.com) and [DPAYMARKET](https://doginals.store) index and enforce, taken line by line from the reference indexer.

- Full specification: [**SPEC.md**](SPEC.md)
- Reference indexer (Rust, MIT): <https://github.com/thedoginalsexplorer/indexers> — the 1–6 byte ticker change is commit [`328660a`](https://github.com/thedoginalsexplorer/indexers/commit/328660a51997350eeba8794caa79272d549d7b4e)
- Live explorer and public API: <https://thedoginalsexplorer.com>
- Mint and trade: <https://doginals.store>

## What changed: 1–6 byte tickers, activation height 6,495,900

| | Legacy 4-byte | 1–6 byte |
| --- | --- | --- |
| Ticker length | exactly 4 UTF-8 bytes | **1 to 6 UTF-8 bytes** |
| Ticker characters | any | any, except `\|` (used as a key separator by the indexer) |
| Case | case-insensitive | case-insensitive (unchanged) |
| Rules per length | — | **the same standard rules for every length** |
| Valid from | block 4,600,000 | 4-byte: block 4,600,000; 1, 2, 3, 5 and 6 byte: **block 6,495,900** |

Nothing changes for existing 4-byte tokens: their deploys, mints, transfers and balances are indexed exactly as before.

**Activation height: 6,495,900.** A deploy, mint or transfer naming a 1, 2, 3, 5 or 6 byte ticker counts only if it is inscribed at block height **≥ 6,495,900**. Any such operation inscribed before block 6,495,900 is **invalid and ignored**, so every 1–3, 5 and 6 byte token starts fresh at the activation height. The length is the ticker's UTF-8 byte length as inscribed, before case folding.

## Why 5-byte and 6-byte tickers

BRC-20 on Bitcoin started with 4-byte tickers and has since grown beyond them. UniSat's BRC-20 proposal [bp04 "Self Issuance Mechanism"](https://github.com/unisat-wallet/brc20-proposals/blob/main/bp04-self-mint/proposal.md) adopted **5-byte tickers** (so that indexers that are not ready simply ignore them), and BestInSlot's proposal [001 "6-byte Tickers with Limited Charset and Snipe Protection"](https://github.com/bestinslot-xyz/brc20-proposals/blob/main/001-6-byte-namespace/index.md) added **6-byte tickers** (see also the [BRC-20 protocol reference](https://docs.brc20.build/protocol/brc20), "Namespace isolation").

People were already deploying and minting 5-byte and 6-byte DRC-20 inscriptions on Dogecoin. A 4-byte-only indexer silently ignores them. DRC-20 follows the same direction as BRC-20 — longer tickers — so the Dogecoin ecosystem is at parity and those tokens are no longer invisible.

### Where DRC-20 matches BRC-20, and where it differs

| Topic | BRC-20 (UniSat / BestInSlot) | DRC-20 (1–6 byte) |
| --- | --- | --- |
| 5-byte tickers | Supported, introduced with the `self_mint` deploy option | Supported |
| 6-byte tickers | Supported, charset `^[A-Za-z0-9-]{6}$`, case-insensitive | Supported; any UTF-8 except `\|`, case-insensitive |
| Self-mint (`self_mint`) | Deployer-only minting; mint must be a child of the deploy | **Not part of DRC-20.** The field is ignored; minting is public |
| Pre-deploy / snipe protection (`predeploy`) | Required for 6-byte tickers, activates at a fixed height | **Not part of DRC-20.** There is no `predeploy` operation; first valid deploy wins |
| Activation | New namespaces switch on at a height | **Activation height 6,495,900** for 1, 2, 3, 5 and 6 byte tickers (anything earlier is invalid); 4-byte tickers from block 4,600,000 |
| 4-byte tokens | Legacy namespace, unchanged | Unchanged |
| 1–3 byte tickers | — | Accepted under the same rules |

So DRC-20 follows UniSat/BRC-20 on the *ticker length* direction. It deliberately does **not** copy BRC-20's extra 5-byte self-mint, 6-byte charset or pre-deploy mechanisms; every length uses the standard DRC-20 deploy / mint / transfer rules.

## Genesis and activation

The reference indexer reads every Dogecoin block from height **4,600,000** (the first inscription block). 4-byte tickers are valid from there. Tickers of 1, 2, 3, 5 and 6 bytes are valid only from block **6,495,900**; earlier operations on them are ignored, so the result does not depend on when an indexer started.

## Verified mainnet figures

From the live API (`GET /v1/drc20/tokens`) at block 6,495,897, just before the activation height, 2026-12-12:

| Ticker bytes | Tokens |
| ---: | ---: |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 71,761 |
| 5 | 0 |
| 6 | 0 |
| **Total** | **71,761** |

The 4-byte count includes `SUİ` (deployed at block 4,721,310 as the 4-byte tick `SUİ`). The `bytes` filter and facets count each token by its tick length as deployed, so `SUİ` is listed under 4 bytes even though its case-folded tick (`SUI` + U+0307) is 5 bytes. The 31 mints that named the 5-byte form `sui̇` before the activation height are not counted (17 valid mints remain).

Mint status across all tokens: 56,040 fully minted, 13,458 minting, 2,263 unminted.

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
