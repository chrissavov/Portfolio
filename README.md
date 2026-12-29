# Christopher Savov

## About me
Hi! My name is Christopher and I am a Web3 Engineer and Security Researcher focusing on Solidity and the EVM. I was introduced to the web3 world in 2024 and started competing in security contests in 2025.

Below you can find my audit contest results and the web3 products I have built.

I also have Rust and SVM knowledge, but have no competitive results so far outside of CodeHawks' First Flights.

Follow me on X: https://x.com/chrissavov

## Public audit contests

| Platform | Date | Protocol | Findings | Notes | Report |
| -------- | ---- | -------- | -------- | ----- | ------ |
| Cantina | February 2025 | DefiApp | 1 H | | [Link](https://cantina.xyz/portfolio/8410dfc1-a319-4bb0-be1c-bc92a25e57a9) |
| Cantina | April 2025 | OP Labs interop | 1 L - 2 I | 3/432 | N/A |
| Cantina | November 2026 | Morpho Midnight Adapter | 3 I | | [Link](https://github.com/morpho-org/vault-v2/blob/8353eb969f896d9bb1812171ba1f7ab6560b498c/audits/2026-11-23-midnight-adapter-competition-cantina.pdf) |
| Immunefi | November 2026 | Plether | 1 C | | [Link](https://drive.google.com/file/d/1xmNgA5B6c9RORq_tgUP4UIqnTeGhtlIy/view) |
| Immunefi | December 2026 | Polyester | 1 C - 1 H | | N/A |

## Development work

### [Covalence Protocol](https://covalence.fi/)
**Lead Smart Contract & Protocol Engineer** | May 2026 - Present | HyperEVM | Live on testnet, pre-mainnet

A multi-collateral CDP stablecoin protocol, built as a heavily extended fork of Liquity V1. Users lock HYPE or kHYPE to mint the CUSD stablecoin, and a Stability Pool with an ERC-4626 receipt token absorbs liquidations. Client engagement via De-centraX.

- **Smart contracts:** wrote about 16K lines of production Solidity across 30+ contracts and libraries, covering borrowing, liquidations, redemptions, the Stability Pool and interest rates.
- **Protocol design:** designed a two-tier borrowing model with a unified redemption queue, a multi-source oracle with failover, and UUPS upgradeability behind a 7-day timelock.
- **Testing:** wrote 1,750+ passing tests across unit, integration, fork, script and gas suites, plus invariant suites and Echidna/Medusa fuzzing campaigns.
- **Keepers:** built the liquidation bot, redemption bot and oracle price pusher in TypeScript, with a simulation harness that runs the real bots against a local chain or testnet fork.
- **Frontend:** co-developed the dApp and worked on its subgraph.

**Tech:** Solidity, Foundry, Echidna, Medusa, Slither, OpenZeppelin, TypeScript, viem, wagmi, React, The Graph

### [Miracle Trade](https://www.miracletrade.com/)
**Founding Full-Stack Engineer** | October 2025 - April 2026 | iOS & Android | Live in production

A mobile-first, self-custodial trading app that brings perpetual and spot trading on several decentralized exchanges (Hyperliquid, Extended, Nado) behind one embedded-wallet experience. Client engagement via De-centraX.

- **Exchange integrations:** built the Extended (Starknet-based) and Nado integrations end to end, including EIP-712 and STARK order signing and real-time order books.
- **Funding flows:** built deposits across 17 chains with rhino.fi, gas-sponsored bridging with Relay, and a MoonPay fiat on-ramp.
- **Wallets:** built multi-wallet support on Privy embedded wallets, including import and private-key export.
- **Backend:** designed and built the serverless Extended trading backend on AWS, including TWAP, scale, conditional and OCO orders.
- **Smart contracts:** wrote a Solidity deposit proxy and factory for relayed deposits.

**Tech:** TypeScript, React Native, Expo, Privy, viem, Python, AWS CDK, Lambda, DynamoDB, Solidity, Foundry
