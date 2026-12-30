
# CLOUD SERVICE LEVEL AGREEMENTS (SLA), AVAILABILITY, AWS REGIONS, AVAILABILITY ZONES, AZ IDs AND DATA CENTRE ARCHITECTURE

## TABLE OF CONTENTS

1. Introduction: The Problem We Are Solving
2. What Is a Cloud Service Provider (CSP)?
3. What Is a Service Level Agreement (SLA)?
4. What Does an SLA Contain?
5. Understanding the Nines: 99%, 99.9%, 99.99%, etc.
6. Downtime Calculation: How the Mechanism Works
7. SLA vs SLO vs SLI
8. What Happens When a Provider Violates an SLA?
9. What Is an AWS Region?
10. What Is an Availability Zone (AZ)?
11. What Are Availability Zone Names and AZ IDs?
12. What Is a Data Centre?
13. How AWS Operates Its Data Centres
14. How Customers Use Data Centres Without Physically Entering Them
15. How Data Centres Within a Region Are Connected
16. How Regions Are Connected to Each Other
17. Multiple Data Centres, Redundancy and Backup
18. High Availability vs Fault Tolerance vs Disaster Recovery
19. How to Deploy an Application Across Multiple AZs
20. Complete Online Shopping Company Architecture
21. What Happens When Different Infrastructure Components Fail?
22. Important Engineering Mistakes to Avoid
23. Practical Engineering Exercise
24. Knowledge Check
25. Official AWS Learning Resources

---

# 1. INTRODUCTION: THE PROBLEM WE ARE SOLVING

Imagine that you are an engineer working for an online shopping company.

Your company operates:

- A website where customers browse products.
- An application that processes orders.
- A database containing customer information.
- A payment system.
- Storage containing product images.
- An authentication system for customer accounts.

Your company wants its application to operate 24/7.

But physical infrastructure can fail.

For example:

- A physical server can stop working.
- A network cable can become damaged.
- A power supply can fail.
- A cooling system can stop working.
- An entire data centre can become unavailable.
- A natural disaster can affect an infrastructure location.

Now consider these questions:

1. If one physical server fails, can another server take over?
2. If one data centre fails, can the application continue?
3. If an entire Availability Zone fails, can customers still place orders?
4. If an entire AWS Region becomes unavailable, can the company recover somewhere else?
5. Who is responsible for maintaining the physical infrastructure?
6. What availability does the cloud provider contractually promise?

These problems lead us to four important concepts:

- SLA: contractual service commitment.
- Region: geographical cloud infrastructure location.
- Availability Zone: isolated infrastructure location within a Region.
- Redundancy: having additional resources available when primary resources fail.

We will use the same online shopping company throughout this document.

---

# 2. WHAT IS A CLOUD SERVICE PROVIDER (CSP)?

CSP stands for Cloud Service Provider.

A CSP is a company that provides computing resources and technology services over a network.

Examples:

- Amazon Web Services (AWS).
- Microsoft Azure.
- Google Cloud Platform (GCP).

Instead of purchasing and maintaining every physical server yourself, you rent computing capabilities from these companies.

## 2.1 How businesses traditionally operated infrastructure

Imagine your online shopping company wants to host its application.

Traditionally, the company might need to:

1. Purchase physical servers.
2. Purchase storage devices.
3. Purchase networking equipment.
4. Arrange a suitable building or data-centre facility.
5. Arrange electricity and backup power.
6. Install cooling systems.
7. Hire infrastructure administrators.
8. Install operating systems.
9. Configure networking.
10. Maintain hardware and replace failed components.

This requires considerable money, time and technical expertise.

## 2.2 How cloud computing changes this

With AWS:

1. Create an AWS account.
2. Open the AWS Management Console.
3. Select a Region.
4. Create a virtual server using Amazon EC2.
5. Configure storage.
6. Configure networking.
7. Deploy your application.

AWS operates the underlying physical infrastructure.

Your company provisions and manages the cloud resources it needs.

For example:

Your company does not need to purchase a physical server to run an EC2 virtual machine.

AWS provides the underlying infrastructure, while your company configures the virtual machine and application according to the service's responsibility model.

## 2.3 What does a CSP actually operate?

A CSP operates a large infrastructure ecosystem.

It includes:

- Physical data-centre buildings.
- Physical servers.
- CPUs and memory.
- Storage systems.
- Networking equipment.
- Power infrastructure.
- Backup generators.
- Cooling systems.
- Physical security systems.
- Virtualisation infrastructure.
- Cloud management systems.
- Software platforms and APIs.

The customer interacts with cloud services through management interfaces and APIs rather than normally operating the physical equipment.

---

# 3. WHAT IS A SERVICE LEVEL AGREEMENT (SLA)?

SLA stands for Service Level Agreement.

An SLA is a formal agreement defining the level of service that a provider commits to deliver to a customer.

In cloud computing:

- CSP = The company providing the cloud service.
- Customer = The person or organisation using that service.
- SLA = The contractual service commitment between them.

## 3.1 Simple example

Suppose your online shopping company uses AWS EC2.

EC2 provides virtual computing capacity on which your application runs.

Your company wants to understand how reliable the service is expected to be.

The applicable SLA defines an availability commitment, how availability is measured and what happens if AWS does not meet the commitment.

An SLA might contain an availability target such as 99.99%.

