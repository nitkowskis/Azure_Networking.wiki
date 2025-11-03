## Vwan	

* Vpn 30 max tunnels
* Vwan - 2k connections
* 	Allows for transit
* 	Full transit mesh (any2any)
* 	ER 2 ER - Global Reach routes over the MSFT backbone (by-passes hub)

---
## Blueprints and Azure Policy

| Feature                | Azure Blueprints | Bicep + Deployment Stacks         |
| ---------------------- | ---------------- | --------------------------------- |
| Governance & RBAC      | Built-in         | Requires ARM/Policy integration   |
| Compliance enforcement | Built-in         | Azure Policy assignments required |
| Modularity             | Limited          | Very modular & reusable           |
| Version control        | Supported        | Full Git-based control            |
| CI/CD                  | Supported        | Full integration, more flexible   |
| Future-proof           | Legacy           | Recommended by Microsoft          |

---
## Iac	
	
	* Primary IaC Solutions for Azure
* 	IaC Solution	Language / Format	Best For	Notes
* 	Azure Bicep	Domain-specific language (DSL) for ARM	Native Azure deployments	Simplifies ARM templates with modern syntax
* 	ARM Templates (JSON)	JSON	Legacy or automation pipelines	Foundation for Bicep, still supported
* 	Terraform	HCL (HashiCorp Configuration Language)	Multi-cloud & Azure	Most popular for hybrid/multi-cloud IaC
* 	Pulumi	Real programming languages (Python, C#, TS, Go)	Dev-oriented environments	Uses code instead of DSL; integrates CI/CD easily
* 	Ansible	YAML playbooks	Configuration management + provisioning	Commonly used post-deployment (install, patch, configure)
* 	Chef/Puppet	Ruby DSL	Server configuration/state management	Legacy tools, less Azure-native now
* 	Azure Blueprints / Policy	Declarative governance	Compliance, RBAC, policy enforcement	Often used with IaC for guardrails
	
