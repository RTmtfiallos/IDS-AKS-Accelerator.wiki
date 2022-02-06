<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Kubernetes](#kubernetes)
        - [How to set Default Kubernetes Namespace](#how-to-set-default-kubernetes-namespace)
        - [Setting Default Namespace](#setting-default-namespace)
  - [Upgrading Kubernetes](#upgrading-kubernetes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Kubernetes

##### How to set Default Kubernetes Namespace

Kubernetes organizes all of its resources into namespaces. As an organizational unit, namespaces provide a means to apply separation of concern for resources used by different projects or teams, for example.

By default, all resources are created in the `default` namespace, unless a namespace is specified. This is also true for all commands against your cluster. When a namespace is not specified in a `kubectl `command with the `-n`flag, Kubernetes will return results from resources in the default namespace.

##### Setting Default Namespace

Namespace defaults are set in your cluster’s context configuration. We change the default you will need to use the `kubectl` `set-config` command and specify the name of the namespace want to be used as default.

## Upgrading Kubernetes
