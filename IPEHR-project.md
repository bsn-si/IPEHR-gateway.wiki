### What is IPEHR?

The IPEHR (InterPlanetary EHR) project is held to propose an alternative way of storing medical data registry. Patients’ data will be stored in the Filecoin network and will be accessed directly by stakeholders according to their personal access rights. Access rights and documents’ indexes will be stored on a blockchain in a smart-contract. Every data subject will have full unalienable control over his data and manage access rights on a personal level.

**The project is under active development and will gradually be supplemented.**

Key features of the IPEHR solution:
* all data is stored in a provider independent decentralized storage;
* data encryption;
* self management of user’s access rights;
* data integrity and authenticity is guaranteed by a smart contract.

According to the [RFP application](https://github.com/filecoin-project/devgrants/issues/418) first stage of this project is developed with 7 milestones:
* Development of MH-ORM and structure of storage of medical data - **we are here**
* The functionality of encryption and saving/reading personal data to/from Filecoin
* Access rights management on a blockchain
* BsnGateway. Implementation of OpenEHR API, integration with MH-ORM
* Public data publishing features using the Chainlink network
* Application to manage your own medical data and access
* Testing, documentation and deployment

### What do we have?

The following methods are based on the [standard specification of OpenEHR](https://specifications.openehr.org/releases/ITS-REST/Release-1.0.2/ehr.html)

## Workflow example

The following workflow is showing how to create, update and find EHR information using swagger

Precondition: go to [Swagger](http://gateway.iprhr.org/swagger/index.html)

### Create an EHR
1. Click `POST /ehr Create EHR` method
1. Click `Try it out`
1. Put necessary information (e.g ...)
1. Click `Execute`
Result: in the response, you see a created EHR with structured data in JSON format. Also here is data (e.g fields like id, summary by id, that help you work with EHR in the future. 

### Getting info on created summary EHR by subject id
1. Click `/GET ehr`
1. Click `Try it out`
1. Put `subject id` from previously created EHR
1. Click `Execute`
Result: in the response, you see created before EHR with only requested id

### Getting info on created EHR summary by id
1. Click `/GET ehr/{ehr_id}`
1. Click `Try it out`
1. Put `id` from previously created EHR
1. Click `Execute`
Result: in the response, you see created before EHR with requested ID

### Getting info on EHR status version by time
1. Click `/GET ehr/{ehr_id}/ehr_status`
1. Click `Try it out`
1. Put `id` from previously created EHR
1. Click `Execute`
Result: in the response, you see created before EHR status version by time

### Update EHR status with id
1. Click `/PUT ehr/{ehr_id}/ehr_status`
1. Click `Try it out`
1. Put `id` from previously created EHR
1. Put a new status
1. Click `Execute`
Result: in the response, you see an updated EHR

### Update EHR with id
1. Click `/PUT ehr/{ehr_id}`
1. Click `Try it out`
1. Put a new ID
1. Click `Execute`
Result: in the response, you see updated EHR