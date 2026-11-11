# The Shared Responsibility Model

The provider handles some responsibilities, while you handle others.

| The provider handles | You handle |
| :--- | :--- |
| Physical security of data centres | Who has accounts and what they can do (identity and access) |
| Hardware, power, cooling | Your data, and whether it is encrypted |
| The network between data centres | Firewall rules and security group settings |
| The virtualisation layer | Patching the OS on your virtual machines (IaaS) |
| Patching managed services (PaaS) | Your application code and its vulnerabilities |
| | Whether a storage bucket is public or private |

## Responsibility Depending on the Service Model

- **IaaS:** You are responsible for a lot. Guest OS, patches, installed software, and firewall configuration.
- **PaaS:** The provider takes over the OS and runtime. You still own your code, data and access settings.
- **SaaS:** The provider runs almost everything. You still own user accounts, passwords and MFA, and the data you put in.

---
**Related Topics:**
- [IaaS, PaaS, and SaaS](iaas-paas-saas.md)
- [Deployment Models](../04-cloud-deployment-models/deployment-models.md)
- [Virtual Machines and Compute](../06-compute-and-storage/virtual-machines-and-compute.md)
