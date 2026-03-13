The Store Controller process can be used by a Data Management Site (DMS) to automate the creation of FHIR Stores for Research Projects. The infrastructure and communincation messages on which the process is based can be seen in the following figure. The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/store-controller-v1.0.x.x-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="figures/store-controller-v1.0.x.x-light.svg">
  <img alt="Store-Controller: Process Figure" src="figures/store-controller-v1.0.x.x-light.svg">
</picture>

*** Notice: The current version of the process was designed to work in the NUM Kubernetes Environment. The Process manages Helm charts to request the creation of Hapi Fhir Servers. ***

The Store-Controller is used at a DMS to prepare a FHIR Store and send back as a result the url where the Fhir Store can be reached. This process performs the following steps:

- Start the Store Controller Process at the DMS.
- Receive a notification about successfully transmitted or missing data transfer Bundles from a DIC to the DMS.
- If configured: Notification of the HRP via e-mail about successfully transmitted or missing data transfer Bundles from a DIC to the DMS.
- Prolong the data extraction period if not enough data transfer Bundles were received by the DMS from DICs.
- Notify the DMS to start merging of received data transfer Bundles after the date extraction period has expired.
- Close the data extraction period at a DIC if no data transfer Bundle was received at the DMS when starting to merge received data transfer Bundles.
- Receive the url from the DMS for researchers to access the final merged project result.

