# Results

Output tables from the notebooks. Each row is one steady-state power flow on the
IEEE 33-bus feeder. Bus numbers are paper bus numbers (1 to 33).

## load_growth.csv
From `notebooks/01_load_growth.ipynb`. P and Q of every load are scaled together.

| Column | Meaning |
|---|---|
| factor | load factor (1.0 = base load) |
| min_v | lowest bus voltage (pu) |
| min_bus_paper | bus with the lowest voltage |
| loss_kw | total active line loss (kW) |
| max_i_ka | highest line current (kA) |

## midday_pv.csv
From `notebooks/02_midday_pv.ipynb`. PV is at bus 18 and all loads are at 50%.

| Column | Meaning |
|---|---|
| load_factor | load factor (0.5 = light load) |
| pv_mw | PV active power (MW) |
| pv_q_mvar | PV reactive power (Mvar), 0 in this study |
| bus_p_mw | net power at bus 18 (MW), negative = bus exports |
| v_pu | voltage at bus 18 (pu) |
| grid_p_mw | grid supply (MW), negative = feeder exports |
| vmax_pu, vmax_bus | highest voltage (pu) and its bus |
| vmin_pu, vmin_bus | lowest voltage (pu) and its bus |
| loss_kw | total active line loss (kW) |
| imax_ka | highest line current (kA) |
| voltage_rise | bus 18 voltage minus its no-PV voltage (pu) |
## evening_ev.csv
From `notebooks/03_evening_ev.ipynb`. All loads are at 100%, with EV load at buses 18, 25 and 33.

| Column | Meaning |
|---|---|
| load_factor | load factor (1.0 = base load) |
| ev_total_mw | total EV charging load (MW) |
| vmin_pu, vmin_bus | lowest voltage (pu) and its bus |
| loss_kw | total active line loss (kW) |
| imax_ka | highest line current (kA) |
| grid_p_mw | grid supply (MW) |
| extra_loss_kw | loss minus the no-EV loss (kW) |

## reactive_power.csv
From `notebooks/04_reactive_power.ipynb`. PV is 2 MW at bus 18 and all loads are at 50%. The inverter absorbs reactive power.

| Column | Meaning |
|---|---|
| load_factor | load factor (0.5 = light load) |
| pv_mw | PV active power (MW) |
| pv_q_mvar | PV reactive power (Mvar), negative = absorbed |
| bus_p_mw | net power at bus 18 (MW), negative = bus exports |
| v_pu | voltage at bus 18 (pu) |
| grid_p_mw | grid supply (MW) |
| vmax_pu, vmax_bus | highest voltage (pu) and its bus |
| vmin_pu, vmin_bus | lowest voltage (pu) and its bus |
| loss_kw | total active line loss (kW) |
| imax_ka | highest line current (kA) |
| q_absorbed_mvar | reactive power absorbed (Mvar), positive number |
| s_mva | inverter size needed (MVA) |
| extra_loss_kw | loss minus the loss with no Q absorbed (kW) |
