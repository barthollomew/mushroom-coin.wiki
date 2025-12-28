# Troubleshooting

## Mining button is disabled
- The miner address is required and must be at least 4 characters.

## Transaction will not queue
- Sender and receiver must be at least 3 characters.
- Amount must be numeric and at least 0.01.

## Chain resets after refresh
- The chain is stored in memory only; reloading the page recreates the genesis block.

## Mining feels slow
- Proof-of-work runs in the browser and searches for hashes with 3 leading zeros.
- The miner yields every 500 nonces to keep the UI responsive, but mining can still take time.

## Chain health shows invalid
- The validator checks hash linkage, hash integrity, and the proof-of-work prefix.
- If validation fails, it usually means the chain data was modified or the code was changed.
