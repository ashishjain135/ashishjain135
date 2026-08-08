# 👋 Hi, I'm Ashish Jain

### 🚀 DevOps Engineer | ☁️ Cloud Engineer | 💻 Software Engineer

<p align="center">
  <a href="https://github.com/ashishjain135">
    <img src="https://img.shields.io/badge/GitHub-ashishjain135-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/jnashish">
    <img src="https://img.shields.io/badge/LinkedIn-ashishjain-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:jn135ashish@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://leetcode.com/u/ashishjain135">
    <img src="https://img.shields.io/badge/LeetCode-300%2B_Problems-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
  </a>
</p>

---

## 🧑‍💻 About Me

I'm a **Computer Science Engineer** passionate about building reliable, automated, and scalable software infrastructure.

My primary focus is **Cloud & DevOps**, where I work with Azure, Terraform, Docker, Linux, and CI/CD pipelines to automate the journey from **code → build → test → container → deployment → production**.

I also enjoy working across the application stack, building REST APIs and full-stack applications with the **MERN stack**.

```text
☁️ Cloud        → Microsoft Azure
⚙️ Automation   → Terraform | Azure DevOps | GitHub Actions
🐳 Containers   → Docker | Azure Container Registry
🐧 OS           → Linux | Nginx
🚀 Development  → Node.js | Express.js | React.js
🗄️ Database     → MongoDB | MySQL
💻 Languages    → Java | JavaScript | SQL
🧠 DSA         → 300+ LeetCode Problems
```

---

## 🛠️ Tech Stack

### ☁️ Cloud & DevOps

<p>
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure_CLI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
</p>

### 💻 Development

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
</p>

### 🗄️ Databases & Tools

<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
</p>

---

# 🚀 Featured Projects

## ☁️ Production CI/CD Pipeline on Azure

**Azure DevOps • Docker • ACR • Azure App Service • Linux • Nginx**

> A production-style CI/CD workflow designed to automate application delivery from source code to Azure.

### What I built

* 🔄 Multi-stage **Azure DevOps CI/CD pipeline**
* 🐳 Dockerized Node.js application using a **multi-stage Dockerfile**
* 📦 Automated Docker image build and push to **Azure Container Registry**
* 🚀 Automated deployment to **Azure App Service**
* 🔀 Used **deployment slots** for zero-downtime releases
* ↩️ Implemented rollback using slot swap-back and image tagging
* ❤️ Added post-deployment **health checks**
* 🌐 Configured **Nginx reverse proxy** on Linux
* 🔐 Configured SSL termination for a secondary service
* 📚 Documented deployment and rollback procedures

### Deployment Flow

```text
Developer
    │
    ▼
   Git
    │
    ▼
Azure DevOps Pipeline
    │
    ├── Build
    ├── Test
    ├── Docker Build
    └── Push Image
            │
            ▼
    Azure Container Registry
            │
            ▼
      Azure App Service
            │
       Deployment Slot
            │
            ▼
      Health Check
            │
            ▼
      Production 🚀
```

---

## 🏗️ Infrastructure as Code with Terraform

**Terraform • Microsoft Azure • Azure CLI • Linux • Git**

> Infrastructure provisioning and environment management using Infrastructure as Code.

### What I built

* 🏗️ Provisioned Azure infrastructure using **Terraform**
* 🌐 Created Resource Groups, VNet, Subnets and NSGs
* 🖥️ Provisioned Linux VM infrastructure
* 🔒 Configured NSG rules for controlled inbound access
* 🌍 Configured Public IP
* ♻️ Created reusable Terraform modules
* 🔐 Integrated **Azure Key Vault** for sensitive configuration
* ☁️ Configured remote Terraform state using **Azure Storage**
* 📌 Used variables and outputs for reusable configurations
* 📝 Managed infrastructure changes through Git

### Infrastructure Flow

