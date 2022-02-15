<img align="right" width="50" height="50" src="https://boxboat.com/2019/10/01/quick-intro-to-aks/featured.svg">

### AKS Design & Architecture

- #### AKS Overview, High-level Design, & Diagrams

  - [Azure Kubernetes Service](/Azure-Kubernetes-Service.md)
  - [Kubernetes core concepts for AKS](concepts-clusters-workloads.md)
  - [Best practices for authentication and authorization in AKS](operator-best-practices-identity.md)
  - [Quotas, virtual machine size restrictions, and region availability in AKS](quotas-skus-regions.md)
  - [Access and identity options for AKS](concepts-identity.md)
  - [Security concepts for applications and clusters in](concepts-security.md)
  - [Network concepts for applications in AKS](concepts-network.md)
  - [Storage options for applications in](concepts-storage.md)
  - [Network concepts for applications in](concepts-scale.md)
  - [Azure Kubernetes Service Diagnostics](concepts-diagnostics.md)

- #### Frameworks, Reference Architecures, & Best Practices

  - [Azure Policy](Azure-Policy.md)
  - [PSRule for Azure](PSRule-for-Azure.md)
  - Microsoft Cloud Adoption Framework for Azure
  - AKS Secure Baseline Reference Architecture
  - Well Architected Framework
  - Enterprise-Scale
  - Enterprise-Scale for AKS
  - IaC AKS Deployment
  - [Best practices for cluster isolation](operator-best-practices-cluster-isolation.md)
  - [Best practices for basic scheduler features](operator-best-practices-scheduler.md)
  - [Best practices for advanced scheduler features](operator-best-practices-advanced-scheduler.md)
  - [Best practices for authentication and authorization](operator-best-practices-identity.md)
  - [Best practices for cluster security and upgrades](operator-best-practices-cluster-security.md)
  - [Best practices for container image management and security](operator-best-practices-container-image-management.md)
  - [Best practices for pod security](developer-best-practices-pod-security.md)
  - [Best practices for network connectivity](operator-best-practices-network.md)
  - [Best practices for storage and backups](operator-best-practices-storage.md)
  - [Best practices for business continuity and disaster recovery](operator-best-practices-multi-region.md)


- #### AKS Architecture

  - Azure Subscriptions & Resources
  - Kubernetes
  - Network Topology
  - Security
    - RBAC
    - AAD
    - East-West
    - North-South
    - AppArmor
    - Defender for containers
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

- #### Non-Functional Requirements

### AKS Configuration & Deployment

- RT-AKS Deploy helper / Wizard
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

- Tools & Utilities
- Day One Operations
- Day Two Operations
- [Standard Operating Procedures](https://github.com/RTmtfiallos/ABC-AKS/wiki/SOPs)
- Kubernetes Upgrade & Maintenance
- Troubleshooting
  - [AKS- Periscope](https://github.com/RTmtfiallos/aks-periscope)
- Cluster and workload CI/CD pipelines
- Cluster health and metrics
  - Monitoring & Alerting
- Cost management and reporting
- Recovery
