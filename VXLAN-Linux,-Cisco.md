## Using a VXLAN to create a virtual layer-2 domain for VMs

[Using a VXLAN to create a virtual layer-2 domain for VMs](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/assembly_using-a-vxlan-to-create-a-virtual-layer-2-domain-for-vms_configuring-and-managing-networking)

[VXLAN & Linux](https://vincent.bernat.ch/en/blog/2017-vxlan-linux)

[Оверлейные сети VXLAN в Linux](https://bitworks.software/2018-09-18-vxlan-and-linux.html)

## Cisco

https://www.cisco.com/c/en/us/support/docs/ip/multicast/200791-Configuration-and-Troubleshooting-of-VxL.html



[Configure VXLAN Feature on Cisco IOS XE Devices](https://www.cisco.com/c/en/us/support/docs/ip/multicast/200791-Configuration-and-Troubleshooting-of-VxL.html)


[Carrier Ethernet Configuration Guide, Cisco ASR 1000 Series Aggregation Services Routers](https://www.cisco.com/c/en/us/td/docs/routers/asr1000/configuration/guide/chassis/ce-xe-3s-asr1000-book/ce-xe-3s-asr1000-book_chapter_010100.html)


[flexible vlan tag rewrite](http://ccie-in-3-months.blogspot.com/2009/06/evc-flexible-vlan-tag-rewrite.html)

[ASR1000 : VxLAN Unicast mode Configuration and Verification](https://protocoholic.com/2018/05/06/asr1000-vxlan-unicast-mode-configuration-and-verification/)

[Carrier Ethernet Configuration Guide, Cisco ASR 1000 Series Aggregation Services Routers](https://www.cisco.com/c/en/us/td/docs/routers/asr1000/configuration/guide/chassis/ce-xe-3s-asr1000-book/ce-xe-3s-asr1000-book_chapter_010100.html)

https://content.cisco.com/chapter.sjs?uri=/searchable/chapter/content/en/us/td/docs/ios-xml/ios/cether/configuration/xe-16-6/ce-xe-16-6-book/evpn-vxlan-l3.html.xml&platform=Cisco%20ASR%201000%20Series%20Aggregation%20Services%20Routers


[why port redirection and DNAT does not work with vxlan](https://serverfault.com/questions/1074549/why-port-redirection-and-dnat-does-not-work-with-vxlan)

[How to configure linux vxlans with multiple unicast endpoints](https://joejulian.name/post/how-to-configure-linux-vxlans-with-multiple-unicast-endpoints/)

[Configure VXLAN Feature on Cisco IOS XE Devices](https://www.cisco.com/c/en/us/support/docs/ip/multicast/200791-Configuration-and-Troubleshooting-of-VxL.html)

[Carrier Ethernet Configuration Guide, Cisco ASR 1000 Series Aggregation Services Routers](https://www.cisco.com/c/en/us/td/docs/routers/asr1000/configuration/guide/chassis/ce-xe-3s-asr1000-book/ce-xe-3s-asr1000-book_chapter_010100.html)


[VXLAN EVPN enable STP passthrough](https://community.cisco.com/t5/switching/vxlan-evpn-enable-stp-passthrough/td-p/3884469)

To pass customers BPDUs you have to use Layer 2 Gateway Spanning Tree Protocol (L2G-STP)

[Detecting and Mitigating Loops in VXLAN Networks](https://blogs.cisco.com/datacenter/detecting-and-mitigating-loops-in-vxlan-networks)

[Configuring VXLAN EVPN Multihoming](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/7-x/vxlan/configuration/guide/b_Cisco_Nexus_9000_Series_NX-OS_VXLAN_Configuration_Guide_7x/b_Cisco_Nexus_9000_Series_NX-OS_VXLAN_Configuration_Guide_7x_chapter_01010.html)
Configuring Layer 2 Gateway STP

**Layer 2 Gateway STP Overview**

Beginning with Cisco NX-OS Release 7.0(3)I5(2), EVPN multihoming is supported with the Layer 2 Gateway Spanning Tree Protocol (L2G-STP). The Layer 2 Gateway Spanning Tree Protocol (L2G-STP) builds a loop-free tree topology. However, the Spanning Tree Protocol root must always be in the VXLAN fabric. A bridge ID for the Spanning Tree Protocol consists of a MAC address and the bridge priority. When the system is running in the VXLAN fabric, the system automatically assigns the VTEPs with the MAC address c84c.75fa.6000 from a pool of reserved MAC addresses. As a result, each switch uses the same MAC address for the bridge ID emulating a single logical pseudo root.

The Layer 2 Gateway Spanning Tree Protocol (L2G-STP) is disabled by default on EVPN ESI multihoming VLANs. Use the spanning-tree domain enable CLI command to enable L2G-STP on all VTEPs. With L2G-STP enabled, the VXLAN fabric (all VTEPs) emulates a single pseudo root switch for the customer access switches. The L2G-STP is initiated to run on all VXLAN VLANs by default on boot up and the root is fixed on the overlay. With L2G-STP, the root-guard gets enabled by default on all the access ports. Use spanning-tree domain <id> to additionally enable Spanning Tree Topology Change Notification(STP-TCN), to be tunneled across the fabric.

evpn esi multihoming 

spanning-tree domain enable
spanning-tree domain 1


[Pseudowire Concepts and troubleshooting](https://www.cisco.com/c/en/us/support/docs/multiprotocol-label-switching-mpls/mpls/212007-Pseudowire-Concepts-and-troubleshooting.html)

OTV

[Wide-Area Networking Configuration Guide: Overlay Transport Virtualization](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/wan_otv/configuration/xe-16/wan-otv-xe-16-book/wan-otv-confg.html)

[ASR1000 OTV Deployment Modes (OTV on a Stick)](https://www.cisco.com/c/en/us/support/docs/content-networking/adaptive-session-redundancy-asr/210440-ASR1000-OTV-Deployment-Modes-OTV-on-a-S.html)

[Trying to setup OTV on ASR1000 between two sites.](https://community.cisco.com/t5/switching/trying-to-setup-otv-on-asr1000-between-two-sites/td-p/2567294)


## L2TPv3

[L2 Bridging Across an L3 Network Configuration Example](https://www.cisco.com/c/en/us/support/docs/ip/layer-two-tunnel-protocol-l2tp/116266-configure-l2-00.html)

[Xconnect over VRF Aware L2TPv3 in ASR1K](https://www.cisco.com/c/en/us/support/docs/multiprotocol-label-switching-mpls/mpls/212979-xconnect-over-vrf-aware-l2tpv3-in-asr1k.html)

[LAN and WAN Configuration Guide, Cisco IOS XE 17.x](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/lan-wan/b-lan-wan/m_wan-l2-tun-pro-v3-xe.html)

The main issue here is that Endpoint is reachable via VRF on ASR1002. The Xconnect endpoint needs to be in Global Routing Table for it to come up. Let us now configure a route for CPE Loopback 1.1.1.1/32 in global pointing to interface GigabitEthernet0/0/0.906 which is itself in VRF.

Once the dummy static route is configured, Xconnect comes up. You can also point it to Null0. This is a workaround to let the router believe that Endpoint is reachable via Global not VRF and is just used for Control Plane. The actual data plane traffic will be via VRF only. 


The IP local interface must be a loopback interface and the loopback interface cannot be in a VRF. Configuring any other interface with the "ip local interface" command results in a nonoperational setting.

[MTU Tuning for L2TP](https://www.cisco.com/c/en/us/support/docs/dial-access/virtual-private-dialup-network-vpdn/24320-l2tp-mtu-tuning.html)

[# PSEUDOWIRE (ETHERNET) EMULATION – basic info – Part1 (AToM) #](https://wonderdam.altervista.org/blog/pseudowire-ethernet-emulation-basic-info/)

[PSEUDOWIRE (ETHERNET) EMULATION – basic info- Part 2 (L2TPv3)](https://wonderdam.altervista.org/blog/pseudowire-ethernet-emulation-basic-info-part-2/)

[Pseudowire Name Spaces (PWE3)](http://www.iana.org/assignments/pwe3-parameters/pwe3-parameters.xhtml)

0x0004	Ethernet Tagged Mode	[RFC4448]
0x0005	Ethernet	[RFC4448]
