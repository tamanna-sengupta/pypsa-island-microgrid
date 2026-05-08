# Microgrid Decarbonization Economics


## Project Overview
This demo project uses **PyPSA (Python for Power System Analysis)** to model an isolated island microgrid. The goal is to demonstrate the economic and technical tradeoffs between a 100% renewable energy system and a hybrid system utilizing a natural gas peaker plant to survive a wind and solar lull that could be caused due to natural weather conditions.

## The Case Studies
This repository contains two Jupyter Notebooks that model a 20-year timeline using a 24-hour  dispatch optimization:

1. **`01_100_percent_renewable.ipynb`**: Demonstrates the capital expenditure (CapEx) required to build the battery storage necessary to survive an evening demand peak using only wind and solar.
2. **`02_hybrid_goldilocks_grid.ipynb`**: Demonstrates how introducing a dispatchable natural gas generator reduces battery CapEx, but introduces long-term operational expenses (OpEx) and carbon emissions.

## Key Insights
* **The Battery:** The 100% renewable system required heavily overbuilding solar capacity and battery storage, resulting in a higher upfront CapEx. 
* **The Fossil Fuel Cost:** While the hybrid grid was cheaper to build, the daily fuel costs associated with the natural gas peaker plant resulted in a higher Levelized Cost of Electricity (LCOE) over a 20-year horizon. 

## Run Locally
To reproduce this environment on your local machine:
1. Clone the repository.
2. Create the conda environment: `conda env create -f environment.yml`
3. Activate the environment: `conda activate pypsa-microgrid`