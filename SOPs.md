
# Standard  Operation Procedures
## How to set Default Kubernetes Namespace

Kubernetes organizes all of its resources into namespaces. As an organizational unit, namespaces provide a means to apply separation of concern for resources used by different projects or teams, for example.

By default, all resources are created in the `default` namespace, unless a namespace is specified. This is also true for all commands against your cluster. When a namespace is not specified in a kubectl command with the -n flag, Kubernetes will return results from resources in the default namespace.


# Operations Runbooks
## Upgrading Kubernetes