However, remember:

An SLA is not a promise that your entire application will never experience downtime.

It is a contractual commitment about a particular service under particular conditions.

AWS publishes separate SLAs for its services. EC2, S3, RDS and other services do not necessarily have identical commitments.

## 3.2 Why do customers need SLAs?

Imagine a bank, hospital, e-commerce company or payment company.

These organisations depend on cloud services to operate their businesses.

They need to understand:

- What service availability is promised?
- How is availability measured?
- What happens if the service becomes unavailable?
- What responsibilities belong to the provider?
- What responsibilities belong to the customer?
- What compensation is available if the commitment is not met?

An SLA gives the customer a contractual basis for understanding these expectations.

---

# 4. WHAT DOES AN SLA CONTAIN?

An SLA can contain several important components.

## A. Availability commitment

How much of the time is the service expected to be available?

Examples:

- 99%.
- 99.9%.
- 99.99%.
- 99.999%.

## B. Measurement method

How will the provider calculate availability?

It may specify:

- Monthly measurement period.
- What counts as unavailability.
- Which resources are covered.
- How downtime is calculated.
- Which events are excluded.

## C. Performance expectations

Some agreements define particular performance-related commitments.

Examples might involve:

- Network performance.
- Throughput.
- Request processing.
- Response-time characteristics.

Not every SLA guarantees a particular application response time.

## D. Responsibilities

Who is responsible for maintaining which parts of the system?

Example:

CSP responsibilities can include:
- Physical data-centre infrastructure.
- Physical servers.
- Power and cooling.
- Underlying infrastructure security.

Customer responsibilities can include:
- Application code.
- Data protection.
- Access permissions.
- Application configuration.
- Operating-system management when using services that require customer OS management.

The exact division depends on the cloud service.

## E. Service credits

What compensation may be available if the provider fails to meet the SLA?

Usually, this is a credit against future cloud bills.

It is not necessarily a cash refund.

## F. Exclusions

Some failures may not qualify as provider unavailability under the agreement.

Examples can include:
- Customer misconfiguration.
- Application bugs.
- Certain external network problems.
- Events specifically excluded in the SLA.

IMPORTANT:

Always read the exact SLA for the cloud service you are using.

---

# 5. UNDERSTANDING THE NINES

This is one of the most important concepts in cloud availability.

The term "nines" describes the number of 9s in an availability percentage.

For example:

- 99% = Two nines.
- 99.9% = Three nines.
- 99.99% = Four nines.
- 99.999% = Five nines.
- 99.9999% = Six nines.

The higher the number of nines, the lower the permitted downtime.

## 5.1 Why do we need different availability levels?

Imagine three businesses.

**Business A: Personal blog**

A few hours of downtime may be inconvenient but not financially disastrous.

**Business B: Online shopping company**

Downtime can prevent customers from placing orders and directly affect revenue.

**Business C: Critical financial service**

Even a short outage can disrupt important transactions.

Different businesses have different availability requirements.

Higher availability usually requires more engineering effort, redundancy, monitoring and operational investment.

## 5.2 Availability and downtime table

The following table assumes:

- A 30-day month.
- A 365-day year.
- Continuous operation.
- A simple mathematical availability calculation.

| Availability | Common name | Monthly downtime | Annual downtime |
|---|---|---:|---:|
| 90% | One nine (informal) | 72 hours | 36.5 days |
| 99% | Two nines | 7h 12m | 3d 15h 36m |
| 99.9% | Three nines | 43m 12s | 8h 45m 36s |
| 99.99% | Four nines | 4m 19s | 52m 34s |
| 99.999% | Five nines | 25.9 seconds | 5m 15s |
| 99.9999% | Six nines | 2.6 seconds | 31.5 seconds |
| 99.99999% | Seven nines | 0.26 seconds | 3.15 seconds |
| 99.999999% | Eight nines | 0.026 seconds | 0.315 seconds |
| 99.9999999% | Nine nines | 0.0026 seconds | 0.0315 seconds |

These are mathematical availability levels, not a list of standard AWS contractual SLA commitments.

## 5.3 Understand the mechanism

Suppose a month contains 30 days.

Total time:

30 × 24 × 60 = 43,200 minutes.

### Two nines: 99%

The service is available for 99% of the time.

The remaining 1% can be unavailable.

Downtime:

43,200 × 0.01 = 432 minutes.

432 minutes = 7 hours 12 minutes.

### Three nines: 99.9%

The remaining unavailable percentage is 0.1%.

Downtime:

43,200 × 0.001 = 43.2 minutes.

### Four nines: 99.99%

The remaining unavailable percentage is 0.01%.

Downtime:

43,200 × 0.0001 = 4.32 minutes.

### Five nines: 99.999%

The remaining unavailable percentage is 0.001%.

Downtime:

43,200 × 0.00001 = 0.432 minutes.

0.432 × 60 = 25.92 seconds.

## 5.4 The important engineering lesson

Moving from 99.9% to 99.99% looks like a small mathematical change.

But it reduces permitted downtime by a factor of ten.

Higher availability is not achieved simply by choosing a more expensive server.

It requires designing the entire system to withstand failures.

For example:

- Multiple application instances.
- Multiple Availability Zones.
- Load balancing.
- Database replication.
- Health checks.
- Automated failover.
- Monitoring and alerting.
- Tested recovery procedures.

