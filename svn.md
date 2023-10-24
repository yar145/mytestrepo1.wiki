[Install Apache Subversion (SVN) on CentOS 8 / RHEL 8](https://computingforgeeks.com/install-apache-subversion-svn-on-centos-rhel-8)

sudo dnf install subversion mod_dav_svn

sudo vi /etc/httpd/conf.d/subversion.conf
<Location /svn>
   DAV svn
   SVNParentPath /var/www/svn
   AuthType Basic
   AuthName "Apache SVN Repositories"
   AuthUserFile /etc/svn/svn-auth
   Require valid-user
</Location>
sudo mkdir /var/www/svn /etc/svn/

cd /var/www/svn
sudo svnadmin create myrepo
sudo chown -R apache.apache myrepo
sudo semanage fcontext -a -t  httpd_sys_content_t "/var/www/svn(/.*)?"
sudo touch /etc/svn/svn-auth
$ sudo htpasswd -cm /etc/svn/svn-auth computingforgeeks
New password: <Enter-password>
Re-type new password: <Confirm-password>
Adding password for user computingforgeeks
sudo chown root:apache /etc/svn/svn-auth
sudo chmod 640 /etc/svn/svn-auth
sudo htpasswd -m /etc/svn/svn-auth user2
sudo htpasswd -m /etc/svn/svn-auth user3
sudo htpasswd -m /etc/svn/svn-auth user4
sudo systemctl enable --now httpd
sudo systemctl restart httpd
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
Open your web browser and type [http://server_ip_or_hostname/svn/myrepo](https://computingforgeeks.com/)
