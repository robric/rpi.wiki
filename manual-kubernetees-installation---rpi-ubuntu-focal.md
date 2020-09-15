
# References

Followed mostly this tutorial https://linuxconfig.org/how-to-install-kubernetes-on-ubuntu-20-04-focal-fossa-linux

# Objectives

* Get more hindsight on Kubernetees with hands-on by build my own test custom controller.
* Use cheap Home Lab based on Raspberry in order to have access any time.

# Lab Details:

So far, I have two Raspberry on my home network:

    Raspberry pi4b / 4gbps memory ==> kubernetees master
    Raspberry pi2 / 1 Gbps memory ==> kubernetees worker

The plan is to build a kubernetees cluster. Static IP addresses are allocated on my Home DHCP server to both devices: 192.168.1.150 and .151

``` 
          raspberry pi 4b                                                  raspberry pi 2          
+--------------------------------+                               +--------------------------------+
|                                |                               |                                |
|                                |                               |                                |
|          kube-master           |                               |          kubernetees           |
|                                |                               |             worker             |
|                                |                               |                                |
|                                |                               |                                |
+--------------------------------+                               +--------------------------------+
                 | .150                                                              | .150           
                 |                         192.168.1.0/24                            |                
                 |                                                                   |                
        ---------|--------------------------------|----------------------------------|------------    
                                                  |                                                   
                                                  |                                                   
                                                  |  .1                                               
                                      +----------------------------------------------+                           
                                      |                 Home Router                  |                           
                                      |                                              |                           
                                      |                                              |                           
                                      |        DHCP server with static entries       |                           
                                      |        for .150 and .151 as per drawing      |                           
                                      |                                              |                           
                                      +----------------------------------------------+                           

```

# Docker Installation

```
sudo apt update
sudo apt install docker.io
```

Start docker services
```
sudo systemctl start docker
sudo systemctl enable docker
```

# Kubernetees installation

??? Not sure this is by default afaik in ubuntu-server images

```
sudo apt install apt-transport-https curl
```
Next, add the Kubernetes signing key to both systems:

```
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
```

Add the Kubernetes package repository. Ubuntu 16.04 Xenial Xerus is the latest Kubernetes repository available.

```
sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
```

Install Kubernetes:

```
sudo apt install kubeadm kubelet kubectl kubernetes-cni
```

# Disable swap memory

Kubernetees requires that swap is turned off.
```
sudo swapoff -a
```

??? nothing in /etc/fsatb

# set hostname
sudo hostnamectl set-hostname pi-master
