
# References

Followed mostly this tutorial https://linuxconfig.org/how-to-install-kubernetes-on-ubuntu-20-04-focal-fossa-linux

# Objectives

* Get more hindsight on Kubernetees with hands-on by build my own test custom controller.
* Use cheap Home Lab based on Raspberry in order to have access any time.

# Lab Details:

So far, I have two Raspberry on my home network:

    Raspberry pi4b / 4gbps memory ==> kubernetees master
    Raspberry pi2 / 1 Gbps memory ==> kubernetees worker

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