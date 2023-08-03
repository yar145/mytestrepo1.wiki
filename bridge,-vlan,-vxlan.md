## bridges, vlans:

[Network bridge](https://wiki.archlinux.org/title/network_bridge)

[Comparison of BRCTL and BRIDGE commands](https://sgros-students.blogspot.com/2013/11/comparison-of-brctl-and-bridge-commands.html)

[Linux Command: Bridge Usage](https://linuxhint.com/linux-command-bridge-usage/)

[Bridged interfaces and VLAN tags](https://unix.stackexchange.com/questions/546136/bridged-interfaces-and-vlan-tags)

[Port mirroring with Linux bridges](https://unix.stackexchange.com/questions/335284/how-can-we-create-multiple-dummy-interfaces-on-linux)


 tc qdisc show
 tc qdisc show dev wlp0s20f3

 ip link add dummy0 type dummy

 tc filter add dev wlp0s20f3 parent ffff: protocol all u32 match u8 0 0  action mirred egress mirror dev dummy0

 ifconfig dummy0 up
 
 tc qdisc add dev wlp0s20f3 handle 1: root prio
 
 tc filter add dev wlp0s20f3 parent 1: protocol all u32 match u8 0 0  action mirred egress mirror dev dummy0
 tc qdisc show 



## bridges, vxlan:

[How to Configuration VXLAN in Ubuntu 16.04](https://createnetech.tistory.com/3)

1.	Install the Linux Bridge and configuration.

apt-get install bridge-utils

brctl addbr vbr0

ip address add 192.168.0.1/24 dev vbr0

ifconfig vbr0 up

2.	Configure VXLAN with Unicast
 ip link add name vxlan42 type vxlan id 42 dev bond0 remote 147.75.73.195 local 147.75.75.185 dstport 4789

3.	Add VXLAN interface on Linux Bridge
 brctl addif vbr0 vxlan42

 ifconfig vxlan42 up


[How to configure linux vxlans with multiple unicast endpoints](https://joejulian.name/post/how-to-configure-linux-vxlans-with-multiple-unicast-endpoints/)


[Linux Bridge, l2-overlays, E-VPN!](https://legacy.netdevconf.info/2.2/slides/prabhu-linuxbridge-tutorial.pdf)

[How to configure routing in/out of VXLAN](https://serverfault.com/questions/1091374/how-to-configure-routing-in-out-of-vxlan)

- Define a bridge:
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-cloudbr0
DEVICE=cloudbr0
TYPE=Bridge
ONBOOT=yes
BOOTPROTO=static
IPV6INIT=no
IPV6_AUTOCONF=no
DELAY=5
STP=no
USERCTL=no
NM_CONTROLLED=no
IPADDR=192.168.200.1
NETMASK=255.255.255.0
DNS1=10.10.0.2
EOF

- Read the above config file and create the bridge
systemctl restart network

-VXLAN
ip link add vxlan100 type vxlan id 100 dstport 4789 local 10.10.128.84 group 224.10.0.1 dev eth0 ttl 5
brctl addif cloudbr0 vxlan100
ip link set up dev vxlan100


[how to set vxlan tunnel as trunk? vlan mapping to vxlan vni?](https://forum.proxmox.com/threads/how-to-set-vxlan-tunnel-as-trunk-vlan-mapping-to-vxlan-vni.109735/)

**Windows-----------**

[Handy TCP/IP Server/Client Tools](https://sourceforge.net/projects/iptools/)

[Direct bridging of Windows platform to the VXLAN](https://communities.vmware.com/t5/VMware-NSX-Discussions/Direct-bridging-of-Windows-platform-to-the-VXLAN/td-p/1805347)

A Windows base open source tool UBridge has been release to allow the direct bridge of standalone Windows machine to the VXLAN without any VXLAN gateway switch.

UBridge is an user space program that can be run on most kinds of Windows platform (XP/Vista/Win 7/8/ Win servers etc.) provided that the Windows support the Winpcap tool.

UBridge supports the standard multicast transport, you can refer the following URL:

http://apps.e5link.com/Blog/?e=91956&d=08/24/2015&s=Bridge%20standalone%20Windows%20PC%20using%20UBr...

It also supports the unicast mode (Head End Replication) as discussed under:

http://apps.e5link.com/Blog/?e=92193&d=10/01/2015&s=VXLAN%20on%20standalone%20Windows%20machine%20us...

Some other enhancements which includes VXLAN payload encryption, access/provider mode VTEPs that let you extend your VXLAN over the Internet behind PAT/NAT device. Pls refer to the following URL for detail:

http://apps.e5link.com/Blog/?e=92313&d=10/22/2015&s=Extend%20your%20VXLAN%20anywhere%20over%20the%20...



[ VXLAN on standalone Windows machine using head end replication feature of UBridge (Part 2)](http://apps.e5link.com/Blog/?e=92194&d=10/01/2015&s=VXLAN%20on%20standalone%20Windows%20machine%20using%20head%20end%20replication%20feature%20of%20UBridge%20(Part%202))


To bridge a Windows’ interface to VXLAN on remote VTEP, you need to create 2 legs – one is for the Windows interface to be bridged, the other is to the VXLAN.

You can refer to my [other blog for the multicast configuration](http://apps.e5link.com/blog/?e=91958&d=08/24/2015&s=Bridge%20standalone%20Windows%20PC%20to%20the%20VXLAN%20in%20VMware%20%28Part%203%29). Actually the difference is only the VXLAN leg for the HER configuration.
The syntax is:

<VNID>#V:E@<local_vtep>:<remote_vtep>[+<remote_vtep>]...[:<port>]

E.g. to bridge your local loopback interface using your local VTEP address 10.10.1.33 to 2 other VTEPs with IP address 10.10.1.63 and 10.80.1.1 using UDP port 8472.  

Then execute the following command:

C:\>ubdg 5000#V:E@10.10.1.33:10.10.1.63+10.80.1.1:8472 5000#W:E

UBridge will prompt you to select the interface to be bridged (e.g. loopback), note that DO NOT select the interface with the VTEP address.

......
......
Then execute the UBridge on PC 10.10.1.33 (please refer to [my previous blog entry](http://apps.e5link.com/Blog/?e=92193&d=10/01/2015&s=VXLAN%20on%20standalone%20Windows%20machine%20using%20head%20end%20replication%20feature%20of%20UBridge%20%28Part%201%29) for the explanation of this command):

C:\>ubdg 5000#V:E@10.10.1.33:10.10.1.63+10.80.1.1 5000#W:E

Similarly, for PC 10.10.1.63:

C:\>ubdg 5000#V:E@10.10.1.63:10.10.1.33+10.80.1.1 5000#W:E



## cisco:

[Configure VXLAN Feature on Cisco IOS XE Devices](https://www.cisco.com/c/en/us/support/docs/ip/multicast/200791-Configuration-and-Troubleshooting-of-VxL.html)

[Carrier Ethernet Configuration Guide, Cisco ASR 1000 Series Aggregation Services Routers](https://www.cisco.com/c/en/us/td/docs/routers/asr1000/configuration/guide/chassis/ce-xe-3s-asr1000-book/ce-xe-3s-asr1000-book_chapter_010100.html)


## clouds:

[Connect a VXLAN-EVPN DC to the Public Cloud the right way](https://dc-networks.net/2020/06/21/connect-a-vxlan-evpn-dc-to-the-public-cloud-the-right-way/)

[How to extend your ACI Fabric to Public Cloud](https://www.ciscolive.com/c/dam/r/ciscolive/us/docs/2019/pdf/BRKACI-2690.pdf)

[F5: Manual Chapter : Configuring Network Virtualization Tunnels](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/bigip-tmos-tunnels-ipsec-13-1-0/2.html)

[VXLAN on Ravello between Google and Amazon EC2](https://blog.mwpreston.net/2015/04/27/vxlan-on-ravello-between-google-and-amazon-ec2/)