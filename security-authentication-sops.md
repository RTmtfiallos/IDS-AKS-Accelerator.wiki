# Security and Authenticaion SOPs

* [Overview of Defender for Containers](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction?tabs=defender-for-container-arch-aks&toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json#what-are-the-benefits-of-microsoft-defender-for-containers)
* [Enable Defender for Containers](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-enable?tabs=aks-deploy-portal%2Ck8s-deploy-asc%2Ck8s-verify-asc%2Ck8s-remove-arc%2Caks-removeprofile-api&pivots=defender-for-container-aks&toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json)
* **Build security**
  * [Scan images in your CI/CD Workflow](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-container-registries-cicd?toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json)
* **Registry security**
  * [Scanning images in ACR registries](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction?tabs=defender-for-container-arch-aks&toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json#vulnerability-assessment)
* **Cluster security**
  * [Create service principal](https://docs.microsoft.com/en-us/azure/aks/kubernetes-service-principal)
  * [Use managed identities](https://docs.microsoft.com/en-us/azure/aks/use-managed-identity)
  * [Limit access to cluster configuration file](https://docs.microsoft.com/en-us/azure/aks/control-kubeconfig-access)
  * [Define API server authorized IP ranges](https://docs.microsoft.com/en-us/azure/aks/api-server-authorized-ip-ranges)
  * [Update cluster credentials](https://docs.microsoft.com/en-us/azure/aks/update-credentials)
  * **Enable Azure Active Directory integration**
    * [AKS-managed Azure AD](https://docs.microsoft.com/en-us/azure/aks/managed-aad)
    * [Azure AD integration (legacy)](https://docs.microsoft.com/en-us/azure/aks/azure-ad-integration-cli)
    * [Enable GMSA integration (Preview)](https://docs.microsoft.com/en-us/azure/aks/use-group-managed-service-accounts)
  * [Use Azure RBAC for Kubernetes authorization](https://docs.microsoft.com/en-us/azure/aks/manage-azure-rbac)
  * [Use Kubernetes RBAC with Azure AD integration](https://docs.microsoft.com/en-us/azure/aks/azure-ad-rbac)
  * [Rotate certificates](https://docs.microsoft.com/en-us/azure/aks/certificate-rotation)
  * [Use Azure Policy](https://docs.microsoft.com/en-us/azure/aks/use-azure-policy)
  * [Control deployments with Azure Policy](https://docs.microsoft.com/en-us/azure/governance/policy/concepts/policy-for-kubernetes?toc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Ftoc.json&bc=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Fbread%2Ftoc.json)
* **Node security**
  * [BYOK for disks](https://docs.microsoft.com/en-us/azure/aks/azure-disk-customer-managed-keys)
  * [Enable host-based encryption](https://docs.microsoft.com/en-us/azure/aks/enable-host-encryption)
* **Application security**
  * [Use Azure AD pod identity (preview)](https://docs.microsoft.com/en-us/azure/aks/use-azure-ad-pod-identity)
  * [Secure pod traffic with network policies](https://docs.microsoft.com/en-us/azure/aks/use-network-policies)
  * [Use pod security policies (preview)](https://docs.microsoft.com/en-us/azure/aks/use-pod-security-policies)
  * **Secrets Store CSI Driver**
    * [Secrets Store CSI Driver configuration](https://docs.microsoft.com/en-us/azure/aks/csi-secrets-store-driver)
    * [Provide Azure Key Vault access](https://docs.microsoft.com/en-us/azure/aks/csi-secrets-store-identity-access)
    * [Configure TLS for NGINX ingress controller](https://docs.microsoft.com/en-us/azure/aks/csi-secrets-store-nginx-tls)
    * [Troubleshooting](https://docs.microsoft.com/en-us/azure/aks/csi-secrets-store-troubleshooting)
