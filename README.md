# IEEE 33-bus feeder: load growth, midday PV and evening EV charging

Balanced steady-state AC power flow using pandapower (`case33bw()`).

**Question:** how do load growth, midday PV and evening EV charging change
voltage, line current and losses?

**Status (14 Dec 2026):** base case, load growth and midday PV are done; evening EV is next.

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
## Midday PV at light load

All loads at 50% (P and Q together), PV at bus 18 at unity power factor. These are
chosen study values, not measured data. Each row is one steady-state snapshot.

| PV (MW) | Bus 18 voltage (pu) | Grid supply (MW) |
|---|---|---|
| 0 | 0.958 | 1.905 |
| 1 | 1.026 | 0.913 |
| 2 | 1.083 | 0.038 |
| 2.5 | 1.109 | -0.367 |
| 3 | 1.133 | -0.752 |

![Bus 18 voltage against PV size](figures/midday_pv_voltage.png)

- Bus 18 is within 1.05 pu at 1 MW but above it at 2 MW.
- At 2 MW the voltage is too high although the feeder still imports power.
  Export to the grid (negative value) appears at 2.5 MW.

## How to run
Open `notebooks/01_load_growth.ipynb` or `notebooks/02_midday_pv.ipynb` in Google Colab and run all cells.
