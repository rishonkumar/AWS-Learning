# Cloud Computing Models Simplified

This note explains the main cloud computing service models:

- IaaS: Infrastructure as a Service
- PaaS: Platform as a Service
- CaaS: Container as a Service
- FaaS: Function as a Service
- SaaS: Software as a Service

The big idea is the shared responsibility model: as we move from IaaS to SaaS, the cloud provider manages more of the stack, and we manage less.

## Quick Comparison

| Model | We Manage | Cloud Provider Manages | AWS Examples |
| --- | --- | --- | --- |
| IaaS | Application, data, runtime, middleware, OS setup/configuration | Physical servers, virtualization, networking, storage hardware | EC2 |
| PaaS | Application code, business logic, application data | Runtime, middleware, OS, infrastructure, scaling, load balancing | Elastic Beanstalk |
| CaaS | Container image, container configuration, resource limits, scaling rules | Container orchestration platform, VM/host layer, scheduling, load balancing | ECS, EKS |
| FaaS | Function code and trigger/event logic | Servers, runtime, scaling, infrastructure, availability, execution environment | Lambda |
| SaaS | Usage and configuration | Complete software and underlying infrastructure | Amazon WorkMail, Amazon QuickSight |

## Core Stack

A typical application stack has these layers:

1. Application
2. Data
3. Runtime
4. Middleware
5. Operating system
6. Virtualization
7. RAM
8. CPU
9. Storage
10. Networking

Examples:

- Application: Spring Boot code, such as an `app.jar`
- Data: MySQL, S3, and other application data stores
- Runtime: JVM for Java bytecode execution
- Middleware: Tomcat, request routing, HTTP handling, connection management
- OS: Ubuntu, Windows, Linux
- Virtualization: One physical server can run many virtual machines
- Storage: HDD/SSD persistent storage
- Networking: Routers, switches, cables, and related network resources

## IaaS: Infrastructure as a Service

In IaaS, the cloud provider manages the infrastructure, but we manage the software and application environment.

We are responsible for:

- Application
- Data
- Runtime
- Middleware
- Operating system setup and configuration

The cloud provider manages:

- Virtualization
- Physical servers
- RAM and CPU hardware
- Storage hardware
- Networking infrastructure

AWS example: EC2.

After launching an EC2 instance, we usually still need to:

- Install Ubuntu or another OS image
- Install Java
- Install MySQL or another database dependency
- Set up a load balancer
- Deploy the application
- Configure and maintain the environment

Because IaaS gives us more control, we can tune lower-level details like JVM settings and custom Tomcat configurations.

![IaaS shared responsibility](assets/iaas-shared-responsibility.png)

![IaaS EC2 example](assets/iaas-ec2-example.png)

![IaaS control example](assets/iaas-control.png)

## PaaS: Platform as a Service

In PaaS, we mainly focus on our application, business logic, and application data. The rest of the platform is managed by the cloud provider.

![PaaS definition](assets/paas-definition.png)

We are responsible for:

- Application code
- Business logic
- Application data

The cloud provider manages:

- Runtime
- Middleware
- Operating system
- Virtualization
- Servers
- Storage
- Networking
- Scaling and load balancing, depending on the service

AWS example: Elastic Beanstalk.

With Elastic Beanstalk, we can upload an application artifact such as `MyApp.jar`, and AWS creates/manages much of the environment for us:

- EC2 instances
- OS setup
- Java runtime
- Tomcat
- Load balancer
- Security
- Scaling

![PaaS shared responsibility](assets/paas-shared-responsibility.png)

![Elastic Beanstalk example](assets/paas-elastic-beanstalk-example.png)

![Elastic Beanstalk use cases](assets/elastic-beanstalk-use-cases.png)

## Why Containers Help

A common developer problem is:

> It works on my machine but not in production.

This happens because development and production environments can be different.

Example:

- Development uses Java 17
- Production uses Java 21

Other causes can include:

- Missing dependencies
- Different library versions
- Different environment variables
- Different file paths

A container packages the application together with the things it needs to run:

- Application
- Runtime
- Dependencies

![Container problem](assets/container-problem.png)

![Container contents](assets/container-contents.png)

## CaaS: Container as a Service

In CaaS, we provide a container to the cloud provider, and the provider runs and manages it for us.

Popular CaaS/container orchestration technologies:

- Kubernetes
- Amazon EKS
- Amazon ECS

We are responsible for:

- Providing the container image
- Container configuration
- How many containers are needed
- CPU and RAM limits
- Scaling rules

The CaaS provider is responsible for:

- Which VM/host should run the container
- Restarting failed containers
- Scaling infrastructure
- Load balancing

![CaaS definition](assets/caas-definition.png)

![CaaS responsibilities](assets/caas-responsibilities.png)

## FaaS: Function as a Service

In FaaS, we write a function, and the platform executes it only when required.

AWS example: Lambda.

The provider manages:

- Servers
- Runtime
- Scaling
- Infrastructure
- Availability
- Execution environment

FaaS is event-driven. We use it when we have tasks that should run only when an event happens.

Example:

- A video conversion function converts uploaded videos from 4K to 1080p or 720p.
- When a video is uploaded to S3, the event triggers Lambda.
- Lambda runs the conversion function.
- After the conversion finishes, the function stops consuming compute resources.
- If 1000 videos are uploaded at once, AWS automatically scales function execution.

![FaaS definition](assets/faas-definition.png)

![FaaS event-driven example](assets/faas-event-driven-example.png)

## SaaS: Software as a Service

In SaaS, the complete software is managed by the provider. We only use and configure the software, and we pay for its usage.

We usually do not manage:

- Application servers
- Runtime
- Middleware
- OS
- Infrastructure
- Networking
- Storage

Examples:

- Gmail
- Amazon WorkMail
- Amazon QuickSight for business dashboards
- Online meeting/chat tools

![SaaS shared responsibility](assets/saas-shared-responsibility.png)

## AWS Budget Reminder

Even when using the AWS Free Tier, always create a budget.

Suggested setup:

1. Search for **Budget and Planning** in the AWS Console.
2. Open **Budgets**.
3. Use a template.
4. Choose **Zero spend budget**.
5. Add an email recipient for alerts.

![AWS zero spend budget](assets/aws-budget-zero-spend.png)

## Source

Original PDF:

[Cloud Computing Models Simplified (IaaS, PaaS, CaaS, FaaS, SaaS).pdf](./Cloud%20Computing%20Models%20Simplified%20%28IaaS%2C%20PaaS%2C%20CaaS%2C%20FaaS%2C%20SaaS%29.pdf)
