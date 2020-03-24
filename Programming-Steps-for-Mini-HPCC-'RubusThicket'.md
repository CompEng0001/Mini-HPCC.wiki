# Introduction <img align="right" width="100" height="100" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Logos/RubusThicket.bmp">     
This page contains the steps taken to setup the HeadNode(Node01) and ComputeNodes(Node02 & Node03).
## OS 
You'll need to get an image of Raspberry Pi (without desktop), so download [Noobs](https://www.raspberrypi.org/downloads/noobs/) and during the installation process on the Pi connect to the internet (Wi-Fi or Ethernet) and you'll have access to a selection of alternative operating systems which are then downloaded from the internet and installed.

## Contents
- [Node01](#Node01)
  - [Node01 HostName](#node01-hostname)
  - [Node01 Hosts](#node01-hosts)
  - [Node01 Packages](#node01-packages)
  - [Node01 HPCC and POE Network](#node01-hpcc-and-poe-network)
  - [Node01 SSH Passwordless](#node01-ssh-passwordless)
  - [Node01 ClusterControls Directory](#node01-clustercontrols-directory)
  - [Node01 NFS Storage Creation](#node01-nfs-storage-creation)
  - [Node01 Alias Commands](#node01-alias-commands)

- [Compute Nodes](#compute-nodes)
  - [Compute Nodes HostName](#compute-nodes-hostname)
  - [Compute Nodes Hosts](#compute-nodes-hosts)
  - [Compute Nodes Network](#compute-nodes-network) 
  - [Compute Nodes Packages](#compute-nodes-packages)
  - [Compute Nodes Shared Network Storage](#compute-nodes-shared-network-storage)
  - [Compute Nodes SSH Passwordless](#compute-nodes-ssh-passwordless)
  - [Compute Nodes ClusterControls Directory](#compute-nodes-clustercontrols-directory)

## Node01
Here is the code that is needed to setup the Head Node (Node01)

### Node01 HostName
```bash
       sudo /etc/hostname
		Node01
```
### Node01 Hosts
```bash
       sudo /etc/hosts
		192.168.1.1 Node01
		192.168.1.2 Node02
		192.168.1.3 Node03
```

### Node01 Packages
I'll assume here that you are aware of how to connect a Pi to the internet over ethernet or WiFi, if not follow the [raspberrypihq](https://raspberrypihq.com/how-to-connect-your-raspberry-pi-to-wifi/) way of doing it, then do the below...
```bash
       sudo apt-get update
       sudo apt-get install nfs-kernel-server 
       sudo apt-get install nmap
       sudo apt-get install bc
       sudo apt-get install ffmpeg
```
- [nfs-kernel-server](https://linux.die.net/man/5/nfs) needed to create a shared storage area
- [nmap](https://linux.die.net/man/1/nmap) is for detecting whether the ComputeNodes have acquired the correct IP address
[bc](https://linux.die.net/man/1/bc) will be used to convert nanoseconds to seconds and milliseconds ie 109000000 -> 1090.000

- [ffmpeg](https://linux.die.net/man/1/ffmpeg) is the package used to screen record on the Mini HPCC 'RubusThicket'

### Node01 HPCC and POE Network
To setup HPCC network
```bash
       sudo /etc/network/interfaces
		auto eth0
		allow-hotplug eth0
		iface eth0 inet static
		        address 192.168.1.1
		        netmask 255.255.255.0
```
Using Multihosting Node01 will be able to connect to the DLINK 1100, this gives access to the power management for such as actions as [STONITH](https://en.wikipedia.org/wiki/STONITH) "Shoot The Other Node In The Head" 
```bash
       sudo /etc/network/interfaces
		auto eth0:0
		allow-hotplug eth0:0
		iface eth0:0 inet static
		        address 10.90.90.2
		        netmask 255.0.0.0
```

### Node01 SSH Passwordless
Now to create Secure Shell (ssh) passwordless capabilities
```bash
       ssh-keygen
```
Once the other ComputeNodes have been setup you can share the ssh key like this 
```bash
       ssh_copy_id pi@Node02
       ssh_copy_id pi@Node03
```
### Node01 ClusterControls Directory
```bash
       mkdir ClusterControls/
       mkdir ClusterControls/admin/
       mkdir ClusterControls/Jobs/
```
### Node01 NFS Storage Creation
We need to setup a shared storage area on the network
```bash 
        sudo fdisk -l
        sudo mkdir /mnt/nfs
	sudo chown -R pi:pi /mnt/nfs

	sudo /etc/init.d/rpcbind restart
	sudo /etc/init.d/nfs-kernel-server restart
	sudo exportfs -r
	sudo nano /etc/exports
		/mnt/nfs        192.168.1.0/24(rw,sync,no_subtree_check,root_squash)
	sudo /etc/init.d/rpcbind restart
	sudo /etc/init.d/nfs-kernel-server restart 

        mkdir /mnt/nfs/Backups
        chmod 777 /mnt/nfs/Backups
        mkdir /mnt/nfs/Node02
        chmod 777 /mnt/nfs/Node02
        mkdir /mnt/nfs/Node03
        chmod 777 /mnt/nfs/Node03
        mkdir /mnt/nfs/Release
        chmod 777 /mnt/nfs/Release
        mkdir /mnt/nfs/Results
        chmod 777 /mnt/nfs/Results
        mkdir /mnt/nfs/Testing
        chmod 777 /mnt/nfs/Testing
        mkdir /mnt/nfs/Utilities
        chmod 777 /mnt/nfs/Utilities  
```
### Node01 Alias Commands
We can make some Alias commands to for our HeadNode to use, this is useful as we don't want to be writing out the full file path each time we want to run the scripts, append the below to the end of the file.
```bash
       sudo nano .bashrc
                alias Node02="ssh pi@Node02"
		alias Node03="ssh pi@Node03"
		alias OnlineNodes="bash ClusterControls/OnlineNodes.sh"
		alias SDCluster="bash ClusterControls/admin/ShutdownCluster.sh"
		alias RBCluser="bash ClusterControls/admin/RebootCluster.sh"
		alias CSSTATS="bash ClusterControls/admin/ClusterSystemStats.sh"
		alias TNOTIFIER="bash ClusterControls/Jobs/TaskNotification.sh"
		alias RunJob="bash ClusterControls/Jobs/MulitCore.sh"
                alias PreCalc="bash ClusterControls/Jobs/PreCalculation.sh"
                alias Time="bash /mnt/nfs/Utilities/ConvertFromSeconds.sh"
                alias WhereAmI="bash /mnt/nfs/Utilities/WhereAmI.sh"
                alias JCANCEL="bash /mnt/nfs/Utilities/ClearJobs.sh"
                alias ConfigEdit="nano /mnt/nfs/Release/Cracker.config"
                alias ConfigCat="cat /mnt/nfs/Release/Cracker.config"


		
```


## Compute Nodes 

### Compute Nodes HostName
Node02
```bash
       sudo /etc/hostname
		Node02
```
Node03
```bash
       sudo /etc/hostname
		Node02
```
### Compute Nodes Hosts
```bash
       sudo /etc/hosts
		192.168.1.1 Node01
		192.168.1.2 Node02
		192.168.1.3 Node03
```
### Compute Nodes Network
Node02
```bash
       sudo /etc/network/interfaces
		auto eth0
		allow-hotplug eth0
		iface eth0 inet static
		        address 192.168.1.2
		        netmask 255.255.255.0
```
Node03
```bash
       sudo /etc/network/interfaces
		auto eth0
		allow-hotplug eth0
		iface eth0 inet static
		        address 192.168.1.3
		        netmask 255.255.255.0
```

### Compute Nodes Packages
I'll assume here that you are aware of how to connect a Pi to the internet over ethernet or WiFi, if not follow the [raspberrypihq](https://raspberrypihq.com/how-to-connect-your-raspberry-pi-to-wifi/) way of doing it, then do the below...
```bash
       sudo apt-get update
```

### Compute Nodes SSH Passwordless
```bash
       ssh-keygen      
```
Open
```bash
       sudo nano /etc/ssh/sshd.config
```
Find and comment #
```bash
       #PermitRootLogin prohibit-password
```
Add on a new line
```bash	
       PermitRootLogin yes
```

### Compute Nodes Shared Network Storage
Now we can create a connection to the shared network storage
```bash
   sudo mkdir /mnt/nfs
	sudo chown -R pi:pi /mnt/nfs
	sudo mount 192.168.1.1:/mnt/nfs /mnt/nfs
	sudo nano /etc/ftabs
		192.168.1.1:/mnt/nfs    /mnt/nfs   nfs   rw,relatime,vers=4.1,clientaddr=192.168.1.#,addr=192.168.1.1

```

### Compute Nodes ClusterControls Directory
On both Computes Nodes create the directories below
```bash
        mkdir ClusterControls
        mkdir ClusterControls/Jobs
```


