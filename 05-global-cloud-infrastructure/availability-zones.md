# Availability Zones (AZs)

Availability Zones are separate locations within a region.

They are designed to be isolated from failures affecting other zones, such as a fire, flood, or power failure.

## Why This Matters

If you run your application on one server in one zone and that zone has a problem, your application goes down.

If you run two servers in two different zones behind a load balancer, one zone can fail and your users may barely notice.

This is called **high availability**. Spreading resources across zones is one way to improve it.

## Zonal vs Regional Services

Some services are **zonal** (a virtual machine lives in one zone).

Others are **regional** and spread themselves across zones automatically.

For example, Amazon S3 Standard storage keeps copies in multiple Availability Zones.

---
**Related Topics:**
- [Cloud Regions](regions.md)
- [Load Balancing](../02-cloud-architecture/load-balancing.md)
- [Choosing a Region](choosing-a-region.md)
