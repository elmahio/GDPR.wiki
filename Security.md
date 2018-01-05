elmah.io consists of a number of microservice. Each service is responsible for one or more features on elmah.io. Services are hosted as:

- Web apps on Microsoft Azure
- Function apps on Microsoft Azure
- Windows services on Microsoft Azure Virtual Machines

Services are communicating using either Azure Service Bus or through a service REST API. All communication are routed through either HTTPS or VPN.