---

# 6. SLA, SLO AND SLI

These three terms are related but different.

## SLI — Service Level Indicator

SLI is the actual measurement of a service.

Examples:
- Actual availability.
- Request success rate.
- Error rate.
- Response latency.

Think:

"What is actually happening?"

## SLO — Service Level Objective

SLO is the target that an engineering team wants to achieve.

Example:

Our online shopping application should achieve 99.95% availability over a rolling 30-day period.

Think:

"What reliability level are we aiming for?"

## SLA — Service Level Agreement

SLA is the formal contractual commitment between a provider and customer.

Think:

"What has the provider formally committed to?"

## Comparison

| Term | Meaning | Example |
|---|---|---|
| SLI | Actual measurement | Website availability is 99.93% |
| SLO | Internal target | We target 99.95% |
| SLA | Contractual commitment | Provider's published availability commitment |

Remember:

SLI = Measurement.

SLO = Target.

SLA = Agreement.

---

# 7. WHAT HAPPENS WHEN A CLOUD PROVIDER VIOLATES AN SLA?

Suppose your company uses a particular AWS service.

The relevant SLA specifies:

- Availability commitment.
- Measurement period.
- Conditions.
- Exclusions.
- Service-credit rules.

Now suppose the provider fails to meet the commitment.

The general process is:

1. The service experiences qualifying unavailability.
2. Availability is calculated according to the SLA.
3. The customer checks whether the event qualifies.
4. The customer submits a service-credit claim if required.
5. AWS reviews the claim.
6. If approved, AWS applies the applicable service credit.

IMPORTANT:

A customer should not assume compensation is automatic.

Some AWS SLAs require a claim within a specified period and supporting information.

A service credit does not automatically compensate for lost revenue, reputation or customer trust.

### Example from AWS EC2

AWS's published EC2 SLA distinguishes between:

- An individual EC2 instance-level commitment.
- A Region-level commitment for EC2 instances deployed concurrently across multiple Availability Zones.

This is an important example because it demonstrates that deployment architecture can affect which SLA commitment applies.

The exact thresholds and credit conditions must be checked in the current EC2 SLA.

---

# 8. WHAT IS AN AWS REGION?

An AWS Region is a separate geographical area where AWS operates cloud infrastructure.

Think of a Region as a geographical cloud infrastructure area.

Examples of AWS Region codes include:

| Region | Region code |
|---|---|
| Mumbai | ap-south-1 |
| Hyderabad | ap-south-2 |
| Singapore | ap-southeast-1 |
| Tokyo | ap-northeast-1 |
| US East (N. Virginia) | us-east-1 |
| US West (Oregon) | us-west-2 |

A Region determines the geographical location in which you create many AWS resources.

## 8.1 Why does AWS create multiple Regions?

### A. Geographic proximity

A company serving Indian customers may choose an Indian Region to reduce network latency for those customers.

Latency means the time required for data to travel between two points.

### B. Data residency

Some organisations have legal or regulatory requirements about where their data is stored or processed.

### C. Disaster recovery

If an entire Region experiences a major disruption, an organisation may use another Region to support recovery.

### D. Fault isolation

AWS designs Regions to be isolated from other Regions to limit the impact of many infrastructure failures.

### E. Global customer distribution

Businesses can place resources closer to their customers in different parts of the world.

## 8.2 Are resources automatically copied between Regions?

No.

This is very important.

Suppose your company creates:

- An EC2 instance in Mumbai.
- An S3 bucket in Mumbai.
- An RDS database in Mumbai.

These resources do not automatically exist in Singapore.

You must configure suitable replication, copying or recovery mechanisms.

Examples:

- S3 Cross-Region Replication.
- Database replication.
- AWS Backup cross-Region backup.
- Infrastructure deployment in a second Region.

The exact mechanism depends on the service.

---

# 9. WHAT IS AN AVAILABILITY ZONE (AZ)?

An Availability Zone is an isolated location inside an AWS Region.

An AZ consists of one or more discrete data centres with redundant power, networking and connectivity.

A Region contains multiple Availability Zones.

For example, imagine a hypothetical Region with three AZs:

Region: Mumbai (ap-south-1)

- Availability Zone A.
- Availability Zone B.
- Availability Zone C.

Each AZ is designed to operate independently enough that a failure affecting one AZ does not automatically affect the others.

## 9.1 Why does AWS need Availability Zones?

Imagine AWS Mumbai has only one infrastructure location.

Suppose that location experiences a serious power failure.

If all your application servers and databases are located there, your entire application may become unavailable.

Now imagine AWS distributes infrastructure across multiple isolated AZs.

Your application runs in AZ A and AZ B.

If AZ A experiences a failure, your application can potentially continue operating from AZ B.

This is the purpose of multi-AZ architecture.

## 9.2 Region vs Availability Zone

| Region | Availability Zone |
|---|---|
| Geographical cloud area | Isolated location inside a Region |
| Contains multiple AZs | Contains one or more discrete data centres |
| Example: ap-south-1 | Example: an AZ within ap-south-1 |
| Used for geographic deployment and regional isolation | Used for fault isolation within a Region |
| Different Regions are geographically separate | AZs are designed to be physically separate within a Region |

## 9.3 Visualise the hierarchy