```text
Terraform
    │
    ├── Resource Group
    │
    ├── Virtual Network
    │      └── Subnet
    │
    ├── Network Security Group
    │
    ├── Public IP
    │
    └── Linux VM
            │
            ▼
       Application
```

---

## 🍽️ Meal Adda

**React • Node.js • Express • MongoDB • JWT • Cloudinary • Docker • Azure • Terraform**

A full-stack food application built using the MERN stack with cloud deployment and infrastructure automation.

### Highlights

* 🔐 JWT-based authentication
* 👤 Role-based access for customers and admins
* ⚙️ REST APIs using Node.js & Express
* 🗄️ MongoDB data modeling
* 🖼️ Cloudinary image management
* 🐳 Dockerized backend
* ☁️ Azure deployment
* 🏗️ Infrastructure provisioned using Terraform
* 🧩 MVC-based backend architecture

---

# ⚙️ DevOps Workflow

I enjoy automating repetitive deployment and infrastructure tasks.

```text
       ┌─────────────┐
       │   Developer │
       └──────┬──────┘
              │
              ▼
       ┌─────────────┐
       │     Git     │
       └──────┬──────┘
              │
              ▼
    ┌────────────────────┐
    │   CI/CD Pipeline   │
    │ Azure DevOps       │
    └─────────┬──────────┘
              │
       ┌──────┴──────┐
       ▼             ▼
     Build          Test
       │             │
       └──────┬──────┘
              ▼
        Docker Build
              │
              ▼
      Azure Container
          Registry
              │
              ▼
       Azure App Service
              │
              ▼
         Production 🚀
```

---

# 🧠 Problem Solving

### LeetCode

🏆 **300+ DSA Problems Solved**

I regularly practice Data Structures & Algorithms to strengthen problem-solving and programming fundamentals.

<p align="center">
  <a href="https://leetcode.com/u/ashishjain135">
    <img src="https://img.shields.io/badge/LeetCode-300%2B_Problems-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
  </a>
</p>

### Core CS

```text
✓ Data Structures & Algorithms
✓ Object-Oriented Programming
✓ DBMS
✓ Operating Systems
✓ Computer Networks
```

---

# 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ashishjain135&show_icons=true&hide_border=true&count_private=true" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashishjain135&layout=compact&hide_border=true" height="170"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ashishjain135&hide_border=true" />
</p>

---

# 🎯 What I'm Currently Learning

```text
☁️ Azure Cloud Architecture
🏗️ Azure Landing Zones
⚙️ Advanced Terraform & Infrastructure as Code
🔄 CI/CD & DevOps Best Practices
🐳 Containerization & Deployment
🔐 Cloud Security & Secret Management
🌐 Networking & Cloud Architecture
```

---

# 💡 My Engineering Mindset

> **"Automate what can be automated, document what cannot, and build systems that are easy to reproduce."**

I believe good engineering is not only about writing code —
it's about building systems that are **reliable, repeatable, secure and maintainable.**

---

# 📈 Career Goal

I'm looking for opportunities where I can contribute to **Cloud, DevOps, Infrastructure Automation, CI/CD and Software Engineering** while continuously improving my technical skills.

I'm especially interested in working on:

```text
☁️ Cloud Infrastructure
⚙️ DevOps Engineering
🏗️ Infrastructure as Code
🔄 CI/CD Automation
🐳 Containers & Kubernetes
🔐 Cloud Security
🚀 Scalable Application Deployment
```

---

# 🤝 Let's Connect

<p align="center">

<a href="https://www.linkedin.com/in/jnashish">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="mailto:jn135ashish@gmail.com">
<img src="https://img.shields.io/badge/Gmail-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<a href="https://github.com/ashishjain135">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://leetcode.com/u/ashishjain135">
<img src="https://img.shields.io/badge/LeetCode-Visit-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/>
</a>

</p>

---

<p align="center">

### ⭐ If you find my projects useful, consider giving them a star!

**Thanks for visiting my profile! 🚀**

</p>
