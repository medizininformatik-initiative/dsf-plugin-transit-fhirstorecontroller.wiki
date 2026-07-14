The Store Controller process can be configured using the following environment variables. 
Add the necessary environment variables to the `/opt/bpe/docker-compose.yml` file of your BPE.

## DMS Mandatory

### EU_DATAMANAGEMENTUNIT_STORE_KUBERNETES
- **Property:** eu.datamanagementunit.store.kubernetes
- **Required:** if deployed to Kubernetes
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Descripes if dsf is deployed to kubernetes
- **Example:** `false`


## DMS Mandatory for Kubernetes

### EU_DATAMANAGEMENTUNIT_STORE_HOSTNAME
- **Property:** eu.datamanagementunit.store.hostname
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Base URL the store controllers share
- **Example:** `http://dmu-fhir-store`


### EU_DATAMANAGEMENTUNIT_STORE_GIT_URL
- **Property:** eu.datamanagementunit.store.git.url
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Base URL of the git repository that holds the Kubernetes Helm Charts
- **Example:** `https://github/dmu-argocd-charts.git`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_BRANCH
- **Property:** eu.datamanagementunit.store.git.branch
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git Branch that should be pulled
- **Example:** `main`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_USERNAME
- **Property:** eu.datamanagementunit.store.git.username
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git User with access to the repository
- **Example:** `main`

### EU_DATAMANAGEMENTUNIT_STORE_GIT_CREDENTIALS
- **Property:** eu.datamanagementunit.store.git.credentials
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_storeControllerCreate
- **Description:** Git User password
- **Example:** `main`