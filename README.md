# DAML & Canton — Complete Learning Path for Beginners

> A structured, zero-to-production guide for anyone entering the DAML and Canton ecosystem from scratch.

---

## Who Is This For?

This guide is for **absolute beginners** — developers, finance professionals, curious learners, or **smart contract auditors and security researchers** who have heard about DAML and Canton but don't know where to start.

No prior blockchain experience required. We start from the very basics.

---

## Table of Contents

- [Stage 0 — Understand the Problem First](#stage-0--understand-the-problem-first)
- [Stage 1 — What is DAML?](#stage-1--what-is-daml)
- [Stage 2 — What is Canton?](#stage-2--what-is-canton)
- [Stage 3 — Set Up Your Environment](#stage-3--set-up-your-environment)
- [Stage 4 — Write Your First DAML Contract](#stage-4--write-your-first-daml-contract)
- [Stage 5 — Core DAML Concepts (Deep Dive)](#stage-5--core-daml-concepts-deep-dive)
- [Stage 6 — Canton Architecture (Deep Dive)](#stage-6--canton-architecture-deep-dive)
- [Stage 7 — Build Real Applications](#stage-7--build-real-applications)
- [Stage 8 — Advanced Topics](#stage-8--advanced-topics)
- [Official Resources](#official-resources)
- [Community](#community)
- [Who Uses DAML & Canton in Production?](#who-uses-daml--canton-in-production)

---

## Stage 0 — Understand the Problem First

Before touching any code, understand **why DAML and Canton exist**.

### The Problem with Traditional Finance

- Every bank, institution, and counterparty keeps their **own separate ledger**
- After every transaction, they spend enormous time **reconciling** these ledgers with each other
- This is why stock settlement takes **T+2 days** — not because of technology limits, but because of trust and reconciliation overhead
- Existing blockchains tried to solve this but created new problems: **everything is visible to everyone** (no privacy), and **scalability limits** hit quickly

### What DAML + Canton Solves

- Multiple parties transact on **one shared source of truth**
- Each party sees **only what they are supposed to see** — not everything
- Settlement is **atomic** — it either fully happens or doesn't happen at all
- No reconciliation. No T+2. No blind trust.

### Recommended Pre-Reading

- [What is a Distributed Ledger? — Investopedia](https://www.investopedia.com/terms/d/distributed-ledgers.asp)
- [What is a Smart Contract? — IBM](https://www.ibm.com/topics/smart-contracts)
- [Why Blockchain for Financial Services? — Digital Asset Blog](https://blog.digitalasset.com)

---

## Stage 1 — What is DAML?

**DAML** (Digital Asset Modeling Language) is a smart contract language designed for multi-party business workflows.

Think of it as writing a legally precise agreement between named parties — but as executable code, where the computer enforces every rule automatically.

### Key Concepts to Learn First

| Concept | What It Means |
|---|---|
| **Template** | The blueprint of a contract — like a class in programming |
| **Contract** | A live instance of a template on the ledger |
| **Signatory** | A party whose authorization is required to create or act on a contract |
| **Observer** | A party who can see a contract but cannot change it |
| **Choice** | The only way to interact with a contract — defines who can act, under what conditions, and what happens |
| **Party** | A named participant in a DAML workflow (a person, bank, or organization) |

### How Authorization Works

Every action in DAML requires the right parties to authorize it. If a required signatory hasn't consented, the transaction is **rejected at the protocol level** — not by application logic, but by the language itself.

This is what makes DAML **correct-by-construction**, not correct-by-convention.

### Official Reading — Start Here

- [Introduction to DAML](https://docs.daml.com/daml/intro/0_Intro.html)
- [DAML Cheat Sheet](https://docs.daml.com/cheat-sheet/)
- [DAML Concepts — Templates, Choices, Parties](https://docs.daml.com/daml/reference/templates.html)

---

## Stage 2 — What is Canton?

**Canton** is the distributed ledger protocol that runs DAML contracts in production — across organizations, trust boundaries, and regulatory environments.

DAML defines the **rules**. Canton **enforces** them — even in the presence of malicious actors.

### Key Concepts to Learn First

| Concept | What It Means |
|---|---|
| **Participant Node** | A node that hosts one or more parties and their contracts |
| **Sync Domain** | Routes and orders transactions between participants — without seeing the transaction contents |
| **Sub-Transaction Privacy** | Each participant sees only the parts of a transaction they are party to |
| **Global Synchronizer** | The coordination layer that ties multiple sync domains together |
| **Virtual Global Ledger** | How Canton appears — one shared ledger, but each party sees only their slice |

### How Privacy Works in Canton

Transactions are decomposed into **views**. Each participant receives only the view that applies to them.

The sequencer (sync domain) orders transactions **without ever reading their contents** — communication is end-to-end encrypted and shared strictly on a need-to-know basis.

> Example: In a securities settlement, the bank sees only the cash transfer. The registrar sees only the asset transfer. Neither sees the full picture — by design.

### Official Reading — Start Here

- [Introduction to Canton](https://docs.daml.com/canton/about.html)
- [Canton Protocol Overview](https://www.canton.network/protocol)
- [How Canton Delivers Institutional-Grade Privacy](https://www.canton.network/blog/how-canton-network-delivers-institutional-grade-privacy)

---

## Stage 3 — Set Up Your Environment

### What You Need

- **Operating System:** macOS, Linux, or Windows (WSL recommended)
- **Java:** JDK 11 or higher
- **DAML SDK:** The official toolchain

### Install the DAML SDK

```bash
curl -sSL https://get.daml.com/ | sh
```

Verify installation:

```bash
daml version
```

### Recommended Editor

- **VS Code** with the [DAML extension](https://marketplace.visualstudio.com/items?itemName=DigitalAssetHoldingsLLC.daml)
  - Syntax highlighting
  - Type checking
  - Inline error messages

### Official Setup Guide

- [Getting Started — DAML SDK Installation](https://docs.daml.com/getting-started/installation.html)

---

## Stage 4 — Write Your First DAML Contract

### Create a New Project

```bash
daml new my-first-contract --template skeleton
cd my-first-contract
daml studio
```

### Your First Contract — A Simple IOU

```haskell
module Main where

template IOU
  with
    issuer  : Party
    owner   : Party
    amount  : Decimal
  where
    signatory issuer
    observer  owner

    choice Transfer : ContractId IOU
      with newOwner : Party
      controller owner
      do
        create this with owner = newOwner
```

### What This Does

- `issuer` must sign to create this contract
- `owner` can see it but cannot modify it directly
- The `Transfer` choice lets the `owner` transfer the IOU to someone new
- Exercising it archives the old contract and creates a new one — atomically

### Run It

```bash
daml start
```

This starts a local ledger and opens DAML Studio where you can test your contracts interactively.

### Official Tutorial

- [Getting Started with DAML](https://docs.daml.com/getting-started/index.html)

---

## Stage 5 — Core DAML Concepts (Deep Dive)

Once you can write and run a basic contract, go deeper into these topics in order:

### 5.1 — The Ledger Model

Understand how DAML thinks about state — not as a database, but as a set of **active contracts**.

- [The DAML Ledger Model](https://docs.daml.com/concepts/ledger-model/index.html)

### 5.2 — Authorization Model

Learn exactly how DAML enforces who can do what — signatories, controllers, and observers in depth.

- [Authorization in DAML](https://docs.daml.com/daml/patterns/authorization.html)

### 5.3 — Choices as Delegation

Choices can delegate authority to other parties. This is how complex multi-step workflows are modeled.

- [Choices and Controllers](https://docs.daml.com/daml/intro/4_Transformations.html)

### 5.4 — The Update Monad

DAML's `Update` type ensures ledger operations are **composable and atomic**. Nothing can partially execute.

- [Parties and Authority in DAML](https://docs.daml.com/daml/intro/6_Parties.html)
- [Reference: Updates](https://docs.daml.com/daml/reference/updates.html)

### 5.5 — Interfaces

Interfaces let different contract templates share a common API — enabling interoperability between DAML applications.

- [DAML Interfaces](https://docs.daml.com/daml/reference/interfaces.html)

### 5.6 — Testing in DAML

**Daml Script** is the official scripting tool for ledger initialization, automation, and testing. It lets you write scripts that interact with the ledger off-ledger — commonly used to set up test scenarios and verify contract behavior.

- [Daml Script](https://docs.daml.com/daml-script/index.html)

---

## Stage 6 — Canton Architecture (Deep Dive)

### 6.1 — Participants and Domains

Understand the topology: participants host parties, sync domains connect participants, the Global Synchronizer ties domains together.

- [Canton Architecture Overview](https://docs.daml.com/canton/about.html)

### 6.2 — Sub-Transaction Privacy (How It Actually Works)

Each transaction is split into **views**. A view contains only the data one participant is entitled to see. The mediator collects confirmations without seeing the data.

- [Canton Security & Privacy](https://docs.daml.com/canton/usermanual/security.html)

### 6.3 — Multi-Domain Transactions

Canton can execute a single transaction across multiple sync domains atomically — the foundation for cross-organization workflows.

- [Manage Synchronization Domains](https://docs.daml.com/canton/usermanual/manage_domains.html)

### 6.4 — Running a Canton Node

Learn to operate participant nodes and connect to sync domains.

- [Install Canton](https://docs.daml.com/canton/usermanual/installation.html)

---

## Stage 7 — Build Real Applications

Work through these progressively complex projects:

### Project 1 — Token Transfer
Build a basic token with mint, transfer, and burn functionality.
Concepts practiced: templates, choices, signatories, observers.

### Project 2 — Escrow Agreement
Model a three-party escrow: buyer, seller, escrow agent.
Concepts practiced: multi-party authorization, conditional choices.

### Project 3 — Bond Issuance
Model a simple bond: issuance, coupon payments, redemption.
Concepts practiced: interfaces, lifecycle events, Daml Finance patterns.

### Project 4 — Delivery vs. Payment (DvP)
Atomic swap of cash and securities between two parties.
Concepts practiced: multi-contract atomicity, Canton sub-transaction privacy.

### Reference — Daml Finance Library

The official library for financial instruments, settlements, and lifecycle management.

- [Daml Finance Documentation](https://docs.daml.com/daml-finance/index.html)
- [Daml Finance Tutorials](https://docs.daml.com/daml-finance/tutorials/index.html)

---

## Stage 8 — Advanced Topics

Once you're comfortable building applications, explore these advanced areas:

### Smart Contract Upgrades (SCU)
Upgrade deployed DAML models without downtime or breaking existing clients.
- [Smart Contract Upgrade Guide](https://docs.daml.com/upgrade/index.html)

### Canton Network — Going to Production
Connecting to the public Canton Network, managing keys, and operating at institutional scale.
- [Canton Network Documentation](https://docs.digitalasset.com)

### DAML on Different Ledgers
DAML runs on multiple ledger backends beyond Canton (Hyperledger Fabric, PostgreSQL, etc.).
- [Ledger Compatibility](https://docs.daml.com/canton/about.html)

### Security and Key Management
How Canton manages cryptographic keys, identity, and access control.
- [Security & Key Management](https://docs.daml.com/canton/usermanual/security.html)

### Reading the Research Paper
The formal academic foundation behind DAML's design.
- [Daml: A Smart Contract Language for Securely Automating Real-World Multi-Party Business Workflows](https://arxiv.org/abs/2303.03749)

---

## Official Resources

| Resource | Link |
|---|---|
| DAML Documentation | [docs.daml.com](https://docs.daml.com) |
| Digital Asset Platform Docs | [docs.digitalasset.com](https://docs.digitalasset.com) |
| Canton Network | [canton.network](https://www.canton.network) |
| DAML GitHub Repository | [github.com/digital-asset/daml](https://github.com/digital-asset/daml) |
| Canton GitHub Repository | [github.com/digital-asset/canton](https://github.com/digital-asset/canton) |
| Daml Finance Library | [docs.daml.com/daml-finance](https://docs.daml.com/daml-finance/index.html) |
| DAML Cheat Sheet | [docs.daml.com/cheat-sheet](https://docs.daml.com/cheat-sheet/) |

---

## Community

| Platform | Link |
|---|---|
| DAML Forum | [discuss.daml.com](https://discuss.daml.com) |
| Discord | [discord.gg/digitalasset](https://discord.gg/digitalasset) |
| Stack Overflow | Tag: `daml` |
| Twitter / X | [@digitalasset](https://twitter.com/digitalasset) |
| Canton Network Blog | [canton.network/blog](https://www.canton.network/blog) |

---

## Who Uses DAML & Canton in Production?

DAML and Canton are not experimental — the world's largest financial institutions are already running them in production:

| Institution | What They Built |
|---|---|
| **Goldman Sachs** | GS DAP® — tokenized asset platform with 30+ member institutions |
| **BNY Mellon** ($55.8T AUM) | First U.S. tokenized money market fund on Canton Network |
| **BNP Paribas** | Issued first Eurozone sovereign digital bond (€30M, Republic of Slovenia) |
| **HSBC** | Orion — permissioned digital asset platform for bonds and private assets |
| **Broadridge** | DLR — $339B in average daily repo transactions on Canton |
| **Versana** | $3.5T in syndicated loan commitments managed via DAML |
| **Société Générale** | Ecosystem Super Validator; first U.S. tokenized bond issuance on Canton |
| **Deutsche Börse** | D7 post-trade platform connected to Canton |
| **Cboe Global Markets** | Active Canton Network participant |
| **ASX** | Active Canton Network participant |
| **S&P Global, Moody's** | Data and ratings infrastructure on Canton |

**Network Scale (as of 2025):** Nearly 400+ ecosystem participants — $6 trillion in on-chain real-world assets — 600,000+ transactions per day.

---

## How to Use This Guide

1. Read Stage 0 and Stage 1 before touching any code
2. Complete the official DAML quickstart (Stage 3 & 4) before going deeper
3. Work through Stage 5 concepts one at a time — don't rush
4. Build the projects in Stage 7 in order — each one builds on the last
5. Use the community links when you get stuck — the DAML forum is very active

---

*Maintained with care for the DAML & Canton community. Contributions welcome.*