AWS Region
│
├── Availability Zone A
│   ├── Data Centre 1
│   └── Data Centre 2
│
├── Availability Zone B
│   ├── Data Centre 3
│   └── Data Centre 4
│
└── Availability Zone C
    ├── Data Centre 5
    └── Data Centre 6

IMPORTANT:

This is a conceptual illustration, not a disclosure of AWS's actual data-centre count or layout.

An AZ may contain one or more discrete data centres.

You should not assume every AZ has exactly two data centres.

---

# 10. WHAT ARE AVAILABILITY ZONE NAMES AND AZ IDs?

You mentioned "IDs". In AWS infrastructure terminology, you are most likely referring to AZ IDs.

There are two related concepts:

1. Availability Zone name.
2. Availability Zone ID.

## 10.1 Availability Zone name

An AZ name is a human-readable identifier.

Example:

- ap-south-1a
- ap-south-1b
- ap-south-1c

Here:

- ap-south-1 identifies the Region.
- The final letter identifies an Availability Zone name.

## 10.2 What is an AZ ID?

An AZ ID is a consistent identifier for the physical Availability Zone location.

Example:

- apse1-az1
- apse1-az2

These are illustrative identifiers for an appropriate Region; always check the actual mapping in your AWS account.

The important distinction is:

An AZ ID identifies the same physical AZ location across AWS accounts.

An AZ name may not always identify the same physical location across different accounts in older Regions with independently mapped AZ names.

For example, in a Region with independent AZ-name mapping:

Company A:
- ap-south-1a → Physical AZ location X.

Company B:
- ap-south-1a → Physical AZ location Y.

The letter "a" may refer to different physical locations for those two accounts.

The AZ IDs provide a consistent way to identify the physical AZ.

AWS introduced uniform AZ-name mapping in newer Regions, and accounts created from November 2025 receive uniform mappings. Older Regions and older accounts can have independently mapped names.

## 10.3 Why do AZ IDs matter?

Imagine two companies sharing infrastructure across different AWS accounts.

They want to ensure that their resources are deployed in different physical Availability Zones.

They should not blindly assume that the letter "a" means the same physical location in both accounts.

AZ IDs help them identify the actual shared physical location.

### Remember

Region = Geographical area.

AZ name = Availability Zone label.

AZ ID = Consistent physical AZ identifier across accounts.

---

# 11. WHAT IS A DATA CENTRE?

A data centre is a physical facility designed to house computing and networking infrastructure.

Think of it as a specialised building containing the equipment required to operate digital services.

A data centre may contain:

- Physical servers.
- Storage systems.
- Network switches.
- Routers.
- Fibre-optic connections.
- Power distribution systems.
- Backup generators.
- Cooling equipment.
- Fire detection and suppression systems.
- Physical security systems.

## 11.1 What happens inside a data centre?

Imagine entering a data centre.

You might find:

### A. Server racks

Physical servers are installed in racks.

A rack is a metal frame that holds multiple pieces of computing equipment.

### B. Servers

Servers provide computing resources such as:

- CPU.
- RAM.
- Local storage.
- Network interfaces.

### C. Storage systems

Storage equipment holds data.

Examples include:
- SSD storage.
- Hard disk storage.
- Distributed storage systems.

### D. Networking equipment

Switches and routers move data between servers and networks.

### E. Power infrastructure

Data centres need continuous electricity.

They may use:
- Multiple power feeds.
- UPS systems.
- Generators.
- Power distribution equipment.

UPS means Uninterruptible Power Supply.

It provides temporary backup power when normal electricity is interrupted.

### F. Cooling infrastructure

Servers generate heat.

Data centres need cooling systems to maintain safe operating temperatures.

### G. Physical security

Examples:
- Controlled entry.
- Security monitoring.
- Restricted access areas.
- Identity verification.

---

# 12. HOW AWS OPERATES ITS DATA CENTRES

This is where the CSP's role becomes clearer.

AWS owns or operates the infrastructure required to provide its cloud services.

AWS is responsible for the underlying physical environment.

A simplified model:

AWS operates:
- Data-centre facilities.
- Physical servers.
- Physical networking.
- Power systems.
- Cooling systems.
- Physical security.
- Underlying cloud infrastructure.

AWS then exposes computing capabilities through services such as:

- EC2.
- S3.
- RDS.
- VPC.
- Lambda.

The customer does not normally need to know the exact physical server or rack on which an EC2 instance runs.

AWS manages the underlying infrastructure allocation.

## 12.1 How does virtualisation fit into this?

A physical server may have substantial computing resources.

For example:

- 64 CPU cores.
- 256 GB RAM.
- Multiple storage devices.

A hypervisor is software that helps create and manage virtual machines on physical hardware.

Virtualisation allows computing resources to be allocated to different virtual machines.

A simplified view:

PHYSICAL SERVER
│
├── Virtual Machine A
│   ├── Virtual CPU
│   ├── Virtual RAM
│   └── Operating System
│
├── Virtual Machine B
│   ├── Virtual CPU
│   ├── Virtual RAM
│   └── Operating System
│
└── Virtual Machine C
    ├── Virtual CPU
    ├── Virtual RAM
    └── Operating System

This is a simplified conceptual model. Modern AWS infrastructure uses specialised hardware and virtualisation systems, and not every AWS service is delivered as a conventional customer-visible VM.

