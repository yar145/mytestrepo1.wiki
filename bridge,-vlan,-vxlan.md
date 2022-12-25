## bridges, vlans:

[Network bridge](https://wiki.archlinux.org/title/network_bridge)

[Comparison of BRCTL and BRIDGE commands](https://sgros-students.blogspot.com/2013/11/comparison-of-brctl-and-bridge-commands.html)

[Linux Command: Bridge Usage](https://linuxhint.com/linux-command-bridge-usage/)

[Bridged interfaces and VLAN tags](https://unix.stackexchange.com/questions/546136/bridged-interfaces-and-vlan-tags)


## bridgs, vxlan:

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

[Direct bridging of Windows platform to the VXLAN](https://communities.vmware.com/t5/VMware-NSX-Discussions/Direct-bridging-of-Windows-platform-to-the-VXLAN/td-p/1805347)

A Windows base open source tool UBridge has been release to allow the direct bridge of standalone Windows machine to the VXLAN without any VXLAN gateway switch.

UBridge is an user space program that can be run on most kinds of Windows platform (XP/Vista/Win 7/8/ Win servers etc.) provided that the Windows support the Winpcap tool.

UBridge supports the standard multicast transport, you can refer the following URL:

http://apps.e5link.com/Blog/?e=91956&d=08/24/2015&s=Bridge%20standalone%20Windows%20PC%20using%20UBr...

It also supports the unicast mode (Head End Replication) as discussed under:

http://apps.e5link.com/Blog/?e=92193&d=10/01/2015&s=VXLAN%20on%20standalone%20Windows%20machine%20us...

Some other enhancements which includes VXLAN payload encryption, access/provider mode VTEPs that let you extend your VXLAN over the Internet behind PAT/NAT device. Pls refer to the following URL for detail:

http://apps.e5link.com/Blog/?e=92313&d=10/22/2015&s=Extend%20your%20VXLAN%20anywhere%20over%20the%20...

## cisco:

[Configure VXLAN Feature on Cisco IOS XE Devices](https://www.cisco.com/c/en/us/support/docs/ip/multicast/200791-Configuration-and-Troubleshooting-of-VxL.html)

[Carrier Ethernet Configuration Guide, Cisco ASR 1000 Series Aggregation Services Routers](https://www.cisco.com/c/en/us/td/docs/routers/asr1000/configuration/guide/chassis/ce-xe-3s-asr1000-book/ce-xe-3s-asr1000-book_chapter_010100.html)


## clouds:

[Connect a VXLAN-EVPN DC to the Public Cloud the right way](https://dc-networks.net/2020/06/21/connect-a-vxlan-evpn-dc-to-the-public-cloud-the-right-way/)

[How to extend your ACI Fabric to Public Cloud](https://www.ciscolive.com/c/dam/r/ciscolive/us/docs/2019/pdf/BRKACI-2690.pdf)

[F5: Manual Chapter : Configuring Network Virtualization Tunnels](https://techdocs.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/bigip-tmos-tunnels-ipsec-13-1-0/2.html)

[VXLAN on Ravello between Google and Amazon EC2](https://blog.mwpreston.net/2015/04/27/vxlan-on-ravello-between-google-and-amazon-ec2/)