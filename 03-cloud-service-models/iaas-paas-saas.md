# IaaS, PaaS, and SaaS

These are the three main cloud service models.

- **IaaS:** You patch an OS.
- **PaaS:** You see the code but not the OS.
- **SaaS:** You only log in and use it.

## Understanding the Stack

Every application runs on different layers, from the bottom up:

1. Physical data centre (power, cooling).
2. Networking and hardware (servers, disks).
3. Virtualisation.
4. Operating system.
5. Runtime (for example Python, Java, .NET) and middleware.
6. Your application code.
7. Your data and user settings.

## Who Manages What?

| Layer | On-premises | IaaS | PaaS | SaaS |
| :--- | :--- | :--- | :--- | :--- |
| **Data, users, access settings** | You | You | You | You |
| **Application** | You | You | You | Provider |
| **Runtime and middleware** | You | You | Provider | Provider |
| **Operating system** | You | You | Provider | Provider |
| **Virtualisation, servers, storage, network** | You | Provider | Provider | Provider |
| **Data centre** | You | Provider | Provider | Provider |

Notice the top row: **Your data and who can access it is always your responsibility**, whatever the model.

---
**Related Topics:**
- [The Shared Responsibility Model](shared-responsibility-model.md)
- [Deployment Models](../04-cloud-deployment-models/deployment-models.md)
- [Compute and Storage](../06-compute-and-storage/virtual-machines-and-compute.md)
