<img align="right" width="50" height="50" src="https://boxboat.com/2019/10/01/quick-intro-to-aks/featured.svg">

### AKS Design & Architecture

- #### AKS Overview, High-level Design, & Diagrams
  <Details><Summary>Click to expand</Summary>

  - [Azure Kubernetes Service](https://docs.microsoft.com/en-us/azure/aks/intro-kubernetes)
  - [Core concepts for AKS](https://docs.microsoft.com/en-us/azure/aks/concepts-clusters-workloads)
  - [Quotas, virtual machine size restrictions, and region availability in AKS](https://docs.microsoft.com/en-us/azure/aks/quotas-skus-regions)
  - [Secure Baseline](https://docs.microsoft.com/en-us/security/benchmark/azure/baselines/aks-security-baseline?context=/azure/aks/context/aks-context)
  - [Container Security](https://docs.microsoft.com/en-us/azure/aks/concepts-security)
  - [Security controls by Azure Policy](https://docs.microsoft.com/en-us/azure/aks/concepts-security)
  - [Security hardening in host OS](https://docs.microsoft.com/en-us/azure/aks/security-hardened-vm-host-image)
  - [Access and identity options for AKS](https://docs.microsoft.com/en-us/azure/aks/concepts-identity)
  - [Network concepts for applications in AKS](https://docs.microsoft.com/en-us/azure/aks/concepts-network)
  - [Storage options for applications in AKS](https://docs.microsoft.com/en-us/azure/aks/concepts-storage)
  - [Scale concepts in AKS](https://docs.microsoft.com/en-us/azure/aks/concepts-scale)
  - [Node auto repair](https://docs.microsoft.com/en-us/azure/aks/concepts-scale)
  - [Azure Firewall for AKS](https://docs.microsoft.com/en-us/azure/architecture/example-scenario/aks-firewall/aks-firewall)

</Details>

- #### Frameworks, Reference Architecures, & Best Practices
  <Details><Summary>Click to expand</Summary>
  
  - [Azure Policy](https://docs.microsoft.com/en-us/azure/aks/policy-reference)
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
</Details>

- #### Non-Functional Requirements

  - [Word Document](https://github.com/RTmtfiallos/IDS-AKS-Accelerator/blob/main/assets/AKS-NFR%20Example.docx)
- #### Environment/Visio Diagrams

  - [Development Environment](https://github.com/RTmtfiallos/IDS-AKS-Accelerator/blob/main/assets/AKS.vsd)
  - Production Environment

### AKS Configuration & Deployment
  <Details><Summary>Click to expand</Summary>
  
  - [RT-AKS Deploy helper / Wizard](https://rtmtfiallos.github.io/IDS-AKS-Accelerator/helper/public/)
  - [Bicep & ARM Templates](https://github.com/RTmtfiallos/IDS-AKS-Accelerator/tree/main/bicep)
  - AKS Deployment  

    - [Deployment.sh](Deployment.sh)
    - [ACR Related Post Deployment Tasks
      ](https://github.com/RTmtfiallos/IDS-AKS-Accelerator/wiki/ACR-Related-Post-Deployment-Tasks)
    - [Post Deployment Tasks](Post-deploy-tasks)
    - [Configure Bastion Linux Jump box](Setup-Linux-Jumpbox)
    - [Enable system assigned managed identity during creation of a VM](Enable-system-assigned-managed-identity-during-creation-of-a-VM)
    - Review Security Baselines & Rules
    - Configure MS Defender
    - [AKS App Gateway Ingress Annotations](https://azure.github.io/application-gateway-kubernetes-ingress/annotations/)
    - [Application Gateway Documentation](https://docs.microsoft.com/en-us/azure/application-gateway/)
</Details>

### Big Data Example Application Deployment
  <Details><Summary>Click to expand</Summary>
  
  - [Installing Example Application on Kubernetes](Installing-Dremio-on-Kubernetes)
  - [Apply Ingress Controllers](Apply-Ingress-Controllers)
  - [Configure External & Internal DNS](Configure-External-&-Internal-DNS)
  - [Validate App Gateway & WAF2](Validate-App-Gateway-&-WAF2)
  - [Validate NGINX Apache Arrow Flight](Validate-NGINX-Apache-Arrow-Flight)
  - [Validate Example Application UI](Validate-Dremio-UI)
</Details>

### AKS Operations
  <Details><Summary>Click to expand</Summary>
    
  - [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
  - [Tools & Utilities](Setup-Linux-Jumpbox)
  - Standard Operating Procedures
    - [kubectl](kubectl-sops)
    - [Cluster Operations](cluster-operations-sops)
    - [Security and authentication](security-authentication-sops)
    - [Access a private cluster remotely](https://docs.microsoft.com/en-us/azure/aks/command-invoke)
    - [Monitoring and logging](monitoring-logging-sops)
  - [Patching and Upgrade guidance](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-upgrade-practices)
  - Troubleshooting
    - [Triage practices](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-practices)
      - [Cluster Health](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-cluster-health)
      - [Node and pod health](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-node-health)
      - [Workload deployments](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-deployment)
      - [Admission controllers](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-controllers)
      - [Container registry connectivity](https://docs.microsoft.com/en-us/azure/architecture/operator-guides/aks/aks-triage-container-registry)
    - [Common Issues](https://docs.microsoft.com/en-us/azure/aks/troubleshooting)
    - [Troubleshooting Linux Performance](troubleshoot-linux)
    - [Troubleshooting bad gateway errors in Application Gateway](https://docs.microsoft.com/en-us/azure/application-gateway/application-gateway-troubleshooting-502)
    - [Connect with SSH to AKS cluster nodes for maintenance or troubleshooting](https://docs.microsoft.com/en-us/azure/aks/ssh)
    - [AKS - Periscope](https://github.com/RTmtfiallos/aks-periscope)
    - [View the kubelet logs](kubelet-logs)
    - [View the Kubernetes master node logs](monitor-aks-reference)
  - Cluster health and metrics
    - [Monitoring AKS with Azure Monitoring](https://docs.microsoft.com/en-us/azure/aks/monitor-aks?bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Farchitecture%2Fbread%2Ftoc.json&toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Farchitecture%2Ftoc.json)
    - [Container Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview)
    - [Recommended metric alerts from Container Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-metric-alerts)
  - [Cost management and reporting](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/aks/eslz-cost-governance-with-kubecost?toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Farchitecture%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Farchitecture%2Fbread%2Ftoc.json)
  - [Storage and backups](operator-best-practices-storage)
  - [Business continuity and disaster recovery](operator-best-practices-multi-region)
</Details>