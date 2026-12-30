
# CLOUD SERVICE MODELS: DEEP TECHNICAL UNDERSTANDING
## IaaS vs PaaS vs SaaS

# TABLE OF CONTENTS

1. Understanding Cloud Service Models
2. Understanding CAPEX and OPEX
3. Infrastructure as a Service (IaaS)
   3.1 Definition
   3.2 What Service Does IaaS Actually Provide?
   3.3 What Does the Provider Manage?
   3.4 What Does the Customer Manage?
   3.5 Customer Control and Vendor Dependency
   3.6 Cost Structure: CAPEX vs OPEX
   3.7 Benefits and Limitations
   3.8 Real-World Business Example
4. Platform as a Service (PaaS)
   4.1 Definition
   4.2 What Service Does PaaS Actually Provide?
   4.3 What Does the Provider Manage?
   4.4 What Does the Customer Manage?
   4.5 Customer Control and Vendor Dependency
   4.6 Cost Structure: CAPEX vs OPEX
   4.7 Benefits and Limitations
   4.8 Real-World Business Example
5. Software as a Service (SaaS)
   5.1 Definition
   5.2 What Service Does SaaS Actually Provide?
   5.3 What Does the Provider Manage?
   5.4 What Does the Customer Manage?
   5.5 Customer Control and Vendor Dependency
   5.6 Cost Structure: CAPEX vs OPEX
   5.7 Benefits and Limitations
   5.8 Real-World Business Example
6. Understanding the Shared Responsibility Model
7. Complete Comparison: IaaS vs PaaS vs SaaS
8. Practical Business Architecture
9. Engineering Decision-Making
10. Knowledge Check


# 1. UNDERSTANDING CLOUD SERVICE MODELS

Cloud service models define how computing resources and software capabilities are delivered to customers through cloud providers.

They also define the division of responsibilities between:

- Cloud Service Provider (CSP): The company providing cloud services.
- Customer: The individual or business consuming those services.

The three traditional cloud service models are:

1. IaaS – Infrastructure as a Service.
2. PaaS – Platform as a Service.
3. SaaS – Software as a Service.

The fundamental difference between them is:

HOW MUCH OF THE TECHNOLOGY STACK DOES THE PROVIDER MANAGE, AND HOW MUCH DOES THE CUSTOMER HAVE TO MANAGE?

Consider an online shopping company.

It needs:
- Computing infrastructure.
- Operating systems.
- Application runtime.
- Backend applications.
- Databases.
- User interfaces.

Depending on the cloud service model, the company can manage most of these components itself or let the provider manage them.

IMPORTANT PRINCIPLE:

As we move from IaaS to PaaS to SaaS:

- Customer infrastructure-management responsibility generally decreases.
- Provider-managed responsibility generally increases.
- Customer-level infrastructure control generally decreases.
- Abstraction generally increases.

Abstraction means hiding technical complexity so customers can use a service without managing all its internal components.


# 2. UNDERSTANDING CAPEX AND OPEX

Before understanding the cost of each cloud model, we need two financial concepts.

## A. CAPEX – CAPITAL EXPENDITURE

CAPEX means money spent by a business to purchase or acquire long-term assets.

Examples:
- Purchasing physical servers.
- Purchasing networking equipment.
- Building a data centre.
- Buying storage infrastructure.
- Purchasing hardware for an internal IT department.

Example:

Your shopping company purchases physical servers worth ₹20 lakh.

That ₹20 lakh is a capital investment in infrastructure.

The company owns the purchased equipment and is responsible for its maintenance and eventual replacement.

## B. OPEX – OPERATIONAL EXPENDITURE

OPEX means money spent on the regular operation of a business.

Examples:
- Monthly cloud subscriptions.
- Cloud computing usage charges.
- Software subscriptions.
- Internet connectivity.
- Technical support.
- Maintenance services.

Example:

Instead of purchasing servers, your company rents computing resources from AWS and pays monthly according to usage.

