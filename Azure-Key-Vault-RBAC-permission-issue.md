Azure Key Vault RBAC permission issue — especially common when creating secrets via Portal, CLI, Bicep, Blueprints, or pipelines.

❌ "The operation is not allowed by RBAC…"

It means your identity does not currently have permission to create secrets in that Key Vault, or the role was just assigned and hasn’t propagated yet.

Let’s fix it quickly. 👇

✅ Step 1 — Confirm Key Vault Authorization Mode

Open the Key Vault in Azure Portal:

Key Vault → Access configuration

Look for:

Permission model: Azure role-based access control (RBAC)


If it says RBAC, Access Policies will NOT work — only RBAC roles apply.

✅ Step 2 — Assign the Correct Role

You (or your deployment identity) need one of these roles at the Key Vault scope:

🔐 Minimum Role for Secret Creation
Key Vault Secrets Officer

🔐 Full Control (Admin / automation)
Key Vault Administrator

📌 Assign via Portal

    Go to the Key Vault

    Click Access control (IAM)

    Click Add → Role assignment

    Select:

        Role: Key Vault Secrets Officer (or Administrator)

        Assign access to: User / Service Principal / Managed Identity

    Save

⏱️ Wait 1–5 minutes for propagation.
✅ Step 3 — Verify Your Permissions
Azure CLI

Run:

az role assignment list --assignee <your-email-or-objectId> --scope <keyVaultResourceId>

Confirm you see:

Key Vault Secrets Officer

or
Key Vault Administrator

✅ Step 4 — Retry Secret Creation

az keyvault secret set \
  --vault-name <keyVaultName> \
  --name test-secret \
  --value "test123!"