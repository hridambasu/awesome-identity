# Awesome Identity [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of blockchain-based identity projects, protocols, standards, and research, past and present.

Identity was one of the first things people tried to build on blockchains that wasn't money. It started with Namecoin names and Onename profiles, moved through the self-sovereign identity networks of the late 2010s, and has arrived at zero-knowledge passport proofs, proof of personhood networks, and onchain registries for AI agents. This list maps that landscape: what is live, the standards it builds on, and what came before.

Projects that have shut down, merged, or been acquired are kept in the Archive section with a short note on what happened, so the history stays useful. Statuses were last reviewed in December 2026.

## Contents

- [Standards and Specifications](#standards-and-specifications)
  - [W3C, IETF, and OpenID](#w3c-ietf-and-openid)
  - [Ethereum Standards](#ethereum-standards)
  - [Blockchain DID Methods](#blockchain-did-methods)
- [Identity Networks](#identity-networks)
- [SSI Frameworks and Tooling](#ssi-frameworks-and-tooling)
- [Zero-Knowledge Identity](#zero-knowledge-identity)
  - [Anonymous Credentials and Groups](#anonymous-credentials-and-groups)
  - [Document and Passport Proofs](#document-and-passport-proofs)
  - [Web and Email Proofs](#web-and-email-proofs)
- [Proof of Personhood](#proof-of-personhood)
- [Naming Services](#naming-services)
- [Attestations and Reputation](#attestations-and-reputation)
- [Compliance and KYC](#compliance-and-kyc)
- [Authentication and Sign-In](#authentication-and-sign-in)
- [Social Identity](#social-identity)
- [Agent Identity](#agent-identity)
- [Archive](#archive)
- [Research Papers](#research-papers)
- [Essays and Primers](#essays-and-primers)
- [Books](#books)
- [Communities and Organizations](#communities-and-organizations)

## Standards and Specifications

### W3C, IETF, and OpenID

- [AnonCreds Specification](https://github.com/hyperledger/anoncreds-spec) - Zero-knowledge credential format that grew out of the Hyperledger Indy ecosystem.
- [Bitstring Status List v1.0](https://www.w3.org/TR/vc-bitstring-status-list/) - Privacy-preserving revocation and suspension lists for verifiable credentials.
- [Decentralized Identifiers (DIDs) v1.0](https://www.w3.org/TR/did-core/) - W3C Recommendation (2022) defining DID syntax, DID documents, and resolution.
- [DIDComm Messaging](https://github.com/decentralized-identity/didcomm-messaging) - DIF specification for secure, transport-agnostic messaging between DIDs.
- [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0-final.html) - OAuth-based protocol for issuing credentials into wallets.
- [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) - Final specification (July 2025) for requesting and presenting credentials.
- [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html) - Profile of OpenID4VCI and OpenID4VP that the EU digital identity wallet framework builds on.
- [Presentation Exchange](https://github.com/decentralized-identity/presentation-exchange) - DIF format for verifiers to describe the proofs they need and holders to answer.
- [SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) - IETF draft that profiles SD-JWT as a verifiable credential format.
- [Selective Disclosure for JWTs (RFC 9901)](https://www.rfc-editor.org/rfc/rfc9901) - IETF standard (November 2025) for revealing only chosen claims from a signed token.
- [Sidetree](https://github.com/decentralized-identity/sidetree) - Protocol for batching DID operations and anchoring them to a public ledger; the basis of ION.
- [Verifiable Credential Data Integrity 1.0](https://www.w3.org/TR/vc-data-integrity/) - Embedded proof format for credentials, with EdDSA and ECDSA cryptosuites.
- [Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/) - W3C Recommendation (May 2025) for expressing tamper-evident claims about a subject.

### Ethereum Standards

- [CAIP-122: Sign in With X](https://github.com/ChainAgnostic/CAIPs/blob/main/CAIPs/caip-122.md) - Chain-agnostic generalization of Sign-In with Ethereum.
- [EIP-137: Ethereum Domain Name Service](https://eips.ethereum.org/EIPS/eip-137) - Original specification for ENS.
- [EIP-3668: CCIP Read](https://eips.ethereum.org/EIPS/eip-3668) - Secure offchain data lookups, used by ENS for offchain and layer 2 names.
- [ERC-725: General Data Key/Value Store and Execution](https://eips.ethereum.org/EIPS/eip-725) - Smart contract account with a key-value store, used for onchain identities and LUKSO Universal Profiles.
- [ERC-735: Claim Holder](https://github.com/ethereum/EIPs/issues/735) - Early proposal for adding and removing third-party claims on an ERC-725 identity.
- [ERC-780: Ethereum Claims Registry](https://github.com/ethereum/EIPs/issues/780) - Shared registry of issuer-to-subject claims, proposed by the uPort team.
- [ERC-1056: Ethereum Lightweight Identity](https://eips.ethereum.org/EIPS/eip-1056) - Registry for key rotation and delegates that underpins `did:ethr`.
- [ERC-1484: Digital Identity Aggregator](https://eips.ethereum.org/EIPS/eip-1484) - Framework for grouping addresses and resolvers under one identity, from Hydro's Snowflake project.
- [ERC-3643: T-REX](https://eips.ethereum.org/EIPS/eip-3643) - Permissioned token standard that checks holder eligibility through ONCHAINID claims.
- [ERC-4361: Sign-In with Ethereum](https://eips.ethereum.org/EIPS/eip-4361) - Standard message format for authenticating to offchain services with an Ethereum account.
- [ERC-4973: Account-bound Tokens](https://eips.ethereum.org/EIPS/eip-4973) - Non-transferable NFTs for credentials, badges, and memberships.
- [ERC-5192: Minimal Soulbound NFTs](https://eips.ethereum.org/EIPS/eip-5192) - Minimal interface for locking an ERC-721 token to its owner.
- [ERC-5484: Consensual Soulbound Tokens](https://eips.ethereum.org/EIPS/eip-5484) - Soulbound tokens whose burn rights are agreed at issuance.
- [ERC-7812: ZK Identity Registry](https://eips.ethereum.org/EIPS/eip-7812) - Singleton registry for private statements that can be proven in zero knowledge.

### Blockchain DID Methods

- [did:btco](https://identity.foundation/labs-ordinals-plus/btco-did-method/) - DIDs anchored to Bitcoin ordinal inscriptions.
- [did:btcr](https://w3c-ccg.github.io/didm-btcr/) - The original Bitcoin DID method, keyed to transaction references.
- [did:btcr2](https://dcdpr.github.io/did-btcr2/) - Successor Bitcoin method (formerly `did:btc1`) with private DID documents and batched updates.
- [did:ethr](https://github.com/decentralized-identity/ethr-did-resolver) - DIDs for any Ethereum account, backed by the ERC-1056 registry.
- [did:indy](https://github.com/hyperledger/indy-did-method) - Namespaced DID method for Hyperledger Indy networks.
- [did:ion](https://github.com/decentralized-identity/ion) - Sidetree-based DID network anchored to Bitcoin.
- [did:pkh](https://github.com/w3c-ccg/did-pkh/blob/main/did-pkh-method-draft.md) - Ledger-independent DIDs derived from CAIP-10 account IDs.

## Identity Networks

- [cheqd](https://cheqd.io) - Cosmos SDK network for DIDs, DID-linked resources, and credential payments; absorbed the Dock chain and token in 2025.
- [Concordium](https://www.concordium.com) - Layer 1 with identity verification built into account creation, so accounts are private but accountable.
- [EBSI](https://hub.ebsi.eu) - European Blockchain Services Infrastructure; runs DID and trusted-issuer registries for cross-border credentials.
- [Hiero DID SDK](https://github.com/hiero-ledger/hiero-did-sdk-js) - DID tooling for the Hedera network, maintained under the Hiero project.
- [Hyperledger Identus](https://github.com/hyperledger/identus) - SSI stack anchored to Cardano (`did:prism`), formerly IOG's Atala PRISM.
- [Hyperledger Indy](https://github.com/hyperledger/indy-node) - Purpose-built identity ledger behind Sovrin and other public-permissioned networks.
- [Indicio](https://indicio.tech) - Operates Hyperledger Indy networks and builds verifiable credential products on them.
- [IOTA Identity](https://github.com/iotaledger/identity) - DID and verifiable credential implementation for the IOTA ledger.
- [Moca Network](https://moca.network) - Animoca Brands' identity network; Moca Chain mainnet launched in September 2026.
- [Ontology](https://ont.io) - Layer 1 with ONT ID, a native DID and credential framework.

## SSI Frameworks and Tooling

- [ACA-Py](https://github.com/openwallet-foundation/acapy) - Python agent for issuing, holding, and verifying credentials; moved from Hyperledger Aries to the OpenWallet Foundation.
- [Affinidi Trust Development Kit](https://github.com/affinidi/affinidi-tdk) - Libraries and tools for issuing, storing, and verifying credentials.
- [Altme by Talao](https://www.talao.io/) - Open-source wallet for crypto assets and verifiable credentials, with EBSI and EU digital identity wallet support.
- [AnonCreds RS](https://github.com/hyperledger/anoncreds-rs) - Rust implementation of AnonCreds.
- [Bifold Wallet](https://github.com/openwallet-foundation/bifold-wallet) - React Native credential wallet, originally from the Aries community.
- [Blockcerts](https://www.blockcerts.org) - Open standard for blockchain-anchored academic and professional certificates.
- [Credo](https://github.com/openwallet-foundation/credo-ts) - TypeScript framework (formerly Aries Framework JavaScript) supporting DIDComm, OpenID4VC, and several credential formats.
- [Privado ID Issuer Node](https://github.com/0xPolygonID/issuer-node) - Self-hosted issuer for iden3-based zero-knowledge credentials.
- [Sphereon SSI SDK](https://github.com/Sphereon-Opensource/SSI-SDK) - Modular SDK for OpenID4VC, DIDs, and credential exchange, built on Veramo.
- [SpruceID](https://spruceid.com/) - SpruceKit SDKs for verifiable credentials and mobile driver's licenses; originators of Sign-In with Ethereum.
- [Universal Resolver](https://github.com/decentralized-identity/universal-resolver) - Resolves DIDs across many methods through pluggable drivers.
- [Veramo](https://veramo.io/) - Modular TypeScript framework for DIDs and credentials; uPort's successor, now hosted by DIF.
- [walt.id Identity](https://github.com/walt-id/waltid-identity) - Open-source stack for credential issuers, verifiers, and wallets.

## Zero-Knowledge Identity

### Anonymous Credentials and Groups

- [Anon Aadhaar](https://github.com/anon-aadhaar/anon-aadhaar) - Prove you hold a valid Aadhaar ID (India) without revealing who you are.
- [iden3](https://iden3.io) - ZK identity protocol and Circom toolchain behind Polygon ID, Privado ID, and Billions.
- [Privado ID](https://www.privado.id/) - ZK credential infrastructure spun out of Polygon Labs in 2024 (formerly Polygon ID); works alongside Billions.
- [Rate-Limiting Nullifier](https://github.com/Rate-Limiting-Nullifier/rln-docs) - Spam protection for anonymous systems that reveals a member's key if they exceed a message rate.
- [Semaphore](https://semaphore.pse.dev/) - Anonymous group membership and signaling on Ethereum.
- [Unirep](https://github.com/Unirep/Unirep) - Private, user-held reputation backed by zero-knowledge proofs.
- [Zupass](https://zupass.org/) - Wallet for proof-carrying data such as event tickets and credentials, first built for Zuzalu.

### Document and Passport Proofs

- [Rarimo](https://docs.rarimo.com) - ZK passport registry (ERC-7812), the RariMe app, and Freedom Tool for anonymous passport-based voting.
- [Self](https://self.xyz) - Open-source protocol for ZK proofs from NFC passports, EU ID cards, and Aadhaar, with attestations on Celo.
- [ZKPassport](https://zkpassport.id) - Private verification of age, nationality, and other passport attributes, built with Noir.

### Web and Email Proofs

- [Opacity Network](https://opacity.network) - zkTLS-based reusable credentials and investor verification for tokenized securities.
- [Reclaim Protocol](https://reclaimprotocol.org) - zkTLS proofs of data from any HTTPS website.
- [TLSNotary](https://tlsnotary.org) - Open-source MPC-TLS protocol for portable, verifiable proofs of web sessions.
- [vlayer](https://vlayer.xyz) - Web, email, and historical-state proofs for Solidity developers.
- [ZK Email](https://github.com/zkemail) - Prove facts about DKIM-signed emails in zero knowledge.
- [zkPass](https://zkpass.org) - Verify private web data with three-party TLS and zero-knowledge proofs.

## Proof of Personhood

- [Billions](https://billions.network) - Non-biometric verification of humans and AI agents from a passport and phone, built by the Privado ID team.
- [BrightID](https://www.brightid.org) - Uniqueness from a social graph of verified connections, scored by Sybil-detection algorithms.
- [Circles](https://aboutcircles.com) - Web-of-trust basic income system on Gnosis Chain, where trust links between people bootstrap uniqueness.
- [Encointer](https://encointer.org) - Community currencies issued at regular in-person key-signing ceremonies.
- [human.tech](https://human.tech/) - Holonym Foundation's suite of identity tools: Human ID, Human Network, and Human Passport.
- [Human Passport](https://github.com/passportxyz/passport) - Stamp-based Sybil scoring for grants and airdrops, formerly Gitcoin Passport.
- [Humanity Protocol](https://www.humanity.org) - Palm-scan verification network; mainnet launched in 2025 and the project refocused beyond proof of personhood in 2026.
- [Humanode](https://humanode.io) - Substrate chain where every validator is a biometrically verified human.
- [Idena](https://idena.io) - Proof of personhood through synchronized, AI-hard "flip" puzzles.
- [Proof of Humanity](https://proofofhumanity.id/) - Kleros-curated registry of humans based on video submissions and vouching; v2 runs on Gnosis Chain.
- [World](https://world.org/) - Iris-scanning Orbs issue World ID, a privacy-preserving proof of human; developed by Tools for Humanity (formerly Worldcoin).

## Naming Services

- [ADA Handle](https://handle.me) - Human-readable addresses on Cardano.
- [Basenames](https://www.base.org/names) - ENS-compatible names on Base.
- [Clusters](https://clusters.xyz) - Cross-chain names that group a user's wallets across ecosystems.
- [ENS](https://ens.domains) - Ethereum Name Service: `.eth` names, reverse records, and profile metadata.
- [Handshake](https://handshake.org) - Decentralized naming and certificate authority for top-level domains.
- [Namecoin](https://www.namecoin.org) - Launched in 2011 as the first fork of Bitcoin, built for decentralized naming (`.bit`).
- [Solana Name Service](https://www.sns.id) - Human-readable names on Solana, moving legacy `.sol` names to `.sns` under a new registry.
- [SPACE ID](https://space.id) - Multichain name service for `.bnb`, `.arb`, and other top-level domains.
- [SuiNS](https://suins.io) - `.sui` names on Sui.
- [Tezos Domains](https://tezos.domains) - `.tez` names on Tezos.
- [Unstoppable Domains](https://unstoppabledomains.com) - NFT domains such as `.crypto` and `.x` that work as wallet addresses and profiles.

## Attestations and Reputation

- [Coinbase Verifications](https://github.com/coinbase/verifications) - Coinbase-issued onchain attestations of verified accounts and countries, published through EAS on Base.
- [Ethereum Attestation Service](https://attest.sh) - Open protocol for onchain and offchain attestations on EVM chains.
- [Galxe](https://www.galxe.com) - Credential network and quest platform built on onchain and offchain activity.
- [Guild.xyz](https://guild.xyz) - Role and access management based on onchain and offchain requirements.
- [Sign Protocol](https://sign.global) - Omnichain attestation protocol from the EthSign team.
- [Verax](https://ver.ax) - Shared attestation registry that launched on Linea.

## Compliance and KYC

- [Blockpass](https://www.blockpass.org) - Reusable KYC for crypto services.
- [Fractal ID](https://web.fractal.id/) - KYC and uniqueness checks for Web3 projects; a founding partner of idOS.
- [Galactica Network](https://github.com/Galactica-corp) - Chain with zkKYC for privacy-preserving compliance.
- [idOS](https://www.idos.network) - Decentralized storage and access-management network for user-encrypted identity data and reusable KYC.
- [ONCHAINID](https://github.com/onchain-id/solidity) - Smart contract identities with claims, used by ERC-3643 permissioned tokens.
- [Verite](https://github.com/centrehq/verite) - Credential standards and SDK from Circle for KYC and accreditation checks in DeFi.
- [zkMe](https://zk.me) - zkKYC and anti-Sybil credentials.

## Authentication and Sign-In

- [Aptos Keyless](https://github.com/aptos-foundation/AIPs/blob/main/aips/aip-061-keyless-accounts.md) - Aptos accounts controlled by OpenID logins through zero-knowledge proofs (AIP-61).
- [Civic Auth](https://www.civic.com/) - Developer login with embedded EVM and Solana wallets; Civic's focus after retiring Civic Pass.
- [Dynamic](https://www.dynamic.xyz) - Wallet login and embedded wallets; acquired by Fireblocks in 2025.
- [Moca AIR Kit](https://air3.com) - Account, identity, and credential SDK built on Moca Chain.
- [Privy](https://www.privy.io) - Embedded wallets and user onboarding; acquired by Stripe in 2025.
- [Sign-In with Ethereum](https://github.com/spruceid/siwe) - Reference libraries for ERC-4361.
- [Sui zkLogin](https://docs.sui.io/concepts/cryptography/zklogin) - Sui accounts controlled by OpenID logins through zero-knowledge proofs.
- [Web3Auth](https://web3auth.io) - MPC social-login wallets; acquired by Consensys, the company behind MetaMask, in 2025.

## Social Identity

- [Farcaster](https://farcaster.xyz) - Social protocol whose identity and key registries live on OP Mainnet; acquired by Neynar in January 2026 and by Network School in October 2026.
- [Lens](https://lens.xyz) - Onchain social graph running on its own Lens Chain since 2025; stewardship passed from Aave to Mask Network in January 2026.

## Agent Identity

- [AIS-1](https://ais-1.org) - Open identity standard for AI agents that links each agent to a sponsor and an onchain bond, with chain-anchored DIDs and a tier for subordinate operating agents.
- [ERC-8004 Contracts](https://github.com/erc-8004/erc-8004-contracts) - Reference implementation and deployed addresses for the ERC-8004 registries.
- [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) - Identity, reputation, and validation registries for AI agents, deployed to Ethereum mainnet in January 2026.
- [Self Agent ID](https://docs.celo.org/build-on-celo/build-with-ai/self-agent-id) - Soulbound agent identities on Celo, backed by a zero-knowledge passport proof of the human behind the agent.

## Archive

Projects that shut down, merged, or changed hands. Links point to the most useful surviving source.

| Project                                                                                                                             | Active    | What it was                                                                                     | What happened                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [Blockstack / Onename](https://www.stacks.co)                                                                                       | 2014–2020 | Early naming and profile system, first built on Namecoin and later anchored to Bitcoin.         | Became Stacks; its naming system lives on there as BNS.                                                      |
| [Bloom](https://blockworks.co/news/sec-orders-crypto-startup-to-register-ico-tokens-or-face-31m-fine)                               | 2017–2022 | Ethereum protocol for identity attestation and credit scoring (BLT token).                      | Settled with the SEC in 2022 over its unregistered token sale and registered BLT as a security.              |
| [Ceramic Self.ID and ComposeDB](https://blog.ceramic.network/the-future-of-ceramic-focusing-on-recall/)                             | 2020–2025 | DID-linked data streams and profiles (IDX, Self.ID, ComposeDB) from 3Box Labs.                  | 3Box Labs merged with Textile in 2025; js-ceramic and ComposeDB were deprecated as the team moved to Recall. |
| [Civic Pass](https://civic.com/blog/an-update-on-civic-pass)                                                                        | 2021–2025 | Soulbound passes for KYC, liveness, and uniqueness checks on Solana and EVM chains.             | Discontinued in July 2025; Civic now focuses on Civic Auth.                                                  |
| [Disco](https://theindexingcompany.substack.com/p/control-your-data-a-disco-and-the)                                                | 2021–2024 | "Data backpack" for verifiable credentials tied to wallets.                                     | Acquired by Privado ID; its founders went on to lead Billions.                                               |
| [Dock](https://blog.dock.io/saying-goodbye-to-the-dock-blockchain-and-token/)                                                       | 2017–2025 | Substrate-based chain for verifiable credentials.                                               | Merged into cheqd; DOCK holders migrated to CHEQ by March 2025 and the Dock chain was shut down.             |
| [Evernym](https://www.coindesk.com/business/2021/12/09/avast-acquires-self-sovereign-identity-firm-evernym-for-undisclosed-amount/) | 2013–2021 | Co-creator of Sovrin and Hyperledger Indy; built the Verity platform and Connect.Me wallet.     | Acquired by Avast in December 2021; Avast later merged into Gen Digital.                                     |
| [Fractal Protocol](https://medium.com/frctls/the-protocol-is-dead-long-live-the-protocol-22686e31b67f)                              | 2021–2023 | Fractal ID's token-based protocol for user-owned identity data.                                 | Discontinued in favor of idOS.                                                                               |
| [Gitcoin Passport](https://gov.gitcoin.co/t/passport-update/19966)                                                                  | 2022–2025 | Stamp-based Sybil-resistance scoring for grants and airdrops.                                   | Acquired by Holonym Foundation (closed December 2024) and relaunched as Human Passport in 2025.              |
| [Hyperledger Aries](https://www.lfdecentralizedtrust.org/blog/blockchain-pioneers-hyperledger-aries)                                | 2019–2025 | Interoperable agent protocols and frameworks for self-sovereign identity.                       | Archived in 2025; ACA-Py, Credo, Bifold, and VCX continue at the OpenWallet Foundation.                      |
| [Hyperledger Ursa](https://github.com/hyperledger/ursa)                                                                             | 2018–2023 | Shared cryptography library for Hyperledger identity projects.                                  | Reached end of life.                                                                                         |
| [Keybase](https://keybase.io/blog/keybase-joins-zoom)                                                                               | 2014–2020 | Public key directory linking keys to social accounts, with its Merkle root anchored to Bitcoin. | Acquired by Zoom in May 2020.                                                                                |
| [KILT Protocol](https://kilt-protocol.medium.com/)                                                                                  | 2021–2025 | Polkadot parachain for DIDs and verifiable credentials, created by BOTLabs.                     | The KILT Foundation announced its closure in November 2025.                                                  |
| [Microsoft ION support](https://learn.microsoft.com/en-us/entra/verified-id/verifiable-credentials-faq)                             | 2021–2023 | Bitcoin-anchored Sidetree DIDs used by Microsoft Entra Verified ID.                             | Verified ID dropped `did:ion` after December 2023 and now uses `did:web`; ION's code remains at DIF.         |
| [Otterspace](https://github.com/otterspace-xyz/badges)                                                                              | 2022–2024 | Non-transferable ERC-4973 badges for DAO roles and governance.                                  | Filed for bankruptcy in December 2024.                                                                       |
| [POAP](https://www.theblock.co/post/410482)                                                                                         | 2019–2026 | Proof of Attendance Protocol: onchain badges for events and communities.                        | Entered maintenance mode in March 2026 and announced its wind-down in August 2026; badges remain onchain.    |
| [Polygon ID](https://billions.network/blog/privado-id-introduces-billions-the-first-global-human-ai-network)                        | 2022–2024 | Polygon Labs' iden3-based zero-knowledge identity stack.                                        | Spun out as Privado ID in June 2024; the team launched Billions in 2025.                                     |
| [Sismo](https://github.com/sismo-core)                                                                                              | 2021–2023 | ZK badges and Sismo Connect for private, aggregated reputation.                                 | Wound down and returned 51% of raised funds to investors.                                                    |
| [Sovrin](https://sovrin.org/)                                                                                                       | 2017–2025 | Public-permissioned Hyperledger Indy network governed by the Sovrin Foundation.                 | The foundation was dissolved in May 2025; MainNet survives as a read-only archive run by Trinsic.            |
| [uPort](https://medium.com/@uPort/veramo-uports-open-source-evolution-d85fa463db1f)                                                 | 2015–2021 | ConsenSys' Ethereum identity app and libraries.                                                 | Split into Veramo (open source, now at DIF) and Serto (discontinued).                                        |
| [Zug ID](https://consensys.io/blockchain-use-cases/government-and-the-public-sector/zug)                                            | 2017      | City of Zug pilot that registered verified resident IDs on Ethereum through uPort.              | Evolved into the [eZug](https://ezug.ch/en/) digital identity app.                                           |

## Research Papers

- [Blockchain Identity Management Approaches](https://arxiv.org/abs/1908.00929) - NIST draft white paper (2019) surveying how blockchains are used in identity management.
- [Can Trustless Agents Be Trusted?](https://arxiv.org/abs/2606.26028) - Empirical study of the ERC-8004 agent identity ecosystem (2026).
- [CanDID: Can-Do Decentralized Identity](https://eprint.iacr.org/2020/934) - Maram et al., IEEE S&P 2021; credentials from legacy web data with Sybil resistance and accountability.
- [Coconut: Threshold Issuance Selective Disclosure Credentials](https://arxiv.org/abs/1802.07344) - Sonnino et al., NDSS 2019; anonymous credentials with distributed issuance.
- [DECO: Liberating Web Data Using Decentralized Oracles for TLS](https://arxiv.org/abs/1909.00938) - Zhang et al., CCS 2020; groundwork for today's zkTLS systems.
- [Decentralized Society: Finding Web3's Soul](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4105763) - Weyl, Ohlhaver, and Buterin, 2022; introduces soulbound tokens.
- [Identity and Personhood in Digital Democracy](https://arxiv.org/abs/2011.02412) - Ford, 2020; evaluates pseudonym parties and other proofs of personhood.
- [Personhood Credentials](https://arxiv.org/abs/2408.07892) - Adler et al., 2024; privacy-preserving tools to tell people from AI online.
- [Proof-of-Personhood: Redemocratizing Permissionless Cryptocurrencies](https://bford.info/pub/dec/pop-abs/) - Borge et al., IEEE S&B 2017; the paper that named proof of personhood.
- [Who Watches the Watchmen?](https://arxiv.org/abs/2008.05300) - Siddarth et al., 2020; review of subjective approaches to Sybil resistance.
- [zkLogin: Privacy-Preserving Blockchain Authentication with Existing Credentials](https://arxiv.org/abs/2401.11735) - Baldimtsi et al., CCS 2024.

## Essays and Primers

- [A Primer for Decentralized Identifiers](https://w3c-ccg.github.io/did-primer/) - W3C Credentials Community Group introduction to DIDs.
- [Does Digital ID Have Risks Even if It's ZK-Wrapped?](https://vitalik.eth.limo/general/2025/06/28/zkid.html) - Vitalik Buterin, 2025; argues for pluralistic identity over one-ID-per-person systems.
- [Soulbound](https://vitalik.eth.limo/general/2022/01/26/soulbound.html) - Vitalik Buterin, 2022; the essay that popularized non-transferable tokens.
- [The Path to Self-Sovereign Identity](http://www.lifewithalacrity.com/2016/04/the-path-to-self-soverereign-identity.html) - Christopher Allen, 2016; the ten principles of self-sovereign identity.
- [What Do I Think About Biometric Proof of Personhood?](https://vitalik.eth.limo/general/2023/07/24/biometric.html) - Vitalik Buterin, 2023.

## Books

- [Learning Digital Identity](https://www.oreilly.com/library/view/learning-digital-identity/9781098117689/) - Phillip J. Windley (O'Reilly, 2023).
- [Self-Sovereign Identity](https://www.manning.com/books/self-sovereign-identity) - Alex Preukschat and Drummond Reed (Manning, 2021).

## Communities and Organizations

- [Decentralized Identity Foundation](https://identity.foundation) - Home of DIDComm, Presentation Exchange, Sidetree, and other DID work.
- [Internet Identity Workshop](https://internetidentityworkshop.com) - Twice-yearly unconference where much of self-sovereign identity took shape.
- [LF Decentralized Trust](https://www.lfdecentralizedtrust.org) - Linux Foundation home of Hyperledger Indy, Identus, and Trust Over IP since 2024.
- [OpenWallet Foundation](https://openwallet.foundation) - Open-source wallet components, including ACA-Py, Credo, and Bifold.
- [Privacy and Scaling Explorations](https://pse.dev) - Ethereum Foundation team behind Semaphore, Anon Aadhaar, and TLSNotary.
- [Rebooting the Web of Trust](https://www.weboftrust.info) - Design workshops where DIDs and many early SSI papers started.
- [Trust Over IP](https://trustoverip.org) - Governance and technical architecture for digital trust ecosystems.
- [W3C Credentials Community Group](https://w3c-ccg.github.io) - Incubator for DID, verifiable credential, and related specifications.

## Related Lists

- [Awesome ERC-8004](https://github.com/sudeepb02/awesome-erc8004) - Resources for ERC-8004 and trustless agents.
- [Awesome Self-Sovereign Identity](https://github.com/animo/awesome-self-sovereign-identity) - SSI resources, with depth on Aries and Indy.
- [Awesome Zero Knowledge](https://github.com/ventali/awesome-zk) - ZK resources, libraries, and tools.
- [Best of Digital Identity](https://github.com/jruizaranguren/best-of-digital-identity) - Ranked list of open-source digital identity projects.
- [Decentralized ID](https://github.com/Decentralized-ID/decentralized-id.github.io) - Long-running directory of decentralized and self-sovereign identity resources.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) first.