That expenditure is generally treated as an operating expense, subject to applicable accounting rules.

## Why does this distinction matter?

Traditional IT infrastructure often requires substantial upfront CAPEX.

Cloud computing generally shifts more infrastructure spending towards OPEX.

However, cloud does not automatically mean cheaper.

A poorly designed cloud architecture can become more expensive than owning physical infrastructure.

Also, accounting treatment depends on the contract, asset ownership and applicable accounting standards.


# 3. INFRASTRUCTURE AS A SERVICE (IaaS)

## 3.1 DEFINITION

Infrastructure as a Service is a cloud computing model in which a cloud provider delivers fundamental computing infrastructure as a service over a network.

The provider supplies virtualized resources such as:

- Virtual machines.
- Computing power.
- Storage.
- Networking.
- Virtual networks.
- Security-related infrastructure capabilities.

The customer rents these resources instead of purchasing and maintaining the underlying physical hardware.

However, the customer retains significant control over the software environment running on that infrastructure.

In simple words:

IaaS provides you with the computing infrastructure required to run your own applications, but you are still responsible for managing much of the software installed on that infrastructure.


## 3.2 WHAT SERVICE DOES IaaS ACTUALLY PROVIDE?

Let's understand what happens when a customer purchases IaaS.

Imagine you need a server for your online shopping application.

Instead of purchasing a physical server, you access a cloud provider's management console.

You select:

1. CPU capacity.
2. RAM.
3. Storage capacity.
4. Operating system image.
5. Network configuration.
6. Security and access settings.

The cloud provider provisions a virtual machine for you.

A virtual machine is a software-based computer that behaves like a physical computer.

You can now access that virtual machine remotely and install your required software.

For example:

- Ubuntu Linux.
- Node.js.
- Python.
- Java.
- Web servers.
- Backend applications.
- Monitoring agents.

You can configure the environment according to your requirements.

### What exactly are you renting?

You are renting access to computing resources.

You are not purchasing the physical server itself.

The cloud provider owns and operates the physical data-centre infrastructure.

### Examples of IaaS services

AWS:
- Amazon EC2: Virtual computing instances.
- Amazon EBS: Block storage.
- Amazon VPC: Virtual networking.

Microsoft Azure:
- Azure Virtual Machines.
- Azure Virtual Network.
- Azure Managed Disks.

Google Cloud:
- Compute Engine.
- Persistent Disk.
- Virtual Private Cloud.


## 3.3 WHAT DOES THE CLOUD PROVIDER MANAGE?

In a typical IaaS arrangement, the cloud provider manages:

1. Physical data-centre facilities.
2. Physical servers.
3. Physical storage devices.
4. Physical networking equipment.
5. Power and cooling.
6. Physical hardware maintenance.
7. Underlying virtualization infrastructure.

For example:

If a physical server inside the provider's data centre experiences a hardware failure, the cloud provider is responsible for the physical infrastructure.

You do not need to visit the data centre and replace the processor or motherboard.

The provider maintains the infrastructure that makes your virtual machine possible.


## 3.4 WHAT DOES THE CUSTOMER MANAGE?

The customer generally manages:

1. Operating system installation and configuration.
2. Operating system updates and patches.
3. Application installation.
4. Application runtime.
5. Middleware.
6. Application configuration.
7. Data.
8. Application-level security.
9. Identity and access permissions within the customer's environment.

Example:

You rent an Ubuntu virtual machine.

You are responsible for keeping Ubuntu updated, configuring its firewall, installing Node.js and securing your application.

The provider does not automatically manage your application code or fix your application bugs.


## 3.5 CUSTOMER CONTROL AND VENDOR DEPENDENCY

This is one of the most important aspects of IaaS.

### Customer control: HIGHER

The customer has considerable control over:

- Operating system.
- Software installation.
- Application architecture.
- Runtime configuration.
- Networking configurations within the provided boundaries.
- Storage configuration.

You can configure your environment according to your technical requirements.

### Vendor dependency: MODERATE

