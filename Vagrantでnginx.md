$ mkdir webserver

$ cd webserver

$ vagrant init centos/7


$ vi Vagrantfile

$ vagrant up

http://nginx.org/en/linux_packages.html#RHEL-CentOS


[vagrant@localhost ~]$ sudo systemctl start nginx

[vagrant@localhost ~]$ sudo systemctl enable nginx


Guest Additionsのインストール

$ vagrant plugin install vagrant-vbguest

$ vagrant reload

$ vagrant vbguest

Vagrantfileの修正

config.vm.synced_folder "./www", "/var/www", owner: "nginx", group: "nginx"

$ vagrant reload

[vagrant@localhost ~]$ sudo vi /etc/nginx/conf.d/default.conf

root   /usr/share/nginx/html;⇒root   /var/www;

[vagrant@localhost ~]$ sudo systemctl restart nginx

SELinuxの無効化

[vagrant@localhost ~]$ sudo setenforce 0

[vagrant@localhost ~]$ sudo vi /etc/selinux/config

SELINUX=enforcing⇒SELINUX=disabled

$ echo "This is a test message." > www/index.html
