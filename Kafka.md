# DevOps Kafka training

***

## Prerequisites

* Three node (4 Gb per node recommended)
* Disk space (min 30GB per node)
* Ubuntu 20.04
* Kafka 2.6.2
* OpanJDK 11
* SSH access

***
Step 1 - Verifying prerequisites
1. On all instances you need to setup hosts files with FQDN names to resolve local DNS names on each node (as explained [here](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md#setting-the-fully-qualified-domain-name-fqdn)) and also remove this line 127.0.1.1<---->"node name"