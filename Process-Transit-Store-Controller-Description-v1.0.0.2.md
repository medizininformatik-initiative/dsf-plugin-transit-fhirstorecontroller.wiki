The Store Controller process can be used by a Data Management Site (DMS) to automate the creation of FHIR Stores for Research Projects. The infrastructure and communincation messages on which the process is based can be seen in the following figure. The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

*** Notice: The current version of the process was designed to work in the NUM Kubernetes Environment. The Process manages Helm charts to request the creation of Hapi Fhir Servers. ***

## Store Controller: Create Store

The Store-Controller: Create Store Process is used at a DMS to prepare a FHIR Store and send back as a result the url where the Fhir Store can be reached. This process performs the following steps:

<picture>
  <source srcset="figures/store-controller-create_v1.0.0.2.png">
  <img alt="Store-Controller: Process Figure" src="figures/store-controller-create.png">
</picture>

- Start the Store Create Process at the DMS.
- Extract the Project ID information from the starting task, create a storeID based on the Project ID.
- Clone the current state of the git repository where the Helm Charts of the Fhir stores are located. Modify the chart with the new request project id value to request the creation of a FHIR Store and its corresponding Database. Commit the changes to the repository.
- Wait for the configured time so the CI/CD pipeline that reads the Helm Chart to update the deployment in the Environment.
- Check if the store was successfully created. If not wait for the configured time. If yes continue.
- Send the URL of the created FHIR Store back to the requesting Process.

## Store Controller: Delete Store

The Store-Controller: Delete Store Process is used at a DMS to remove a FHIR Store from the Kubernetes environment. This process performs the following steps:

<picture>
  <source srcset="figures/store-controller-delete_v1.0.0.2.png">
  <img alt="Store-Controller: Process Figure" src="figures/store-controller-delete.png">
</picture>

- Start the Delete Store Process at the DMS.
- Extract the Project ID information from the starting task, create a storeID based on the Project ID.
- Clone the current state of the git repository where the Helm Charts of the FHIR stores are located. 
  Modify the chart by removing the storeID value to indicate the removal of the FHIR Store and its corresponding Database. Commit the changes to the repository.
- Wait for the configured time so the CI/CD pipeline that reads the Helm Chart to update the deployment in the Environment.
- Check if the store was successfully removed. If not wait for the configure time. If yes continue.
- The process ends.
