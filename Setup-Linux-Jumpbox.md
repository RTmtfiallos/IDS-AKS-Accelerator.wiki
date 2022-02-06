<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [and then add ~/.local/bin/kubectl to $PATH](#and-then-add-localbinkubectl-to-path)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

1. Install Helm 3.7.2
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

2 Update packer
sudo apt-get update
sudo apt-get install azure-cli

2 Install Azure CLI
Update
The CLI provides an in-tool command to update to the latest version:

Azure CLI
`az upgrade`

You can also use apt-get upgrade to update the CLI package.

You can also update and upgrade apt-get as sudo at the same time with this command:
sudo apt-get update && sudo apt-get upgrade

This command upgrades all of the installed packages on your system that have not had a dependency change. To upgrade the CLI only, use apt-get install.
Sudo apt-get update && sudo apt-get install --only-upgrade -y azure-cli

3 **Install Bicep**

Azure CLI


You now have everything you need to deploy and decompile Bicep files. Azure CLI will automatically install the Bicep CLI when a command is executed that needs it.

To manually start the Bicep CLI installation, use:

Azure CLI

Copy
az bicep install
To upgrade to the latest version, use:

Azure CLI

Copy
az bicep upgrade
To validate the install, use:

Azure CLI

Copy
az bicep version
For more commands, see Bicep CLI.


4 install kubectl & kubelogin


5
Install kubectl on Linux
The following methods exist for installing kubectl on Linux:

Install kubectl binary with curl on Linux
Install using native package management
Install using other package management
Install kubectl binary with curl on Linux
Download the latest release with the command:

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
Note:
To download a specific version, replace the $(curl -L -s https://dl.k8s.io/release/stable.txt) portion of the command with the specific version.

For example, to download version v1.23.0 on Linux, type:

curl -LO https://dl.k8s.io/release/v1.23.0/bin/linux/amd64/kubectl
Validate the binary (optional)

Download the kubectl checksum file:

curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
Validate the kubectl binary against the checksum file:

echo "$(<kubectl.sha256)  kubectl" | sha256sum --check
If valid, the output is:

kubectl: OK
If the check fails, sha256 exits with nonzero status and prints output similar to:

kubectl: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
Note: Download the same version of the binary and checksum.
Install kubectl

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
Note:
If you do not have root access on the target system, you can still install kubectl to the ~/.local/bin directory:

chmod +x kubectl
mkdir -p ~/.local/bin/kubectl
mv ./kubectl ~/.local/bin/kubectl
# and then add ~/.local/bin/kubectl to $PATH
Test to ensure the version you installed is up-to-date:

kubectl version --client



Install Docker
