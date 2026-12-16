<h1 align="center">☁️ AWS Learning Journey – Day 02</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Day-02-orange?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Day 02"/>
  <img src="https://img.shields.io/badge/Topic-SSH%20%26%20Cloud%20Computing-blue?style=for-the-badge" alt="Topic"/>
  <img src="https://img.shields.io/badge/Status-Done-brightgreen?style=for-the-badge" alt="Status"/>
</p>

---

## 📌 Topics Covered

| # | Topic |
|---|-------|
| 1 | [🔐 SSH (Secure Shell)](#ssh) |
| 2 | [☁️ Cloud Computing](#cloud-computing) |
| 3 | [🌍 AWS Global Infrastructure](#global-infrastructure) |
| 4 | [🏢 Cloud Providers](#cloud-providers) |
| 5 | [🧱 Cloud Service Models (4 Models)](#service-models) |
| 6 | [⚖️ Difference Between IaaS, PaaS, SaaS and FaaS](#difference) |
| 7 | [🎯 Interview Questions and Answers](#interview) |
| 8 | [⚡ Quick Revision](#revision) |
| 9 | [🏁 Day 02 – Learning Outcome](#outcome) |

---

<a id="ssh"></a>
# 🔐 1. SSH (Secure Shell)

## 🔹 What is SSH?

SSH stands for **Secure Shell**.

SSH is a network protocol that allows us to securely connect to and control a remote computer or server over a network.

> **In simple words:** SSH allows us to access another computer from our computer and execute commands remotely.

## 🏙️ Real-World Example

Imagine you are sitting in **Pune**, but your office server is located in **Mumbai**.

You need to manage that server, but you cannot physically go to Mumbai.

Using SSH, you can connect to that server from Pune and manage it remotely.

> 💡 It is like controlling another computer using your own computer.

## ❓ Why Do We Need SSH?

Before SSH, older remote login methods such as **Telnet** were used.

However, Telnet sends information, including login credentials, without encryption.

This creates security risks.

**Problems without secure remote access:**

1. 🔓 Passwords can be exposed.
2. 🕵️ Data can be intercepted.
3. 🚫 Unauthorized users may access the server.
4. 🛠️ Managing remote servers becomes difficult.

## ✅ How Does SSH Solve These Problems?

SSH provides an **encrypted connection** between two computers.

**Benefits:**

- ✔️ Secure remote access.
- ✔️ Encrypted communication.
- ✔️ Secure login using passwords or SSH keys.
- ✔️ Remote server management.
- ✔️ Execute commands without physically accessing the server.

## ⚙️ How Does SSH Work?

SSH uses a **client-server model**.

| Role | Meaning |
|------|---------|
| 💻 **SSH Client** | The computer from which we connect. |
| 🖥️ **SSH Server** | The remote computer we want to access. |

## 🗺️ SSH Working Diagram

```mermaid
flowchart TD
    A["💻 <b>Your Computer</b><br/>(SSH Client)"] -->|"🔒 SSH Connection (Encrypted)"| B["🖥️ <b>Remote Server</b><br/>(SSH Server)"]
    B --> C["⌨️ <b>Linux Terminal</b>"]
    C --> D["▶️ <b>Execute Commands</b>"]

    classDef client fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef server fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef step fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class A client
    class B server
    class C,D step
```

## 🪜 Step-by-Step Working

1. First, we have our local computer.
2. We open a terminal or command prompt.
3. We enter the SSH command with the server's IP address.
4. The SSH client contacts the remote SSH server.
5. The SSH connection is established securely.
6. We authenticate ourselves using a password or SSH key.
7. After successful authentication, we get access to the remote server.
8. Now we can execute commands remotely.

## 💻 SSH Command Example

```bash
ssh username@server-ip
```

**Example:**

```bash
ssh ubuntu@192.168.1.100
```

**Explanation:**

| Part | Meaning |
|------|---------|
| `ssh` | Connects using the SSH protocol. |
| `ubuntu` | Username of the remote server. |
| `192.168.1.100` | IP address of the remote server. |

## 🚪 SSH Port Number

SSH uses **port 22** by default.

A port is a communication endpoint used by network services.

**For example:**

| Service | Port |
|---------|------|
| SSH | **22** |
| HTTP | **80** |
| HTTPS | **443** |

## ☁️ SSH in AWS

In AWS, we use SSH to connect to **Linux-based EC2 instances**.

**Example:**

Suppose we create an Ubuntu EC2 instance in AWS.

We want to install software or manage files on that instance.

We can connect using SSH.

```bash
ssh -i my-key.pem ubuntu@EC2-PUBLIC-IP
```

**Explanation:**

| Part | Meaning |
|------|---------|
| `-i` | Specifies the private key file. |
| `my-key.pem` | Private key file. |
| `ubuntu` | Username for the Ubuntu instance. |
| `EC2-PUBLIC-IP` | Public IP address of the EC2 instance. |

**Important AWS requirements:**

- ✅ The EC2 instance must be running.
- ✅ Network connectivity must be available.
- ✅ The Security Group must allow SSH traffic on port 22 from an authorized source.
- ✅ The correct username and private key must be used.
- ✅ The private key must be protected.

> [!WARNING]
> **Security Best Practice:** Never expose SSH port 22 to everyone (`0.0.0.0/0`) unnecessarily. Prefer restricted access or AWS Systems Manager Session Manager when appropriate.

## ⚔️ SSH vs Telnet

| 🔐 SSH | 🔓 Telnet |
|--------|-----------|
| Secure protocol | Not secure by default |
| Encrypts communication | Sends data without encryption |
| Default port 22 | Default port 23 |
| Supports secure authentication | Credentials can be exposed |
| Used for secure remote access | Mostly replaced by secure alternatives |

## 📍 Where Is SSH Used?

- Remote Linux server management.
- Cloud server management.
- Application deployment.
- Running commands remotely.
- Troubleshooting servers.
- Managing AWS EC2 instances.

---

<a id="cloud-computing"></a>
# ☁️ 2. Cloud Computing

## 🔹 What is Cloud Computing?

Cloud computing is the delivery of computing services such as **servers, storage, databases, networking and software** over the internet.

Instead of buying and maintaining physical hardware, we can use computing resources from a cloud provider whenever we need them.

> **In simple words:** Cloud computing means using computing resources over the internet without owning and managing physical servers.

## 📁 Real-World Example

Think about **Google Drive**.

Suppose you want to store your photos and documents.

Without cloud storage, you may need to buy a hard disk or pen drive.

But with Google Drive:

1. You upload your files using the internet.
2. Google stores your files on its infrastructure.
3. You can access your files from anywhere.
4. You don't need to manage the physical storage devices.

> 💡 This is an example of cloud-based storage.

**Other examples:**

| Service | What it does |
|---------|--------------|
| 📧 **Gmail** | Email service. |
| 🎬 **Netflix** | Online video streaming. |
| 🖼️ **Google Photos** | Photo storage. |
| 📦 **Dropbox** | Cloud file storage. |

## ❓ Why Was Cloud Computing Needed?

### 🏚️ Before Cloud Computing

Earlier, companies had to purchase and maintain their own physical servers.

For example, suppose a company wanted to launch a website.

The company needed to:

1. Purchase physical servers.
2. Buy storage devices.
3. Arrange networking equipment.
4. Set up a server room.
5. Install operating systems.
6. Hire people to maintain the infrastructure.
7. Manage electricity, cooling and security.

This process was **expensive and time-consuming**.

### ⚠️ Problems Before Cloud Computing

1. 💸 **High Initial Cost** – Companies needed to purchase expensive hardware.
2. 🔧 **Maintenance** – Physical servers needed regular maintenance.
3. 📉 **Limited Resources** – Increasing server capacity required purchasing more hardware.
4. ⏳ **Time-Consuming** – Setting up new servers took time.
5. 🏢 **Space Requirement** – Companies needed physical space for servers.
6. ⚡ **Electricity Cost** – Servers required electricity and cooling.
7. 📈 **Scalability Problems** – Handling sudden increases in users was difficult.

## ✅ How Cloud Computing Solves These Problems

Cloud computing allows companies to **rent computing resources** from cloud providers.

For example:

Instead of purchasing a physical server, a company can launch an **Amazon EC2 instance**.

**Benefits:**

- ✔️ No need to purchase physical servers.
- ✔️ Pay for the resources you use.
- ✔️ Create servers quickly.
- ✔️ Increase or decrease resources when needed.
- ✔️ Access services from different locations.
- ✔️ Cloud providers manage the underlying infrastructure.

## ⚙️ How Does Cloud Computing Work?

### 🗺️ Cloud Computing Architecture Diagram

```mermaid
flowchart TD
    U["👥 <b>Users</b>"] --> I["🌐 <b>Internet</b>"]
    I --> CP["☁️ <b>Cloud Provider</b><br/>AWS"]
    CP --> C["⚙️ <b>Compute</b><br/>(EC2)"]
    CP --> S["🗄️ <b>Storage</b><br/>(S3)"]
    CP --> D["🛢️ <b>Database</b><br/>(RDS)"]
    C --> A["📱 <b>Applications</b>"]
    S --> A
    D --> A

    classDef user fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef net fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef cloud fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef svc fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    classDef app fill:#fce4ec,stroke:#d81b60,stroke-width:2px,color:#880e4f
    class U user
    class I net
    class CP cloud
    class C,S,D svc
    class A app
```

### 🪜 Step-by-Step Working

1. A user needs a computing resource.
2. The user connects to a cloud provider through the internet.
3. The user selects the required service.
4. The cloud provider provides the requested resource.
5. The user accesses and manages the resource.
6. The user pays according to the pricing model and usage.

For example, if you need a virtual server, you can create an EC2 instance using the **AWS Management Console**.

## 🧩 Types of Cloud Computing Deployment Models

Cloud computing has four commonly discussed deployment models.

### 1️⃣ Public Cloud

A public cloud is a cloud environment where computing resources are provided by a third-party cloud provider over the internet.

The infrastructure is shared among multiple customers, while their data and workloads are logically isolated.

**Example:** AWS, Microsoft Azure and Google Cloud.

**Use:**

- Startups.
- Websites.
- Mobile applications.
- Businesses that need scalable infrastructure.

### 2️⃣ Private Cloud

A private cloud is a cloud environment dedicated to a single organization.

The infrastructure is used by one organization and may be managed internally or by a third party.

**Example:** A large bank uses a private cloud environment to manage its internal applications and sensitive workloads.

**Use:**

- Organizations with strict security requirements.
- Financial institutions.
- Government organizations.

### 3️⃣ Hybrid Cloud

Hybrid cloud combines private cloud infrastructure with public cloud infrastructure.

**Example:** A bank stores sensitive customer information in its private cloud but uses AWS public cloud resources for some website workloads.

**Use:**

- Flexible resource management.
- Sensitive data management.
- Handling changing workloads.

### 4️⃣ Community Cloud

A community cloud is shared by multiple organizations that have common requirements, such as security, compliance or operational needs.

**Example:** Multiple government departments share a cloud environment designed for their common requirements.

**Use:**

- Government departments.
- Healthcare organizations.
- Research institutions.

## 🌟 Advantages of Cloud Computing

1. 💰 **Cost Saving** – No need to purchase expensive physical servers.
2. 📈 **Scalability** – Increase or decrease resources when needed.
3. 🌐 **Flexibility** – Access resources from anywhere with network connectivity.
4. 🟢 **High Availability** – Cloud services can be designed to remain available using redundant infrastructure.
5. 🛡️ **Security** – Providers offer security features and tools.
6. 💾 **Backup and Recovery** – Data backup and recovery solutions are available.
7. 🧾 **Pay-as-you-go** – Pay according to resource usage, depending on the service and pricing model.
8. 🚀 **Faster Deployment** – Resources can be created in minutes.

## 🛒 AWS Example

Suppose you want to host a website.

**Without cloud computing:** You need to purchase a physical server and manage it.

**With AWS:**

| Service | Role |
|---------|------|
| 🖥️ **EC2** | Runs your website. |
| 🗄️ **S3** | Stores images and files. |
| 🛢️ **RDS** | Manages the database. |
| 📈 **CloudWatch** | Monitors server performance. |

You can create these resources when required.

> [!IMPORTANT]
> **Quick Remember:** Cloud Computing = Renting IT resources over the internet instead of purchasing and maintaining all physical infrastructure yourself.

---

<a id="global-infrastructure"></a>
# 🌍 3. AWS Global Infrastructure

## 🔹 What is AWS Global Infrastructure?

AWS Global Infrastructure is the worldwide network of AWS data centers and networking locations.

It allows AWS to provide cloud services to customers across different geographical locations.

> **In simple words:** AWS has infrastructure in different parts of the world so that customers can run applications closer to their users.

## ❓ Why Does AWS Need Global Infrastructure?

Imagine a company in India has customers in:

- 🇮🇳 India
- 🇺🇸 USA
- 🇬🇧 UK
- 🇯🇵 Japan
- 🇦🇺 Australia

If the company hosts its application only in India, users who are far away may experience higher network latency.

> **Latency** means the time taken for data to travel between two points.

To improve performance, AWS provides infrastructure in different geographical locations.

## 🌟 Benefits of AWS Global Infrastructure

1. ⚡ **Low Latency** – Applications can be hosted closer to users.
2. 🟢 **High Availability** – Applications can use multiple Availability Zones.
3. 🛡️ **Fault Tolerance** – Workloads can be designed to continue working even if infrastructure fails.
4. 🔁 **Disaster Recovery** – Applications and data can be replicated across locations.
5. 🌐 **Global Reach** – Businesses can serve users worldwide.
6. 📈 **Scalability** – Applications can operate across different regions.

## 🧩 Main Components of AWS Global Infrastructure

The main components are:

1. AWS Regions
2. Availability Zones (AZs)
3. Edge Locations
4. Regional Edge Caches
5. AWS Local Zones

---

## 🌏 3.1 AWS Region

### 🔹 What is an AWS Region?

An AWS Region is a separate geographical area where AWS has its cloud infrastructure.

Each Region contains multiple Availability Zones.

**Examples:**

| Region | Code |
|--------|------|
| Asia Pacific (Mumbai) | `ap-south-1` |
| Asia Pacific (Hyderabad) | `ap-south-2` |
| US East (N. Virginia) | `us-east-1` |
| Europe (Ireland) | `eu-west-1` |

### 🏙️ Real-World Example

Imagine a company is based in India and most of its customers are in India.

The company can choose the **Mumbai Region** to host its application.

This can help reduce network latency for many Indian users compared with hosting the application far away.

### ❓ Why Do We Need Regions?

- To serve users in different geographical locations.
- To meet certain data residency requirements.
- To improve application performance.
- To support disaster recovery.
- To choose a suitable location for workloads.

> [!NOTE]
> **Important Point:** Each AWS Region is designed to be isolated from other Regions. A failure in one Region does not automatically mean another Region will fail. However, applications need appropriate architecture and replication to continue operating across Regions.

---

## 🏢 3.2 Availability Zone (AZ)

### 🔹 What is an Availability Zone?

An Availability Zone is one or more physically separate data centers within an AWS Region, with independent power, networking and connectivity.

Each Region has multiple Availability Zones.

### 🗺️ Diagram – Region and Availability Zones

```mermaid
flowchart TD
    R["🌏 <b>AWS REGION</b><br/>(Mumbai)"] --> AZ1["<b>AZ-1</b>"]
    R --> AZ2["<b>AZ-2</b>"]
    R --> AZ3["<b>AZ-3</b>"]
    AZ1 --> DC1["🏢 Data Center"]
    AZ2 --> DC2["🏢 Data Center"]
    AZ3 --> DC3["🏢 Data Center"]

    classDef region fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef az fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef dc fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class R region
    class AZ1,AZ2,AZ3 az
    class DC1,DC2,DC3 dc
```

### 🏙️ Real-World Example

Imagine a company has a website hosted in one data center.

If that data center experiences a power failure, the website may stop working.

To reduce this risk, the company can deploy its application across multiple Availability Zones.

If one AZ experiences a problem, the application can continue serving users through another healthy AZ, provided the architecture is configured for failover.

### ❓ Why Do We Need Availability Zones?

- High availability.
- Fault isolation.
- Reduces the impact of data center failures.
- Supports disaster recovery within a Region.
- Helps build reliable applications.

### ☁️ AWS Example

Suppose you launch EC2 instances:

- EC2 Instance 1 – Mumbai AZ 1
- EC2 Instance 2 – Mumbai AZ 2

If one Availability Zone experiences a failure, the other instance may continue running.

A **Load Balancer** can distribute traffic between healthy instances.

---

## ⚡ 3.3 Edge Locations

### 🔹 What is an Edge Location?

An Edge Location is an AWS site used to deliver content to users with lower latency.

AWS uses Edge Locations mainly with services such as **Amazon CloudFront**.

> **In simple words:** Edge Locations help deliver website content from a location closer to the user.

### 🏙️ Real-World Example

Imagine a website's main server is in Mumbai.

A user in London requests an image from that website.

Without content caching, the request may need to travel to the origin server in Mumbai.

With Amazon CloudFront, the image can be cached at an Edge Location closer to London.

The user can receive the cached content from that location.

### ❓ Why Do We Need Edge Locations?

- Faster content delivery.
- Reduced latency.
- Reduced load on origin servers.
- Better user experience.
- Global content distribution.

### ☁️ AWS Example

Amazon CloudFront is a **Content Delivery Network (CDN)** that uses AWS edge locations to deliver cached content.

---

## 🗂️ 3.4 Regional Edge Cache

### 🔹 What is a Regional Edge Cache?

A Regional Edge Cache is a larger caching layer between CloudFront Edge Locations and the origin server.

It helps store content that is not frequently requested at an individual Edge Location but may still be requested across a wider geographical area.

### ⚙️ How Does It Work?

1. A user requests website content.
2. CloudFront checks the nearest Edge Location.
3. If content is not available there, CloudFront can check the Regional Edge Cache.
4. If the content is available, it is delivered from the cache.
5. If it is not available, CloudFront retrieves it from the origin.

```mermaid
flowchart TD
    U["👤 <b>User</b><br/>requests content"] --> E["⚡ <b>Edge Location</b><br/>(nearest)"]
    E -->|"not available"| R["🗂️ <b>Regional Edge Cache</b>"]
    R -->|"not available"| O["🖥️ <b>Origin</b>"]
    E -.->|"available: deliver from cache"| U
    R -.->|"available: deliver from cache"| U

    classDef user fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef edge fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef cache fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef origin fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class U user
    class E edge
    class R cache
    class O origin
```

### ❓ Why Do We Need It?

- Improves content delivery efficiency.
- Reduces repeated requests to origin servers.
- Helps cache less frequently accessed content.

---

## 📍 3.5 AWS Local Zones

### 🔹 What is an AWS Local Zone?

An AWS Local Zone is an extension of an AWS Region that places selected AWS services closer to major population and industry centers.

It allows customers to run certain workloads closer to end users.

### 🎮 Real-World Example

Imagine a gaming company has users in a city far away from the nearest AWS Region.

The company needs very low latency for its gaming application.

It can use an AWS Local Zone, if available and suitable, to run supported workloads closer to those users.

### ❓ Why Do We Need Local Zones?

- Very low latency applications.
- Real-time gaming.
- Media production.
- Interactive applications.
- Workloads requiring local data processing.

---

## 🗺️ AWS Global Infrastructure – Complete Diagram

```mermaid
flowchart TD
    G["🌍 <b>AWS GLOBAL INFRASTRUCTURE</b>"] --> R1["🌏 <b>Region 1</b><br/>(Mumbai)"]
    G --> R2["🌏 <b>Region 2</b><br/>(Ireland)"]
    G --> R3["🌏 <b>Region 3</b><br/>(Virginia)"]
    R1 --> A11["AZ-1"]
    R1 --> A12["AZ-2"]
    R2 --> A21["AZ-1"]
    R2 --> A22["AZ-2"]
    R3 --> A31["AZ-1"]
    R3 --> A32["AZ-2"]
    R1 -.->|"extended by"| LZ["📍 <b>Local Zones</b>"]
    G --> EL["⚡ <b>Edge Locations</b>"]
    EL --> CF["🚀 <b>Content Delivery</b><br/>using CloudFront"]

    classDef root fill:#e3f2fd,stroke:#1976d2,stroke-width:3px,color:#0d47a1
    classDef region fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef az fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    classDef lz fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef edge fill:#fce4ec,stroke:#d81b60,stroke-width:2px,color:#880e4f
    class G root
    class R1,R2,R3 region
    class A11,A12,A21,A22,A31,A32 az
    class LZ lz
    class EL,CF edge
```

> [!NOTE]
> This is a conceptual diagram. Edge Locations are distributed independently across AWS's global network and are not all located inside one Region.

## ⚔️ Difference Between Region, AZ and Edge Location

| Feature | 🌏 Region | 🏢 Availability Zone | ⚡ Edge Location |
|---------|-----------|---------------------|-----------------|
| **Meaning** | Geographical area | Isolated infrastructure location within a Region | Content delivery location |
| **Main purpose** | Host cloud resources | High availability | Faster content delivery |
| **Example** | Mumbai | Mumbai AZ | CloudFront edge site |
| **AWS service connection** | EC2, S3, RDS | EC2, RDS | CloudFront |

> [!IMPORTANT]
> **Quick Remember:**
> - **Region** = Geographical area.
> - **Availability Zone** = Isolated infrastructure within a Region.
> - **Edge Location** = Delivers cached content closer to users.
> - **Regional Edge Cache** = Additional caching layer.
> - **Local Zone** = Selected AWS services closer to local users.

---

<a id="cloud-providers"></a>
# 🏢 4. Cloud Providers

## 🔹 What is a Cloud Provider?

A Cloud Provider is a company that provides computing services such as servers, storage, databases, networking and other IT resources over the internet.

> **In simple words:** A cloud provider gives us computing resources without requiring us to purchase and maintain all the physical infrastructure ourselves.

## ❓ Why Do We Need Cloud Providers?

Companies need IT infrastructure to run their applications.

But purchasing and maintaining physical infrastructure can be expensive.

Cloud providers solve this problem by offering computing resources on demand.

## ⚙️ How Does a Cloud Provider Work?

1. A customer selects a cloud service.
2. The cloud provider allocates the required resources.
3. The customer accesses the resources through the internet or private network.
4. The customer manages the services according to the service model.
5. The customer pays according to the applicable pricing model.

## 🌐 Major Cloud Providers

### 1️⃣ Amazon Web Services (AWS)

AWS is a cloud computing platform provided by Amazon.

**Popular AWS services:**

| Service | Purpose |
|---------|---------|
| **EC2** | Virtual servers. |
| **S3** | Object storage. |
| **RDS** | Managed relational databases. |
| **VPC** | Virtual networking. |
| **Lambda** | Serverless computing. |
| **IAM** | Identity and access management. |

**Example:** A company uses Amazon EC2 to host its website and Amazon S3 to store images.

### 2️⃣ Microsoft Azure

Microsoft Azure is a cloud computing platform provided by Microsoft.

**Popular Azure services:**

| Service | Purpose |
|---------|---------|
| **Azure Virtual Machines** | Virtual servers. |
| **Azure Blob Storage** | Object storage. |
| **Azure SQL Database** | Managed database. |
| **Azure Virtual Network** | Networking. |
| **Azure Functions** | Serverless computing. |

**Example:** A company uses Azure Virtual Machines to run its business application.

### 3️⃣ Google Cloud Platform (GCP)

Google Cloud Platform is a cloud computing platform provided by Google.

**Popular GCP services:**

| Service | Purpose |
|---------|---------|
| **Compute Engine** | Virtual machines. |
| **Cloud Storage** | Object storage. |
| **Cloud SQL** | Managed database. |
| **Google Kubernetes Engine (GKE)** | Kubernetes management. |
| **Cloud Functions** | Serverless computing. |

**Example:** A company uses Google Compute Engine to host its application.

## ⚖️ Comparison of Cloud Providers

| 🟠 AWS | 🔵 Microsoft Azure | 🔴 Google Cloud |
|--------|-------------------|----------------|
| Amazon EC2 | Azure Virtual Machines | Compute Engine |
| Amazon S3 | Azure Blob Storage | Cloud Storage |
| Amazon RDS | Azure SQL Database | Cloud SQL |
| AWS Lambda | Azure Functions | Cloud Functions |
| Amazon VPC | Azure Virtual Network | VPC Network |

## 🤔 Why Do Companies Choose Cloud Providers?

- Less physical infrastructure management.
- Flexible resources.
- Global infrastructure.
- Multiple cloud services.
- Security and monitoring tools.
- Faster application deployment.

> [!IMPORTANT]
> **Quick Remember:**
> - **AWS** = Amazon.
> - **Azure** = Microsoft.
> - **GCP** = Google.
>
> All three provide cloud computing services, but their service names and features can differ.

---

<a id="service-models"></a>
# 🧱 5. Cloud Service Models

## 🔹 What are Cloud Service Models?

Cloud Service Models describe the different levels of computing services provided by a cloud provider.

They explain what the cloud provider manages and what the customer manages.

There are three traditional main cloud service models:

1. **IaaS** – Infrastructure as a Service.
2. **PaaS** – Platform as a Service.
3. **SaaS** – Software as a Service.

> Serverless / **FaaS** (Function as a Service) is also commonly discussed as a fourth model in modern cloud learning.

## ❓ Why Do We Need Cloud Service Models?

Different companies have different requirements.

For example:

- Some companies want complete control over virtual servers.
- Some companies only want to develop applications without managing servers.
- Some companies simply want to use ready-made software.
- Some developers want to run small functions without managing servers.

Cloud service models help customers choose the right level of management and control.

---

## 🏗️ 5.1 IaaS – Infrastructure as a Service

### 🔹 What is IaaS?

IaaS stands for **Infrastructure as a Service**.

It provides basic computing infrastructure such as virtual machines, storage and networking over the internet.

The cloud provider manages the physical infrastructure, while the customer manages the operating system, applications and other software.

> **In simple words:** IaaS means renting virtual servers, storage and networking instead of buying physical hardware.

### 🍽️ Real-World Example

Imagine you want to open a restaurant.

You rent an **empty shop**.

The shop owner provides the building, but you manage:

- Furniture.
- Kitchen equipment.
- Employees.
- Food.
- Daily operations.

Similarly, in IaaS, the cloud provider gives you infrastructure, but you manage the operating system and applications.

### ⚙️ How Does IaaS Work?

1. A customer selects a virtual server.
2. The cloud provider provides the virtual machine.
3. The customer installs or selects an operating system.
4. The customer installs required software.
5. The customer runs applications on the server.

### ☁️ AWS Example

**Amazon EC2 (Elastic Compute Cloud).**

With EC2:

- AWS manages physical servers.
- AWS manages the underlying infrastructure.
- You manage the guest operating system and applications.
- You configure security and networking according to your requirements.

### 📍 Where Is IaaS Used?

- Website hosting.
- Application hosting.
- Development and testing.
- Running virtual machines.
- Custom server environments.

### 🌟 Advantages of IaaS

- More control over infrastructure.
- Flexible resource allocation.
- No need to purchase physical hardware.
- Easy to scale resources.
- Suitable for different workloads.

---

## 🛠️ 5.2 PaaS – Platform as a Service

### 🔹 What is PaaS?

PaaS stands for **Platform as a Service**.

It provides a ready-to-use platform for developing, testing and deploying applications.

The cloud provider manages the underlying infrastructure, operating system and runtime environment, while the customer focuses mainly on application code and data.

> **In simple words:** PaaS provides a ready-made environment where developers can build and run applications without managing the underlying servers and operating systems.

### 🍳 Real-World Example

Imagine you want to prepare food.

Instead of building a kitchen and purchasing all equipment, you get a **fully equipped kitchen**.

You only need to prepare the food.

Similarly, PaaS gives developers a ready-to-use application platform.

### ⚙️ How Does PaaS Work?

1. A developer selects a PaaS platform.
2. The platform provides the required development environment.
3. The developer writes application code.
4. The code is deployed to the platform.
5. The platform handles much of the infrastructure and runtime management.

### ☁️ AWS Example

**AWS Elastic Beanstalk.**

Elastic Beanstalk helps developers deploy and manage applications without manually managing much of the underlying infrastructure.

### 📍 Where Is PaaS Used?

- Web application development.
- Application deployment.
- Software testing.
- Development environments.
- Applications where developers want less infrastructure management.

### 🌟 Advantages of PaaS

- Faster development.
- Less server management.
- Ready-to-use development environment.
- Easier application deployment.
- Developers can focus on coding.

---

## 📧 5.3 SaaS – Software as a Service

### 🔹 What is SaaS?

SaaS stands for **Software as a Service**.

It provides ready-to-use software applications over the internet.

The cloud provider manages the application, infrastructure, operating system and maintenance.

The customer simply uses the software.

> **In simple words:** SaaS means using software through the internet without installing and managing the complete application infrastructure yourself.

### 📨 Real-World Example

Think about **Gmail**.

You don't need to:

- Buy a physical server.
- Install an email server.
- Manage its operating system.
- Maintain the email application.

You simply open Gmail and send or receive emails.

> 💡 This is SaaS.

### ⚙️ How Does SaaS Work?

1. A user opens a software application through a browser or app.
2. The user signs in.
3. The application runs using the provider's infrastructure.
4. The user performs required tasks.
5. The provider manages the application and its infrastructure.

### 📦 Examples of SaaS

| Software | What it does |
|----------|--------------|
| 📧 **Gmail** | Email service. |
| 📝 **Google Docs** | Online document editing. |
| 💼 **Microsoft 365** | Productivity software. |
| 🤝 **Salesforce** | Customer Relationship Management (CRM). |
| 🎥 **Zoom** | Video conferencing. |

### 📍 Where Is SaaS Used?

- Email services.
- Online meetings.
- Document editing.
- Customer management.
- Business applications.

### 🌟 Advantages of SaaS

- No need to manage servers.
- Easy access through the internet.
- No complex software installation in many cases.
- Provider manages updates.
- Accessible from different devices.

---

## ⚡ 5.4 FaaS – Function as a Service (Serverless)

### 🔹 What is FaaS?

FaaS stands for **Function as a Service**.

It allows developers to run individual functions or small pieces of code without managing servers directly.

> **In simple words:** FaaS means writing a small piece of code and allowing the cloud provider to run it when a specific event occurs.

### 🛍️ Real-World Example

Imagine an online shopping application.

Whenever a customer places an order, the system needs to send an order confirmation email.

Instead of running a separate server continuously just for this task, we can use a cloud function that runs when a new order is placed.

### ⚙️ How Does FaaS Work?

1. A developer writes a function.
2. The function is uploaded to the cloud provider.
3. An event or trigger occurs.
4. The cloud provider executes the function.
5. The function performs its task.
6. The execution ends.

### 🗺️ Working Diagram

```mermaid
flowchart TD
    A["⚡ <b>Event Occurs</b>"] --> B["🔔 <b>Cloud Trigger</b>"]
    B --> C["λ <b>FaaS Function</b>"]
    C --> D["▶️ <b>Execute Code</b>"]
    D --> E["✅ <b>Task Completed</b>"]

    classDef a fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef b fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef c fill:#f3e5f5,stroke:#8e24aa,stroke-width:3px,color:#4a148c
    classDef d fill:#e0f7fa,stroke:#0097a7,stroke-width:2px,color:#006064
    classDef e fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class A a
    class B b
    class C c
    class D d
    class E e
```

### ☁️ AWS Example

**AWS Lambda.**

**Example:**

A user uploads an image to an Amazon S3 bucket.

This upload event triggers an AWS Lambda function.

The Lambda function automatically resizes the image.

```mermaid
flowchart TD
    A["👤 <b>User Uploads Image</b>"] --> B["🗄️ <b>Amazon S3</b>"]
    B --> C["⚡ <b>Upload Event</b>"]
    C --> D["λ <b>AWS Lambda</b>"]
    D --> E["🖼️ <b>Resize the Image</b>"]
    E --> F["💾 <b>Save Processed Image</b>"]

    classDef a fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef s3 fill:#e8f5e9,stroke:#388e3c,stroke-width:3px,color:#1b5e20
    classDef ev fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef fn fill:#f3e5f5,stroke:#8e24aa,stroke-width:3px,color:#4a148c
    classDef step fill:#e0f7fa,stroke:#0097a7,stroke-width:2px,color:#006064
    classDef done fill:#fce4ec,stroke:#d81b60,stroke-width:2px,color:#880e4f
    class A a
    class B s3
    class C ev
    class D fn
    class E step
    class F done
```

### 📍 Where Is FaaS Used?

- Image processing.
- Automated tasks.
- Event-driven applications.
- Data processing.
- Backend operations.
- Scheduled tasks.

### 🌟 Advantages of FaaS

- No need to manage servers directly.
- Runs when triggered.
- Automatic scaling within service limits.
- Pay according to execution and resource usage.
- Useful for event-driven applications.

> [!IMPORTANT]
> **Serverless does not mean there are no servers.** It means the cloud provider manages the server infrastructure for you.

---

<a id="difference"></a>
# ⚖️ 6. Difference Between IaaS, PaaS, SaaS and FaaS

| Feature | 🏗️ IaaS | 🛠️ PaaS | 📧 SaaS | ⚡ FaaS |
|---------|---------|---------|---------|---------|
| **Full Form** | Infrastructure as a Service | Platform as a Service | Software as a Service | Function as a Service |
| **Provides** | Virtual infrastructure | Application platform | Ready-to-use software | Code execution |
| **Main User** | IT Admin / Developer | Developer | End User | Developer |
| **Server Management** | Customer manages OS and above | Provider manages servers and platform | Provider manages almost everything | Provider manages execution infrastructure |
| **Example** | Amazon EC2 | Elastic Beanstalk | Gmail | AWS Lambda |

## 🍔 Same Example – Food Delivery Application

Imagine we want to build a **Food Delivery Application**.

| Model | How we use it |
|-------|---------------|
| 🏗️ **IaaS** | We rent an EC2 virtual server and install the operating system, web server, database software and application. |
| 🛠️ **PaaS** | We use a managed application platform to deploy our food delivery application without managing the underlying server and operating system. |
| 📧 **SaaS** | We use an already-developed food delivery application as customers. |
| ⚡ **FaaS** | When a customer places an order, a Lambda function automatically sends an order confirmation or processes an event. |

## 🧮 Responsibility Comparison

| Component | 🏗️ IaaS | 🛠️ PaaS | 📧 SaaS | ⚡ FaaS |
|-----------|---------|---------|---------|---------|
| **Physical Hardware** | ☁️ Provider | ☁️ Provider | ☁️ Provider | ☁️ Provider |
| **Networking Infrastructure** | ☁️ Provider | ☁️ Provider | ☁️ Provider | ☁️ Provider |
| **Virtualization** | ☁️ Provider | ☁️ Provider | ☁️ Provider | ☁️ Provider |
| **Operating System** | 👤 Customer | ☁️ Provider | ☁️ Provider | ☁️ Provider |
| **Runtime** | 👤 Customer | ☁️ Provider | ☁️ Provider | ☁️ Provider |
| **Application Code** | 👤 Customer | 👤 Customer | ☁️ Provider | 👤 Customer |
| **Application Data** | 👤 Customer | 👤 Customer | 🤝 Shared responsibility | 👤 Customer |

> [!NOTE]
> This is a simplified responsibility model. Exact responsibilities vary by service and configuration. In SaaS, customers still manage their users, access settings and data usage.

## 🧠 Easy Way to Remember

| Model | Remember |
|-------|----------|
| 🏗️ **IaaS** | Rent Infrastructure. |
| 🛠️ **PaaS** | Get a Ready Platform. |
| 📧 **SaaS** | Use Ready Software. |
| ⚡ **FaaS** | Run a Function. |

---

<a id="interview"></a>
# 🎯 7. Interview Questions and Answers

## 🔐 SSH

**❓ Q1. What is SSH?**
> SSH stands for Secure Shell. It is a network protocol used to securely connect to and manage remote computers over a network.

**❓ Q2. Why do we use SSH?**
> We use SSH to securely access remote servers, execute commands and manage systems.

**❓ Q3. What is the default SSH port number?**
> The default SSH port number is 22.

**❓ Q4. How do you connect to an AWS EC2 Linux instance using SSH?**
> We use an SSH command with the private key, username and public IP address of the EC2 instance.

**❓ Q5. What is the difference between SSH and Telnet?**
> SSH encrypts communication, whereas Telnet does not encrypt communication by default.

## ☁️ Cloud Computing

**❓ Q6. What is Cloud Computing?**
> Cloud computing is the delivery of computing resources such as servers, storage and databases over the internet.

**❓ Q7. Why do we need Cloud Computing?**
> It reduces the need to purchase physical infrastructure, provides flexibility and allows businesses to scale resources when required.

**❓ Q8. What are the advantages of Cloud Computing?**
> Cost saving, scalability, flexibility, high availability, faster deployment and access to global infrastructure.

**❓ Q9. What are the four cloud deployment models?**
> Public Cloud, Private Cloud, Hybrid Cloud and Community Cloud.

## 🌍 AWS Global Infrastructure

**❓ Q10. What is AWS Global Infrastructure?**
> It is the worldwide network of AWS Regions, Availability Zones and Edge Locations used to provide cloud services.

**❓ Q11. What is an AWS Region?**
> An AWS Region is a geographical area where AWS operates its cloud infrastructure.

**❓ Q12. What is an Availability Zone?**
> An Availability Zone consists of one or more physically separate data centers within an AWS Region.

**❓ Q13. What is an Edge Location?**
> An Edge Location is an AWS site used to deliver content closer to users, mainly through Amazon CloudFront.

**❓ Q14. What is the difference between Region and Availability Zone?**
> A Region is a geographical area, whereas an Availability Zone is an isolated infrastructure location within that Region.

**❓ Q15. Why does AWS have multiple Availability Zones?**
> To help customers build highly available and fault-tolerant applications.

## 🏢 Cloud Providers

**❓ Q16. What is a Cloud Provider?**
> A cloud provider is a company that offers computing services such as servers, storage and databases over the internet.

**❓ Q17. Name three major cloud providers.**
> Amazon Web Services (AWS), Microsoft Azure and Google Cloud Platform (GCP).

## 🧱 Cloud Service Models

**❓ Q18. What is IaaS?**
> IaaS provides virtual infrastructure such as servers, storage and networking over the internet.

**❓ Q19. What is PaaS?**
> PaaS provides a ready-to-use platform for developing and deploying applications.

**❓ Q20. What is SaaS?**
> SaaS provides ready-to-use software applications over the internet.

**❓ Q21. What is FaaS?**
> FaaS allows developers to execute individual functions without directly managing servers.

**❓ Q22. What is the difference between IaaS and PaaS?**
> IaaS provides virtual infrastructure, while PaaS provides a ready application development and deployment platform.

**❓ Q23. Is Serverless the same as having no servers?**
> No. Servers are still used, but the cloud provider manages the underlying infrastructure.

---

<a id="revision"></a>
# ⚡ 8. Quick Revision

| Concept | Remember |
|---------|----------|
| **SSH** | Secure remote access |
| **SSH Port** | 22 |
| **Cloud Computing** | IT resources over the internet |
| **Public Cloud** | Shared provider infrastructure |
| **Private Cloud** | Dedicated to one organization |
| **Hybrid Cloud** | Public + Private Cloud |
| **Community Cloud** | Shared by organizations with common needs |
| **AWS Region** | Geographical area |
| **Availability Zone** | Isolated infrastructure within a Region |
| **Edge Location** | Delivers cached content closer to users |
| **Regional Edge Cache** | Additional caching layer |
| **Local Zone** | Selected AWS services closer to users |
| **AWS** | Amazon |
| **Azure** | Microsoft |
| **GCP** | Google |
| **IaaS** | Infrastructure as a Service |
| **PaaS** | Platform as a Service |
| **SaaS** | Software as a Service |
| **FaaS** | Function as a Service |
| **EC2** | Virtual Server |
| **S3** | Object Storage |
| **Lambda** | Serverless Function |
| **CloudFront** | Content Delivery Network |

---

<a id="outcome"></a>
# 🏁 9. Day 02 – Learning Outcome

Today, I learned about **SSH** and how it provides secure remote access to servers. I understood how SSH works, its default port number and how it is used to connect to AWS EC2 Linux instances.

I also learned the fundamentals of **Cloud Computing**, why it was needed, its advantages and deployment models.

I explored **AWS Global Infrastructure**, including Regions, Availability Zones, Edge Locations, Regional Edge Caches and Local Zones.

Additionally, I learned about major cloud providers such as **AWS, Microsoft Azure and Google Cloud Platform**.

Finally, I understood the four commonly discussed cloud service models: **IaaS, PaaS, SaaS and FaaS**, along with their working, examples and differences.

> [!TIP]
> **🔑 Key Learning:** Cloud Computing provides IT resources over the internet. AWS Global Infrastructure helps deliver cloud services worldwide, while cloud service models define how much infrastructure and software management is handled by the provider versus the customer.

---

<p align="center">
  <b>End of Day 02 🚀</b><br/>
  <i>Next Goal: Continue learning AWS fundamentals and understand how different AWS services work together in real-world applications.</i>
</p>
