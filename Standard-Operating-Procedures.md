# Kubernetes

##### How to set Default Kubernetes Namespace

Kubernetes organizes all of its resources into namespaces. As an organizational unit, namespaces provide a means to apply separation of concern for resources used by different projects or teams, for example.

By default, all resources are created in the `default` namespace, unless a namespace is specified. This is also true for all commands against your cluster. When a namespace is not specified in a `kubectl `command with the `-n`flag, Kubernetes will return results from resources in the default namespace.

##### Setting Default Namespace

Namespace defaults are set in your cluster’s context configuration. We change the default you will need to use the `kubectl` `set-config` command and specify the name of the namespace want to be used as default.

Scale an AKS cluster
Stop/Deallocate nodes with Scale-down Mode (preview)
Stop an AKS cluster
Use planned maintenance (preview)
Cloud Controller Manager (preview)
Upgrade an AKS cluster
Use Uptime SLA
Use proximity placement groups
Upgrade the node image
Upgrade the node image automatically with GitHub Actions
Process node OS updates
Configure an AKS cluster
Custom node configuration (preview)
Integrate ACR with an AKS cluster
Use Cluster Autoscaler
Use Availability Zones
Deploy AKS with Terraform
Azure portal Kubernetes resource view
Use tags
Use cluster extensions (preview)