You still depend on the cloud provider for:

- Physical infrastructure.
- Virtualization platform.
- Provider networking.
- Hardware availability.
- Cloud management APIs.

However, you have more freedom to move your application to another provider because you control much of the operating system and application environment.

For example:

You can potentially migrate an application running on AWS EC2 to an Azure Virtual Machine.

You may need to adapt networking, storage, permissions and deployment configurations, but the application itself can remain largely unchanged if it uses portable technologies.

IMPORTANT:

IaaS does not eliminate vendor lock-in.

Applications can still become dependent on provider-specific networking, storage, APIs and management services.

### Dependency level:

Customer controls more of the technology stack.

Provider controls the underlying infrastructure.


## 3.6 COST STRUCTURE: CAPEX VS OPEX

### Traditional infrastructure

Suppose your shopping company purchases:

- Physical servers.
- Storage devices.
- Networking equipment.
- Cooling equipment.

You pay a substantial upfront amount.

This is primarily CAPEX.

You also pay ongoing operational expenses for electricity, maintenance and personnel.

### IaaS infrastructure

Instead of purchasing physical servers, you rent virtual machines and storage.

You generally pay according to:

- Compute instance type and running time.
- Storage capacity.
- Network usage.
- Additional infrastructure services.

This generally shifts infrastructure expenditure towards OPEX.

### Example

Your company needs a virtual server for its website.

Instead of buying a physical server, you rent an AWS EC2 instance.

You pay for the instance according to its pricing arrangement and usage.

If you stop or terminate the instance, future compute charges may stop, although associated storage and other resources may continue generating charges.

### Financial advantages

- Reduced upfront hardware investment.
- No direct ownership of underlying physical servers.
- Flexible resource provisioning.
- Ability to adjust capacity.
- Usage-based pricing options.

### Financial disadvantages

- Continuous usage can become expensive.
- Unexpected traffic can increase bills.
- Poor resource configuration wastes money.
- Data transfer and storage charges can accumulate.

IaaS can reduce CAPEX, but it does not guarantee lower total cost of ownership.


## 3.7 BENEFITS AND LIMITATIONS OF IaaS

### Benefits

1. Greater infrastructure control.
2. Flexibility in operating system selection.
3. Custom software installation.
4. Flexible resource provisioning.
5. Reduced physical hardware investment.
6. Greater compatibility with traditional server-based applications.
7. Easier migration of certain existing applications.

### Limitations

1. Customer must manage operating systems.
2. Customer must maintain applications.
3. Security configuration requires technical knowledge.
4. Infrastructure administration can become complex.
5. Poor resource management increases costs.
6. Customer still depends on the provider's infrastructure.


## 3.8 REAL-WORLD BUSINESS EXAMPLE

### Online shopping company using IaaS

Your company wants to build a custom shopping application.

You rent an AWS EC2 virtual machine.

You install Ubuntu.

Then you install:

- Node.js.
- Backend application.
- Nginx.
- Required dependencies.

You configure networking, security groups, monitoring and application deployment.

The cloud provider manages the physical infrastructure.

Your development and operations team manages the software environment.

WHY WOULD YOU CHOOSE IaaS?

Because you want substantial control over the server environment and have the technical expertise to manage it.


# 4. PLATFORM AS A SERVICE (PaaS)

## 4.1 DEFINITION

Platform as a Service is a cloud computing model in which the cloud provider delivers a managed application development and deployment platform.

The provider manages the underlying infrastructure and much of the software platform required to run applications.

The customer primarily focuses on:

- Developing application code.
- Deploying applications.
- Configuring application behaviour.
- Managing application data.

In simple words:

PaaS provides developers with an already-managed environment in which they can build, deploy and operate applications without managing the underlying servers and operating systems themselves.


## 4.2 WHAT SERVICE DOES PaaS ACTUALLY PROVIDE?

Let's use the same online shopping company.

Your developers have created a backend application using Node.js.

Now they need an environment to run that application.

