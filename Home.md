# Strategic TRansport Model (STraM)
## Table of Contents
- [Introduction](#Introduction)
- [Installation](#Installation)
- [Code Structure](#Code-Structure)
- [Run the Code](#Run-the-Code)

## Introduction
This repository is the Python implementation of STraM, a two-stage stochastic mixed-integer linear program. A detailed description of the STraM model can be found at:  "[STraM: a framework for strategic national freight transport model](https://arxiv.org/abs/2304.14001)". This project aims to provide a Python-based framework for strategic transportation modelling based on the principles outlined in the paper.


## Installation
To run STraM, you'll need to set up your environment as follows:

1. Install Python: If you don't already have Python installed, follow the instructions at [python.org](https://www.python.org/downloads/) to download and install Python on your system.

2. Install Pyomo: Pyomo is the open-source optimization modelling language required for STraM. You can install it by following the instructions at [http://www.pyomo.org/installation](http://www.pyomo.org/installation).

3. Third-party Solver: STraM requires a third-party solver like Gurobi or CPLEX. For academic license and download of Gurobi visit [https://support.gurobi.com/hc/en-us/articles/4534161999889-How-do-I-install-Gurobi-Optimizer-](https://support.gurobi.com/hc/en-us/articles/4534161999889-How-do-I-install-Gurobi-Optimizer-).

4. Install Python Dependencies: Clone the repository from Git and install the packages listed in the requirements.txt


## Code structure
STraM consists of various programming scripts, including:

(1) `main.py`: The main entry point for running the entire STraM model. This script links to all other scripts and provides a user interface for running various analyses. handles workflow and user inputs, and calls the necessary scripts to execute the model.

The following python files are all imported and utilized in the main.py.

(2) `model.py`: Contains the Pyomo implementation of the STraM model as defined in the paper. This file is responsible for defining the mathematical formulation, constraints, and objectives.

(3) `ExtractResults.py`: Extracts the results from the model run and saves variables and costs as pickle files to `data/Output`.

(4) `VisualizeResults.py`: Handles the visualisation of results.

(5) `data/ConstructData.py`: Extracts data from Excel files that fit the problem defined by user input. Constructs necessary data structures based on the provided Excel files.

(6) `data/settings.py`: Defines settings for the model run, such as exchange rate, precision, and various numeric parameters. Provides a central location for managing configurable parameters.

### Data Structure Visualization
![STraM Model Data Structure](STraM_Data_Structure.png)

### Data storage and initialization from data
All relevant data and initialization is stored in the `data` folder. This folder and the other described in this section is already created in the repository. 

(1) `data/`: At the root of the data folder all the Excel files containing the data necessary for the model to run are stored. 

(2) `data/base_data`: Pickled files that are stored Python objects, created by the generate_base_data in `main.py`. These files are initialized data from the Excel file, allowing for a quicker re-initialization of the same base scenario. Will be loaded when `READ_DATA_FROM_FILE` is set to TRUE in main.py

(3) `data/Output`: Saved output from the analysis

(4) `data/figures`: Folder for saving the figure output of running the main.py file

## Run the code
The model will be run in the `main.py` file. 

The `main.py` file is subject to user inputs. The input options and their effect is described in the following table:

| Variable                | Description                                                                                                                                                                          |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `READ_DATA_FROM_FILE`     | Default set to FALSE. This variable can be set to TRUE if there exists a previous initialization with the same input as given at this time. This will load the previous initialization and reduce the runtime.                               |
| `analysis`                | Indicate the type of analysis to perform, can select from: {"standard", "only_generate_data", "risk", "single_time_period", "carbon_price_sensitivity", "run_all"}                   |
| `scenario_tree`           | Define the scenario tree for the analysis, can select from: {4Scen, 9Scen, AllScen}                                                                                                  |
| `analysis_type`           | The type of analysis to perform. For a stochastic program, select "SP"; for an expectation of expected value problem, select "EV".                                                  |
| `cvar_coeff`              | Indicate the λ form the STraM.                                                                                                                                                       |
| `cvar_alpha`              | α indicates how far in the tail we care about risk.                                                                                                                                 |
| `time_periods`            | The periods used in the analysis. To run the analysis from the paper, use the list: [2023, 2028, 2034, 2040, 2050]                                                                    |
| `num_first_stage_periods` | Indicates the number of time periods that are part of the first stage of the model. Having the same values across all scenarios.                                                   |
