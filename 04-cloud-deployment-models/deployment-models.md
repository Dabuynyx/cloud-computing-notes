# Cloud Deployment Models

A service model describes **what** you rent.

Deployment models describe **where** it runs and **who shares it**.

An important security question is: Who is responsible for what?

## Types of Cloud

### 1. Public Cloud

The provider owns and operates the infrastructure, which is shared by many customers.

AWS, Azure, and Google Cloud are public cloud providers.

**Strengths:**

- Everything is already there.
- Pay as you go.
- No hardware required.

**Weakness:**

- You have less direct control over the physical location of the infrastructure and data.

### 2. Private Cloud

Used by one organization. You have more control, but you also have to buy and maintain the hardware if you operate it yourself.

Banks, telecom operators, and government agencies use some systems as private clouds.

### 3. Hybrid Cloud

A combination of private and public cloud infrastructure.

For example, a bank might keep its core systems on-site while running applications in Azure.

### 4. Multi-Cloud

Using multiple public cloud providers.

For example, running analytics on Google Cloud and a website on AWS.

## Deployment Models Compared

| Model | Who uses the infrastructure? | Typical example |
| :--- | :--- | :--- |
| **Public** | Many customers, shared | A start-up running entirely on AWS |
| **Private** | One organization | A government data centre built on VMware |
| **Hybrid** | One organization, private plus public | A bank with core systems on-site and apps in Azure |
| **Multi-cloud** | One organization, several public clouds | Analytics on Google Cloud, website on AWS |

---
**Related Topics:**
- [IaaS, PaaS, and SaaS](../03-cloud-service-models/iaas-paas-saas.md)
- [The Shared Responsibility Model](../03-cloud-service-models/shared-responsibility-model.md)
- [Cloud Regions](../05-global-cloud-infrastructure/regions.md)
