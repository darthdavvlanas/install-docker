# Тестирование роли в Molecule

Molecule поднимает контейнеры с systemd, применяет к ним роль и проверяет результат.
Для каждого сценария выполняется полный цикл:
`destroy → syntax → create → prepare → converge → idempotence → verify → destroy`.

## 1. Сценарии и платформы

| Сценарий | Что проверяет | Платформы |
|---|---|---|
| `default` | установка пакетами (источник по умолчанию для ОС) | debian12, ubuntu2404, fedora43, fedora44, rocky9, alt-p10, alt-p11, arch |
| `distro` | пакеты из репозиториев дистрибутива | debian12, ubuntu2404, fedora44 |
| `tarball` | статические бинарники заданной версии | те же 8, что в `default` |
| `files` | установка из заранее скачанных `.deb` / `.rpm` | debian12, fedora44 |
| `astra` | Astra Linux | astra17, astra18 |

`prepare` создаёт пользователя `tester` и ставит **firewalld**, чтобы проверить его замену.

`verify` проверяет:
- служба `docker` запущена и включена;
- `docker version` и `docker compose version` отвечают (в `tarball` -- ровно заданные версии);
- `daemon.json` применён, `tester` состоит в группе `docker`;
- firewalld не запущен, `iptables --version` показывает `legacy`;
- контейнер `hello-world` запускается.

## 2. Требования к машине для тестов

Linux-хост или ВМ (не LXC) с cgroup v2, **4 ГБ RAM** и **20 ГБ свободного места**. Подойдёт Fedora 44.

### Fedora

```bash
sudo dnf install -y git rsync python3 python3-pip moby-engine
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker          # или перелогиньтесь
```

### Debian / Ubuntu

```bash
sudo apt-get update
sudo apt-get install -y git rsync python3 python3-venv docker.io
sudo usermod -aG docker "$USER"
newgrp docker
```

Если Docker уже установлен из репозитория Docker, повторно ставить его не нужно.

### Модули ядра

Контейнеры не могут загружать модули сами, а роль переключает их на iptables-legacy.
Загрузите модули на хосте:

```bash
sudo modprobe -a overlay br_netfilter ip_tables iptable_filter iptable_nat iptable_raw \
  ip6_tables ip6table_filter ip6table_nat xt_addrtype xt_conntrack

# чтобы модули грузились после перезагрузки
printf '%s\n' overlay br_netfilter ip_tables iptable_filter iptable_nat iptable_raw \
  ip6_tables ip6table_filter ip6table_nat xt_addrtype xt_conntrack \
  | sudo tee /etc/modules-load.d/molecule.conf
```

## 3. Подготовка окружения

```bash
git clone https://github.com/darthdavvlanas/install-docker.git
cd install-docker

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-test.txt
ansible-galaxy collection install -r molecule/requirements.yml

molecule --version     # в списке должен быть драйвер docker
docker info            # должен работать без sudo
```

Все команды ниже выполняются из корня репозитория при активированном `.venv`.

## 4. Запуск

```bash
# линтеры
yamllint .
ansible-lint

# основной сценарий, все платформы (первый раз 15-30 минут)
molecule test

# одна платформа
molecule test -p fedora44

# другой сценарий
molecule test -s tarball
molecule test -s tarball -p alt-p10
molecule test -s distro
molecule test -s files
```

Все сценарии подряд, по одной платформе (меньше нагрузка на диск и память):

```bash
for p in debian12 ubuntu2404 fedora43 fedora44 rocky9 alt-p10 alt-p11 arch; do
  for s in default tarball; do molecule test -s "$s" -p "$p" || echo "FAIL $s $p" >> failed.txt; done
done
for p in debian12 ubuntu2404 fedora44; do molecule test -s distro -p "$p" || echo "FAIL distro $p" >> failed.txt; done
for p in debian12 fedora44; do molecule test -s files -p "$p" || echo "FAIL files $p" >> failed.txt; done
cat failed.txt 2>/dev/null || echo "Все тесты прошли"
```

Успешный прогон заканчивается строкой `SCENARIO RECAP ... failed=0`.

## 5. Отладка

`molecule test` удаляет контейнеры в конце. Для разбора ошибок выполняйте шаги по отдельности:

```bash
molecule create   -s default -p fedora44   # поднять контейнер
molecule prepare  -s default -p fedora44
molecule converge -s default -p fedora44   # применить роль; повторять после правок
molecule idempotence -s default            # второй прогон не должен ничего менять
molecule verify   -s default
molecule login    -s default -h fedora44   # зайти внутрь
  journalctl -u docker --no-pager | tail -50
  systemctl status docker
  exit
molecule destroy  -s default
```

Подробный вывод: `molecule --debug converge -s default -p fedora44`.

Оставить контейнеры после `test`: `molecule test --destroy=never`.

## 6. Настройки через переменные окружения

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `MOLECULE_IMAGE_PREFIX` | `docker.io/library/` | своё зеркало реестра, например `nexus.lab:8082/library/` (не для `astra`) |
| `MOLECULE_PULL` | `true` | `false` -- не скачивать базовые образы заново |
| `MOLECULE_CONTAINER_NETWORK` | `bridge` | сеть для `hello-world`; `none`, если вложенная сеть не работает |
| `MOLECULE_RUN_CONTAINER` | `1` | `0` -- не запускать `hello-world` (нет доступа к Docker Hub) |

```bash
MOLECULE_CONTAINER_NETWORK=none molecule test -p debian12
```

## 7. Astra Linux

Образы берутся из реестра `registry.astralinux.ru`:

```bash
docker pull registry.astralinux.ru/library/astra/ubi17:latest
docker pull registry.astralinux.ru/library/astra/ubi18:latest
molecule test -s astra
```

Если реестр недоступен, проверьте роль на ВМ (раздел 9).

## 8. Частые проблемы

| Симптом | Решение |
|---|---|
| `permission denied ... /var/run/docker.sock` | добавьте себя в группу `docker` и перелогиньтесь |
| `can't initialize iptables table 'nat'` (или `raw`) | загрузите модули ядра (раздел 2) |
| `rsync: command not found` на этапе `create` | установите `rsync` |
| `no space left on device` | `molecule destroy --all; docker system prune -af --volumes` (удалит **все** неиспользуемые образы и тома хоста) |
| `toomanyrequests` от Docker Hub | `docker login` или своё зеркало в `MOLECULE_IMAGE_PREFIX` |
| `Connection failed` при `apt-get update` в ALT | временный сбой зеркала, повторите запуск |
| `hello-world` не запускается внутри контейнера | `MOLECULE_CONTAINER_NETWORK=none` |
| SELinux на хосте мешает systemd | посмотрите `sudo ausearch -m avc -ts recent` |

## 9. Что Molecule не проверяет

Контейнеры используют ядро хоста, поэтому перед эксплуатацией проверьте роль на ВМ (например, в PVE):

- загрузку модулей ядра и состояние после **перезагрузки**;
- SELinux в Fedora/Rocky;
- режимы защищённости Astra Linux (МКЦ, ЗПС);
- реальные правила файрвола.

```bash
# из каталога, в котором роль лежит как roles/docker
ansible-playbook -i inventory.yml playbook.yml
ansible-playbook -i inventory.yml playbook.yml   # второй раз: changed=0
ansible -i inventory.yml all -b -m reboot
ansible -i inventory.yml all -b -a "docker run --rm hello-world"
```

Примеры инвентаря и плейбуков лежат в `examples/`.

Ошибка `Connection failed` при обращении к `ftp.altlinux.org` означает временную недоступность зеркала: повторите запуск сценария для этой платформы.
