**Summary on how I created two Virtual Machines and installed Linux on both.**
 
1. I first ran the Oracle VM virtual-Box manager
2. Clicked on New
3.Chose a name for my machine (Study)(Study2) and type of OS(Operating System) in this case I chose Linux
4. Chose memory size (2048mb)
5.Created a Virtual Hard drive
6.Chose a Virtual-Box Disk Image (VDI) as my hard drive type
7.I then selected the option dynamically allocated
8. I set the size to 8gb as file size and study as its location
9.And the virtual machine was ready to be created
10. I returned to the Virtual-box manager and clicked on the option Start
11. I chose a virtual optical disk file from my "HOME" directory and then I started installation
12 .I selected the option install without graphical
13. Set the language for the installation process to English
14. Set my location to Other, Africa and then Ghana.
15. Set my country to base default locale settings on United States - en_US.UTF-8
16. Set my Keyboard's key-map to use to American English 
17. There series of components and drivers loaded
18. I then chose "Study" as my Host name
19. I chose study.prince.lcl as my Domain name
20. I then set my root password , entered my full name, username and password.
21. I then set up my partition, chose Guided- use entire disk option, chose my VBOX HARDDISK, chose the option "All files in one partition" and then wrote changes to the disks.
22. Installation of base system started , chose not to install additional packages and also not install a network mirror, installed ssh server and print server.
23.I installed the GRUB boot loader to the master boot record and my systems were ready.


 Additional Information | Virtual machine 1 - study1 | Virtual machine 2 - study2 |
----------------------- |----------------------------|----------------------------|
Hostname --fqdn | study.prince.lcl | study2.prince.lcl |
uname -a        | Linux study 3.2.0-4 amd64 #1 SMP Debian 3.2.46-1 x86_64 GNU/LINUX | Linux study2 3.2.0-4 amd64 #1 SMP Debian 3.2.46-1 x86_64 GNU/LINUX |
/sbin/ifconfig eth0 | Link encap:Ethernet  HWaddr 08:00:27:15:26:ff | Link encap:Ethernet  HWaddr 08:00:27:19:e0:c0|
|                  |UP BROADCAST MULTICAST  MTU:1500  Metric:1  |UP BROADCAST MULTICAST  MTU:1500  Metric:1 |
|    |  RX packets:42 errors:0 dropped:0 overruns:0 frame:0| RX packets:41 errors:0 dropped:0 overruns:0 frame:0|
|    | TX packets:0 errors:0 dropped:0 overruns:0 carrier:0|TX packets:0 errors:0 dropped:0 overruns:0 carrier:0|
|    |  collisions:0 txqueuelen:1000 |collisions:0 txqueuelen:1000 |
|    | RX bytes:2188 (21.1 KIB)  TX bytes:7058 6.8 KIB)| RX bytes: 1642(1.6 KIB)  TX bytes: 6756(6.5 KIB)|
                 

                             df -h  on both machines
| Virtual machine 1 - study1 |                            |Virtual machine 2 - study2 |
-----------------------------|----------------------------|---------------------------|
|Filesystem     |Size  Used Avail Use% Mounted on |       
|---------------|---------------------------------|
|rootfs         | 7.6G  926M  6.3G 13% /          | 7.6G  926M  6.3G 13% /
|udev           | 10M     0   10M   0% /dev       | 10M     0   10M   0% /dev 
|tmpfs          | 7.6G  926M  6.3G 13% /          | 7.6G  926M  6.3G 13% /
|/dev/disk/by-uuid/78490ed3-dda4-4515-b53e-6c63f3cc5aad  |7.6G  926M  6.3G 13% / | 7.6G  926M  6.3G 13% / |
|tmpfs          | 5 .0M    0   5.0M  0% /run/lock | 5.0M    0   5.0M  0% /run/lock 
|tmpfs          | 480M    0   480M  0% /run/shm   | 480M    0   480M  0% /run/shm 



                      
         




