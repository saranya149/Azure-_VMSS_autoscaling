# Azure Virtual Machine Scale Set (VMSS) with Autoscale

Lab documentation by **Saranya T** | Region: Canada Central | Resource group: `saranya-rg`

---

## 1. What Autoscale Means

- Autoscale adds or removes servers automatically based on load.
- It adds servers when CPU usage rises and removes them when it falls.
- It keeps the application responsive and avoids paying for idle capacity.

## 2. What a Virtual Machine Scale Set Is

- A VMSS is a group of identical VMs created from one template.
- Autoscale rules are attached to a scale set.
- This lab uses **Uniform** orchestration, designed for identical, stateless instances.

## 3. Architecture

```mermaid
flowchart LR
    U["Users / Browsers"] -->|"HTTP port 80"| PIP["Public IP<br/>saranya-frontend-pip"]
    PIP --> LB["Standard Load Balancer<br/>saranya-lb"]
    LB -->|"Health probe TCP 80<br/>saranya-healthprobe-pip"| BP["Backend Pool<br/>saranya-backend"]

    subgraph VMSS["VM Scale Set: saranya-vmss (Uniform)"]
        VM0["saranya-vmss_0"]
        VM1["saranya-vmss_1"]
        VMN["saranya-vmss_N<br/>max 4 instances"]
    end

    BP --> VM0
    BP --> VM1
    BP --> VMN

    MON["Azure Monitor<br/>CPU metrics"] -.->|"average CPU"| AS["Autoscale Rule"]
    VMSS -.->|"CPU data"| MON
    AS -.->|"add / remove VM"| VMSS
```

- Users reach one public IP address.
- The Standard Load Balancer spreads traffic across healthy VMs.
- Azure Monitor tracks CPU across all instances.
- The autoscale rule adds or removes VMs based on CPU.
- Lab limits: minimum 1 VM, maximum 4 VMs.

## 4. How It Works in Real Time

```mermaid
flowchart TD
    A["Average CPU checked"] --> B{"Above 40%?"}
    B -- Yes --> C["Add one VM (max 4)"]
    B -- No --> D{"Below 20%?"}
    D -- Yes --> E["Remove one VM (min 1)"]
    D -- No --> F["No change"]
    C --> G["Cooldown period"]
    E --> G
    F --> A
    G --> A
```

- The load balancer health probe checks TCP port 80 on every VM.
- Only VMs that respond receive traffic.
- CPU stays above 40%: autoscale adds one VM.
- The new VM is created from the same model.
- Cloud-init installs and starts Apache on the new VM.
- The new VM joins the load balancer after passing the health probe.
- CPU stays below 20%: autoscale removes one VM.
- A cooldown period between changes prevents flapping (rapid add and remove).

## 5. Components

- Resource group: `saranya-rg`
- Virtual network: `saranya-vnet` (10.0.0.0/16)
- Subnet: `saranya-subnet` (10.0.1.0/24)
- Public IP: `saranya-frontend-pip` (Standard, zone-redundant)
- Load balancer: `saranya-lb` (Standard, Public, Regional)
- Frontend IP configuration: `saranya-frontend-ip`
- Backend pool: `saranya-backend` (NIC)
- Health probe: `saranya-healthprobe-pip` (TCP 80, interval 5 seconds)
- Load balancing rule: TCP 80 to backend port 80
- Scale set: `saranya-vmss` (AlmaLinux OS 9 Gen2, Standard_D2s_v3, Password authentication)
- Network interface: `saranya-net-nic01` (public IP enabled, HTTP and SSH allowed)
- Autoscale: min 1, default 1, max 4; scale out above 40% CPU, scale in below 20% CPU

## 6. Use Cases

- Traffic spikes during online sales or event registrations
- Daily peaks on websites, busy in the day and quiet at night
- Background job workers that scale with the queue length
- Test environments that stay small and grow only during test runs
- Multi-zone web tiers that keep serving users if one zone fails

## 7. Advantages

- High availability: one VM failing does not stop the service
- Cost saving: fewer VMs run when demand is low
- Better performance: extra VMs absorb spikes
- Automation: no manual resizing
- Consistency: every VM is built from the same model

## 8. Disadvantages

- Scaling takes minutes, so sudden spikes can slow responses briefly
- Thresholds need tuning: too low wastes money, too high delays scaling
- VMs are temporary, so data must be stored outside them
- This lab uses password login and open ports; production needs SSH keys and network security group rules

## 9. Lab Testing

- Open the public IP in a browser and refresh to see different VM names.
- SSH into a VM and run `yes > /dev/null &` several times to raise CPU.
- Check **saranya-vmss → Instances** and refresh to see a new VM appear.
- Run `w` to view the load average.
- Stop the load with `pkill yes`; the scale set removes VMs after CPU stays low.

## 10. Cleanup

```bash
az group delete --name saranya-rg --yes --no-wait
```

---

**GitHub:** [saranya149](https://github.com/saranya149)
