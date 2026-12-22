# Cloud Computing Knowledge Base

A personal, actively developing technical knowledge base documenting my journey into Cloud Computing concepts, architectures, and practical experiments.

## Project Introduction & Purpose

This repository documents what I am learning about Cloud Computing from foundational theory to practical architecture. It serves as my personal learning record and technical reference, structured to grow incrementally as I study new chapters, concepts, and technologies.

## Learning Resources & References

- **Primary Textbook:** *Cloud Computing: Concepts, Technology, & Architecture* by Dr. Douglas E. Comer
- **Academic Sources:** University lecture notes and coursework
- **Provider Documentation:** AWS, Azure, and Google Cloud technical documentation

## Progress Overview

Current coverage represents foundational principles and early chapters:
- [x] Cloud fundamentals, motivations, demand types, and 5 essential characteristics
- [x] Computing evolution, the Power Wall, multicore parallelism, clusters, load balancing, server racks, and data center economics
- [x] Service models (IaaS, PaaS, SaaS), application stack layers, and the Shared Responsibility Model
- [x] Deployment models (Public, Private, Hybrid, Multi-Cloud)
- [x] Global infrastructure (Regions, Availability Zones, Edge Locations, selection factors)
- [x] Basic compute building blocks and provider comparison (AWS, Azure, GCP)
- [x] Cloud computing principles, six advantages, variable workloads, web services, service categories, and the Cloud Adoption Framework (CAF)

## Table of Contents

### [01. Cloud Fundamentals](01-cloud-fundamentals/README.md)
Core definitions, demand patterns, and the five essential characteristics.
- [What I Think Cloud Computing Is](01-cloud-fundamentals/what-is-cloud-computing.md)
- [Why Cloud? (Demand Models & Cost Efficiency)](01-cloud-fundamentals/why-cloud.md)
- [The Five Essential Characteristics of Cloud Computing](01-cloud-fundamentals/essential-characteristics.md)

### [02. Cloud Architecture](02-cloud-architecture/README.md)
The technical and historical evolution from hardware constraints to modern centralized data centers.
- [The History of Cloud Computing (Power Wall & Multicore)](02-cloud-architecture/history-of-cloud-computing.md)
- [The Start of Cloud and Cluster Architecture](02-cloud-architecture/cluster-architecture.md)
- [From Clusters to Websites and Load Balancing](02-cloud-architecture/load-balancing.md)
- [Racks of Server Computers](02-cloud-architecture/server-racks.md)
- [Economic Motivation for a Centralized Data Centre (OPEX / CAPEX)](02-cloud-architecture/economic-motivation-for-centralized-data-centres.md)

### [03. Cloud Service Models](03-cloud-service-models/README.md)
What you rent in the cloud, the technology stack layers, and ownership boundaries.
- [IaaS, PaaS, and SaaS (Understanding the Stack)](03-cloud-service-models/iaas-paas-saas.md)
- [The Shared Responsibility Model](03-cloud-service-models/shared-responsibility-model.md)

### [04. Cloud Deployment Models](04-cloud-deployment-models/README.md)
Where cloud resources run and who shares them.
- [Cloud Deployment Models (Public, Private, Hybrid, Multi-Cloud)](04-cloud-deployment-models/deployment-models.md)

### [05. Global Cloud Infrastructure](05-global-cloud-infrastructure/README.md)
Geographical distribution, reliability, and region selection criteria.
- [Cloud Regions](05-global-cloud-infrastructure/regions.md)
- [Availability Zones (AZs) & High Availability](05-global-cloud-infrastructure/availability-zones.md)
- [Edge Locations & CDNs](05-global-cloud-infrastructure/edge-locations.md)
- [Choosing a Region & Key Terminology](05-global-cloud-infrastructure/choosing-a-region.md)

### [06. Compute and Storage](06-compute-and-storage/README.md)
Core compute components and provider comparisons.
- [Compute and Storage (Virtual Machines across AWS, Azure, GCP)](06-compute-and-storage/virtual-machines-and-compute.md)

### [07. Cloud Principles and Adoption](07-cloud-principles-and-adoption/README.md)
Infrastructure as software, advantages of cloud computing, web services, service categories, and the Cloud Adoption Framework.
- [Cloud Computing Principles and Advantages](07-cloud-principles-and-adoption/cloud-principles-and-advantages.md)
- [Web Services and Cloud Services](07-cloud-principles-and-adoption/web-services-and-cloud-services.md)
- [Cloud Adoption Framework (CAF)](07-cloud-principles-and-adoption/cloud-adoption-framework.md)

---

## Repository Structure

```text
.
├── 01-cloud-fundamentals/
│   ├── README.md
│   ├── what-is-cloud-computing.md
│   ├── why-cloud.md
│   └── essential-characteristics.md
├── 02-cloud-architecture/
│   ├── README.md
│   ├── history-of-cloud-computing.md
│   ├── cluster-architecture.md
│   ├── load-balancing.md
│   ├── server-racks.md
│   └── economic-motivation-for-centralized-data-centres.md
├── 03-cloud-service-models/
│   ├── README.md
│   ├── iaas-paas-saas.md
│   └── shared-responsibility-model.md
├── 04-cloud-deployment-models/
│   ├── README.md
│   └── deployment-models.md
├── 05-global-cloud-infrastructure/
│   ├── README.md
│   ├── regions.md
│   ├── availability-zones.md
│   ├── edge-locations.md
│   └── choosing-a-region.md
├── 06-compute-and-storage/
│   ├── README.md
│   └── virtual-machines-and-compute.md
├── 07-cloud-principles-and-adoption/
│   ├── README.md
│   ├── cloud-principles-and-advantages.md
│   ├── web-services-and-cloud-services.md
│   └── cloud-adoption-framework.md
├── diagrams/
├── practical-labs/
├── references/
├── .gitignore
├── LICENSE
└── README.md
```

---

<sub>Track my journey with cloud computing — updated as I go.</sub>
