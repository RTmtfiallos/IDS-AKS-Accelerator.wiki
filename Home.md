## Connect to the cluster

To manage a Kubernetes cluster, use the Kubernetes command-line client, [kubectl](https://kubernetes.io/docs/user-guide/kubectl/). `kubectl` is already installed if you use Azure Cloud Shell.

1. Install `kubectl` locally using the [az aks install-cli](https://docs.microsoft.com/en-us/cli/azure/aks#az-aks-install-cli) command:
   **Azure CLI**Copy

   ```
   az aks install-cli
   ```
2. Configure `kubectl` to connect to your Kubernetes cluster using the [az aks get-credentials](https://docs.microsoft.com/en-us/cli/azure/aks#az-aks-get-credentials) command. The following command:

   * Downloads credentials and configures the Kubernetes CLI to use them.
   * Uses `~/.kube/config`, the default location for the [Kubernetes configuration file](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/). Specify a different location for your Kubernetes configuration file using*--file* .

   **Azure CLI**

   Try It

   ```
   az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
   ```
3. Verify the connection to your cluster using the [kubectl get](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get) command. This command returns a list of the cluster nodes.
   **Azure CLI**Copy

   Try It

   ```
   kubectl get nodes
   ```

   Output shows the single node created in the previous steps. Make sure the node status is *Ready* :

   **Output**Copy

   ```
   NAME                       STATUS   ROLES   AGE     VERSION
   aks-nodepool1-31718369-0   Ready    agent   6m44s   v1.12.8
   ```

##
