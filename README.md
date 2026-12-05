<p align="center">
  <img src="https://github.com/zama-ai/awesome-zama/assets/157474013/3743d435-dbba-4d89-907a-81957e6a4b1a" width="200px">
  <br><br/>
  A curated list by the team at Zama covering the <b>Zama Confidential Blockchain Protocol</b> and <b>FHE Research & Development</b> — libraries, research papers, tutorials, and more on <b>Fully Homomorphic Encryption (FHE)</b>.
</p>

# Table of contents

- [Zama Protocol](#zama-protocol)
  - [Protocol & Product](#protocol--product)
    - [Whitepaper and Litepapers](#whitepaper-and-litepapers)
    - [Documentation](#documentation)
    - [Repositories](#repositories)
    - [Protocol Applications](#protocol-applications)
    - [Dashboards](#dashboards)
    - [Reports](#reports)
  - [News & Announcements](#news--announcements)
    - [Product & Engineering Announcements](#product--engineering-announcements)
    - [Partnerships](#partnerships)
    - [Other Announcements](#other-announcements)
    - [Developer Programs](#developer-programs)
- [FHE Research and Development](#fhe-research-and-development)
  - [TFHE-rs Library](#tfhe-rs-library)
  - [Hardware Acceleration](#hardware-acceleration)
  - [Engineering Articles](#engineering-articles)
  - [Research Papers and Publications](#research-papers-and-publications)
  - [Talks, Posters and Presentations](#talks-posters-and-presentations)
- [Archive](#archive)
  - [Past Developer/Bounty Programs](#past-developerbounty-programs-pre-mainnet)
  - [Concrete](#concrete)
  - [Concrete ML](#concrete-ml)
  - [FHEVM (<0.6)](#fhevm-06)



# Zama Protocol

## Protocol & Product

### Whitepaper and Litepapers
- [FHEVM Litepaper](https://docs.zama.ai/protocol/zama-protocol-litepaper): Litepaper about the cross-chain protocol for smart contracts – June 2025
- [FHEVM whitepaper](https://github.com/zama-ai/fhevm/blob/main/fhevm-whitepaper.pdf): Whitepaper about the cross-chain protocol for smart contracts – June 2025
- [FHEVM V2: Confidential EVM Smart Contracts using Fully Homomorphic Encryption](https://github.com/zama-ai/fhevm-solidity/blob/main/fhevm-whitepaper-v2.pdf) – December 2024
- [FHEVM: Confidential EVM Smart Contracts using Fully Homomorphic Encryption](https://github.com/zama-ai/fhevm-solidity/blob/main/fhevm-whitepaper.pdf) – September 2023

### Documentation
[Zama Protocol Docs](https://docs.zama.org/protocol) — main developer documentation hub. Key sections for developers:


- [Solidity Guides](https://docs.zama.org/protocol/solidity-guides/getting-started/overview): How encrypted types, operations, ACLs, and other core FHEVM Solidity features work in practice
- [Zama SDK](https://docs.zama.org/protocol/sdk): The new default TypeScript SDK for confidential dApps — shield/unshield, confidential transfers, React hooks
- [Protocol Apps](https://docs.zama.org/protocol/protocol-apps): Governance, staking, confidential wrappers, and registry contracts for operators and token holders
- [FHE on Blockchain](https://docs.zama.org/protocol/protocol/overview): Deep dive into FHEVM architecture — host contracts, coprocessors, the Gateway, and the KMS
- [Code Examples](https://docs.zama.org/protocol/examples): Reference smart contracts and dApp examples (including FHE Counter, ERC-7984 confidential tokens)


### Repositories

**Core**
- [fhevm](https://github.com/zama-ai/fhevm): Core framework of the Zama Confidential Blockchain Protocol — enables confidential smart contracts on EVM-compatible chains with end-to-end encrypted transactions and state
- [tfhe-rs](https://github.com/zama-ai/tfhe-rs): Pure Rust implementation of the TFHE scheme, powering FHEVM's encrypted computation
- [kms](https://github.com/zama-ai/kms): Key Management System for the Zama Protocol — decentralized MPC network for FHE key generation and threshold decryption
- [mpc-operator](https://github.com/zama-ai/mpc-operator): Tooling for running MPC operator nodes for the Zama Protocol

- [hpu](https://github.com/zama-ai/hpu_fpga): Zama's Homomorphic Processing Unit (HPU) is a SystemVerilog-based hardware implementation targeting AMD Alveo V80 FPGA board. 

**SDKs and Developer Tools**
- [sdk](https://github.com/zama-ai/sdk): The new default TypeScript SDK for confidential smart contracts — encryption, decryption, shield/unshield, React hooks
- [fhevm-hardhat-template](https://github.com/zama-ai/fhevm-hardhat-template): Hardhat template for fhEVM smart contract development
- [fhevm-react-template](https://github.com/zama-ai/fhevm-react-template): React + Next.js + RainbowKit template for fhEVM dApps
- [fhevm-mocks](https://github.com/zama-ai/fhevm-mocks): Toolkit (mock-utils + Hardhat plugin) for writing, testing, and simulating fhEVM contracts in mock mode without a live network
- [forge-fhevm](https://github.com/zama-ai/forge-fhevm): Foundry-native testing library for fhEVM confidential smart contracts, local-first and zero-config

**Smart Contracts and dApps**
- [openzeppelin-confidential-contracts](https://github.com/zama-ai/openzeppelin-confidential-contracts): Solidity library of encrypted contracts (incl. ERC-7984 confidential tokens) built with OpenZeppelin on Zama's fhEVM
- [protocol-apps](https://github.com/zama-ai/protocol-apps): Source for the official Zama Protocol web apps (Staking, Portfolio, Bridge, Auction)

**Infrastructure and Operations**
- [blockchain-wallet-exporter](https://github.com/zama-ai/blockchain-wallet-exporter): Prometheus exporter that tracks blockchain wallet balances for Cosmos and Ethereum

### Protocol Applications
Official live applications built on the Zama Protocol

- [Zama App](https://app.zama.org/): The easiest way to use confidential tokens — shield your assets and manage encrypted balances and transfers
- [Confidential Vault](https://app.zama.org/earn): Deposit into 16 confidential yield-earning vaults across five curators and five asset classes, deployed on Morpho, while keeping your positions shielded onchain
- [Confidential RFQ](https://app.zama.org/swap): Trade tokens onchain without revealing size, asset, or direction
- [Staking](https://staking.zama.org/): Stake $ZAMA to Genesis operators to help secure the network and earn staking rewards
- [Bridging](https://bridge.mainnet.zama.org/): Bridge $ZAMA between supported chains
- [Auction](https://auction.zama.org/): The Zama Public Auction app

### Dashboards
- [Zama Protocol Overview](https://dune.com/zama_fhe/protocol-overview): Onchain activity dashboard for the Zama Confidential Blockchain Protocol
- [Zama Public Auction](https://dune.com/zama_fhe/zama-public-auction): Key metrics for the $ZAMA Public Auction


## News & Announcements

### Product & Engineering Announcements
Protocol- and engineering-related releases and technical updates, sorted by date

- [Confidential DeFi at Scale](https://www.zama.org/post/confidential-defi-at-scale) - September 2026
- [Reaching 1,000 confidential ERC-7984 transfers per second on GPU](https://www.zama.org/post/1000-tps-confidential-transfers-gpu-zama-protocol) - July 2026
- [Announcing Zama Confidential RFQ: trade onchain without revealing size, asset or direction](https://www.zama.org/post/announcing-zama-confidential-rfq-private-beta) - July 2026
- [The freeze on Zama's cUSDC contract has been lifted and all systems are back to normal](https://www.zama.org/post/the-freeze-on-zamas-cusdc-contract-has-been-lifted-and-all-systems-are-back-to-normal) - June 2026
- [Zama Protocol Update: New SDK, Delegated Decryption, Developer Tooling, and Protocol Apps](https://www.zama.org/post/zama-protocol-update-new-sdk-delegated-decryption-developer-tooling-and-protocol-apps) - May 2026
- [ERC-7984: The Confidential Token Standard Explained](https://www.zama.org/post/erc-7984-the-confidential-token-standard-explained) - February 2026
- [Zama Protocol Testnet Update: MPC Partners, Better Performance, Audits and New Features](https://www.zama.org/post/zama-protocol-testnet-update-mpc-partners-better-performance-audits-and-new-features) - November 2025
- [Announcing HPU on FPGA: The first open-source hardware accelerator for FHE](https://www.zama.ai/post/announcing-hpu-on-fpga-the-first-open-source-hardware-accelerator-for-fhe) - May 2025
- [Introducing Zama's Threshold Key Management System (TKMS)](https://www.zama.ai/post/introducing-zama-threshold-key-management-system-tkms) - April 2025
- [TFHE-rs v1.0: Stable CPU backend](https://www.zama.ai/post/tfhe-rs-v1-0-stable-cpu-backend) - February 2025
- [fhEVM v0.6: Enhanced Input Mechanism with Proof Capabilities, Expanded type, and Better Configurability](https://www.zama.ai/post/fhevm-v0-6) - January 2025
- [Introducing the FHEVM Coprocessor: Run FHE smart contracts on Ethereum, Base, and other EVM chains](https://www.zama.ai/post/fhevm-coprocessor) - December 2024
- [Announcing Our Series B and the Zama Confidential Blockchain Protocol](https://www.zama.ai/post/announcing-the-zama-confidential-blockchain-protocol) - 2024
- [The Zama FHE Master Plan](https://www.zama.ai/post/zama-fhe-master-plan) - March 2024

> Older fhEVM version releases (<0.6) have been moved to [Archive](#fhevm-06).

#### Partnerships
Key ecosystem and integration partnerships, sorted by date
- [Confidential yield is now available for Plume, NUVA, and Yuzu vaults, bringing institutional RWA and private credit strategies to the Zama ecosystem](https://www.zama.org/post/confidential-yield-is-now-available-for-plume-nuva-and-yuzu) - November 2026
- [Yield.xyz Integrates Zama Confidential Vaults, Bringing Confidential Yield to More Applications](https://www.zama.org/post/yield-xyz-integrates-zama-confidential-vaults-bringing-confidential-yield-to-more-applications) - November 2026
- [Confidential Tokens Are Now Live in Zerion Wallet](https://www.zama.org/post/confidential-tokens-are-now-live-in-zerion-wallet) - October 2026
- [Confidential Rewards with Merkl Are Now Available to Claim](https://www.zama.org/post/confidential-rewards-with-merkl-are-now-available-to-claim) - October 2026
- [Confidential Incentives for DeFi with Zama and Merkl](https://www.zama.org/post/confidential-incentives-for-defi-with-zama-and-merkl) - September 2026
- [Zama Partners with Hypernative to Extend Compliance by Design with Continuous Onchain Monitoring](https://www.zama.org/post/zama-partners-with-hypernative-to-extend-compliance-by-design-with-continuous-onchain-monitoring) - August 2026
- [Building confidentiality into capital markets standards: CMTAT Confidential launches on the Zama Protocol](https://www.zama.org/post/cmtat-confidential-launches-on-the-zama-protocol) - July 2026
- [Zama Partners with Elliptic to Make Confidential Finance Compliant by Design](https://www.zama.org/post/zama-partners-with-elliptic-to-make-confidential-finance-compliant-by-design) - July 2026
- [Steakhouse Confidential Prime USDC Vault on Morpho: Now Live](https://www.zama.org/post/steakhouse-confidential-prime-usdc-vault-on-morpho-deposits-now-live) - June 2026
- [The First DeFi Yield Venue for Confidential USDC (cUSDC) in Partnership with Morpho and Steakhouse Financial](https://www.zama.org/post/morpho-zama-steakhouse-launch-confidential-usdc-vault) - June 2026
- [Zama Acquires TokenOps: Confidential & Fully Compliant Token Distributions, Airdrops, and Vesting](https://www.zama.org/post/zama-acquires-tokenops-confidential-compliant-token-distributions-airdrops-vesting) - May 2026
- [Dfns and Zama Partner to Unlock Institutional Liquidity on Public Blockchains Through Confidential Wallet Infrastructure](https://www.zama.org/post/dfns-and-zama-partner-to-unlock-institutional-liquidity-on-public-blockchains-through-confidential-wallet-infrastructure) - April 2026
- [The Confidentiality Layer: Bringing Institutional Trade Execution to Ethereum with GSR](https://www.zama.org/post/the-confidentiality-layer-bringing-institutional-trade-execution-to-ethereum-with-gsr) - March 2026
- [Zama Becomes the Confidentiality Layer for the T-REX Ledger](https://www.zama.org/post/zama-becomes-the-confidentiality-layer-for-the-t-rex-ledger) - March 2026
- [Blockscout Now Natively Supports ERC-7984 Confidential Tokens](https://www.zama.org/post/blockscout-now-natively-supports-confidential-tokens-erc-7984) - March 2026
- [The End of the Open Book: Zama and Bron Execute the First Confidential Payroll on Ethereum Mainnet](https://www.zama.org/post/the-first-confidential-payroll-on-ethereum-mainnet) - January 2026
- [Zama Partners with Conduit to Scale Confidential Smart Contracts](https://www.zama.ai/post/zama-partners-with-conduit-to-scale-confidential-smart-contracts) - 2025
- [Zama Partners with OpenZeppelin to Bring Confidential Smart Contracts to DeFi and Digital Assets](https://www.zama.ai/post/zama-partners-with-openzeppelin-to-bring-confidential-smart-contracts-to-defi-and-digital-assets) - 2025
- [Kinexys by J.P. Morgan releases a Proof-of-concept focused on the financial sector leveraging Zama's privacy-preserving solutions](https://www.zama.ai/post/kinexys-by-jpmorgan-releases-a-proof-of-concept-leveraging-zama-fhevm) - November 2024

#### Other Announcements
$ZAMA token, company, and community news, sorted by date
- [Bitcoin, Yield, and Onchain Confidentiality (BiT Global’s Nadia Song and Rand Hindi in Conversation)](https://www.zama.org/post/bitcoin-yield-and-onchain-confidentiality) - November 2026
- [Confidential Yield for Every Wallet (Yield.xyz's Sebastian Faria and Rand Hindi in Conversation)](https://www.zama.org/post/confidential-yield-for-every-wallet-yield-xyzs-sebastian-faria-and-rand-hindi-in-conversation) - November 2026
- [Bringing the British Pound Onchain with Confidentiality](https://www.zama.org/post/bringing-the-british-pound-onchain-with-confidentiality-tgbps-benoit-marzouk-and-rand-hindi-in-conversation) - November 2026
- [The Best Privacy Is Invisible at the Interface](https://www.zama.org/post/the-best-privacy-is-invisible-at-the-interface) - November 2026
- [Zama Newsletter: Shielded Q3, $100M+ in Confidential Vaults, Confidential Tokens Across DeFi, and More](https://www.zama.org/post/zama-newsletter-october-recap) - November 2026
- [Confidential Vaults: The Missing Layer for Institutional Capital in DeFi](https://www.zama.org/post/confidential-vaults-missing-layer-institutional-capital-defi) - October 2026
- [Zama Newsletter: Confidential DeFi at Scale, the DefiLlama Report, $ZAMA on Solana, and More](https://www.zama.org/post/zama-newsletter-september-recap-confidential-defi-at-scale-the-defillama-report-zama-on-solana-and-more) - October 2026
- [$ZAMA Is Now Trading on Solana via Sunrise](https://www.zama.org/post/zama-is-now-trading-on-solana-via-sunrise) - September 2026
- [Why Curators Are Betting on Confidential Yield](https://www.zama.org/post/why-curators-are-betting-on-confidential-yield-wintermutes-igor-igamberdiev-and-rand-hindi-in-conversation) - September 2026
- [The Real Reason Institutions Need Onchain Privacy (Rand Hindi on The Roll Up Show)](https://www.zama.org/post/the-real-reason-institutions-need-onchain-privacy-a-conversation-with-zama-ceo-rand-hindi-on-the-rollup) - September 2026
- [Zama Newsletter: $ZAMA on Revolut, $40M in the Confidential Vault, Hypernative Partnership, and More](https://www.zama.org/post/zama-newsletter-august-recap-zama-on-revolut-40m-in-the-confidential-vault-hypernative-partnership-and-more) - September 2026
- [$ZAMA Is Now Available on Revolut](https://www.zama.org/post/zama-is-now-available-on-revolut) - August 2026
- [Zama Builder Story #2 - The Builder Behind 12+ Confidential Apps](https://www.zama.org/post/zama-builder-story-2-the-builder-behind-12-confidential-apps) - August 2026
- [Zama Newsletter: Confidential RFQ Private Beta, Shielded Report Q2, 1,000 TPS, and More](https://www.zama.org/post/zama-newsletter-july-recap-confidential-rfq-shielded-q2-1000tps) - August 2026
- [Zama Newsletter: Confidential DeFi is live, $ZAMA listed on Uphold, Developer Program Mainnet Season 3, and more](https://www.zama.org/post/zama-newsletter-june-2026-recap-confidential-defi-listing-and-dev-program) - July 2026
- [Dev Program Season 3, Zama acquiring TokenOps, Confidential DeFi and much more](https://www.zama.org/post/zama-newsletter-june-2026-recap-confidential-defi-listing-and-dev-program) - June 2026
- [Zama Builder Stories #1 - Five Years With FHE](https://www.zama.org/post/zama-builder-stories-1---five-years-with-fhe) - May 2026
- [Shielded report, Dfns brings encrypted transactions to 400+ enterprise clients, new SDK and more](https://www.zama.org/post/shielded-report-dfns-partnership-and-new-zama-sdk) - May 2026
- [Becoming the confidentiality layer for the T-REX Ledger, executing the first confidential OTC trade onchain, presenting at FHE.org 2026, and more](https://www.zama.org/post/update-trex-rwa-partnership-ecosystem-and-more) - April 2026
- [Zama at FHE.org 2026: Eight Contributions from Taipei](https://www.zama.org/post/zama-at-fhe-org-2026-eight-contributions-from-taipei) - March 2026
- [More than 30% of $ZAMA circulating supply staked, the Zama Portfolio app, and FHE.org receiving support from Apple, AWS, Google and more](https://www.zama.org/post/more-than-30-of-zama-circulating-supply-staked-the-zama-portfol--fhe-org-receiving-support-from-apple-aws-google-and-more) - March 2026
- [$ZAMA Token Launch](https://www.zama.org/post/zama-token-launch) - February 2026
- [Stake $ZAMA](https://www.zama.org/post/stake-zama-token) - February 2026
- [The Zama Public Auction: $118M Committed for the First Encrypted ICO on Ethereum](https://www.zama.org/post/118m-committed-for-the-first-encrypted-ico-on-ethereum) - January 2026
- [Announcing the Zama Public Auction](https://www.zama.org/post/announcing-the-zama-public-auction) - January 2026
- [The ticker is $ZAMA](https://www.zama.org/post/the-ticker-is-zama) - January 2026
- [Staking is Now Live on Mainnet](https://www.zama.org/post/staking-is-now-live-on-mainnet) - January 2026
- [How we monetize open source at Zama](https://www.zama.ai/post/open-source) - August 2022
- [How we hire at Zama](https://www.zama.ai/post/how-we-hire-at-zama) - October 2021
- [Nigel Smart Is Joining Zama as Chief Academic Officer](https://www.zama.ai/post/nigel-smart-is-joining-zama-as-chief-academic-officer)

#### Developer Programs
[Zama Developer Programs](https://www.zama.org/developer-hub#developer-program) support builders at every stage, from experimentation to production-ready projects, with rewards in cUSDT. [Apply here →](https://www.zama.org/developer-hub#developer-program)

**Seasons**
- [Zama Developer Program Mainnet Season 5: Games That Couldn't Exist Before](https://www.zama.org/post/zama-developer-program-mainnet-season-5-confidential-gaming) - November 2026
- [Zama Developer Program Mainnet Season 4: From Infrastructure to Applications](https://www.zama.org/post/zama-developer-program-mainnet-season-4) - July 2026
- [Zama Developer Program Mainnet Season 3: Composable Privacy Is the Key](https://www.zama.org/post/zama-developer-program-mainnet-season-3-composable-privacy-is-the-key) - May 2026
- [Zama Developer Program Mainnet Season 2: Confidential Finance Is The Next Frontier](https://www.zama.org/post/zama-developer-program-mainnet-season-2-confidential-finance-is-the-next-frontier) - April 2026
- [Zama Developer Program Mainnet Season 1: Building For The Long Game](https://www.zama.org/post/zama-developer-program-mainnet-season1-building-for-the-long-game) - February 2026

**Winners announcement**

- [Announcing the Developer Program Mainnet Season 4 Winners](https://www.zama.org/post/announcing-the-developer-program-mainnet-season-4-winners) - September 2026
- [Announcing the Developer Program Mainnet Season 3 Winners](https://www.zama.org/post/announcing-the-developer-program-mainnet-season-3-winners) - July 2026
- [Announcing the Developer Program Mainnet Season 2 Winners](https://www.zama.org/post/announcing-the-developer-program-mainnet-season-2-winners) - 2026
- [Announcing the Developer Program Mainnet Season 1 Winners](https://www.zama.org/post/announcing-the-developer-program-mainnet-season-1-winners) - April 2026

### Reports
- [Shielded Report](https://www.zama.org/shielded): Quarterly report on confidential onchain finance — institutional adoption, confidential stablecoins, and FHE-powered DeFi activity
- [The State of FHE Report](https://www.zama.org/the-state-of-fhe-report): Annual industry report tracking adoption, ecosystem growth, and key trends in Fully Homomorphic Encryption

## FHE Research and Development

### TFHE-rs Library

**Repository**
- [tfhe-rs](https://github.com/zama-ai/tfhe-rs): A pure Rust implementation of the TFHE scheme for Boolean and integer arithmetics over encrypted data
- [TFHE-rs: A Practical Handbook First Edition](https://github.com/zama-ai/tfhe-rs-handbook/blob/main/tfhe-rs-handbook.pdf) - February 2025

**Releases**
- [TFHE‑rs v1.4: GPU Performance Breakthrough and More](https://www.zama.org/post/tfhe-rs-v1-4-gpu-performance-breakthrough-and-more) – Nov 17 2025
- [TFHE‑rs v1.3: Faster Division on CPU, Key Upgrader & Memory Tracking on GPU](https://www.zama.ai/post/tfhe-rs-v1-3-faster-division-on-cpu-key-upgrader-memory-tracking-on-gpu) – Jul 16 2025
- [TFHE‑rs v1.1: Fine‑Grained GPU Control and More Operators](https://www.zama.org/post/tfhe-rs-v1-1) – Apr 10 2025
- [TFHE‑rs v0.11: Strings, Faster Zero Knowledge Proof and Encrypted Arrays on GPU](https://www.zama.ai/post/tfhe-rs-v0-11) – Jan 14 2025
- [TFHE‑rs v0.8: Encrypted Arrays and Improved Multi‑GPU Support](https://www.zama.ai/post/tfhe-rs-v0-8-encrypted-arrays-and-improved-multi-gpu-support) – Oct 8 2024
- [TFHE‑rs v0.7: Ciphertext Compression, Multi‑GPU Support and More](https://www.zama.ai/post/tfhe-rs-v0-7-ciphertext-compression-multi-gpu-support-and-more) – Jul 5 2024
- [TFHE‑rs v0.5: Detecting Overflows, Running on GPU and More](https://www.zama.ai/post/tfhe-rs-v0-5) – Jan 22 2024
- [TFHE‑rs v0.4.0: Signed Integers and Encrypted Conditionals](https://www.zama.org/post/releasing-tfhe-rs-v0-4-0) – Oct 18 2023
- [TFHE‑rs v0.3.0: Faster Operations, Wider API, Shorter Keys](https://www.zama.org/post/releasing-tfhe-rs-v0-3-0) – Jul 25 2023
- [Announcing TFHE‑rs v0.2.0](https://www.zama.ai/post/announcing-tfhe-rs-v0-2-0) – Apr 13 2023
- [Announcing TFHE‑rs: a fast, pure Rust implementation of TFHE](https://www.zama.ai/post/announcing-tfhe-rs) – Jan 12 2023

**Tutorials**
- [[Video tutorial] Introducing Zama's hardware accelerator for FHE - HPU on FPGA](https://www.zama.ai/post/video-tutorial-introducing-zamas-hardware-accelerator-for-fhe-hpu-on-fpga) - June 2025
- [[Video tutorial] Improving multiple-GPU throughput using TFHE-rs](https://www.zama.ai/post/video-tutorial-improving-multiple-gpu-throughput-using-tfhe-rs) - May 2025
- [[Video tutorial] Perform array and tensor operations on encrypted data using TFHE-rs](https://www.zama.ai/post/video-tutorial-perform-array-and-tensor-operations-on-encrypted-data-using-tfhe-rs) - October 2024
- [[Video tutorial] Compress ciphertexts after FHE computation using TFHE-rs](https://www.zama.ai/post/video-tutorial-compress-ciphertexts-after-fhe-computation-using-tfhe-rs) - July 2024
- [[Video tutorial] Implement GPU acceleration on homomorphic computation using TFHE-rs](https://www.zama.ai/post/video-tutorial-implement-gpu-acceleration-on-homomorphic-computation-using-tfhe-rs) - May 2024
- [[Video tutorial] Implement signed integers using TFHE-rs](https://www.youtube.com/watch?v=O0aGj_xUo40) - November 2023
- [Boolean SHA256 using TFHE-rs](https://www.zama.ai/post/boolean-sha256-tfhe-rs) - July 2023
- [Dark market application using TFHE-rs](https://www.zama.ai/post/dark-market-tfhe-rs) - July 2023
- [Regular expression engine with TFHE-rs](https://www.zama.ai/post/regex-engine-tfhe-rs) - June 2023


### Hardware Acceleration
- [HPU Deepdive: How FHE Operations Run on the Homomorphic Processor](https://www.zama.org/post/hpu-deepdive-how-fhe-operations-run-on-the-homomorphic-processor) - October 2025
- [Bootstrapping TFHE ciphertexts in less than one millisecond](https://www.zama.org/post/bootstrapping-tfhe-ciphertexts-in-less-than-one-millisecond) - September 2025
- [[Video Tutorial] Introducing Zama's Hardware Accelerator for FHE - HPU on FPGA](https://www.zama.ai/post/video-tutorial-introducing-zamas-hardware-accelerator-for-fhe-hpu-on-fpga) - June 5, 2025
- [Announcing HPU on FPGA: The First Open-source Hardware Accelerator for FHE](https://www.zama.ai/post/announcing-hpu-on-fpga-the-first-open-source-hardware-accelerator-for-fhe) - May 2025


### Engineering Articles
Sorted by date, most recent first

- [Reaching 1,000 confidential ERC-7984 transfers per second on GPU](https://www.zama.org/post/1000-tps-confidential-transfers-gpu-zama-protocol) - July 2026
- [AsyncWrapper: an anonymous on-ramp to confidentiality with non-custodial deposit screening](https://www.zama.org/post/asyncwrapper-an-anonymous-on-ramp-to-confidentiality-with-non-custodial-deposit-screening) - July 2026
- [ERC-7984: The Confidential Token Standard Explained](https://www.zama.org/post/erc-7984-the-confidential-token-standard-explained) - February 2026
- [Advancing Cryptography at Zama: Highlights from ASIACRYPT 2025](https://www.zama.org/post/advancing-cryptography-at-zama-highlights-from-asiacrypt-2025) - December 2025
- [Building encrypted iOS apps using Fully Homomorphic Encryption](https://www.zama.ai/post/privacy-preserving-encrypted-ios-apps-using-fully-homomorphic-encryption) - May 2025
- [Private equity tokenization: Mapping the opportunities and solving confidentiality](https://www.zama.ai/post/private-equity-tokenization-mapping-the-opportunities-and-solving-confidentiality) - May 2025
- [Implement a fully homomorphic version of the AES-128 crypto system using TFHE-rs](https://www.zama.ai/post/implement-fhe-aes-128-tfhe-rs) - April 2025
- [Why private equity needs confidential tokenization](https://www.zama.ai/post/why-private-equity-needs-confidential-tokenization-with-fully-homomorphic-encryption) - April 2025
- [Encrypted image watermarking using Fully Homomorphic Encryption and Zama Concrete ML](https://www.zama.ai/post/encrypted-image-watermarking-using-fully-homomorphic-encryption) - March 2025
- [Building an onchain confidential single-price auction for token sales with sealed bids using Zama's fhEVM](https://www.zama.ai/post/on-chain-blind-auctions-using-homomorphic-encryption) - March 2025
- [The next chapter for stablecoins: Built-in confidentiality using FHE](https://www.zama.ai/post/stablecoin-next-chapter-built-in-confidentiality-with-fully-homomorphic-encryption) - March 2025
- [Call for builders: Onboard the next trillions in DeFi with confidential lending](https://www.zama.ai/post/onboard-the-next-trillions-in-defi-with-confidential-lending) - February 2025
- [FHE State OS: Bringing public infrastructure on-chain while protecting citizens' privacy](https://www.zama.ai/post/fhe-state-os-bringing-public-infrastructure-onchain-while-protecting-citizens-privacy) - February 2025
- [Suffragium: An encrypted onchain voting system leveraging ZK and FHE using Zama's FHEVM](https://www.zama.ai/post/encrypted-onchain-voting-using-zk-and-fhe-with-zama-fhevm) - November 2024
- [Winning the TikTok Hackathon using Zama's Concrete ML and Fully Homomorphic Encryption](https://www.zama.ai/post/winning-tiktok-hackathon-using-zama-concrete-ml-and-fully-homomorphic-encryption) - October 2024
- [Making FHE faster for ML: beating our previous paper benchmarks with Concrete ML](https://www.zama.ai/post/making-fhe-faster-for-ml-beating-our-previous-paper-benchmarks-with-concrete-ml) - July 2024
- [Build an end-to-end encrypted 23andMe-like genetic testing application using Concrete ML](https://www.zama.ai/post/build-an-end-to-end-encrypted-23andme-genetic-testing-application-using-concrete-ml-fully-homomorphic-encryption) - July 2024
- [Training predictive models on encrypted data using Fully Homomorphic Encryption](https://www.zama.ai/post/training-predictive-models-on-encrypted-data-fully-homomorphic-encryption) - March 2024
- [Hybrid large language models to improve on-premise deployments with Concrete ML](https://www.zama.ai/post/hybrid-large-language-models-to-improve-on-premise-deployments-with-concrete-ml) - October 2023
- [The architecture of Concrete, Zama's Fully Homomorphic Encryption compiler leveraging MLIR](https://www.zama.ai/post/the-architecture-of-concrete-zama-fully-homomorphic-encryption-compiler-leveraging-mlir) - October 2023
- [Concrete - Zama's FHE compiler](https://www.zama.ai/post/zama-concrete-fully-homomorphic-encryption-compiler) - May 2023
- [Making chatGPT encrypted end-to-end](https://www.zama.ai/post/chatgpt-privacy-with-homomorphic-encryption) - April 2023
- [360 privacy for machine learning with FHE](https://www.zama.ai/post/360-privacy-for-machine-learning-with-homomorphic-encryption) - December 2022
- [Bootstrapping for dummies](https://www.zama.ai/post/what-is-bootstrapping-homomorphic-encryption) - November 2022
- [FHE and quantum cryptography](https://www.zama.ai/post/fully-homomorphic-encryption-and-post-quantum-cryptography) - October 2022
- [FHE as a puzzle piece](https://www.zama.ai/post/fhe-as-a-puzzle-piece) - January 2023
- [TFHE deep dive part 4](https://www.zama.ai/post/tfhe-deep-dive-part-4) - June 2022
- [TFHE deep dive part 3](https://www.zama.ai/post/tfhe-deep-dive-part-3) - May 2022
- [TFHE deep dive part 2](https://www.zama.ai/post/tfhe-deep-dive-part-2) - May 2022
- [TFHE deep dive part 1](https://www.zama.ai/post/tfhe-deep-dive-part-1) - May 2022
- [Estimating the security of homomorphic encryption schemes](https://www.zama.ai/post/estimating-the-security-of-homomorphic-schemes) - December 2021
- [Homomorphic Encryption 101](https://www.zama.ai/post/homomorphic-encryption-101) - December 2021
- [A homomorphic FPGA implementation of the Intel 4004 — Part 1](https://www.zama.ai/post/homomorphic-fpga-implementation-of-the-intel-4004-part-1) - November 2021
- [People should not care about privacy](https://www.zama.ai/post/people-should-not-care-about-privacy) - August 2021


### Research Papers and Publications
Research papers and publications by the Zama team sorted by date

- [Practical adaptor signatures for NP from online/offline NIZK](https://doi.org/10.1007/978-3-032-45142-2_10) [[ePrint version](https://eprint.iacr.org/2026/2155)] - December 2026 - ASIACRYPT 2026
- [Blind verifiable delay functions](https://doi.org/10.1007/978-3-032-45153-8_16) [[ePrint version](https://eprint.iacr.org/2026/737)] - December 2026 - ASIACRYPT 2026
- [SPoCK: Sequential proofs of complete knowledge](https://doi.org/10.1007/978-3-032-45153-8_18) [[ePrint version](https://eprint.iacr.org/2026/738)] - December 2026 - ASIACRYPT 2026
- [Improved multi-party distributed point functions from oblivious tensor evaluation](https://doi.org/10.1007/978-3-032-45166-8_6) [[ePrint version](https://eprint.iacr.org/2026/1942)] - December 2026 - ASIACRYPT 2026
- [Hash function constructions from lightweight block ciphers for fully homomorphic encryption](https://doi.org/10.1145/3847161.3858424) [[ePrint version](https://eprint.iacr.org/2026/309)] - November 2026 - WAHC 2026
- Individual cryptography from iterated squaring [[ePrint version](https://eprint.iacr.org/2026/2418)]- October 2026 - ePrint Archive
- [Practical and efficient MPC from FHE, without ZKPoKs](https://doi.org/10.62056/a63z11w9p) [[ePrint version](https://eprint.iacr.org/2026/2403)]- October 2026 - Communications in Cryptology
- Low-noise multi-value bootstrapping via log-unit lattice search and LUT shifting [[ePrint version](https://eprint.iacr.org/2026/2310)]- October 2026 - ePrint Archive
- Snake-eye resistant and robust PKE from (ring-)LWE with small secrets [[Preprint](https://sacworkshop.org/SAC26/preproceedings/SAC2026_1-final20.pdf)]- August 2026 - SAC 2026
- Verifiable bootstrapping from lattice-based folding [[ePrint version](https://eprint.iacr.org/2026/1127)] - June 2026 - ePrint Archive
- [Boolean arithmetic over 𝔽₂ from group commutators](https://doi.org/10.1007/978-3-032-27574-5_15) [[ePrint version](https://eprint.iacr.org/2026/701)] - June 2026 - WAIFI 2026
- [Fully asymmetric anamorphic homomorphic encryption from LWE](https://doi.org/10.1007/978-3-032-25330-9_21) [[ePrint version](https://eprint.iacr.org/2025/328)] - May 2026 - EUROCRYPT 2026
- [Reactive correctness, sINDCPA-D-security and deterministic evaluation for TFHE](https://doi.org/10.62056/aksdkmol) [[ePrint version](https://eprint.iacr.org/2025/2005)] - April 2026 - Communications in Cryptology
- Concrete estimation of correctness and IND-CPA-D security for FHE via rare event simulation [[ePrint version](https://eprint.iacr.org/2026/610)] - March 2026 - ePrint Archive
- [Limix: Limiting Lamport exposure to distant failures in globally-managed distributed systems](https://doi.org/10.4230/OASIcs.NINeS.2026.3) - March 2026 - NINeS 2026
- Faster short pairing-based NIZK proofs for ring LWE ciphertexts [[ePrint version](https://eprint.iacr.org/2026/033)] - January 2026 - ePrint Archive
- Practical SNARGs for matrix multiplications over encrypted data [[ePrint version](https://eprint.iacr.org/2026/027)] - January 2026 - ePrint Archive
- [Bootstrapping (T)FHE ciphertexts via automorphisms: Closing the gap between binary and Gaussian keys](https://doi.org/10.1007/978-981-95-5122-4_1) [[ePrint version](https://eprint.iacr.org/2025/163)] - December 2025 - ASIACRYPT 2025
- [Anamorphic signatures with dictator and recipient unforgeability for long messages](https://doi.org/10.1007/978-981-95-5119-4_12) [[ePrint version](https://eprint.iacr.org/2025/2312)] - December 2025 - ASIACRYPT 2025
- [Accelerating TFHE with sorted bootstrapping techniques](https://doi.org/10.1007/978-981-95-5122-4_3) [[ePrint version](https://eprint.iacr.org/2025/2214)] - December 2025 - ASIACRYPT 2025
- [Approximate CRT-based gadget decomposition for fully homomorphic encryption](https://doi.org/10.1007/978-981-95-4674-9_3) [[ePrint version](https://eprint.iacr.org/2024/909)] - November 2025 - IWSEC 2025
- [Efficient fuzzy labeled PSI from vector ring-OLE](https://doi.org/10.1007/978-981-95-4434-9_8) [[ePrint version](https://eprint.iacr.org/2025/1470)] - November 2025 - CANS 2025
- [Fast homomorphic evaluation of LWR-based PRFs](https://doi.org/10.1145/3719027.3765177) [[ePrint version](https://eprint.iacr.org/2024/665)] - October 2025 - ACM CCS 2025
- [Pool: A practical OT-based OPRF from learning with rounding](https://doi.org/10.1145/3719027.3765054) [[ePrint version](https://eprint.iacr.org/2025/1816)] - October 2025 - ACM CCS 2025
- [Towards verifiable FHE in practice: Proving correct execution of TFHE's bootstrapping using plonky2](https://doi.org/10.1145/3719027.3765097) [[ePrint version](https://eprint.iacr.org/2024/451)] - October 2025 - ACM CCS 2025
- [Error-simulatable sanitization for TFHE and applications](https://doi.org/10.62056/a0lmpgxq) [[ePrint version](https://eprint.iacr.org/2025/275)] - October 2025 - Communications in Cryptology
- [Sharing the mask: TFHE bootstrapping on packed messages](https://doi.org/10.46586/tches.v2025.i4.925-971) [[ePrint version](https://eprint.iacr.org/2025/2112)] - September 2025 - CHES 2025
- [TFHE gets real: An efficient and flexible homomorphic floating point arithmetic](https://doi.org/10.46586/tches.v2025.i2.126-162) [[ePrint version](https://eprint.iacr.org/2025/257)] - September 2025 - CHES 2025
- Complex elections via threshold (fully) homomorphic encryption [[ePrint version](https://eprint.iacr.org/2025/1482)] - August 2025 - ePrint Archive
- [Row reduction techniques for n-party garbling](https://doi.org/10.1007/978-3-032-01884-7_17) [[ePrint version](https://eprint.iacr.org/2025/829)] - August 2025 - CRYPTO 2025
- [Transistor: A TFHE-friendly stream cipher](https://doi.org/10.1007/978-3-032-01901-1_17) [[ePrint version](https://eprint.iacr.org/2025/282)] - August 2025 - CRYPTO 2025
- [Faster VOLEitH signatures from all-but-one vector commitment and half-tree](https://doi.org/10.1007/978-981-96-9095-4_11) [[ePrint version](https://eprint.iacr.org/2024/097)] - July 2025 - ACISP 2025
- [On proofs of plaintext knowledge for the Joye-Libert encryption scheme](https://doi.org/10.1007/978-3-031-95764-2_11) - June 2025 - ACNS 2025
- Private LoRA fine-tuning of open-source LLMs with homomorphic encryption - [[arXiv version](https://doi.org/10.48550/arXiv.2505.07329)] - May 2025 - arXiv Archive
- [Drifting towards better error probabilities in fully homomorphic encryption schemes](https://doi.org/10.1007/978-3-031-91101-9_7) [[ePrint version](https://eprint.iacr.org/2024/1718)] - May 2025 - EUROCRYPT 2025
- [Leveraging small message spaces for CCA1 security in additively homomorphic and BGN-type encryption](https://doi.org/10.1007/978-3-031-91124-8_2) [[ePrint version](https://eprint.iacr.org/2024/920)] - May 2025 - EUROCRYPT 2025
- Threshold (fully) homomorphic encryption [[ePrint version](https://eprint.iacr.org/2025/699)] - April 2025 - ePrint Archive
- [Simplified adaptively secure threshold BLS signatures](https://doi.org/10.1007/978-3-031-88661-4_8) - April 2025 - CT-RSA 2025
- [Prime number generation and RSA keys](https://doi.org/10.1002/9781394351930.ch7) - February 2025 - Embedded Cryptography
- [Security guidelines for implementing homomorphic encryption](https://doi.org/10.62056/anxra69p1) [[ePrint version](https://eprint.iacr.org/2024/463)] - January 2025 - Communications in Cryptology
- [Differential fault analysis](https://doi.org/10.1007/978-3-030-71522-9_1707) ‍‍‍- January 2025 - Encyclopedia of Cryptography, Security and Privacy
- [Updatable privacy-preserving blueprints](https://doi.org/10.1007/978-981-96-0875-1_4) [[ePrint version](https://eprint.iacr.org/2023/1787)] - December 2024 - ASIACRYPT 2024
- [Non-malleable subvector commitments](https://doi.org/10.1007/978-981-96-0891-1_1) - December 2024 - ASIACRYPT 2024
- [New secret keys for enhanced performance in (T)FHE](https://doi.org/10.1145/3658644.3670376) [[ePrint version](https://eprint.iacr.org/2023/979)] - October 2024 - ACM CCS 2024
- [Faster private decision tree evaluation for batched input from homomorphic encryption](https://doi.org/10.1007/978-3-031-71073-5_1) [[ePrint version](https://eprint.iacr.org/2024/662)] - September 2024 - SCN 2024
- [Revisiting oblivious top-k selection with applications to secure k-NN classification](https://doi.org/10.1007/978-3-031-82852-2_1) [[ePrint version](https://eprint.iacr.org/2023/915)] - August 2024 - SAC 2024
- [Panacea: Non-interactive and stateless oblivious RAM](https://doi.org/10.1109/EuroSP60621.2024.00049) - July 2024 - EuroS&P 2024
- What have SNARGs ever done for FHE? [[ePrint version](https://eprint.iacr.org/2024/1207)] - July 2024 - ePrint Archive
- [Machine learning training on encrypted data with TFHE](https://doi.org/10.1145/3643651.3659891) [[arXiv version](https://doi.org/10.48550/arXiv.2401.16136)] - June 2024 - IWSPA 2024
- [Lightweight asynchronous verifiable secret sharing with optimal resilience](https://doi.org/10.1007/s00145-024-09505-6) [[ePrint version](https://eprint.iacr.org/2023/536)] - ‍June 2024 - Journal of Cryptology
- [Crypto dark matter on the torus: Oblivious PRFs from shallow PRFs and TFHE](https://doi.org/10.1007/978-3-031-58751-1_16) - May 2024 - EUROCRYPT 2024
- [Advances in cryptology – EUROCRYPT 2024 (Part I)](https://doi.org/10.1007/978-3-031-58716-0) [(Part II)](https://doi.org/10.1007/978-3-031-58723-8) [(Part III)](https://doi.org/10.1007/978-3-031-58734-4) [(Part IV)](https://doi.org/10.1007/978-3-031-58737-5) [(Part V)](https://doi.org/10.1007/978-3-031-58740-5) [(Part VI)](https://doi.org/10.1007/978-3-031-58751-1) [(Part VII)](https://doi.org/10.1007/978-3-031-58754-2) - May 2024 - EUROCRYPT 2024
- Detecting rogue decryption in (threshold) encryption via self-incriminating proofs [[ePrint version](https://eprint.iacr.org/2024/794)] - May 2024 - ePrint Archive
- [TFHE public-key encryption revisited](https://doi.org/10.1007/978-3-031-58868-6_11) [[ePrint version](https://eprint.iacr.org/2023/603)] - May 2024 - CT-RSA 2024
- [Simulation-extractable KZG polynomial commitments and applications to HyperPlonk](https://doi.org/10.1007/978-3-031-57722-2_3) [[ePrint version](https://eprint.iacr.org/2024/854)] - April 2024 - PKC 2024
- [Vector commitments with proofs of smallness: Short range proofs and more](https://doi.org/10.1007/978-3-031-57722-2_2) [[ePrint version](https://eprint.iacr.org/2023/800)] - April 2024 - PKC 2024
- [A new approach to efficient and secure fixed-point computation](https://doi.org/10.1007/978-3-031-54770-6_3) [[ePrint version](https://eprint.iacr.org/2024/035)] - March 2024 - ACNS 2024
- [The key lattice framework for concurrent group messaging](https://doi.org/10.1007/978-3-031-54773-7_6) [[ePrint version](https://eprint.iacr.org/2022/1531)] - March 2024 - ACNS 2024
- [Computing e-th roots in number fields](https://doi.org/10.1137/1.9781611977929.16) [[arXiv version](https://doi.org/10.48550/arXiv.2305.17425)] - January 2024 - ALENEX 2024
- [MPC with delayed parties over star-like networks](https://doi.org/10.1007/978-981-99-8721-4_6) [[ePrint version](https://eprint.iacr.org/2023/096)] - December 2023 - ASIACRYPT 2023
- [Practical and efficient FHE-based MPC](https://doi.org/10.1007/978-3-031-47818-5_14) [[ePrint version](https://eprint.iacr.org/2023/981)] - December 2023 - IMACC 2023
- [ZK-for-Z2K: MPC-in-the-head zero-knowledge proofs for ℤ₂ᵏ](https://doi.org/10.1007/978-3-031-47818-5_8) [[ePrint version](https://eprint.iacr.org/2023/1057)] - December 2023 - IMACC 2023
- [Multiparty computation: To secure privacy, do the math](https://doi.org/10.1145/3639448) - November 2023 - ACM Queue
- [Trivial transciphering with Trivium and TFHE](https://doi.org/10.1145/3605759.3625255) [[ePrint version](https://eprint.iacr.org/2023/980)] - November 2023 - WAHC 2023
- [Noah's ark: Efficient threshold-FHE using noise flooding](https://doi.org/10.1145/3605759.3625259) [[ePrint version](https://eprint.iacr.org/2023/815)] - November 2023 - WAHC 2023
- [Improved distributed RSA key generation using the Miller-Rabin test](https://doi.org/10.1145/3576915.3623163) - November 2023 - ACM CCS 2023
- [SoK: Privacy-enhancing technologies in finance](https://doi.org/10.4230/LIPIcs.AFT.2023.12) [[ePrint version](https://eprint.iacr.org/2023/122)] - October 2023 - AFT 2023
- [Privacy-preserving tree-based inference with TFHE](https://doi.org/10.1007/978-3-031-52426-4_10) [[ePrint version](https://eprint.iacr.org/2023/258)] - October 2023 - MSPN 2023
- [On the precision loss in approximate homomorphic encryption](https://doi.org/10.1007/978-3-031-53368-6_16) [[ePrint version](https://eprint.iacr.org/2022/162)] - August 2023 - SAC 2023
- [Attribute-based single sign-on: Secure, private, and efficient](https://doi.org/10.56553/popets-2023-0097) [[ePrint version](https://eprint.iacr.org/2023/915)] - July 2023 - PoPETs 2023
- [Computing on encrypted data](https://doi.org/10.1109/MSEC.2023.3279517) - July 2023 - IEEE Security & Privacy
- [Deep neural networks for encrypted inference with TFHE](https://doi.org/10.1007/978-3-031-34671-2_34) [[ePrint version](https://eprint.iacr.org/2023/257)] - June 2023 - CSCML 2023
- [Cyber Security, Cryptology, and Machine Learning](https://doi.org/10.1007/978-3-031-34671-2) - June 2023 - CSCML 2023
- [Parameter optimization & larger precision for (T)FHE](https://doi.org/10.1007/s00145-023-09463-5) [[ePrint version](https://eprint.iacr.org/2022/704)] - ‍June 2023 - Journal of Cryptology
- [Topical collection on computing on encrypted data](https://doi.org/10.1007/s00145-023-09444-8) - June 2023 - Journal of Cryptology
- [POLKA: Towards leakage-resistant post-quantum CCA-secure public-key encryption](https://doi.org/10.1007/978-3-031-31368-4_5) [[ePrint version](https://eprint.iacr.org/2022/873)] - ‍May 2023 - PKC 2023
- [On-line/Off-line DCR-based homomorphic encryption and applications](https://doi.org/10.1007/978-3-031-30872-7_5) [[ePrint version](https://eprint.iacr.org/2023/048)] - April 2023 - CT-RSA 2023
- [Differential fault analysis](https://doi.org/10.1007/978-3-642-27739-9_1707-1) ‍‍‍- March 2023 - Encyclopedia of Cryptography, Security and Privacy
- [Improving convergence and practicality of slide-type reductions](https://doi.org/10.1016/j.ic.2023.105012) [[ePrint version](https://eprint.iacr.org/2023/140)] - March 2023 - Information and Computation
- On side-channel and CVO attacks against TFHE and FHEW [[ePrint version](https://eprint.iacr.org/2022/1722)] - December 2022 - ePrint Archive
- [FINAL: Faster FHE instantiated with NTRU and LWE](https://doi.org/10.1007/978-3-031-22966-4_7) [[ePrint version](https://eprint.iacr.org/2022/074)] - ‍December 2022 - ASIACRYPT 2022
- [Liberating TFHE: Programmable bootstrapping with general quotient polynomials](https://doi.org/10.1145/3560827.3563376) [[ePrint version](https://eprint.iacr.org/2022/1177)] - November 2022 - WAHC 2022
- [SoK: Fully homomorphic encryption over the [discretized] torus](https://doi.org/10.46586/tches.v2022.i4.661-692) [[ePrint version](https://eprint.iacr.org/2021/1402)] - September 2022 - CHES 2022
- [Scooby: Improved multi-party homomorphic secret sharing based on FHE](https://doi.org/10.1007/978-3-031-14791-3_24) [[ePrint version](https://eprint.iacr.org/2022/862)] - September 2022 - SCN 2022
- On NTRU-ν-um modulo Xᴺ-1 [[ePrint version](https://eprint.iacr.org/2022/1092)] - August 2022 - ePrint Archive
- [Fast computation of the octic residue symbol](https://marcjoye.github.io/papers/Joy22octic.pdf) - ‍August 2022 - NutMiC 2022
- Secure branching program evaluation [[ePrint version](https://eprint.iacr.org/2022/1075)] - August 2022 - ePrint Archive
- [Blind rotation in fully homomorphic encryption with extended keys](https://doi.org/10.1007/978-3-031-07689-3_1) - June 2022 - CSCML 2022
- [CoCoA: Concurrent continuous group key agreement](https://dx.doi.org/10.1007/978-3-031-07085-3_28) [[ePrint version](https://eprint.iacr.org/2022/251)] - May 2022 - EUROCRYPT 2022
- [A pairing-free signature scheme from correlation intractable hash function and strong Diffie-Hellman assumption](https://doi.org/10.1007/978-3-030-95312-6_2) [[ePrint version](https://eprint.iacr.org/2022/1480)] - January 2022 - CT-RSA 2022
- [Balanced non-adjacent forms](https://doi.org/10.1007/978-3-030-92078-4_19) [[ePrint version](https://eprint.iacr.org/2021/1161)] - December 2021 - ASIACRYPT 2021
- [Improved programmable bootstrapping with larger precision and efficient arithmetic circuits for TFHE](https://doi.org/10.1007/978-3-030-92078-4_23) [[ePrint version](https://eprint.iacr.org/2021/729)] - December 2021 - ASIACRYPT 2021
- [Grafting key trees: Efficient key management for overlapping groups](https://doi.org/10.1007/978-3-030-90456-2_8) [[ePrint version](https://eprint.iacr.org/2021/1158)] - November 2021 - TCC 2021
- [The cost of adaptivity in security games on graphs](https://doi.org/10.1007/978-3-030-90453-1_19) [[ePrint version](https://eprint.iacr.org/2021/059)] - November 2021 - TCC 2021
- [Ultrafast homomorphic encryption models enable secure outsourcing of genotype imputation](https://doi.org/10.1016/j.cels.2021.07.010) [[bioRxiv version](https://doi.org/10.1101/2020.07.02.183459)] - November 2021 - Cell Systems
- Primary elements in cyclotomic fields with applications to power residue symbols, and more [[ePrint version](https://eprint.iacr.org/2021/1106)] - August 2021 - ePrint Archive
- [Programmable bootstrapping enables efficient homomorphic inference of deep neural networks](https://doi.org/10.1007/978-3-030-78086-9_1) [[ePrint version](https://eprint.iacr.org/2021/091)] - July 2021 - CSCML 2021
- [The eleventh power residue symbol](https://doi.org/10.1515/jmc-2020-0077) [[ePrint version](https://eprint.iacr.org/2019/870)] - January 2021 - Journal of Mathematical Cryptology
- [CONCRETE: Concrete operates on ciphertexts rapidly by extending TfhE](https://doi.org/10.25835/0072999) - December 2020 - WAHC 2020
- [SANNS: Scaling up secure approximate k-nearest neighbors search](https://www.usenix.org/conference/usenixsecurity20/presentation/chen-hao) - August 2020 - USENIX 2020


### Talks, Posters and Presentations
Talks, posters, and presentations by Zama team sorted by date

#### Peer-reviewed
- Protecting high-value assets using robust MPC - May 2026 - TPMPC 2026
- [Randomization in FHE and TFHE](https://fhe.org/conferences/conference-2026/resources/slides/1325_Smart.pdf) - March 2026 - FHE.org 2026
- [Iterated hash functions over encrypted data: News from the front](https://fhe.org/conferences/conference-2026/resources/slides/1350_Joye.pdf) - March 2026 - FHE.org 2026
- [Accelerating TFHE with sorted bootstrapping techniques](https://fhe.org/conferences/conference-2026/resources/slides/1300_Bergerat.pdf) - March 2026 - FHE.org 2026
- [Complex elections via threshold (fully) homomorphic encryption](https://fhe.org/conferences/conference-2026/resources/posters/%5B02%5D%20-%20Complex%20Elections%20via%20Threshold%20(Fully)%20Homomorphic%20Encryption.pdf) - March 2026 - FHE.org 2026
- [Sub-millisecond TFHE bootstrapping on GPU](https://fhe.org/conferences/conference-2026/resources/posters/%5B07%5D%20-%20Sub-Millisecond%20TFHE%20Bootstrapping%20on%20GPU.pdf) - March 2026 - FHE.org 2026
- [Practical SNARGs for matrix multiplications over encrypted data](https://fhe.org/conferences/conference-2026/resources/posters/%5B11%5D%20-%20Practical%20SNARGs%20for%20Matrix%20Multiplications%20over%20Encrypted%20Data.pdf) - March 2026 - FHE.org 2026
- [Concrete estimation of correctness and IND-CPA-D security for FHE via rare event](https://fhe.org/conferences/conference-2026/resources/posters/%5B14%5D%20-%20Concrete%20Estimation%20of%20Correctness%20and%20IND-CPA-D%20Security%20for%20FHE%20via%20Rare%20Event%20Simulation.pdf) - March 2026 - FHE.org 2026
- [Let's talk: How TFHE became practical](https://fhe.org/conferences/conference-2026/resources/posters/%5B22%5D%20-%20Let%E2%80%99s%20Talk_%20How%20TFHE%20Became%20Practical.pdf) - March 2026 - FHE.org 2026
- [TFHE (FHE), ZHEnith (ZK) and Nexus (MPC)](https://csrc.nist.gov/csrc/media/presentations/2026/mpts2026-2b3/images-media/mpts2026-2b3-slides-zama-fhe-smart.pdf) - January 2026 - MPTS 2026
- [Strong IND-CPAD security for FHE (essentially) for free](https://github.com/user-attachments/files/19464405/1545_JOYE.pdf) - ‍‍March 2025 - FHE.org 2025
- [Fast homomorphic evaluation of LWR-based PRFs and application to transciphering](https://github.com/user-attachments/files/19668511/poster1.pdf) - ‍‍March 2025 - FHE.org 2025
- [Extended external products of ciphertexts with automorphisms and applications](https://github.com/user-attachments/files/19668524/poster2-1.pdf) - ‍‍March 2025 - FHE.org 2025
- Practical robust MPC for Galois rings [[video](https://vimeo.com/1076576731/23b0af5730)] - March 2025 - TPMPC & RWMPC 2025
- [Towards verifiable FHE in practice](https://eprint.iacr.org/2024/451) - October 2024 - zkSummit12
- Advanced FHE and MPC protocols for the blockchain [[video](https://www.youtube.com/watch?v=VmSubk7s-zs)] - June 2024 - TPMPC 2024
- [IP protection & privacy in LLM: Leveraging Fully Homomorphic Encryption](data/RSA2024.pdf) [[video](https://www.youtube.com/watch?v=lmIgGD8csy0)] - May 2024 - RSA Conference 2024
- [Advanced FHE protocols for the blockchain](https://iacr.org/submit/files/slides/2024/rwc/rwc2024/5/slides.pptx) - ‍‍March 2024 - RWC 2024
- [Revisiting oblivious top-k selection with applications to secure k-NN classification](https://github.com/FHE-org/fhe-org.github.io/files/14896282/1635-Geelen.pdf) - ‍‍March 2024 - FHE.org 2024
- [Security guidelines for implementing homomorphic encryption](https://github.com/FHE-org/fhe-org.github.io/files/14896275/1445-Gong.updated.pdf) - ‍‍March 2024 - FHE.org 2024
- [TFHE simplified: A practical guide to integer arithmetic and reliability](https://github.com/FHE-org/fhe-org.github.io/files/14896277/1545-Orfila.pdf) - ‍‍March 2024 - FHE.org 2024
- [Neural network training on encrypted data with TFHE](https://github.com/FHE-org/fhe-org.github.io/files/14896476/Zama.30-Montero.pdf) - ‍‍March 2024 - FHE.org 2024
- [Towards verifiable bootstrapping in practice: Proving correct execution of TFHE's blind rotation using plonky2](https://github.com/FHE-org/fhe-org.github.io/files/14896490/Zama.13-Walter.pdf) - ‍‍March 2024 - FHE.org 2024
- [Game of life, revisited](https://github.com/FHE-org/fhe-org.github.io/files/14896286/Zama.03-Mames.pdf) - ‍‍March 2024 - FHE.org 2024
- [Homomorphic integer division for TFHE](https://github.com/FHE-org/fhe-org.github.io/files/14896469/Zama.37-Deo.pdf) - ‍‍March 2024 - FHE.org 2024
- [The inhibitor: ReLU and addition-based attention for efficient transformers under fully homomorphic encryption on the torus](https://github.com/FHE-org/fhe-org.github.io/files/14896485/Zama.23-Brannvall.pdf) - ‍‍March 2024 - FHE.org 2024
- [Privacy-preserving tree-based inference with TFHE](https://github.com/zama-ai/awesome-zama/raw/main/data/PPML2023PresentationTrees.pdf) - August 2023 - PPML 2023
- [Recent advances in homomorphic compilation](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2023/media/homomorphic-compilation.pdf) - ‍‍March 2023 - FHE.org 2023
- [On NTRU-ν-um modulo Xᴺ-1](https://eprint.iacr.org/2022/1092) - ‍March 2023 - FHE.org 2023
- [Parameter optimization & larger precision for (T)FHE](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2023/media/DL-ST-slides.pdf) - ‍March 2023 - FHE.org 2023
- [Private smart contracts using homomorphic encryption](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2023/media/private-smart-contracts.pdf) - ‍March 2023 - FHE.org 2023
- [Fully homomorphic encryption for user privacy and model intellectual property protection](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2023/media/user-privacy-model-protection.pdf) - ‍March 2023 - FHE.org 2023
- [Hybrid attacks on LWE and the lattice estimator](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2022/media/hybrid-attacks.pdf) - May 2022 - FHE.org 2022
- [Fast, easy, and accessible FHE with Concrete and specialized accelerators](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2022/media/concrete-and-specialized-accelerators.pdf) - May 2022 - FHE.org 2022
- [Concrete ML: A data-scientist-friendly toolkit for machine learning over encrypted data](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2022/media/concrete-ml.pdf) - May 2022 - FHE.org 2022
- [Performance of hierarchical transforms in homomorphic encryption: A case study on logistic regression inference](https://github.com/FHE-org/fhe-org.github.io/raw/main/conferences/conference-2022/media/hierarchical-transforms-he.pdf) - May 2022 - FHE.org 2022
- [New challenges for fully homomorphic encryption](https://ppml-workshop.github.io/ppml20/pdfs/Chillotti_et_al.pdf) - December 2020 - PPML 2020

#### Invited and self-hosted
- Introducing the Zama confidential blockchain protocol, a cross-chain protocol for confidential smart contracts using FHE - June 2025 - EthCC 8
- [Unlocking regulated use cases for privacy: Preserving stablecoins](https://streameth.org/stable_summit/watch?session=668a76d16c180915b827aa38) - July 2024 - Stable Summit
- [Threshold key generation and decryption for FHEVM Chains](https://www.youtube.com/watch?v=upKFexrGoUE) - July 2024 - EthCC 7
- [Decentralized AI: Safeguarding privacy with FHE](https://www.youtube.com/watch?v=a6dQQSaEtJM) - July 2024 - EthCC 7
- [FHE on Ethereum](https://www.youtube.com/watch?v=WngC5cvV_fc) July 2024 - EthCC 7
- [Privacy-preserving machine learning](data/AgoraCloudBruxelles2024.pdf) - June 2024 - Agora Cloud event 2024 (organized by European Commission)
- [Concrete ML privacy preserving machine learning with Fully Homomorphic Encryption](https://github.com/zama-ai/awesome-zama/blob/main/data/ConcreteMLPresentationZamaMeetupZurich2024.pdf) - May 2024 - Zama Meetup in Zurich (co-located with Eurocrypt 2024)
- [The Zama FHEVM: Confidential smart contracts using FHE + ZK + MPC](https://github.com/zama-ai/awesome-zama/blob/main/data/fhEVMPresentationZamaMeetupZurich2024.pdf) - May 2024 - Zama Meetup in Zurich (co-located with Eurocrypt 2024)
- [Privacy-preserving ML with Fully Homomorphic Encryption (Video)](https://www.youtube.com/watch?v=g1Zlu63TP0Y) - May 2024 - Google TechTalks
- [Privacy-preserving ML with Fully Homomorphic Encryption](https://github.com/zama-ai/awesome-zama/blob/main/data/PPMLMIT2024.pdf) - May 2024 - MIT & Google


# Archive
*Superseded libraries, demos, and old protocol versions — kept for reference.*
## Past Developer/Bounty Programs (pre-Mainnet)
- [Zama Bounty Program](https://github.com/zama-ai/bounty-program): The original bounty program for Zama's open source libraries (pre-Mainnet Developer Program). More than €500,000 awarded in prizes across 10 seasons.
- [Developer Program December 2025: Join the Pre-Mainnet Builder Cohort](https://www.zama.org/post/developer-program-december-2025-join-the-pre-mainnet-builder-cohort) - December 2025
- [Bounty Track December 2025: Build The FHEVM Example Hub](https://www.zama.org/post/bounty-track-december-2025-build-the-fhevm-example-hub) - December 2025
- [Bounty Track October 2025: Build an Universal FHEVM SDK](https://www.zama.org/post/developer-program-bounty-track-october-2025-build-an-universal-fhevm-sdk) - October 2025
- [Zama Bounty Program Season 10: Create a "Hello FHEVM" Tutorial](https://www.zama.org/post/zama-bounty-program-season-10-create-a-hello-fhevm-tutorial) – Sep 16 2025
- [Launching the Zama Developer Program](https://www.zama.org/post/launching-the-zama-developer-program-to-support-developers-interested-in-building-the-next-blockchain-primitive-with-fhe) - September 2025
- [Zama Bounty Program Season 9: Build a privacy‑preserving DCA bot](https://www.zama.ai/post/zama-bounty-program-season-9) – Jul 25 2025
- [Announcing the first recipients of the Zama Cryptanalysis Grants](https://www.zama.ai/post/announcing-the-zama-cryptanalysis-grants) - June 2025
- [Zama Bounty Program Season 8](https://www.zama.ai/post/zama-bounty-program-season-8) - March 2025
- [Zama Bounty Program Season 7](https://www.zama.ai/post/zama-bounty-program-season-7) - December 2024
- [Zama Bounty Program Season 6](https://www.zama.ai/post/zama-bounty-program-season-6) - June 2024
- [Introducing the Zama Grant Program and launching the Zama Bounty Program season 5](https://www.zama.ai/post/introducing-the-zama-grant-program-and-launching-the-zama-bounty-program-season-5) - February 2024
- [Zama Bounty Program Season 4: New Bounties Available](https://www.zama.ai/post/launching-the-zama-bounty-program-season-4) - September 2023
- [Zama Bounty Program Season 3](https://www.zama.ai/post/zama-bounty-program-season-3) - May 2023
- [Zama Bounty Program Season 2](https://www.zama.ai/post/zama-bounty-program-season-2) - February 2023
- [Launching the Zama Bounty Program with over €500,000 in prizes](https://www.zama.ai/post/launching-the-zama-bounty-program) - November 2022

## Concrete
> Concrete is Zama's TFHE compiler that converts Python programs into FHE equivalents. Actively maintained, but no longer the primary developer entry point — TFHE-rs and fhEVM are the current focus.

**Repository**
- [Concrete](https://github.com/zama-ai/concrete): TFHE compiler that converts Python programs into FHE equivalents

**Releases**
- [Concrete v2.10: Introducing Rust Support, Multiple Precision and TFHE‑rs v1.1 Compatibility](https://www.zama.ai/post/concrete-v2-10) – Apr 10 2025
- [Concrete v2.9: Enhanced TFHE‑rs Interoperability and Python 3.12 Support](https://www.zama.ai/post/concrete-v2-9) – Jan 14 2025
- [Concrete v2.8: Interoperability with TFHE‑rs and Automatic Module Tracing](https://www.zama.ai/post/concrete-v2-8-enhanced-interoperability-and-automatic-module-tracing) – Oct 8 2024
- [Concrete v2.7: GPU Wheel and Extended Function Composition](https://www.zama.ai/post/concrete-v2-7-gpu-wheel-extended-function-composition-and-other-improvements) – Jul 5 2024
- [Concrete v2.6: Approximate PBS and Input Compression](https://www.zama.ai/post/concrete-v2-6) – Apr 8 2024
- [Concrete v2.5: Multiple-Outputs and Iterative Functions, TFHE-rs Under the Hood, and New Truncate-PBS Operator](https://www.zama.ai/post/concrete-v2-5) – Jan 19 2024
- [Concrete v2.4.0: Multi-Parameter Optimization and More Accurate Bitwidth](https://www.zama.ai/post/releasing-concrete-v2-4-0)
- [Concrete v2.0.0: Improving Performance and Developer Experience](https://www.zama.ai/post/releasing-concrete-v2-0-0) – Jul 25 2023
- [Announcing Concrete v1.0.0](https://www.zama.ai/post/announcing-concrete-v1-0-0) – Apr 13 2023
- [Announcing Concrete v0.2](https://www.zama.ai/post/announcing-concrete-v0-2) – Oct 18 2022
- [Announcing Concrete Core v1.0](https://www.zama.ai/post/announcing-concrete-core-v1-0)
- [Announcing Concrete Numpy v0.9](https://www.zama.ai/post/announcing-concrete-numpy-v0-9) – Jan 11 2023
- [Announcing Concrete Numpy v0.8](https://www.zama.ai/post/announcing-concrete-numpy-v0-8) – Oct 18 2022
- [Announcing Concrete Numpy v0.5](https://www.zama.ai/post/announcing-concrete-numpy-v0-5) – Apr 21 2022
- [Announcing Concrete Numpy](https://www.zama.ai/post/announcing-concrete-numpy) – Jan 12 2022
- [What's New in Concrete v0.1.10](https://www.zama.ai/post/release-concrete-0-1-10) – Sep 30 2021
- [Introducing the Concrete Framework](https://www.zama.ai/post/introducing-the-concrete-framework)
- [Announcing Concrete‑core v1.0.0‑gamma with GPU acceleration](https://www.zama.ai/post/announcing-concrete-core-v1-0-beta)
- [Announcing Concrete Core v1.0‑beta](https://www.zama.ai/post/announcing-concrete-core-v1-0-beta)
- [Concrete‑core v1.0.0‑alpha](https://www.zama.ai/post/concrete-core-v1-0-0-alpha)

**Tutorials**
- [[Video tutorial] Integrate Python FHE modules in Rust using Concrete](https://www.zama.ai/post/video-tutorial-integrate-python-fhe-modules-in-rust-using-concrete) - May 2025
- [[Video tutorial] Use the TFHE-rs interoperability feature in Concrete](https://www.zama.ai/post/video-tutorial-use-the-tfhe-rs-interoperability-feature-in-concrete) - October 2024
- [[Video tutorial] Implement GPU acceleration in FHE using Concrete](https://www.zama.ai/post/video-tutorial-implement-gpu-acceleration-in-fhe-using-concrete) - July 2024
- [[Video tutorial] Compute an XOR distance in FHE using Concrete](https://www.zama.ai/post/video-tutorial-compute-an-xor-distance-in-fhe-using-concrete) - May 2024
- [[Video tutorial] Speed up neural networks with approximate rounding using Concrete](https://www.zama.ai/post/video-tutorial-speed-up-neural-networks-with-approximate-rounding-using-concrete) - May 2024
- [[Video tutorial] Compile composable functions with Concrete](https://www.zama.ai/post/video-tutorial-compile-composable-functions-with-concrete) - February 2024
- [The encrypted Game of Life in Python using concrete](https://www.zama.ai/post/the-encrypted-game-of-life-using-concrete-python) - November 2023
- [[Video tutorial] How to use dynamic table look-ups using Concrete](https://www.zama.ai/post/video-tutorial-how-to-use-dynamic-table-look-ups-using-concrete) - November 2023
- [[Video tutorial] Dive into Concrete - Zama's Fully Homomorphic Encryption compiler](https://www.zama.ai/post/video-tutorial-dive-into-concrete-zamas-fully-homomorphic-encryption-compiler) - October 2023
- [[Video tutorial] How to get started with Concrete - Zama's Fully Homomorphic Encryption compiler](https://www.zama.ai/post/how-to-started-with-concrete-zama-fully-homomorphic-encryption-compiler) - July 2023
- [Encrypted key-value database using homomorphic encryption](https://www.zama.ai/post/encrypted-key-value-database-using-homomorphic-encryption) - March 2023
- [The Game of Life: Rebooted](https://www.zama.ai/post/the-game-of-life-rebooted-with-concrete-v0-2) - August 2022
- [Encrypted search using fully homomorphic encryption](https://www.zama.ai/post/encrypted-search-using-fully-homomorphic-encryption) - February 2022


## Concrete ML
> Privacy-preserving ML framework built on top of Concrete, with bindings to traditional ML frameworks.

**Repository**
- [Concrete ML](https://github.com/zama-ai/concrete-ml): Privacy-preserving ML framework built on top of Concrete, with bindings to traditional ML frameworks

**Demos**
- [Encrypted DNA testing using Fully Homomorphic Encryption](https://huggingface.co/spaces/zama-fhe/encrypted_dna)
- [Encrypted anonymization using FHE](https://huggingface.co/spaces/zama-fhe/encrypted-anonymization)
- [Encrypted credit card approval prediction using FHE](https://huggingface.co/spaces/zama-fhe/credit_card_approval_prediction)
- [Encrypted sentiment analysis using FHE](https://huggingface.co/spaces/zama-fhe/encrypted_sentiment_analysis)
- [Encrypted health prediction using FHE](https://huggingface.co/spaces/zama-fhe/encrypted_health_prediction)
- [Encrypted image filtering using FHE](https://huggingface.co/spaces/zama-fhe/encrypted_image_filtering)

**Releases**
- [Concrete ML v1.9: TFHE‑rs Compatibility and Faster LLM Fine‑tuning](https://www.zama.ai/post/concrete-ml-v1-9) – Apr 10 2025
- [Concrete ML v1.8: Towards Decentralized Private LLAMA Fine‑tuning](https://www.zama.ai/post/concrete-ml-v1-8) – Jan 14 2025
- [Concrete ML v1.4: Encrypted Training and Faster Decision Trees](https://www.zama.ai/post/concrete-ml-v1-4) – Jan 19 2024
- [Concrete ML v1.1.0: Faster Inference and First FHE LLM Demo](https://www.zama.ai/post/releasing-concrete-ml-1-1-0) – Jul 25 2023
- [Announcing Concrete ML v1.0.0](https://www.zama.ai/post/announcing-concrete-ml-v1-0-0) – Apr 13 2023
- [Announcing Concrete ML v0.6](https://www.zama.ai/post/announcing-concrete-ml-v0-6)
- [Announcing Concrete ML v0.4](https://www.zama.ai/post/announcing-concrete-ml-v0-4)
- [Announcing Concrete ML v0.2](https://www.zama.ai/post/announcing-concrete-ml-v0-2)

**Tutorials**
- [[Video tutorial] Fine-tune LLM models on encrypted data using Concrete ML](https://www.zama.ai/post/video-tutorial-fine-tune-llm-models-on-encrypted-data-using-concrete-ml) - February 2025
- [[Video tutorial] Build an encrypted DNA testing With FHE using Concrete ML](https://www.zama.ai/post/video-tutorial-build-an-encrypted-dna-testing-with-fhe-using-concrete-ml) - October 2024
- [[Video tutorial] Improve the latency for larger neural networks in Concrete ML](https://www.zama.ai/post/video-tutorial-improve-the-latency-for-larger-neural-networks-in-concrete-ml) - July 2024
- [[Video tutorial] Work with encrypted DataFrames using Concrete ML](https://www.zama.ai/post/video-tutorial-work-with-encrypted-dataframes-using-concrete-ml) - May 2024
- [Running privacy-preserving inferences on Hugging Face endpoints](https://huggingface.co/blog/fhe-endpoints) - April 2024
- [Build an end-to-end encrypted Shazam application using Concrete ML](https://www.zama.ai/post/encrypted-shazam-using-fully-homomorphic-encryption-concrete-ml-tutorial) - February 2024
- [[Video tutorial] Train a linear classifier on encrypted data using Concrete ML and Fully Homomorphic Encryption (FHE)](https://www.zama.ai/post/video-tutorial-train-a-linear-classifier-on-encrypted-data-using-concrete-ml-and-fully-homomorphic-encryption-fhe) - February 2024
- [Linear regression over encrypted data with homomorphic encryption](https://www.zama.ai/post/linear-regression-using-linear-svr-and-concrete-ml-homomorphic-encryption) - June 2023
- [Comparison of Concrete ML regressors](https://www.zama.ai/post/comparison-of-concrete-ml-regressors) - June 2023
- [[Video tutorial] How to convert a scikit-learn model into its homomorphic equivalent](https://www.zama.ai/post/how-to-convert-a-scikit-learn-model-into-its-homomorphic-equivalent) - June 2023
- [How to deploy a machine learning model with Concrete ML](https://www.zama.ai/post/how-to-deploy-machine-learning-models-with-concrete-ml) - May 2023
- [Encrypted image filtering using homomorphic encryption](https://www.zama.ai/post/encrypted-image-filtering-using-homomorphic-encryption) - February 2023
- [Sentiment analysis over encrypted data](https://huggingface.co/blog/sentiment-analysis-fhe) - November 2022
- [Titanic competition with privacy-preserving machine learning](https://www.zama.ai/post/titanic-competition-with-privacy-preserving-machine-learning-using-concrete-ml) - August 2022



## FHEVM (<0.6)
> Older fhEVM release announcements, superseded by v0.6 and the current FHEVM monorepo/protocol docs above.

- [fhEVM v0.5: Enhanced Security and Efficiency for Encrypted Data](https://www.zama.ai/post/fhevm-v0-5-enhanced-security-and-efficiency-for-encrypted-data) – Jul 5 2024
- [fhEVM v0.4: New Encrypted Types and Asynchronous Decryption](https://www.zama.ai/post/fhevm-v0-4) – Apr 8 2024
- [fhEVM v0.3: New Stack and Better Performances](https://www.zama.ai/post/fhevm-v0-3) – Jan 19 2024
- [fhEVM v0.2.0: New Operators, Simpler Syntax and Optimized Performances](https://www.zama.ai/post/releasing-fhevm-v0-2-0) – Oct 17 2023
- [Introducing the fhEVM Coprocessor: Run FHE Smart Contracts on Ethereum, Base and other EVM chains](https://www.zama.ai/post/fhevm-coprocessor) – Dec 6 2024
