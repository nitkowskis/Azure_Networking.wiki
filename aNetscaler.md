# Basic NetScaler Config

This guide provides a quick-start approach for deploying and configuring a Citrix NetScaler (ADC) on Azure for PoC or small environments.

---

## 1️⃣ Deploy NetScaler VPX in Azure

- Go to **Azure Marketplace → Citrix ADC VPX**
- Select:
  - **SKU:** Standard or Enterprise
  - **Size:** Minimum 2 vCPU, 4GB RAM for small PoC
- Configure **network interfaces**:
  - **Management NIC** → NSIP
  - **Frontend NIC(s)** → VIPs (Gateway, LB)
- Optional: Enable **Floating IP** for HA / Azure Load Balancer integration
- Assign NSG with rules:
  - TCP 443 → Gateway
  - TCP 80 → StoreFront / Web
  - TCP 22 / 443 → Management

---

## 2️⃣ Configure NSIP and SNIP

```bash
add ns ip 10.0.0.10 255.255.255.0 -type NSIP
add ns ip 10.0.1.10 255.255.255.0 -type SNIP
````

* **NSIP:** Management / GUI / CLI
* **SNIP:** Backend communication to servers (StoreFront, Controllers)

---

## 3️⃣ Add Backend Servers

Example: StoreFront or DDC servers

```bash
add server SF01 10.0.2.5
add server SF02 10.0.2.6
```

---

## 4️⃣ Create Load Balancing Services

```bash
add service svc_sf1 SF01 HTTP 80
add service svc_sf2 SF02 HTTP 80
```

---

## 5️⃣ Create a Virtual Server (vServer)

Example: HTTP LB vServer for StoreFront:

```bash
add lb vserver LB_SF HTTP 10.0.1.50 80
bind lb vserver LB_SF svc_sf1
bind lb vserver LB_SF svc_sf2
```

* VIP (10.0.1.50) can be mapped to an **Azure Load Balancer frontend IP**
* Make sure **Floating IP = ENABLED** on Azure LB

---

## 6️⃣ Configure Citrix Gateway (External Access)

```bash
add ssl certKey myCert -cert "pfx_file" -key "pfx_key"
add aaa vserver AAA_GATEWAY SSL 20.30.40.50 443 -AuthenticationDomain corp.local
```

* Bind **LDAP / AD authentication policies**
* Bind **ICA Proxy / session policies**
* Assign **SSL certificate**

---

## 7️⃣ Enable Features for DaaS / CVAD

```bash
enable ns feature SSL
enable ns feature AppExpert
enable ns feature AAA
set ns tcpProfile OPTIMIZED
```

---

## 8️⃣ Test External Access

* Open browser: `https://<Gateway VIP>`
* Login using AD credentials
* Launch a published desktop or application

---

## 9️⃣ Save Configuration

```bash
save ns config
```

---

## ⚡ Azure-Specific Tips

* **Floating IP = ENABLED** in Azure LB for NetScaler HA
* NSG rules must allow:

  * TCP 443 for Gateway
  * TCP 80 for StoreFront / LB
  * TCP 22 / 443 for management
* For HA, deploy **two ADCs** in HA mode in separate subnets
* Use **Azure Standard Load Balancer** with probe on TCP 443 or HTTP 80

---

<img width="836" height="524" alt="image" src="https://github.com/user-attachments/assets/2a067052-2548-4cbd-a733-5d2b5889d1f4" />


---

## NetScaler on Azure

<img width="736" height="524" alt="image" src="https://github.com/user-attachments/assets/0cd627fe-40b5-42ec-b72a-b7cbd897fc56" />

## Citrix DaaS POC

<img width="524" height="1036" alt="image" src="https://github.com/user-attachments/assets/1526b4db-9d11-4d3e-ad48-7bc043681bd4" />
