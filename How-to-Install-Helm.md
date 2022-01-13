### Installing Helm on Ubuntu

To install Helm on Ubuntu:

Installation and Upgrading
Download Helm v3.7.2. The common platform binaries are here:

[Linux amd64 (checksum / 4ae30e48966aba5f807a4e140dad6736ee1a392940101e4d79ffb4ee86200a9e)](https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz)
[Windows amd64 (checksum / 299165f0af46bece9a61b41305cca8e8d5ec5319a4b694589cd71e6b75aca77e)](Windows amd64 (checksum / 299165f0af46bece9a61b41305cca8e8d5ec5319a4b694589cd71e6b75aca77e))

This release was signed with 672C 657B E06B 4B30 969C 4A57 4614 49C2 5E36 B98E and can be found at @mattfarina keybase account. Please use the attached signatures for verifying this release using gpg.

The Quickstart Guide will get you going from there. For upgrade instructions or detailed installation notes, check the install guide. You can also use a script to install on any system with bash.



The Quickstart Guide will get you going from there. For upgrade instructions or detailed installation notes, check the install guide. You can also use a script to install on any system with bash.

```
wget https://get.helm.sh/helm-v3.4.1-linux-amd64.tar.gz
wget https://github.com/helm/helm/releases/download/v3.7.2/helm-v3.7.2-linux-amd64.tar.gz.asc
```

The terminal prints out a confirmation message when the download completes.

![Downloading Helm from Terminal](https://phoenixnap.com/kb/wp-content/uploads/2021/04/download-helm.png)

2. Next, unpack the Helm file using the [Linux tar command](https://phoenixnap.com/kb/tar-command-in-linux):

```
tar xvf helm-v3.4.1-linux-amd64.tar.gz
**wget **[https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz](https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz)
```
[Linux 54bit binary](https://get.helm.sh/helm-v3.7.2-linux-amd64.tar.gz)

The output displays four unpacked files.

3. Move the **`linux-amd64/helm`** file to the **`/usr/local/bin`** directory:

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

The terminal prints out the version number of the software, as well as the release numbers of GitCommit, GitTreeState, and GoVersion.

![Verifying the completion of Helm installation](https://phoenixnap.com/kb/wp-content/uploads/2021/04/check-helm-version.png)