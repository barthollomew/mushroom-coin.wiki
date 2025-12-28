# FAQ

## What is Mushroom Coin?
An Angular + Ionic playground for mining, queueing, and inspecting a browser-only Mushroom Coin
chain, built for learning and exploration.

## Does it connect to a backend or public network?
No. Everything runs in the browser and the chain is kept in memory.

## Where is the chain data stored?
In the `BlockchainService` as in-memory arrays for the chain and pending transactions.

## How do I mine a block?
Enter a miner address on the dashboard and press "Mine a block" or "Start mining".

## What are the current mining parameters?
The app uses difficulty `3` and a fixed reward of `12` MSH per block.

## Is there a supply cap?
No supply cap or halving logic is implemented; rewards are constant per block.
