# Mini-HPCC <img align="right" width="100" height="100" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Logos/RubusThicket.bmp">                                                              

This project is for the Advanced Computer Engineering course at the University of Greenwich. 

The RubusThicket is primarily built and operated to crack WPA Passphrases, with the aim to see how parallel processing and job division can improve the time taken to find the correct passphrase from the supplied hash and SSID, in other words, a brute force attack.

**RubusThicket etymology**

The colloquial term for a group of machines networked together is the Cluster, in terms of High-performance computing. So as I am constructing a Raspberry Pi Cluster, I thought I'd give it a name. Raspberry is part of the plant genus *Rubus* and raspberries grow on *Thickets*. Which is also the idea behind the raspberry logo. Three Raspberries joined together.  

The all scripts are written in bash, and no 3rd party HPC software has been used - [Debian High Performance Computing associated software](https://wiki.debian.org/HighPerformanceComputing). The goal here was for me to learn how to do Cluster Provisioning, Cluster Management, Cluster Monitoring, Scheduling, Kernel Patches & Userspace. 

The Wiki contains all scripts used in the creation of the Mini-HPCC 'RubusThicket' and the list of packages used for networking scanning, NFS and BC in the Wiki page [Programming Steps for Mini HPCC 'RubusThicket'](https://github.com/CompEng0001/Mini-HPCC/wiki/Programming-Steps-for-Mini-HPCC-'RubusThicket'), the list is also here for convenience too:
- [nfs-kernel-server](https://linux.die.net/man/5/nfs) needed to create a shared storage area
- [nmap](https://linux.die.net/man/1/nmap) is for detecting whether the ComputeNodes have acquired the correct IP address
- [bc](https://linux.die.net/man/1/bc) will be used to convert nanoseconds to seconds and milliseconds ie 109000000 -> 1090.00

Test the [time conversion](https://repl.it/@CompEng001/TimeConversion) script yourself. 

Please use the contents navigation on the right top-to-bottom in order of precedence
 
## Author
Richard Blair ([CompEng0001](https://github.com/CompEng0001))