<p align="center"><img src="assets/banner.jpg" alt="Quintus: a classical temple on a post-quantum lattice"></p>

Post-quantum security for Robinhood Chain. Every wallet that has sent a transaction has already published its public key; Quintus starts with the keys.

[quintus.cloud](https://quintus.cloud) · [X @quintusvault](https://x.com/quintusvault) · [Code](https://github.com/quintuscloud/quintus) · [npm quintus-cli](https://www.npmjs.com/package/quintus-cli)

| Tool | What it does | What it never does |
|---|---|---|
| Vault | 24-word BIP-39 phrase (+ optional 25th word for a decoy vault) → ML-DSA-65 signing key and SLH-DSA-128s recovery key, NIST FIPS 204 / 205 | Send your phrase or keys anywhere. They live in the browser tab and are zeroed on wipe |
| Decoder | Turns raw calldata into a human-readable intent and flags unlimited approvals, NFT drainers, zero-slippage swaps and foreign recipients | Touch the network |
| Scanner | Checks whether an address's public key is already on-chain: Robinhood Chain, Ethereum, Base, Arbitrum and Bitcoin | Store the addresses you scan |
| Verifier | `quintus verify` recomputes a signed intent's digest and checks its 3,309-byte ML-DSA-65 signature | Trust the file it is given |

**Where it stands**

- Web app live at quintus.cloud: real key derivation, signing, decoding and a live scanner
- CLI on npm, `npx quintus-cli scan <address>` (also on GitHub Packages as `@quintuscloud/quintus-cli`): `scan`, `decode`, `verify`, `keygen`, `derive` (8 tests, including the official BIP-39 vector)
- Next: the vault contract on Robinhood Chain (key rotation, SLH-DSA recovery, duress lockdown). Then Phase 02, a scoped Guardian agent, and Phase 03, an MCP server
- Phase 01 engine internally audited. The vault contract is not deployed yet, so signed intents can't be executed on-chain. Nothing here is investment advice

**Logo**

| File | |
|---|---|
| [quintus-logo.jpg](logo/quintus-logo.jpg) | 1000×1000 |
| [quintus-mark-gold.png](logo/quintus-mark-gold.png) | 1024×1024, transparent |
| [quintus-mark-black.png](logo/quintus-mark-black.png) | 1024×1024, transparent |
| [quintus-mark-white.png](logo/quintus-mark-white.png) | 1024×1024, transparent |
| [quintus-mark.svg](logo/quintus-mark.svg) | vector |