## 12.2 What does AWS do when you create an EC2 instance?

Imagine you create an EC2 instance with:

- 2 virtual CPUs.
- 8 GB RAM.
- A selected operating system.
- A selected storage configuration.

You are requesting virtual computing resources.

AWS allocates the necessary underlying infrastructure and makes the instance available through the cloud platform.

You manage the instance according to the EC2 service model.

You generally do not:

- Select a physical rack.
- Connect physical network cables.
- Install a physical CPU.
- Enter a data centre to turn on the server.

AWS handles those physical infrastructure responsibilities.

---

# 13. HOW DO CUSTOMERS USE DATA CENTRES WITHOUT PHYSICALLY ENTERING THEM?

This is a critical cloud computing concept.

When you use AWS, you are interacting with a cloud management platform.

You are not normally operating the physical equipment.

## 13.1 The customer interaction mechanism

Imagine you want to create a virtual server.

You can use:

1. AWS Management Console.
2. AWS CLI.
3. AWS SDK.
4. Infrastructure as Code tools such as Terraform or AWS CloudFormation.

### Method A: AWS Management Console

You open the AWS website.

You select EC2.

You click Launch Instance.

You select:
- Region.
- Availability Zone or subnet configuration.
- Instance type.
- Operating system image.
- Storage.
- Security settings.

You launch the instance.

AWS handles the underlying physical allocation.

### Method B: AWS CLI

CLI means Command Line Interface.

It allows you to interact with AWS through commands.

Example:

```bash
aws ec2 describe-instances
```

This command requests information about EC2 instances available to your account and selected Region.

### Method C: AWS SDK

An SDK is a Software Development Kit.

It allows your application to communicate with AWS services through programming languages.

For example, a Python application can use an AWS SDK to upload a file to S3.

### Method D: Infrastructure as Code

Infrastructure as Code means defining infrastructure through configuration files instead of manually creating everything through a graphical interface.

Examples:
- Terraform.
- AWS CloudFormation.

You describe the infrastructure you want.

The tool communicates with AWS APIs to create the requested resources.

## 13.2 Who physically accesses the data centre?

AWS-authorised personnel and approved service personnel operate and maintain the physical infrastructure according to AWS security procedures.

Customers generally interact with virtualised or managed services remotely.

A customer may manage:

- EC2 instances.
- Virtual networks.
- Storage.
- Databases.
- Application deployments.
- Security policies.

But the customer does not normally receive physical access to AWS server racks.

## 13.3 The important distinction

Physical infrastructure is operated by the CSP.

Cloud resources are provisioned and managed by the customer according to the service's responsibility model.

This is part of the shared responsibility model.

---

# 14. HOW DATA CENTRES WITHIN A REGION ARE CONNECTED

Now we reach one of your most important questions.

If a Region contains multiple Availability Zones, how do they communicate?

Imagine:

Region: Mumbai

Availability Zone A:
- Data Centre A1.
- Data Centre A2.

Availability Zone B:
- Data Centre B1.
- Data Centre B2.

Availability Zone C:
- Data Centre C1.
- Data Centre C2.

These are conceptual examples, not actual AWS facility counts.

AWS connects Availability Zones within a Region using highly redundant, high-bandwidth, low-latency networking over dedicated metro fibre.

## 14.1 What is fibre-optic connectivity?

Fibre-optic cables transmit data using light.

They are used for high-speed data transmission across long distances.

A simplified communication path:

Server in AZ A
       |
Network switch
       |
Data-centre network
       |
Fibre-optic network
       |
Network equipment in AZ B
       |
Server in AZ B

This allows resources in different AZs to communicate.

## 14.2 Why does AWS need low latency?

Imagine your application runs in AZ A.

Your database has a replicated copy in AZ B.

When your application writes a transaction, the database may need to communicate with another AZ.

If the network is too slow, the application may experience increased response time.

Low-latency networking helps support communication and replication across AZs.

## 14.3 What does redundant networking mean?

Redundant means having additional independent paths or components to reduce dependence on a single component.

Imagine two AZs are connected through a network.

If there were only one cable and it failed, communication could stop.

A redundant network design provides alternative paths and equipment.

Simplified concept:

             NETWORK PATH 1
AZ A  ============================  AZ B

             NETWORK PATH 2
AZ A  ============================  AZ B

This is a conceptual illustration, not the actual AWS network topology.

The goal is to reduce single points of failure.

## 14.4 Are all data centres connected directly to each other?

Do not imagine that every individual server has a dedicated physical cable to every other server.

Data-centre networks use switches, routers, fibre links and network architectures to connect systems.

The precise topology is provider-managed and is not generally exposed to customers.

The important concept is that the CSP provides a highly redundant network fabric that allows services in different AZs to communicate.

## 14.5 Is traffic between AZs free?

No, do not assume that.

AWS pricing can include charges for data transfer between Availability Zones, depending on the service, traffic direction and pricing rules.

Check the current pricing of each service before designing a high-volume architecture.

---

# 15. HOW ARE DIFFERENT AWS REGIONS CONNECTED?

Availability Zones within a Region are connected using dedicated, low-latency regional networking.

Different Regions are geographically separated.

AWS connects its global infrastructure using its global network, including terrestrial and subsea fibre-optic infrastructure.

Conceptual example:

