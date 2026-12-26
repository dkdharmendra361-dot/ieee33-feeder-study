# IEEE 33-bus feeder: load growth, midday PV and evening EV charging

Balanced steady-state AC power flow using pandapower (`case33bw()`).

**Question:** how do load growth, midday PV and evening EV charging change
voltage, line current and losses?

**Status (24 Dec 2026):** complete.
## Main findings
1. The feeder is weak at its far end. Bus 18 is at 0.913 pu at base load, and both load growth and evening EV charging push it lower.
2. Midday PV helps only when it is small. Losses fall at 0.5 MW but are higher than with no PV from 1 MW, and bus 18 goes above 1.05 pu at 1.5 MW, before the feeder exports any power.
3. The PV inverter can fix the high voltage by absorbing reactive power, but at a cost: 0.8 Mvar lowers bus 18 from 1.083 to 1.036 pu and raises losses by about 50%.

| Case | Lowest voltage (pu) | Highest voltage (pu) | Loss (kW) | Max current (kA) |
|---|---|---|---|---|
| Base load | 0.913 | 1.000 | 202.7 | 0.210 |
| Load at 130% | 0.884 | 1.000 | 359.8 | 0.279 |
| Base load + 0.9 MW EV | 0.882 | 1.000 | 323.8 | 0.253 |
| 50% load, no PV | 0.958 | 1.000 | 47.1 | 0.102 |
| 50% load + 2 MW PV | 0.984 | 1.083 | 180.1 | 0.082 |
| 50% load + 2 MW PV, 0.8 Mvar absorbed | 0.976 | 1.036 | 269.5 | 0.099 |

## Validation
The base case is compared with a published result for the same feeder [2].

| Quantity | This study | Published [2] |
|---|---|---|
| Active loss (kW) | 202.677 | 202.6771 |
| Reactive loss (kvar) | 135.141 | 135.1409 |

This checks the base case only. The PV, EV and reactive power cases are this study's own scenarios.

## Load growth
P and Q of every load are scaled together.

| Load factor | Min voltage (pu), bus 18 | Active loss (kW) | Max line current (kA) |
|---|---|---|---|
| 1.0 | 0.913 | 202.7 | 0.210 |
| 1.1 | 0.904 | 249.2 | 0.233 |
| 1.2 | 0.894 | 301.5 | 0.256 |
| 1.3 | 0.884 | 359.8 | 0.279 |

![Voltage profiles](figures/load_growth_voltage.png)

- Base-case losses match a published result (see Validation).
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
## Reactive power control of the PV inverter
2 MW PV at bus 18, all loads at 50%. The inverter absorbs reactive power to lower
the voltage. These are chosen study values, not measured data.

| Q absorbed (Mvar) | Bus 18 voltage (pu) | Active loss (kW) | Extra loss (kW) | Inverter size (MVA) |
|---|---|---|---|---|
| 0 | 1.083 | 180.1 | 0 | 2.00 |
| 0.4 | 1.060 | 212.6 | 32.5 | 2.04 |
| 0.8 | 1.036 | 269.5 | 89.4 | 2.15 |
| 1.0 | 1.023 | 308.5 | 128.3 | 2.24 |

![Voltage and losses against reactive power absorbed](figures/reactive_power_tradeoff.png)

- About 0.58 Mvar brings bus 18 down to the 1.05 pu limit.
- At 0.8 Mvar the voltage is 1.036 pu, but losses rise by about 50%.
- Losses rise because the substation sends the extra reactive power along the feeder.
## Assumptions and limitations
- Balanced three-phase, steady-state power flow. Each case is one snapshot, not a time series.
- Loads are constant P and Q. PV and EV sizes, locations and load factors are chosen study values.
- Voltage limits are 0.95 to 1.05 pu. Line thermal limits are not checked, because the test case has no realistic ratings.
- Protection, dynamics and inverter losses are not modelled.

## Next steps
Time-series simulation, volt-var control, battery storage and protection.
## Files
- `notebooks/`: one notebook for each study
- `results/`: output tables (CSV)
- `figures/`: plots

 ## References
1. M. E. Baran and F. F. Wu, "Network reconfiguration in distribution systems for loss reduction and load balancing," IEEE Transactions on Power Delivery, vol. 4, no. 2, pp. 1401-1407, 1989. Source of the 33-bus feeder.
2. K. Kandel, P. B. Pun and C. P. Subedi, "11 kV Distribution Feeder Reconfiguration for Power Loss and Voltage Deviation Reduction Using Different Optimization Algorithms," Himalayan Journal of Applied Science and Engineering, vol. 7, no. 1, 2026.
- `results/`: output tables (CSV)
- `figures/`: plots

## How to run
Open any notebook in `notebooks/` in Google Colab and run all cells.
