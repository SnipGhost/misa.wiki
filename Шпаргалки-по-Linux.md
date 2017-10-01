## Полезные ссылки

#### Мануалы
- [Сборник всех мануалов, в т.ч. на русском](https://www.opennet.ru/man.shtml)
- [Права доступа на русском](http://help.ubuntu.ru/wiki/%D1%81%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82%D0%BD%D1%8B%D0%B5_%D0%BF%D1%80%D0%B0%D0%B2%D0%B0_unix)
- [Права доступа на английском](https://wiki.archlinux.org/index.php/File_permissions_and_attributes)
- [Материалы курса BALinux Технопарк@mail.ru](https://cloud.mail.ru/public/EoT2/zPeiH9mup)
- [Где смотреть логи](https://habrahabr.ru/post/332502/)
- [Работа с фоновыми процессами, fg](https://rtfm.co.ua/linux-upravlenie-fonovymi-processami/)
- [Фоновые процессы на Хабре](https://habrahabr.ru/post/112539/)
- [SSH ForwardAgent](https://debian.pro/567)

#### Команды Linux
- [Справочник по Linux-командам, CTRL+F](https://putty.org.ru/articles/unix-linux-ref.html)
- [Немного команд-лайфхаков](https://habrahabr.ru/post/228999/)
- [Человеко-читаемое, для новичков](https://losst.ru/42-komandy-linux-kotorye-vy-dolzhny-znat)
- [Очень большой бытовой набор команд, CTRL+F](http://forum.ubuntu.ru/index.php?topic=14535.15)

#### Работа с программами
- [Команды vim](https://vim.rtorr.com/lang/ru/)
- [Команды nano](http://help.ubuntu.ru/wiki/nano)
- [Настройка SSH](http://help.ubuntu.ru/wiki/ssh)

## Полезно для начинающего

```bash
# Вывести основной список команд
help

# Часто бывает что вывод не влазит в окошко виртуалки
# Тогда помогает less - можно скроллить стрелочками, выход: q
help | less

# Открыть мануал на ЧТОУГОДНО: man ЧТОУГОДНО
man man
man less
man stdio

# Показать последние команды
history

# Вывести 13 последних команд
history | tail -n13

# Перейти в домашний каталог
cd ~

# Вывести список ВСЕХ файлов в директории
ls -la
la -la /path/to/dir

# Сменить права на исполнение для скрипта
chmod +x script.sh

# Запустить скрипт в текущей директории
./script.sh
```

### В Linux man-ах есть все. Абсолютно все.
<img src="https://habrastorage.org/getpro/habr/post_images/5a0/ba4/19d/5a0ba419d1e5a09c942d15c3adf9d7aa.png">  
<img src="https://habrastorage.org/getpro/habr/post_images/796/b68/4dc/796b684dc9f4202b8e4661f677d17061.png">

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 01.10.2017 </p>