MUMBAI REGION
       |
       | AWS Global Network
       |
SINGAPORE REGION
       |
       | AWS Global Network
       |
TOKYO REGION

This is a conceptual illustration.

## 15.1 Why are Regions separated?

Geographical separation helps reduce the chance that a regional incident affects every deployment.

For example:

- A major regional power disruption.
- A regional network disruption.
- A natural disaster.
- A serious regional service incident.

If an organisation has a recovery environment in another Region, it may be able to continue or restore operations there.

## 15.2 Are different Regions automatically synchronised?

No.

You must configure the appropriate mechanisms.

Examples:

- Cross-Region database replication.
- S3 Cross-Region Replication.
- Cross-Region backups.
- Application deployment in another Region.
- DNS or traffic-routing failover.

Cross-Region communication generally has higher latency than communication within the same Region.

It may also involve additional data-transfer charges.

---

# 16. MULTIPLE DATA CENTRES, REDUNDANCY AND BACKUP

This section answers an important distinction in your question.

You asked whether a single Region has separate data centres for backup and safety.

The answer requires understanding the difference between:

1. Multiple data centres.
2. Multiple Availability Zones.
3. Redundancy.
4. Replication.
5. Backup.

These are related but not identical.

## 16.1 Multiple data centres inside one Availability Zone

An Availability Zone can contain one or more discrete data centres.

These data centres are part of the same AZ.

They provide infrastructure capacity and resilience within that AZ.

However, multiple data centres inside one AZ should not be treated as equivalent to deploying across separate AZs.

If an event affects the entire AZ, resources in that AZ may be affected together.

## 16.2 Multiple Availability Zones inside one Region

A business can deploy its application across different AZs.

Example:

AZ A:
- Application Server 1.
- Database primary.

AZ B:
- Application Server 2.
- Database standby or replica.

AZ C:
- Additional application capacity or other resources.

If AZ A experiences a failure, the application may continue operating using resources in AZ B.

The architecture must be designed and tested to make this possible.

## 16.3 What is redundancy?

Redundancy means having additional resources available so that the system does not depend on a single component.

Example:

Instead of one application server:

- Server 1 in AZ A.
- Server 2 in AZ B.

If Server 1 fails, Server 2 may continue serving requests.

This is redundancy.

## 16.4 What is replication?

Replication means maintaining copies of data or systems in another location.

Example:

Your online shopping database stores customer orders.

A replication mechanism maintains another copy in a separate AZ.

If the primary database becomes unavailable, a replica may be promoted or used according to the database service's failover mechanism.

Replication can be synchronous or asynchronous.

### Synchronous replication

The system coordinates the write with the replica before treating the operation as committed, according to the implementation.

This can improve consistency but may add latency and depends on the system's failure-handling design.

### Asynchronous replication

The primary system sends changes to the replica without necessarily waiting for every change to arrive before acknowledging the original write.

This can reduce write latency, but a failure may cause some recent changes not to have reached the replica.

## 16.5 What is backup?

Backup means creating a recoverable copy of data or a system at a particular point in time or according to a retention policy.

Example:

Your online shopping database is backed up every day.

If data is accidentally deleted or corrupted, you may restore an earlier backup.

Backup is not the same as replication.

### Why are replication and backup different?

Imagine an employee accidentally deletes all customer records.

If replication is active, the deletion may also be replicated to the other database.

Therefore, replication alone may not protect you from accidental deletion.

A separate backup with appropriate retention may allow you to recover the earlier data.

Remember:

Replication helps availability.

Backup helps recovery from data loss, corruption or unwanted changes.

They solve different problems.

## 16.6 What is a disaster recovery environment?

A disaster recovery environment is an alternative infrastructure arrangement that helps restore business operations after a major failure.

For example:

Primary environment:
- Mumbai Region.

Disaster recovery environment:
- Singapore Region.

If the primary Region experiences a major disruption, the organisation may restore or activate services in Singapore.

However, this only works if the organisation has configured:

- Data replication or backups.
- Application deployment.
- Network configuration.
- Identity and access.
- DNS or traffic routing.
- Recovery procedures.
- Testing.

Simply creating an AWS account in another Region does not create disaster recovery automatically.

---

# 17. HIGH AVAILABILITY VS FAULT TOLERANCE VS DISASTER RECOVERY

These concepts are frequently confused.

## High Availability (HA)

High availability means designing a system to minimise downtime.

Example:

Two application servers operate in two different AZs.

If one server fails, the other can continue serving traffic.

## Fault Tolerance

Fault tolerance means a system can continue operating despite certain failures.

Example:

A system is designed to continue providing its required function despite the failure of a component.

High availability and fault tolerance are related, but they are not identical.

## Disaster Recovery (DR)

Disaster recovery means restoring services after a major disruption.

Example:

Your primary AWS Region becomes unavailable.

You recover the application in another Region using replicated data or backups.

## Comparison

| Concept | Main objective | Example |
|---|---|---|
| High Availability | Minimise downtime | Multiple application instances across AZs |
| Fault Tolerance | Continue despite specified failures | Redundant components with automatic takeover |
| Disaster Recovery | Restore after major disruption | Recover in another Region |

---

# 18. HOW TO DEPLOY AN APPLICATION ACROSS MULTIPLE AZs

Now let's apply everything to our online shopping company.

