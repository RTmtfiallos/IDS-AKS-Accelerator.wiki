<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [VS Code and Bicep extension](#vs-code-and-bicep-extension)
- [Deployment environment](#deployment-environment)
- [Azure CLI](#azure-cli)
- [Azure PowerShell](#azure-powershell)
  - [Important](#important)
- [Install manually](#install-manually)
- [Linux (sh)](#linux-sh)
  - [Windows](#windows)
  - [Windows Installer](#windows-installer)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Let's make sure your environment is set up for developing and deploying Bicep files.

## VS Code and Bicep extension
To create Bicep files, you need a good Bicep editor. We recommend:

* **Visual Studio Code** - If you don't already have Visual Studio Code, install it.

* **Bicep extension for Visual Studio Code.** Visual Studio Code with the Bicep extension provides language support and resource autocompletion. The extension helps you create and validate Bicep files.

* To install the extension, search for bicep in the *Extensions* tab or in the Visual Studio marketplace.

* Select *****Install.*****

![](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/media/install/install-extension.png)

To verify you've installed the extension, open any file with the .bicep file extension. You should see the language mode in the lower right corner change to **Bicep.**

![Bicep language mode](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/media/install/language-mode.png)

If you get an error during installation, see [Troubleshoot Bicep installation](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/installation-troubleshoot).

## Deployment environment

After setting up your development environment, you need to install Bicep CLI for your deployment environment. Depending on whether you want to use [Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#azure-cli) or [Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#azure-powershell), the steps to set up a local deployment environment are different. Those steps are shown in the next sections.

To deploy Bicep files from an Azure Pipeline, see [Integrate Bicep with Azure Pipelines](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/add-template-to-azure-pipelines). To deploy Bicep files through GitHub Actions, see [Deploy Bicep files by using GitHub Actions](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-github-actions).

## Azure CLI

You must have Azure CLI version **2.20.0 or later** installed. To install or update Azure CLI, see:

- [Install Azure CLI on Windows](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows)
- [Install Azure CLI on Linux](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux)
- [Install Azure CLI on macOS](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-macos)

To verify your current version, run:

```
az --version
```

You now have everything you need to [deploy](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli) and [decompile](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/decompile) Bicep files. Azure CLI will automatically install the Bicep CLI when a command is executed that needs it.

To manually start the Bicep CLI installation, use:

```
az bicep install
```

To upgrade to the latest version, use:

```
az bicep upgrade
```

To validate the install, use:

Azure CLICopy

```
az bicep version
```

For more commands, see [Bicep CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-cli).

### Important

Azure CLI installs a self-contained instance of the Bicep CLI. This instance doesn't conflict with any versions you may have manually installed. Azure CLI doesn't add Bicep CLI to your PATH.

You're done with setting up your Bicep environment. The rest of this article describes installation steps that you don't need when using Azure CLI.

## Azure PowerShell

You must have Azure PowerShell version **5.6.0 or later** installed. To update or install, see [Install Azure PowerShell](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps).

Azure PowerShell doesn't automatically install the Bicep CLI. Instead, you must [manually install the Bicep CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#install-manually).

### Important

The self-contained instance of the Bicep CLI installed by Azure CLI isn't available to PowerShell commands. Azure PowerShell deployments fail if you haven't manually installed the Bicep CLI.

When you manually install the Bicep CLI, run the Bicep commands with the `bicep` syntax, instead of the `az bicep` syntax for Azure CLI.

To check your Bicep CLI version, run:

```
bicep --version
```

## Install manually

The following methods install the Bicep CLI and add it to your PATH. You must manually install for any use other than Azure CLI.

When installing manually, select a location that is different than the one managed by Azure CLI. All of the following examples use a location named **bicep** or **.bicep**. This location won't conflict with the location managed by Azure CLI, which uses **.azure**.

- [Linux](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#linux)
- [macOS](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#macos)
- [Windows](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install#windows)

## Linux (sh)

```
# Fetch the latest Bicep CLI binary
curl -Lo bicep https://github.com/Azure/bicep/releases/latest/download/bicep-linux-x64
# Mark it as executable
chmod +x ./bicep
# Add bicep to your PATH (requires admin)
sudo mv ./bicep /usr/local/bin/bicep
# Verify you can now access the 'bicep' command
bicep --help
# Done!
```

### Windows

### Windows Installer

Download and run the [latest Windows installer](https://github.com/Azure/bicep/releases/latest/download/bicep-setup-win-x64.exe). The installer doesn't require administrative privileges. After the installation, Bicep CLI is added to your user PATH. Close and reopen any open command shell windows for the PATH change to take effect.
