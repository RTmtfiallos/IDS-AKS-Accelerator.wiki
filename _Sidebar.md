<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Table of Contents](#table-of-contents)
  - [AKS Design & Architecture](#aks-design--architecture)
  - [AKS Configuration & Deployment](#aks-configuration--deployment)
  - [Dremio Deployment](#dremio-deployment)
  - [AKS Operations](#aks-operations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<img align="right" width="50" height="50" src="https://boxboat.com/2019/10/01/quick-intro-to-aks/featured.svg">

## Table of Contents
<!-- ⛔️ MD-MAGIC-EXAMPLE:START (TOC:collapse=true&collapseText=Click to expand) -->
<details>
<summary>Table of Contents</summary>

### AKS Design & Architecture

- Project Charter & Engagement Scope
- AKS Overview, High-level Design, & Diagrams
- Guiding Principles & Best Practices
  - Microsoft Cloud Adoption Framework for Azure
  - AKS Secure Baseline Reference Architecture
  - Well Architected Framework
  - Enterprise-Scale
  - IaC AKS Deployment
- AKS Architecture
  - Azure Subscriptions & Resources
  - Kubernetes
  - Network Topology
  - Security
    - RBAC
    - AAD
    - East-West
    - North-South
    - Defender
    - ACR
    - Container Images
    - Application Gateways
    - Web Application Firewall (WAF)
    - Azure Firewall
    - SSL/TLS
  - Load Balancing
  - Ingress Controllers
    - AGIC - App Gateway w/ WAF2
    - NGINX
  - Egress & Firewall
  - Azure Container Registry
  - Bastion
  - Private & Public DNS
  - Azure Private Link
  - Key Vault
  - Log Analytics & Monitoring
  - Business Continuity
    - Scalability
    - Availability
- Design Considerations
  - Security
  - Azure Costs
  - Skill set & Complexity
  - Automation & CI/CD
- Non-Functional Requirements
- Low-level Solution Design

### AKS Configuration & Deployment

- Prerequisites
- RT-AKS Wizard/Configurator
- Bicep & ARM Templates
- AKS Deployment
  - Deployment.sh
  - Post.sh
  - TLS.sh
- Create Bastion Jump boxes (Windows & Linux)
  - kubectl
  - vi
  - curl
  - wget
  - Azure CLI
  - Powershell
  - Azure Cloud Shell
  - Helm/Tiller
- Review Security Baselines & Rules
- Configure MS Defender
- AKS Validation
- Test Container Deployment

### Dremio Deployment

- Cloning the Repository
- Installing Dremio on Kubernetes
- Prerequisites
- Procedure
- What to do next
- Getting the HTTP address for connecting to the Dremio UI
- Getting the HTTP address for using ODBC or JDBC to connect from BI tools to Dremio
- Getting the HTTP address for using Apache Arrow Flight to connect from BI tools to Dremio
- Configure External & Internal DNS
- Apply Ingress Controller(s)
- Validate App GAtway & WAF2
- Validate NGINX Apache Arrow Flight
- Validate Dremio UI
- Validate Dremio Arrow Flight

### AKS Operations

- Day One Operations
- Day Two Operations
- [Standard Operating Procedures](https://github.com/RTmtfiallos/ABC-AKS/wiki/SOPs)
- Kubernetes Upgrade & Maintenance
- Troubleshooting
- Cluster and workload CI/CD pipelines
- Cluster health and metrics
  - Monitoring & Alerting
- Cost management and reporting
- Recovery
