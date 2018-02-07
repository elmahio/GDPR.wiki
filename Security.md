## Services

elmah.io consists of a number of microservice. Each service is responsible for one or more features on elmah.io. Services are hosted as:

- Web apps on Microsoft Azure
- Function apps on Microsoft Azure
- Windows services on Microsoft Azure Virtual Machines

Services are communicating using either Azure Service Bus or through a service REST API. All communication are routed through either HTTPS or VPN.

## Storage

Data is stored in two different data stores: Elasticsearch and Azure Blob Storage. According to GDPR, every company needs to appoint a Data Protection Officer (DPO). We've decided that only the DPO has access to the data stores directly. At elmah.io, the company CEO (Thomas Ardal) is also the DPO.

### Securing storage

Access to Elasticsearch storage is enforced using a range of measures. We restrict which IP's to allow access. We encrypt the communication between the client PC and the storage. In order to access the data, a username and password known only by the DPO needs to be inputted.

Access to Azure blob storage is enforced using 2-factor authentication. All data in blob storage is encrypted at REST. Access requires an access key known only by the DPO.

## Audit Logs

Access to customer data is logged using Windows event log. We are working on an internal support tool, that will provide a more detailed audit log. This log will not only contain information about who accesses customer data, but also which data that are looked at.