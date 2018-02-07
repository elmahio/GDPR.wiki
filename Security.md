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

## Customer Data

### Access to data

No one in the company has access to Customer Data, unless explicitely approved by the customer in order to carry out support. When the support case is closed, the approval expires and a new approval will be needed for the next support case (even if it is the same customoer).

We do not allow remote access to our systems, and we only share data with the following entities.

### Thirdparties

#### Intercom

We share the customers name and email, in order to send emails to the customer during the trial period as well as transactional emails about failed payment, new features and similar.

#### Paymill

We share the company name of the customer with Paymill. Paymill is used to charge customers the monthly/yearly fee and that requires a named identifier of each customer.

#### Mailchimp

Customers can opt in for our quarterly newsletter. When doing so, we share their name and email with Mailchimp in order to send and personalize the newsletter to each customer.

#### Mandrill

We use Mandrill for sending transactional emails. We share the customer email with Mandrill in order to be able to send the message.