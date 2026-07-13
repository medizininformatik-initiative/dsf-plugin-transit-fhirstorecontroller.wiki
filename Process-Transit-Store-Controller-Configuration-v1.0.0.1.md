The Store Controller process can be configured using the following environment variables. 
Add the necessary environment variables to the `/opt/bpe/docker-compose.yml` file of your BPE.

## DMS Mandatory

### EU_DATAMANAGEMENTUNIT_STORE_HOSTNAME
- **Property:** eu.datamanagementunit.store.hostname
- **Required:** Yes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Base URL the store controllers share
- **Example:** `http://dmu-fhir-store`


### EU_DATAMANAGEMENTUNIT_STORE_GIT_URL
- **Property:** eu.datamanagementunit.store.git.url
- **Required:** Yes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Base URL of the git repository that holds the Kubernetes Helm Charts
- **Example:** `https://github/dmu-argocd-charts.git`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_BRANCH
- **Property:** eu.datamanagementunit.store.git.branch
- **Required:** Yes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git Branch that should be pulled
- **Example:** `main`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_USERNAME
- **Property:** eu.datamanagementunit.store.git.username
- **Required:** Yes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git User with access to the repository
- **Example:** `main`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_CREDENTIALS
- **Property:** eu.datamanagementunit.store.git.credentials
- **Required:** Yes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git User password
- **Example:** `main`



