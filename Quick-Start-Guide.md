# Quick Start Guide

## Prerequisites

- A **DSF** installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- **dsf-plugin-transit-dmu** of version v1.0.0.2 can be found [here](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)
- The Helm chart templates provided in this guide are designed for use with the **CloudNativePG (CNPG)** Kubernetes operator, which is available [here](https://cloudnative-pg.io/). If you prefer to use a different PostgreSQL operator or manage PostgreSQL without an operator, the templates must be adapted accordingly.

## Step 1: Deploy Processes
Three processes have to be deployed in DSF for the dsf-plugin-transit-firestorecontroller to work.
1. [mii-process-data-sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing)<br>
   Needed is the "Data-Sharing: Merge Process" for a DMS
2. [dsf-plugin-transit-fhirstorecontroller](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller)
3. [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

All Process-jar-Files have to be deployed to the `/opt/bpe/process` folder in DSF-BPE

## Step 2: DSF Configuration for Processes
More information regarding the configuration can be found [here](Process-Transit-Store-Controller-Configuration-v1.0.0.3).<br>
All listed environment variables are also needed for the [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu) and could already be configured.

<details>
<summary>Example: Kubernetes</summary>

<br>
The following lines must be added to the environment variables in the deployment.yaml file of the DSF-BPE if they do not already exist.

```
          env:
            - name: "EU_DATAMANAGEMENTUNIT_STORE_KUBERNETES"
              value: "true"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_HOSTNAME"
              value: "The base address of the Fhir Stores which are managed by the fhir-store-controller"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_URL"
              value: "The base address of the Git Repository containing the helm-charts"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_BRANCH"
              value: "The branch of the git repository containing the helm-charts"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_USERNAME"
              valueFrom:
                secretKeyRef:
                  name: the name of the secret containing the username of the git repository
                  key: username
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_CREDENTIALS"
              valueFrom:
                secretKeyRef:
                  name: the name of the secret containing the password of the git repository
                  key: password
```

</details>

<details>
<summary>Example: Docker</summary>
<br>
The following lines must be added to the environment variables in the docker-compose.yml file of the DSF-BPE if they do not already exist.

```
    environment:
      EU_DATAMANAGEMENTUNIT_STORE_KUBERNETES: false
```
</details>

## Step 3: Set up Helm Charts (Kubernetes only)
The **dsf-plugin-transit-fhirstorecontroller** modifies the repository containing the Kubernetes Helm charts to create project specific FHIR servers. This process relies on a predefined Helm chart directory structure, as the required paths are currently hardcoded and cannot be configured. If a different directory layout is required or preferred, the `createFhirStore(String storeId)` method in the `de.fraunhofer.isst.health.store.service.create.CreateKubernetesChart` class must be adapted accordingly.

Default structure:

```text
dmu-argocd-charts                            # Project
└── development                              # folder with same name as the branch
    ├── dmu                                  # Folder for dmu helm-charts
    │   └── templates                        # Folder with templates
    │       ├── fhir-stores                  # Folder for fhir-store templates
    │       │   └── stores-install.yaml      # Deployment template for fhir-stores
    │       └── databases                    # Folder for database templates
    │           └── dmu-stores-db.yaml       # Database template for fhir-stores
    └── values.yaml                          # Default configuration
```

<details>
<summary>stores-install.yaml</summary>

```
{{- range $store := .Values.stores }}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dmu-fhir-store-{{ $store }}
  labels:
    app: dmu-fhir-store-{{ $store }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dmu-fhir-store-{{ $store }}
  template:
    metadata:
      labels:
        app: dmu-fhir-store-{{ $store }}
    spec:
      imagePullSecrets:
        - name: fh-gitlab
      containers:
        - name: dmu-fhir-store-{{ $store }}
          image: container-registry.gitlab.cc-asp.fraunhofer.de/transit/dmu-fhir-store:{{ $.Values.fhirStore.imageVersion }}
          ports:
            - containerPort: 8080
              name: http
            - containerPort: 7979
              name: management
          imagePullPolicy: Always
          resources:
            requests:
              cpu: 500m
              memory: 2Gi
            limits:
              memory: 3Gi
          env:
            - name: JDK_JAVA_OPTIONS
              value: {{ $.Values.fhirStore.jdkJavaOptions }}
            - name: SPRING_PROFILES_ACTIVE
              value: {{ $.Values.fhirStore.profile }}
            - name: HAPI_FHIR_BULK_EXPORT_ENABLED
              value: "true"
            - name: SPRING_DATASOURCE_URL
              value: jdbc:postgresql://dmu-projects-postgres-r.develop-dmu.svc.cluster.local:5432/db{{ $store }}
            - name: SPRING_DATASOURCE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: {{$.Values.projects.databaseCredentialsSecretName}}
                  key: username
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{$.Values.projects.databaseCredentialsSecretName}}
                  key: password
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 7979
            initialDelaySeconds: 30
            timeoutSeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 7979
            initialDelaySeconds: 30
            timeoutSeconds: 5
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: dmu-fhir-store-{{ $store }}
  labels:
    app: dmu-fhir-store-{{ $store }}
spec:
  selector:
    app: dmu-fhir-store-{{ $store }}
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8080
    - name: management
      port: 7979
      protocol: TCP
      targetPort: 7979
---
{{- end }}

```

</details>

<details>
<summary>dmu-stores-db.yaml</summary>

This tempate is designed for use with the **CloudNativePG (CNPG)** Kubernetes operator.

```
{{- range $store := .Values.stores }}
---
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata:
  # K8s resource name (must be unique)
  name: {{ $store }}
spec:
  name: db{{ $store }}          # The actual DB name in Postgres
  owner: projects      # Matches the role defined above
  cluster:
    name: dmu-projects-postgres
{{- end }}

```

</details>

<details>
<summary>Example: values.yaml</summary>
<br>
This is an example for the values.yaml with one created fhir-store:

```
global:
  env: develop

{...}

stores:
- 8ee568c17910022748cd6efbf86d4d1d
```

This is an example for the values.yaml with no created fhir-store:

```
global:
  env: develop

{...}

stores: [
  ]
```

</details>

## Step 4: Test Processes
The documentation describing the steps required for testing the process is not yet available, but a link to it will be provided here once it becomes available.
