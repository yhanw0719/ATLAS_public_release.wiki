# Introduction
## Overview of ATLAS
TBD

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