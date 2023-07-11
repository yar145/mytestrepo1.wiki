## Proxmox

[Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/index.html)



## cluster

[Introduction to High Availability](https://ubuntu.com/server/docs/ubuntu-ha-introduction)

[Routing in computing cluster](https://askubuntu.com/questions/493623/routing-in-computing-cluster)

[DRBD DRBD (Distributed Replicated Block Device — распределённое реплицируемое блочное устройство)](http://xgu.ru/wiki/DRBD)
DRBD (Distributed Replicated Block Device — распределённое реплицируемое блочное устройство) — это блочное устройство, предназначенное для построения отказоустойчивых кластерных систем на операционной системе Linux. DRBD занимается полным отражением (mirroring) по сети всех операций с блочным устройством. Можно считать, что DRBD это сетевой RAID-1.

DRBD берёт данные, записывает их на локальный диск и пересылает на другой хост. На другом хосте они тоже записываются на диск.

Помимо DRBD в кластере должно быть ещё два важных компонента:

cluster membership service (в качестве которого чаще всего выступает heartbeat);
приложение, работающее поверх распределённого блочного устройства.
Примеры приложений:

Файловая система c fsck;
Журналируемая файловая система;
СУБД;
домен Xen.
DRBD работает как модуль ядра Linux. В других операционных системах DRBD использоваться не может. В качестве альтернативы DRBD для OpenSolaris можно рассмотреть Sun StorageTek Availability Suite (сокращённо AVS) , а в FreeBSD - HAST.

[править]

LXC

[Containers - LXC](https://ubuntu.com/server/docs/containers-lxc)

[LXD is now under Canonical](https://linuxcontainers.org/lxd/)

[How to setup a basic LXD cluster](https://ubuntu.com/tutorials/how-to-setup-a-basic-lxd-cluster#1-overview)

[About clustering](https://linuxcontainers.org/lxd/docs/master/explanation/clustering/)
