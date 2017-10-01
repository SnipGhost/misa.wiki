## Справочная информация и ссылки

- [Документация Vagrant](https://www.vagrantup.com/docs/)
- [Полезная статья OneDev.net](http://onedev.net/post/302)

## Основные команды

Все команды в документации - [тут](https://www.vagrantup.com/docs/cli/).

```bash
# Создать виртуалку со стандартными настройками box-а
vagrant init НАЗВАНИЕ_БОКСА

# Добавить указанный box (user/boxname)
vagrant box add НАЗВАНИЕ_БОКСА

# Список доступных образов (box-ов)
vagrant box list

# [!] Если несколько виртуалок, то дополняется именем машины

# Запустить отконфигурированные виртуалки
vagrant up

# Просмотреть состояние виртуалок
vagrant status

# Подключиться по SSH
vagrant ssh

# Приостановить виртуалки
vagrant suspend

# Выключить виртуалки
vagrant halt

# Перезагрузить конфиг (без тонкой настройки)
vagrant reload
# С тонкой настройкой (исполнение provision)
vagrant reload --provision
vagrant provision

# Удалить виртуалки в текущем каталоге
vagrant destroy
```

## Пример Vagrantfile

```ruby
Vagrant.configure("2") do |config|

  # Устанавливаем подгрузку образа
  config.vm.box = "hashicorp/precise64"  

  #------------------------------------------------------------------------

  # Определяем функцию настройки виртуалки, на вход принимает:
  #  - config - глобальный config
  #  - hostname - имя хоста, строка
  #  - ip - IP-адрес виртуалки, строка
  #  - type - регулирует какой provision и проброс портов
  def create_node(config, hostname, ip, type = "slave")
    config.vm.define hostname do |host|

      host.vm.hostname = hostname

      # Настраиваем сеть для виртуалки
      host.vm.network "private_network", ip: ip

      # Выполняем на каждой виртуалке скрипт provision.sh
      host.vm.provision "shell", path: "provision.sh"

      # Настраиваем для типов особый проброс портов
      case type
        when "master"
          host.vm.network "forwarded_port", guest: 80, host: 8080
        when "database"
          host.vm.network "forwarded_port", guest: 8080, host: 8081
      end

      # В зависимости от типа - на каждый исполняется свой provision-скрипт
      host.vm.provision "shell", path: "#{type}.sh"

    end
  end

  #------------------------------------------------------------------------

  # Создаем master-ноду
  masterIP = "192.168.10.10"
  masterName = "balancer"
  create_node config, masterName, masterIP, "master"

  # Создаем database-ноду
  dbsIP = "192.168.20.10"
  dbsName = "database"
  create_node config, dbsName, dbsIP, "database"

  # Создаем slave-ноды в цикле
  for num in 1..3
    hostname = "server-#{num}"
    slaveIP = "192.168.10.1#{num}"
    create_node config, hostname, slaveIP
  end

end
```

### <p align="right"> Автор: [Михаил Кучеренко "SnipGhost"](https://vk.com/snipghost), 01.10.2017 </p>