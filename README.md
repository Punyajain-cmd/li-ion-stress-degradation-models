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
- [`SPM_ext+Int_final.py`](<SPM_ext+Int_final.py>)
- [`SPM_external+internal_Stresses.py`](<SPM_external+internal_Stresses.py>)
- [`SPM_external+internal_Stresses copy (1).py`](<SPM_external+internal_Stresses copy (1).py>)
- [`stress_visualization.py`](<stress_visualization.py>)

**Electrochemical models**

- [`Pseudo 2-D Model : Doyle-Fuller-Newman Model.py`](<Pseudo 2-D Model : Doyle-Fuller-Newman Model.py>)
- [`srcBasicDFN.py`](<srcBasicDFN.py>)
- [`Electrochemical + Thermal model.py`](<Electrochemical + Thermal model.py>)
- [`Very basic lithium diffusion in a single particle.py`](<Very basic lithium diffusion in a single particle.py>)

**Equivalent-circuit, BMS and pack models**

- [`ECM with two RC branches for dynamic behavior.py`](<ECM with two RC branches for dynamic behavior.py>)
- [`Simulate simple RC circuit charging:discharging.py`](<Simulate simple RC circuit charging:discharging.py>)
- [`Simple battery with internal resistance.py`](<Simple battery with internal resistance.py>)
- [`BMS Simulator.py`](<BMS Simulator.py>)
- [`Estimate SoC using Kalman Filter.py`](<Estimate SoC using Kalman Filter.py>)
- [`Simulate a battery pack — cells in series:parallel.py`](<Simulate a battery pack — cells in series:parallel.py>)

**Thermal and degradation**

- [`Simple thermal model of battery heating.py`](<Simple thermal model of battery heating.py>)
- [`Simulate battery capacity loss over cycles.py`](<Simulate battery capacity loss over cycles.py>)

Guides: [`STRESS_CALCULATOR_GUIDE.md`](STRESS_CALCULATOR_GUIDE.md).

## Requirements

Python 3.9+ with:

```bash
pip install numpy scipy matplotlib pandas pybamm
```

## Usage

Every file is a standalone script; run it from the repo folder, for example:

```bash
python "BMS Simulator.py"
python SPM_all_stress_model.py
```

Most scripts open matplotlib figures. Some PyBaMM scripts were written against an older PyBaMM API and may need small updates on current PyBaMM releases.

## Author

Punya Malaiya Jain, IIT Madras · https://punyajain.vercel.app
