# CodeGuard – Automated Code Quality Analysis with Jenkins & SonarQube

**Detailed Implementation & Operations Guide**  
**Author:** Shobhit Yadav · [LinkedIn](https://www.linkedin.com/in/raoshobhityadav40) · [GitHub](https://github.com/shobhityadav760)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture & Observed Lab Values](#2-architecture--observed-lab-values)
3. [AWS Security Group Configuration](#3-aws-security-group-configuration)
4. [Prepare the SonarQube EC2 Instance](#4-prepare-the-sonarqube-ec2-instance)
5. [Install & Configure PostgreSQL](#5-install--configure-postgresql)
6. [Configure SonarQube as a systemd Service](#6-configure-sonarqube-as-a-systemd-service)
7. [Install Jenkins & Create the First Admin Account](#7-install-jenkins--create-the-first-admin-account)
8. [Integrate Jenkins with SonarQube](#8-integrate-jenkins-with-sonarqube)
9. [Create the Sample GitHub Repository](#9-create-the-sample-github-repository)
10. [Create the Jenkins Pipeline Job & Resolve Build #1 Error](#10-create-the-jenkins-pipeline-job--resolve-build-1-error)
11. [SonarQube Analysis Results & Webhook Configuration](#11-sonarqube-analysis-results--webhook-configuration)
12. [Final Jenkinsfile & Quality Gate Verification](#12-final-jenkinsfile--quality-gate-verification)
13. [Troubleshooting Summary](#13-troubleshooting-summary)
14. [Final Directory & Configuration Summary](#14-final-directory--configuration-summary)
15. [Completion Checklist & Next Improvements](#15-completion-checklist--next-improvements)

---

## 1. Project Overview

**CodeGuard** is an automated Continuous Integration (CI) code quality analysis and Quality Gate enforcement pipeline built with **Jenkins** and **SonarQube Community Build** across two separate **AWS EC2** instances running **Ubuntu 24.04 LTS**.

### What the Pipeline Does

- Checks the Jenkins runtime environment (`java -version`).
- Fetches the latest JavaScript source code and `sonar-project.properties` from GitHub.
- Runs **SonarScanner CLI** directly against the source code.
- Submits static analysis results to **SonarQube**, backed by **PostgreSQL 16**.
- Waits asynchronously for the SonarQube Quality Gate evaluation via a **SonarQube Webhook**.
- Automatically passes or fails the Jenkins build based on the Quality Gate result.

> **Important Requirement:** This project intentionally **does not use Maven**. There is no Maven installation, `pom.xml`, or Maven build stage.

---

## 2. Architecture & Observed Lab Values

Both EC2 instances were deployed inside the same AWS VPC so Jenkins can submit analysis reports to SonarQube over internal AWS private networking on port `9000`.

### 2.1 EC2 Instance Specifications

| Configuration | Jenkins Server | SonarQube Server |
| :--- | :--- | :--- |
| **Instance Name** | `Jenkins-Server` | `SonarQube-Server` |
| **Operating System** | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| **Baseline Instance Type** | `t3.medium` (2 vCPU, 4 GB RAM) | `t3.large` (2 vCPU, 8 GB RAM) |
| **Storage (EBS)** | 20 GiB | 30 GiB |
| **Main Port** | `8080` | `9000` |
| **Java Runtime** | Java 21 | Java 21 |

### 2.2 Observed Lab Values & Configuration Locations

| Setting | Observed Lab Value | Where It Is Configured |
| :--- | :--- | :--- |
| **Jenkins Public IP** | `44.200.155.26` (Port `8080`) | Browser / SonarQube Webhook URL |
| **SonarQube Private IP** | `172.31.18.172` (Port `9000`) | Jenkins System → SonarQube installations |
| **GitHub Repository** | `shobhityadav760/sonarqube-jenkins-demo` | `Jenkinsfile` `git` step (`branch: 'main'`) |
| **Jenkins Pipeline Job** | `SonarQube-Pipeline` | Jenkins Dashboard → New Item |
| **Jenkins Credential ID** | `sonarqube-token` (`Secret text`) | Jenkins Credentials → Global |
| **SonarQube Server Name** | `SonarQube-Server` | Jenkins System → `withSonarQubeEnv` |
| **SonarScanner Tool Name** | `SonarScanner` | Jenkins Tools → `tool 'SonarScanner'` |

> **Note:** Observed IPs (`44.200.155.26` and `172.31.18.172`) are from the completed lab session. Always verify your current EC2 console IP addresses before reusing these values.

![AWS EC2 Console — Jenkins Instance Summary](./screenshots/01-ec2-jenkins-instance.jpg)
*Figure 2.1: AWS EC2 Console — Jenkins instance summary (Public IP: `44.200.155.26`)*

![AWS EC2 Console — SonarQube Instance Summary](./screenshots/02-ec2-sonarqube-instance.jpg)
*Figure 2.2: AWS EC2 Console — SonarQube instance summary (Private IP: `172.31.18.172`)*

---

## 3. AWS Security Group Configuration

Configure separate inbound rules for Jenkins and SonarQube in the AWS EC2 console.

### 3.1 Jenkins Security Group Inbound Rules

| Type | Port | Source | Purpose |
| :--- | :--- | :--- | :--- |
| `SSH` | TCP `22` | `Your public IP /32` | Administrative SSH access |
| `Custom TCP` | TCP `8080` | `Your public IP /32` | Jenkins web dashboard (and webhook reachability) |

### 3.2 SonarQube Security Group Inbound Rules

| Type | Port | Source | Purpose |
| :--- | :--- | :--- | :--- |
| `SSH` | TCP `22` | `Your public IP /32` | Administrative SSH access |
| `Custom TCP` | TCP `9000` | `Your public IP /32` | SonarQube web dashboard |
| `Custom TCP` | TCP `9000` | `Jenkins Security Group` | Jenkins-to-SonarQube analysis & API traffic |

> **Security Note:** Keep SSH (`22`) restricted—never open it to `0.0.0.0/0`. PostgreSQL port `5432` stays local/private on the SonarQube EC2 instance and must never be publicly accessible.

---

## 4. Prepare the SonarQube EC2 Instance

Connect to the SonarQube Ubuntu 24.04 EC2 instance via SSH:

```bash
ssh -i /path/to/your-key.pem ubuntu@<SONARQUBE_EC2_PUBLIC_IP>
```

### 4.1 Update Ubuntu and Install Java 21

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-21-jdk
java -version
```

### 4.2 Create the Dedicated SonarQube System User

SonarQube's embedded Elasticsearch engine will not run as `root`. Create a dedicated system account:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin sonarqube
```

### 4.3 Configure Linux Kernel Parameters & Resource Limits

Set `vm.max_map_count` immediately and persistently:

```bash
sudo sysctl -w vm.max_map_count=1048576
echo 'vm.max_map_count=1048576' | sudo tee /etc/sysctl.d/99-sonarqube.conf
sudo sysctl --system
```

Configure open-file and process limits in `/etc/security/limits.d/99-sonarqube.conf`:

```text
sonarqube - nofile 131072
sonarqube - nproc 8192
```

### 4.4 Extract & Organize `/opt/sonarqube`

Download and extract **SonarQube Community Build `26.12.0.136340`** into `/opt/sonarqube`. Ensure the application folders sit directly inside `/opt/sonarqube` (without an extra nested version directory) and set ownership:

```bash
sudo chown -R sonarqube:sonarqube /opt/sonarqube
ls -la /opt/sonarqube
# Expected contents:
# bin/  conf/  data/  elasticsearch/  extensions/  jres/  lib/  licenses/  logs/  security/  temp/  web/
```

![SonarQube EC2 Verification](./screenshots/03-sonarqube-env-limits.jpg)
*Figure 4.1: SonarQube EC2 verification — Java 21, `sysctl`/limits configuration, and `/opt/sonarqube` ownership*

---

## 5. Install & Configure PostgreSQL

Install PostgreSQL on the SonarQube EC2 instance to store persistent application data.

### 5.1 Install PostgreSQL & Verify Cluster

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
sudo systemctl status postgresql --no-pager
pg_lsclusters
# Completed lab output: Ver 16 | Cluster main | Port 5432 | Status online
```

### 5.2 Create the Database Role and Database

```bash
sudo -u postgres psql
CREATE ROLE sonar WITH LOGIN;
\password sonar
CREATE DATABASE sonarqube OWNER sonar ENCODING 'UTF8';
\q
```

Verify the role and database:

```bash
sudo -u postgres psql -c "\du sonar" -c "\l sonarqube"
```

![PostgreSQL 16 Verification](./screenshots/04-postgresql-setup.jpg)
*Figure 5.1: PostgreSQL 16 service status, cluster `main` (port `5432`), `sonar` role, and `sonarqube` UTF-8 database*

### 5.3 Configure `/opt/sonarqube/conf/sonar.properties`

Edit `/opt/sonarqube/conf/sonar.properties` and configure the JDBC connection:

```properties
sonar.jdbc.username=sonar
sonar.jdbc.password=<YOUR_DATABASE_PASSWORD>
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
```

> **Security Note:** Never commit `sonar.jdbc.password` or share it in screenshots or GitHub repositories.

---

## 6. Configure SonarQube as a `systemd` Service

### 6.1 Create `/etc/systemd/system/sonarqube.service`

```ini
[Unit]
Description=SonarQube Community Build
After=network.target postgresql.service

[Service]
Type=simple
User=sonarqube
Group=sonarqube
WorkingDirectory=/opt/sonarqube
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh console
LimitNOFILE=131072
LimitNPROC=8192
Restart=on-failure
RestartSec=10
SuccessExitStatus=143
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
```

### 6.2 Enable, Start & Verify SonarQube

```bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
sudo systemctl status sonarqube --no-pager
```

Verify startup logs, listening port `9000`, and HTTP response:

```bash
grep -E "Process\[|SonarQube is operational" /opt/sonarqube/logs/sonar.log | tail -n 10
# Expected:
# Process[es] is up
# Process[web] is up
# Process[ce] is up
# SonarQube is operational

ss -lntp | grep 9000
curl -I http://localhost:9000
# Expected: HTTP/1.1 200
```

![SonarQube systemd Service & HTTP 200 Verification](./screenshots/05-sonarqube-service-status.jpg)
*Figure 6.1: `sonarqube.service` active, startup logs (`SonarQube is operational`), port `9000`, and `HTTP/1.1 200`*

### 6.3 Access the SonarQube Dashboard

Open `http://<SONARQUBE_PUBLIC_IP>:9000` in your browser and sign in. Confirm the default administrator password has been changed to a strong, unique password before leaving the server exposed.

---

## 7. Install Jenkins & Create the First Admin Account

Connect to the second Ubuntu 24.04 EC2 instance (`Jenkins-Server`) via SSH.

### 7.1 Install Java 21 JRE and Jenkins

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y fontconfig openjdk-21-jre
java -version

# Add the official Jenkins Debian signing key and apt repository
sudo install -d -m 0755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install, enable, and verify Jenkins
sudo apt update && sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
ss -lntp | grep 8080
curl -I http://localhost:8080
```

![Jenkins EC2 Verification](./screenshots/06-jenkins-service-status.jpg)
*Figure 7.1: Jenkins EC2 verification — Java 21, apt repository, `jenkins.service` active, and port `8080`*

### 7.2 Retrieve the Initial Admin Password

Open `http://<JENKINS_PUBLIC_IP>:8080` in your browser (lab example: `http://44.200.155.26:8080`). On the Jenkins EC2 instance, run:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

![Jenkins Initial Admin Password Command](./screenshots/07-jenkins-initial-password-cmd.png)
*Figure 7.2: Retrieving the Jenkins Initial Admin Password (password value omitted for security)*

Paste the displayed one-time password into **Unlock Jenkins** and click **Continue**.

### 7.3 Install Suggested Plugins

On **Customize Jenkins**, select **Install suggested plugins** and wait for installation to finish (installs Git, Pipeline, Credentials, and core plugins).

### 7.4 Create the Jenkins Administrator Account

On **Create First Admin User**, fill in all fields:

| Field | What to Enter |
| :--- | :--- |
| **Username** | Administrator username you can identify and remember |
| **Password** | Strong, unique password (do not reuse AWS or GitHub passwords) |
| **Confirm password** | Re-enter the same password |
| **Full name** | Your name or administrator display name |
| **E-mail address** | An email address you can access |

Click **Save and Continue**, confirm the Jenkins URL on **Instance Configuration**, click **Save and Finish**, then click **Start using Jenkins**.

> **Security Note:** Never publish the Initial Admin Password or administrator credentials in a repository, document, or screenshot.

### 7.5 Sign In & Core Plugins Used

Sign in at `http://<JENKINS_PUBLIC_IP>:8080` and confirm `Manage Jenkins` is accessible.

![Jenkins Sign-In Screen](./screenshots/08-jenkins-signin.jpg)
*Figure 7.3: Jenkins Sign-In screen at `http://<JENKINS_PUBLIC_IP>:8080`*

| Tool / Plugin | Purpose |
| :--- | :--- |
| **Git plugin** | Clones source code from the GitHub repository |
| **Pipeline plugin** | Runs Declarative Pipeline stages defined in `Jenkinsfile` |
| **Credentials plugin** | Stores the SonarQube token securely as `Secret text` |
| **SonarQube Scanner for Jenkins** | Provides `withSonarQubeEnv`, `waitForQualityGate`, and `SonarScanner` integration |
| **SonarScanner CLI** | Scans JavaScript source code without Maven |

---

## 8. Integrate Jenkins with SonarQube

### 8.1 Install the SonarQube Plugin in Jenkins

1. Go to **Jenkins Dashboard → Manage Jenkins → Plugins → Available plugins**.
2. Search for **SonarQube Scanner for Jenkins** and install it.

### 8.2 Generate a SonarQube Token

1. In SonarQube, go to **My Account → Security → Generate Token**.
2. Name the token `jenkins-sonarqube-token`, choose a **90-day expiry**, and click **Generate**.
3. Copy the token immediately (never commit it to GitHub or paste it into `Jenkinsfile`).

### 8.3 Add the Token to Jenkins Credentials

Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**:

| Field | Value |
| :--- | :--- |
| **Kind** | `Secret text` |
| **Scope** | `Global` |
| **Secret** | `<Generated SonarQube Token>` |
| **ID** | `sonarqube-token` |
| **Description** | `SonarQube Authentication Token` |

### 8.4 Configure the SonarQube Server in Jenkins

Go to **Manage Jenkins → System → SonarQube installations → Add SonarQube**:

| Field | Value | Notes |
| :--- | :--- | :--- |
| **Name** | `SonarQube-Server` | Must match `withSonarQubeEnv('SonarQube-Server')` |
| **Server URL** | `http://<SONAR_PRIVATE_IP>:9000` | Lab private IP: `http://172.31.18.172:9000` |
| **Server authentication token** | `sonarqube-token` | Select the credential from Step 8.3 |

### 8.5 Configure SonarScanner CLI in Jenkins Tools

Go to **Manage Jenkins → Tools → SonarQube Scanner installations → Add SonarQube Scanner**:

| Field | Value |
| :--- | :--- |
| **Name** | `SonarScanner` |
| **Install automatically** | Checked / Enabled |
| **Version** | Available latest version |

---

## 9. Create the Sample GitHub Repository

Create a public GitHub repository (`https://github.com/shobhityadav760/sonarqube-jenkins-demo`) with three files:

```text
sonarqube-jenkins-demo/
├── app.js
├── sonar-project.properties
└── README.md
```

![GitHub Sample Repository](./screenshots/09-github-sample-repo.png)
*Figure 9.1: GitHub repository `sonarqube-jenkins-demo` containing `README.md`, `app.js`, and `sonar-project.properties`*

### 9.1 `app.js`

```javascript
function calculateTotal(price, quantity) {
  var total = price * quantity;
  console.log("Total: " + total);
  return total;
}

function greetUser(name) {
  console.log("Hello " + name);
}

calculateTotal(100, 5);
greetUser("DevOps Engineer");
```

### 9.2 `sonar-project.properties`

```properties
sonar.projectKey=sonarqube-jenkins-demo
sonar.projectName=SonarQube Jenkins Demo
sonar.projectVersion=1.0
sonar.sources=.
sonar.sourceEncoding=UTF-8
```

| Property | Purpose |
| :--- | :--- |
| `sonar.projectKey` | Unique project identifier inside SonarQube |
| `sonar.projectName` | Human-readable display name in SonarQube |
| `sonar.projectVersion` | Version label tracked per scan |
| `sonar.sources` | Source directory to analyze (`.`) |
| `sonar.sourceEncoding` | Character encoding (`UTF-8`) |

### 9.3 `README.md`

Describes the sample repository, JavaScript code, and Jenkins + SonarQube integration. Because the repository is public, Jenkins does not require GitHub credentials to clone it.

---

## 10. Create the Jenkins Pipeline Job & Resolve Build #1 Error

### 10.1 Configure the Pipeline Job

- **Navigation:** `Jenkins Dashboard → New Item`
- **Item name:** `SonarQube-Pipeline`
- **Type:** `Pipeline`
- **Definition:** `Pipeline script`

### 10.2 First-Attempt Error (Build #1): `Invalid tool type "sonarScanner"`

Using a declarative `tools { sonarScanner 'SonarScanner' }` block caused Build `#1` to fail with:

```text
Invalid tool type "sonarScanner".
Valid tool types: [..., hudson.plugins.sonar.SonarRunnerInstallation, ...]
```

**Solution:** Remove the declarative `tools` block. Inside a `script` block, resolve the path with `def scannerHome = tool 'SonarScanner'` and run `sh "${scannerHome}/bin/sonar-scanner"` inside `withSonarQubeEnv('SonarQube-Server')`.

### 10.3 Initial Working Pipeline (3 Stages)

```groovy
pipeline {
    agent any

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                    echo "Checking Jenkins environment..."
                    java -version
                '''
            }
        }
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/shobhityadav760/sonarqube-jenkins-demo.git'
            }
        }
        stage('SonarQube Code Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube-Server') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
    }
}
```

| Stage | Purpose |
| :--- | :--- |
| `Check Environment` | Confirms Java 21 availability on Jenkins |
| `Git Checkout` | Clones the `main` branch from GitHub |
| `SonarQube Code Analysis` | Runs SonarScanner CLI and submits results to SonarQube |

---

## 11. SonarQube Analysis Results & Webhook Configuration

### 11.1 Observed SonarQube Dashboard Results

| Metric / Category | Observed Result | Notes |
| :--- | :--- | :--- |
| **Project & Version** | `SonarQube Jenkins Demo` (`26.12.0.136340`) | Server-side processing succeeded |
| **Quality Gate** | `Passed` | Satisfied configured Quality Gate conditions |
| **Security / Reliability / Maintainability** | `A` / `A` / `A` | 1 info-level security & 1 info-level reliability issue |
| **Low / Medium / High / Blocker Issues** | `0` | No higher-severity issues detected |
| **Coverage / Duplications / LOC** | `0.0%` / `0.0%` / `10 lines` | 0% coverage expected without a test coverage report |

![SonarQube Dashboard Quality Gate Passed](./screenshots/10-sonarqube-dashboard-passed.jpg)
*Figure 11.1: SonarQube dashboard — `SonarQube Jenkins Demo` Passed (`A`/`A`/`A` ratings, `10` lines of code)*

### 11.2 Configure the SonarQube Webhook

Navigate to **SonarQube → Administration → Configuration → Webhooks → Create Webhook**:

| Field | Value | Notes |
| :--- | :--- | :--- |
| **Name** | `Jenkins` | Descriptive webhook label |
| **URL** | `http://<JENKINS_REACHABLE_IP>:8080/sonarqube-webhook/` | **Trailing `/` is strictly required** (lab used `44.200.155.26`) |
| **Secret** | Left empty for basic lab | Add a shared secret, private VPC URL, and HTTPS in production |

![SonarQube Webhook Configuration](./screenshots/11-sonarqube-webhook.jpg)
*Figure 11.2: SonarQube Webhook configuration pointing to `http://44.200.155.26:8080/sonarqube-webhook/`*

### 11.3 How the Webhook Flow Works

1. Jenkins runs SonarScanner CLI inside `withSonarQubeEnv('SonarQube-Server')`.
2. SonarScanner submits the analysis report to SonarQube over port `9000`.
3. SonarQube's Compute Engine processes the report asynchronously.
4. SonarQube evaluates the Quality Gate rules.
5. SonarQube sends an HTTP `POST` callback to `/sonarqube-webhook/`.
6. Jenkins receives the result and unblocks `waitForQualityGate`.
7. Jenkins marks the **Quality Gate** stage (and overall build) as **Passed** or **Failed**.

---

## 12. Final Jenkinsfile & Quality Gate Verification

### 12.1 Complete 4-Stage Declarative `Jenkinsfile`

```groovy
pipeline {
    agent any

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                    echo "Checking Jenkins environment..."
                    java -version
                '''
            }
        }

        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/shobhityadav760/sonarqube-jenkins-demo.git'
            }
        }

        stage('SonarQube Code Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube-Server') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
```

- `waitForQualityGate`: Waits for SonarQube's webhook callback without blocking an executor.
- `timeout(time: 5, unit: 'MINUTES')`: Prevents the job from waiting indefinitely if the webhook cannot reach Jenkins.
- `abortPipeline: true`: Fails the pipeline automatically if the Quality Gate fails.

### 12.2 Final Pipeline Execution Results (Build #2)

| Jenkins Job Indicator | Observed Outcome |
| :--- | :--- |
| **Job Name** | `SonarQube-Pipeline` |
| **Last Failed Build** | Build `#1` (invalid declarative `sonarScanner` tool syntax) |
| **Last / Stable / Successful / Completed** | Build `#2` — **Successful** |
| **SonarQube Quality Gate Widget** | `SonarQube Jenkins Demo: Passed` \| `server-side processing: Success` |

![Jenkins SonarQube-Pipeline Build #2 Passed](./screenshots/12-jenkins-pipeline-build2-passed.jpg)
*Figure 12.1: Jenkins `SonarQube-Pipeline` status — Build `#2` Successful and SonarQube Quality Gate Passed*

---

## 13. Troubleshooting Summary

| Problem | Root Cause | Solution Applied |
| :--- | :--- | :--- |
| `Invalid tool type "sonarScanner"` | Unsupported declarative `tools` syntax | Used `def scannerHome = tool 'SonarScanner'` inside a `script` block |
| SonarQube nested directory | Archive extracted into extra subfolder | Moved contents directly into `/opt/sonarqube` and set `sonarqube:sonarqube` ownership |
| SonarQube startup failure | Missing ES limits & service account | Configured `vm.max_map_count`, `nofile`/`nproc` limits, `sonarqube` user, and `systemd` unit |
| Database connectivity | SonarQube requires supported DB | Installed PostgreSQL 16, created `sonar` role & `sonarqube` DB, updated `sonar.properties` |
| Jenkins-to-SonarQube auth | Token & server mapping needed | Created `jenkins-sonarqube-token`, saved `sonarqube-token` credential, configured `SonarQube-Server` |
| Quality Gate response missing | Jenkins needed async scan status | Added webhook at `/sonarqube-webhook/` and `waitForQualityGate` stage |

---

## 14. Final Directory & Configuration Summary

```text
GitHub Repository (shobhityadav760/sonarqube-jenkins-demo)
├── app.js
├── sonar-project.properties
└── README.md

SonarQube EC2 (/opt/sonarqube)
├── bin/   conf/sonar.properties   data/   elasticsearch/
├── extensions/   jres/   lib/   licenses/   logs/   security/   temp/   web/
└── systemd: /etc/systemd/system/sonarqube.service | PostgreSQL: db=sonarqube, user=sonar, port=5432

Jenkins EC2 (Port 8080)
├── Plugin: SonarQube Scanner for Jenkins | Credential ID: sonarqube-token
├── System: SonarQube-Server (http://172.31.18.172:9000) | Tool: SonarScanner
└── Job: SonarQube-Pipeline
```

---

## 15. Completion Checklist & Next Improvements

### 15.1 Completed Milestones (21 / 21)

- [x] AWS EC2 instances created
- [x] Security groups configured
- [x] Java 21 installed on both servers
- [x] SonarQube installed in `/opt/sonarqube`
- [x] PostgreSQL 16 installed & configured
- [x] SonarQube `systemd` service configured
- [x] SonarQube dashboard accessible
- [x] Jenkins installed & running
- [x] Jenkins initial setup completed
- [x] SonarQube Jenkins plugin installed
- [x] SonarQube token generated
- [x] Jenkins credentials configured
- [x] SonarQube server configured in Jenkins
- [x] SonarScanner tool configured
- [x] GitHub repository created
- [x] Jenkins pipeline created
- [x] SonarScanner analysis successful
- [x] SonarQube webhook configured
- [x] Quality Gate stage added
- [x] Final Jenkins build (`#2`) successful
- [x] Project documentation generated

### 15.2 Recommended Next Improvements

- Add a GitHub webhook to trigger Jenkins automatically on every `git push`.
- Add automated unit tests and JavaScript test coverage reporting (e.g., LCOV).
- Configure custom Quality Gate policies with stricter severity and coverage thresholds.
- Enable HTTPS for Jenkins and SonarQube, and route webhook traffic over private VPC networking.
- Add a dedicated Jenkins agent or Docker build & deployment stages for full CI/CD.
- Rotate the 90-day SonarQube token before expiry and confirm the default admin password has been updated.

---

## Author

**Shobhit Yadav**  
- LinkedIn: [https://www.linkedin.com/in/raoshobhityadav40](https://www.linkedin.com/in/raoshobhityadav40)  
- GitHub: [https://github.com/shobhityadav760](https://github.com/shobhityadav760)
