[Zimbra Collaboration Administrator Guide](https://zimbra.github.io/documentation/zimbra-10/adminguide.html#monitoring_zcs_servers)

[Server Monitoring problem](https://forums.zimbra.org/viewtopic.php?t=65256)

/opt/zimbra/libexec/zmstatuslog
grep STATUS /var/log/zimbra-stats.log


[Step to rebuild crontab file of zimbra user](https://wiki.zimbra.com/wiki/Step_to_rebuild_crontab_file_of_zimbra_user)



How to Start, Stop and Restart Zimbra Service
zmcontrol start
zmcontrol stop

Check Zimbra service status
su – zimbra
zmcontrol status


[How do I assign a static DNS server to the EC2 instance that persists during reboot?](https://repost.aws/knowledge-center/ec2-static-dns-ubuntu-debian)
(Amazon Linux, Ubuntu, or RHEL). How do I assign a static DNS server to the EC2 instance that persists during reboot?

1.    Create the /etc/NetworkManager/conf.d/90-dns-none.conf file with the following content:
[main]
dns=none
2.    Reboot the instance, and then populate the /etc/resolv.conf file manually.

[zmprov (Provisioning)](http://docs.zimbra.com/docs/ne/8.6.0/administration_guide/wwhelp/wwhimpl/js/html/wwhelp.htm#href=860_admin_ne.zmprov_(Provisioning).html)




[SplitDNS](https://wiki.zimbra.com/wiki/Split_DNS)
[DNS caching service (dnscache)](https://wiki.zimbra.com/wiki/DNS_caching_service_(dnscache))

zmprov gs `zmhostname` zimbraServiceEnabled zimbraServiceInstalled
zmprov ms `zmhostname` -zimbraServiceEnabled dnscache
zmprov ms `zmhostname` -zimbraServiceInstalled dnscache


[How to Zimbra Split DNS with dnsmasq](How to Zimbra Split DNS with dnsmasq)


## SPF, DKIM and DMARC

/opt/zimbra/libexec/zmdkimkeyutil -a -d example.com

Updating DNS
On cPanel UI it's as easy at creating one new TXT entry with the selector, and on the value all together like "v=DKIM1; k=rsa; p=ALL-THE-CODE-"
DKIM check
https://dkimcore.org/c/keycheck

DMARC

DMARC record can be generated in multiple websites, for example 
http://www.kitterman.com/dmarc/assistant.html

TXT	_dmarc  "v=DMARC1; p=reject; rua=mailto:admin@kerlizot.xyz; ruf=mailto:admin@kerlizot.xyz; sp=reject"

to test the DMARC is the next link - 
https://dmarcian.com/dmarc-inspector/google.com

SPF

[SPF Record Generator](https://mxtoolbox.com/SPFRecordGenerator.aspx?domain=kerlizot.xyz)

TXT	@	"v=spf1 +a +mx +a:post.ourplayoffice.com ~all"

[check SFP](https://mxtoolbox.com/SuperTool.aspx?action=spf%3akerlizot.xyz&run=toolpage)


[Zimbra Server with DKIM Signing](https://wiki.zimbra.com/wiki/Configuring_for_DKIM_Signing)

[Best Practices on Email Protection: SPF, DKIM and DMARC](https://wiki.zimbra.com/wiki/Best_Practices_on_Email_Protection:_SPF,_DKIM_and_DMARC)

/opt/zimbra/libexec/zmdkimkeyutil -q -d ourplayoffice.com
dig -t mx fernder.fun

[Настройка DKIM, SPF и DMARC в Zimbra Collaboration Suite](https://habr.com/ru/company/Zextras/blog/339296/)

[How To Configure Zimbra SPF to Check Incoming Emails? | Zimbra](https://community.zextras.com/how-to-configure-zimbra-spf-to-check-incoming-emails/)





[Перенос данных между различными версиями Zimbra безопасно и без простоя](https://interface31.ru/tech_it/2019/05/migrating-opensource-zimbra-safely-and-with-no-downtime.html)


-----
hostnamectl --static set-hostname post.office.com
vi  /etc/hosts
fdisk /dev/nvme1n1
mkfs.xfs /dev/nvme1n1p1
blkid /dev/nvme1n1p1
vi /etc/fstab 
mount /opt/
yum update
setenforce 0

dig -t A post.office.com
dig -t MX office.com
su - zimbra
 254  cat /opt/zimbra/conf/crontabs/crontab > /tmp/cron.zimbra
  255  cat /opt/zimbra/conf/crontabs/crontab.ldap >> /tmp/cron.zimbra
  256  cat /opt/zimbra/conf/crontabs/crontab.store >> /tmp/cron.zimbra
  257  cat /opt/zimbra/conf/crontabs/crontab.logger >> /tmp/cron.zimbra
  258  cat /opt/zimbra/conf/crontabs/crontab.mta >> /tmp/cron.zimbra
  259  echo "# ZIMBRAEND -- DO NOT EDIT ANYTHING BETWEEN THIS LINE AND ZIMBRASTART" >> /tmp/cron.zimbra 
  260  less /tmp/cron.zimbra
  261  crontab -u zimbra /tmp/cron.zimbra 

su - zimbra -c "zmschedulebackup -D" ???????????????

vi  /etc/dnsmasq.conf

BACKUP RESTORE

[Zimbra Collaboration Backup and Restore Articles](https://wiki.zimbra.com/index.php?title=Backup_and_Restore_Articles)

[ZCS to ZCS rsync Migration](https://wiki.zimbra.com/wiki/ZCS_to_ZCS_rsync_Migration)

[Open Source Edition Backup Procedure](https://wiki.zimbra.com/index.php?title=Open_Source_Edition_Backup_Procedure)


migration

[zimbraMigration](https://github.com/calixtinn/zimbramigration)

[Migrate Zimbra From One Server To Another Server | Method-1 | Zimbra](https://community.zextras.com/migrate-zimbra-from-one-server-to-another-server-method-1/)

[Migrate Zimbra From One Server To Another Server | Method-2 | Zimbra](https://community.zextras.com/migrate-zimbra-from-one-server-to-another-server-method-2/)

[Migrating from Zimbra to Zimbra (ZCS to ZCS)](https://blog.renu.ac.ug/index.php/2021/01/24/migrating-from-zimbra-to-zimbra-zcs-to-zcs/)


[Zimbra Daffodil (v10) Single-Server Installation Guide](https://zimbra.github.io/documentation/zimbra-10/single-server-install.htmlhttps://zimbra.github.io/documentation/zimbra-10/single-server-install.html)


