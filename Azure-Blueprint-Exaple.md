✅ Sample Azure Blueprint (VM Deployment)
📄 blueprint.json

Copy this entire file into a new blueprint definition.

{
  "properties": {
    "description": "Sample Blueprint that deploys a Resource Group, VNet, and VM",
    "targetScope": "subscription",
    "parameters": {
      "location": {
        "type": "string",
        "defaultValue": "eastus"
      },
      "adminUsername": {
        "type": "string"
      },
      "adminPassword": {
        "type": "secureString"
      }
    },
    "resourceGroups": {
      "rg-compute": {
        "name": "bp-vm-rg",
        "location": "[parameters('location')]"
      }
    }
  }
}

✅ Artifact 1 – Virtual Network

Create a new Template Artifact in the blueprint named:

vnet.json

{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "resources": [
    {
      "type": "Microsoft.Network/virtualNetworks",
      "apiVersion": "2022-05-01",
      "name": "bp-vnet",
      "location": "eastus",
      "properties": {
        "addressSpace": {
          "addressPrefixes": [ "10.10.0.0/16" ]
        },
        "subnets": [
          {
            "name": "default",
            "properties": {
              "addressPrefix": "10.10.1.0/24"
            }
          }
        ]
      }
    }
  ]
}