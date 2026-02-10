# macsec

[Introduction to WAN MACsec](https://www.ciscolive.com/c/dam/r/ciscolive/us/docs/2018/pdf/BRKRST-2309.pdf)

[How to Configure WAN MACsec and MKA Support Enhancements  Configuring MKA](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/macsec/configuration/xe-16-7/macsec-xe-16-7-book/wan-macsec-mka-support-enhance.html)


[Troubleshoot MACsec on Catalyst 9000](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-9300-series-switches/216849-troubleshoot-macsec-on-catalyst-9000.html)

[Security Configuration Guide, Cisco IOS XE 17.13.x (Catalyst 9200 Switches)]https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9200/software/release/17-13/configuration_guide/sec/b_1713_sec_9200_cg/macsec_encryption.html



# ECMP load-balancing 

[How to ECMP load-balancing for CISCO? (ECMP Hashing)](https://createnetech.tistory.com/51)

[Load Splitting IP Multicast Traffic over ECMP](https://www.cisco.com/c/en/us/td/docs/ios/12_4t/ip_mcast/configuration/guide/mctlsplt.html)

ip cef load-sharing algorithm include-ports source destination

router bgp 64516
  address-family ipv4
    maximum-paths 6



## PKI , Certificates, rsa-sig

[Setting Up Cisco IOS Router as CA Server](https://grumpy-networkers-journal.readthedocs.io/en/latest/SECURITY/CRYPTOGRAPHY/PKI/VENDOR/CISCO_IOS_CA_INSTALL.html)

[Cisco IOS XE Certificates Install/Regeneration](https://community.cisco.com/t5/collaboration-knowledge-base/cisco-ios-xe-certificates-install-regeneration/ta-p/4562303)

[Chapter: Configuring Certificate Enrollment for a PKI](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cert-enroll-pki-0.html#GUID-9C7D3691-4B9B-4C14-BD77-087F0295E27E)

[DMVPN with PKI as the authentication method](https://juantron.wixsite.com/my-networking-online/dmvpn-with-pki)

Configuring IOS CA Server on Internet_CAServer
NOTE It’s Cisco recommended to configure a loopback interface as the ntp source through which the NTP packets are sent, but I didn’t configure it for simplicity. Also, use ntp authentication for deployment in a real world.

​

clock timezone GMT 0

ntp master

!

ip domain-name juantron.com

crypto key generate rsa general-keys modulus 2048 label CA-Key exportable

!

ip http server

!

crypto pki trustpoint CA-Server

 revocation-check crl

 rsakeypair CA-Key

!

crypto pki server CA-Server

 database url nvram:

 database level complete

 issuer-name C=sp,L=juantrontown,O=juantronCo,OU=x.509 certs,CN=juantron.com VPN

 hash sha1

 lifetime crl 1

 lifetime certificate 730

 lifetime ca-certificate 1825

 grant auto

 no shut

% Please enter a passphrase to protect the private key

% or type Return to exit

Password: juantron

Re-enter password: juantron

% Exporting Certificate Server signing certificate and keys...

% Certificate Server enabled.

Internet_CAServer#show crypto pki server


Configuring certificate enrollment on Hub and Spokes
If you wish, see before my article: PKI - CA Server and Client enrollment using Cisco Routers
Configuring certificate enrollment on R1_Hub
clock timezone GMT 0

ntp server 15.0.0.2

!

ip domain-name juantron.com

crypto key generate rsa general-keys modulus 2048 label VPN-client exportable

!Add this command to use PKI instead of a preshared key as the authentication:

crypto isakmp policy 5

authentication rsa-sig

group 5

encryption aes 256

!Use show run all to see the authentication rsa-sig line; it’s Cisco default.

crypto isakmp key cisco123 address 0.0.0.0

!

crypto ipsec transform-set OURSET esp-aes 256 esp-sha-hmac

           mode transport

!

crypto ipsec profile OUR_IPSEC_PROFILE

set transform-set OURSET

!

interface tunnel 0

tunnel protection ipsec profile OUR_IPSEC_PROFILE

!

crypto pki trustpoint CA-Server

enrollment url http://15.0.0.2

revocation-check crl

fqdn R1_Hub.juantron.com

subject-name CN= R1_Hub,OU=X.509,O=juantronCo,C=sp

rsakeypair VPN-client

​
## EASYVPN

[Easy VPN Configuration Guide, Cisco IOS Release 15M&T](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_esyvpn/configuration/15-mt/sec-easy-vpn-15-mt-book/sec-easy-vpn-rem.html#GUID-DE9EB0E2-4DDF-4597-8EE0-B73FE1ED83ED)


Routing

[EIGRP Introduction and Overview](https://www.ciscolive.com/c/dam/r/ciscolive/us/docs/2020/pdf/DGTL-BRKENT-1102.pdf)

[Types of EIGRP Packet in Computer Network](https://www.geeksforgeeks.org/types-of-eigrp-packet-in-computer-network/)

[BGP Session Types: iBGP vs eBGP](https://study-ccnp.com/bgp-session-types-ibgp-vs-ebgp/)

## WIRELESS

[ AIR-CT5500-AP_BUNDLE-K9-8-5-182-0.aes](-------https://upw.io/4Cp/AIR-CT5500-AP_BUNDLE-K9-8-5-182-0.aes)

[Index of /PUB/Cisco/Wireless](-----http://37.156.146.163/PUB/Cisco/Wireless/)

[ AIR-CT5500-K9-8-5-182-0.aes](-----https://upw.io/4Cr/AIR-CT5500-K9-8-5-182-0.aes)

[Cisco Wireless LAN Controller 5508 Configuration Lap](https://www.youtube.com/watch?v=t5pff0qa-uA&ab_channel=TECHNOTES)

[Understand how AireOS WLCs Handle DHCP Protocol](https://www.cisco.com/c/en/us/support/docs/wireless/4400-series-wireless-lan-controllers/110865-dhcp-wlc.html)

[DHCP Proxy Vs. DHCP Bridging (Cisco Wireless LAN Controllers)](http://what-when-how.com/deploying-and-troubleshooting-cisco-wireless-lan-controllers/dhcp-proxy-vs-dhcp-bridging-cisco-wireless-lan-controllers/)

 Local switching or central switching on the WLAN
 If you are using local switching then don´t matter if the WLC is proxy or not. The DHCP request sent from client will be floaded locally on the Site A and B network and the WLC will not care about it.

   Now, if you are using Central switching then the DHCP request sent by client will get to the WLC through the capwap tunnel .  On this case, if DHCP proxy is enable, you should to have the DHCP server IP address configured under the WLC dynamic interface. This way, the WLC will know to where ask for IP address for any specific client. 

DHCP Proxy vs DHCP Bridging

the Wireless client send broadcast DHCP request 
DHCP bridge will only forward if from AP to VLAN (crosponding to SSID)
DHCP proxy the broadcast will convert into unicast and send to Server directly (like dhcp relay)

[Configure internal DHCP server on the WLC](https://lihaifeng.net/?p=167)

[High Availability (SSO) Deployment Guide](https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/8-7/High_Availability_DG.html)

[WLC 5508 - Replace Primary Unit in HA Pair](https://community.cisco.com/t5/wireless/wlc-5508-replace-primary-unit-in-ha-pair/td-p/3094412)

[How to Configure HA on Cisco WLC using GUI](https://www.youtube.com/watch?v=kYjePV4uKlg&ab_channel=CiscoNetworking)

[Cisco Wireless Controller Configuration Guide, Release 8.5](https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-5/config-guide/b_cg85/high_availability.html)

[Cisco WLC or AP device certificate expired - what you can do](https://www.wiresandwi.fi/blog/cisco-wlc-or-ap-device-certificate-expired-what-you-can-do)

[Lightweight AP - Fail to create CAPWAP/LWAPP connection due to certificate expiration](https://community.cisco.com/t5/wireless-mobility-knowledge-base/lightweight-ap-fail-to-create-capwap-lwapp-connection-due-to/ta-p/3155111)

[WLC 5508 Failure to upgrade code](https://community.cisco.com/t5/wireless/wlc-5508-failure-to-upgrade-code/td-p/1582692/page/3)

[Troubleshoot Certificate Installation on WLC](https://www.cisco.com/c/en/us/support/docs/wireless/wireless-lan-controller-software/215425-troubleshoot-certificate-installation-on.html)

[[Tutorial] Upgrading the firmware on a Cisco 5508 Wireless LAN Controller](https://jackstromberg.com/2014/04/tutorial-upgrading-the-firmware-on-a-cisco-5508-wireless-lan-controller/)

[How do I install a certificate onto Cisco WLAN Controller (WLC)?](https://knowledge.digicert.com/quovadis/ssl-certificates/ssl-installation/how-do-i-install-a-certificate-onto-cisco-wlan-controller-wlc.html)



## ISE

[Cisco ISE: Wired 802.1X Deployment in Monitor Mode](https://www.lookingpoint.com/blog/cisco-ise-wired-802.1x-deployment-monitormode)

[ISE ERS API Examples](https://community.cisco.com/t5/security-knowledge-base/ise-ers-api-examples/ta-p/3622623)

[Perform Password Recovery for ISE Command Line Interface (CLI)](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/200568-ISE-Password-Recovery-Mechanisms.html)

[Cisco ISE Machine Authentication ](https://community.cisco.com/t5/network-access-control/cisco-ise-machine-authentication/td-p/4119063)

[CISCO ISE Machine authentication](https://www.rbc.ua/rus/news/okupanti-vdarili-raketoyu-budinku-kulturi-1689930400.html)

[CISCO ISE Machine authentication](https://detailed.wordpress.com/2018/08/14/cisco-ise-machine-authentication/)

[Machine/computer Authentication in ISE ](https://community.cisco.com/t5/network-access-control/machine-computer-authentication-in-ise/td-p/3863361)

[Cisco ISE – Basic 802.1X Policy Set w/ AD Group Based Authorization](https://www.lookingpoint.com/blog/cisco-ise-basic-802.1x-policy-set)

[IEEE 802.1X](https://en.wikipedia.org/wiki/IEEE_802.1X)

[Machine Access Restriction Pros and Cons](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021x/116516-problemsolution-technology-00.html)

[ISE MAB Configuration](https://www.allthingsnetworking.net/ise-mab-wired-configuration/)

[Cisco ISE – Basic 802.1X Policy Set w/ AD Group Based Authorization](https://www.lookingpoint.com/blog/cisco-ise-basic-802.1x-policy-set)

supplicant

sc config dot3svc start= demand

[MAC Authentication Bypass](https://myitmicroblog.svbtle.com/mac-authentication-bypass)

The second option for mab is using EAP-MD5 authentication. The password (mac address) is encrypted but from security perspective it doesn’t improve anything.

interface FastEthernet1/0/2
 mab eap
You should remember that now the device has to be in ‘hosts’ database with username and password = mac address. Be careful with password because it is case sensitive !

[ISE 2.7 Radius suppression and CTS](https://community.cisco.com/t5/network-access-control/ise-2-7-radius-suppression-and-cts/td-p/4950954)

[Configuring Cisco ISE MAB Policy Sets](https://niksec.com/configuring-cisco-ise-mab-policy-sets/)

[Cisco ISE: Wired 802.1X Deployment in Monitor Mode](https://www.lookingpoint.com/blog/cisco-ise-wired-802.1x-deployment-monitormode)

## EAP-TEAP

[TEAP for Windows 10 using Group Policy and ISE TEAP Configuration](https://community.cisco.com/t5/security-knowledge-base/teap-for-windows-10-using-group-policy-and-ise-teap/ta-p/4134289/show-comments/true)


## 802.1x supplicant

[Configuring 802.1x Authentication for Windows Deployment](https://www.asquaredozen.com/2018/07/29/configuring-802-1x-authentication-for-windows-deployment/)

[Configuring 802.1x Authentication for Windows Deployment – Part 1 – Building an 802.1x Computer Authentication Script](https://www.asquaredozen.com/2018/07/29/configuring-802-1x-authentication-for-windows-deployment-part-1-building-an-802-1x-computer-authentication-script/)

[Using TEAP for more secure 802.1X authentication](https://www.moderncyber.com/blog/tunnel-extensible-authentication-protocol)

[Cisco ISE Wired 802.1X with EAP-TEAP (EAP-Chaining)](https://www.packetswitch.co.uk/cisco-ise-wired-802-1x-with-eap-teap-example/)

[Cisco ISE Tips, Tricks, and Lessons Learned](https://www.ise-support.com/2020/05/29/using-teap-for-eap-chaining/)

[Cisco ISE Wired 802.1X with EAP-TEAP (EAP-Chaining)](https://www.packetswitch.co.uk/cisco-ise-wired-802-1x-with-eap-teap-example/)

[What’s new in ISE 3.4](https://www.moderncyber.com/blog/whats-new-in-ise-3.4)

## ISE monitoring

[zabbix_cisco_ise](https://github.com/stitrace/zabbix_cisco_ise)




### windows, certificates

[Local Machine certificate (certlm.msc) - choosing "Microsoft Software Key Storage Provider" on import](https://serverfault.com/questions/1148606/local-machine-certificate-certlm-msc-choosing-microsoft-software-key-storag)

Certutil -store My

[Шпаргалка по certutil Подробнее: https://www.securitylab.ru/blog/personal/reply-to-all/155909.php?R=1](https://www.securitylab.ru/blog/personal/reply-to-all/155909.php?R=1)

Certutil –viewstore My

Certutil -store My

8. Посмотреть мои сертификаты:
certutil -store -user my > my.txt
Экспорт в PFX (PKCS#12):
certutil -p test -user -exportPFX 0123456788e8cb1a18e cert.pfxВ качестве параметров указывается серийник и пароль (через -p)
Импорт:
certutil -p test -user -importpfx cert.pfx
Подробнее: https://www.securitylab.ru/blog/personal/reply-to-all/155909.php?R=1

[Create and assign SCEP certificate profiles in Intune](https://learn.microsoft.com/en-us/mem/intune/protect/certificates-profile-scep)

## dot1x port configuration

[dot1x / mab priority and order](https://community.cisco.com/t5/network-access-control/dot1x-mab-priority-and-order/td-p/3515280)

order: mab dot1x

priority: dot1x mab

This made sense in our environment as we wanted to accommodate MAB devices quickly and not make them wait for dot1x timeout.  Using the priority allows for dot1x to overrule the MAB process if it sees EAPoL traffic. This assists with quick connection time as well for dot1x nodes.

Issues we faced was that dot1x supplicants could not re-authenticate properly and send EoPLan packet to restart dot1x process. This occurred on Windows, MAC, native as well as AnyConnect supplicants. Only way we found at the time to resolve was to either change order to dot1x mab OR turn off re-auth.

We just recently modified one of our AuthZ profiles to use cisco av-pair = termination-action-modifier=1 .

This will have ISE instruct the switch to re-use the last successful method wether it was dot1x or mab for that session.

## CA

[ISE Digital Certificate Administration](https://www.youtube.com/watch?v=EgAnkKjvqgY&ab_channel=CiscoISE-IdentityServicesEngine)

OCSP

[How to check the certificate revocation status](https://www.namecheap.com/support/knowledgebase/article.aspx/9968/38/how-to-check-the-certificate-revocation-status/) 

URI of the OCSP server can be retrieved from the client’s certificate with the following command: 

openssl x509 -in cert.crt -noout -ocsp_uri

## Prifiling

[ISE Profiling Design Guide](https://ciscocustomer.lookbookhq.com/iseguidedjourney/ise-design-endpoint-attributes)

## ODBS

[Manage Users and External Identity Sources](https://www.cisco.com/c/en/us/td/docs/security/ise/2-2/admin_guide/b_ise_admin_guide_22/b_ise_admin_guide_22_chapter_01101.html#concept_6EB9B4875CBB47D79168E329696E2C65)



[Simplified Access Policy using ODBC & ISE DB (Custom Attribute) for Large Scale Campus Network](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/216841-simplified-access-policy-using-odbc-is.html#anc16)

[Configure ISE 2.2 for integration with MySQL server](https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine-22/210521-Configure-ISE-2-2-for-integration-with-M.html)

[Cisco Identity Services Engine Administrator Guide, Release 3.2](https://www.cisco.com/c/en/us/td/docs/security/ise/3-2/admin_guide/b_ise_admin_3_2.pdf)

 CREATE TABLE `users` (
`user_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
`username` varchar(50) NOT NULL,
`password` varchar(50) NOT NULL,
PRIMARY KEY (`user_id`),
UNIQUE KEY `username_UNIQUE` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

INSERT INTO users
(user_id, username, password)
 VALUES
 (1, "hp-win11", "");

INSERT INTO users
(user_id, username, password)
 VALUES
 (2, "hp-guest1", "");



 CREATE TABLE `groups` (
`group_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
`groupname` varchar(50) NOT NULL,
PRIMARY KEY (`group_id`),
 UNIQUE KEY `groupname_UNIQUE` (`groupname`)
 ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

 INSERT INTO groups
(group_id, groupname)
 VALUES
 (1, "corp_group");


CREATE TABLE `user_group` (
 `user_id` int(10) unsigned NOT NULL,
 `group_id` int(10) unsigned NOT NULL,
 PRIMARY KEY (`user_id`,`group_id`),
 KEY `group_id` (`group_id`),
 CONSTRAINT `user_group_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`)
 ON DELETE CASCADE,
 CONSTRAINT `user_group_ibfk_2` FOREIGN KEY (`group_id`) REFERENCES `groups`
 (`group_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8; 


INSERT INTO user_group
 (user_id, group_id)
 VALUES (1, 1);

INSERT INTO user_group
 (user_id, group_id)
 VALUES (2, 2);

attrib:

CREATE TABLE `user_attributes` (
 `user_id` int(10) unsigned NOT NULL,
 `attribute_name` varchar(50) NOT NULL,
 `attribute_value` varchar(50) NOT NULL,
 PRIMARY KEY (`user_id`),
 CONSTRAINT `user_attr_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`)
 ON DELETE CASCADE
 ) ENGINE=InnoDB DEFAULT CHARSET=utf8;


INSERT INTO user_attributes
 (user_id, attribute_name, attribute_value)
 VALUES (1, "complianed","yes");
INSERT INTO user_attributes
 (user_id, attribute_name, attribute_value)
 VALUES (1, "employee","yes");
 

INSERT INTO user_attributes
 (user_id, attribute_name, attribute_value)
 VALUES (2, "complianed","yes");

INSERT INTO user_attributes
 (user_id, attribute_name, attribute_value)
 VALUES (2, "employee","no");




attrib:



DELIMITER //
CREATE DEFINER=`root`@`localhost` PROCEDURE `ISEAttrs`(username varchar(64), OUT result INT)
begin
IF EXISTS (select * from users where users.username = username) THEN
  SET result = 0;
  select attribute_name , attribute_value from user_attributes
  inner join users ON   users.user_id = user_attributes.user_id
where users.username = username;


ELSE
  SET result = 1;
END IF;
end //





CREATE PROCEDURE [dbo].[ISEAttrsRetrieval]
 @username varchar(255), @result int output
AS
BEGIN
 if exists (select * from ISE_Users where username = @username)
 begin
 set @result = 0
 select attribute_name , attribute_value from user_attributes where USER_ID in(SELECT USER_ID from ISE_Users where username = @username)
 end
 else
 set @result = 1
END





lookup:

DELIMITER //
CREATE DEFINER=`root`@`localhost` PROCEDURE `ISEUserLookupReturnsRecordset`(username varchar(64))
begin
IF EXISTS (select * from users where users.username = username) THEN
select 0,11,'This is a very good user, give him all access','no error';
ELSE
select 3, 0, 'odbc','ODBC Authen Error';
END IF;
end //



DELIMITER //
CREATE DEFINER=`root`@`localhost` PROCEDURE `ISEGroups`(username varchar(64), OUT result INT)
begin
CASE username
WHEN '*' THEN
select distinct groupname from groups;
ELSE
select groupname from user_group
inner join users ON users.user_id = user_group.user_id
inner join groups ON groups.group_id = user_group.group_id
where users.username = username;
END CASE;
SET result = 0;
end //


**ACI**

Configuring Virtual Machine Networking Policies
Cisco Application Policy Infrastructure Controller (APIC) integrates with third-party VM managers (VMMs)—such as VMware vCenter—to extend the benefits of Cisco Application Centric Infrastructure (ACI) to the virtualized infrastructure. Cisco APIC enables the administrator to use Cisco ACI policies inside the VMM system.

The following modes of Cisco ACI and VMware VMM integration are supported:

VMware VDS: When integrated with Cisco ACI, the VMware vSphere Distributed Switch (VDS) enables you to configure VM networking in the Cisco ACI fabric.

[Cisco ACI Virtualization Guide, Release 6.0(x)](https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/virtualization/cisco-aci-virtualization-guide-60x/ACI-Virtualization-Guide-60x-aci-with-vmware-vds.html#:~:text=The%20following%20modes%20of%20Cisco,in%20the%20Cisco%20ACI%20fabric.)

![](https://www.cisco.com/content/dam/en/us/td/i/300001-400000/340001-350000/349001-350000/349378.eps/jcr:content/renditions/349378.jpg)


[Microsegmentation with Cisco ACI](https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/virtualization/cisco-aci-virtualization-guide-60x/ACI-Virtualization-Guide-60x-microsegmentation.html)

Packet Forwarding for VMware VDS
When you enable Microsegmentation with Cisco ACI, Cisco APIC allocates a pair of VLANs (PVLANs) and configures a PVLAN portgroup on VMware vCenter. Doing so forces traffic to go to the leaf switch even if two VMs in the same portgroup try to talk to each other.

You must configure a PVLAN on blade switches of ESXi servers are not directly connected to leaf switches.


## IP SLA, EMM

[EEM Script for shutdown interface for Packet Drop](https://community.cisco.com/t5/routing/eem-script-for-shutdown-interface-for-packet-drop/td-p/4011232)

ip sla 1
 icmp-echo 192.168.1.1 source-interface Vlan1
  tag KL10gState
  threshold 50
  timeout 800
  frequency 1
ip sla schedule 1 life forever start-time now

[Tracking with ip sla and shut an interface.](https://community.cisco.com/t5/routing/tracking-with-ip-sla-and-shut-an-interface/td-p/1881878)

[IP SLA + Embedded Event Manager](https://habr.com/ru/articles/72447/)

[EEM applet to match specific syslog pattern](https://community.cisco.com/t5/network-management/eem-applet-to-match-specific-syslog-pattern/td-p/4314927)

event syslog pattern " %RTT-3-IPSLATHRESHOLD,*"
action 1.0 regexp "IP SLAs ([0-9\/]+)" "$_syslog_msg" match variable
action 2.0 puts "variable = $variable"

example:

event manager applet kyiv-lv-10g-sla1-UP
 event syslog pattern "ip sla 1 reachability Down -> Up"
 action 1 cli command "enable"
 action 2 cli command "conf t"
 action 3 cli command "int gi2/0/11"
 action 4 cli command "sh"
 action 5 cli command "end"
event manager applet kyiv-lv-10g-sla1-DOWN
 event syslog pattern "ip sla 1 reachability Up -> Down"
 action 1 cli command "enable"
 action 2 cli command "conf t"
 action 3 cli command "int gi2/0/11"
 action 4 cli command "no sh"
 action 5 cli command "end"

