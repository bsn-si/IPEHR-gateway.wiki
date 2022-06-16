# What is IPEHR?

The IPEHR (InterPlanetary EHR) project is held to propose an alternative way of storing medical data registry. Patients’ data will be stored in the Filecoin network and will be accessed directly by stakeholders according to their personal access rights. Access rights and documents’ indexes will be stored on a blockchain in a smart-contract. Every data subject will have full unalienable control over his data and manage access rights on a personal level.

**The project is under active development and will gradually be supplemented.**

Key features of the IPEHR solution:
* all data is stored in provider-independent decentralized storage;
* data encryption;
* self-management of user’s access rights;
* data integrity and authenticity is guaranteed by a smart contract.

According to the [RFP application](https://github.com/filecoin-project/devgrants/issues/418) first stage of this project is developed with 7 milestones:
* Development of MH-ORM and structure of storage of medical data - **we are here**
* The functionality of encryption and saving/reading personal data to/from Filecoin
* Access rights management on a blockchain
* BsnGateway. Implementation of OpenEHR API, integration with MH-ORM
* Public data publishing features using the Chainlink network
* Application to manage your own medical data and access
* Testing, documentation, and deployment

# Workflow example

The following methods are based on the [standard specification of OpenEHR](https://specifications.openehr.org/releases/ITS-REST/Release-1.0.2/ehr.html)

The following workflow is showing how to create, update and find EHR information using swagger

Precondition: go to [Swagger](http://gateway.iprhr.org/swagger/index.html)
<img width="1440" alt="Screen Shot 2022-06-16 at 22 01 37" src="https://user-images.githubusercontent.com/15906120/174154411-7052f363-684d-4796-ad4d-8864d9b0d255.png">

## Create an EHR

### Create an EHR
1. Click `POST /ehr Create EHR` method
1. Click `Try it out`
1. Fill in `AuthUserId` (UUID format e.g 46f3df9f-817c-4910-825f-92d5ea595c73) and Prefer `return=representation`
1. Click `Execute`

Result: in the response, you see a created EHR with structured data in JSON format. Also in the response, you see other important information (e.g fields like ehr_id, ehr_status, ehr_access, time_created that help you to work with EHR in the future requests)

### Create EHR with id
1. Click `PUT ​/ehr​/{ehr_id} Create EHR` method
1. Click `Try it out`
1. Fill in `AuthUserId` (UUID format e.g 46f3df9f-817c-4910-825f-92d5ea595c73) and specify ehr_id (also UUID format)
1. Click `Execute`

Result: in the response, you see a created EHR with structured data in JSON format. Also in the response, you see other important information (e.g fields like ehr_id, ehr_status, ehr_access, time_created that help you to work with EHR in the future requests)

## Get EHR with different parameters

### **Getting info on created summary EHR by the subject id** - not ready
1. Click `/GET ehr/{ehr_id}`
1. Click `Try it out`
1. Put `id` from previously created EHR
1. Click `Execute`

Result: in the response, you see created before EHR with the requested ID

### Getting info on created EHR summary by id

Precondition: EHR was created and ehr_id is copied to a buffer
1. Click `/GET ehr`
1. Click `Try it out`
1. Fill in (or paste) ``ehr_id``
1. Click `Execute`

Result: in the response, you see created before EHR

### Getting info on EHR status version by time

Precondition: EHR was created and ehr_id, AuthUserId, and Prefer (return=representation) are copied to a buffer
1. Click `/GET ehr/{ehr_id}/ehr_status`
1. Click `Try it out`
1. Fill in `ehr_id, AuthUserId, and Prefer` with copied information 
1. Click `Execute`

Result: in the response, you see created before EHR status version by time

## Update EHR

### **Update EHR status with id - not ready, should check how to update Prefer**

Precondition: EHR was created and ehr_id, AuthUserId are copied to a buffer
1. Click `/PUT ehr/{ehr_id}/ehr_status`
1. Click `Try it out`
1. Fill in `ehr_id, AuthUserId` with copied information 
1. Put a new status to Prefer field
1. Click `Execute`

Result: in the response, you see an updated EHR

### Update EHR with id

Precondition: EHR was created and ehr_id, and AuthUserId are copied to a buffer
1. Click `/PUT ehr/{ehr_id}`
1. Click `Try it out`
1. Fill in `AuthUserId` with copied information 
1. Fill in a new ehr_id according to the UUID format
1. Click `Execute`

Result: in the response, you see an updated EHR

## Create a composition

### Creates the first version of a new COMPOSITION in the EHR identified by ehr_id

Precondition: EHR was created and ehr_id, AuthUserId, and Prefer (return=representation) are copied to a buffer
1. Click `/POST /ehr/{ehr_id}/composition`
1. Click `Try it out`
1. Fill in `ehr_id, AuthUserId, and Prefer` with copied information 
1. Click `Execute`

Result: in the response, you see a created composition with a lot of information inside (e.g archetype_node_id, composer, health_care_facility etc)

## Execute ad-hoc (non-stored) AQL query

### **Execute AQL query - not ready**
1. Click `/POST query/aql`
1. Click `Try it out`
1. Fill in `AuthUserId`
1. Fill in Request with necessary information
1. Click `Execute`
Result: ...
