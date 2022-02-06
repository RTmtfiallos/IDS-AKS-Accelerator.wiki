<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Enable system-assigned managed identity during creation of a VM](#enable-system-assigned-managed-identity-during-creation-of-a-vm)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Enable system-assigned managed identity during creation of a VM
To enable system-assigned managed identity on a VM during its creation, your account needs the Virtual Machine Contributor role assignment. 
No additional Azure AD directory role assignments are required.

Under the Management tab in the Identity section, switch Managed service identity to On.
Enable system-assigned identity during VM creation

![](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/media/msi-qs-configure-portal-windows-vm/enable-system-assigned-identity-vm-creation.png)