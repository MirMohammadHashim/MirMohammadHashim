<h1 align="center">Mir Mohammad Hashim</h1>

<p align="center">
  <b>☁️ Fresher Cloud Engineer</b> · B.Tech CSE Graduate<br>
  <b>AWS</b> · <b>Terraform</b> · <b>GitHub Actions</b> · <b>Linux</b> · <b>Networking</b> · <b>SQL</b> · <b>Docker</b><br><br>
  I build cloud projects that are <b>secure</b>, <b>cost-aware</b> and <b>well documented</b>,<br>
  and I write down the trade-offs and the mistakes along the way.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mir-hashim-60a123311"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Mir%20Hashim-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://d1kug8wsb5v8mn.cloudfront.net"><img alt="Resume website" src="https://img.shields.io/badge/Live-Resume%20Website-2ea44f?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="AWS Solutions Architect Associate" src="https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate-FF9900">
  <img alt="AWS Cloud Practitioner" src="https://img.shields.io/badge/AWS-Cloud%20Practitioner-FF9900">
  <img alt="AWS AI Practitioner" src="https://img.shields.io/badge/AWS-AI%20Practitioner-FF9900">
</p>

---

## 👋 About me

I'm a **Computer Science graduate** (B.Tech, 2025), focused on **AWS**. I hold the **AWS Certified Solutions Architect - Associate**, **Cloud Practitioner** and **AI Practitioner** certifications, and I learn best by **building**.

I did a **6-month internship** as a **Cloud Support Engineer** at Bearstack, Srinagar. Since then I have built three AWS projects: a **three-tier app** (Credit Book), a **serverless API in Terraform** with CI and keyless deploys, and a **serverless resume website**, also in Terraform.

## ⚡ At a glance

| | |
|---|---|
| 🔐 **Security first** | Private databases, no SSH, no stored access keys (**OIDC**), **least-privilege IAM** |
| 💰 **Cost-aware** | Serverless designs that cost close to **$0** a month, and a cost breakdown for every project |
| 🧱 **Infrastructure as code** | Everything in **Terraform**, with **remote state** in S3 |
| 🔁 **Automation** | **GitHub Actions** checks every push, and deploys log in to AWS without passwords |
| 📝 **Documented** | Architecture diagrams, README files and logs of real problems and fixes |

## 🛠️ Tech stack

<p>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
</p>

| Area | Skills |
|---|---|
| **AWS, hands-on** | **VPC**, **EC2**, **EBS**, **RDS (MySQL)**, **IAM**, **Lambda**, **API Gateway**, **DynamoDB**, **S3**, **CloudFront**, **Systems Manager** (Session Manager, Parameter Store), **CloudWatch**, **SNS** |
| **AWS, also familiar with** | Aurora, Route 53 |
| **Infrastructure as code and CI/CD** | **Terraform** (remote state in S3), **GitHub Actions**, **OIDC** (keyless deploys) |
| **Operating systems and containers** | **Red Hat / Amazon Linux**, **Docker**, Bash (learning) |
| **Networking** | **VPC design**, subnets and routing, TCP/IP, security groups |
| **Databases and languages** | **SQL**, **MySQL**, **Python** (Flask, Lambda), JavaScript |
| **Tools and strengths** | **Git**, **GitHub**, troubleshooting, problem solving |

---

## 🚀 Projects

### 🏦 Credit Book

[![View Repository](https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github)](https://github.com/MirMohammadHashim/credit-book)

A **three-tier web app on AWS** (a digital *udhaar khata* for shopkeepers), built by hand to practise real cloud engineering.

[![Credit Book architecture](https://github.com/MirMohammadHashim/credit-book/raw/main/docs/social-preview.png)](https://github.com/MirMohammadHashim/credit-book)

| Area | What I built |
|---|---|
| **Network** | **VPC** with public and private subnets. **MySQL on RDS** has no public access and is reachable only from the backend's security group |
| **Security** | **No SSH** (Session Manager), secrets in **Parameter Store**, **least-privilege IAM** role, bcrypt passwords, parameterised SQL |
| **Operations** | **Dockerised** Flask API on **EC2**, **CloudWatch** logs and an alarm with email alerts, **cost-aware** design (about $0.035/hour) |
| **Documentation** | Architecture diagram, security notes, cost breakdown, deployment guide and a real troubleshooting log |

---

### ⚡ Serverless Credit Ledger API (Terraform)

[![View Repository](https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github)](https://github.com/MirMohammadHashim/terraform-aws-credit-ledger)

A **serverless API** built entirely with **Terraform**: **API Gateway**, Python **Lambda** and **DynamoDB**, with **remote state in S3**. **GitHub Actions** checks the code on every push, and a manual deploy workflow logs in to AWS with **OIDC**, so **no access keys are stored**.

```mermaid
flowchart LR
  C[Client] --> A[API Gateway]
  A --> L[Lambda Python]
  L --> D[(DynamoDB)]
  G[GitHub Actions] -->|OIDC, no keys| R[IAM role]
  R --> T[Terraform]
  T -->|builds| A
  T -->|state| S[(S3 state bucket)]
```

---

### 🌐 Serverless Resume Website (Terraform)

[![View Repository](https://img.shields.io/badge/GitHub-View%20Repository-181717?style=for-the-badge&logo=github)](https://github.com/MirMohammadHashim/cloud-resume-terraform)
[![Live Site](https://img.shields.io/badge/Live-Resume%20Website-2ea44f?style=for-the-badge)](https://d1kug8wsb5v8mn.cloudfront.net)

My resume as a website: a **private S3 bucket** served through **CloudFront** (Origin Access Control), plus a **visitor counter** on API Gateway, Lambda and DynamoDB. **All Terraform**, with a **CI check** on every push.

```mermaid
sequenceDiagram
  actor V as Visitor
  participant CF as CloudFront
  participant S3 as S3 bucket
  participant API as API Gateway
  participant L as Lambda
  participant D as DynamoDB

  V->>CF: Open the website
  CF->>S3: Get index.html
  S3-->>CF: The page
  CF-->>V: Page over HTTPS

  V->>API: GET /count
  API->>L: Run the function
  L->>D: Add 1 to the counter
  D-->>L: New number
  L-->>API: Count
  API-->>V: Show Visitors number
```

---

## 💼 Experience

**Cloud Support Engineer Intern**, Bearstack, Srinagar (Dec 2025 to May 2026)

## 🎓 Education

**B.Tech, Computer Science**, Islamic University of Science & Technology, Pulwama (2021 to 2025)

## 📜 Certifications

| Certification | Issuer | Issued |
|---|---|---|
| **AWS Certified Solutions Architect - Associate** | Amazon Web Services (AWS) | ADD MONTH YEAR |
| **AWS Certified Cloud Practitioner** | Amazon Web Services (AWS) | Aug 2026 |
| **AWS Certified AI Practitioner** | Amazon Web Services (AWS) | Jun 2026 |

## 🌱 Currently

- Building and documenting hands-on **AWS** projects with **Terraform** and **GitHub Actions**
- Practising **bash scripting** and **SQL** alongside the cloud work

## 📫 Connect

<p>
  <a href="https://www.linkedin.com/in/mir-hashim-60a123311"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect%20with%20me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:hashmmir51@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-hashmmir51%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://wa.me/91XXXXXXXXXX"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-Message%20me-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"></a>
</p>

I'm open to **cloud engineer** and **cloud support** roles. Feel free to reach out on LinkedIn, email or WhatsApp.
