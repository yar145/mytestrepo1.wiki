[Installing NGINX Open Source](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/)

[How to Install and Configure Nginx Webserver on Oracle Linux 8](https://www.atlantic.net/vps-hosting/how-to-install-and-configure-nginx-webserver-on-oracle-linux-8/)


[TCP/UDP Load Balancing with NGINX: Overview, Tips, and Tricks](https://www.nginx.com/blog/tcp-load-balancing-udp-load-balancing-nginx-tips-tricks/)

[Module ngx_stream_geoip_module](https://nginx.org/en/docs/stream/ngx_stream_geoip_module.html)

[How to Configure NGINX as TCP/UDP Load Balancer in Linux](https://www.linuxtechi.com/configure-nginx-tcp-udp-loadbalancer-linux/)


 apt install nginx libnginx-mod-stream
 vi /etc/nginx/nginx.conf 
 systemctl restart nginx 

 tail -n 30 -vf /var/log/nginx/stream-access.log 

cat /etc/nginx/nginx.conf

user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
	worker_connections 768;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	include /etc/nginx/conf.d/*.conf;

}





stream {
	log_format combined '$remote_addr - - [$time_local] $protocol $status $bytes_sent $bytes_received $session_time "$upstream_addr"';
	access_log /var/log/nginx/stream-access.log combined;
	upstream pos_eximTS {
		server 1.2.3.4:1210;
	}
	upstream pos_eximNS {
                server 1.2.3.4:1200;
        }
	server {
		listen 1210;
		proxy_pass pos_eximTS;
	}
	server {
                listen 1200;
                proxy_pass pos_eximNS;
        }

}


[How to Install an SSL/TLS Certificate In Nginx (OpenSSL)](https://www.thesslstore.com/knowledgebase/ssl-install/nginx-ssl-installation/)
You need to link the two certificates (or “Concatenate” them) into a single file by entering the command below:
cat your_domain_name.crt Intermediate.crt >> bundle.crt


[Module ngx_stream_proxy_module](http://nginx.org/en/docs/stream/ngx_stream_proxy_module.html#proxy_ssl)


[Cisco Secure Firewall 7.1 Release - Deployment with AWS Gateway Load Balancer](https://www.youtube.com/watch?v=EuXrVc2hpNk&ab_channel=CiscoSecureFirewall)
