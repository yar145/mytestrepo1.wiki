

[Configure EAP profiles and settings in Windows](https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles?tabs=netsh-wifi%2Cpowershell-vpn%2Csettings-wifi%2Cgroup-policy-wifi#xml-profiles)

[Bootstrap profile sample](https://learn.microsoft.com/en-us/windows/win32/nativewifi/bootstrap-profile-sample)

[Extensible Authentication Protocol (EAP) for network access](https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/network-access?tabs=peap%2Cserveruserprompt-peap%2Ceap-sim#extensible-authentication-protocol-eap-for-network-access)

[Add Wi-Fi settings for Windows 10/11 devices in Intune](https://learn.microsoft.com/en-us/mem/intune/configuration/wi-fi-settings-windows)

[WPA2-Enterprise with TLS profile sample](https://learn.microsoft.com/en-us/windows/win32/nativewifi/wpa2-enterprise-with-tls-profile-sample)

[Provision a Wi-Fi profile via a website](https://learn.microsoft.com/en-us/windows/win32/nativewifi/prov-wifi-profile-via-website)

[WLANProfile element](https://learn.microsoft.com/en-us/windows/win32/nativewifi/wlan-profileschema-wlanprofile-element)

[Deploy Password-Based 802.1X Authenticated Wireless Access](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/wireless/a-deploy-8021x-wireless-access)

[How to include explicit credentials in a EAP-TTLS with MSCHAPv2 Passpoint profile?](https://learn.microsoft.com/en-us/answers/questions/1360790/how-to-include-explicit-credentials-in-a-eap-ttls)

[Considerations and known issues when using Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues)

[Используйте пользовательский профиль устройства для создания профиля Wi-Fi с предварительным ключом в Intune](https://learn.microsoft.com/ru-ru/mem/intune/configuration/wi-fi-profile-shared-key)

[ user.wifi](https://github.com/alphagov/user.wifi/blob/master/profiles/windows-WLANProfile.xml)

[How to enable computer-only authentication for a 802.1X-based network in Windows Vista ](https://homeworks.it/Pdf/How%20to%20Enable%20Computer-Only%20Authentication%20802.1X-Based%20Windows%20Vista.pdf)

netsh lan export profile folder=c:\
• If you are using a wireless network connection, type the following line:
netsh wlan export profile folder=c:\
3. Modify the network profile in the XML file to specify computer-only authentication. To do this, follow these
steps:
a. Start Notepad, and then open the XML file.
b. In the XML file, locate the section that contains the OneX settings. The following is an example of this
section:
<OneX xmlns="http://www.microsoft.com/networking/OneX/v1">
 <authMode>machineOrUser</authMode>
 <EAPConfig>...</EAPConfig>
 </OneX>
c. Modify the <authMode> line as follows:
The following is an example of the section that contains the OneX settings after it is modified:
<authMode>machine</authMode>
<OneX xmlns="http://www.microsoft.com/networking/OneX/v1">
 <authMode>machine</authMode>
 <EAPConfig>...</EAPConfig>
 </OneX>
d. Save, and then close the XML file.
4. Add the network profile that you modified. To do this, type one of the following lines at the command prompt,
depending on whether the network profile is for a wired or a wireless network connection. Then, press ENTER.
• If the network profile is for a wired network connection, type the following line:
netsh lan add profile filename=PathofXMLFile
• If the network profile is for a wireless network connection, type the following line:
netsh wlan add profile filename=PathOfXMLFile
Value Description
machineOrUser Use computer-only credentials or user-only credentials. When a user is logged on, the user's
credentials are used for authentication. When no user is logged on, computer-only credentials are
used for authentication.
machine Use computer-only credentials.
user Use user-only credentials.
guest Use guest-only credentials



## Credential Guard

[Considerations and known issues when using Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues)


