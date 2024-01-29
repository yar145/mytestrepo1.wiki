[HP Switch Software - Using the CLI](https://support.hpe.com/hpesc/public/docDisplay?docId=c04725125&docLocale=en_US)

[HP 5820 Switch Series - BGP Configuration: Controlling Route Distribution and Reception](https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c03212539#N10011)

Enter system view.

Command: system-view

Enter BGP view.

Command: bgp as-number

Configure manual route summarization.

Command: aggregate ip-address { mask | mask-length } [ as-set | attribute-policy route-policy-name | detail-suppressed | origin-policy route-policy-name | suppress-policy route-policy-name ]*


[HPE FlexNetwork 5510 HI Switch Series Layer 3—IP Routing Configuration Guide](https://techhub.hpe.com/eginfolib/networking/docs/switches/5510hi/5200-0077b_l3-ip-rtng_cg/content/index.htm)

[HP 5820 Switch Series - BGP Configuration: BGP Configuration Examples](https://support.hpe.com/hpesc/public/docDisplay?docId=c03212598&docLocale=en_US)

## Upgrade

<hpl1>boot-loader file flash:/5520HI-CMW710-R6530P03.ipe  slot 1 main


[HP 5500 HI Switch Series (Layer 3—IP Services Configuration Guide)](https://www.catelsys.eu/images/Catelsys/images/2017/04/0-Notices-HPE-5500-L3-Config-Guide.pdf)

Part number: 5998-2378
Software version: Release 5203 and Release 5206

NOTE:
The switch cannot forward encapsulated packets directly according to the destination address and the
routing table. On the switch, encapsulated packets are first sent to the service loopback interface and then
forwarded by the service loopback interface back to the forwarding module, which forwards the packets
at Layer 3.


[	HPE FlexFabric 5940 Switch Series Layer 2—LAN Switching Configuration Guide](https://techhub.hpe.com/eginfolib/networking/docs/switches/5940/5200-1018b_l2-lan_cg/content/index.htm)

(Part number: 5200-1018b
Software version: Release 25xx)


Network requirements
All Ethernet ports on Device A support the tunnel service. Assign Ten-GigabitEthernet 1/0/1 through Ten-GigabitEthernet 1/0/3 to a service loopback group to loop GRE packets sent out by the device back to the device.

Configuration procedure
# Create service loopback group 1, and specify its service type as tunnel.

<DeviceA> system-view
[DeviceA] service-loopback group 1 type tunnel
# Assign Ten-GigabitEthernet 1/0/1 through Ten-GigabitEthernet 1/0/3 to service loopback group 1.

[DeviceA] interface ten-gigabitethernet 1/0/1
[DeviceA-Ten-GigabitEthernet1/0/1] port service-loopback group 1
All configurations on the interface will be lost. Continue?[Y/N]:y [DeviceA-Ten-GigabitEthernet1/0/1] quit
[DeviceA] interface ten-gigabitethernet 1/0/2
[DeviceA-Ten-GigabitEthernet1/0/2] port service-loopback group 1
All configurations on the interface will be lost. Continue?[Y/N]:y [DeviceA-Ten-GigabitEthernet1/0/2] quit
[DeviceA] interface ten-gigabitethernet 1/0/3
[DeviceA-Ten-GigabitEthernet1/0/3] port service-loopback group 1
All configurations on the interface will be lost. Continue?[Y/N]:y [DeviceA-Ten-GigabitEthernet1/0/3] quit
# Create the interface Tunnel 1 and set it to GRE mode. The interface will automatically use service loopback group 1.

[DeviceA] interface tunnel 1 mode gre
[DeviceA-Tunnel1]


