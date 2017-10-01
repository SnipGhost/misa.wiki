## Что такое Vagrant и VirtualBox?
[VirtualBox][vb-site] (Oracle VM VirtualBox) — программный продукт виртуализации для всех операционных систем. Если по-простому - позволяет устанавливать виртуальные машины, т.е. настраивать себе внутри основной операционной системы - несколько других, запускающихся не на реальной машине, а на их эмуляции. [(Wikipedia)](https://ru.wikipedia.org/wiki/VirtualBox)

[Vagrant][vagrant-site] (с англ. — «бродяга») — свободное и открытое программное обеспечение для создания и конфигурирования виртуальной среды разработки. Является обёрткой для программного обеспечения виртуализации, например VirtualBox, и средств управления конфигурациями, такими как Chef, Salt и Puppet. [(Wikipedia)](https://ru.wikipedia.org/wiki/Vagrant)

## Зачем это нужно?
В целом, это опциональная утилита, ведь даже в VirtualBox все можно настроить вручную. Однако, это может занять продолжительное время, если нужно настроить сразу кластер виртуальных машин (далее - виртуалок), а если там еще и настройка примерно одинаковая на всех - то это становится совсем уж "увлекательно". Не говоря уж о том, что все это будет крайне плохо переносимо и практически невосстановимо без ~фантомных болей~ проблем.  
Для этого и есть Vagrant - вы просто пишете скрипт на [Ruby][ruby-site], несколько скриптов для разных типов машин на [BASH][bash-wiki] и вуаля - теперь вы можете устанавливать, настраивать и запускать сразу сотни виртуалок одной командой.

## Подготовка к установке

- Вы еще не используете Git? Серьезно? [Статья][WorkGit], [Download](https://git-scm.com/download/).
- Столько свободного места, сколько потребуется на установку VirtualBox, Vagrant и всех виртуалок.  

**P.S.** Для xenopi на windows потребовалось где-то 7-8 Гб.

## Установка на MacOS/Linux

```bash
# Установка vagrant
sudo apt-get install -y git virtualbox virtualbox-dkms
sudo apt-get install -y vagrant

# Загрузка образа стандартной виртуалки
vagrant box add hashicorp/precise64

# Установка скриптов для настройки web-кластера
git clone https://github.com/snipghost/xenopi

# Запуск
cd xenopi
vagrant up

# Ждем завершения авто-установки и авто-настройки
# Можно проверить состояние виртуалок
vagrant status
```

## Установка на Windows

Без танцев с бубном, конечно, не обошлось.

1) Ставим VirtualBox (5.1.26 работала точно) [отсюда](https://www.virtualbox.org/wiki/Downloads)
2) Ставим Vagrant (под свою архитектуру) [отсюда](https://releases.hashicorp.com/vagrant/1.9.6/)
3) Открываем GitBash и клонируем репозиторий:  
```git clone https://github.com/snipghopst/xenopi```  
Переходим в папку с проектом:  
```cd xenopi```
4) Загружаем образ для VirtualBox:  
```vagrant box add hashicorp/precise64```
5) Запускаем установку кластера:  
```vagrant up```  
6) После установки можно проверить состояние виртуалок:  
```vagrant status```  

### Выглядит на Windows это все как-то так:  
<img width="600px" src="https://pp.userapi.com/c837220/v837220769/4c59f/9IjnLWWCJbU.jpg">  
<img width="600px" src="https://pp.userapi.com/c837220/v837220769/4c5b1/XjcPz0CjGhU.jpg">  
<img width="600px" src="https://pp.userapi.com/c837220/v837220769/4c5ba/-JrDc50IeMg.jpg">  
<img width="600px" src="https://pp.userapi.com/c837220/v837220769/4c5c3/8Sor1oCj22Y.jpg">

## В итоге

<img src="https://pp.userapi.com/c841633/v841633825/162c2/4CBCF7p1QKk.jpg">

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 01.10.2017 </p>

[vb-site]: https://www.virtualbox.org/
[vagrant-site]: https://www.vagrantup.com/
[ruby-site]: https://www.ruby-lang.org/ru/
[bash-wiki]: https://ru.wikipedia.org/wiki/Bash
[WorkGit]: https://github.com/SnipGhost/misa/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-Git