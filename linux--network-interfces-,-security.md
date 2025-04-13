## nmtui

[difference between nmcli connection reload and nmcli device reapply?](https://askubuntu.com/questions/1463458/difference-between-nmcli-connection-reload-and-nmcli-device-reapply)

nmcli connection reload
Reload all connection files from disk. NetworkManager does not monitor changes to connection. So you need to use this command in order to tell NetworkManager to re-read the connection profiles from disk when a change was made to them.

nmcli device reapply {device}
Attempt to update device with changes to the currently active connection made since it was last applied.




Настройки sysctl.conf для усиление безопасности в Linux
[Настройки sysctl.conf для усиление безопасности в Linux](https://g-soft.info/articles/2387/nastroyki-sysctl-conf-dlya-usilenie-bezopasnosti-v-linux/)

# GRE IPIP
[Настройка туннелей GRE и IPIP в Debian и Ubuntu](https://interface31.ru/tech_it/2021/09/nastroyka-tunneley-gre-i-ipip-v-debian-i-ubuntu.html)