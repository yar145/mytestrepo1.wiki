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
/usr/pgsql-13/bin/pg_ctl -D /opt/lib/pgsql/13/data -l logfile stop

exit
---------------------
vi /usr/lib/systemd/system/postgresql-13.service

edit
# Location of database directory
Environment=PGDATA=/opt/lib/pgsql/13/data/
wq!
systemctl enable postgresql-13

vi /etc/yum.repos.d/timescaledb.repo

[timescale_timescaledb]
name=timescale_timescaledb
baseurl=https://packagecloud.io/timescale/timescaledb/el/8/$basearch
repo_gpgcheck=1
gpgcheck=0
enabled=1
gpgkey=https://packagecloud.io/timescale/timescaledb/gpgkey
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
metadata_expire=300

yum update

yum install timescaledb-2-postgresql-13



sudo -u postgres psql

postgres=# SHOW config_file;
              config_file               
----------------------------------------
 /opt/lib/pgsql/13/data/postgresql.conf


cd /opt/lib/pgsql/13
timescaledb-tune --pg-config=/usr/pgsql-13/bin/pg_config --conf-path=/opt/lib/pgsql/13/data/postgresql.conf

systemctl restart  postgresql-13

rpm -Uvh https://repo.zabbix.com/zabbix/6.2/rhel/8/x86_64/zabbix-release-6.2-3.el8.noarch.rpm
dnf module switch-to php:7.4

