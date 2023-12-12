[ Alexander Bokovoy](https://github.com/abbra)

## FreeIpa manuals

[FreeIPA 4.0 FreeIPA: Identity/Policy Management , Managing Identity and Authorization Policies for Linux-Based Infrastructures](https://abbra.fedorapeople.org/.todo/freeipa-docs/#disabling-anon-binds)

[ds  389: Frequently Asked Questions](https://www.port389.org/docs/389ds/FAQ/faq.html#troubleshooting)

# freeipa-workshop
[freeipa-workshop](https://github.com/abbra/freeipa-workshop)

# IDVIEW
[Using an ID view](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/using-an-id-view-to-override-a-user-attribute-value-on-an-idm-client_configuring-and-managing-idm)

[ Using (Free)IPA ID-Views with LDAP for your legacy servers](https://blog.delouw.ch/2016/04/15/using-freeipa-id-views-with-ldap-for-your-legacy-servers/)

[V4/Migrating existing environments to Trust](https://www.freeipa.org/page/V4/Migrating_existing_environments_to_Trust)

# Logging Audit Logs

[Logging](https://linuxguideandhints.com/el/freeipa.html#logging)




# Extending FreeIPA

[Extending the FreeIPA Server](https://www.freeipa.org/images/5/5b/FreeIPA33-extending-freeipa.pdf)

[FreeIPA33-extending-freeipa.pdf](https://github.com/yar145/freeipa/files/8749456/FreeIPA33-extending-freeipa.pdf)

[Extending FreeIPA LDAP schema and UI (By example for Owncloud/Nextcloud)](https://github.com/radiorabe/freeipa-extending-ldap-schema-and-ui)

[Extending FreeIPA](https://abbra.fedorapeople.org/freeipa-extensibility.html#sec-6)

[A user status plugin example for freeIPA](https://github.com/abbra/freeipa-userstatus-plugin)

[V3/WebUI plugins](https://www.freeipa.org/page/V3/WebUI_plugins)

# Modification certificate profiles for ipa 

ipa certprofile-mod  OpenVPNUserCertMobile --file=/root/ipa-profiles/OpenVPNUserCertMobile.cfg --store=TRUE --desc="OpenVPN mobile user enrollment profile"
in **OpenVPNUserCertMobile.cfg**:
policyset.serverCertSet.7.default.params.exKeyUsageOIDs=1.3.6.1.5.5.7.3.2
policyset.serverCertSet.1.default.params.name=CN=$request.req_subject_name.cn$, O=TUTON.CF, generationQualifier=mobile




## **Ammendment for certificate view to reflect generationQualifier attribute  in app.js**

file app.js at /usr/share/ipa/ui/js/freeipa/

saved as app.js.original and replaced by app.js.purpose

Main changes:
that.cert_subject=$('<div />',{style:'font-weight: bold;',text:''}).appendTo(that.container);
that.table_layout=that.create_layout().appendTo(that.container);

**var tr=that.create_row().appendTo(that.table_layout);**
**that.create_header_cell('Purpose',':').appendTo(tr);**
**that.cert_generationqualifier=that.create_cell('','','cert-value').appendTo(tr);**

that.create_row().appendTo(that.table_layout);
that.create_header_cell('@i18n:objects.cert.serial_number',':').appendTo(tr);
that.cert_sn=                 that.create_cell('','','cert-value').appendTo(tr);

tr=that.create_row().appendTo(that.table_layout);
that.create_header_cell('@i18n:objects.cert.issued_by',':').appendTo(tr);
that.cert_issuer=that.create_cell('','','cert-value').appendTo(tr);

tr=that.create_row().appendTo(that.table_layout);
that.create_header_cell('@i18n:objects.cert.valid_from',':').appendTo(tr);
that.cert_valid_from=that.create_cell('','','cert-value').appendTo(tr);

tr=that.create_row().appendTo(that.table_layout);
that.create_header_cell('@i18n:objects.cert.valid_to',':').appendTo(tr);
that.cert_valid_to=that.create_cell('','','cert-value').appendTo(tr);
----------------------
if(cert){that.cert_subject.text(IPA.cert.parse_dn(cert.subject).cn);
 ---> inserted **that.cert_generationqualifier.text(IPA.cert.parse_dn(cert.subject).generationqualifier);**  <------
that.cert_sn.text(cert.serial_number);



less /usr/lib/python3.6/site-packages/asn1crypto/x509.py

dn_qualifier




# DNS
[Backup DNS Zones](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/DPC5BELJXA6YIMJNG5GLKDNCDY6EI2UT/)

[[Freeipa-users] Export DNS to external](https://listman.redhat.com/archives/freeipa-users/2014-January/msg00291.html)

# Export
[[Freeipa-users] Export user and host list to a csv or text file](https://freeipa-users.redhat.narkive.com/s8GMtC3S/export-user-and-host-list-to-a-csv-or-text-file)

Forward zones

[V4/Forward zones](https://www.freeipa.org/page/V4/Forward_zones)

[Recursive DNS and FreeIPA](https://adam.younglogic.com/2018/04/recursive-dns-and-freeipa/)

[FreeIPA (IdM) integrated DNS server denies recursive query from client networks](https://access.redhat.com/solutions/5753431)

[freeipa DNS issues with resolving](https://lists.fedoraproject.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/NP2LMUA4M54XAV2PRNTCGCTKFQKSQILD/)

[Troubleshooting/DNS](https://www.freeipa.org/page/Troubleshooting/DNS)

[Set allow-recursion by default in IPA DNS](https://pagure.io/freeipa/issue/1335)
 "allow-recursion { any; };"

[Is IPA's DNS working as a recursive DNS server for internal + external requests](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/HEMQW24AW3JW6BDCINZDBIQ5BVONOVOU/)

[IPA DNS DNSSEC causes Global Forwarding to not function](https://access.redhat.com/solutions/1400113)
Edit /etc/named.conf 
`dnssec-enable no;`
`dnssec-validation no;`
`# systemctl restart named-pkcs11`


## FreeIPA password 

[FreeIPA self-service password reset](https://github.com/larrabee/freeipa-password-reset)

[change default freeipa settings for password change/expire and otp timeout](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/RENDPMEIXUWFGI2IBFAAC6WBVKNZCI7P/)


# Web App Authentication
[Web App Authentication](https://www.freeipa.org/page/Web_App_Authentication#SAML)
[Web App Authentication/Namespace separation](https://www.freeipa.org/page/Web_App_Authentication/Namespace_separation)


# DNS Autodiscovery

[Explain how autodiscovery works in ipa-client-install man pages](https://bugzilla.redhat.com/show_bug.cgi?id=910546)
 DNS Autodiscovery
       Client  installer  by  default  tries to search for _ldap._tcp.DOMAIN DNS SRV records for all
       domains that are parent to its hostname. For example, if a  client  machine  has  a  hostname
       'client1.lab.example.com',  the  installer  will  try to retrieve an IPA server hostname from
       _ldap._tcp.lab.example.com,  _ldap._tcp.example.com  and  _ldap._tcp.com  DNS  SRV   records,
       respectively.  The  discovered  domain is then used to configure client components (e.g. SSSD
       and Kerberos 5 configuration) on the machine.

       When the client machine hostname is not in a subdomain of an IPA server, its  domain  can  be
       passed  with --domain option. In that case, both SSSD and Kerberos components have the domain
       set in the configuration files and will use it to autodiscover IPA servers.

       Client machine can also be configured without a DNS autodiscovery at all. When both  --server
       and  --domain  options  are  used,  client installer will use the specified server and domain
       directly. --server option accepts multiple server hostnames which can be  used  for  failover
       mechanism.  Without  DNS  autodiscovery,  Kerberos is configured with a fixed list of KDC and
       Admin servers. SSSD is still configured to either try to read domain's  SRV  records  or  the
       specified  fixed list of servers. When --fixed-primary option is specified, SSSD will not try
       to read DNS SRV record at all (see sssd-ipa(5) for details).

[For FreeIPA autodiscovery to work, what SRV records must exist on the DNS server?](https://serverfault.com/questions/996099/for-freeipa-autodiscovery-to-work-what-srv-records-must-exist-on-the-dns-server)

ipa dns-update-system-records --dry-run


When ipa-server is setup with embedded DNS (using --setup-dns ) SRV
records are automatically added in IPA.

If its external DNS server, You need to add records something like
this in your DNS server.


[configuration on the High Availability of the FreeIPA](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/3DPXWDIZ3EKIN46YECXIMWLOI2BZZESV/)

[_ldap._tcp.example.com](http://_ldap._tcp.example.com/). 86400 IN SRV 0 100 389
[ipaserver1.example.com](http://ipaserver1.example.com/).
[_kerberos._tcp.example.com](http://_kerberos._tcp.example.com/). 86400 IN SRV 0 100 88 [ipaserver1.example.com](http://ipaserver1.example.com/).
[_kerberos._udp.example.com](http://_kerberos._udp.example.com/). 86400 IN SRV 0 100 88 [ipaserver1.example.com](http://ipaserver1.example.com/).
[_kpasswd._tcp.example.com](http://_kpasswd._tcp.example.com/). 86400 IN SRV 0 100 464
[ipaserver1.example.com](http://ipaserver1.example.com/).
[_kpasswd._udp.example.com](http://_kpasswd._udp.example.com/). 86400 IN SRV 0 100 464
[ipaserver1.example.com](http://ipaserver1.example.com/).

After this client will auto discover IPA server which is providing
LDAP & Kerberos information.


Try to run below commands on your IPA client & point resolv.conf to
IPA server & IPA client

# dig srv [_ldap._tcp.dataservice.net](http://_ldap._tcp.dataservice.net/)
# dig srv [_kerberos._tcp.dataservice.net](http://_kerberos._tcp.dataservice.net/)
# dig srv [_kpasswd._tcp.dataservice.net](http://_kpasswd._tcp.dataservice.net/)


If they return your IPA servers, It can automatically figure out your
IPA servers using DNS resolver

so we can safely ignore the --server option for the ipa-client-install? but
the --domain and --realm are mandatory?
I am sorry, I am not sure but if your client hostname is within
correct domain, I think you dont need to give domain & realm.

High availability of infrastructure services
[Replicate your identity management](https://www.adelton.com/docs/idm/replicate-your-identity-management-text.pdf)

ipa topologysegment-find ca

[domain/example.com]
ipa_server = ipa1.example.com, ipa2.example.com, _srv_

**SSSD and SUDO integration**
Configuring SSSD to cache SUDO rules
[SSSD and SUDO integration](https://www.freeipa.org/images/7/77/Freeipa30_SSSD_SUDO_Integration.pdf)
How SSSD caches rules
● Keeping cached rules consistent with LDAP is
critical
● SSSD performs three types of updates:
● Full refresh
● Smart refresh
● Rules refresh
● SSSD stores all rules that apply to the machine

![image](https://user-images.githubusercontent.com/103827443/189065490-e9478fc7-8f45-4547-9e7e-fd2034a77120.png)


## Modifying sudo Rules
[Modifying sudo Rules](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/linux_domain_identity_authentication_and_policy_guide/modify-sudo-rules)



## ldaps_with_freeipa

[LDAPS with FreeIPA?](https://www.reddit.com/r/selfhosted/comments/pflpgg/ldaps_with_freeipa/)

I was able to figure out my issue, thanks to your good summary!

I first was able to get a ldapsearch query working with SSL/TLS by installing the IPA server's /etc/ipa/ca.crt file on my test machine. (Though for ldaps I had to turn off name verification, or it would hang for some reason.)

With Keycloak, I had to generate a keystore from the IPA server's certificate and update the configuration in /opt/jboss/keycloak/standalone/configuration/standalone-ha.xml by adding another SPA to the list of defined SPA's. Their [documentation](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_admin/topics/user-federation/ldap.html) could have been a bit clearer with this part.

This got it to work with LDAPS, though for some reason it's not working with StartTLS (I thought I got it to work once, but when I restarted the container it didn't), but at least now I have an encrypted connection.

[ldapsearch Fails to Connect With LDAP Server With "TLS already started" Error](https://access.redhat.com/solutions/459683)
ldapsearch should not be initiated with ldaps and start_tls both, Use either -ZZ or use ldaps://fqdn.of.server

Try secure ldap (ldaps://)

[Raw](https://access.redhat.com/solutions/459683#)
**$ ldapsearch -x -H ldaps://fqdn -b "dc=example,dc=com"**
or start TLS

[Raw](https://access.redhat.com/solutions/459683#)
**$ ldapsearch -x -ZZ -h ldap://fqdn -b "dc=example,dc=com"**
Root Cause
STARTTLS and SSL connections cannot be used at the same time.

STARTTLS is an extension to plain text communication protocols, which offers a way to upgrade a plain text connection to an encrypted (TLS or SSL) connection instead of using a separate port for encrypted communication. It is defined in http://tools.ietf.org/html/rfc2830


## BACKUP - RESTORE

[Directory Server Basics  ](https://directory.fedoraproject.org/docs/389ds/FAQ/ds-basics.html#vlv-indexes)

Back Up & Restore
The backup process takes a snapshot of the entire database and copies it to a different location. This backup can later be restored as needed. It is important to note what is different about a backup verses an export. An export just creates an LDIF file, but it does not contain the replication changelog, tombstone entries, or the replication metadata that might be present. Backups are also much faster to create and restore then trying to process a large LDIF file.

Backups are located in:

/var/log/dirsrv/slapd-INSTANCE/bak/
Backup & Restore Stopped server
# dsctl slapd-instance db2bak <backup name/directory name>

# dsctl slapd-instance bak2db <backup name/directory name>
Backup & Restore Running Server
# dsconf slapd-instance backup create <backup name/directory name>

# dsconf slapd-instance backup restore <backup name/directory name>

/var/lib/dirsrv/slapd-TUTON-CF/bak

[V3/Backup and Restore](https://www.freeipa.org/page/V3/Backup_and_Restore)


## LDAP basics and more

[OpenLDAP Software 2.4 Administrator's Guide](https://www.uvm.edu/~fcs/Doc/OpenLDAP/admin24-guide.html)

[ldapwiki :Root DSE](https://ldapwiki.com/wiki/RootDSE)

## LDAP PROXY

[https://ldapwiki.com/wiki/RootDSE](https://backstage.forgerock.com/docs/ds/7/ldap-guide/proxied-authz.html#proxied-authz)

To use proxied authorization, the proxy user must have:

Permission to use the LDAP Proxy Authorization Control.

Grant access to this control using an ACI with a targetcontrol list that includes the Proxy Authorization Control OID ProxiedAuthV2 (2.16.840.1.113730.3.4.18). The ACI must grant allow(read) permission to the proxy.

This calls for an ACI with a target scope that includes the entry of the proxy user binding to the directory.

Permission to proxy as the given authorization user.

This calls for an ACI with a target scope that includes the entry of the authorization user. The ACI must grant allow(proxy) permission to the proxy.

The privilege to use proxied authorization.



Add ds-privilege-name: proxied-auth to the proxy's entry.

freipa: Disabling Anonymous Binds

[ Disabling Anonymous Binds](https://abbra.fedorapeople.org/.todo/freeipa-docs/#disabling-anon-binds)


## FeeIPA migration
[V4/FreeIPA to FreeIPA Migration](https://www.freeipa.org/page/V4/FreeIPA_to_FreeIPA_Migration)

[[Freeipa-users] export users/groups from one ipa server to another](https://listman.redhat.com/archives/freeipa-users/2014-January/010658.html)

[Howto/Migration](https://www.freeipa.org/page/Howto/Migration)

$ echo Secret123 | ipa migrate-ds --bind-dn="cn=Directory Manager" --user-container=cn=users,cn=accounts --group-container=cn=groups,cn=accounts --group-objectclass=posixgroup --user-ignore-attribute={krbPrincipalName,krbextradata,krblastfailedauth,krblastpwdchange,krblastsuccessfulauth,krbloginfailedcount,krbpasswordexpiration,krbticketflags,krbpwdpolicyreference,mepManagedEntry} --user-ignore-objectclass=mepOriginEntry --with-compat ldap://migrated.freeipa.server.test

[39.3. Migrating an LDAP Server to Identity Management](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/linux_domain_identity_authentication_and_policy_guide/mig-ldap-to-idm#:~:text=ipa%20migrate%2Dds%22-,39.3.%20Migrating%20an%20LDAP%20Server%20to%20Identity%C2%A0Management,-39.4.%20Migrating%20over)



MIGRATION AND USER PRIVATE GROUPS
[MIGRATION AND USER PRIVATE GROUPS](https://rcritten.wordpress.com/2018/09/05/migration-and-user-private-groups/)

[Login failed due to an unknown reason](https://lists.fedorahosted.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/4S4QQDC4FBVTA4GYWWVBPKGYN3MF4UJ6/)

ldapmodify -Y GSSAPI <<EOF
dn: uid=testuser,cn=users,cn=accounts,dc=example,dc=com
changetype: modify
delete: ipaNTHash
-
delete: objectclass
objectclass: ipaNTUserAttrs
-
delete: ipaNTSecurityIdentifier

dn: cn=testuser,cn=groups,cn=accounts,dc=example,dc=com
changetype: modify
delete: objectclass
objectclass: ipaNTGroupAttrs
-
delete: ipaNTSecurityIdentifier
EOF

remarks concerning attributes to filter:

dap_user_objectsid (string)
The LDAP attribute that contains the objectSID of an LDAP user object. This is usually only necessary for ActiveDirectory servers.

Default: ipaNTSecurityIdentifier for IPA, objectSID for other servers.
([SSSD Manual pages](https://jhrozek.fedorapeople.org/sssd/1.12.2/man/sssd-ldap.5.html))


### id ranges

[Integrate SID configuration into base IPA installers](https://freeipa.readthedocs.io/en/latest/designs/adtrust/sidconfig.html)

[ Adjusting ID ranges manually](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/adjusting-id-ranges-manually_configuring-and-managing-idm)

[ Where is SID stored after ipa-adtrust-install?](https://freeipa-users.redhat.narkive.com/rCnXSfSy/where-is-sid-stored-after-ipa-adtrust-install)

[How delete objectclass, value ipaNTSecurityIdentifier ipaNTHash ipaNTUserAttrs ](https://lists.fedoraproject.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/4S4QQDC4FBVTA4GYWWVBPKGYN3MF4UJ6/)

[Chapter 12. Strengthening Kerberos security with PAC information](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html-single/managing_idm_users_groups_hosts_and_access_control_rules/index#assembly_strengthening-kerberos-security-with-pac-information_managing-users-groups-hosts)

## Import LDIF
[Importing Data From an LDIF File](https://docs.oracle.com/cd/E19424-01/820-4809/ganwc/index.html)

ldapmodify -a -c -D uid=hmiller,dc=example,dc=com -w - -f test.ldif

Replication monitoring on FreeIPA
[Replication monitoring on FreeIPA i](https://danieljamesscott.org/articles/9-articles/11-application-guides/26-freeipa-replication-monitoring.html)

ldapsearch -x -h freeipa_server.example.com -b cn=config '(objectclass=nsds5replicationagreement)'


# Monitoring FreeIpa

[zabbix for monitoring FreeIPA server?](https://lists.fedoraproject.org/archives/list/freeipa-users@lists.fedorahosted.org/thread/WGYZNKOBXBHHVCGA66GTFVDOG3WJOG5T/)
Here the full steps to implement his solution:
1) open with an editor on ipa server /etc/sudoers.d/zabbix and fill with:
## Allow zabix to query ipa status
Defaults:zabbix !requiretty
zabbix ALL = (root) NOPASSWD: /usr/sbin/ipactl status

2) open with an editor an ipa server /etc/zabbix/zabbix_agentd.d/userparameter-ipa.conf
and fill with:
UserParameter=ipa.status,sudo /usr/sbin/ipactl status 2>&1|egrep -v "(INFO\:
The ipactl command was successful$|: RUNNING$)"

3) execute on ipaserver:
systemctl restart zabbix-agent

4) execute on ipaserver to verify zabix-agent config:
zabbix_agentd -p|grep ipa.status

5) execute on zabbix server to verify the item can be queried (Where 192.168.0.1 is the ip
of the ipa server):
zabbix_get -s 192.168.0.1 -k ipa.status

(The result should be an empty line!)

6) Then on the zabbix server open a new textfile template.xml and fill it with:

<zabbix_export>
<version>4.0</version>
<date>2019-05-24T06:58:01Z</date>
<groups>
<group>
<name>Templates/Applications</name>
</group>
</groups>
<templates>
<template>
<template>Template IPA server application</template>
<name>Template IPA server application</name>
<description/>
<groups>
<group>
<name>Templates/Applications</name>
</group>
</groups>
<applications/>
<items>
<item>
<name>Custom Template IPA Server</name>
<type>0</type>
<snmp_community/>
<snmp_oid/>
<key>ipa.status</key>
<delay>30s</delay>
<history>90d</history>
<trends>0</trends>
<status>0</status>
<value_type>4</value_type>
<allowed_hosts/>
<units/>
<snmpv3_contextname/>
<snmpv3_securityname/>
<snmpv3_securitylevel>0</snmpv3_securitylevel>
<snmpv3_authprotocol>0</snmpv3_authprotocol>
<snmpv3_authpassphrase/>
<snmpv3_privprotocol>0</snmpv3_privprotocol>
<snmpv3_privpassphrase/>
<params/>
<ipmi_sensor/>
<authtype>0</authtype>
<username/>
<password/>
<publickey/>
<privatekey/>
<port/>
<description/>
<inventory_link>16</inventory_link>
<applications/>
<valuemap/>
<logtimefmt/>
<preprocessing/>
<jmx_endpoint/>
<timeout>3s</timeout>
<url/>
<query_fields/>
<posts/>
<status_codes>200</status_codes>
<follow_redirects>1</follow_redirects>
<post_type>0</post_type>
<http_proxy/>
<headers/>
<retrieve_mode>0</retrieve_mode>
<request_method>0</request_method>
<output_format>0</output_format>
<allow_traps>0</allow_traps>
<ssl_cert_file/>
<ssl_key_file/>
<ssl_key_password/>
<verify_peer>0</verify_peer>
<verify_host>0</verify_host>
<master_item/>
</item>
</items>
<discovery_rules/>
<httptests/>
<macros/>
<templates/>
<screens/>
</template>
</templates>
<triggers>
<trigger>
<expression>{Template IPA server
application:ipa.status.regexp([^\s],1200)}=1</expression>
<recovery_mode>0</recovery_mode>
<recovery_expression/>
<name>IPA service status trigger</name>
<correlation_mode>0</correlation_mode>
<correlation_tag/>
<url/>
<status>0</status>
<priority>2</priority>
<description/>
<type>0</type>
<manual_close>0</manual_close>
<dependencies/>
<tags/>
</trigger>
</triggers>
</zabbix_export>

7) Import the template in zabbix and add it to your ipa server.


## ipa-server-install does not configure it's client to make a home directory on first login

if you forgot the —mkhomedir option, you can use authconfig
authconfig --enablemkhomedir —update

There is no authconfig in RHEL 8. It was replaced by authselect.

# authselect enable-feature with-mkhomedir

would enable mkhomedir support in SSSD profile.

It also tells you about oddjob service.


## Certificates

[Unit 6: Service certificates](https://freeipa.readthedocs.io/en/latest/workshop/6-cert-management.html)

[How to request host/service certificate when authenticated as Certificate Admin - FreeIPA?](https://stackoverflow.com/questions/70591337/how-to-request-host-service-certificate-when-authenticated-as-certificate-admin)
