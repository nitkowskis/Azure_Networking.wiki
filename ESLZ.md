## Azure landing zone design areas and conceptual architecture

[Azure landing zone design areas and conceptual architecture](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)

The Azure landing zone conceptual architecture below is an example of scaled-out target architecture intended to help organizations operate successful cloud environments that drive their business while maintaining best practices for security and governance. Each Azure landing zone implementation option provides a deployment approach and defined design principles. Learn about these design areas before choosing an implementation option. Use this architecture as a starting point. Download a [Visio file](https://github.com/MicrosoftDocs/cloud-adoption-framework/raw/main/docs/ready/enterprise-scale/media/enterprise-scale-architecture.vsdx) or [PDF file](https://github.com/MicrosoftDocs/cloud-adoption-framework/raw/main/docs/ready/enterprise-scale/media/enterprise-scale-architecture.pdf) of this architecture and modify it to fit your specific business and technical requirements when planning your landing zone implementation.

---

## Define an Azure network topology

### Virtual WAN network topology

You can use [Virtual WAN to meet large-scale interconnectivity requirements](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/virtual-wan-network-topology). Virtual WAN is a service that Microsoft manages, which reduces overall network complexity and helps to modernize your organization's network. Use a Virtual WAN topology if any of the following requirements apply to your organization:

    Your organization intends to deploy resources across several Azure regions and requires global connectivity between virtual networks in these Azure regions and multiple on-premises locations.

    Your organization intends to use a software-defined WAN (SD-WAN) deployment to integrate a large-scale branch network directly into Azure, or requires more than 30 branch sites for native IPSec termination.

    You require transitive routing between a virtual private network (VPN) and Azure ExpressRoute. For example, if you use a site-to-site VPN to connect remote branches or a point-to-site VPN to connect remote users, you might need to connect the VPN to an ExpressRoute-connected DC through Azure.

### Traditional Azure networking topology

[A traditional hub-and-spoke network topology](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/traditional-azure-networking-topology) helps you build customized, enhanced-security, large-scale networks in Azure. With this topology, you manage the routing and security. Use a traditional topology if any of the following requirements apply to your organization:

    Your organization intends to deploy resources across one or several Azure regions. You expect some traffic across Azure regions, such as traffic between two virtual networks across two different Azure regions, but you don't need a full-mesh network across all Azure regions.

    You have a low number of remote or branch locations for each region and require fewer than 30 IPSec site-to-site tunnels.

    You require full control and granularity to manually configure your Azure network routing policy.

---
## Compliance Design Areas

[Compliance Design Areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)

https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/media/alz-design-areas.svg

---

## Network topology and connectivity

[Network topology and connectivity](Network topology and connectivity)

<img width="1431" height="694" alt="network-design-overview-mg" src="https://github.com/user-attachments/assets/c4209866-a92f-4d90-b46f-0d59a022222b" />

---

[Traditional Azure networking topology](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/define-an-azure-network-topology)

<img width="1493" height="717" alt="customer-managed-topology" src="https://github.com/user-attachments/assets/7bfd009c-d596-42a2-a3af-bbfded50e6f3" />

