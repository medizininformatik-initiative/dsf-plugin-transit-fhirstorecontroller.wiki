Deploying the data-sharing process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE).

## Prerequisites

- A DSF installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).


## Deployment

- Add the [mii-store-controller-1.0.0.3.jar](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller/releases/download/v1.0.0.3/mii-store-controller-1.0.0.3.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller/releases/download/v1.0.0.3/mii-store-controller-1.0.0.3.jar
  ```

- Make sure the process is readable by the bpe user or group, for example by executing:

    ```
    sudo chmod 440 mii-store-controller-1.0.0.3.jar
    sudo chown root:bpe mii-store-controller-1.0.0.3.jar
    ```

## Configuration

- The configuration of the store-controller process is described [here](Process-Transit-Store_controller-Configuration-v1.0.x.x).


## Preparations & Starting the Store Controller Process

- How to prepare the DMS Kubernetes Environment before creating a FHIR Store and how to start the Store Controller process at a DMS is described [here](Process-Transit-Store-Controller-Start-v1.0.x.x).