# Cloud Computing

**Started:** Thursday, 15 October 2026

------------------------------------------------------------------------

## 1. Before Reading: What I Think Cloud Computing Is

Before I read, here is what I think Cloud Computing is:

-   Cloud computing is the study of how virtual machines are now
    replacing hardware-type devices in a physical environment, deploying
    them into a virtual cloud and removing the need for physical
    connections in the same way.

## 2. The 2020 Headline

A headline in a tech newsletter announced that cloud is changing
everything.

Cloud should start being taught in a more worldly environment, from
schools to industrial settings, as it changes the world of hardware into
a virtual cloud network.

## 3. Why Cloud?

Cloud is everywhere. It can be used in every setting, from classrooms to
offices to hospitals.

It is a facility for:

-   Flexible computing (software and services).
-   Storage facilities.
-   Communication facilities (internet connection).

### Two Types of Cloud Demand

**1. Incremental Growth**

You increase cloud resources slowly.

This is important for reducing costs in a business.

Let's say you start a new hotel with a low budget. You get to put
minimal software in place (a website), then move onto accounting as you
grow.

**2. Cyclic Demand**

A predictable and repeating pattern of demand that may be generated at
regular intervals.

This is actually useful for cost efficiency. Knowing when to pay for
extra infrastructure during active hours helps avoid paying for wasted
capacity (aka cloud waste).

Cloud computing allows users flexibility, allowing them to increase or
decrease resources according to their demand at any time. This makes the
customer pay only for the facilities they actually need.

------------------------------------------------------------------------

## 4. The History of Cloud Computing

### 1980s -- Early 1990s

-   Chip manufacturers produced processors with more functionality and
    higher speeds than previous models.
-   Computer performance increased every year, while costs remained
    approximately the same.
-   Powerful, low-cost computers encouraged individuals and
    organizations to expand their use of computing.
-   Organizations used powerful computers called **servers** to provide
    internal and external services, such as the World Wide Web.
-   When demand increased, organizations could upgrade servers to models
    with faster processors and more memory.

### Late 1990s

-   The semiconductor industry faced a limitation known as the **Power
    Wall**.
-   According to Moore's Law, the number of transistors on a chip
    doubled approximately every 18 months.
-   More transistors generated more heat and consumed more power.
-   Increasing processor clock speed caused a significant rise in
    temperature, making further speed increases difficult.

### The Solution: Parallelism and Multiple Cores

Instead of continuously increasing the speed of a single processor,
manufacturers began using multiple cores to increase computational
power.

-   A **core** is an individual processing unit within a processor chip.
-   A **multicore processor** contains multiple cores that can perform
    computations.
-   A dual-core processor contains two cores, while a quad-core
    processor contains four cores.
-   Software must be designed to use multiple cores effectively.

### Importance to Cloud Computing

-   Multicore processors became fundamental building blocks of cloud
    computing.
-   Cloud systems often use processors with many cores, such as 64 or
    128 cores.
-   Multiple cores help cloud systems provide greater computing power
    and support many workloads.

### My Understanding of Cloud Computing

Cloud computing is renting computer resources over the internet for what
you really need.

You have your own building, so to speak, just a click of a button away.

**Benefits:**

-   Save money.
-   Faster computing.
-   Elasticity.
-   Global reach.
-   Reliability.

**A downside:**

An engineer can create a large bill by mistake, and a single wrong
setting can make private data public.

------------------------------------------------------------------------

## 5. The Five Essential Characteristics of Cloud Computing

The five essential characteristics explain what makes a service qualify
as cloud computing.

  -----------------------------------------------------------------------
  Characteristic                      What it means in practice
  ----------------------------------- -----------------------------------
  On-demand self-service              You can create a server yourself in
                                      minutes. No purchase order or email
                                      to IT is required.

  Broad network access                You can reach it over the internet
                                      from a laptop, phone or another
                                      device.

  Resource pooling                    The provider shares huge pools of
                                      hardware between many customers,
                                      securely separated.

  Rapid elasticity                    You can scale up for a busy day and
                                      scale down afterwards, often
                                      automatically.

  Measured service                    Usage is metered, like electricity
                                      or a mobile data package, and you
                                      are billed for it.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 6. IaaS, PaaS, and SaaS

These are the three main cloud service models.

-   **IaaS:** You patch an OS.
-   **PaaS:** You see the code but not the OS.
-   **SaaS:** You only log in and use it.

### Understanding the Stack

Every application runs on different layers, from the bottom up:

1.  Physical data centre (power, cooling).
2.  Networking and hardware (servers, disks).
3.  Virtualisation.
4.  Operating system.
5.  Runtime (for example Python, Java, .NET) and middleware.
6.  Your application code.
7.  Your data and user settings.