With IaaS, they would typically need to:

1. Provision a virtual machine.
2. Configure an operating system.
3. Install Node.js.
4. Configure the application runtime.
5. Configure the web server.
6. Manage patches and infrastructure maintenance.
7. Deploy the application.

With PaaS, much of this infrastructure and platform setup is already managed.

The developer provides the application code and deployment configuration.

The PaaS platform provides the managed environment required to run it.

For example:

Your developer writes a Node.js application and deploys it to Azure App Service.

The platform handles much of the application hosting infrastructure, operating system management, runtime hosting and platform maintenance.

Your developer can concentrate on application development rather than server administration.

### What exactly are you renting?

You are renting access to a managed application platform.

This platform typically includes:

- Application hosting.
- Supported runtime environments.
- Application deployment facilities.
- Application configuration.
- Platform scaling capabilities.
- Platform monitoring and integration features.

The exact features depend on the PaaS product.


## 4.3 WHAT DOES THE CLOUD PROVIDER MANAGE?

A typical PaaS provider manages:

1. Physical data-centre infrastructure.
2. Physical servers.
3. Virtualization.
4. Networking infrastructure.
5. Operating systems.
6. Runtime environments.
7. Platform maintenance.
8. Much of the application hosting infrastructure.

Some platforms also provide:

- Automatic scaling.
- Deployment pipelines.
- Application monitoring.
- Load balancing.
- Managed integrations.

Not every PaaS product provides all these features.

The provider is responsible for maintaining the platform that allows your application to run.


## 4.4 WHAT DOES THE CUSTOMER MANAGE?

The customer generally manages:

1. Application source code.
2. Application logic.
3. Application configuration.
4. Application data.
5. Application-level access control.
6. Business rules.
7. Application testing.
8. Application-level security.

Example:

You develop a shopping backend.

Your responsibility includes:

- Creating product APIs.
- Building authentication logic.
- Processing customer orders.
- Fixing application bugs.
- Managing business logic.

The PaaS provider handles much of the underlying application platform management.


## 4.5 CUSTOMER CONTROL AND VENDOR DEPENDENCY

### Customer control: MODERATE

The customer controls:

- Application code.
- Business logic.
- Application configuration.
- Application data.
- Supported application settings.

However, the customer usually has less control over:

- Operating system internals.
- Underlying server configuration.
- Platform architecture.
- Runtime maintenance.
- Infrastructure-level operations.

For example:

On Azure App Service, you can deploy your application and configure supported settings, but you generally cannot administer the underlying host operating system like you would on your own virtual machine.

### Vendor dependency: HIGHER THAN IaaS, GENERALLY

Why?

Because your application depends on the provider's managed platform.

Consider:

You develop an application specifically using a provider's proprietary runtime features, deployment APIs or integrated services.

Moving that application to another provider may require code changes and architectural modifications.

However, vendor dependency varies significantly.

An application using standard Node.js, PostgreSQL and portable deployment practices may be easier to migrate than one deeply integrated with proprietary platform features.

### Dependency level:

You depend more on the provider's application platform.

You have less control over the underlying technology stack compared with IaaS.


## 4.6 COST STRUCTURE: CAPEX VS OPEX

### Traditional infrastructure

Your company would purchase servers, install operating systems, configure runtimes and maintain application hosting infrastructure.

This involves substantial upfront CAPEX and ongoing OPEX.

### PaaS infrastructure

You pay the provider for managed application hosting and associated platform capabilities.

Pricing may depend on:

- Application hosting plan.
- Computing capacity.
- Memory.
- Runtime or instance hours.
- Number of application instances.
- Storage.
- Network usage.
- Additional managed services.

This generally operates as OPEX.

### Financial advantages

1. Reduced infrastructure management costs.
2. Less need for dedicated server administration.
3. Faster application deployment.
4. Reduced operational workload.
5. Potentially better utilization through managed platform capabilities.

### Financial disadvantages

