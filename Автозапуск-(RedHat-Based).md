## Настройка автозапуска 

**На RedHat-Based дистриутиве (Fedora, CentOS, RHEL)**

```bash
nano /etc/init.d/myscript
```

Набиваем вот такого типа файлик:
```bash
#!/bin/bash
# chkconfig: 345 20 80
# description: lamp autorun

# Source function library.
. /etc/init.d/functions

start() {
    # code to start app comes here 
    # example: lampp start &
}

stop() {
    # code to stop app comes here 
    # example: lampp stop &
}

case "$1" in 
    start)
       start
       ;;
    stop)
       stop
       ;;
    restart)
       stop
       start
       ;;
    status)
       lampp status
       ;;
    *)
       echo "Usage: $0 {start|stop|status|restart}"
esac

exit 0 
```

Не забываем менять права на файл:
```bash
chmod +x /etc/init.d/myscript
```

Собственно прописываем в автозагрузку:
```bash
chkconfig --add myscript 
chkconfig --level 345 myscript on 
```

Проверяем:
```bash
# Check the script is indeed enabled - you should see "on" for the levels you selected
chkconfig --list | grep myscript
```

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 01.10.2017 </p>