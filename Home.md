# Mushroom Coin Wiki

Mushroom Coin is an Angular + Ionic playground for mining, queueing, and inspecting a browser-only
Mushroom Coin chain. Everything runs in the browser; there is no backend or network.

## Table of contents
- [Getting started](#getting-started)
- [Quick facts](#quick-facts)
- [Architecture](#architecture)
- [Tokenomics](#tokenomics)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Teaching notes for kids](#teaching-notes-for-kids)

## Getting started

### Prerequisites
- Node.js with npm (the repo pins `npm@11.7.0` in `package.json`).

### Install dependencies
```bash
npm install
```

### Run locally
```bash
npm start
```

Then open http://localhost:4200.

### Build for production
```bash
npm run build
```

The production bundle is emitted to `dist/`.

### Other scripts
- `npm run watch` builds in watch mode.
- `npm run test` runs the Angular test runner.
- `npm run ng` proxies to the Angular CLI (`ng`).

## Quick facts
- Frontend stack: Angular + Ionic.
- Proof of work: SHA-256 via `crypto-js`.
- Data storage: in-memory only (resets on refresh).

## Architecture

### High-level overview
- Single-page Angular app using standalone components and Ionic UI building blocks.
- Routes map `/` to the dashboard and redirect unknown paths back to the dashboard.
- All chain state lives in an in-memory service; refreshes recreate the genesis block.

### Core services
`BlockchainService` (`src/app/core/services/blockchain.service.ts`) owns the chain:
- Maintains `chain` and `pendingTransactions` arrays.
- Provides getters for chain state, difficulty, and miner reward.
- Enforces transaction validation before queueing.
- Mines blocks in-browser with proof-of-work (SHA-256).
- Validates the chain by checking hash linkage and proof-of-work.

### Data model
Transactions include:
- `id`, `sender`, `receiver`, `amount`, `timestamp`, optional `note`.

Blocks include:
- `index`, `timestamp`, `transactions`, `nonce`, `previousHash`, `hash`,
  `miner`, `reward`, `difficulty`.

### Mining flow
1. UI collects a miner address and validates it.
2. A reward transaction from `network` is appended to pending transactions.
3. The service searches for a nonce that yields a hash with the required
   number of leading zeros.
4. The mined block is appended to the chain and the pending queue is cleared.

### UI flow
`DashboardPage` (`src/app/features/dashboard/`) exposes:
- Forms for mining and queueing transactions.
- Live stats (chain height, minted total, transaction counts, pending count).
- A block explorer that expands each block to show hashes and transactions.

## Tokenomics

Mushroom Coin is a browser-only, educational chain. The "MSH" unit is displayed in the UI and
is not backed by any network or external ledger.

### Parameters encoded in the app
- Mining difficulty is fixed at `3` leading zeros.
- Miner reward is fixed at `12` MSH per block.
- Genesis block seeds two transactions:
  - `50` MSH from `network` to `forest-treasury`.
  - `12` MSH from `forest-treasury` to `mycelium-research-lab`.

### Supply behavior
- Each mined block creates a reward transaction from `network` to the miner.
- The dashboard's "Total minted" stat sums all transactions whose sender is `network`.
- There is no supply cap or halving logic implemented; rewards are constant per block.

## Troubleshooting

### Mining button is disabled
- The miner address is required and must be at least 4 characters.

### Transaction will not queue
- Sender and receiver must be at least 3 characters.
- Amount must be numeric and at least 0.01.

### Chain resets after refresh
- The chain is stored in memory only; reloading the page recreates the genesis block.

### Mining feels slow
- Proof-of-work runs in the browser and searches for hashes with 3 leading zeros.
- The miner yields every 500 nonces to keep the UI responsive, but mining can still take time.

### Chain health shows invalid
- The validator checks hash linkage, hash integrity, and the proof-of-work prefix.
- If validation fails, it usually means the chain data was modified or the code was changed.

## FAQ

### What is Mushroom Coin?
An Angular + Ionic playground for mining, queueing, and inspecting a browser-only Mushroom Coin
chain, built for learning and exploration.

### Does it connect to a backend or public network?
No. Everything runs in the browser and the chain is kept in memory.

### Where is the chain data stored?
In the `BlockchainService` as in-memory arrays for the chain and pending transactions.

### How do I mine a block?
Enter a miner address on the dashboard and press "Mine a block" or "Start mining".

### What are the current mining parameters?
The app uses difficulty `3` and a fixed reward of `12` MSH per block.

### Is there a supply cap?
No supply cap or halving logic is implemented; rewards are constant per block.

## Teaching notes for kids

These notes use the on-screen dashboard to make cryptocurrency concepts concrete, while keeping the
focus on a safe, browser-only simulation.

### Lesson goals
- Understand that a "blockchain" is a list of blocks where each block points to the previous one.
- See that "mining" is a puzzle that takes work to solve (proof-of-work).
- Learn that transactions move value between accounts and get grouped into blocks.
- Notice that miners receive a reward for adding a block.

### Suggested activity (20-30 minutes)
1. Start the app and point out the chain height and total minted stats.
2. Queue a transaction (pick a sender, receiver, amount) and show it in "Pending transactions".
3. Mine a block and watch the pending transaction move into the new block.
4. Open the block details to show the hash, previous hash, and nonce.
5. Repeat once more and compare how the "previous hash" changes each time.

### Talking points
- "Hashes" are like fingerprints for a block; changing any detail changes the hash.
- The "difficulty" is how many leading zeros the hash must have, making the puzzle harder.
- The miner reward is new MSH created by the app, not real money.
- The chain is local to your browser and resets when you refresh.

### Quick questions to ask
- What happens if we change the amount in a previous block?
- Why do you think the miner has to do work to add a block?
- How would it be different if many computers shared the same chain?
