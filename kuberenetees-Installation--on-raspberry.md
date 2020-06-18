# References

Most information for k3s installation from rancher site. The [rancher quick start guide](https://rancher.com/docs/k3s/latest/en/quick-start/)  is pretty straightforward.

# Objectives

* Get more hindsight on Kubernetees with hands-on by build my own test custom controller.
* Use cheap Home Lab based on Raspberry in order to have access any time.

# Lab Details:

So far, I have two Raspberry on my home network:
* Raspberry pi4b / 4gbps memory ==> kubernetees master
* Raspberry pi2 / 1 Gbps memory ==> kubernetees worker

The plan is to build a cluster based on the K3s distribution (https://k3s.io/). Static IP addresses are allocated on my Home DHCP server to both devices: 192.168.1.150 and .151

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


# Installation

1. Raspberry preparation

I chose to rely on the latest available ubuntu server distribution (i.e. groovy/Ubuntu 20.04 LTS). So far, this is business as usual: use Rufus to image the SD card (plenty of doc on the internet to achieve that starting with https://ubuntu.com/download/raspberry-pi). Use 64b image for Rpi 4 and 32b image for Rpi 2. 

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

Wait a few seconds, and the master is just running fine.
```
ubuntu@rpi-k3s-master:~$ sudo kubectl get nodes
NAME             STATUS   ROLES    AGE   VERSION
rpi-k3s-master   Ready    master   17h   v1.18.3+k3s1
ubuntu@rpi-k3s-master:~$ 
```

4. Install k3s on worker

Here you must first get the token from the master node. This information is stored in /var/lib/rancher/k3s/server/node-token. 
```
ubuntu@rpi-k3s-master:~$ sudo cat /var/lib/rancher/k3s/server/node-token
K10e76ac36dec1c3d5774e5dabc1c755fd7e01950181af8f0f924ba01d3e0228060::server:55e7b3dae360883b01a6f6d59e55bdf6
ubuntu@rpi-k3s-master:~$ 
```
Then launch the installation script with K3s_TOKEN and K3S_SERVER environment variables to specifiy the role of the 
```
ubuntu@rpi-k3s-worker1:~$ curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.150:6443 K3S_TOKEN=K10e76ac36dec1c3d5774e5dabc1c755fd7e01950181af8f0f924ba01d3e0228060::server:55e7b3dae360883b01a6f6d59e55bdf6 sh -
[INFO]  Finding release for channel stable
[INFO]  Using v1.18.4+k3s1 as release
[INFO]  Downloading hash https://github.com/rancher/k3s/releases/download/v1.18.4+k3s1/sha256sum-arm.txt
[INFO]  Downloading binary https://github.com/rancher/k3s/releases/download/v1.18.4+k3s1/k3s-armhf
[INFO]  Verifying binary download
[INFO]  Installing k3s to /usr/local/bin/k3s
[INFO]  Creating /usr/local/bin/kubectl symlink to k3s
[INFO]  Creating /usr/local/bin/crictl symlink to k3s
[INFO]  Creating /usr/local/bin/ctr symlink to k3s
[INFO]  Creating killall script /usr/local/bin/k3s-killall.sh
[INFO]  Creating uninstall script /usr/local/bin/k3s-agent-uninstall.sh
[INFO]  env: Creating environment file /etc/systemd/system/k3s-agent.service.env
[INFO]  systemd: Creating service file /etc/systemd/system/k3s-agent.service
[INFO]  systemd: Enabling k3s-agent unit
Created symlink /etc/systemd/system/multi-user.target.wants/k3s-agent.service → /etc/systemd/system/k3s-agent.service.

[INFO]  systemd: Starting k3s-agent
ubuntu@rpi-k3s-worker1:~$ 
```


                                                                                     
                                               