[root@ipa2 ~]# history 

localectl set-locale LANG=en_US.UTF-8     
yum install langpacks-en glibc-all-langpacks    
yum update -y     
yum install net-tools     
yum install mc     
systemctl status chronyd     
chronyc sources -v     
vi /etc/chrony.conf      
systemctl restart chronyd     
chronyc sources -v     
hostnamectl set-hostname --static ipa1.core.idenon.com    
vi /etc/hosts      
yum module enable idm:DL1    
yum distro-sync      
yum module install idm:DL1/dns    
sync       
exit       
hostnamectl set-hostname ipa2.core.idenon.com     
bash       
vi /etc/hosts      
less /etc/chrony.conf      
history       
chronyc sources -v     
vi /etc/resolv.conf      
nslookup io.com      
ping 172.16.0.8      
netstat -nr      
ping 172.16.8.1      
ping 172.16.0.1      
ssh 172.16.0.8      
ping 172.16.0/8      
ping 172.16.0.8      
nslookup io.com      
exit       
less /etc/hosts      
nslookup 172.16.8.8 172.16.0.8     
nslookup 172.16.0.8 172.16.0.8     
nslookup 172.16.8.8 172.16.0.8     
less /etc/resolv.conf      
ifconfig       
nslookup io.com 172.16.8.2     
nslookup io.com 8.8.8.8     
nslookup io.com 172.16.8.2     
nslookup io.com 172.16.8.1     
nslookup io.com 172.16.8.3     
nslookup io.com 172.16.8.4     
nslookup io.com 172.16.0.8     
ssh -i "itdep.pem" ubuntu@172.16.8.10    
exit       
ipa-replica-install --principal admin --admin-password    
ipa-replica-install --principal admin --admin-password key4admin   
systemctl       
systemctl stop firewalld     
systemctl disable firewalld     
ipa-replica-install --principal admin --admin-password key4admin   
ipa-replica-install --help      
ipa-ca-install --help      
ipa-ca-install       
top       
ipa-kra-install       
ipa-dns-install --help      
ipa-dns-install       
ipa-dns-install --help      
ipa-kra-install --help      
ipa-server-install --help      
exit       
ipa-server-install --uninstall      
less /etc/resolv.conf      
vi /etc/resolv.conf      
nslookup ipa1.core.idenon.com      
nslookup idenon.com      
ipa-server-install --help      
ipa-replica-install --help      
history       
ipa-replica-install --principal admin --admin-password key4admin --setup-ca --setup-kra --setup-dns
ipa-replica-install --principal admin --admin-password key4admin --setup-ca --setup-kra --setup-dns
ipa-replica-install --principal admin --admin-password key4admin --setup-ca --setup-kra 
systemctl       
systemctl stop iptables     
systemctl disable iptables     
ipa-replica-install --principal admin --admin-password key4admin --setup-ca --setup-kra 
less /etc/resolv.conf      
ipa-dns-install --help      
ipa-dns-install       
ipa-dns-install --ip-address=172.16.0.8      
less /etc/resolv.conf      
less /etc/named.conf      
nslookup www.cisco.com      
less /etc/resolv.conf      
ipa-server-install --uninstall      
ipa-replica-manage --help      
kinit admin      
kinit       
ipa       
ipa       
ipa-replica-manage --help      
ipa-replica-manage       
ipa-replica-manage list 

------ ipa1
localectl set-locale LANG=en_US.UTF-8     
yum install langpacks-en glibc-all-langpacks    
yum update -y     
yum install net-tools     
yum install mc     
systemctl status chronyd     
chronyc sources -v     
vi /etc/chrony.conf      
systemctl restart chronyd     
chronyc sources -v     
hostnamectl set-hostname ipa1.core.idenon.com     
vi /etc/hosts      
yum module enable idm:DL1    
yum distro-sync      
yum module install idm:DL1/dns    
systemctl stop firewalld     
systemctl disable firewalld     
ipa-server-install --allow-zone-overlap      
cp /root/cacert.p12 ~ec2-user/     
cd /etc/named/      
vi ipa-options-ext.conf      

allow-recursion { trusted_network; };
allow-query-cache { trusted_network; };
vi ipa-ext.conf 
acl "trusted_network" {
   localnets;
   localhost;
   234.234.234.0/24;
   172.16.0.0/12;
};


   37  systemctl restart named-pkcs11
   39  history  > ~ec2-user/history-ipa1-installed-1


