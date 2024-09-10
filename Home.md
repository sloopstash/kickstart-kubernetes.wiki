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

