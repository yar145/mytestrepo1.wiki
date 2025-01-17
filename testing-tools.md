[Qualys Community Edition](Qualys Community Edition)

[Kali Linux Penetration Testing Tutorial: Step-By-Step Process](Kali Linux Penetration Testing Tutorial: Step-By-Step Process)

[SQL Injection Scanner](SQL Injection Scanner)

[Detecting SQL injection flaws online](Detecting SQL injection flaws online)

[FREE ONLINE security scanner for HTTP response headers.](FREE ONLINE security scanner for HTTP response headers.)

## traffice control

[Simulate network latency on specific port using tc](https://stackoverflow.com/questions/40196730/simulate-network-latency-on-specific-port-using-tc)

yum install iproute-tc

sudo tc qdisc add dev eth1 root handle 1: prio priomap 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
sudo tc qdisc add dev eth1 parent 1:2 handle 20: netem delay 3000ms
sudo tc filter add dev eth1 parent 1:0 protocol ip u32 match ip sport 7000 0xffff flowid 1:2

tc filter add dev tun0 parent 1:0  protocol ip u32 match ip src 172.16.17.18/32 flowid 1:2


tc qdisc show
tc -s filter show 

tc filter show dev tun0
tc filter delete dev tun0 prio 49148