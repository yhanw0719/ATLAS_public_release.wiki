# Introduction
## Overview of ATLAS
ATLAS is a comprehensive vehicle transaction and technology adoption microsimulator. ATLAS evolves the fleet mix of individual households by simulating the transaction (vehicle addition, disposal, and replacement) and choice (vehicle type, vintage, powertrain, and tenure) decisions in response to the co-evolving demographics, land use, and vehicle technology simulations. Different from the existing vehicle models that are either static or aggregated (e.g. stock model), ATLAS is fully disaggregated and dynamic following a sequential and circumstantial decision-making trajectory. This fine-grained approach not only enhances the realism of the simulation but also provides a nuanced understanding of the dynamics inherent in vehicle fleet evolution. ATLAS outputs are fully compatible with subsequent agent-based transportation modeling system and can enable distributional effect analysis regarding the fleet turnover among heterogeneous populations. ATLAS expands the typical new sale focused vehicle choice modeling to including used vehicle transactions that are of increasing interests to understanding the vehicle adoption behavior among lower income households.

## Functionality and main inputs/outputs
TBD

input/output variable definition and descriptions.

## Relevant publications
TBD

# Getting Started
## source code
TBD --> add link: lbnl it atlas repo here.

## recommended hardware requirements
* 64 vCPU
* 128 GiB RAM
Used aws instance 5ad.16xlarge which cost about $2.75/hour



## prepare the environment
TBD
1) install python & relevant packages

apt-get -y install python3 python3-pip curl


cat requirements.txt | grep -v ^# | xargs -n 1 pip install
(requirements.txt is in this git repo)


2a) Linux (AWS/google cloud) - docker

pip install --upgrade --force-reinstall --no-cache-dir docker-compose


2b) HPC - singularity

yum install apptainer apptainer-suid


## prepare inputs
TBD - demos, preprocessor
TBD - adopt, preprocessing utility functions.

## run ATLAS with example inputs provided
if on linux: docker
if on HPC: singularity

## check outputs
TBD

# License
TBD

# Getting help
TBD

# Citing ATLAS
TBD