# Load growth on the IEEE 33-bus feeder

Balanced steady-state AC power flow using pandapower (`case33bw()`).

**Question:** how do load growth, midday PV and evening EV charging change
voltage, line current and losses?

**Status (12 Dec 2026):** base case and load growth are done; PV and EV are next.

## Results so far
P and Q of every load are scaled together.

| Load factor | Min voltage (pu), bus 18 | Active loss (kW) | Max line current (kA) |
|---|---|---|---|
| 1.0 | 0.913 | 202.7 | 0.210 |
| 1.1 | 0.904 | 249.2 | 0.233 |
| 1.2 | 0.894 | 301.5 | 0.256 |
| 1.3 | 0.884 | 359.8 | 0.279 |

![Voltage profiles](figures/load_growth_voltage.png)

- Base-case losses match the published reference (about 202.7 kW, 135.1 kvar).
- A 30% load increase raises active losses by about 78%.

## How to run
Open `notebooks/01_load_growth.ipynb` in Google Colab and run all cells.
