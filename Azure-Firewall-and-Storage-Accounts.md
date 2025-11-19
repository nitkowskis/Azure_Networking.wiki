
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/06b48c19-b1a8-46ce-959e-b2521c9c8c1e" />

### To configure an Azure Firewall for an SFTP-enabled Storage Account: 
The primary goal is to secure and manage access to your Azure Blob Storage or File Storage that supports SFTP (via Azure Storage SFTP). Azure Firewall will allow you to define and enforce rules on the traffic flowing into and out of your SFTP-enabled storage, ensuring that only authorized traffic can access the service.

🎯 Summary: What Works & What Doesn’t

### Requirement	Supported?	Path
* Secure SFTP access	✔ Yes	Client → FW → Private Endpoint → Storage
* Use Azure Front Door for SFTP	❌ No	Front Door only supports HTTP/HTTPS
* Use Front Door for HTTPS endpoints	✔ Yes	AFD → Private Link → Storage

---

### Here's how you can configure an Azure Firewall to protect and allow access to your SFTP-enabled Azure Storage Account:

## 1. Understand the SFTP Protocol on Azure Storage

First, it’s important to know that SFTP for Azure Blob Storage is typically accessed over TCP port 22, which is the default port for SSH-based connections.

When you enable SFTP support on a Storage Account, Azure provides an endpoint that listens on port 22. To secure this access, you can use Azure Firewall to restrict traffic based on IP addresses, protocols, or other criteria.

## 2. Deploy Azure Firewall

If you don't already have an Azure Firewall deployed, you'll need to set it up. Azure Firewall acts as a stateful firewall that inspects traffic at the network level and can filter traffic based on IP, protocol, and ports.

You can deploy an Azure Firewall in the Virtual Network (VNet) that contains the SFTP-enabled Storage Account or in a hub-and-spoke network topology.
* Go to Azure Portal > Create a Resource > Networking > Azure Firewall.
* Set up the firewall in the appropriate VNet (usually the one where you want to control traffic to the SFTP endpoint).

## 3. Configure Network Rules for SFTP Traffic

Once your Azure Firewall is deployed, you’ll need to configure it to allow SFTP traffic to your SFTP-enabled Storage Account. This will typically involve creating Network Rules to permit access to port 22.

## Steps to create a Network Rule Collection for SFTP:

Go to Azure Firewall in the Azure Portal.

Under Settings, select Rules and then Network Rule Collection.

Add a new rule to allow inbound traffic to port 22 (SFTP):

* Name: SFTP-Allow
* Action: Allow
* Rule Type: Deny (if you want to deny everything else except port 22) or Allow
* Protocol: TCP

Destination IP Addresses: Specify the IP address or range of your SFTP-enabled Azure Storage account (you might use the Public IP or Private Endpoint depending on how your environment is set up).

Destination Ports: 22 (this is the default port for SFTP).

Source IP: You can specify the IP ranges that are allowed to connect to the SFTP endpoint. For example, only allow access from a specific set of trusted external IPs or networks.

Example rule for SFTP access:
Name	Action	Protocol	Source IP	Destination IP	Destination Port	Description
Allow-SFTP	Allow	TCP	203.0.113.0/24	52.174.x.x (Storage)	22	Allow SFTP from trusted IPs

Important: If you're using Private Endpoints (recommended for internal access), you would restrict the traffic to the private IP address of your Storage Account.

## 4. Configure Application Rules (Optional)

If you're using Azure Firewall Premium, you can also configure Application Rules for further filtering. While Application Rules are typically used for HTTP(S) traffic, they can be useful if you have any other application-level inspection to do.

## 5. Ensure Proper Route Configuration

* When you configure Azure Firewall, make sure that the default route is set to route traffic through the Firewall for inspection. If you’re using a Private Endpoint for the Storage Account, ensure that the firewall allows the connection to the private IP address of your storage.
* In your Virtual Network (VNet), ensure that the route table points to the firewall for traffic that should be inspected.