1. Managed platform services can be more expensive per unit of compute than basic infrastructure.
2. Costs can increase with application traffic.
3. Premium platform features may require additional charges.
4. Migration to another platform may involve additional costs.

IMPORTANT:

PaaS can reduce operational effort even when its direct service price is higher than an equivalent raw virtual machine.

You must compare total operating costs, not just the price of a server.


## 4.7 BENEFITS AND LIMITATIONS OF PaaS

### Benefits

1. Faster application development.
2. Less server administration.
3. Managed runtime environments.
4. Simplified application deployment.
5. Reduced infrastructure complexity.
6. Access to platform capabilities.
7. Development teams can focus on business logic.

### Limitations

1. Less control over operating systems.
2. Platform restrictions.
3. Dependence on supported runtimes.
4. Possible vendor lock-in.
5. Limited infrastructure customization.
6. Migration may require application modifications.
7. Less flexibility for applications requiring unusual server configurations.


## 4.8 REAL-WORLD BUSINESS EXAMPLE

### Online shopping company using PaaS

Your developers have developed an online shopping backend using Node.js.

You deploy it to Azure App Service.

The provider manages the application hosting platform.

Your developers focus on:

- Writing APIs.
- Developing shopping features.
- Processing orders.
- Integrating payment systems.
- Testing application functionality.

Your team does not need to manually maintain the underlying application hosting operating system.

WHY WOULD YOU CHOOSE PaaS?

Because your business wants to develop and deploy applications quickly without maintaining most of the underlying infrastructure.


# 5. SOFTWARE AS A SERVICE (SaaS)

## 5.1 DEFINITION

Software as a Service is a cloud computing model in which a cloud provider delivers a complete, ready-to-use software application to customers over a network.

The provider develops, hosts, maintains and updates the software.

Customers access the application through a web browser, mobile application or another supported interface.

In simple words:

Instead of building your own software or managing the infrastructure required to run it, you subscribe to an already-developed application and use it.

Examples:

- Gmail.
- Google Workspace.
- Microsoft 365.
- Salesforce.
- Slack.


## 5.2 WHAT SERVICE DOES SaaS ACTUALLY PROVIDE?

Let's use our online shopping company again.

Your business has:

- Developers.
- Finance employees.
- Marketing employees.
- Sales employees.
- Operations employees.

Your company needs:

- Email.
- Document editing.
- File sharing.
- Video meetings.
- Team communication.

You have two choices.

OPTION 1:

Build your own email and collaboration software.

You would need developers, infrastructure, databases, software maintenance and continuous updates.

OPTION 2:

Subscribe to Google Workspace.

Your employees can immediately use:

- Gmail.
- Google Drive.
- Google Docs.
- Google Sheets.
- Google Meet.

The software is already developed and maintained by Google.

Your business simply accesses and uses it.

### What exactly are you purchasing?

You are purchasing access to a complete software application.

You are generally not renting an individual virtual machine or managing an application runtime.

You consume the finished software service.

The provider handles the underlying infrastructure and application operations.


## 5.3 WHAT DOES THE CLOUD PROVIDER MANAGE?

In a typical SaaS arrangement, the provider manages:

1. Physical infrastructure.
2. Servers.
3. Storage.
4. Networking.
5. Operating systems.
6. Runtime environments.
7. Application software.
8. Application updates.
9. Software maintenance.
10. Application hosting infrastructure.

The provider is responsible for operating the application service.

For example:

Google manages Gmail's underlying infrastructure and software operations.

Your company does not need to maintain Gmail's servers.


## 5.4 WHAT DOES THE CUSTOMER MANAGE?

The customer generally manages:

1. User accounts.
2. User permissions.
3. Application settings.
4. Access policies.
5. Business data entered into the application.
6. Appropriate data protection and usage practices.
7. Subscription and licensing arrangements.

Example:

Your company subscribes to Google Workspace.

Your administrator:

- Creates employee accounts.
- Assigns permissions.
- Configures security policies.
- Manages access to shared documents.
- Controls employee subscriptions.

