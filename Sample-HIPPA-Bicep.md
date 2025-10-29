## This Landing Zone template is modular, auditable, and can be integrated into Azure DevOps or GitHub Actions CI/CD pipelines. It’s ready for:
	• Multiple hospitals / clinics
	• HIPAA compliance
	• Secure networking, monitoring, and RBAC

Extend this template next to include:
	• Azure Firewall / NSGs
	• VPN or ExpressRoute connections
	• Azure Sentinel integration for SOC monitoring
	• Managed SQL + Storage with TDE


Azure SQL enables TDE by default, encrypting the database at rest without application changes. You can also manage your own keys using Azure Key Vault (BYOK – Bring Your Own Key).



## Bicep for HIPPA

| Feature                      | Description                                                |
| ---------------------------- | ---------------------------------------------------------- |
| **Resource Groups**          | Segregates networking, compute, monitoring                 |
| **Virtual WAN + Hub**        | Hub-Spoke architecture for secure connectivity             |
| **Key Vault**                | Secrets & certificates with soft delete + purge protection |
| **Log Analytics Workspace**  | Central monitoring, security, audit logs                   |
| **Azure Policy Assignments** | Enforce encryption and Key Vault best practices            |
| **RBAC**                     | Compliance team = Reader; IT Security = Owner              |
| **HIPAA Ready**              | Encryption, access control, monitoring, network isolation  |

---

## Key Points for HIPAA Compliance
* Resource	Encryption	Notes
* Azure SQL DB	TDE (Service-managed by default, CMK optional)	Encrypts database files and backups
* Azure Storage	Encryption at rest (service-managed or CMK)	Use CMK for full key control
* Key Vault	Soft delete + purge protection	Can store keys for SQL & Storage
* Network	Private endpoints / VNet integration	Minimize public exposure
* Access Control	RBAC + Managed Identity	Limit access to sensitive data

---
## Deployment Order in Bicep Landing Zone

## Resource Groups: Networking, Compute, Monitoring
## Key Vault: Store CMKs for SQL and Storage
## Virtual WAN / Hub: Secure network backbone
## Storage Account: Encrypted, private endpoint optional
## SQL Server & Database: TDE enabled
## RBAC & Policy Assignments: Enforce compliance

---

## Code Sample## 

@description('Azure region for resources')
param location string = 'EastUS'

@description('Prefix for all resources')
param prefix string = 'healthcare'

@description('Object ID of compliance team for Reader access')
param complianceTeamObjectId string

@description('Object ID of IT Security team for Owner access')
param itSecurityTeamObjectId string

// -----------------------------
// Resource Groups
// -----------------------------
resource rgNetworking 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: '${prefix}-rg-networking'
  location: location
}

resource rgCompute 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: '${prefix}-rg-compute'
  location: location
}

resource rgMonitoring 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: '${prefix}-rg-monitoring'
  location: location
}

// -----------------------------
// Virtual WAN & Hub (Hub-Spoke Networking)
// -----------------------------
resource vwan 'Microsoft.Network/virtualWans@2022-05-01' = {
  name: '${prefix}-vwan'
  location: location
  properties: {
    type: 'Standard'
    allowBranchToBranchTraffic: true
    allowVnetToVnetTraffic: true
    disableVpnEncryption: false
    office365LocalBreakoutCategory: 'Optimize'
  }
}

resource vhub 'Microsoft.Network/virtualHubs@2022-05-01' = {
  name: '${prefix}-vhub'
  location: location
  properties: {
    virtualWan: {
      id: vwan.id
    }
    addressPrefix: '10.0.0.0/24'
    sku: 'Standard'
  }
  dependsOn: [
    vwan
  ]
}

// -----------------------------
// Key Vault for Secrets & Certificates
// -----------------------------
resource keyVault 'Microsoft.KeyVault/vaults@2022-07-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    sku: {
      family: 'A'
      name: 'standard'
    }
    tenantId: subscription().tenantId
    enableSoftDelete: true
    enablePurgeProtection: true
    accessPolicies: [
      {
        tenantId: subscription().tenantId
        objectId: complianceTeamObjectId
        permissions: {
          secrets: [
            'get'
            'list'
          ]
        }
      }
      {
        tenantId: subscription().tenantId
        objectId: itSecurityTeamObjectId
        permissions: {
          keys: [
            'get'
            'list'
            'create'
            'delete'
          ]
          secrets: [
            'get'
            'list'
            'set'
            'delete'
          ]
        }
      }
    ]
  }
  dependsOn: [
    rgNetworking
  ]
}

// -----------------------------
// Log Analytics Workspace for Monitoring & Security
// -----------------------------
resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2021-06-01' = {
  name: '${prefix}-law'
  location: location
  properties: {
    retentionInDays: 90
    sku: {
      name: 'PerGB2018'
    }
  }
  dependsOn: [
    rgMonitoring
  ]
}

// -----------------------------
// Azure Policy Assignments for Compliance
// -----------------------------
resource policyStorageEncryption 'Microsoft.Authorization/policyAssignments@2022-09-01' = {
  name: '${prefix}-policy-storage-encryption'
  properties: {
    displayName: 'Require Storage Account Encryption'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/StorageAccountEncryption'
    enforcementMode: 'Default'
  }
  dependsOn: [
    rgCompute
  ]
}

resource policyKeyVaultSoftDelete 'Microsoft.Authorization/policyAssignments@2022-09-01' = {
  name: '${prefix}-policy-kv-softdelete'
  properties: {
    displayName: 'Enforce Key Vault Soft Delete and Purge Protection'
    policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/KeyVaultSoftDelete'
    enforcementMode: 'Default'
  }
  dependsOn: [
    keyVault
  ]
}

// -----------------------------
// Role Assignments
// -----------------------------
resource complianceReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(complianceTeamObjectId, rgMonitoring.id, 'Reader')
  properties: {
    principalId: complianceTeamObjectId
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7') // Reader
    scope: rgMonitoring.id
  }
  dependsOn: [
    rgMonitoring
  ]
}

resource itSecurityOwnerRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(itSecurityTeamObjectId, keyVault.id, 'Owner')
  properties: {
    principalId: itSecurityTeamObjectId
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '8e3af657-a8ff-443c-a75c-2fe8c4bcb635') // Owner
    scope: keyVault.id
  }
  dependsOn: [
    keyVault
  ]
}
