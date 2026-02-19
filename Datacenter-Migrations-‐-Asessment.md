## Discovery methods in Azure Migrate

Azure Migrate supports the following modes of discovery.

https://learn.microsoft.com/en-us/azure/migrate/discovery-methods-modes?view=migrate

* Discovery using appliance
* Discovery using collector
* Discovery using import
* Discovery of Arc enabled servers and SQL instances.

## Set up an appliance for physical servers
[Azure Migrate Appliance](https://learn.microsoft.com/en-us/azure/migrate/how-to-set-up-appliance-physical?view=migrate)
Download the installer script

In 2: Download Azure Migrate appliance, select Download.

## Supported workloads for appliance-based discovery

Ensure that software inventory is enabled before initiating workload discovery. Azure Migrate supports the following workloads with appliance-based discovery:

* Discovery of SQL Server instances and databases.
* Discovery of ASP.NET web apps.
* Discovery of MySQL database instances.
* Discovery of PostgreSQL instances and databases.

## Collector-based discovery

Azure Migrate collector enables offline discovery of IT estate. Using this lightweight tool, you can collect server configuration, performance, software inventory, and workload metadata without requiring connectivity to Azure during discovery. You can securely upload the collected data back to the Azure Migrate project you created. This approach is ideal for scenarios where quick discovery of your IT estate is required. It supports the discovery of VMware environments and physical or virtual servers in a hypervisor-agnostic approach.

## Key features
* Captures a one-time snapshot of server configuration data.
* Collects historical performance data.
* Discovers installed software.
* Discovers workloads such as SQL Server, web apps, PostgreSQL, and MySQL.
https://learn.microsoft.com/en-us/azure/migrate/migrate-appliance?view=migrate

<img width="1549" height="879" alt="image" src="https://github.com/user-attachments/assets/ecb2cccb-403a-492b-ab5c-3f41054f6004" />

## Appliance services

The appliance has the following services:

* Appliance configuration manager: This is a web application, which can be configured with source details to start the discovery and assessment of servers.
* Discovery agent: The agent collects server configuration metadata, which can be used to create as on-premises assessments.
* Assessment agent: The agent collects server performance metadata, which can be used to create performance-based assessments.
* Auto update service: The service keeps all the agents running on the appliance up-to-date. It automatically runs once every 24 hours.
* SQL discovery and assessment agent: Sends the configuration and performance metadata of SQL Server instances and databases to Azure.
* DRA agent: Orchestrates server replication, and coordinates communication between replicated servers and Azure. Used only when replicating servers to Azure using agentless migration.
    Gateway: Sends replicated data to Azure. Used only when replicating servers to Azure using agentless migration.
    Web apps discovery and assessment agent: sends the web apps configuration data to Azure.
