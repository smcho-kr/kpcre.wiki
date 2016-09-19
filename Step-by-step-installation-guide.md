Step by step installation guide on CentOS 7

1) (as root) update your rpm packages and boot from the latest kernel.

    [root@localhost ~]# yum update
    [root@localhost ~]# reboot

2) install the necessary development tools, in case you don't already have them installed.

    [root@localhost ~]# yum groupinstall "Development Tools"

3) get the source code from the repository, it will create "kpcre" directory.

    [root@localhost ~]# git clone https://github.com/xnsystems/kpcre.git

4) change directory to kpcre, build the kernel modules and install them.

    [root@localhost ~]# cd kpcre
    [root@localhost ~]# make modules modules_install

5) execute "iptables" like the below.

    [root@localhost ~]# iptables -A INPUT -p icmp -m string --string "/ABCD.+/i" --algo regex -j DROP

6) it will get no replies because the ping packets contain "ABCDEFG.." in the payload.

    [root@localhost ~]# ping -s 1400 127.0.0.1

7) it will get ping replies because the ping packets don't contain "ABCDEFG..." in the payload. 

    [root@localhost ~]# ping 127.0.0.1