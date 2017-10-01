# Что это за штука? #

[**Git**](http://git-scm.com) - распределённая система управления версиями. Грубо говоря, это комплекс утилит, который позволяет вам отслеживать все изменения файлов, компоновать разные нововведения в новую версию, работать параллельно с несколькими людьми, а если все пойдет плохо, то откатиться до момента, откуда проблема началась и исправить все. Даже принц Персии так не может.

[**GitHub**](http://github.com) - (не путайте с Git) это крупнейший веб-сервис для хостинга IT-проектов и их совместной разработки. Сюда вы можете загружать свои разработки в виде git-репозиториев, обсуждать их, формировать команды для работы над ними, и т.д.

[**GitLab**](http://gitlab.com) - по-сути, чтобы там не говорили, но это аналог (почти что клон) GitHub, но более свободный. Всё тот же функционал, написан на Ruby Дмитрием Запорожцем. Но значительно менее популярен.

**P.S.** Репозиторий, хранилище — место, где хранятся и поддерживаются какие-либо данные. Чаще всего данные в репозитории хранятся в виде файлов, доступных для дальнейшего распространения по сети. [(Wiki)](https://ru.wikipedia.org/wiki/%D0%A0%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9)

## Как Git работает и где научиться? ##

**Наиболее быстрый и качественный вводный курс (на мой взгляд) вы можете найти [тут](https://githowto.com/ru).**  
Однако, его изучение займет некоторое время.  
Понимаю, что не всем это интересно... Поэтому приведу ниже СУПЕР-быстрый вводный курс.

Офигенная книга:  
[Чакон С. - Pro Git (2013)](https://yadi.sk/i/pGooY9Bg3NNTNU)  
[Чакон С. - Pro Git (2016)](https://yadi.sk/d/-S1XwxdB3LUjZD)

### Подготовка ###

Скачаем и установим GIT для своей ОС ну например [отсюда](https://git-scm.com/downloads).   

Далее, настроим все под себя:
```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@whatever.com"
git config --global core.autocrlf true
git config --global core.safecrlf true
```

### Создание репозитория ###

Подготовим некоторую директорию командой: `git init`

Затем выполним `git status` и посмотрим на результат:
```
On branch master
nothing to commit (working directory clean)
```

Добавим ряд файлов в эту директорию, например, файл: `main.cpp`

Выполним `git status` снова:
```
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        main.cpp

nothing added to commit but untracked files present (use "git add" to track)
```

Теперь проиндексируем ВСЕ изменения командой: `git add .`

Снова `git status`:
```
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   main.cpp

```

Внесем некоторые изменения в файл main.cpp, и опять `git status`:
```
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   main.cpp

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   main.cpp

```

Ладно хорош мучить репозиторий, сделаем первый коммит (init не в счет), предварительно проиндексировав изменения: 
```bash
git add .
git commit -m "first commit"
```

Ура, теперь у нас есть первый коммит.

**P.S.** Коммит (от англ. commit - фиксировать) - сохранение, фиксация (в архиве, репозитории и др.) изменений в программном коде. Мы как бы ставим себе точку-портал, к состоянию которой всегда сможем вернуться.

### Выведем историю коммитов в красивом виде ###

Предварительно добавим алиас (сокращение команды):
```bash
git config --global alias.hist "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"
```

Я добавил пару коммитов сверх того, что было, для наглядности.

теперь так: `git hist`:
```bash
* 452cf54 (3 seconds ago) <SnipGhost> - (HEAD -> master) Fixed some bugs
* 623b81e (59 seconds ago) <SnipGhost> - second commit
* b1e83f8 (7 minutes ago) <SnipGhost> - first commit
```

## И зачем нам тогда GitHub? ##

Ну очевидно, что я до сих пор ничего не сказал про удаленную работу в команде, о которой так радостно вещал в начале статьи. 

Для того и нужен. Вообще говоря, для того, чтобы загружать свои изменения куда-либо не обязательно нужен GitHub, аналогов полно. Например, Bitbucket или GitLab. Но самым красивым и популярным является GitHub, поэтому будем использовать именно его. Основная задача удаленного git-репозитория - служить основным хранилищем кода, для того, чтобы программисты могли скооперироваться и работать вместе параллельно.

Работает это так:  

1. Мы собираемся вместе, обсуждаем все и создаем удаленный git-репозиторий на каком-нибудь сервере, доступном для всех членов команды (например, на GitHub-е)
2. Каждый клонирует его себе на локальную машину командой `git clone https://github.com/MATNR/HomeWork` (адрес любой)
3. Создает себе ветку, например feature: `git branch feature` (где feature - имя новой ветки)
4. Переключается на нее: `git checkout feature`  

   >  Вместо 3 и 4 можно аналогично выполнить: `git checkout -b feature`

5. Вносит изменения, индексирует их, коммитит. (См. выше)
6. ТЕСТИРУЕТ, ИСПРАВЛЯЕТ, ТЕСТИРУЕТ ... покуда все не будет относительно в порядке.
7. Если проходит какое-то время между его работой, то он ОБЯЗАТЕЛЬНО загружает накопившиеся изменения с сервера: `git pull`
8. Загружает свои изменения на сервер: `git push origin feature` (заранее подготовлена ссылка на origin)
9. Вся команда обсуждает нововведения и делает merge веток - profit

#### Подготовка origin ####

При [создании нового репозитория][new-repo] на github вам предложат варианты его наполнения в числе которых и этот:

Соответственно копируем адрес созданного удаленного git-репозитория...
```bash
git remote add origin https://github.com/USER_NAME/REPOSITORY
git push -u origin master
```

[new-repo]: <https://github.com/new>

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 19.11.2016 </p>