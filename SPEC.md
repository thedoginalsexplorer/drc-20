# DRC-20 Specification

Status: live on Dogecoin mainnet. Ticker length: **1 to 6 UTF-8 bytes**.
Genesis: **block 4,600,000**.

This document describes exactly what the reference indexer ([thedoginalsexplorer/indexers](https://github.com/thedoginalsexplorer/indexers), `crates/indexer/src/lib.rs` and `drc20_replay.rs`) accepts. Where it says "invalid", the operation is ignored: it does not change any balance and does not reserve a ticker. Key words MUST/MAY are used as in RFC 2119.

## 1. Motivation and relation to BRC-20

BRC-20 (Bitcoin) began with 4-byte tickers and later added longer ones. UniSat's proposal [bp04](https://github.com/unisat-wallet/brc20-proposals/blob/main/bp04-self-mint/proposal.md) introduced 5-byte tickers (isolated from existing assets, ignored by indexers that are not ready), and BestInSlot's [proposal 001](https://github.com/bestinslot-xyz/brc20-proposals/blob/main/001-6-byte-namespace/index.md) introduced 6-byte tickers (see also the [BRC-20 reference](https://docs.brc20.build/protocol/brc20), "Namespace isolation"). 5-byte and 6-byte DRC-20 tokens were already being inscribed on Dogecoin, so DRC-20 accepts tickers of **1 to 6 UTF-8 bytes** and replays all history from genesis.

Differences from BRC-20, stated explicitly:

- DRC-20 has **no `self_mint`** option. The `self_mint` key, if present, is ignored; anyone may mint.
- DRC-20 has **no `predeploy`** operation and **no activation height** per length.
- DRC-20 uses BRC-20's 6-byte charset, `A–Z a–z 0–9 -`, for **every length except 4** (1–3, 5 and 6 bytes). 4-byte tickers keep the legacy rule: any characters.
- All ticker lengths follow the same deploy / mint / transfer rules.
- 4-byte behavior is unchanged from the legacy 4-byte rule.

## 2. Inscription envelope (Doginals)

DRC-20 operations are Doginals inscriptions, read as the Dogecoin ord reference reads them:

1. The envelope is in the **scriptSig of input 0** (`vin[0].script_sig`) of the revealing transaction. The script is a sequence of data pushes: `"ord"`, the number of pieces, the content type, then `<piece-index> <data>` pairs counting down to 0. Any non-push opcode makes the script undecodable (no inscription). OP_PUSHDATA2/4 lengths are read with ord-dogecoin's quirk (opcode byte as low length byte), so large pushes normally do not decode.
2. A body split over several pieces may continue in following transactions: the next transaction's input 0 spends the previous transaction of the chain. The inscription id is `<first txid>i0`.
3. The content type is the UTF-8 string of the third push; a missing or non-UTF-8 type is the empty string.
4. A transaction whose inputs already carry an inscription on their very first satoshi (offset 0) cannot reveal a new inscription.
5. The inscription lives on the first satoshi of the completing transaction's inputs. It only counts as created where that satoshi lands in an output **with a standard address** (offset 0 in that output). If it lands in the fee, or in an output with no address (for example OP_RETURN), the inscription is lost to DRC-20: a deploy / mint / transfer there is **not an operation**. The *owner* below is that output's address.

## 3. Content rules

An inscription is a DRC-20 operation candidate when **all** hold:

- content type **starts with** `text/plain` or `application/json` (so `text/plain;charset=utf-8` is accepted);
- body is at least **40 bytes** long;
- body is valid UTF-8 and parses as a single JSON value (the whole body; trailing garbage is invalid), as serde_json 1.x parses it with default settings: a lone surrogate escape (`"\ud800"`), a number that overflows f64 (`1e400`) or nesting deeper than 127 anywhere in the body, ignored fields included, makes it invalid; a duplicated key keeps its last value;
- `"p"` is the string `"drc-20"` (exact, lowercase);
- `"op"` is the string `"deploy"`, `"mint"` or `"transfer"` (exact, lowercase);
- every field the operation requires is a JSON **string**.

Unknown extra fields are ignored. Numbers must be written as strings (`"max":"21000000"`); a JSON number in a required field makes the operation invalid.

### 3.1 Ticker

- `tick` is measured in **UTF-8 bytes** exactly as inscribed (no trimming): **1 ≤ length ≤ 6**.
- **4-byte tickers: any characters**, exactly as in the legacy 4-byte index. That includes `|`, spaces and non-ASCII characters (`ébc`, `DOG|`, `||||`).
- **1–3, 5 and 6 byte tickers: only `A–Z`, `a–z`, `0–9` and `-`** (BRC-20's 6-byte charset). Any other character makes the operation invalid, and an invalid deploy reserves nothing.
- Why the charset: with 4 bytes, a lookalike of a 4-letter ticker cannot exist, because `DOGI` already uses all 4 bytes and any copy with a Cyrillic `о`, a fullwidth `ｏ` or a zero-width space is 5 or 6 bytes. Accepting any characters at 5 and 6 bytes would let anyone mint a fake `DOGI`, `DOGE` or `PEPE`. More than half of the 100 most-held 5-byte and 6-byte tickers in the 1–6 byte replay are such lookalikes or carry invisible characters.
- `|` is a separator in the indexer's storage keys. 4-byte ticks that contain it are kept by escaping it in the key (or keying on the hex of the canonical form); it is a storage detail, not a protocol rule.
- Ticks are **case-insensitive**, including Unicode letters: the canonical form is `lowercase(tick)` followed by ASCII-uppercase. For example `φOG` and `ΦOG` are one token, and `dogi` / `DOGI` / `DogI` are one token (`DOGI`).
- Every operation uses the canonical form; the token page and API fold the looked-up tick the same way.
- A 4-byte tick and a tick of another length are **never the same token**, even when their canonical forms match. The Kelvin sign `K` (U+212A, 3 bytes) lowercases to ASCII `k`, so `Ka` (4 bytes) and `KA` (2 bytes) both fold to `KA`. The storage key includes the length class (4 bytes or not), so neither can erase the other.

### 3.2 Amounts

Amount strings (`max`, `lim`, `amt`) are decimal:

- surrounding whitespace is trimmed; empty is invalid; a leading `-` is invalid; there is no `+`, exponent or thousands separator;
- at most one `.`; the integer part is required and ASCII digits only (so `.5` is invalid); the fractional part, if present, is ASCII digits (a bare trailing `.` is allowed) and **at most `dec` digits**;
- the value is stored as an unsigned integer scaled by 10^`dec`; overflow is invalid.

## 4. Operations

### 4.1 deploy

```json
{"p":"drc-20","op":"deploy","tick":"cheems","max":"696969690","lim":"69420","dec":"18"}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `tick` | yes | 1–6 byte ticker, see §3.1 |
| `max` | yes | maximum supply |
| `lim` | no | per-mint limit; default = `max` |
| `dec` | no | decimals; default **18** |

Valid iff all hold:

1. the canonical tick has **not been deployed before** (the first *valid* deploy wins; an invalid deploy does not reserve the tick);
2. `dec`, if present as a string, parses as an integer 0–**18** (a non-numeric string is invalid; a non-string `dec` is treated as absent → 18);
3. `max` > 0 and `max` ≤ 18,446,744,073,709,551,615 whole tokens (u64::MAX), i.e. ≤ u64::MAX × 10^dec after scaling;
4. `lim` (or `max` if absent or not a string) > 0 and ≤ the same cap.

Effect: the token is created with `minted = 0`. The deploy inscription's id, txid, deployer address, height and block time are recorded.

### 4.2 mint

```json
{"p":"drc-20","op":"mint","tick":"cheems","amt":"69420"}
```

Valid iff the token exists, `amt` parses with the token's `dec`, `amt` > 0, `amt` ≤ `lim`, and `minted` < `max`.

Effect: the credited amount is `min(amt, max − minted)` (**the last mint is partial**, not rejected); it is added to `minted` and to the owner's overall balance. The mint is credited to the owner of the output (§2.5), not necessarily the person who paid for it. Mints at the same height are applied in block transaction order, so **first is first**.

### 4.3 transfer (inscribe)

```json
{"p":"drc-20","op":"transfer","tick":"cheems","amt":"1000"}
```

Valid iff the token exists, `amt` parses, 0 < `amt` ≤ `max`, the owner already has a balance of the token, and `available = overall − transferable` ≥ `amt`.

Effect: `transferable` of the owner increases by `amt` and the inscription becomes a *transfer lock* (token, amount, owner). Balances are **not** moved yet. A transfer inscription for more than the available balance is invalid and never becomes a lock.

### 4.4 Settlement (first spend)

A transfer lock settles the **first time its inscription moves** (the satoshi carrying it is spent in a later transaction, following ordinal sat flow through inputs and outputs):

- the amount leaves the owner's `overall` and `transferable`, and is added to the `overall` of the address of the output that receives the inscription;
- if the inscription goes to the **fee** or to an output with **no address**, the amount **returns to the original owner**;
- if at settlement the owner no longer has `overall ≥ amount` and `transferable ≥ amount`, the lock is dropped and nothing moves;
- once settled (or dropped) the lock is gone; later moves of that inscription do nothing. Sending to oneself is a normal settlement.

Within a transaction, events follow output order and, within an output, satoshi offset; a creation sorts before a move at the same offset.

## 5. State and ordering

Per token: `max`, `minted`, `lim`, `dec`. Per (address, token): `overall`, `transferable`; `available = overall − transferable`. Per transfer lock: inscription id, token, amount, owner.

Operations are applied in chain order: ascending block height, then transaction index within the block, then output / offset within the transaction. Reorgs roll back every state change together with the activity it produced.

Activity events recorded per token (newest first): `deploy`, `mint`, `inscribe-transfer`, `transfer`, each with amount, from / to, inscription id, txid, height and time.

Implementation note (edge case): in the live block hook, a transfer inscription completed by a reveal chain that spans more than one transaction is settled to its own creating address immediately (net effect: no balance change, lock released), while the full replay tracks it until its first real spend. Both agree for the normal single-transaction transfer inscription, and the published figures come from the replay.

## 6. Genesis and replay

- **Genesis / first inscription height: 4,600,000.** The indexer reads every block from this height. There is no per-length activation height.
- A replay rebuilds all DRC-20 state from genesis into shadow trees and swaps them in at the tip after checking the replayed blocks are still the chain.
- The current rules include: transfer inscriptions spent as fee return to their sender; deploys above u64::MAX whole tokens are invalid; ticks match without regard to Unicode case; tickers are **1 to 6 UTF-8 bytes** (legacy tickers were exactly 4); 4-byte tickers allow any characters and the other lengths allow `A–Z a–z 0–9 -`, with the standard rules for every length, from block 4,600,000.
- Compared with the legacy 4-byte index, the 1–6 byte rules add the 1–3, 5 and 6 byte tokens whose tickers use `A–Z a–z 0–9 -`. **Every 4-byte token and balance is untouched**, including ticks that contain `|`. The previous index keeps being served until the replay finishes.
- Compared with the first 1–6 byte replay (any characters except `|`), the charset removes 623 non-ASCII 1–3, 5 and 6 byte tokens (about 1,074 holder slots; the largest are `㍿`, 220, and `ðOGI`, 62) and restores the 4-byte `|` tokens. Figures in §7 are from the first replay until it is re-run.

## 7. Verified mainnet figures (1–6 byte replay, 2026-12-12)

| Ticker bytes | Tokens |
| ---: | ---: |
| 1 | 56 |
| 2 | 767 |
| 3 | 1,927 |
| 4 | 71,760 |
| 5 | 525 |
| 6 | 460 |
| **Total** | **75,495** |

Replay: 156,751,425 activity events; 154,577,690 operations applied; 2,173,735 transfers settled; 74,359 s. Mint status: 58,423 completed, 13,935 minting, 3,137 unminted.

## 8. Public API (reference implementation)

Base: `https://thedoginalsexplorer.com`. All amounts are decimal strings of raw integers scaled by 10^`decimals`.

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/drc20/tokens` | List tokens. Query: `q` (tick substring), `bytes` (`1`…`6`, `5,6`, `5-6`, `non4`), `status` (`minting`, `completed`, `unminted`), `sort` (`minted` default, `holders`, `newest`, `oldest`, `mints`, `tick`, `za`, `bytes`), `order=asc`, `page`, `limit`. Returns `total`, `tokens` and `facets` (counts per byte length and mint status) |
| `GET /v1/drc20/token/:tick` | One token with holders, deploy record and `bytes` (tick case-insensitive) |
| `GET /v1/drc20/token/:tick/holders` | Holders |
| `GET /v1/drc20/token/:tick/activity` | Deploys, mints and transfers, newest first (`page`, `limit` ≤ 100, default 25) |

While a replay is running DRC-20 routes answer 503 "replay in progress" unless an earlier completed version can still be served.

## 9. Conformance tests

The reference indexer's unit tests cover: 1-byte through 6-byte deploy / mint / transfer, rejection of 7-byte ticks and of non-`A–Z a–z 0–9 -` characters outside 4 bytes, acceptance of 4-byte ticks with `|`, decimals and scale enforcement, limit and supply enforcement (including the partial last mint), transfer lock vs. available balance, and redirect-to-sender on an empty destination. See `crates/indexer/src/lib.rs` (tests `drc20_*`).

## 10. References

- UniSat BRC-20 proposal bp04 (self issuance, 5-byte tickers): <https://github.com/unisat-wallet/brc20-proposals/blob/main/bp04-self-mint/proposal.md>
- BestInSlot BRC-20 proposal 001 (6-byte tickers): <https://github.com/bestinslot-xyz/brc20-proposals/blob/main/001-6-byte-namespace/index.md>
- BRC-20 protocol reference: <https://docs.brc20.build/protocol/brc20>
- UniSat BRC-20 indexer library: <https://github.com/unisat-wallet/libbrc20-indexer>
- UniSat developer docs: <https://docs.unisat.io/>
- Reference indexer: <https://github.com/thedoginalsexplorer/indexers> (1–6 byte ticker commit <https://github.com/thedoginalsexplorer/indexers/commit/328660a51997350eeba8794caa79272d549d7b4e>)
- Explorer: <https://thedoginalsexplorer.com> · Market: <https://doginals.store>
