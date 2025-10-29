## Vwan	

* Vpn 30 max tunnels
* Vwan - 2k connections
* 	Allows for transit
* 	Full transit mesh (any2any)
* 	ER 2 ER - Global Reach routes over the MSFT backbone (by-passes hub)
	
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
	
## Azure Policy and Blueprints	Bicep Template

This Landing Zone template is modular, auditable, and can be integrated into Azure DevOps or GitHub Actions CI/CD pipelines. It’s ready for:
	• Multiple hospitals / clinics
	• HIPAA compliance
	• Secure networking, monitoring, and RBAC

I can extend this template next to include:
	• Azure Firewall / NSGs
	• VPN or ExpressRoute connections
	• Azure Sentinel integration for SOC monitoring
	• Managed SQL + Storage with TDE


Azure SQL enables TDE by default, encrypting the database at rest without application changes. You can also manage your own keys using Azure Key Vault (BYOK – Bring Your Own Key).

