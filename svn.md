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

[nstalling and Configuring Subversion for Version Control](https://docs.oracle.com/en/middleware/fusion-middleware/12.2.1.3/maven/installing-and-configuring-subversion-version-control.html#GUID-6AB30715-4589-4570-8F8F-0B1AF9262AE2)

[How to backup and restore all the source code in svn?](https://stackoverflow.com/questions/1403115/how-to-backup-and-restore-all-the-source-code-in-svn)
6

This is what I use:

#!/bin/bash

mkdir /tmp/backup_svn

for dir in /var/www/svn/*/
    do
        dir=${dir%*/}
        svnadmin dump "${dir}" > "/tmp/backup_svn/${dir##*/}.dmp"
    echo "--- Dump ${dir##*/} done!"
done
To restore the dump you need to create de repo folder before:

svnadmin create /var/www/svn/test
And them:

svnadmin load /var/www/svn/test/ < /tmp/backup_svn/test.dmp
This method will restore all revisions/tags/branches in your repository.


[SVN Repositories Backup and Restore](https://www.saas-secure.com/svn-hosting/svn-dump-restore.html)

[Install Apache Subversion on Ubuntu 20.04](https://www.vultr.com/docs/install-apache-subversion-on-ubuntu-20-04/)

[How to Install and Configure Apache Subversion(SVN) In Linux?](https://www.geeksforgeeks.org/how-to-install-and-configure-apache-subversionsvn-in-linux/)

[Installing an SVN Server](https://product-help.schneider-electric.com/Machine%20Expert/V1.1/en/codesys_svn/topics/_svn_server.htm)

[Configuring Apache for Subversion](https://codebeamer.com/cb/wiki/32850)

[Repositories access control with apache, mod_dav_svn and mod_perl](https://codebeamer.com/cb/wiki/32850)



## Examining History

[Examining History](https://svnbook.red-bean.com/en/1.7/svn.tour.history.html)


### how extract previous versions of those files

[How do I view an older version of an SVN file?](https://stackoverflow.com/questions/4218859/how-do-i-view-an-older-version-of-an-svn-file)

svn update -r 666 file

to compare the file of the current working revision with the same file of another revision.

$ svn diff -r34 file

To directly answer the question of how to "get a copy of that file":

svn cat -r 666 file > file_r666

[SVN Getting all revisions of a file](https://superuser.com/questions/160054/svn-getting-all-revisions-of-a-file)


[Subversion Apache LDAP](https://www.port389.org/docs/389ds/howto/howto-subversion-apache-ldap.html)



## USVN

[User-Friendly USVN ](https://www.usvn.info/)

[User-friendly SVN](https://github.com/usvn/usvn)
[usvn github](https://github.com/usvn/usvn/wiki/Installation)

[PHP Packages for Oracle Linux](https://yum.oracle.com/oracle-linux-php.html#UpdatingPHP)

[USVN installation](https://fan0o.wordpress.com/2012/10/24/usvn-installation/)

[How to Install Subversion & USVN (Apache SVN) on CentOS 8](https://unixcop.com/how-to-install-subversion-usvn-apache-svn-on-centos-8/)

[Install Apache Subversion & USVN on CentOS 7](https://www.centlinux.com/2018/07/apache-subversion-usvn-install-on-centos-7.html)

# mv usvn-1.0.7 usvn
# cd usvn
# mkdir files
# chmod -R g+w {public,config,files}
# chgrp -R apache /var/www/html/usvn
# semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/usvn/public(/.*)?"
# semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/usvn/config(/.*)?"
# semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/usvn/files(/.*)?"
# restorecon -R /var/www/html/usvn

**how to switch apache  back to prefork MPM oracle linux 8**

To switch to prefork MPM on Apache/2.4.7 (like the previous version of Apache), do this in /etc/httpd/conf/httpd.conf:

LoadModule mpm_prefork_module modules/mod_mpm_prefork.so   
#LoadModule mpm_event_module modules/mod_mpm_event.so

[mod_php missing from /etc/httpd/modules after installing it](https://unix.stackexchange.com/questions/730771/mod-php-missing-from-etc-httpd-modules-after-installing-it)
0

Since EL-8, php-fpm is used by default

mod_php is still provided, but need to switch apache to use old "prefork" MPM (bad for performance and security)

Since EL-9, mod_php is not more provided (in official Repository)

Using php-fpm, you can't use php_value in apache configuration, but you have to use it in pool configuration (/etc/php-fpm.d/www.conf for the default one)

You also cannot use php_value in .htaccess file, but you have to use the .user.ini file.



[how use import script which in path '/usvn/library/tools/usvn-import-svn-repositories.php #61](https://github.com/usvn/usvn/issues/61)



## zend

[LDAP Authentication](https://docs.zendframework.com/zend-authentication/adapter/ldap/)

[Introduction to Zend\Ldap](https://zf2-docs.readthedocs.io/en/latest/modules/zend.ldap.introduction.html)

## Subversion with LDAP

[Subversion with LDAP](https://odo.lv/Recipes/SubversionWithLDAP)

Install SVN and activate authentication modules:

apt-get install subversion libapache2-svn
a2enmod ldap
Add a virtual directory to Apache with LDAP configuration in /etc/apache2/mods-available/dav_svn.conf:

<Location "/svn">
    DAV svn
    SVNParentPath /home/svn
    AuthType Basic
    AuthBasicProvider ldap
    AuthName "Subversion repository"
    AuthzLDAPAuthoritative off
    AuthLDAPURL "ldap://RIGDC1001.GDNEurope.com:389/dc=GDNEurope,dc=com?sAMAccountName?sub?(objectClass=*)
    AuthLDAPBindDN  "Name Surname"
    #AuthUserFile /etc/svn-passwd
    AuthLDAPBindPassword user-password
# uncomment this to allow anonymous "checkout".
#<LimitExcept GET PROPFIND OPTIONS REPORT>
    Require valid-user
#</LimitExcept>
    AuthzSVNAccessFile /etc/svn-acl
</Location>
AuthLDAPBindDN, AuthLDAPBindPassword - used to connect to AD

restart Apache:

/etc/init.d/apache2 restart
Create a subversion repository, if you haven't done it previously;
Now you can access SVN using your domain login (name.surname, password).

[LDAP авторизация в SVN с помощью Apache](https://habr.com/ru/articles/73403/)

[Subversion Apache LDAP](https://www.port389.org/docs/389ds/howto/howto-subversion-apache-ldap.html)


<---------------     /etc/httpd/conf.d/svn-ldap.conf    -------------->    
<IfDefine SVN>
 # Work around authz and SVNListParentPath issue    
 RedirectMatch ^(/svn)$ $1/    
 # Enable Subversion logging    
 CustomLog logs/svn_logfile "%t %u %{SVN-ACTION}e" env=SVN-ACTION    
 # Load Subversion Apache Modules    
  <IfModule !mod_dav_svn.c>
   LoadModule dav_svn_module       modules/mod_dav_svn.so    
  </IfModule>
  <IfDefine SVN_AUTHZ>
    <IfModule !mod_authz_svn.c>
     LoadModule authz_svn_module     modules/mod_authz_svn.so    
    </IfModule>
  </IfDefine>
  <Location /svn>
  # Enable Subversion    
  DAV svn    
  # Require SSL    
  # See NOTE #1 for explanation    
  # RequireSSL    
  # Directory containing all repository for this path    
  SVNParentPath /svn    
  # List repositories colleciton    
  SVNListParentPath On    
  # Enable WebDAV automatic versioning    
  SVNAutoversioning On    
  # Repository Display Name    
  SVNReposName "Subversion Repository"    
  # Do basic password authentication in the clear    
  AuthType Basic    
  # The name of the protected area or "realm"    
  AuthName "Subversion Repository"    
  # Make LDAP the authentication mechanism    
  AuthBasicProvider ldap    
  # Make LDAP authentication is final    
  AuthzLDAPAuthoritative on    
  # Bind LDAP server using 'svn' account    
  AuthLDAPBindDN "uid=svn,CN=sysaccounts,CN=etc,DC=example,DC=com"    
  # This is the password for the AuthLDAPBindDN user    
  AuthLDAPBindPassword password    
  # The LDAP query URL -- NOTE: LDAP using SSL    
  AuthLDAPURL "ldaps://ipa.example.com/CN=users,CN=accounts,DC=example,DC=com?uid,nsAccountLock?sub?(ObjectClass=*)"    
  # Not exactly sure if this does anything...    
  # See NOTE #2 for explanation    
  Require ldap-attribute nsAccountLock!="true"    
  # Require a valid user    
  Require valid-user    
  # Authorization file    
  AuthzSVNAccessFile /svn/svn.acl    
  </Location>
  <Directory /svn>
   Options +Indexes FollowSymLinks    
   AllowOverride All    
   Order Allow,Deny    
   Allow from all    
  </Directory>
</IfDefine>

