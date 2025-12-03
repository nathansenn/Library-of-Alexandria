# Library of Alexandria

A decentralized protocol for preserving humanity's written heritage through cryptographically secured, immutable document storage.

## Overview

The Library of Alexandria is engineered to permanently archive documents, news articles, academic papers, legal records, and books using the SPK Network's Proof of Access (PoA) consensus mechanism. Unlike centralized archives, this protocol distributes responsibility across thousands of independent operators worldwide, creating an archive that no single entity can censor, modify, or destroy.

## Key Features

- **Permanent Immutability** — Once archived, documents cannot be modified, deleted, or censored by any party
- **Cryptographic Authenticity** — Every document receives a unique fingerprint (SHA-3-256) for verification
- **Censorship Resistance** — Geographic distribution across 50+ jurisdictions and thousands of nodes
- **Economic Sustainability** — Token-based incentives for long-term storage without relying on donations
- **Universal Accessibility** — All materials freely accessible with no paywalls or subscriptions

## Architecture

The protocol implements a four-layer architecture:

| Layer | Function |
|-------|----------|
| **Consensus** | SPK Proof of Access, block production, validator management |
| **Verification** | Cryptographic proofs, Merkle trees, certificate issuance |
| **Storage** | Reed-Solomon erasure coding, DHT routing, replication |
| **Access** | REST/GraphQL APIs, web interface, gateway nodes |

## Node Types

| Type | Minimum Stake | Role |
|------|---------------|------|
| Archive Node | 10,000 ALEX | Store document fragments, serve retrieval requests |
| Validator Node | 100,000 ALEX | Produce blocks, issue PoA challenges |
| Gateway Node | 5,000 ALEX | Provide public API access, cache content |
| Curator Node | 25,000 ALEX | Content discovery, metadata enrichment |

## ALEX Token

ALEX is the native utility token with a total supply of 1 billion tokens, used for:

- Staking collateral for node operators
- Payment for archival services
- Governance voting
- Reward distribution

## Proof of Access

The SPK Proof of Access consensus mechanism verifies that storage nodes actually possess the data they claim to store:

1. Validators issue random challenges specifying document fragments and byte offsets
2. Archive nodes must respond within 500ms with cryptographic proof
3. Successful responses earn rewards; failures trigger penalties
4. The tight time window prevents fetching data from remote sources

## Document Provenance

Documents are classified into four tiers:

- **Tier 1** — Primary sources with institutional attestation
- **Tier 2** — Verified copies with cryptographic links to Tier 1
- **Tier 3** — Community submissions with 7-day review period
- **Tier 4** — Derivative works (transcriptions, translations)

## API

```
POST   /v1/documents                    Submit new document
GET    /v1/documents/{hash}             Retrieve document by hash
GET    /v1/documents/{hash}/certificate Get verification certificate
POST   /v1/documents/{hash}/verify      Verify document authenticity
GET    /v1/search                       Search by metadata
```

GraphQL endpoint: `https://api.alexandria.network/graphql`

## Roadmap

| Phase | Timeline | Milestones |
|-------|----------|------------|
| Foundation | Q1-Q2 2026 | Testnet launch, security audits |
| Bootstrap | Q3-Q4 2026 | Mainnet launch, token generation |
| Growth | 2027 | Public interface, 1,000+ nodes |
| Maturity | 2028 | Full decentralization, 5,000+ nodes |
| Scale | 2029+ | 50,000+ nodes, global adoption |

## Documentation

See [PROTOCOL_SPECIFICATION.md](PROTOCOL_SPECIFICATION.md) for the complete technical specification including:

- Detailed architecture diagrams
- Cryptographic standards
- Token economics
- Governance model
- Security framework

## License

This project is open source. See LICENSE for details.
