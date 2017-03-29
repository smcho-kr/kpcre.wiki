#1. Installation guide on CentOS

1) (as root) update your rpm packages and boot from the latest kernel.

    [root@localhost ~]# yum update
    
    [root@localhost ~]# reboot

2) install the necessary development tools, in case you don't already have them installed.

    [root@localhost ~]# yum groupinstall "Development Tools"

3) get the source code from the repository, it will create "kpcre" directory.

    [root@localhost ~]# git clone https://github.com/xnsystems/kpcre.git

4) change directory to kpcre, build the kernel modules and install them.

    [root@localhost ~]# cd kpcre
    
    [root@localhost kpcre]# make modules modules_install

5) invoke "iptables" like the below.

    [root@localhost ~]# iptables -I INPUT -p icmp -m string --string "/ABCD.+/i" --algo regex -j DROP

6) This will get no replies because the ping packets contain "ABCDEFG.." in the payload.

    [root@localhost ~]# ping -s 1400 127.0.0.1

7) This will get replies because the ping packets don't contain "ABCDEFG..." in the payload. 

    [root@localhost ~]# ping 127.0.0.1


#2. Installation guide on Ubuntu

1) (as root) update your deb packages and boot from the latest kernel.

    root@ubuntu:\~# apt-get update
    
    root@ubuntu:\~# apt-get upgrade
    
    root@ubuntu:\~# reboot

2) install git, in case you don't already have it installed.

    root@ubuntu:\~# apt-get install git

3) get the source code from the repository, it will create "kpcre" directory.

    root@ubuntu:\~# git clone https://github.com/xnsystems/kpcre.git

4) change directory to kpcre, build the kernel modules and install them.

    root@ubuntu:\~# cd kpcre
    
    root@ubuntu:\~/kpcre# make modules modules_install

5) invoke "iptables" like the below.

    root@ubuntu:\~# iptables -I INPUT -p icmp -m string --string "/ABCD.+/i" --algo regex -j DROP

6) This will get no replies because the ping packets contain "ABCDEFG.." in the payload.

    root@ubuntu:\~# ping -s 1400 127.0.0.1

7) This will get replies because the ping packets don't contain "ABCDEFG..." in the payload. 

    root@ubuntu:\~# ping 127.0.0.1