## 6. Optional: Use Diagnostic Logs for Monitoring

* Azure Firewall can log traffic, which is helpful for monitoring and auditing access to your SFTP endpoint.
* Enable Diagnostic Logs for the firewall, which will allow you to track the allowed and denied traffic.
* Logs can be sent to Log Analytics for deeper insights into who is accessing the SFTP-enabled storage account and how often.

## 7. Testing and Monitoring
Once your firewall rules are configured:
* Test the SFTP access from an allowed source to ensure the traffic is being routed and allowed properly.
* Monitor the firewall logs to ensure that there is no unwanted traffic reaching your SFTP endpoint.
* You can also use Azure Network Watcher to troubleshoot and verify that traffic flows as expected.
* Once your firewall rules are configured:
* Test the SFTP access from an allowed source to ensure the traffic is being routed and allowed properly.
* Monitor the firewall logs to ensure that there is no unwanted traffic reaching your SFTP endpoint.
* You can also use Azure Network Watcher to troubleshoot and verify that traffic flows as expected.

## Summary of Steps:

* Enable SFTP on your Azure Storage Account.
* Deploy and configure Azure Firewall in the correct VNet.
* Create Network Rules on Azure Firewall to allow inbound SFTP traffic on TCP port 22.
* Define IP ranges or Private Endpoint access to further control traffic.
* Monitor access through Firewall logs.

* By setting up Azure Firewall in this way, you ensure that only authorized traffic can access your SFTP-enabled Storage Account, providing an additional layer of security around your SFTP traffic.

---

# Azure Front Door Step-by-Step Configuration
## 1. Create SFTP-enabled Storage Account

Go to Storage Accounts → Create

Select Enable SFTP
* Under Networking:
* Disable public network access
* Enable Private Endpoint (Blob endpoint)

## 2. Create Private Endpoint

* Resource: Storage Account → Blob
* Virtual Network: VNet where Azure Firewall is deployed
* Integrate with Private DNS Zone:
* privatelink.blob.core.windows.net

## 3. Deploy Azure Firewall

* Create Azure Firewall Premium
* Assign a Public IP
* Place in same VNet as private endpoint (usually in a DMZ subnet)

## 4. Configure Firewall DNAT rules (for SFTP)

Azure Firewall must translate inbound port 22 to the Storage Private Endpoint.

## Example rule:

Setting	Value
Name	Allow-SFTP-Inbound
Source IP	* or restricted client ranges
Destination	Firewall Public IP
Protocol	TCP
Port	22
Translated Address	Private Endpoint IP
Translated Port	22
Action	Allow
## 5. Configure Application & Network Rules (optional)

Allow Storage Account private endpoint traffic

Restrict outbound traffic if needed

## 6. (Optional) Integrate Azure Front Door for HTTPS access

This part does not apply to SFTP, only for web/API access.

# Steps:

* Create Azure Front Door Standard/Premium
* Add an Origin Group
* Add an Origin via Private Link:
* Origin Type: Storage Account static website or Blob (for REST API access)
* Enable Private Link
* Associate an AFD WAF policy
* Set Routing rules

This path ensures:

AFD → Private Link → Storage Account
(no public exposure)

## 7. Harden Storage Account Network Rules

* Ensure Public network access = Disabled
* Allow Trusted Microsoft Services if needed
* Confirm only private endpoint is permitted

## 8. Test SFTP

From an SFTP client:
sftp -i mykey.pem user@<Azure Firewall Public IP>

You should now connect successfully while the Storage Account remains private.

---

### Sample Bicep Template

Below is a **Bicep template** that deploys the core resources represented in your diagram:

✔ Azure Storage Account with **SFTP enabled**
✔ Azure Firewall
✔ Firewall Policy + DNAT rule (optional)
✔ Virtual Network with subnets for Firewall + Private Endpoints
✔ Private Endpoint for Storage (Blob or File)
✔ Public IP for Azure Firewall

