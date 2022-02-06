<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

    - [Installing Helm on Ubuntu](#installing-helm-on-ubuntu)
- [... and many more](#-and-many-more)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Installing Helm on Ubuntu

Initialize a Helm Chart Repository
Once you have Helm ready, you can add a chart repository. Check Artifact Hub for available Helm chart repositories.

$ helm repo add bitnami https://charts.bitnami.com/bitnami
Once this is installed, you will be able to list the charts you can install:

$ helm search repo bitnami
NAME                             	CHART VERSION	APP VERSION  	DESCRIPTION
bitnami/bitnami-common           	0.0.9        	0.0.9        	DEPRECATED Chart with custom templates used in ...
bitnami/airflow                  	8.0.2        	2.0.0        	Apache Airflow is a platform to programmaticall...
bitnami/apache                   	8.2.3        	2.4.46       	Chart for Apache HTTP Server
bitnami/aspnet-core              	1.2.3        	3.1.9        	ASP.NET Core is an open-source framework create...
# ... and many more


Installation and Upgrading
Download Helm v3.7.2. The common platform binaries are here:

wget https://get.helm.sh/helm-v3.4.1-linux-amd64.tar.gz
wget [https://get.helm.sh/helm-v3.7.2-windows-amd64.zip](https://get.helm.sh/helm-v3.7.2-windows-amd64.zip)
```

The terminal prints out a confirmation message when the download completes.

![Downloading Helm from Terminal](https://phoenixnap.com/kb/wp-content/uploads/2021/04/download-helm.png)

Pods and PodTemplates
This part of the Best Practices Guide discusses formatting the Pod and PodTemplate portions in chart manifests.

The following (non-exhaustive) list of resources use PodTemplates:

Deployment
ReplicationController
ReplicaSet
DaemonSet
StatefulSet
Images
A container image should use a fixed tag or the SHA of the image. It should not use the tags latest, head, canary, or other tags that are designed to be "floating".

Images may be defined in the values.yaml file to make it easy to swap out images.

image: {{ .Values.redisImage | quote }}
An image and a tag may be defined in values.yaml as two separate fields:

image: "{{ .Values.redisImage }}:{{ .Values.redisTag }}"
ImagePullPolicy
helm create sets the imagePullPolicy to IfNotPresent by default by doing the following in your deployment.yaml:

imagePullPolicy: {{ .Values.image.pullPolicy }}
And values.yaml:

image:
  pullPolicy: IfNotPresent
Similarly, Kubernetes defaults the imagePullPolicy to IfNotPresent if it is not defined at all. If you want a value other than IfNotPresent, simply update the value in values.yaml to your desired value.

PodTemplates Should Declare Selectors
All PodTemplate sections should specify a selector. For example:

selector:
  matchLabels:
      app.kubernetes.io/name: MyName
template:
  metadata:
    labels:
      app.kubernetes.io/name: MyName
This is a good practice because it makes the relationship between the set and the pod.

But this is even more important for sets like Deployment. Without this, the entire set of labels is used to select matching pods, and this will break if you use labels that change, like version or release date.

2. Next, unpack the Helm file using the [Linux tar command](https://phoenixnap.com/kb/tar-command-in-linux):

```
tar xvf helm-v3.4.1-linux-amd64.tar.gz
**wget **[https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz]
(https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz)
```
[Linux 54bit binary](https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz)

The output displays four unpacked files.

3. Move the **`linux-amd64/helm`** file to the **`/usr/local/bin`** directory:
cd ..

```
sudo mv linux-amd64/helm /usr/local/bin
```
 sudo rm -rf /usr/local/bin/helm

There will be no output if the command was executed correctly.

![Unpacking Helm](https://phoenixnap.com/kb/wp-content/uploads/2021/04/unpack-helm.png)

4. Remove the downloaded file using the command:

```
rm helm-v3.4.1-linux-amd64.tar.gz
```
5. Remove the **`linux-amd64`** directory to clean up space by running:

```
rm -rf linux-amd64
```

There is no output if the process completes successfully.

![Removing files that are not necessary](https://phoenixnap.com/kb/wp-content/uploads/2021/04/remove-extra-files.png)

6. Finally, verify you have successfully installed Helm by checking the version of the software:

```
helm version
```
$ helm repo update              # Make sure we get the latest list of charts

Learn About Releases
It's easy to see what has been released using Helm:

$ helm list
NAME            	NAMESPACE	REVISION	UPDATED                             	STATUS  	CHART      	APP VERSION
mysql-1612624192	default  	1       	2021-02-06 16:09:56.283059 +0100 CET	deployed	mysql-8.3.0	8.0.23
The helm list (or helm ls) function will show you a list of all deployed releases.

Uninstall a Release
To uninstall a release, use the helm uninstall command:

$ helm uninstall mysql-1612624192
release "mysql-1612624192" uninstalled
This will uninstall mysql-1612624192 from Kubernetes, which will remove all resources associated with the release as well as the release history.

If the flag --keep-history is provided, release history will be kept. You will be able to request information about that release:

$ helm status mysql-1612624192
Status: UNINSTALLED
...
Because Helm tracks your releases even after you've uninstalled them, you can audit a cluster's history, and even undelete a release (with helm rollback).