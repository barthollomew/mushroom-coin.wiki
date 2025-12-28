# Tokenomics

Mushroom Coin is a browser-only, educational chain. The "MSH" unit is displayed in the UI and
is not backed by any network or external ledger.

## Parameters encoded in the app
- Mining difficulty is fixed at `3` leading zeros.
- Miner reward is fixed at `12` MSH per block.
- Genesis block seeds two transactions:
  - `50` MSH from `network` to `forest-treasury`
  - `12` MSH from `forest-treasury` to `mycelium-research-lab`

## Supply behavior
- Each mined block creates a reward transaction from `network` to the miner.
- The dashboard's "Total minted" stat sums all transactions whose sender is `network`.
- There is no supply cap or halving logic implemented; rewards are constant per block.
