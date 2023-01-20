obtain a list of deleted files which are still held open by applications:

lsof | egrep "deleted|COMMAND"

https://access.redhat.com/solutions/2316


## systemd

[Manage startup using systemd](https://opensource.com/article/20/5/manage-startup-systemd)

[How to automatically restart Linux services with Systemd](https://freshman.tech/snippets/linux/auto-restart-systemd-service/)

[Unit]
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Restart=on-failure
RestartSec=1s

$ sudo systemctl daemon-reload

[Set up self-healing services with systemd](Set up self-healing services with systemd)

## Использование таймеров systemd вместо заданий cron

[Использование таймеров systemd вместо заданий cron](https://habr.com/ru/company/ruvds/blog/512868/)

systemctl status *timer

 Создадим unit-файл с именем myMonitor.service в папке /etc/systemd/system. Он не обязательно должен быть исполняемым.

[Unit]
Description=Logs system statistics to the systemd journal
Wants=myMonitor.timer

[Service]
Type=oneshot
ExecStart=/usr/bin/free

[Install]
WantedBy=multi-user.target

Этот файл, пожалуй, можно назвать простейшим файлом конфигурации сервиса. Теперь давайте проверим его состояние и протестируем его для того чтобы убедиться в том, что он работает так, как ожидается.

[root@testvm1 system]# systemctl status myMonitor.service
● myMonitor.service - Logs system statistics to the systemd journal
     Loaded: loaded (/etc/systemd/system/myMonitor.service; disabled; vendor preset: disabled)
     Active: inactive (dead)
[root@testvm1 system]# systemctl start myMonitor.service
[root@testvm1 system]#

А почему ничего не выводится в консоль? Дело в том, что по умолчанию стандартный вывод (stdout) от программ, запускаемых systemd с помощью unit-файлов сервисов, перенаправляется в журнал systemd. Благодаря этому, по крайней мере, до тех пор, пока соответствующие записи существуют, эти записи можно проанализировать. Заглянем в журнал и поищем записи, относящиеся к нашему сервису и к дню, когда мы проводили испытания. Соответствующая команда будет выглядеть так: journalctl -S today -u myMonitor.service. Ключ -S — это сокращённый вариант --since. Он позволяет указывать временной период, за который утилита journalctl ищет записи. 



------
systemctl list-timers
systemctl list-units

Using systemctl and journalctl
To start the timer:

$ sudo systemctl start certbot-renewal.timer
To enable the timer to be started on boot-up:

$ sudo systemctl enable certbot-renewal.timer
To show status information for the timer:

$ systemctl status certbot-renewal.timer


To show journal entries for the timer:

$ journalctl -u certbot-renewal.service


[Understanding Systemd Units and Unit Files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)


# How rename user in Linux

usermod -l login-name old-name

#  create  pkcs12 from certificates
openssl pkcs12 -export -in client.crt -inkey client.key -certfile ca.crt -name MyClient -out client.p12

