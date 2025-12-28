# Architecture

## High-level overview
- Single-page Angular app using standalone components and Ionic UI building blocks.
- Routes map `/` to the dashboard and redirect unknown paths back to the dashboard.
- All chain state lives in an in-memory service; refreshes recreate the genesis block.

## Core services
`BlockchainService` (`src/app/core/services/blockchain.service.ts`) owns the chain:
- Maintains `chain` and `pendingTransactions` arrays.
- Provides getters for chain state, difficulty, and miner reward.
- Enforces transaction validation before queueing.
- Mines blocks in-browser with proof-of-work (SHA-256).
- Validates the chain by checking hash linkage and proof-of-work.

## Data model
Transactions include:
- `id`, `sender`, `receiver`, `amount`, `timestamp`, optional `note`.

Blocks include:
- `index`, `timestamp`, `transactions`, `nonce`, `previousHash`, `hash`,
  `miner`, `reward`, `difficulty`.

## Mining flow
1. UI collects a miner address and validates it.
2. A reward transaction from `network` is appended to pending transactions.
3. The service searches for a nonce that yields a hash with the required
   number of leading zeros.
4. The mined block is appended to the chain and the pending queue is cleared.

## UI flow
`DashboardPage` (`src/app/features/dashboard/`) exposes:
- Forms for mining and queueing transactions.
- Live stats (chain height, minted total, transaction counts, pending count).
- A block explorer that expands each block to show hashes and transactions.
