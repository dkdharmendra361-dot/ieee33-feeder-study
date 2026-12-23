# IEEE 33-bus feeder: load growth, midday PV and evening EV charging

Balanced steady-state AC power flow using pandapower (`case33bw()`).

**Question:** how do load growth, midday PV and evening EV charging change
voltage, line current and losses?

**Status (23 Dec 2026):** base case, load growth, midday PV and evening EV are done; reactive power control of the PV inverter is next.

## Load growth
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

| PV (MW) | Bus 18 voltage (pu) | Active loss (kW) | Max line current (kA) | Grid supply (MW) |
|---|---|---|---|---|
| 0 | 0.958 | 47.1 | 0.102 | 1.905 |
| 0.5 | 0.993 | 34.5 | 0.083 | 1.392 |
| 1 | 1.026 | 55.9 | 0.069 | 0.913 |
| 1.5 | 1.055 | 105.9 | 0.063 | 0.463 |
| 2 | 1.083 | 180.1 | 0.082 | 0.038 |
| 2.5 | 1.109 | 275.7 | 0.101 | -0.367 |
| 3 | 1.133 | 390.3 | 0.119 | -0.752 |

![Bus 18 voltage against PV size](figures/midday_pv_voltage.png)

![Line losses against PV size](figures/midday_pv_losses.png)

- Of the sizes tested, losses are lowest at 0.5 MW. At 1 MW they are already above the no-PV case.
- Bus 18 goes above 1.05 pu at 1.5 MW, while the feeder still imports power.
- Export to the grid (negative value) appears at 2.5 MW.
## Evening EV charging at full load
All loads at 100%, no PV. EV charging is added as extra load at unity power factor,
split equally across buses 18, 25 and 33. The EV sizes, buses and equal split are
study assumptions, not measured data.

| EV total (MW) | Min voltage (pu), bus 18 | Active loss (kW) | Max line current (kA) | Grid supply (MW) |
|---|---|---|---|---|
| 0 | 0.913 | 202.7 | 0.210 | 3.918 |
| 0.3 | 0.903 | 237.6 | 0.224 | 4.253 |
| 0.6 | 0.892 | 277.8 | 0.238 | 4.593 |
| 0.9 | 0.882 | 323.8 | 0.253 | 4.939 |

![Voltage profiles with EV charging](figures/evening_ev_voltage.png)

- 0.9 MW of EV charging adds about 24% to the active load but raises losses by about 60%.
- Losses rise this much because the chargers are at the ends of branches, so current increases most in the far-end lines.
- Bus 18 is already below 0.95 pu without EVs, and charging lowers it further.
## Files
- `notebooks/`: one notebook for each study
- `results/`: output tables (CSV)
- `figures/`: plots

## How to run
Open any notebook in `notebooks/` in Google Colab and run all cells.
