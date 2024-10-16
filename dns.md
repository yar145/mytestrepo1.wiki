
[DNS сервер BIND (теория)](https://habr.com/ru/post/137587/)

[FreeDNS - Free subdomain AND domain hosting](http://freedns.afraid.org/zc.php?from=L3N1YmRvbWFpbi8=)

## 12.2. /etc/named.conf
[12.2. /etc/named.conf](https://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-en-4/s1-bind-namedconf.html)

Create Zone Files

First, create required directories, enter:

# mkdir -p /var/named/chroot/var/named/zones

# chown named:named /var/named/chroot/var/named/zones


[How to Configure BIND9 as a Primary DNS Server on Ubuntu 20.04](https://serverspace.io/support/help/bind9-as-a-primary-dns-server-on-ubuntu/)

[УСТАНОВКА И НАСТРОЙКА КЛИЕНТА INADYN ДЛЯ DYNDNS NOIP.COM](https://blackdiver.net/it/linux/491)

# Настройка DNS для рекурсии

[Recursive DNS and FreeIPA](https://adam.younglogic.com/2018/04/recursive-dns-and-freeipa/)

/etc/named.conf
options {
        allow-recursion { any; };

systemctl restart named-pkcs11

[8.1. Configuration File (named.conf)](https://bind9.readthedocs.io/en/latest/reference.html)


## views in BIND 9

[Understanding views in BIND 9, with examples](https://kb.isc.org/docs/aa-00851)

[8.1. Configuration File (named.conf)](https://bind9.readthedocs.io/en/latest/reference.html#options-block-grammar)


[With BIND 9 how can I match-clients in multiple views?](https://serverfault.com/questions/784576/with-bind-9-how-can-i-match-clients-in-multiple-views)

[Configure BIND as a slave DNS server](http://www.microhowto.info/howto/configure_bind_as_a_slave_dns_server.html)



### Round-Robin DNS

[DNS Shuffle Records and Round-Robin (DNS RR)](http://etutorials.org/Networking/Integrated+cisco+and+unix+network+architectures/Chapter+12.+Designing+for+High+Availability/DNS+Shuffle+Records+and+Round-Robin+DNS+RR/)

methods:
* Shuffle? Only one address at any given time from a list of address candidates is presented to the resolver (not possible in BIND, but with commercial load balancers).

* SRV records? An added weight integer specifically describes the ordering (weighted DNS RR). This requires application support, however.

* Sortlists (Example 12-3)? This refers to sorting of all address pools according to the source address of the querying resolver. For a detailed discussion, consult the BIND documentation at http://www.isc.org/products/BIND/.

* Rrset order (Example 12-4)? When a DNS response contains multiple records, it might be useful to configure the order in which the records are placed into the response (shuffle, cyclic round-robin, user-defined).

[10.7. Round Robin Load Distribution](https://docstore.mik.ua/orelly/networking_2ndEd/dns/ch10_07.htm)

options { rrset-order { type A name "*.movie.edu" order cyclic; }; };


## dnsmasq
[Using dnsmasq & nftables together to create DNS block lists](https://www.monotux.tech/posts/2024/08/dnsmasq-netfilter/)

dnsmasq – it can add resolved IP addresses to nftsets

## Energized System

[This Energized System is designed for Unix-like systems, gets a list of domains that serve ads, tracking scripts and malware from multiple reputable sources and creates protection packs that prevents your system from connecting to them.](https://github.com/EnergizedProtection/block)

