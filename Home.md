# Introduction
## Overview of ATLAS
ATLAS is a comprehensive vehicle transaction and technology adoption microsimulator. ATLAS evolves the fleet mix of individual households by simulating the transaction (vehicle addition, disposal, and replacement) and choice (vehicle type, vintage, powertrain, and tenure) decisions in response to the co-evolving demographics, land use, and vehicle technology simulations. Different from the existing vehicle models that are either static or aggregated (e.g. stock model), ATLAS is fully disaggregated and dynamic following a sequential and circumstantial decision-making trajectory. This fine-grained approach not only enhances the realism of the simulation but also provides a nuanced understanding of the dynamics inherent in vehicle fleet evolution. ATLAS outputs are fully compatible with subsequent agent-based transportation modeling system and can enable distributional effect analysis regarding the fleet turnover among heterogeneous populations. ATLAS expands the typical new sale focused vehicle choice modeling to including used vehicle transactions that are of increasing interests to understanding the vehicle adoption behavior among lower income households.

### Modeling Framework
ATLAS consists of three major modules (Figure 1): (i) the static household fleet mix module; (ii) the dynamic vehicle transaction decision module; and (iii) the dynamic vehicle choice module. Currently, all constituent models are estimated and calibrated for the San Francisco Bay Area; the estimation and validation of each module is described in Jin et al. (2024). 

![Figure 1. ATLAS Modeling Framework ](https://github.com/yhanw0719/ATLAS_public_release/blob/main/flowchart.png?raw=true)




# Getting Started
## source code
To run ATLAS, it is NOT needed to access the source code repo, as it has been containerized and can be called by following our step-by-step guide below. If you are interested, an archive of ATLAS source code can be found in "source" folder within this repo. Alternatively, the latest source code used for building ATLAS container are stored in https://github.com/lbnl-science-it/atlas.

## recommended hardware requirements
To run the entire San Francisco Bay Area population of vehicles, the following hardware specs are recommended:
* 64 vCPU
* 128 GiB RAM
* Our test is done on an AWS instance (5ad.16xlarge) which cost about $2.75/hour

## prepare the environment
First, clone this git repo by 
```
git clone https://github.com/yhanw0719/ATLAS_public_release.git
```

Next, ensure python3, pip, and curl packages are available on your machine. For example, if you are in Ubuntu and other Debian derivative OS (e.g. Ubuntu instances on AWS), this command ensures they are installed:
```{bash}
apt-get -y install python3 python3-pip curl
```

[If you are on Mac, these commands will ensure they are installed:
```{bash}
brew install python 
brew install pip 
brew install curl
```]: #

Then, make sure to install supporting python libraries. The following example will work if you are on a Ubuntu Linux environment: (1) activating a python virtual environment for pip install; (2) install the required python packages listed in the file requirements.txt.

```{bash}
python3 -m venv ~/atlas_virtual_env 
source  ~/atlas_virtual_env/bin/activate
cd /the_run_document_dir/
pip install -r requirements.txt
pip install --upgrade --force-reinstall --no-cache-dir docker-compose
```
Note that requirements.txt can be found in this git repo.


## prepare inputs

### extract population data from DEMOS
data_clean.py

### preprocessing ADOPT

## example runs

Go to your working folder that you cloned ATLAS code, $WORKDIR. Then download data from [here](https://www.dropbox.com/scl/fo/f96clg7z6xffrmxrx7olz/AO8woF0ynmTOGqMTAUBWgAs?rlkey=cz9ja685zvzhwnhlk0rtgwirz&st=0ne03luv&dl=0), and store them in correponsponding paths under $WORKDIR/atlas. Some of the files are needed for both real and example ATLAS simulations, including:
```
/$WORKDIR/atlas/atlas_input/accessbility_2015.RData
/$WORKDIR/atlas/atlas_input/accessbility2017.RData
/$WORKDIR/atlas/atlas_input/cpi.csv
/$WORKDIR/atlas/atlas_input/modeaccessibility.csv
/$WORKDIR/atlas/atlas_input/psid_names.Rdat
```
The others are for example run purposes only, and can be deleted or replaced by user inputs for real ATLAS runs. They include:
```
/$WORKDIR/atlas/atlas_input/year2017/* ## population data of year 2017 from DEMOS
/$WORKDIR/atlas/atlas_input/year2019/* ## population data of year 2018 from DEMOS
/$WORKDIR/atlas/atlas_input/year2021/* ## population data of year 2018 from DEMOS
/$WORKDIR/atlas/atlas_input/adopt/example/* ## Aggregated vehicle sales and sales weighted vehicle attributes from ADOPT for the tutorial run  
```

## control settings via yaml file
For customizing your own ATLAS run, you can easily modify setup by revising atlas_settings.yaml. It should be found under $WORKDIR, if you have successfully cloned this git repo. 
```
vi $WORKDIR/atlas/atlas_settings.yaml
```
Below is a dictionary of parameters that can be fine-tuned in the yaml file. Parameters not listed are for internal testing purposes and we recommend not to modify them. If you have specific needs, please contact our team for more details. 
* start_year: simulation start year, for SFB simulation, the start year should be set to 2017 (Note that the start year also gets simulated)
* end_year: simulation end year
* vehicle_ownership_freq: simulation time step in years, can be 1 or 2
* container_manager: If you are in High Performance Computing (HPC) cluster environment, put "singularity" here; If you are in Amazon Web Service (AWS), Google Cloud, or Mac environments, put "docker" here. 
* pull_latest: whether to pull the latest container when launching ATLAS run, default = TRUE
* atlas_adscen: name of ADOPT scenario to be used (you can find corresponding folder names under $WORKDIR/atlas/atlas_input/adopt); available options include: example = for tutorial run only, baseline = central base case; ess_cons = assuming staganating battery price (conservative case), zev_mandate = assuming 2035 zero-emission vehicles mandate (aggressive case)
* atlas_num_processes: number of processors to be used for parallel simulation, default = 10  
* atlas_rebfactor: whether to turn on rebate incentive, 0 = no, 1 = yes
* atlas_taxfactor: 1 # whether to turn on tax credit incentive, 0 = no, 1 = yes

Note: For ATLAS tutorial runs, you do NOT need to modify anything, except "container_manager" option. 


## Check before running ATLAS
We recommend checking the following to avoid common pitfalls:
1) Make sure you pull the latest atlas_settings.yaml from this git repo, so that the container version number is set to be up-to-date.
2) Double-check your setup in atlas_settings.yaml, especially container_manager, atlas_adscen, and atlas_num_processes. Note that if you encounter "error reading from connection", it can be a hint of your atlas_num_processes being too large. 
3) For each simulation year (including start and end years, and steps in between), double-check you have a corresponding input folder that contains:
```
$WORKDIR/atlas/atlas_input/year*/blocks.csv
$WORKDIR/atlas/atlas_input/year*/graves.csv  ## NOT needed for start year 2017
$WORKDIR/atlas/atlas_input/year*/households.csv
$WORKDIR/atlas/atlas_input/year*/jobs.csv
$WORKDIR/atlas/atlas_input/year*/persons.csv
$WORKDIR/atlas/atlas_input/year*/residential.csv
```
You should also have other inputs as listed in "prepare inputs" step. 
4) backup outputs from prior runs if useful and clean them before launching new runs:
```
rm $WORKDIR/atlas/atlas_input/year*/*RData
rm $WORKDIR/atlas/atlas_output/*
```

