Welcome to the linux-rocky wiki!

## Installation of Virtualbox

***

#### Check that Virtualization is enabled
```
lscpu | grep Virtualization
```

#### Enable the EPEL repository:
```
sudo dnf -y install epel-release 
```

#### Install the required build tools:

```sudo dnf install gcc make perl bzip2 dkms kernel-devel kernel-headers```


#### Add virtualbox repo

```
sudo dnf config-manager --add-repo=https://download.virtualbox.org/virtualbox/rpm/el/virtualbox.repo
```

#### Find version of virtualbox:

```
sudo dnf search virtualbox
```
![image](https://user-images.githubusercontent.com/86531003/194404892-2022f3d3-a3aa-4b5e-b311-759d437c7cc2.png)

#### Install Virtualbox

```
sudo dnf install VirtualBox-6.1.x86_64 -y
```

#### Adding extension pack
```
wget https://download.virtualbox.org/virtualbox/6.1.36/Oracle_VM_VirtualBox_Extension_Pack-6.1.36a-152435.vbox-extpack
```

Build the kernel modules using
```bash
sudo /sbin/vboxconfig
```

```
sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-*.vbox-extpack
```