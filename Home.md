> [!IMPORTANT]
> To build VMs, disable **secure boot** and enable **virtualization** in machine BIOS settings. Entering the machine BIOS settings depends upon your brand and model, so please check the internet to find perfect way to do it. This has to be done in all sort of host machines whether Windows, Mac, or Linux.


## Install and configure VirtualBox
- [How to install and configure VirtualBox on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-virtualbox-on-windows-mac-and-linux.html)


## Install and configure Git
- [How to install and configure Git on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-and-configure-git-on-windows-mac-and-linux.html)
- [How to launch multiple Git Bash terminals on Windows?](https://sloopstash.com/knowledge-base/how-to-launch-multiple-git-bash-terminals-on-windows.html)


## Install Vagrant
- [How to install Vagrant on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-vagrant-on-windows-mac-and-linux.html)


## Install Kubernetes client
- [How to install Kubernetes client on Windows, Mac, and Linux?](https://sloopstash.com/knowledge-base/how-to-install-kubernetes-client-on-windows-mac-and-linux.html)


## Setup Kubernetes starter-kit
### Windows
Below are the steps you can use to setup our Kubernetes starter-kit while using the Windows operating system.

1. Open the **Git Bash** terminal in **administrator** mode.
2. Execute the below commands in the Git Bash terminal to setup our Kubernetes starter-kit.

```powershell
# Download Kubernetes starter-kit from GitHub to local filesystem path.
$ git clone https://github.com/sloopstash/kickstart-kubernetes.git /opt/kickstart-kubernetes
```

### Mac
Here are the instructions for setting up our Kubernetes starter-kit on a Mac operating system.

1. Open the terminal.
2. Execute the below commands in the terminal to setup our Kubernetes starter-kit.

```bash
# Download Kubernetes starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-kubernetes.git /opt/kickstart-kubernetes

# Change ownership of Kubernetes starter-kit directory.
$ sudo chown -R $USER /opt/kickstart-kubernetes
```

### Linux
You can use the following commands to setup our Kubernetes starter-kit in any Linux-based operating system.

1. Open the terminal.
2. Execute the below commands in the terminal to setup our Kubernetes starter-kit.

```bash
# Download Kubernetes starter-kit from GitHub to local filesystem path.
$ sudo git clone https://github.com/sloopstash/kickstart-kubernetes.git /opt/kickstart-kubernetes

# Change ownership of Kubernetes starter-kit directory.
$ sudo chown -R $USER:$USER /opt/kickstart-kubernetes
```


## Manage Linux VMs of Kubernetes nodes using Vagrant
### Windows
You can use the below commands to create, deploy, and automate Linux VMs of Kubernetes nodes on the Windows operating system using Vagrant.

1. Open the **Git Bash** terminal in **administrator** mode.
2. Execute the below commands in the Git Bash terminal to build, deploy, and automate Linux VMs of Kubernetes nodes.

```powershell
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# Boot Linux VM of Kubernetes node using Vagrant.
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-mtr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-wkr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-wkr-2

# Halt Linux VM of Kubernetes node using Vagrant.
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-mtr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-wkr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-wkr-2

# SSH to Linux VM of Kubernetes node using Vagrant.
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-mtr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-wkr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-wkr-2

# Provision Linux VM of Kubernetes node using Vagrant.
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-mtr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-wkr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-wkr-2

# Destroy Linux VM of Kubernetes node using Vagrant.
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-mtr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-wkr-1
$ VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-wkr-2
```

### Mac and Linux
You can use the following commands to build, deploy, and automate Linux VMs of Kubernetes nodes on a Mac or Linux operating system using Vagrant.

1. Open the terminal.
2. Execute the below commands in the terminal to build, deploy, and automate Linux VMs of Kubernetes nodes.

```bash
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# Boot Linux VM of Kubernetes node using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-mtr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-wkr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant up sloopstash-k8s-wkr-2

# Halt Linux VM of Kubernetes node using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-mtr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-wkr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant halt sloopstash-k8s-wkr-2

# SSH to Linux VM of Kubernetes node using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-mtr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-wkr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant ssh sloopstash-k8s-wkr-2

# Provision Linux VM of Kubernetes node using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-mtr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-wkr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant provision sloopstash-k8s-wkr-2

# Destroy Linux VM of Kubernetes node using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-mtr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-wkr-1
$ sudo VAGRANT_CWD=./vagrant/alma-linux-9/virtualbox/amd64/server vagrant destroy sloopstash-k8s-wkr-2
```

