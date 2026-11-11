# Compute and Storage

The three big cloud providers sell the same building blocks under different names.

## Compute (Running the Code)

- **VM:** A virtual machine that you rent.
- **Image:** The OS image used to create the VM.
- **Size:** Virtual CPUs and memory.
- **Disk:** Storage.
- **Network and firewalls:** Control who can access the VM.

## Comparing the Three Providers

| Component | AWS | Azure | Google Cloud |
| :--- | :--- | :--- | :--- |
| **Virtual machines** | Amazon EC2 | Azure Virtual Machines | Compute Engine |
| **Example small size** | `t3.micro` (2 vCPU, 1 GiB) | `B1s` (1 vCPU, 1 GiB) | `e2-micro` (2 shared vCPU, 1 GiB) |
| **Firewall for a VM** | Security Groups | Network Security Groups (NSGs) | VPC firewall rules |
| **Groups that scale automatically** | Auto Scaling groups | Virtual Machine Scale Sets | Managed Instance Groups |

---
**Related Topics:**
- [The Five Essential Characteristics](../01-cloud-fundamentals/essential-characteristics.md)
- [IaaS, PaaS, and SaaS](../03-cloud-service-models/iaas-paas-saas.md)
- [The Shared Responsibility Model](../03-cloud-service-models/shared-responsibility-model.md)
- [From Clusters to Websites and Load Balancing](../02-cloud-architecture/load-balancing.md)