Google manages the actual software platform.


## 5.5 CUSTOMER CONTROL AND VENDOR DEPENDENCY

### Customer control: LOWEST OF THE THREE, GENERALLY

The customer can configure the software within the options offered by the provider.

However, the customer generally cannot control:

- Underlying operating systems.
- Application source code.
- Software architecture.
- Application update schedules.
- Backend infrastructure.
- Internal application deployment.

For example:

When using Gmail, you cannot independently modify Gmail's source code or decide how Google maintains its backend servers.

You can configure available settings, but you do not control the software itself.

### Vendor dependency: GENERALLY HIGHEST

Why?

Because you depend on the provider for the entire software service.

If the provider changes its pricing, product features or service availability, your business may be affected.

Migrating to another SaaS provider can also involve:

- Exporting data.
- Mapping data to another system.
- Reconfiguring workflows.
- Migrating user accounts.
- Training employees.
- Rebuilding integrations.

However, vendor lock-in depends on the product and the portability of its data.

For example:

Moving employee email from one provider to another may be relatively straightforward if supported migration tools are available.

Moving a complex CRM system with years of customized workflows and integrations can be considerably harder.

### Dependency level:

The provider controls almost the entire application technology stack.

The customer mainly controls how the application is used and configured.


## 5.6 COST STRUCTURE: CAPEX VS OPEX

### Traditional software ownership

Historically, businesses might purchase software licenses, physical infrastructure and supporting hardware.

They could also employ technical teams to maintain the software.

This could require substantial upfront investment and continuing operating expenses.

### SaaS model

Instead of building or maintaining the software, the company subscribes to the service.

Common pricing structures include:

- Monthly subscriptions.
- Annual subscriptions.
- Per-user pricing.
- Usage-based pricing.
- Tier-based pricing.

Example:

Your company subscribes to Google Workspace for 50 employees.

You pay according to the selected subscription plan and number of users.

This is generally treated as OPEX.

### Financial advantages

1. Very low infrastructure CAPEX.
2. No need to develop the software.
3. Reduced software maintenance costs.
4. Predictable subscription options.
5. Faster business adoption.
6. Less need for dedicated software infrastructure teams.

### Financial disadvantages

1. Recurring subscription expenses.
2. Costs increase as the number of users grows.
3. Dependence on subscription pricing.
4. Additional costs for premium features.
5. Potential data migration expenses.
6. Long-term subscriptions can become expensive.

IMPORTANT:

SaaS can be financially attractive because the company avoids developing and maintaining its own software.

However, recurring subscriptions must be evaluated over the long term.


## 5.7 BENEFITS AND LIMITATIONS OF SaaS

### Benefits

1. Ready-to-use applications.
2. Minimal infrastructure management.
3. Rapid adoption.
4. Provider-managed updates.
5. Access from different locations.
6. Reduced need for software development.
7. Subscription-based pricing options.

### Limitations

1. Limited customization.
2. High dependency on the provider.
3. Less control over application architecture.
4. Recurring subscription expenses.
5. Data portability concerns.
6. Dependence on provider availability.
7. Integration limitations in some products.


## 5.8 REAL-WORLD BUSINESS EXAMPLE

### Online shopping company using SaaS

Your shopping company needs email, file sharing and collaboration.

Instead of developing these applications, you subscribe to Google Workspace.

Employees use Gmail, Drive, Docs and Meet.

Google manages the software and underlying infrastructure.

Your company manages employees, accounts, permissions and business information.

WHY WOULD YOU CHOOSE SaaS?

Because the business needs an already-developed software solution rather than developing and maintaining its own application.


# 6. UNDERSTANDING THE SHARED RESPONSIBILITY MODEL

This is a fundamental cloud security concept.

The shared responsibility model explains how security and operational responsibilities are divided between the cloud provider and customer.

It is not correct to assume that using cloud means the cloud provider is responsible for all security.

The responsibilities change depending on the service model.

### Simplified responsibility comparison

