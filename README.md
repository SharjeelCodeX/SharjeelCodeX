<p align="center">
  <img src="assets/profile-banner.svg" alt="Sharjeel Faisal — Cloud Engineering, DevOps and Automation" width="100%" />
</p>

<h1 align="center">Sharjeel Faisal</h1>

<p align="center">
  <strong>Cloud & DevOps-Focused Developer</strong><br />
  Computer Science Undergraduate · Full-Stack Development Experience
</p>

<p align="center">
  Building practical software across cloud infrastructure, backend systems, automation and AI-powered applications.
</p>

<p align="center">
  <a href="https://github.com/SharjeelCodeX">GitHub Profile</a>
</p>

---

## About Me

I'm a Computer Science undergraduate and developer with hands-on full-stack development experience, now focusing my growth on **Cloud Engineering, DevOps and Cloud Security**.

- Completed a **six-month Full-Stack Development internship** at Jageer.com.
- Built projects spanning web applications, Android development and cloud-based document processing.
- Interested in reliable infrastructure, deployment automation, secure systems and practical AI integration.
- Expected to complete my BS Computer Science degree in **August 2027**.

## Technical Toolkit

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

**Backend & Application Development**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=222222)

**Cloud, DevOps & Data**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=222222)

## Featured Projects

### SmartDocsAI — Cloud-Based Document Processing

A document-processing system designed around an API-and-worker architecture.

- **API:** FastAPI receives document requests and stores source files in Amazon S3.
- **Queueing:** Amazon SQS passes processing jobs to a separate worker.
- **Processing:** The worker uses PDF text extraction and Tesseract OCR, followed by rule-based classification.
- **Containers & CI:** Docker Compose supports local services; GitHub Actions validates and builds container images and publishes them to GitHub Container Registry.

**Focus:** asynchronous processing, object storage, message queues, containerization and CI workflows.

```mermaid
flowchart LR
    A[Client] --> B[FastAPI]
    B --> C[(Amazon S3)]
    B --> D[Amazon SQS]
    D --> E[Dockerized Worker]
    E --> F[PDF Extraction / Tesseract OCR]
    F --> G[Rule-Based Classification]
```

### HomeFix — Home Services Booking App

An Android project exploring a service-booking experience that connects customers with home-service professionals.

- Customer, technician and administrator workflows.
- Kotlin and Jetpack Compose for Android development.
- Firebase for authentication/backend services, with Room for local persistence.
- Gemini-powered assistant integration is part of the ongoing development work.

**Focus:** mobile application architecture, role-based workflows and AI-assisted user experiences.

### ClientFlow — Client & Project Workflow

A Laravel and PostgreSQL CRM/workflow application concept for organizing day-to-day client work.

- Client and project organization.
- Deadline and task tracking.
- File and message workflows.
- Authentication and server-side validation.

**Focus:** backend application design, relational data and practical business workflows.

## Current Learning Focus

- AWS architecture, IAM and cloud security fundamentals.
- Linux administration and networking.
- Docker workflows, CI/CD and infrastructure as code with Terraform.
- Monitoring, reliability and secure cloud deployments.

## What I Like Building

Practical tools that reduce manual work, make systems more reliable and solve clear user problems — especially where **cloud infrastructure, automation and AI** can create measurable value.

## Connect

- **GitHub:** [github.com/SharjeelCodeX](https://github.com/SharjeelCodeX)

I'm open to connecting with developers and teams working on cloud, DevOps, backend engineering and useful automation projects.

---

<p align="center">
  <sub>Build thoughtfully · Automate wisely · Keep learning</sub>
</p>
