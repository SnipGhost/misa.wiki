## Что такое SSH?

[SSH](https://ru.wikipedia.org/wiki/SSH) (англ. Secure Shell — «безопасная оболочка») — сетевой протокол прикладного уровня, позволяющий производить удалённое управление операционной системой и туннелирование [TCP-соединений](https://ru.wikipedia.org/wiki/Transmission_Control_Protocol) (например, для передачи файлов).

Далее буду пользоваться аббревиатурой SSH только для наименования SSH-клиента или SSH-сервера, которые работают на основе этого протокола. Практически в любой системе есть утилита для работы по ssh. В Unix-системах это просто ssh (клиент) и sshd (сервер). В Windows это PuTTY. Они могут немного отличаться, но суть у них одна - обеспечивать удаленное управление системой - принимать и отправлять команды.

Хорошая книга по сетям: [Компьютерные сети, Олифер](https://yadi.sk/i/05ZRcTF83N5uXC).

## Полезные ссылки

SSH для разных систем:  
[Ubuntu](http://help.ubuntu.ru/wiki/ssh)  
[MacOS](https://mediatemple.net/community/products/dv/204405144/using-ssh-in-terminal.app-(mac-os-x))  
[Windows](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Советую также почитать хабр на эту тему: [Полезная статья по основам магии SSH](https://habrahabr.ru/post/122445/).

Небольшие скринкасты от Технопарка@mail.ru  
[Создание ключей в Linux](https://cloud.mail.ru/public/M2jZ/hn3f5aPvK)  
[Создание ключей в Windows](https://cloud.mail.ru/public/KPQp/b2SAFFNLD)  

## Основы основ

Считаем, что у нас есть сервер, например на Ubuntu Linux, где поднят ssh на 2222 порту.  
Адрес сервера: 192.168.1.2  
DNS-имя сервера: server.com  
Имя пользователя: snipghost  

Подключение по SSH (2 аналогичных варианта):
```bash
# ssh логин@имя_хоста -p порт
ssh snipghost@192.168.1.2 -p 2222
ssh snipghost@server.com -p 2222
# P.S. если не указывать -p то по умолчанию порт подставится 22
```

Выполнить одну команду и закрыть соединение:
```bash
# ssh логин@имя_хоста -p порт КОМАНДА
ssh -p 2222 snipghost@server.com ls /etc/
```

Копирование по SSH:
```bash
# С локальной машины на удаленный сервер
scp -p 2222 path/to/localfile snipghost@192.168.1.2:/full/path/to/new/location/

# С удаленного сервера на локальную машину
scp -p 2222 snipghost@192.168.1.2:/full/path/to/file /path/to/put/here
```

Все настройки можно прописать в файл `~/.ssh/config`

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 01.10.2017 </p>