The company wants to avoid depending on one server or one AZ.

We will design a simplified multi-AZ architecture.

## 18.1 Single-AZ architecture

Initially, the company deploys everything in one AZ.

AZ A:
- Application Server 1.
- Database.
- Storage resources.

Problem:

If the AZ experiences a major failure, the application may become unavailable.

This architecture has a major availability risk.

## 18.2 Multi-AZ architecture

Now the company distributes its application.

AZ A:
- Application Server 1.
- Database primary.

AZ B:
- Application Server 2.
- Database standby or replica.

Traffic is distributed through a load balancer.

A load balancer distributes incoming requests across healthy application targets.

Conceptual architecture:

CUSTOMERS
    |
    v
LOAD BALANCER
    |
    +----------------------+
    |                      |
    v                      v
APPLICATION SERVER 1   APPLICATION SERVER 2
AZ A                    AZ B
    |                      |
    +----------+-----------+
               |
               v
        DATABASE SERVICE
        Multi-AZ configuration

The exact database topology depends on the service and configuration.

## 18.3 What happens if AZ A fails?

1. The health-check system detects that an application target is unhealthy.
2. The load balancer stops sending traffic to the unhealthy target.
3. Traffic continues to healthy targets in AZ B.
4. The database service may perform failover if its configuration supports it.
5. The application continues operating to the extent supported by the remaining resources.

IMPORTANT:

A load balancer does not automatically solve every failure.

Your application, database, network, storage and dependencies must all be designed for failure.

---

# 19. COMPLETE ONLINE SHOPPING COMPANY ARCHITECTURE

Let's combine the concepts.

The company wants:

- High availability.
- Multiple application servers.
- A database with failover capability.
- Data backups.
- Protection from an AZ failure.
- A recovery strategy for a Region-level disaster.

## 19.1 Primary Region architecture

AWS Region: Mumbai

AZ A:
- Application Server 1.
- Database primary, depending on selected database design.

AZ B:
- Application Server 2.
- Database standby or replica.

AZ C:
- Additional application capacity.

Other services:
- Load Balancer.
- Monitoring.
- Object storage.
- Backup service.
- Identity and access management.

## 19.2 Disaster recovery Region

AWS Region: Singapore

It contains:
- Recovery application infrastructure.
- Replicated or restorable database data.
- Required networking.
- Required security configuration.
- Recovery automation.

The organisation defines how and when to activate this environment.

## 19.3 Architecture diagram

CUSTOMERS
    |
    v
DNS / TRAFFIC ROUTING
    |
    v
MUMBAI REGION
    |
    +----------------------------+
    |                            |
    v                            v
  AZ A                          AZ B
    |                            |
    v                            v
APP SERVER 1                 APP SERVER 2
    |                            |
    +-------------+--------------+
                  |
                  v
            DATABASE LAYER
       PRIMARY / STANDBY OR REPLICAS
                  |
                  v
          BACKUP AND RECOVERY
                  |
                  v
          CROSS-REGION COPY
                  |
                  v
          SINGAPORE REGION
          DISASTER RECOVERY

This is a logical architecture diagram. Actual AWS service placement, replication behaviour and failover mechanisms depend on the selected services and configuration.

## 19.4 What happens in different failure scenarios?

| Failure | Possible protection mechanism |
|---|---|
| One application process crashes | Process restart or another application instance |
| One EC2 instance fails | Another healthy instance |
| One data-centre facility is affected | Infrastructure isolation within the AZ may limit impact; depends on placement |
| One AZ becomes unavailable | Multi-AZ deployment |
| Database primary fails | Database failover or replica promotion |
| Data is accidentally deleted | Backup and point-in-time recovery, if configured |
| Entire Region is unavailable | Cross-Region disaster recovery |

---

# 20. WHAT DOES THE CUSTOMER ACTUALLY MANAGE?

Let's make the division of responsibility clear.

Suppose you deploy an application using EC2.

AWS generally manages:
- Physical data-centre security.
- Physical servers.
- Physical networking.
- Power and cooling.
- Underlying host infrastructure.

Your company generally manages:
- EC2 operating-system configuration.
- Application installation.
- Application code.
- Application-level security.
- User access permissions.
- Data protection.
- Application monitoring.

Now consider a managed service such as Amazon RDS.

AWS manages more of the underlying database infrastructure and operational platform.

The customer still needs to manage important matters such as:
- Database users.
- Access permissions.
- Schema design.
- Query performance.
- Data classification.
- Backup and recovery configuration appropriate to its requirements.

The division of responsibilities changes depending on the service.

This is called the Shared Responsibility Model.

Remember:

AWS is responsible for security OF the cloud.

Customers are responsible for security IN the cloud, according to the selected service and its responsibility model.

---

# 21. IMPORTANT ENGINEERING MISTAKES TO AVOID

### Mistake 1: Assuming an SLA guarantees your entire application uptime

Incorrect.

An individual cloud service can meet its SLA while your application remains unavailable because of your own application bug or configuration failure.

### Mistake 2: Assuming multiple EC2 instances automatically mean high availability

Incorrect.

If all instances are deployed in the same AZ, an AZ-level failure may affect all of them.

### Mistake 3: Confusing multiple data centres with multiple AZs

Incorrect.

An AZ can contain multiple discrete data centres.

