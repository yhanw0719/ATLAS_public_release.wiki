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
* 64 vCPU
* 128 GiB RAM
* Our test is done on an AWS instance (5ad.16xlarge) which cost about $2.75/hour

## prepare the environment

0) Ensure python, pip, and curl packages are available on your machine.  If you are in Ubuntu and other Debian derivative OS, this command ensures they are installed:
```{bash}
apt-get -y install python3 python3-pip curl
```

1) install supporting python libraries 

```{bash}
python3 -m venv ./virtual_env 
source  ./virtual_env/bin/activate
pip install -r requirements.txt
pip install --upgrade --force-reinstall --no-cache-dir docker-compose
```
(requirements.txt is in this git repo)


## prepare inputs
TBD - demos, preprocessor
TBD - adopt, preprocessing utility functions.

The following files and dirs need to be available to the atlas container, bind mounded accordingly:
- atlas_run.py
- atlas_settings.yaml
- settings.env
- atlas_input
- atlas_output

## run ATLAS with example inputs provided
if on linux: docker
if on HPC: singularity

## check outputs
TBD - Yuhan R code to visualize the comparison and output figures.

# License
TBD

# Getting help
TBD

# Citing ATLAS
* Ling Jin, Connor P. Jackson, Yuhan Wang, Qianmiao Chen, et al. (2024). Technology Progress and Clean Vehicle Policies on Fleet Turnover and Equity: Insights from Household Vehicle Fleet Micro-simulations with ATLAS. Transportation Planning and Technology. Forthcoming.
* Ling Jin, Alina Lazar, Caitlin Brown, Bingrong Sun, Venu Garikapati, Srinath Ravulaparthy, Qianmiao Chen, Alexander Sim, Kesheng Wu, Thomas Wenzel, C. Anna Spurlock. (2022) “What Makes You Hold on to That Old Car? Joint Insights from Machine Learning and Multinomial Logit on Vehicle-level Transaction Decisions.” Front. Future Transp., Connected Mobility and Automation. https://doi.org/10.3389/ffutr.2022.894654.
* Alina Lazar, Ling Jin, Caitlin Brown, C. Anna Spurlock, Alex Sim, Kesheng Wu. (2021) “Performance of the Gold Standard and Machine Learning in Predicting Vehicle Transactions”. IEEE International Conference on Big Data (Big Data), 3700-3704. DOI: 10.1109/BigData52589.2021.9671286