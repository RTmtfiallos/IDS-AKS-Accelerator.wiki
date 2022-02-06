<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Configuring Microsoft Azure](#configuring-microsoft-azure)
  - [Enabling MSI Authentication](#enabling-msi-authentication)
  - [Assigning Role VM](#assigning-role-vm)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Configuring Microsoft Azure

This section covers the following:

- Enabling MSI Authentication
- Assigning appropriate role as per the privileges section.

#### Enabling MSI Authentication

1. Provision a virtual machine (VM) in Microsoft Azure. For information on deploying Microsoft Azure
  
2. Log in to the Microsoft Azure Portal, and navigate to **Resource Groups**
  
3. Select the specific **Resource Group** you created for your VM. In this example, the *group* is the **Resource Group** created for the VM.
  
4. Select the VM from the list.
   
5. Navigate to **Identity (Preview)**, and set **System Assigned** status to *On* to enable MSI based authentication

#### Assigning Role VM

1. Select the **Access Control (IAM)** option from the menu option on the left side.
  
2. Click on **Add** to create a new role.
    
3. Select the appropriate role as present in the privileges section.
  
  - For the resource group where the VM is spawned, a role of a *Contributor* or higher is required.
  
4. In the next drop-down, Assign access to the resource Virtual Machine.
  
5. Next, ensure the proper subscription is selected in the **Subscription** drop-down.
  
6. And for Resource Group, select the appropriate resource group, and click on **Save**.
  