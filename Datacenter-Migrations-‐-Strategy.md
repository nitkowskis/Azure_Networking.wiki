```markdown
# How to Migrate Servers to Microsoft Azure

Migrating servers to **Microsoft Azure** can be straightforward if you follow a structured approach. Below is a practical, enterprise-ready roadmap.

---

1️⃣ # Assess Your Current Environment

Start with discovery and readiness planning.

### Use: Azure Migrate

**Azure Migrate** helps you:
- Discover on-prem VMware, Hyper-V, and physical servers
- Assess VM sizing for Azure
- Estimate monthly Azure costs
- Identify dependency mapping (app tiers, SQL, etc.)

### Key Steps:
1. Create an Azure Migrate project
2. Deploy the Azure Migrate appliance in your environment
3. Perform discovery
4. Run assessment reports:
   - VM right-sizing
   - Cost analysis
   - Readiness (Azure VM compatibility)

---

2️⃣ # Define Migration Strategy (The 6 R’s)

For each workload, decide:

| Strategy | When to Use |
|----------|------------|
| **Rehost (Lift & Shift)** | Quick move, minimal changes |
| **Replatform** | Minor optimizations (e.g., SQL to Managed Instance) |
| **Refactor** | App modernization (PaaS/containers) |
| **Repurchase** | Move to SaaS |
| **Retire** | Decommission |
| **Retain** | Keep on-prem |

Most infrastructure-first migrations start with **Rehost**.

---

3️⃣ # Prepare Azure Landing Zone

Before migrating servers, build a proper foundation.

### Key Components:
- Resource Groups
- VNets & Subnets
- NSGs
- VPN or ExpressRoute
- Identity via Microsoft Entra ID
- RBAC policies
- Backup & Monitoring

If enterprise-scale, use:
- Azure Landing Zone (CAF framework)
- Hub-Spoke networking
- Bastion for secure access

---

4️⃣ # Migrate Servers (Replication & Cutover)

### Tool: Azure Site Recovery

Used for VM replication and migration.

### Migration Process:

1. Enable replication in Azure Migrate
2. Install mobility agent on servers (if required)
3. Start continuous replication
4. Test migration (isolated test VM)
5. Schedule cutover
6. Perform final migration
7. Validate workloads
8. Decommission on-prem

**Downtime:**
- Minimal for most workloads
- SQL/critical apps require planned window

---

5️⃣ # Post-Migration Optimization

After migration:

### Optimize:
- Resize VMs (right-size based on actual usage)
- Convert to Reserved Instances or Savings Plans
- Enable:
  - Azure Backup
  - Azure Monitor
  - Defender for Cloud

### Cost Control:
- Tagging strategy
- Budgets & Alerts
- Auto-shutdown for non-prod

---

6️⃣ # Optional Modernization Path

After lift-and-shift:

- Move SQL to Azure SQL Managed Instance
- Convert web apps to App Service
- Containerize to AKS
- Implement autoscaling

---

# High-Level Architecture Flow

On-Prem → Azure Migrate Discovery → Azure Site Recovery Replication → Azure VM → Optimization

---

# # Example Migration Timeline (Mid-Size Org)

| Week | Activity |
|------|----------|
| 1–2 | Discovery & Assessment |
| 3–4 | Landing Zone Build |
| 5–6 | Pilot Migration |
| 7–10 | Production Migration Waves |
| 11–12 | Optimization & Cost Tuning |

---

# # Common Pitfalls to Avoid

- ❌ Migrating without right-sizing
- ❌ Ignoring dependency mapping
- ❌ No governance model
- ❌ Not planning identity integration
- ❌ Skipping test migration
```
