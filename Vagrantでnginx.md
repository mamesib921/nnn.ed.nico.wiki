$ mkdir webserver

$ cd webserver

$ vagrant init centos/7


$ vi Vagrantfile

$ vagrant up

http://nginx.org/en/linux_packages.html#RHEL-CentOS


[vagrant@localhost ~]$ sudo systemctl start nginx

[vagrant@localhost ~]$ sudo systemctl enable nginx