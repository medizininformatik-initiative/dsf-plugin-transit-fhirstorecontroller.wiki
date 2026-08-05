# Quick Start Guide

## Prerequisites

- A DSF installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- dsf-plugin-transit-dmu of version v1.0.0.2 can be found [here](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

## Step 1: Deploy Processes
Three processes have to be deployed in DSF for the dsf-plugin-transit-firestorecontroller to work.
1. [mii-process-data-sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing)<br>
   Needed is the "Data-Sharing: Merge Process" for a DMS
2. [dsf-plugin-transit-fhirstorecontroller](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller)
3. [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

All Process-jar-Files have to be deployed to the `/opt/bpe/process` folder in DSF-BPE

## Step 2: DSF Configuration for Processes
More information regarding the configuration can be found [here](Process-Transit-Store-Controller-Configuration-v1.0.0.3).