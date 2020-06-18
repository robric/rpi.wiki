# Objectives

* Get more hindsight on Kubernetees with hands-on by build my own test custom controller.
* Use cheap Home Lab based on Raspberry in order to have access any time.

# Lab Details:

So far, I have two Raspberry on my home network:
* Raspberry pi4b / 4gbps memory ==> kubernetees master
* Raspberry pi2 / 1 Gbps memory ==> kubernetees worker

The plan is to build a cluster based on the K3s distribution (https://k3s.io/). Static IP addresses are allocated on my Home DHCP server to both devices: 192.168.1.150 and .151

```                                                                                                                 
          raspberry pi 4b                                                         raspberry pi 2          
+--------------------------------+                                      +--------------------------------+
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
|          kube-master           |                                      |          kubernetees           |
|                                |                                      |             worker             |
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
|                                |                                      |                                |
+--------------------------------+                                      +--------------------------------+
                 | .150                                                                     | .150           
                 |                                192.168.1.0/24                            |                
                 |                                                                          |                
        ---------|---------------------------------------|----------------------------------|------------    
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


# Installation

1. Raspberry preparation

I chose to rely on the latest available ubuntu server distribution (i.e. groovy). So far, this is business as usual: Use Rufus to image the SD card (plenty of doc on the internet to achieve that starting with https://ubuntu.com/download/raspberry-pi). Use 64b image for Rpi 4 and 32b image for Rpi 2. 

2. Edit cgroup and hostname

The only real "special thing to take care of" is to to change the cgroup settings. Otherwise you will get error messages such as below.

```
Jun 17 16:26:43 ubuntu k3s[17304]: time="2020-06-17T16:26:43.621430426Z" level=error msg="Failed to find memory cgroup,>
Jun 17 16:26:43 ubuntu k3s[17304]: time="2020-06-17T16:26:43.621591720Z" level=fatal msg="failed to find memory cgroup,>
Jun 17 16:26:43 ubuntu systemd[1]: k3s.service: Main process exited, code=exited, status=1/FAILURE
Jun 17 16:26:43 ubuntu systemd[1]: k3s.service: Failed with result 'exit-code'.
```

This is a very simple thing to do: just add "cgroup_memory=1 cgroup_enable=memory" boot parameters.

```
ubuntu@ubuntu:~$ sudo vi /boot/firmware/cmdline.txt

net.ifnames=0 dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=LABEL=writable rootfstype=ext4 elevator=deadline rootwait fixrtc cgroup_memory=1 cgroup_enable=memory
~                                                                                                                       
```
Caution: make sure to edit the /boot/firmware/cmdline.txt and not the /boot/cmdline.txt. This is a bit confusing indeed.

Change the hostnames of the servers with more explicit names (default is ubuntu)

```
ubuntu@ubuntu:~$ sudo vi /etc/hostname
rpi-k3s-master
~                                                                                                                       
```
And reboot
```
ubuntu@ubuntu:~$ sudo reboot
```
3. Install K3s on master

Here, rancher really made things very easy. Just copy paste a single line of command, this will execute a script that will install everything for you.
```
ubuntu@ubuntu:~$ curl -sfL https://get.k3s.io | sh -
[INFO]  Finding release for channel stable
[INFO]  Using v1.18.3+k3s1 as release
[INFO]  Downloading hash https://github.com/rancher/k3s/releases/download/v1.18.3+k3s1/sha256sum-arm64.txt
[INFO]  Downloading binary https://github.com/rancher/k3s/releases/download/v1.18.3+k3s1/k3s-arm64
[INFO]  Verifying binary download
[INFO]  Installing k3s to /usr/local/bin/k3s
[INFO]  Creating /usr/local/bin/kubectl symlink to k3s
[INFO]  Creating /usr/local/bin/crictl symlink to k3s
[INFO]  Creating /usr/local/bin/ctr symlink to k3s
[INFO]  Creating killall script /usr/local/bin/k3s-killall.sh
[INFO]  Creating uninstall script /usr/local/bin/k3s-uninstall.sh
[INFO]  env: Creating environment file /etc/systemd/system/k3s.service.env
[INFO]  systemd: Creating service file /etc/systemd/system/k3s.service
[INFO]  systemd: Enabling k3s unit
Created symlink /etc/systemd/system/multi-user.target.wants/k3s.service → /etc/systemd/system/k3s.service.
[INFO]  systemd: Starting k3s

ubuntu@ubuntu:~$ 
```

                                                                                     
                                               