<h1 align="center">☁️ AWS Learning Journey – Day 01</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Day-01-orange?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Day 01"/>
  <img src="https://img.shields.io/badge/Topic-Virtualization%20%26%20SDLC-blue?style=for-the-badge" alt="Topic"/>
  <img src="https://img.shields.io/badge/Status-Done-brightgreen?style=for-the-badge" alt="Status"/>
</p>

---

## 📌 Topics Covered

| # | Topic |
|---|-------|
| 1 | [🖥️ Virtualization](#virtualization) |
| 2 | [🧩 Hypervisor and Its Types](#hypervisor) |
| 3 | [🔄 Software Development Life Cycle (SDLC)](#sdlc) |
| 4 | [🚚 Software Delivery Life Cycle](#delivery) |
| 5 | [⚖️ Difference Between SDLC and Software Delivery Life Cycle](#difference) |
| 6 | [🎯 Interview Questions and Answers](#interview) |
| 7 | [⚡ Quick Revision](#revision) |

---

<a id="virtualization"></a>
# 🖥️ 1. Virtualization

## 🔹 What is Virtualization?

Virtualization is a technology that allows us to create multiple virtual machines (VMs) on a single physical computer.

> **In simple words:** virtualization means using one physical computer to run multiple virtual computers.

Each virtual machine can run its own operating system and applications independently.

## 🏠 Real-World Example

Imagine you have one large house with four separate rooms.

Each room has its own furniture and can be used independently, but all rooms are inside the same house.

Similarly:

| Real World | Virtualization |
|------------|----------------|
| 🏠 House | Physical Server |
| 🚪 Rooms | Virtual Machines |
| 🛋️ Furniture / setup inside each room | Operating Systems |

> 💡 One physical server can run multiple virtual machines.

## ❓ Why Do We Need Virtualization?

Before virtualization, companies often used one physical server for one application.

For example:

- Server 1 – Website
- Server 2 – Database
- Server 3 – Email System

This created some problems:

1. 💸 **High Cost** – Companies needed to purchase many physical servers.
2. 🗑️ **Resource Wastage** – A server might use only 20% of its CPU and RAM.
3. 🏢 **More Space** – Multiple physical servers required more data center space.
4. ⚡ **High Electricity Cost** – Every physical server consumed electricity.
5. 🛠️ **Difficult Management** – Maintaining multiple physical servers was difficult.

## ✅ How Virtualization Solves These Problems

Virtualization allows multiple virtual machines to run on one physical server.

For example, instead of buying three physical servers, a company can use one powerful physical server and create three virtual machines.

**Benefits:**

- ✔️ Reduces hardware costs.
- ✔️ Better utilization of CPU and RAM.
- ✔️ Saves physical space.
- ✔️ Reduces power consumption.
- ✔️ Easy to create and manage virtual machines.
- ✔️ Provides isolation between virtual machines.

## ⚙️ How Does Virtualization Work?

A physical server has hardware resources such as:

| Resource | Purpose |
|----------|---------|
| 🧠 **CPU** | Processes instructions. |
| 🧮 **RAM** | Temporarily stores running data. |
| 💾 **Storage** | Stores files and operating systems. |
| 🌐 **Network** | Provides network connectivity. |

A software layer called a **Hypervisor** manages these physical resources and distributes them among virtual machines.

## 🗺️ Virtualization Architecture Diagram

```mermaid
flowchart TD
    subgraph HW["🖥️ Physical Server"]
        CPU["🧠 CPU"]
        RAM["🧮 RAM"]
        STO["💾 Storage"]
        NET["🌐 Network"]
    end
    HV{{"⚙️ Hypervisor"}}
    CPU --> HV
    RAM --> HV
    STO --> HV
    NET --> HV
    HV --> VM1["<b>VM 1</b><br/>🐧 Linux<br/>📱 App"]
    HV --> VM2["<b>VM 2</b><br/>🪟 Windows<br/>📱 App"]
    HV --> VM3["<b>VM 3</b><br/>🐧 Linux<br/>📱 App"]

    classDef hw fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef hyp fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef vm fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class CPU,RAM,STO,NET hw
    class HV hyp
    class VM1,VM2,VM3 vm
    style HW fill:#f5faff,stroke:#1976d2,stroke-width:2px,stroke-dasharray:5 5,color:#0d47a1
```

## 🪜 Step-by-Step Working

1. First, we have one physical server with CPU, RAM and storage.
2. We install a Hypervisor on the physical server (or on a host operating system, depending on its type).
3. The Hypervisor creates virtual machines.
4. We assign CPU, RAM and storage to each VM.
5. We install an operating system inside each VM.
6. We install and run applications inside those VMs.

> ✅ Now multiple virtual machines can work independently on one physical server.

## 🧱 Types of Virtualization

There are different types of virtualization:

### 1️⃣ Server Virtualization

Server virtualization allows us to create multiple virtual servers on one physical server.

**Example:** One physical server runs:

- VM 1 – Web Server
- VM 2 – Database Server
- VM 3 – Application Server

**Use:** Companies can run multiple workloads without purchasing separate physical servers.

### 2️⃣ Desktop Virtualization

Desktop virtualization allows users to access a virtual desktop hosted on a central server.

**Example:** An employee can access their company desktop from another computer using a virtual desktop solution.

**Use:** Useful for remote employees and centralized desktop management.

### 3️⃣ Storage Virtualization

Storage virtualization combines multiple physical storage devices into one logical storage system.

**Example:** A company has five different storage devices. Virtualization allows them to manage them as one logical storage pool.

**Use:** Easier storage management and resource allocation.

### 4️⃣ Network Virtualization

Network virtualization creates logical networks using software instead of depending only on physical network hardware.

**Example:** A company can create separate virtual networks for its HR, Finance and IT departments.

> ☁️ **AWS Example:** Amazon VPC allows us to create an isolated virtual network in AWS.

### 5️⃣ Operating System Virtualization

Operating system virtualization allows multiple isolated environments (containers) to run on the same operating system kernel.

**Example:** Docker containers can run different applications on the same host operating system.

**Use:** Lightweight application deployment and isolation.

### 6️⃣ Application Virtualization

Application virtualization allows applications to run in an isolated environment without a traditional full installation on the user's computer.

**Example:** An application can be delivered to users through a centralized application virtualization solution.

---

<a id="hypervisor"></a>
# 🧩 2. Hypervisor

## 🔹 What is a Hypervisor?

A Hypervisor is software or a virtualization layer that creates, runs and manages virtual machines.

It distributes the physical hardware resources (CPU, RAM and storage) among multiple virtual machines.

> **In simple words:** A Hypervisor acts as a manager between physical hardware and virtual machines.

## ❓ Why Do We Need a Hypervisor?

Suppose a company has one powerful physical server.

The company wants to run:

- One Linux server.
- One Windows server.
- One database server.

But how can one physical server run multiple independent operating systems?

> 💡 A Hypervisor makes this possible. It creates and manages multiple virtual machines and allocates hardware resources to them.

## ⚙️ How Does a Hypervisor Work?

1. The Hypervisor gets access to the physical hardware resources.
2. It creates virtual machines.
3. It allocates CPU, RAM and storage to each VM.
4. Each VM runs its own operating system.
5. The Hypervisor manages resource allocation and isolation.

## 🗺️ Hypervisor Diagram

```mermaid
flowchart TD
    HW["🔧 <b>Physical Hardware</b><br/>CPU | RAM | Storage"] --> HV{{"⚙️ <b>Hypervisor</b>"}}
    HV --> VM1["<b>VM 1</b><br/>🐧 Linux<br/>Apps"]
    HV --> VM2["<b>VM 2</b><br/>🪟 Windows<br/>Apps"]

    classDef hw fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef hyp fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef vm fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class HW hw
    class HV hyp
    class VM1,VM2 vm
```

## 🧬 Types of Hypervisor

There are two main types of Hypervisors:

1. **Type 1** – Bare Metal Hypervisor
2. **Type 2** – Hosted Hypervisor

---

## 🥇 1. Type 1 Hypervisor (Bare Metal)

A Type 1 Hypervisor runs directly on the physical hardware without requiring a general-purpose host operating system underneath it.

### 🗺️ Diagram

```mermaid
flowchart BT
    HW["🔧 <b>Physical Hardware</b>"] --> HV["⚙️ <b>Type 1 Hypervisor</b><br/>(runs directly on hardware)"]
    HV --> VM1["<b>Virtual Machine 1</b><br/>🐧 Linux OS<br/>Applications"]
    HV --> VM2["<b>Virtual Machine 2</b><br/>🪟 Windows OS<br/>Applications"]

    classDef hw fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef hyp fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef vm fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class HW hw
    class HV hyp
    class VM1,VM2 vm
```

### ⚙️ How Does It Work?

1. First, we have physical hardware.
2. We install the Type 1 Hypervisor directly on the hardware.
3. It creates multiple virtual machines.
4. Each VM gets its own resources and operating system.
5. Multiple VMs run independently.

### 📦 Examples

- VMware ESXi
- Microsoft Hyper-V (bare-metal deployment)
- Xen

### 📍 Where Is It Used?

- Data Centers
- Enterprise Servers
- Cloud Infrastructure
- Large Organizations

### 🎯 Why Is It Used?

- Better performance for server workloads.
- Efficient resource management.
- Strong VM isolation.
- Suitable for large-scale virtualization.

> ☁️ **AWS Connection**
>
> AWS uses virtualization technologies to provide compute resources.
>
> For example, Amazon EC2 allows us to create virtual servers in AWS.
>
> AWS uses technologies including the Nitro System to provide virtualization and hardware offloading for many EC2 instances.

---

## 🥈 2. Type 2 Hypervisor (Hosted)

A Type 2 Hypervisor runs as an application on top of an existing operating system.

### 🗺️ Diagram

```mermaid
flowchart BT
    HW["🔧 <b>Physical Hardware</b>"] --> OS["💻 <b>Host OS</b><br/>Windows / Linux"]
    OS --> HV["⚙️ <b>Type 2 Hypervisor</b><br/>(runs as an application)"]
    HV --> VM1["<b>Virtual Machine 1</b><br/>🐧 Linux OS"]
    HV --> VM2["<b>Virtual Machine 2</b><br/>🪟 Windows OS"]

    classDef hw fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef os fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef hyp fill:#fff3e0,stroke:#f57c00,stroke-width:3px,color:#e65100
    classDef vm fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    class HW hw
    class OS os
    class HV hyp
    class VM1,VM2 vm
```

### ⚙️ How Does It Work?

1. First, we have a physical computer.
2. We install an operating system like Windows or Linux.
3. We install Type 2 Hypervisor software on that operating system.
4. We create virtual machines using the Hypervisor.
5. Each VM runs its own operating system.

### 📦 Examples

- Oracle VirtualBox
- VMware Workstation
- VMware Fusion

### 📍 Where Is It Used?

- Personal Computers
- Learning and Practice
- Software Testing
- Development Environments

### 🎯 Why Is It Used?

- Easy to install and use.
- No need for a separate physical server.
- Useful for learning Linux and Windows.
- Developers can test different operating systems on one computer.

---

## ⚔️ Difference Between Type 1 and Type 2 Hypervisor

| Feature | 🥇 Type 1 | 🥈 Type 2 |
|---------|-----------|-----------|
| Also called | Bare Metal | Hosted |
| Installation | Directly on hardware | On Host OS |
| Host OS required | No separate general-purpose host OS | Yes |
| Performance | Generally higher | Has additional host OS overhead |
| Usage | Data Centers | Personal Computers |
| Example | VMware ESXi | VirtualBox |

## ☁️ Which Hypervisor Is Used in Cloud Computing?

Type 1 / bare-metal virtualization is commonly used in cloud infrastructure because it is designed for server environments and efficient resource management.

However, modern cloud platforms can also use specialized virtualization technologies.

> [!IMPORTANT]
> **Remember:**
> - **Type 1** = Hypervisor directly on hardware.
> - **Type 2** = Hypervisor on an existing operating system.

---

<a id="sdlc"></a>
# 🔄 3. Software Development Life Cycle (SDLC)

## 🔹 What is SDLC?

SDLC stands for **Software Development Life Cycle**.

It is a step-by-step process used to develop software in a planned and organized way.

> **In simple words:** SDLC explains how software is planned, designed, developed, tested and maintained.

## 🍔 Real-World Example

Imagine we want to build a **Food Delivery Application like Swiggy**.

Before developing the application, we need to understand what customers want.

We follow different steps to build the application properly.

## ❓ Why Do We Need SDLC?

Without SDLC:

- ❌ Requirements may not be clear.
- ❌ Development can become confusing.
- ❌ Bugs may increase.
- ❌ Project cost may increase.
- ❌ Delivery may be delayed.
- ❌ Software quality may decrease.

> ✅ SDLC helps teams build software systematically and improve its quality.

## 🪜 Phases of SDLC

There are generally six main phases:

### 1️⃣ Requirement Analysis

In this phase, we understand what the customer needs.

**Example:** For a Food Delivery App:

- User registration.
- Restaurant listing.
- Food ordering.
- Online payment.
- Order tracking.

### 2️⃣ Planning

The team decides:

- Project timeline.
- Budget.
- Required resources.
- Team members.
- Technology to use.

**Example:** Deciding how many developers are required and how long the application will take to build.

### 3️⃣ Design

In this phase, developers and architects decide how the software will look and work.

**Example:**

- Application design.
- Database design.
- System architecture.
- User interface design.

### 4️⃣ Development (Coding)

Developers write the actual code.

**Example:** Developers create:

- Login functionality.
- Restaurant listing.
- Shopping cart.
- Payment functionality.

### 5️⃣ Testing

The testing team checks whether the application works correctly.

**Example:**

- Does login work?
- Is payment successful?
- Does order tracking work?
- Are there any bugs?

If bugs are found, developers fix them.

### 6️⃣ Deployment and Maintenance

**Deployment** means making the software available to users.

**Maintenance** means fixing issues, updating features and improving the application after release.

**Example:** The Food Delivery App is released for customers. Later, the company fixes bugs and adds new features.

## 🗺️ SDLC Diagram

```mermaid
flowchart TD
    A(["📋 <b>Requirement Analysis</b>"]) --> B(["🗓️ <b>Planning</b>"])
    B --> C(["🎨 <b>Design</b>"])
    C --> D(["👨‍💻 <b>Development</b>"])
    D --> E(["🧪 <b>Testing</b>"])
    E --> F(["🚀 <b>Deployment</b>"])
    F --> G(["🔧 <b>Maintenance</b>"])
    G --> H(["✨ <b>Improvements</b>"])

    classDef c1 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef c2 fill:#e0f7fa,stroke:#0097a7,stroke-width:2px,color:#006064
    classDef c3 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    classDef c4 fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#e65100
    classDef c5 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#bf360c
    classDef c6 fill:#fce4ec,stroke:#d81b60,stroke-width:2px,color:#880e4f
    classDef c7 fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef c8 fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    class A c1
    class B c2
    class C c3
    class D c4
    class E c5
    class F c6
    class G c7
    class H c8
```

## 📚 Popular SDLC Models

Different teams use different approaches to follow SDLC.

| # | Model | Description |
|---|-------|-------------|
| 1 | 💧 **Waterfall Model** | Each phase is completed in sequence. |
| 2 | 🔁 **Agile Model** | Software is developed in small iterations with regular feedback. |
| 3 | 🌀 **Spiral Model** | Development happens in repeated cycles with a focus on risk analysis. |
| 4 | ✅ **V-Model** | Each development phase has a corresponding testing phase. |

## ☁️ Why Is SDLC Important in Cloud Computing?

Before deploying an application on AWS, software must be planned, developed and tested.

**Example:** A developer builds a web application and tests it. After that, the application can be deployed on AWS EC2 or another suitable AWS service.

---

<a id="delivery"></a>
# 🚚 4. Software Delivery Life Cycle

## 🔹 What is Software Delivery Life Cycle?

Software Delivery Life Cycle describes the complete process of delivering software changes to users.

It focuses on moving software changes from development to production and making them available reliably.

> **In simple words:** SDLC focuses on building software, while Software Delivery Life Cycle focuses on delivering software changes to users.

## 🍔 Real-World Example

Imagine developers build a new feature for a Food Delivery App.

The feature is ready, but before customers can use it, the team needs to:

1. Store the code in GitHub.
2. Build the application.
3. Run automated tests.
4. Package the application.
5. Deploy it to a server.
6. Monitor the application after deployment.

> 💡 This complete process is part of software delivery.

## ❓ Why Do We Need Software Delivery Life Cycle?

- ⚡ Faster software releases.
- 🐞 Fewer deployment errors.
- 🤖 Automated testing.
- 🔒 Consistent deployments.
- 🛡️ Better software reliability.
- 🔧 Faster bug fixes and updates.

## ⚙️ How Does Software Delivery Work?

### Main Steps

| Step | Stage | What Happens |
|------|-------|--------------|
| 1 | 👨‍💻 **Code** | Developers write or update code. |
| 2 | 🗂️ **Version Control** | Code is stored and tracked using Git/GitHub. |
| 3 | 🏗️ **Build** | Source code is converted into a deployable package. |
| 4 | 🧪 **Test** | Automated tests check the application. |
| 5 | 📦 **Release** | The application version is prepared for release. |
| 6 | 🚀 **Deploy** | The application is deployed to production. |
| 7 | 📊 **Monitor** | The team monitors application performance and errors. |

## 🗺️ Software Delivery Diagram

```mermaid
flowchart TD
    A(["👨‍💻 <b>Developer Writes Code</b>"]) --> B(["🐙 <b>Git / GitHub</b>"])
    B --> C(["🏗️ <b>Build</b>"])
    C --> D(["🧪 <b>Automated Testing</b>"])
    D --> E(["📦 <b>Release</b>"])
    E --> F(["🚀 <b>Deployment</b>"])
    F --> G(["📊 <b>Monitoring</b>"])
    G --> H(["💬 <b>Feedback / Updates</b>"])

    classDef c1 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
    classDef c2 fill:#e0f7fa,stroke:#0097a7,stroke-width:2px,color:#006064
    classDef c3 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    classDef c4 fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#e65100
    classDef c5 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#bf360c
    classDef c6 fill:#fce4ec,stroke:#d81b60,stroke-width:2px,color:#880e4f
    classDef c7 fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c
    classDef c8 fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    class A c1
    class B c2
    class C c3
    class D c4
    class E c5
    class F c6
    class G c7
    class H c8
```

## ☁️ AWS Example

Suppose a developer creates a website.

A possible AWS delivery workflow:

| Service | Role |
|---------|------|
| 🐙 **GitHub** | Stores application code. |
| 🏗️ **AWS CodeBuild** | Builds and tests the code. |
| 🔗 **AWS CodePipeline** | Automates the delivery workflow. |
| 🚀 **AWS CodeDeploy** | Helps automate application deployment. |
| 🖥️ **Amazon EC2** | Runs the deployed application. |
| 📈 **Amazon CloudWatch** | Monitors application performance and logs. |

> These services can work together to automate software delivery.

---

<a id="difference"></a>
# ⚖️ 5. Difference Between SDLC and Software Delivery Life Cycle

| SDLC | Software Delivery Life Cycle |
|------|------------------------------|
| Focuses on software development. | Focuses on delivering software changes. |
| Starts with requirements. | Often starts with code changes. |
| Includes design and coding. | Includes build, testing and deployment automation. |
| Ensures software is developed properly. | Ensures software reaches users reliably. |
| Example: Building a Food Delivery App. | Example: Releasing a new feature to users. |

> [!NOTE]
> **Important:** These two processes are closely connected and their activities can overlap. Software Delivery Life Cycle is not a universally standardized separate methodology; its exact meaning can vary between organizations.

---

<a id="interview"></a>
# 🎯 6. Interview Questions and Answers

**❓ Q1. What is Virtualization?**
> Virtualization is a technology that allows multiple virtual machines to run on a single physical server.

**❓ Q2. Why do we need Virtualization?**
> We need virtualization to reduce hardware costs, improve resource utilization and run multiple virtual machines on one physical server.

**❓ Q3. What is a Hypervisor?**
> A Hypervisor is a software layer that creates and manages virtual machines and allocates physical hardware resources to them.

**❓ Q4. What are the two types of Hypervisors?**
> Type 1 (Bare Metal) and Type 2 (Hosted).

**❓ Q5. What is the difference between Type 1 and Type 2 Hypervisors?**
> Type 1 runs directly on physical hardware, whereas Type 2 runs on an existing host operating system.

**❓ Q6. Which Hypervisor type is commonly used in cloud infrastructure?**
> Type 1 or bare-metal virtualization is commonly used in cloud infrastructure.

**❓ Q7. What is SDLC?**
> SDLC is a structured process used to plan, design, develop, test, deploy and maintain software.

**❓ Q8. What are the phases of SDLC?**
> Requirement Analysis, Planning, Design, Development, Testing, Deployment and Maintenance.

**❓ Q9. What is Software Delivery Life Cycle?**
> It is the process of taking software changes from development through build, testing and deployment to users.

**❓ Q10. What is the difference between SDLC and Software Delivery Life Cycle?**
> SDLC focuses on building software, while Software Delivery Life Cycle focuses on delivering software changes to users.

---

<a id="revision"></a>
# ⚡ 7. Quick Revision

| Concept | Remember |
|---------|----------|
| **Virtualization** | One physical server, multiple virtual machines |
| **Hypervisor** | Creates and manages VMs |
| **Type 1** | Runs directly on hardware |
| **Type 2** | Runs on Host OS |
| **Server Virtualization** | Multiple virtual servers |
| **Storage Virtualization** | Combines storage resources logically |
| **Network Virtualization** | Creates logical networks |
| **SDLC** | Process of developing software |
| **Software Delivery Life Cycle** | Process of delivering software changes |
| **GitHub** | Stores and tracks source code |
| **CloudWatch** | Monitors AWS resources and applications |

---

# 🏁 Day 01 – Learning Outcome

Today, I learned how virtualization allows multiple virtual machines to run on one physical server. I understood the role of a Hypervisor, its two main types (Type 1 and Type 2), and their real-world uses.

I also learned the Software Development Life Cycle and Software Delivery Life Cycle, including their phases, working processes and differences.

> [!TIP]
> **🔑 Key Learning:** Virtualization helps us use hardware resources efficiently, while SDLC and Software Delivery Life Cycle help teams develop and deliver software systematically.

---

<p align="center">
  ⭐ <b>Day 01 Completed</b> ⭐<br/>
  <i>Learning AWS, one day at a time. ☁️</i>
</p>