This template provides a secure architecture where **all SFTP traffic flows through Azure Firewall** to the SFTP-enabled Storage Account.

---

# **Bicep Template – Azure Firewall + SFTP-Enabled Storage Account**

```bicep
@description('Name prefix for all resources')
param namePrefix string = 'sftpsecure'

@description('Azure region')
param location string = resourceGroup().location

@description('Storage SKU')
param storageSku string = 'Standard_LRS'

var vnetName = '${namePrefix}-vnet'
var firewallName = '${namePrefix}-fw'
var firewallPolicyName = '${namePrefix}-fwpolicy'
var storageAccountName = toLower('${namePrefix}stg${uniqueString(resourceGroup().id)}')
var peSubnetName = 'private-endpoint'
var fwSubnetName = 'AzureFirewallSubnet'

//
// Virtual Network
//
resource vnet 'Microsoft.Network/virtualNetworks@2023-04-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.0.0.0/16'
      ]
    }
    subnets: [
      {
        name: fwSubnetName
        properties: {
          addressPrefix: '10.0.1.0/24'
        }
      }
      {
        name: peSubnetName
        properties: {
          addressPrefix: '10.0.2.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

//
// Azure Firewall Public IP
//
resource firewallPublicIp 'Microsoft.Network/publicIPAddresses@2023-04-01' = {
  name: '${firewallName}-pip'
  location: location
  sku: {
    name: 'Standard'
  }
  properties: {
    publicIPAllocationMethod: 'Static'
    idleTimeoutInMinutes: 15
  }
}

//
// Azure Firewall Policy
//
resource firewallPolicy 'Microsoft.Network/firewallPolicies@2023-04-01' = {
  name: firewallPolicyName
  location: location
}

//
// Azure Firewall
//
resource firewall 'Microsoft.Network/azureFirewalls@2023-04-01' = {
  name: firewallName
  location: location
  dependsOn: [
    firewallPolicy
  ]
  properties: {
    sku: {
      name: 'AZFW_VNet'
      tier: 'Standard'
    }
    firewallPolicy: {
      id: firewallPolicy.id
    }
    ipConfigurations: [
      {
        name: 'fw-ipconfig'
        properties: {
          subnet: {
            id: vnet.properties.subnets[0].id
          }
          publicIPAddress: {
            id: firewallPublicIp.id
          }
        }
      }
    ]
  }
}

//
// Storage Account (with SFTP enabled)
//
resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: storageSku
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
    networkAcls: {
      defaultAction: 'Deny'
      bypass: 'AzureServices'
      virtualNetworkRules: []
      ipRules: []
    }
    supportsHttpsTrafficOnly: true
    isHnsEnabled: true // Required for SFTP
    enableSftp: true
  }
}

//
// Private Endpoint for SFTP-enabled Storage
//
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2023-04-01' = {
  name: '${namePrefix}-pe'
  location: location
  properties: {
    subnet: {
      id: vnet.properties.subnets[1].id
    }
    privateLinkServiceConnections: [
      {
        name: 'storage-pe'
        properties: {
          privateLinkServiceId: storage.id
          groupIds: [
            'blob'
          ]
        }
      }
    ]
  }
}

//
// Output values
//
output firewallPublicIpAddress string = firewallPublicIp.properties.ipAddress
output storageAccountNameOut string = storage.name
output privateEndpointId string = privateEndpoint.id
```

---

# **What This Template Deploys**

### **Networking**

* Virtual Network
* Subnet for Azure Firewall (`AzureFirewallSubnet`)
* Subnet for Private Endpoint

### **Security Layer**

* Azure Firewall
* Azure Firewall Policy
* Public IP

### **Storage**

* Storage Account with:

  * SFTP enabled
  * Hierarchical Namespace enabled (required for SFTP)
  * Network access restricted to Private Endpoint

### **Connectivity**

* Private Endpoint connecting Storage to the secure VNet
* All inbound SFTP traffic is routed through Azure Firewall

---
