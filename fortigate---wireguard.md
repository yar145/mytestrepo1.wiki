
[FortiToken Cloud](https://ftc.fortinet.com/dashboard/)
[FortiAuthenticator](https://community.fortinet.com/t5/FortiAuthenticator/Technical-Tip-How-to-resend-activation-codes-for-FortiToken/ta-p/193675)

# fortigate + ipa

[Technical Tip: Fortigate LDAP Authentication towards FreeIPA](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Fortigate-LDAP-Authentication-towards-FreeIPA/ta-p/197654)


# wireguard
[WireGuard: Next Generation Kernel Network Tunnel](https://www.wireguard.com/papers/wireguard.pdf)

# Forti... Cloud

[FortiToken Cloud](https://ftc.fortinet.com/dashboard/)

[FortiGate Cloud](https://eucfgportal007.forticloud.com/com.fortinet.gwt.Main/Main.html?logoutUrl=/loginmgrlogin&locale=en_US)


[Deploying FortiGate-VM using Terraform](https://docs.fortinet.com/document/fortigate-public-cloud/7.4.0/aws-administration-guide/549991/deploying-fortigate-vm-using-terraform)

[SD-WAN Transit Gateway Connect](https://docs.fortinet.com/document/fortigate-public-cloud/7.4.0/aws-administration-guide/14501/sd-wan-transit-gateway-connect)

## fortigate through CloudFormation

[FortiOS FGCP AP HA (Single AZ) in AWS](https://github.com/fortinet/aws-cloudformation-templates/blob/main/FGCP/7.2/SingleAZ/README.md)

[Deploying from BYOL AMI](https://docs.fortinet.com/document/fortigate-public-cloud/7.4.0/aws-administration-guide/287546/deploying-from-byol-ami)

[SD-WAN Transit Gateway Connect](https://docs.fortinet.com/document/fortigate-public-cloud/7.4.0/aws-administration-guide/14501/sd-wan-transit-gateway-connect)

[SD-WAN cloud on-ramp](https://docs.fortinet.com/document/fortigate/7.4.2/administration-guide/357448)





## fortigate captive portal ( cloudpath)

[Captive portals](https://help.fortinet.com/fauth/5-3/Content/Admin%20Guides/5_3%20Admin%20Guide/400/406_Captive_portal.htm)



[The typical captive portal workflow for an end-user with a FortiGate/FortiWiFi](https://community.fortinet.com/t5/FortiAuthenticator/Technical-Tip-The-typical-captive-portal-workflow-for-an-end/ta-p/201711)

 End-user browser attempts to go through the FortiGate/FortiWiFi to access a website.

 

- (Optional step) FortiGate/FortiWiFi sends a MAC Authentication Bypass (MAB) RADIUS authentication request using the end-user's MAC address to the FortiAuthenticator.

 

- (Optional step) FortiAuthenticator processes the MAB request. It return an Access-Accept response and authorized group name RADIUS attributes if the MAC address is authorized, or an Access-Accept response without the authorized group name RADIUS attribute otherwise.

 

- (Optional step) Upon an Access-Accept response and correct group membership, the end-user browser bypasses the captive portal and is allowed through to the requested website.

Workflow stops here.

 

- FortiGate/FortiWiFi intercepts the request and redirects the browser to the FortiAuthenticator's captive portal.

The redirect takes the form of an HTTPS request including parameters containing information unique to this particular authentication session.

Here is a FortiGate/FortiWiFi redirect sample:
https://192.168.30.47/portal/?post=http://192.168.30.1:1000/fgtauth&magic=040d028c9aaae999&usermac=6...

 

- FortiAuthenticator successfully authenticates the end-user.

 

- FortiAuthenticator redirects the end-user browser to the FortiGate/FortiWiFi's captive portal API specified in the 'post' parameter of the original captive portal redirect, e.g. http://192.168.30.1:1000/fgtauth in the above sample.

The API call also contains the 'magic' parameter (also from the original redirect), in addition to a username and password.

 

- FortiGate/FortiWiFi uses the 'magic' parameter to associate the API request to the firewall session that triggered the original redirect and triggers a RADIUS authentication request to the FortiAuthenticator using the username and password from the API request.

 

- FortiAuthenticator verifies the credentials from the RADIUS authentication request.

If valid, it returns a RADIUS Access-Accept response containing the appropriate RADIUS attributes.

 

- FortiGate/FortiWiFi redirects the end-user browser to a website.


[Captive portal with Fortigate](https://community.arubanetworks.com/discussion/captive-portal-with-fortigate)

At the website of Fortigate I have found the following:

 

http://cookbook.fortinet.com/using-an-external-captive-portal-for-wifi-security/

 

The web portal page is a script that gathers the user’s logon credentials and sends back to the FortiGate a POST message of the format https://<FGT_IP>:1000/fgtauth with data magic=session_id&username=<username>&password=<password>. (The magic value was provided in the initial FortiGate request to the web server.) The script used for this example is here.

 

I have seen that the initial redirect looks something like:

https://192.168.1.204/guest/fortigate_cp.php?login&post=http://172.16.2.1:1000/fgtauth&magic=030d0d90d699c5a8&usermac=74:da:38:9f:cb:93&apmac=70:4c:a5:5e:3f:24&apip=172.16.2.1&userip=172.16.2.10&ssid=Captive%20portal&apname=FGT51E3U17001115&bssid=00:00:00:00:00:00&_browser=1

 

So the "magic" id is provided by the initial redirect from the fortigate.

[Configuring an external captive portal](https://docs.fortinet.com/document/fortiap/7.4.2/fortiwifi-and-fortiap-configuration-guide/292926/captive-portal-security)

Configuring an external captive portal

An external captive portal is a web page on a web server as opposed to the built-in captive portal on FortiGate. The essential part of the web portal page is a script that gathers the user's logon credentials and sends back to the FortiGate a specifically-formatted POST message. The portal page can also contain links to local information such as legal notices, terms of service and so on. Without authenticating, the user cannot access any other information. This is sometimes called a "walled garden".

On the captive portal page, the user submits credentials, which the script returns to the FortiGate at the URL https://<FGT_IP>:1000/fgtauth with data
magic=session_id&username=<username>&password=<password>.
(The magic value was provided in the initial FortiGate request to the web server.)

To ensure that credentials are communicated securely, enable the use of HTTPS for authentication:

config user setting

set auth-secure-http enable

end

**To configure an auth-mac portal in tunnel mode - CLI:**

To support a MAC authentication portal (such as Cisco ISE authentication) in tunnel mode, you must set portal-type to auth-mac.

config wireless-controller vap
  edit wifi-cap
    set ssid "fortinet-guest"
    set security captive-portal
    set portal-type auth-mac
    set radius-mac-auth enable
    set radius-mac-auth-server "CISCO_ISE"
    set radius-mac-auth-usergroups "registered"
    set external-web "https://<ISE_Portal>:8443/portal/g?p=123456789"
  next
end

[MAC Registration Redirection (Ruckus Cloudpath)](https://community.ruckuswireless.com/t5/Cloudpath-Enrollment-System-ES/MAC-Registration-Redirection/m-p/26131)
[Configuring MAC Registration Lists in the Cloudpath UI](https://docs.commscope.com/bundle/cloudpath-512-mac-registration-guide/page/GUID-FF228CA6-26AA-4400-90E4-8B87CB34CC3D.html)
[MAC Registration Process](https://docs.commscope.com/bundle/cloudpath-58-mac-registration-guide/page/GUID-58BF4AA7-47C6-4AB9-ABAB-7658D544EFAD.html)
[Cloudpath Enrollment System MAC Registra੏on &onfigura੏on Guide, 5.9R4](https://ruckus-support.s3.amazonaws.com/private/documents/4175/cp-5.9r4-mac-reg-guide.pdf?AWSAccessKeyId=AKIAJM3QLNNKLOV235TQ&Expires=1716797886&Signature=diOgM8tffKNjiWH4UipSBA9tHaA%3D)
[Cloudpath Enrollment System MAC n Guide, 5.7](https://support.alcadis.nl/Support_files/Ruckus/Cloudpath//Manuals/Cloudpath%20ES%205.7.x/Cloudpath%20ES%205.7.4732/cp-5.7-mac-reg-guide.pdf)
[Configuring Cloudpath ES to Support MAC Registration](https://support.alcadis.nl/Support_files/Ruckus/Cloudpath/Best%20Practices%20and%20Deployment%20Guide/Deployment%20Guide%20for%20Cloudpath%20MAC%20Registration.pdf)

[Cloudpath Guest Onboarding Using SmartZone and MAC Authentication](https://community.ruckuswireless.com/t5/RUCKUS-Self-Help/Cloudpath-Guest-Onboarding-Using-SmartZone-and-MAC/m-p/56777)

[Captive portals](https://help.fortinet.com/fauth/5-3/Content/Admin%20Guides/5_3%20Admin%20Guide/400/406_Captive_portal.htm)

[Captive Portal Security](https://docs.fortinet.com/document/fortiap/7.4.2/fortiwifi-and-fortiap-configuration-guide/292926/captive-portal-security)
[Technical Tip: How to configure FortiGate Guest Wi-Fi Network using HPE Aruba ClearPass as external captive portal on Bridge mode SSID](https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-configure-FortiGate-Guest-Wi-Fi-Network/ta-p/296760)

[How to enable mac address bypass on FortiGate interfaces](https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-enable-mac-address-bypass-on-FortiGate/ta-p/222371)

>show system interface

config system interface
 edit "wqtn.23.FG-gues"
        set vdom "root"
        set description "Quarantine VLAN"
        set security-mode captive-portal
        set device-identification enable
        set snmp-index 24
        set color 6
        set interface "FG-guest"
        set vlanid 4093
    next 
config system interface
 edit "wqtn.23.FG-gues"
set  security-mac-auth-bypass enable