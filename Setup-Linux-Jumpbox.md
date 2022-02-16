## Configure the Linux Jumpbox

To manage a Kubernetes cluster, use the Kubernetes command-line client, [kubectl](https://kubernetes.io/docs/user-guide/kubectl/). `kubectl` is already installed if you use Azure Cloud Shell.

1. **Install Azure CLI**

    The Azure CLI team maintains a script to run all installation commands in one step. This script is downloaded via curl and piped directly to bash to install the CLI.

    **Bash**

   ```
   curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
   ```

2. Install `kubectl` locally using the [az aks install-cli](https://docs.microsoft.com/en-us/cli/azure/aks#az-aks-install-cli) command:

   **Azure CLI**

   ```
   az aks install-cli
   ```

   **Bash**

   ```
   curl -LO https://dl.k8s.io/release/v1.23.0/bin/linux/amd64/kubectl

   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

   kubectl version --client
   ```

3. Configure `kubectl` to connect to your Kubernetes cluster using the [az aks get-credentials](https://docs.microsoft.com/en-us/cli/azure/aks#az-aks-get-credentials) command. The following command:

   * Downloads credentials and configures the Kubernetes CLI to use them.
   * Uses `~/.kube/config`, the default location for the [Kubernetes configuration file](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/). Specify a different location for your Kubernetes configuration file using*--file* .

   **Azure CLI**

   ```
   az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
   ```

4. Verify the connection to your cluster using the [kubectl get](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get) command. This command returns a list of the cluster nodes.

   **Azure CLI/Bash**

   ```
   kubectl get nodes
   ```

   Output shows the single node created in the previous steps. Make sure the node status is *Ready* :

   **Output**

   ```
   NAME                       STATUS   ROLES   AGE     VERSION
   aks-nodepool1-31718369-0   Ready    agent   6m44s   v1.12.8
   ```

5. Update your systems and apt repos

    **Bash**

   ```
   sudo apt-get update
   Install the newest versions of all packages currently installed
   
   sudo apt-get upgrade
   ```

6. Install wget

   **Bash**

   ```
   sudo apt-get install wget
   ```

7. Install Helm 3.7.2

   1. Download the latest version of Helm using the following command:

      **Bash**

      ```
      wget https://get.helm.sh/helm-v3.4.1-linux-amd64.tar.gz
      ```

   2. Next, unpack the Helm file using the Linux tar command:

      **Bash**

      ```
      tar xvf helm-v3.4.1-linux-amd64.tar.gz
      ```

   3. Move the linux-amd64/helm file to the /usr/local/bin directory:

      **Bash**

      ```
      sudo mv linux-amd64/helm /usr/local/bin
      ```

      There will be no output if the command was executed correctly.

   4. Remove the downloaded file using the command:

      **Bash**

      ```
      rm helm-v3.4.1-linux-amd64.tar.gz
      ```

   5. Remove the linux-amd64 directory to clean up space by running:

      **Bash**

      ```
      rm -rf linux-amd64
      ```

      There is no output if the process completes successfully.

   6. Remove the linux-amd64 directory to clean up space by running:

      **Bash**

      ```
      helm version
      ```

      The terminal prints out the version number of the software, as well as the release numbers of GitCommit, GitTreeState, and GoVersion.
8. Install Docker Engine on Ubuntu
   1. Update the apt package index and install packages to allow apt to use a repository over HTTPS:

      ```
      sudo apt-get update
      sudo apt-get install \
      ca-certificates \
      curl \
      gnupg \
      lsb-release
      ```

   2. Add Docker’s official GPG key:

      ```
      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
      ```
   3. Use the following command to set up the stable repository. To add the nightly or test repository, add the word nightly or test (or both) after the word stable in the commands below.

      ```
      echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
      ```
   4. Install Docker Engine
      ```
      sudo apt-get install docker-ce docker-ce-cli containerd.io
      ```
   5. Verify that Docker Engine is installed correctly by running the hello-world image.
      ```
      sudo docker run hello-world
      ```