| Component | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical infrastructure | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Runtime | Customer | Provider | Provider |
| Application | Customer | Customer | Provider |
| Application data | Customer | Customer | Shared responsibility |
| User access configuration | Customer | Customer | Customer |
| Physical data-centre security | Provider | Provider | Provider |

Note: This is a simplified comparison. Actual responsibilities depend on the particular service and provider contract. SaaS providers operate the application, but customers remain responsible for appropriate data governance, user access and secure usage.

### Why is this important?

Imagine your company uses AWS EC2.

AWS secures the physical infrastructure.

But if you leave your virtual machine exposed to unauthorized access because of a poor security configuration, that is your responsibility.

Now imagine using a SaaS CRM application.

The provider manages the application infrastructure, but your administrator still needs to configure user access correctly.

Cloud security is a shared responsibility, not something automatically transferred entirely to the provider.


# 7. COMPLETE COMPARISON: IaaS VS PaaS VS SaaS

| Parameter | IaaS | PaaS | SaaS |
|---|---|---|---|
| Full form | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Service provided | Virtual infrastructure | Managed application platform | Complete software |
| Main customer activity | Manage infrastructure software and applications | Develop and deploy applications | Use software |
| Infrastructure control | High | Limited | Very limited |
| OS management | Customer | Provider | Provider |
| Runtime management | Customer | Provider | Provider |
| Application management | Customer | Customer | Provider |
| Hardware management | Provider | Provider | Provider |
| Customer technical responsibility | High | Moderate | Lower |
| Vendor dependency | Generally lower | Generally higher | Generally highest |
| Customization | High | Moderate | Limited |
| Infrastructure CAPEX | Generally low | Generally low | Generally low |
| Typical expenditure | Usage-based OPEX | Platform OPEX | Subscription/usage OPEX |
| Deployment speed | Depends on setup | Generally faster | Usually fastest to start |
| Technical expertise needed | High | Moderate | Lower |
| Example | AWS EC2 | Azure App Service | Google Workspace |

IMPORTANT:

The comparison of vendor dependency and technical responsibility is a general pattern, not an absolute rule.

For example, an IaaS customer using many proprietary cloud services may have more migration difficulty than a PaaS customer using portable application technologies.


# 8. VISUALIZING THE DIFFERENCE

Imagine three people want to operate a restaurant.

IaaS:

The provider gives you the building, electricity and basic infrastructure.

You arrange the kitchen, equipment, staff and operations.

PaaS:

The provider gives you a managed, equipped kitchen.

You bring your recipes, prepare food and operate your restaurant.

SaaS:

The provider gives you a fully operating restaurant service.

You simply order and consume the food.

This analogy is not technically exact, but it helps explain the increasing level of provider management.

### Technology stack comparison

IAAS:

APPLICATION          CUSTOMER
DATA                 CUSTOMER
RUNTIME              CUSTOMER
MIDDLEWARE           CUSTOMER
OPERATING SYSTEM     CUSTOMER
VIRTUALIZATION       PROVIDER
SERVER               PROVIDER
STORAGE              PROVIDER
NETWORKING           PROVIDER

PAAS:

APPLICATION          CUSTOMER
DATA                 CUSTOMER
RUNTIME              PROVIDER
MIDDLEWARE           PROVIDER
OPERATING SYSTEM     PROVIDER
VIRTUALIZATION       PROVIDER
SERVER               PROVIDER
STORAGE              PROVIDER
NETWORKING           PROVIDER

SAAS:

APPLICATION          PROVIDER
DATA                 SHARED RESPONSIBILITY
RUNTIME              PROVIDER
MIDDLEWARE           PROVIDER
OPERATING SYSTEM     PROVIDER
VIRTUALIZATION       PROVIDER
SERVER               PROVIDER
STORAGE              PROVIDER
NETWORKING           PROVIDER


# 9. PRACTICAL BUSINESS ARCHITECTURE

Let's imagine you are a Forward Deployed Engineer working with an online shopping business.

