[Cloudpath Enrollment System PEAP With Onboard RADIUS Server Configuration Guide, 5.11](https://docs.commscope.com/bundle/cloudpath-511-peap-onboard-radius-guide/page/GUID-E88ABB3C-930D-4727-B956-454C01C0191D.html)

You can use PEAP authentication with the Cloudpath onboard RADIUS server. Only Active Directory (AD) authentication servers are supported with this PEAP implementation.

Advantages of using Cloudpath PEAP with AD include:
It removes the requirement to deploy NPS as a RADIUS server in front of AD for 802.1X EAP-PEAP credential-based authentication.
It provides a consolidated approach to migrating users from EAP-PEAP to EAP-TLS .
With this type of authentication, you can set up any number of active directories to which your Cloudpath system can communicate. You then configure the Cloudpath onboard RADIUS server to support PEAP. You can also configure an unlimited number of policies, but only one policy will be assigned to a user, depending on which criteria that you specify matches a given user trying to connect to Cloudpath. For each policy, you assign a RADIUS attribute group that can contain many attributes including VLAN ID.

The basic steps to follow to use PEAP with the Cloudpath onboard RADIUS server are:

Set up your active directory servers.
[Creating An Authorization Server](https://docs.commscope.com/bundle/cloudpath-511-peap-onboard-radius-guide/page/GUID-07BB9BE6-8E8A-4A6F-B84A-01E9F667F62D.html#GUID-07BB9BE6-8E8A-4A6F-B84A-01E9F667F62D): This section covers the requirements to set up at least one authorization server.
[Adding an Active Directory Authentication Server](https://docs.commscope.com/bundle/cloudpath-511-peap-onboard-radius-guide/page/GUID-A021CBD2-89BF-4748-8F10-533AEC70D70E.html#GUID-A021CBD2-89BF-4748-8F10-533AEC70D70E): This section describes how to add a server to the PEAP configuration within the RADIUS Server portion of the Cloudpath UI.
[Adding Policies to RADIUS Server Configuration](https://docs.commscope.com/bundle/cloudpath-511-peap-onboard-radius-guide/page/GUID-92B0DEA7-2CD8-46CE-B672-C9ACCE2B4C54.html#GUID-92B0DEA7-2CD8-46CE-B672-C9ACCE2B4C54): This section describes how to add policies to the PEAP configuration within the RADIUS Server portion of the Cloudpath UI.
[Checking a User Record](https://docs.commscope.com/bundle/cloudpath-511-peap-onboard-radius-guide/page/GUID-9669E880-9D88-4D5E-A93A-497A29825743.html#GUID-9669E880-9D88-4D5E-A93A-497A29825743): This section shows you how to view information about users who have been enrolled or attempted to enroll into the Cloudpath system using this PEAP authentication process.


[Cloudpath Enrollment System PEAP With an External RADIUS Server ŽnĮŐƵƌĂƟŽn Guide, 5.7](https://support.alcadis.nl/Support_files/Ruckus/Cloudpath//Manuals/Cloudpath%20ES%205.7.x/Cloudpath%20ES%205.7.4774/cp-5.7-peap-guide.pdf)

[Cloudpath Enrollment System PEAP With Onboard RADIUS Server ŽnĮŐƵƌĂƟŽn Guide, 5.7](https://support.alcadis.nl/Support_files/Ruckus/Cloudpath//Manuals/Cloudpath%20ES%205.7.x/Cloudpath%20ES%205.7.4732/cp-5.7-peap-onboard-radius-config-guide.pdf)

[How to use external CA provided certificates for Wired 802.1x authentication with Cloudpath ES.](https://community.ruckuswireless.com/t5/RUCKUS-Self-Help/How-to-use-external-CA-provided-certificates-for-Wired-802-1x/m-p/46271)

[Employee With IT Asset Authenticated to AD Group](https://docs.commscope.com/bundle/cloudpath-59r4-deployment-admin-guide/page/GUID-E5E67A08-1846-4D19-90D5-A11F2496FA18.html)

[Employee With Personal Device Authenticated to AD Group](https://docs.commscope.com/bundle/cloudpath-59r4-deployment-admin-guide/page/GUID-18EA69B9-673F-402A-9054-E3ED7ABDCB16.html)

## RKL
## Ruckus SZ

[RADIUS ACCOUNTING MESSAGES FROM RUCKUS NETWORKS MISSING DEVICE IP ADDRESS](https://jimswirelessworld.wordpress.com/2022/05/06/radius-accounting-messages-from-ruckus-networks-missing-device-ip-address/)

![image](https://github.com/yar145/mytestrepo1/assets/103827443/3c6c7178-a769-46db-86f1-fc43bdcfa9d6)

config
zone Demo
wlan Dot1XDemo
no eap-acct-ip-attr-ignore


from show:
...
Authentication & Accounting Service   
   ----------------------------------------------------------------   
   Authentication Service      : ise   
                                 Use SCG as Proxy : Enabled   
                                                  
   Accounting Service          : ise   
                                 Use SCG as Proxy : Disabled   
                                 Send interim update : 5 minutes   
   
   Eap Acct Ip Attr Ignore : Disabled   


![image](https://github.com/yar145/mytestrepo1/assets/103827443/f5efbf6e-b242-4958-9919-f242fbf32a29)




## Cloudpath

ssh cpn_service@cloudpathserver  -p 8022

[Command Reference](https://support.alcadis.nl/Support_files/Ruckus/Cloudpath//Manuals/Cloudpath%20ES%205.0.x/Cloudpath%20ES%205.0.3297/CommandReference.pdf)

From the command-line configuration utility, enter the console command to access
the Linux shell. From the Linux shell, enter the config command to access the
command-line configuration utility.

**console**


[Managing the New Wireless Network (IEEE 802.11) Policies Settings](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh994701(v=ws.11))

[Configure EAP profiles and settings in Windows](https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles?tabs=netsh-wifi%2Cpowershell-vpn%2Csettings-wifi%2Cgroup-policy-wifi#xml-profiles)

[Configure EAP profiles and settings in Windows](https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles?tabs=netsh-wifi%2Cpowershell-vpn%2Csettings-wifi%2Cgroup-policy-wifi)



netsh wlan show profiles | Shows all Wi-Fi profiles, including the profile name.

netsh wlan show profiles name="ProfileName" | Shows detailed information about a specific Wi-Fi profile

netsh wlan export profile name="ProfileName" folder="C:\Profiles" | Exports a Wi-Fi profile to the specified folder. The folder must exist.

netsh wlan add profile filename="C:\Profiles\ProfileName.xml" | Adds a Wi-Fi profile from the specified file.

netsh wlan delete profile name="ProfileName" | Deletes a Wi-Fi profile.


## vsz-d tunnnel diagnostic

from the AP CLI:

rkscli: get tunnelmgr

## UPGRADE

[ How-To Hub: Virtual SmartZone](https://support.ruckuswireless.com/hth-vsz#vsz-data-plane-install)

[Upgrading a Virtual SmartZone (vSZ) Cluster](https://www.youtube.com/watch?v=KsqECtJ1pIA&ab_channel=RUCKUSEducationServices)



