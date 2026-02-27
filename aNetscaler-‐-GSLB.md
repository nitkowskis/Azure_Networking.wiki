# 🌐 NetScaler GSLB for DaaS Quickstart

This guide walks you through configuring **Citrix NetScaler (ADC) GSLB** for a DaaS / CVAD deployment to provide **high availability and geographic load balancing**.

---

## 1️⃣ Prerequisites

- Two or more **NetScaler ADC instances** deployed in different regions or datacenters
- **VIPs / vServers** configured in each site:
  - StoreFront VIP
  - Gateway VIP
- Backend DaaS infrastructure available at each site:
  - Delivery Controllers
  - StoreFront servers
  - SQL Database
- **Global DNS name** for DaaS, e.g., `daas.example.com`

---

## 2️⃣ Enable GSLB Feature

```bash
enable ns feature GSLB
show ns feature
````

---

## 3️⃣ Configure GSLB Sites

```bash
add gslb site SITE_A 10.10.10.10 -publicIP 52.12.34.56
add gslb site SITE_B 10.20.20.20 -publicIP 52.23.45.67
```

* `SITE_A/B` = site name
* `10.10.10.10` = ADC SNIP / management IP
* `publicIP` = External IP reachable by clients

---

## 4️⃣ Create GSLB vServer

```bash
add gslb vserver GSLB_SF SSL -persistence NONE -publicIP 100.100.100.100
```

* `GSLB_SF` = name of GSLB vServer
* `SSL` = protocol (use HTTP/HTTPS as needed)
* `publicIP` = DNS A record IP for global clients

---

## 5️⃣ Bind Local Sites to GSLB vServer

```bash
bind gslb vserver GSLB_SF SITE_A -weight 50 -publicIP 52.12.34.56
bind gslb vserver GSLB_SF SITE_B -weight 50 -publicIP 52.23.45.67
```

* **Weight** = traffic preference
* **PublicIP** = VIP of the local vServer

---

## 6️⃣ Configure GSLB Services (StoreFront / Gateway)

```bash
add gslb service SF_SITE_A TCP 10.10.10.50 443
add gslb service SF_SITE_B TCP 10.20.20.50 443
bind gslb vserver GSLB_SF SF_SITE_A
bind gslb vserver GSLB_SF SF_SITE_B
```

* `10.10.10.50 / 10.20.20.50` = VIP of local StoreFront vServer

---

## 7️⃣ Configure Health Monitoring

```bash
add gslb monitor HTTP_MON HTTP -destIP 10.10.10.50 -destPort 443 -interval 10 -rise 3 -fall 3
bind gslb service SF_SITE_A HTTP_MON
bind gslb service SF_SITE_B HTTP_MON
```

* **Rise / Fall** = consecutive successes/failures before changing state

---

## 8️⃣ Configure GSLB DNS

1. Create DNS vServer:

```bash
add gslb vserver GSLB_DNS DNS -ttl 30 -publicIP 100.100.100.100
```

2. Bind GSLB vServer to services:

```bash
bind gslb vserver GSLB_DNS GSLB_SF
```

3. Point your public domain (`daas.example.com`) to **GSLB DNS vServer public IP**

---

## 9️⃣ Verify GSLB Functionality

```bash
nslookup daas.example.com
```

* Should return the **nearest/healthy site IP**
* Test login through **Gateway** and launch desktops/apps

---

## ⚡ Best Practices

* Use **persistent sessions** for ICA / Gateway traffic
* Adjust **site weights** to influence traffic distribution
* Monitor **GSLB services** regularly
* Consider **Azure Front Door** or **Global Traffic Manager (GTM)** for cloud-native GSLB if fully in Azure

---
## Sample GSLB Image for DaaS

<img width="836" height="524" alt="image" src="https://github.com/user-attachments/assets/c6ce44fa-98f0-457e-a26f-f657202d7493" />

---



