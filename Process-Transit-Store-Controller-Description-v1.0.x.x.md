The Store Controller process can be used by a Data Management Site (DMS) to automate the creation of FHIR Stores for Research Projects. The infrastructure and communincation messages on which the process is based can be seen in the following figure. The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

*** Notice: The current version of the process was designed to work in the NUM Kubernetes Environment. The Process manages Helm charts to request the creation of Hapi Fhir Servers. ***

## Store Controller: Create Store

The Store-Controller is used at a DMS to prepare a FHIR Store and send back as a result the url where the Fhir Store can be reached. This process performs the following steps:

<picture>
  <source srcset="figures/store-controller-create.png">
  <img alt="Store-Controller: Process Figure" src="figures/store-controller-create.png">
</picture>

- Start the Store Controller Process at the DMS.
- Extract the Project ID information from the starting task.
- Clone the current state of the git repository where the Helm Charts of the Fhir stores are located. Modify the chart with the new request project id value to request the creation of a FHIR Store and its corresponding Database. Commit the changes to the repository.
- Wait for the configured time so the CI/CD pipeline that reads the Helm Chart to update the deployment in the Environment.
- Check if the store was successfully created. If not wait for the configure time. If yes continue.
- Send the URL of the created FHIR Store back to the requesting Process.

## Store Controller: Delete Store

The Store-Controller is used at a DMS to prepare a FHIR Store and send back as a result the url where the Fhir Store can be reached. This process performs the following steps:

<picture>
  <source srcset="figures/store-controller-create.png">
  <img alt="Store-Controller: Process Figure" src="figures/store-controller-create.png">
</picture>

- Start the Store Controller Process at the DMS.
- Extract the Project ID information from the starting task.
- Clone the current state of the git repository where the Helm Charts of the Fhir stores are located. Modify the chart with the new request project id value to request the creation of a FHIR Store and its corresponding Database. Commit the changes to the repository.
- Wait for the configured time so the CI/CD pipeline that reads the Helm Chart to update the deployment in the Environment.
- Check if the store was successfully created. If not wait for the configure time. If yes continue.
- Send the URL of the created FHIR Store back to the requesting Process.

git@github.com:medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller.wiki.git
