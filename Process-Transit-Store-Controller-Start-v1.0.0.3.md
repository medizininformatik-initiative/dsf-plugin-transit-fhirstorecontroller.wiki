This page lists the necessary resources that can be used to prepare a Git Repository with 
the Kubernetes Helm Chart before triggering a  process at a DMS. The following needs to be present beforehand:

**DMS:**

- A Git Repository Holding the Helm Charts Templates
- A Kubernetes Environment with the Cloud Native Postgres Operator
- A CI/CD pipeline that actively deploys the changes in the Helm Charts (e.g, ArgoCD)

It is important to differentiate between the *DSF FHIR server* and the *DMS FHIR stores*. 
The DSF FHIR server contains all FHIR resources of the DSF needed for process flow and 
the DMS FHIR stores are Project specific stores that hold the actual data sent by DICS 
that contains the FHIR resources  (i.e. the actual data). 

## DMS: Prepare The Git Repository

The git repository structure should be as follows:

```text
fhir-stores/
├── Chart.yaml          # Metadata about the chart
├── values.yaml         # Default configuration values
└── templates/          # The actual manifest templates
```

In the [examples folder](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller/tree/develop/examples/fhir-stores) there is an example helm chart.

## DMS: Start Store Create Process

### Commandline

To start the store create process, a Task resource like the following example has to be sent to the DMS DSF FHIR server. Please replace all placeholders in the form `<REPLACE-WITH-...`>.

To send the Task resource to the DMS DSF FHIR server, the following cURL command could be used:

```shell
curl \
--cert client-certificate.pem \
--key client-certificate_private-key.pem \
-H "Accept: application/fhir+xml" -H "Content-Type: application/fhir+xml" \
-d @task.xml \
https://<dsf-fhir-base-url>/fhir/Task
```

*Notice: On Windows you need to remove the `\` multi-line command seperators.*

The individual parts of the command have the following meaning:

* `task.xml` contains the corresponding Task resource from below
* `client-certificate.pem` contains your client-certificate
* `client-certificate_private-key.pem` contains the private-key belonging to your client-certificate
* `<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server


### Task: Transit Create Store Process

```json
{
  "resourceType": "Task",
  "id": "cc07c71e-e2a4-4faa-b722-c18f2c85d2e4",
  "meta": {
    "profile": [
      "http://datamanagementunit.eu/fhir/StructureDefinition/task-create-store|1.0"
    ]
  },
  "instantiatesCanonical": "http://datamanagementunit.eu/bpe/Process/storeControllerCreate|1.0",
  "status": "requested",
  "intent": "order",
  "authoredOn": "REPLACE-WITH-DATE-TIME",
  "requester": {
    "type": "Organization",
    "identifier": {
      "system": "http://dsf.dev/sid/organization-identifier",
      "value": "REPLACE-WITH-DMS-IDENTIFIER"
    }
  },
  "restriction": {
    "recipient": [
      {
        "type": "Organization",
        "identifier": {
          "system": "http://dsf.dev/sid/organization-identifier",
          "value": "REPLACE-WITH-DMS-IDENTIFIER"
        }
      }
    ]
  },
  "input": [
    {
      "type": {
        "coding": [
          {
            "system": "http://dsf.dev/fhir/CodeSystem/bpmn-message",
            "code": "message-name"
          }
        ]
      },
      "valueString": "createFhirStore"
    },
    {
      "type": {
        "coding": [
          {
            "system": "http://dsf.dev/fhir/CodeSystem/bpmn-message",
            "code": "business-key"
          }
        ]
      },
      "valueString": "REPLACE-WITH-BUSINESS-KEY"
    },
    {
      "type": {
        "coding": [
          {
            "system": "http://medizininformatik-initiative.de/fhir/CodeSystem/data-sharing",
            "code": "project-identifier"
          }
        ]
      },
      "valueIdentifier": {
        "system": "http://medizininformatik-initiative.de/sid/project-identifier",
        "value": "REPLACE-WITH-PROJECT-IDENTIFIER"
      }
    }
  ]
}
```