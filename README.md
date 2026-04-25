# GCP Metrics-Based Killswitch

![Beta](https://img.shields.io/badge/Release%20Status-Beta-red)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](/LICENSE)
![Go](https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go&logoColor=white)
![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20MacOS-green)

A near real-time safety system designed to programmatically unlink Google Cloud projects from billing when specific cost or usage metrics exceed safe thresholds. This project prevents "cloud bill shock" by providing a stateless, automated safety net.

## 🏗 Implementation Phases

The project is deployed in three distinct phases to ensure stability and security:

### Phase 1: Control Plane (The Command Center) - COMPLETED
Establishes the central management project that listens for alerts and executes the "kill" logic.
- **Infrastructure:** Terraform-managed GCS buckets, Pub/Sub topics, and IAM.
- **Actor:** A Gen 2 Cloud Function (Go 1.21) that performs the billing unbind.
- **Security:** Dedicated Service Account with `billing.admin` privileges and Secret Manager integration.

### Phase 2: Target Enrollment (The Handshake) - UPCOMING
Automation to onboard existing or new GCP projects into the safety net.
- **Cross-Project IAM:** Granting the Control Plane permission to manage Target projects.
- **Monitoring Policies:** Deploying per-project or per-service usage alerts.
- **Telemetry Routing:** Connecting Target project alerts to the Phase 1 Pub/Sub topic.

### Phase 3: Observability & Refinement - UPCOMING
Enhancing the system with advanced reporting and safer recovery flows.
- **Audit Logs:** BigQuery integration for long-term spend analysis of "killed" events.
- **Dashboarding:** Looker Studio overview of safety-net status across the organization.
- **Slack/Mobile Integration:** Rich notifications with one-click recovery links.

---

## 🛠 Phase 1: Technical Deep Dive

### Control Plane Architecture
The system is event-driven. When an alert hits the Pub/Sub topic, the Go function triggers, checks for a "lockfile" in GCS to prevent race conditions, and then unlinks the project from the billing account.

### Repository Structure
```text
.
├── terraform/          # Infrastructure as Code (APIs, IAM, GCS, Pub/Sub)
│   ├── main.tf         # Tiered API enablement and Core Resources
│   ├── provider.tf     # GCP & Time provider configuration
│   ├── variables.tf    # Project-specific inputs
│   └── outputs.tf      # Resource IDs for Phase 2
├── cmd/                # Killswitch Actor (Go Logic)
│   ├── main.go         # Cloud Function entry point
│   ├── main_test.go    # Logic unit tests with interface mocking
│   └── go.mod          # Dependency management
└── cloudbuild.yaml     # CI/CD Pipeline (Manual trigger for first run)
```
