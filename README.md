# CodeGuard – Automated Code Quality Analysis with Jenkins & SonarQube

An automated **Continuous Integration (CI)** static code analysis and **Quality Gate enforcement** pipeline built with **Jenkins**, **SonarQube Community Build**, **SonarScanner CLI**, and **PostgreSQL 16** across two **AWS EC2 (Ubuntu 24.04 LTS)** instances.

> **Key Requirement:** This project intentionally **does not use Maven**—there is no Maven installation, `pom.xml`, or Maven build stage. Source analysis runs directly with **SonarScanner CLI**.

---

## Architecture Overview

```text
GitHub Repository (sonarqube-jenkins-demo)
   │  app.js + sonar-project.properties + README.md
   ▼  (Git Checkout - main branch)
AWS EC2: Jenkins-Server (Port 8080 · Ubuntu 24.04 · Java 21)
   │  Declarative Pipeline + SonarScanner CLI
   ▼  (Analysis submission via VPC private IP on Port 9000)
AWS EC2: SonarQube-Server (Port 9000 · Ubuntu 24.04 · Java 21)
   │  SonarQube Community Build 26.12.0.136340 + PostgreSQL 16 (Port 5432)
   ▼  (Webhook POST -> /sonarqube-webhook/)
Jenkins Quality Gate Stage (waitForQualityGate abortPipeline: true)
   └── Build Passes or Fails Automatically
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Cloud & OS** | AWS EC2 (same VPC), Ubuntu 24.04 LTS |
| **Runtime** | Java 21 (OpenJDK 21) |
| **CI Orchestration** | Jenkins + Declarative Pipeline (Groovy) |
| **Code Analysis** | SonarQube Community Build `26.12.0.136340` + SonarScanner CLI |
| **Database** | PostgreSQL 16 (local on SonarQube EC2, port `5432`) |
| **Source Code** | JavaScript (`app.js`) + `sonar-project.properties` |
| **Quality Enforcement** | SonarQube Webhook (`/sonarqube-webhook/`) + `waitForQualityGate` |

---

## Pipeline Stages

1. **Check Environment** — Verifies Java 21 availability on the Jenkins server.
2. **Git Checkout** — Clones the `main` branch from GitHub (`shobhityadav760/sonarqube-jenkins-demo`).
3. **SonarQube Code Analysis** — Resolves `tool 'SonarScanner'` and executes `sonar-scanner` inside `withSonarQubeEnv('SonarQube-Server')`.
4. **Quality Gate** — Waits up to 5 minutes for the SonarQube webhook callback via `waitForQualityGate abortPipeline: true` and passes or fails the build automatically.

---

## Quick Start Summary

1. **Provision AWS Infrastructure:** Launch two Ubuntu 24.04 EC2 instances in the same VPC and configure Security Groups (Jenkins: `22`, `8080`; SonarQube: `22`, `9000` from your IP and `9000` from Jenkins SG; keep PostgreSQL `5432` private).
2. **Configure SonarQube Server:** Install Java 21, create the `sonarqube` system user, configure `vm.max_map_count` and `nofile`/`nproc` limits, extract SonarQube to `/opt/sonarqube`, install PostgreSQL 16 (`sonar` role + `sonarqube` DB), configure `sonar.properties`, and enable `sonarqube.service`.
3. **Configure Jenkins Server:** Install Java 21 JRE and Jenkins, complete initial unlock & admin setup, install **SonarQube Scanner for Jenkins**, add your SonarQube token as Secret text (`sonarqube-token`), configure `SonarQube-Server` (`http://<SONAR_PRIVATE_IP>:9000`) and `SonarScanner` tool.
4. **Configure Webhook & Pipeline:** Create a SonarQube webhook pointing to `http://<JENKINS_REACHABLE_IP>:8080/sonarqube-webhook/` (trailing `/` required) and run the 4-stage `SonarQube-Pipeline` job.

For full step-by-step commands, configurations, observed results, and troubleshooting notes, see the complete documentation:

👉 **[Read Full Documentation (`documentation.md`)](./documentation.md)**

---

## Verified Results

- **Jenkins Build `#1`:** Failed due to invalid declarative `tools { sonarScanner 'SonarScanner' }` syntax (`Invalid tool type "sonarScanner"`).
- **Jenkins Build `#2`:** **Successful** after resolving `tool 'SonarScanner'` inside a `script` block and adding the Quality Gate stage.
- **SonarQube Dashboard (`SonarQube Jenkins Demo`):**
  - **Quality Gate:** `Passed`
  - **Security / Reliability / Maintainability:** `A` / `A` / `A`
  - **Coverage / Duplications / LOC:** `0.0%` / `0.0%` / `10 lines` (0% expected without unit test coverage reporting)

![SonarQube Quality Gate Passed](./screenshots/10-sonarqube-dashboard-passed.jpg)

![Jenkins Pipeline Build #2 Passed](./screenshots/12-jenkins-pipeline-build2-passed.jpg)

---

## Repository Contents

```text
.
├── README.md           # Project overview and quick reference
├── documentation.md    # Complete end-to-end setup, pipeline, webhook & troubleshooting guide
└── screenshots/        # 12 verification, AWS EC2, SonarQube, and Jenkins screenshots
```

*(Target scanned sample repository: [shobhityadav760/sonarqube-jenkins-demo](https://github.com/shobhityadav760/sonarqube-jenkins-demo))*

---

## Author

**Shobhit Yadav**  
- LinkedIn: [https://www.linkedin.com/in/raoshobhityadav40](https://www.linkedin.com/in/raoshobhityadav40)  
- GitHub: [https://github.com/shobhityadav760](https://github.com/shobhityadav760)
