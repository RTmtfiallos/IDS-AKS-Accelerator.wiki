<img align="right" width="50" height="50" src="https://boxboat.com/2019/10/01/quick-intro-to-aks/featured.svg">

### AKS Design & Architecture

- #### AKS Overview, High-level Design, & Diagrams

  - [Azure Kubernetes Service](Azure-Kubernetes-Service)
  - [Kubernetes core concepts for AKS](concepts-clusters-workloads)
  - [Best practices for authentication and authorization in AKS](operator-best-practices-identity)
  - [Quotas, virtual machine size restrictions, and region availability in AKS](quotas-skus-regions)
  - [Access and identity options for AKS](concepts-identity)
  - [Security concepts for applications and clusters in AKS](concepts-security)
  - [Network concepts for applications in AKS](concepts-network)
  - [Storage options for applications in AKS](concepts-storage)
  - [Network concepts for applications in AKS](concepts-scale)
  - [Azure Kubernetes Service Diagnostics](concepts-diagnostics)
- #### Frameworks, Reference Architecures, & Best Practices

  - [Azure Policy](https://docs.microsoft.com/en-us/azure/governance/policy/overview)
  - [PSRule for Azure](PSRule-for-Azure)
  - [Microsoft Cloud Adoption Framework for Azure](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/)
  - [AKS Secure Baseline Reference Architecture](secure-baseline-aks-content)
  - [Well Architected Framework](https://docs.microsoft.com/en-us/azure/architecture/framework/)
  - [Enterprise-Scale](https://github.com/Azure/Enterprise-Scale)
  - [Enterprise-Scale for AKS](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/aks/enterprise-scale-landing-zone/)
  - [Best practices for cluster isolation](operator-best-practices-cluster-isolation)
  - [Best practices for basic scheduler features](operator-best-practices-scheduler)
  - [Best practices for advanced scheduler features](operator-best-practices-advanced-scheduler)
  - [Best practices for authentication and authorization](operator-best-practices-identity)
  - [Best practices for cluster security and upgrades](operator-best-practices-cluster-security)
  - [Best practices for container image management and security](operator-best-practices-container-image-management)
  - [Best practices for pod security](developer-best-practices-pod-security)
  - [Best practices for network connectivity](operator-best-practices-network)
  - [Best practices for storage and backups](operator-best-practices-storage)
  - [Best practices for business continuity and disaster recovery](operator-best-practices-multi-region)
- #### Non-Functional Requirements

  - [Word Document](https://github.com/RTmtfiallos/ABC-AKS/blob/main/assets/ABC%20Supply%20AKS%20%26%20Dremio%20NFR%20Requirements_20210301_v1.4.docx)
- #### Environment/Visio Diagrams

  - [Development Environment](https://github.com/RTmtfiallos/ABC-AKS/blob/main/assets/ABCDS-AKS-Dremio_v3.vsd)
  - Production Environment

### AKS Configuration & Deployment

- [RT-AKS Deploy helper / Wizard](https://rtmtfiallos.github.io/ABC-AKS/helper/public/)
- [Bicep & ARM Templates](https://github.com/RTmtfiallos/ABC-AKS/tree/main/bicep)
- AKS Deployment

  - Deployment.sh
  - Post.sh
  - TLS.sh
  - [ACR Related Post Deployment Tasks
  ](https://github.com/RTmtfiallos/ABC-AKS/wiki/ACR-Related-Post-Deployment-Tasks)
- Create Bastion Jump boxes (Windows & Linux)

  - kubectl
  - vi
  - curl
  - wget
  - Azure CLI
  - Helm/Tiller
- Review Security Baselines & Rules
- Configure MS Defender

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

- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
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