The business wants:

1. A custom shopping website.
2. A backend application.
3. A database.
4. Product image storage.
5. Employee collaboration software.
6. Automatic image processing.

A possible architecture:

CUSTOMERS
    |
    v
SHOPPING WEBSITE
    |
    v
APPLICATION HOSTING
    |
    v
DATABASE AND STORAGE
    |
    v
ORDER PROCESSING

Supporting services:

- IaaS: AWS EC2 for a custom backend server.
- Managed database: Amazon RDS.
- Object storage: Amazon S3.
- FaaS: AWS Lambda for image processing.
- SaaS: Google Workspace for employee collaboration.

Alternatively, you could host your backend using PaaS instead of managing an EC2 virtual machine.

This is an important architectural decision.

You must ask:

- Does the business need complete operating-system control?
- Does the team have infrastructure-management expertise?
- How quickly must the application be deployed?
- What are the security requirements?
- What is the expected workload?
- What is the total cost of ownership?
- How difficult would migration be?

The objective is not to choose the most technically complicated model.

The objective is to choose the model that best satisfies the business requirements.


# 10. ENGINEERING DECISION-MAKING

When should you choose each model?

### Choose IaaS when:

- You need greater control over operating systems.
- You need custom server configurations.
- You are migrating traditional applications.
- You have infrastructure-management expertise.
- You need flexibility over the software environment.

### Choose PaaS when:

- You want to focus on application development.
- You want less server administration.
- You need faster application deployment.
- Your application fits the provider's supported platform.
- You want managed hosting capabilities.

### Choose SaaS when:

- You need an existing software application.
- You do not want to develop the software yourself.
- You want minimal infrastructure responsibility.
- Your business requirements can be satisfied by the available product.
- You want subscription-based software access.


# 11. ENGINEERING KNOWLEDGE CHECK

Answer these questions without looking at the definitions.

1. Why does IaaS provide more control than PaaS?

2. If you use AWS EC2, who manages the Ubuntu operating system?

3. Why might a startup prefer PaaS instead of IaaS?

4. Why does SaaS generally involve greater vendor dependency?

5. Does SaaS eliminate all security responsibilities of the customer?

6. Does cloud computing always reduce business expenditure?

7. Which model would you choose if you need complete control over your operating system?

8. Which model would you choose if you want to use ready-made CRM software?

9. Why can PaaS be more expensive per unit of computing capacity but still reduce overall operational costs?

10. Explain the difference between CAPEX and OPEX using a real business example.

### Practical FDE challenge

A company approaches you with the following problem:

"We want to launch an online shopping platform. We have two developers, no dedicated DevOps engineer, a limited initial budget and uncertain customer traffic."

Design two possible solutions:

SOLUTION A:
Using IaaS.

SOLUTION B:
Using PaaS.

For both solutions explain:

- Infrastructure required.
- Provider responsibilities.
- Customer responsibilities.
- Development effort.
- Operational complexity.
- Security responsibilities.
- Cost considerations.
- Vendor dependency.
- Scalability.

Finally, recommend one architecture and justify your decision using the business requirements.

Do not select a model simply because it is easier.

Explain the engineering and business trade-offs.


# FINAL CONCLUSION

IaaS, PaaS and SaaS are not simply three different cloud products.

They represent three different levels of service abstraction and responsibility distribution.

IaaS gives customers virtual infrastructure and substantial control over the software environment.

PaaS gives customers a managed application platform so they can concentrate on developing and deploying software.

SaaS gives customers ready-to-use applications without requiring them to manage the underlying software infrastructure.

The fundamental engineering question is:

HOW MUCH CONTROL DOES THE BUSINESS NEED, HOW MUCH TECHNICAL RESPONSIBILITY CAN IT HANDLE, AND WHAT IS THE MOST COST-EFFECTIVE WAY TO DELIVER THE REQUIRED BUSINESS OUTCOME?

That is how a Forward Deployed Engineer should approach cloud service model selection.