## Launch ATLAS run
Once your inputs and settings are ready, submit the python run script by:
```
python atlas_run.py -v
```

## Examine ATLAS outputs
After completing each simulation step, ATLAS will generate two output files for the corresponding output year:
```
$WORKDIR/atlas/atlas_output/
$WORKDIR/atlas/atlas_output/
``` 
For example runs, each simulation step takes ~1-5 minutes. Example outputs for year 2017 can be downloaded [here](https://www.dropbox.com/scl/fo/mslyoy8x7m1i1drzuba3x/AODcw1QaXxO8LsMOy1ywH-Y?rlkey=fkgklra0ilqentx7o6n438bqa&st=t3m7wrxk&dl=0) to get a sense of how outputs look like. An R script is also provided in the same folder for making example visualizations below:

<img src="https://github.com/yhanw0719/ATLAS_public_release/blob/main/example_powertrain_distribution.png?raw=true" width="400" height="300">

<img src="https://github.com/yhanw0719/ATLAS_public_release/blob/main/example_bodytype_distribution.png?raw=true" width="400" height="300">

<img src="https://github.com/yhanw0719/ATLAS_public_release/blob/main/example_number_of_vehicles_distribution.png?raw=true" width="400" height="300">


# Getting help
If you have further questions, please contact Dr. Ling Jin (ljin@lbl.gov). 


# Citing ATLAS
* Ling Jin, Connor P. Jackson, Yuhan Wang, Qianmiao Chen, et al. (2024). Technology Progress and Clean Vehicle Policies on Fleet Turnover and Equity: Insights from Household Vehicle Fleet Micro-simulations with ATLAS. Transportation Planning and Technology. Forthcoming.
* Ling Jin, Alina Lazar, Caitlin Brown, Bingrong Sun, Venu Garikapati, Srinath Ravulaparthy, Qianmiao Chen, Alexander Sim, Kesheng Wu, Thomas Wenzel, C. Anna Spurlock. (2022) “What Makes You Hold on to That Old Car? Joint Insights from Machine Learning and Multinomial Logit on Vehicle-level Transaction Decisions.” Front. Future Transp., Connected Mobility and Automation. https://doi.org/10.3389/ffutr.2022.894654.
* Alina Lazar, Ling Jin, Caitlin Brown, C. Anna Spurlock, Alex Sim, Kesheng Wu. (2021) “Performance of the Gold Standard and Machine Learning in Predicting Vehicle Transactions”. IEEE International Conference on Big Data (Big Data), 3700-3704. DOI: 10.1109/BigData52589.2021.9671286