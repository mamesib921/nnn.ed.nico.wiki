リポジトリの設定ファイル

/etc/yum.repos.d/

リポジトリの追加

$ yum localinstall http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm


yum install http://dev.mysql.com/get/mysql80-community-release-el8-1.noarch.rpm

yum list installed | grep mysql

yum remove mysql*