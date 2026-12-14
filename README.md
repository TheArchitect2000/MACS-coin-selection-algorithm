# MACS: Multi-Asset Coin Selection

Simulations for MACS, a coin selection algorithm for UTXO blockchains (such as Cardano) where a single output can hold several assets at once.

## The problem

Every payment in a UTXO wallet has to pick which unspent outputs to spend. Classic algorithms were designed for one asset (for example, Bitcoin). With many assets per output, a poor choice fragments the wallet: the UTXO pool grows, old outputs sit unspent, and transactions need more inputs and higher fees.

## What the notebook does

`MACS-simulations.ipynb` runs a long sequence of simulated payments and compares MACS with five common strategies:

- LVF (largest value first)
- HVF
- BnB (branch and bound)
- Random draw
- Greedy

For each one it tracks the size of the UTXO pool, the wallet balance per asset, the number of inputs per transaction, and the share of old UTXOs left unspent. MACS solves an optimization at each step using the [GEKKO](https://gekko.readthedocs.io/) solver.

## Run it

Open the notebook in Jupyter or Google Colab, then run all cells. It installs `gekko` and also uses `numpy` and `matplotlib`.

## Paper

G. Ramezan, M. Schneider, M. McCann. *MACS: A multi-asset coin selection algorithm for UTXO-based blockchains.* IEEE International Conference on Blockchain (Blockchain 2023), pp. 121–126.

## Author

[Reza Ramezan](https://thearchitect2000.github.io/)
