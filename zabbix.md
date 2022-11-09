## HTTPS by NGNX


mkdir /etc/nginx/certs

chmod 750 certs

cd certs

openssl req -newkey rsa:2048 -nodes -keyout zabbix.key -x509 -days 3650 -out zabbix.crt -subj "/CN=bazix"

chmod 0400 zabbix.key

chmod 0400 zabbix.crt

mv /etc/nginx/conf.d/zabbix.conf    /etc/nginx/conf.d/zabbix-ssl.conf

vi /etc/nginx/conf.d/zabbix.conf
server {
	listen 80;
	return 301 https://$host$request_uri;
}

vi /etc/nginx/conf.d/zabbix-ssl.conf

server {
        listen          443 ssl default_server;
        server_name     _;

	ssl	on;
	ssl_certificate		 /etc/nginx/certs/zabbix.crt;
	ssl_certificate_key 	 /etc/nginx/certs/zabbix.key;



nginx -t
systemctl restart nginx

----------------------------------------
 blkid /dev/nvme1n1p1
 vi /etc/fstab 


dnf module disable postgresql
dnf install https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
 yum update -y
[root@zabbix ~]# dnf --repo pgdg13 install postgresql13-server postgresql13 

[root@zabbix ~]# chown -R postgres.postgres /opt/lib/pgsql
[root@zabbix ~]# chmod -R 700 /opt/lib/pgsql


[root@zabbix ~]# su postgres

---------------------
/usr/pgsql-13/bin/initdb -D /opt/lib/pgsql/13/data --encoding UTF8
cd /tmp
/usr/pgsql-13/bin/pg_ctl -D /opt/lib/pgsql/13/data -l logfile start