### Who Manages What?

  -----------------------------------------------------------------------------
  Layer             On-premises    IaaS           PaaS           SaaS
  ----------------- -------------- -------------- -------------- --------------
  Data, users,      You            You            You            You
  access settings                                                

  Application       You            You            You            Provider

  Runtime and       You            You            Provider       Provider
  middleware                                                     

  Operating system  You            You            Provider       Provider

  Virtualisation,   You            Provider       Provider       Provider
  servers, storage,                                              
  network                                                        

  Data centre       You            Provider       Provider       Provider
  -----------------------------------------------------------------------------

Notice the top row: **Your data and who can access it is always your
responsibility**, whatever the model.

------------------------------------------------------------------------

## 7. Deployment Models and the Shared Responsibility Model

A service model describes **what** you rent.

Deployment models describe **where** it runs and **who shares it**.

An important security question is: Who is responsible for what?

### Types of Cloud

**1. Public Cloud**

The provider owns and operates the infrastructure, which is shared by
many customers.

AWS, Azure, and Google Cloud are public cloud providers.

**Strengths:**

-   Everything is already there.
-   Pay as you go.
-   No hardware required.

**Weakness:**

-   You have less direct control over the physical location of the
    infrastructure and data.

**2. Private Cloud**

Used by one organization. You have more control, but you also have to
buy and maintain the hardware if you operate it yourself.

Banks, telecom operators, and government agencies use some systems as
private clouds.

**3. Hybrid Cloud**

A combination of private and public cloud infrastructure.

For example, a bank might keep its core systems on-site while running
applications in Azure.

**4. Multi-Cloud**

Using multiple public cloud providers.

For example, running analytics on Google Cloud and a website on AWS.

### Deployment Models Compared

  -----------------------------------------------------------------------
  Model                   Who uses the            Typical example
                          infrastructure?         
  ----------------------- ----------------------- -----------------------
  Public                  Many customers, shared  A start-up running
                                                  entirely on AWS

  Private                 One organization        A government data
                                                  centre built on VMware

  Hybrid                  One organization,       A bank with core
                          private plus public     systems on-site and
                                                  apps in Azure

  Multi-cloud             One organization,       Analytics on Google
                          several public clouds   Cloud, website on AWS
  -----------------------------------------------------------------------

### The Shared Responsibility Model

The provider handles some responsibilities, while you handle others.

  -----------------------------------------------------------------------
  The provider handles                You handle
  ----------------------------------- -----------------------------------
  Physical security of data centres   Who has accounts and what they can
                                      do (identity and access)

  Hardware, power, cooling            Your data, and whether it is
                                      encrypted

  The network between data centres    Firewall rules and security group
                                      settings

  The virtualisation layer            Patching the OS on your virtual
                                      machines (IaaS)

  Patching managed services (PaaS)    Your application code and its
                                      vulnerabilities

                                      Whether a storage bucket is public
                                      or private
  -----------------------------------------------------------------------

### Responsibility Depending on the Service Model

-   **IaaS:** You are responsible for a lot. Guest OS, patches,
    installed software, and firewall configuration.
-   **PaaS:** The provider takes over the OS and runtime. You still own
    your code, data and access settings.
-   **SaaS:** The provider runs almost everything. You still own user
    accounts, passwords and MFA, and the data you put in.

------------------------------------------------------------------------

## 8. Cloud Regions

A **Region** is a geographical area where a cloud provider operates
cloud infrastructure, usually across multiple Availability Zones.

Most countries do not have a cloud region available, so what you do is
choose the closest area.

### Examples of Regions

  Provider       Example region             Code
  -------------- -------------------------- ------------------
  AWS            Asia Pacific (Mumbai)      `ap-south-1`
  AWS            Asia Pacific (Singapore)   `ap-southeast-1`
  Azure          Central India              `centralindia`
  Azure          South India                `southindia`
  Google Cloud   Mumbai                     `asia-south1`
  Google Cloud   Delhi                      `asia-south2`

------------------------------------------------------------------------

## 9. Availability Zones (AZs)

Availability Zones are separate locations within a region.

They are designed to be isolated from failures affecting other zones,
such as a fire, flood, or power failure.

### Why This Matters

If you run your application on one server in one zone and that zone has
a problem, your application goes down.

If you run two servers in two different zones behind a load balancer,
one zone can fail and your users may barely notice.

This is called **high availability**. Spreading resources across zones
is one way to improve it.

### Zonal vs Regional Services

Some services are **zonal** (a virtual machine lives in one zone).

Others are **regional** and spread themselves across zones
automatically.

For example, Amazon S3 Standard storage keeps copies in multiple
Availability Zones.

------------------------------------------------------------------------

## 10. Edge Locations

Edge locations are used by Content Delivery Networks (CDNs), such as:

-   Amazon CloudFront.
-   Azure Front Door.
-   Google Cloud CDN.

They are nearby locations used to deliver content faster.

------------------------------------------------------------------------

## 11. Choosing a Region

There are four important things to consider when choosing a region:

**1. Law and Compliance**

GDPR and other regulations can affect where data is stored and how it is
processed. Requirements differ depending on the country and the
organization.

**2. Latency**

The closest region is often a good choice because it can reduce the
delay between the user and the service.

**3. Service Availability**

Not every cloud service is available in every region.

**4. Price Matters**

The cost of cloud services can differ between regions.

### Key Words

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Region                              A geographical area where a cloud
                                      provider operates infrastructure.

  Availability Zone                   An isolated location within a
                                      region, designed to reduce the
                                      impact of failures.

  Edge Location                       A site close to users, used for
                                      caching and CDN delivery.

  High Availability                   Designing a service so that a
                                      failure of one part does not stop
                                      the whole service.

  Latency                             The delay for data to travel
                                      between the user and server.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Compute and Storage

The three big cloud providers sell the same building blocks under
different names.

### Compute (Running the Code)

-   **VM:** A virtual machine that you rent.
-   **Image:** The OS image used to create the VM.
-   **Size:** Virtual CPUs and memory.
-   **Disk:** Storage.
-   **Network and firewalls:** Control who can access the VM.

### Comparing the Three Providers

  -----------------------------------------------------------------------
  Component         AWS               Azure             Google Cloud
  ----------------- ----------------- ----------------- -----------------
  Virtual machines  Amazon EC2        Azure Virtual     Compute Engine
                                      Machines          

  Example small     `t3.micro` (2     `B1s` (1 vCPU, 1  `e2-micro` (2
  size              vCPU, 1 GiB)      GiB)              shared vCPU, 1
                                                        GiB)

  Firewall for a VM Security Groups   Network Security  VPC firewall
                                      Groups (NSGs)     rules

  Groups that scale Auto Scaling      Virtual Machine   Managed Instance
  automatically     groups            Scale Sets        Groups
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 13. The Start of Cloud

Throughout the 1980s to early 1990s, when processing became
insufficient, a computer could be upgraded.

The WWW could run on a powerful computer known as a **server**. When
demand became high, the organization could replace it with a model with
faster processing and more memory.

Manufacturers eventually reached a critical point known as the **Power
Wall**. Instead of continuously increasing the clock speed of one core,
manufacturers moved towards using multiple cores to increase processing
power.

### From Multiple Cores to Multiple Machines

Multiple cores do not solve every problem when scaling to a large level.

Cores on a chip share underlying memory and I/O access.

The core question was: How could powerful computers be constructed?

Supercomputers were very expensive, so one approach was to connect a
large set of inexpensive personal computers. This became known as a
**cluster architecture**.

It made it possible to build affordable, incrementally expandable
computing systems.

------------------------------------------------------------------------

## 14. From Clusters to Websites and Load Balancing

As the WWW grew, traffic increased.

This created a problem because there was a limit to how much work a
single processor or server could handle.

Supercomputers were needed for scientific calculations, where multiple
computers could work together.

Websites also had to be designed to process multiple independent
requests simultaneously.

So how could a website scale to accommodate thousands of users?

Through a fundamental component in cloud computing called a **load
balancer**.

A load balancer distributes incoming traffic among the servers running
the application.

------------------------------------------------------------------------

## 15. Racks of Server Computers

As demand increased, there was a need to organize servers and use
physical space more efficiently. This led to the use of server racks.

A rack is a tall metal equipment cabinet. Similar racks were also used
for telephone equipment. It contains rails that allow equipment to be
mounted securely.

------------------------------------------------------------------------

## 16. Economic Motivation for a Centralized Data Centre

The availability of low-cost computers made it possible to collect
multiple servers into racks.

Putting servers together in one place had an important advantage:
**lower costs**.

### Operating Expenses (OPEX)

OPEX refers to the recurring costs of running and maintaining
infrastructure.

### Capital Expenditures (CAPEX)

CAPEX refers to the upfront investment required to purchase or improve
long-term assets, such as servers, networking equipment and physical
facilities.

Centralizing servers into data centres can reduce infrastructure costs
through shared resources and more efficient operations.

### Why Do We Call It "The Cloud"?

"In the cloud" is technically inaccurate because the servers are
physical computers connected to networks and the internet.

The term became popular even though the computing resources are not
literally floating somewhere. They run on physical infrastructure inside
data centres.

The low cost of computers encouraged decentralization. However, the
Power Wall and the cost of IT staffing favoured a return to a
centralized model that consolidates computing facilities into data
centres.

------------------------------------------------------------------------

*End of current notes. More topics will be added as I continue studying
Cloud Computing.*
