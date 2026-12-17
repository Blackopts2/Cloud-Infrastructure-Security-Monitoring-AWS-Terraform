# Cloud & Infrastructure Security Monitoring (AWS / Terraform)
This project implements Defense-in-Depth security controls and automated monitoring across an AWS cloud environment using Terraform. By codifying least-privilege access, network segmentation, and centralized alerting as Infrastructure as Code (IaC), the environment achieves repeatable, auditable security posture and improved incident visibility.

## Environment & Tooling
* **Cloud Provider:** Amazon Web Services (AWS)
* **Security & Monitoring Services:** CloudWatch, IAM, VPC, Security Groups, NACLs, AWS WAF
* **Infrastructure as Code (IaC):** Terraform
* **Primary Focus:** Preventive controls, detective logging, and auditable cloud architecture.

## Architecture & Implementation
1. **Logging & Alerting (CloudWatch):** Configured centralized CloudWatch logging, monitoring metrics, and automated alerts to detect anomalous behavior and provide rapid incident visibility.
2. **Identity & Access Management (IAM):** Implemented least-privilege IAM roles and policies to minimize blast radius and restrict excessive permissions.
3. **Network Segmentation & Perimeter Defense:** Designed isolated VPC architectures protected by layered Security Groups (stateful), Network ACLs (stateless), and AWS WAF rules to filter malicious traffic.
4. **Infrastructure as Code (Terraform):** Codified all security controls and monitoring configurations into version-controlled Terraform templates for consistent deployment and peer review.

## Key Deliverables
* **Auditable Terraform (IaC) Modules:** Reusable, version-controlled templates defining IAM policies, VPC segmentation, Security Groups, NACLs, AWS WAF, and CloudWatch resources.
* **Monitoring & Anomaly Detection Alerts:** Configured CloudWatch log groups, metric filters, and alerting thresholds supporting real-time security visibility.

## Key Takeaways & Competencies
* **DevSecOps & IaC:** Demonstrated the ability to embed security controls directly into automated infrastructure deployments rather than applying manual fixes post-deployment.
* **Defense-in-Depth:** Combined identity, network, application-layer (WAF), and detective (CloudWatch) controls to protect cloud workloads holistically.
