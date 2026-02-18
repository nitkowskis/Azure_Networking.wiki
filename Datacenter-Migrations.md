Discovery methods in Azure Migrate

Azure Migrate supports the following modes of discovery.

https://learn.microsoft.com/en-us/azure/migrate/discovery-methods-modes?view=migrate


* Discovery using appliance
* Discovery using collector
* Discovery using import
* Discovery of Arc enabled servers and SQL instances.



https://learn.microsoft.com/en-us/azure/migrate/migrate-appliance?view=migrate

<img width="1549" height="879" alt="image" src="https://github.com/user-attachments/assets/ecb2cccb-403a-492b-ab5c-3f41054f6004" />

Appliance services

The appliance has the following services:

* Appliance configuration manager: This is a web application, which can be configured with source details to start the discovery and assessment of servers.
* Discovery agent: The agent collects server configuration metadata, which can be used to create as on-premises assessments.
* Assessment agent: The agent collects server performance metadata, which can be used to create performance-based assessments.
* Auto update service: The service keeps all the agents running on the appliance up-to-date. It automatically runs once every 24 hours.
* SQL discovery and assessment agent: Sends the configuration and performance metadata of SQL Server instances and databases to Azure.
* DRA agent: Orchestrates server replication, and coordinates communication between replicated servers and Azure. Used only when replicating servers to Azure using agentless migration.
    Gateway: Sends replicated data to Azure. Used only when replicating servers to Azure using agentless migration.
    Web apps discovery and assessment agent: sends the web apps configuration data to Azure.
