# Tacit — One-Page Technical Explainer

A single, self-contained HTML page summarizing the complete **Tacit** protocol stack directly from primary upstream sources (`github.com/z0r0z/tacit`, `SPEC.md`, `docs/DEPLOYMENTS.md`, `docs/TAC.md`, `docs/TACIT-BLOCKS.md`, and `tacit.finance`).

Built for [POIDH Bounty #1578 (Base on-chain #592): Build the Definitive One-Page Tacit Explainer](https://poidh.xyz/base/bounty/1578).

## What It Covers

- **Architecture Diagram (SVG):** Bitcoin L1 Taproot envelopes ⇄ 24-confirmation SP1 reflection ⇄ immutable Ethereum `ConfidentialPool` ⇄ Tacit Chain zk-rollup, plus complementary Secret Sats & EVM Pool fixed-circuit pools.
- **Interactive "Follow One Note" Walkthrough:** Trace a single confidential note across issuance, reflection, private DeFi, Tacit Chain hops, and `sp1-helios` return to Bitcoin.
- **Interactive Ledger Observer Lens + Hidden vs. Public Matrix:** Inspect exactly what a Bitcoin L1 observer, Ethereum L1 observer, SP1 prover/relayer, or Tacit Chain observer can and cannot see.
- **Assets & DeFi Surface:** TAC (21M fixed supply born on Bitcoin block 948,242, `TacitGasRelay`, `TacBuyback`, governance), `cBTC` (1.5× wstETH escrow), `cUSD` (150%/130% CDP), `tETH`/`cETH`, `FarmManager` (`wTAC`), and prover-blind `OP_SWAP_BLIND` batches.
- **Honest Trust Model & Mainnet Reference Table:** Verified CREATE3 contract addresses, SP1 verifying keys, TAC genesis tx, and the live settled ETH→BTC→ETH round-trip transactions.

## Run Locally

Zero dependencies and zero build step — open `index.html` in any browser or serve statically:

```sh
python3 -m http.server 8000
```

## License

MIT — see [LICENSE](./LICENSE).
