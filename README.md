# li-ion-stress-degradation-models

This Repository contains a bunch of Battery Simulation codes for studing the effect of the Mechanical stresses on batteries internal chemistry. It also contains a lot of different degradation models like SEI, LAM (Loss Of Active Material), Lithium Platting.
Please free to use it in your research work.

## Contents

**Mechanical stress + Single Particle Model (PyBaMM; `stress_visualization.py` is the plotting helper)**

- [`SPM.py`](<SPM.py>)
- [`SPMstress.py`](<SPMstress.py>)
- [`SPM_External_Stress.py`](<SPM_External_Stress.py>)
- [`SPM_Stress_Concentration_plot.py`](<SPM_Stress_Concentration_plot.py>)
- [`SPM_all_stress_model.py`](<SPM_all_stress_model.py>)
- [`spm_ext_int_final.py`](spm_ext_int_final.py)
- [`spm_external_internal_stresses.py`](spm_external_internal_stresses.py)
- [`spm_external_internal_stresses_copy.py`](spm_external_internal_stresses_copy.py)
- [`stress_visualization.py`](<stress_visualization.py>)

**Electrochemical models**

- [`pseudo_2d_doyle_fuller_newman_model.py`](pseudo_2d_doyle_fuller_newman_model.py)
- [`srcBasicDFN.py`](<srcBasicDFN.py>)
- [`electrochemical_thermal_model.py`](electrochemical_thermal_model.py)
- [`very_basic_lithium_diffusion_in_a_single_particle.py`](very_basic_lithium_diffusion_in_a_single_particle.py)

**Equivalent-circuit, BMS and pack models**

- [`ecm_with_two_rc_branches.py`](ecm_with_two_rc_branches.py)
- [`simulate_simple_rc_circuit_charging_discharging.py`](simulate_simple_rc_circuit_charging_discharging.py)
- [`simple_battery_with_internal_resistance.py`](simple_battery_with_internal_resistance.py)
- [`bms_simulator.py`](bms_simulator.py)
- [`estimate_soc_using_kalman_filter.py`](estimate_soc_using_kalman_filter.py)
- [`simulate_a_battery_pack_cells_in_series_parallel.py`](simulate_a_battery_pack_cells_in_series_parallel.py)

**Thermal and degradation**

- [`simple_thermal_model_of_battery_heating.py`](simple_thermal_model_of_battery_heating.py)
- [`simulate_battery_capacity_loss_over_cycles.py`](simulate_battery_capacity_loss_over_cycles.py)

Guides: [`STRESS_CALCULATOR_GUIDE.md`](STRESS_CALCULATOR_GUIDE.md).

## Requirements

Python 3.9+ with:

```bash
pip install numpy scipy matplotlib pandas pybamm
```

## Usage

Every file is a standalone script; run it from the repo folder, for example:

```bash
python "bms_simulator.py"
python SPM_all_stress_model.py
```

Most scripts open matplotlib figures. Some PyBaMM scripts were written against an older PyBaMM API and may need small updates on current PyBaMM releases.

## Author

Punya Malaiya Jain, IIT Madras · https://punya-personal-site.vercel.app

## License

MIT License, see [`LICENSE`](LICENSE). © 2026 Punya Malaiya Jain.