For AZ-level fault isolation, you need an architecture distributed across separate AZs.

### Mistake 4: Assuming another Region automatically contains your data

Incorrect.

Cross-Region copying or replication must be configured.

### Mistake 5: Assuming replication is backup

Incorrect.

Replication can copy accidental deletions or corrupted data.

Backups provide a separate recovery mechanism.

### Mistake 6: Assuming AWS automatically moves every failed workload to another AZ

Incorrect.

Some managed services provide built-in failover capabilities when configured appropriately.

For other resources, you must design and implement the recovery mechanism.

### Mistake 7: Assuming five nines is always necessary

Incorrect.

Availability requirements should come from business needs.

Higher availability can increase infrastructure and operational costs.

An engineering team should understand the financial and business impact of downtime before selecting an availability target.

---

# 22. PRACTICAL ENGINEERING EXERCISE

## Scenario

You are an FDE working with a small online shopping business.

The business currently operates its entire application on one server.

The owner tells you:

"Our website must remain available even if one server or one data-centre location fails. We also need to recover our customer data if it is accidentally deleted."

Your task is to propose an architecture.

## Challenge A: Identify the risks

Answer:

1. What happens if the application server fails?
2. What happens if the entire AZ fails?
3. What happens if the database becomes unavailable?
4. What happens if an employee accidentally deletes customer data?
5. What happens if the entire Region becomes unavailable?

## Challenge B: Design the solution

Your architecture must consider:

- AWS Region.
- Multiple AZs.
- Application servers.
- Load balancer.
- Database replication or failover.
- Backup.
- Cross-Region recovery.

## Challenge C: Explain the responsibilities

For every component, explain:

- What AWS manages.
- What the customer manages.
- What can fail.
- How the system recovers.

## Challenge D: Explain the business decision

The business has a limited budget.

Would you immediately design a five-nines architecture?

Explain why or why not.

Your answer should connect technical reliability with business cost and the financial impact of downtime.

---

# 23. KNOWLEDGE CHECK

Try answering these without looking at the explanations.

1. What is the difference between an SLA and an SLO?
2. What does 99.99% availability mean?
3. How much downtime does 99.9% permit in a 30-day month?
4. Why does an SLA not guarantee that your application will never go down?
5. What is an AWS Region?
6. What is an Availability Zone?
7. Can one AZ contain multiple data centres?
8. What is the difference between an AZ name and an AZ ID?
9. Why does AWS connect AZs using low-latency, high-bandwidth networking?
10. What does a CSP manage inside a data centre?
11. Do AWS customers normally enter physical data centres to create virtual machines?
12. What is the difference between replication and backup?
13. Why is deploying application servers in two AZs useful?
14. Does AWS automatically copy every resource to another Region?
15. What is the difference between high availability and disaster recovery?

---

# 24. OFFICIAL AWS LEARNING RESOURCES

Study these official resources after understanding the concepts.

1. AWS Regions and Availability Zones:
https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html

2. AWS Availability Zones:
https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html

3. AWS AZ IDs:
https://docs.aws.amazon.com/global-infrastructure/latest/regions/az-ids.html

4. AWS Global Infrastructure:
https://aws.amazon.com/about-aws/global-infrastructure/regions_az/

5. AWS Service Level Agreements:
https://aws.amazon.com/legal/service-level-agreements/

6. AWS Shared Responsibility Model:
https://aws.amazon.com/compliance/shared-responsibility-model/

7. AWS Fault Isolation Boundaries:
https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/introduction.html

---

# 25. FINAL MENTAL MODEL

Remember the complete relationship:

CLOUD SERVICE PROVIDER
    |
    v
OPERATES PHYSICAL INFRASTRUCTURE
    |
    v
DATA CENTRES
    |
    v
AVAILABILITY ZONES
    |
    v
AWS REGIONS
    |
    v
CLOUD SERVICES
    |
    v
CUSTOMERS PROVISION AND CONFIGURE RESOURCES
    |
    v
APPLICATIONS AND BUSINESS SYSTEMS

Now connect reliability:

SLA
    |
    v
CONTRACTUAL SERVICE COMMITMENT

SLI
    |
    v
ACTUAL SERVICE MEASUREMENT

SLO
    |
    v
ENGINEERING RELIABILITY TARGET

REDUNDANCY
    |
    v
ADDITIONAL RESOURCES TO HANDLE COMPONENT FAILURE

REPLICATION
    |
    v
MAINTAINING COPIES OF DATA OR SYSTEMS

BACKUP
    |
    v
RECOVERING DATA OR SYSTEMS FROM SAVED COPIES

MULTI-AZ
    |
    v
PROTECTION AGAINST CERTAIN AZ-LEVEL FAILURES

MULTI-REGION
    |
    v
RECOVERY FROM CERTAIN REGION-LEVEL DISRUPTIONS

## THE MOST IMPORTANT ENGINEERING PRINCIPLE

Cloud providers operate the physical infrastructure, but customers must still design reliable business applications.

A cloud provider can supply highly available infrastructure.

However, your application will not automatically become highly available just because it runs on AWS.

You, as the engineer, must understand the business requirement, identify failure scenarios, select the right services, distribute resources, configure replication and backups, test failover, monitor the system and establish recovery procedures.

That is the difference between simply using cloud services and engineering a reliable cloud solution.
