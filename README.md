# Ansible-роль `docker`

Версия роли: **2026.12.24-2**

Роль ставит Docker Engine и Docker Compose v2. Источник выбирается переменными: репозиторий `download.docker.com`, репозитории дистрибутива, готовые пакеты или статический tarball нужной версии. Роль ставит все зависимости, загружает модули ядра, настраивает `daemon.json`, добавляет пользователей в группу `docker` и **заменяет firewalld на iptables-legacy**.

## Поддерживаемые ОС

| Семейство | Дистрибутивы | `repo` | `distro` | `files` | `tarball` |
|---|---|---|---|---|---|
| debian | Debian 11/12/13, Ubuntu 22.04+, Mint, Kali, Pop!_OS, Raspbian и др. производные | да (по умолчанию) | да | `.deb` | да |
| redhat | **Fedora** (в т.ч. DNF5), RHEL, Rocky, AlmaLinux, CentOS Stream, Oracle Linux | да (по умолчанию) | только Fedora (`moby-engine`) | `.rpm` | да |
| altlinux | ALT Linux 10 (p10), 11 (p11), Sisyphus | = distro | да (по умолчанию) | `.rpm` | да |
| astra | Astra Linux SE 1.7, 1.8 | да (buster / bookworm) | да (по умолчанию) | `.deb` | да |
| archlinux | Arch Linux, Manjaro, EndeavourOS и др. | = distro | да (по умолчанию) | `.pkg.tar.zst` | да |

Семейство определяется по `ansible_os_family` и `/etc/os-release` (`ID`, `ID_LIKE`), поэтому производные распознаются без отдельной настройки.

## Требования

- ansible-core **2.15+** (протестировано на 2.19/2.20);
- коллекция `community.general` (модули `apt_rpm`, `pacman`, `alternatives`, `modprobe`, `ini_file`);
- на целевых хостах: systemd, Python 3, права `sudo` (`become`);
- для `repo` / `tarball` без `*_src` нужен доступ хоста к `download.docker.com` и `github.com`.

```bash
ansible-galaxy collection install -r requirements.yml
```

## Установка роли

Каталог роли должен называться `docker` (или задайте `name` в requirements):

```yaml
# requirements.yml вашего проекта
roles:
  - name: docker
    src: https://github.com/darthdavvlanas/install-docker.git
    scm: git
    version: 2026.12.24-2
collections:
  - name: community.general
```
```bash
ansible-galaxy install -r requirements.yml -p roles/
ansible-galaxy collection install -r requirements.yml
```

Либо просто: `git clone https://github.com/darthdavvlanas/install-docker.git roles/docker`.

## Быстрый старт

```yaml
- name: Install Docker
  hosts: docker_hosts
  become: true
  roles:
    - role: docker
      vars:
        docker_users: [ansible]
```
```bash
ansible-playbook -i inventory.yml playbook.yml
```

Готовые примеры лежат в [`examples/`](examples/).

## Способы установки

### 1. Из репозитория Docker (`package` + `repo`)

По умолчанию для Debian/Ubuntu-подобных систем и Fedora/EL. Ставятся `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`.

```yaml
docker_install_method: package
docker_package_source: repo
# последняя версия:
docker_package_pin_version: false
# или закрепить версию:
# docker_package_pin_version: true
# docker_version: "28.3.2"
```

Закрепление версии: для apt используется шаблон `docker-ce=5:<версия>*`, для dnf — `docker-ce-<версия>`. Версия `containerd.io` и плагинов не закрепляется.

Особенности:
- **Производные Debian/Ubuntu**: ОС репозитория и кодовое имя определяются по `UBUNTU_CODENAME` / `DEBIAN_CODENAME` / `VERSION_CODENAME`. Для экзотики (например, Kali) задайте их явно: `docker_apt_repo_os: debian`, `docker_apt_codename: bookworm`.
- **Свежая Fedora**: если в репозитории Docker ещё нет каталога для вашей версии (ошибка 404 на `repomd.xml`), задайте `docker_rpm_releasever: "43"`.
- **EL**: для RHEL берётся `linux/rhel`, для остальных `linux/centos`. Переопределяется переменной `docker_rpm_repo_os`.
- **Astra Linux**: используется репозиторий Debian (`buster` для 1.7, `bookworm` для 1.8, карта `docker_apt_codename_map`). Учтите, что Docker больше не выпускает новые версии для buster. В режиме ЗПС/МКЦ рекомендуется пакет `docker.io` из репозитория Astra (`distro`).
- **ALT / Arch**: у Docker нет своего репозитория, поэтому `repo` работает как `distro`.

Перед установкой удаляются конфликтующие пакеты (`docker.io`, `podman-docker`, `moby-engine` и др.). Это отключается через `docker_remove_conflicting_packages: false`.

### 2. Из репозиториев дистрибутива (`package` + `distro`)

| Семейство | Пакеты |
|---|---|
| Debian | `docker.io`, `docker-compose` |
| Ubuntu и производные | `docker.io`, `docker-compose-v2` |
| Astra | `docker.io`, `docker-compose` |
| Fedora | `moby-engine`, `docker-compose` |
| ALT | `docker-engine`, `docker-cli`, `docker-buildx`, `docker-compose-v2` (p10) или `docker-compose` (p11+) |
| Arch | `docker`, `docker-buildx`, `docker-compose` |

```yaml
docker_package_source: distro
```

В EL Docker в штатных репозиториях отсутствует, и роль завершится с понятной ошибкой. Список пакетов можно переопределить в инвентаре через `__docker_distro_packages`.

### 3. Из готовых пакетов (`package` + `files`)

Подходит для закрытых контуров. Пакеты лежат на управляющей машине, роль копирует их в `docker_package_files_remote_dir` и ставит:

```yaml
docker_package_source: files
docker_package_files:
  - files/pkgs/containerd.io_1.7.27-1_amd64.deb
  - files/pkgs/docker-ce-cli_28.3.2-1~debian.12~bookworm_amd64.deb
  - files/pkgs/docker-ce_28.3.2-1~debian.12~bookworm_amd64.deb
  - files/pkgs/docker-buildx-plugin_0.25.0-1~debian.12~bookworm_amd64.deb
  - files/pkgs/docker-compose-plugin_2.38.2-1~debian.12~bookworm_amd64.deb
# для неподписанных rpm:
# docker_package_files_disable_gpg_check: true
```

В Fedora/EL подпись локальных rpm проверяется: заранее импортируйте ключ на целевом узле (`sudo rpm --import https://download.docker.com/linux/fedora/gpg`, для RHEL и его клонов — ключ из соответствующего каталога `download.docker.com/linux/`) или отключите проверку переменной `docker_package_files_disable_gpg_check`.

Пакеты берутся из `https://download.docker.com/linux/<os>/dists/<codename>/pool/stable/<arch>/` (deb) или `.../<os>/<ver>/<arch>/stable/Packages/` (rpm). Зависимости пакетов (например, `container-selinux`, `iptables`) должны быть доступны в репозиториях хоста или указаны в списке.

### 4. Из tarball (`tarball`)

Статические бинарники `https://download.docker.com/linux/static/stable/<arch>/docker-<версия>.tgz`. Работает одинаково на всех поддерживаемых ОС.

```yaml
docker_install_method: tarball
docker_version: "28.3.2"
docker_compose_version: "2.40.2"
```

Что делает роль:
1. Удаляет пакетный Docker, если он установлен (`docker_remove_conflicting_packages`).
2. Скачивает архив (или копирует с контроллера, если задан `docker_tarball_src`) в `/opt/docker/` и распаковывает в `/opt/docker/<версия>/`.
3. **Копирует** (а не линкует) бинарники в `/usr/local/bin`, поэтому SELinux на Fedora/EL назначает им корректный контекст `bin_t`.
4. Ставит unit-файлы `containerd.service`, `docker.socket`, `docker.service` в `/etc/systemd/system`.
5. Создаёт группу `docker`, генерирует bash completion (`docker completion bash`).
6. Проверяет, что запущенный `dockerd` действительно нужной версии.

Смена версии — просто другое значение `docker_version` и повторный запуск. Старые версии остаются в `/opt/docker/` для отката.

Офлайн-установка с файлами из каталога `files/` плейбука:

```yaml
docker_install_method: tarball
docker_version: "28.3.2"
docker_tarball_src: "{{ playbook_dir }}/files/x86_64-docker-28.3.2.tgz"
docker_compose_src: "{{ playbook_dir }}/files/x86_64-docker-compose-2.40.2"
```

Контрольная сумма архива: `docker_tarball_checksum: "sha256:<hash>"`. Docker не публикует sha256 для tarball, поэтому посчитайте её сами (`sha256sum`).

## Docker Compose

- В режиме `package` compose ставится пакетом (`docker-compose-plugin` / `docker-compose-v2` / `docker-compose`).
- В режиме `tarball` (или при `docker_compose_install_binary: true` в любом режиме) скачивается бинарник `docker-compose-linux-<arch>` версии `docker_compose_version` с GitHub. По умолчанию проверяется `sha256` из релиза. Файл кладётся в `/opt/docker-compose/` и копируется как CLI-плагин в `/usr/local/lib/docker/cli-plugins/docker-compose`.
- Если пакет не содержит плагин Compose v2 (в Debian 12 и, вероятно, Astra `docker-compose` — это v1), роль ставит бинарник v2 с GitHub. Отключается `docker_compose_binary_fallback: false`; без доступа к GitHub задайте `docker_compose_src`.
- `docker_compose_standalone_link: true` дополнительно создаёт `/usr/local/bin/docker-compose` для старых скриптов.

Проверка: `docker compose version`.

## Замена firewalld на iptables-legacy

При `docker_replace_firewalld: true` (по умолчанию) роль:

1. Останавливает, отключает и **маскирует** `firewalld.service`.
2. Удаляет пакет `firewalld` (`docker_firewalld_remove_package`).
3. Ставит iptables:
   - **Fedora/EL**: `iptables-legacy`, `iptables-utils`. На EL 9/10 `iptables-legacy` есть только в EPEL, роль подключит `epel-release` (`docker_enable_epel`).
   - **Debian/Ubuntu/Astra**: `iptables`.
   - **ALT**: `iptables`.
   - **Arch**: `iptables-legacy` заменяет пакет `iptables` (в нём сейчас nft-бэкенд).
4. На Debian/Astra/Fedora/EL переключает `alternatives` для `iptables` и `ip6tables` на `/usr/sbin/*-legacy`.
5. Выводит активный бэкенд (`iptables --version` должен показать `(legacy)`).

Важно:
- Правила firewalld теряются. Если хост был защищён firewalld, перенесите правила в iptables заранее (например, через `iptables-services` + `/etc/sysconfig/iptables` или `iptables-persistent`), иначе хост останется без фильтрации.
- После переключения бэкенда рекомендуется перезагрузка, чтобы не осталось правил в nftables.
- Отключить замену можно через `docker_replace_firewalld: false`, только переключение alternatives — через `docker_iptables_legacy_switch: false`. Свой список пакетов задаётся в `docker_iptables_packages`.

## Зависимости, которые ставит роль

- Общие: `ca-certificates`, `curl`, `tar`, `gzip`.
- Debian/Astra: `gnupg`, `procps`, `kmod`, `xz-utils`, `apt-transport-https`.
- Fedora/EL: `procps-ng`, `kmod`, `xz` (`container-selinux` подтягивается пакетом `docker-ce`).
- ALT: `procps`, `kmod`, `xz`.
- Arch: `procps-ng`, `kmod`, `xz`.
- tarball: `bash-completion`.
- Модули ядра `overlay`, `br_netfilter` загружаются сразу и прописываются в `/etc/modules-load.d/docker.conf`.

Свои пакеты добавляются через `docker_extra_packages`.

## Переменные

### Основные

| Переменная | По умолчанию | Описание |
|---|---|---|
| `docker_install_method` | `package` | `package` или `tarball` |
| `docker_package_source` | `""` | `repo`, `distro`, `files`. Пусто — по семейству ОС |
| `docker_version` | `28.3.2` | Версия Engine (обязательна для tarball) |
| `docker_package_pin_version` | `false` | Закрепить `docker_version` при установке пакетами |
| `docker_package_files` | `[]` | Пакеты на контроллере для `files` |
| `docker_package_files_remote_dir` | `/var/cache/ansible-docker/packages` | Куда копировать пакеты |
| `docker_package_files_disable_gpg_check` | `false` | Не проверять подпись rpm |
| `docker_remove_conflicting_packages` | `true` | Удалять конфликтующие пакеты |
| `docker_extra_packages` | `[]` | Дополнительные пакеты |
| `docker_users` | `[]` | Пользователи для группы `docker` |
| `docker_service_enabled` | `true` | Автозапуск службы |
| `docker_service_state` | `started` | Состояние службы |
| `docker_skip_os_version_check` | `false` | Не проверять версию ALT/Astra |

### Репозиторий

| Переменная | По умолчанию | Описание |
|---|---|---|
| `docker_repo_base_url` | `https://download.docker.com/linux` | Базовый URL (можно указать зеркало/Nexus proxy) |
| `docker_repo_channel` | `stable` | `stable` / `test` |
| `docker_apt_repo_os` | `""` | `debian` / `ubuntu` / `raspbian` |
| `docker_apt_codename` | `""` | Кодовое имя для apt |
| `docker_apt_codename_map` | `{1.7: buster, 1.8: bookworm}` | Кодовые имена для Astra |
| `docker_apt_keyring` | `/etc/apt/keyrings/docker.asc` | Путь к ключу |
| `docker_rpm_repo_os` | `""` | `fedora` / `rhel` / `centos` |
| `docker_rpm_releasever` | `""` | Подмена `$releasever` |
| `docker_enable_epel` | `true` | EPEL на EL для iptables-legacy |

### Tarball

| Переменная | По умолчанию | Описание |
|---|---|---|
| `docker_tarball_arch` | по `ansible_architecture` | `x86_64`, `aarch64`, `armhf`, `armel`, `ppc64le`, `s390x` |
| `docker_tarball_url` | download.docker.com/static | URL архива |
| `docker_tarball_src` | `""` | Архив на контроллере (офлайн) |
| `docker_tarball_checksum` | `""` | `sha256:<hash>` |
| `docker_tarball_dir` | `/opt/docker` | Каталог архивов и версий |
| `docker_tarball_bin_dir` | `/usr/local/bin` | Куда ставить бинарники |
| `docker_tarball_binaries` | containerd, runc, dockerd... | Список бинарников |
| `docker_tarball_bash_completion` | `true` | Bash completion |

> В RHEL, Rocky и Alma `secure_path` у `sudo` не содержит `/usr/local/bin`: при установке из tarball вызывайте `sudo /usr/local/bin/docker`, добавьте пользователя в группу `docker` (`docker_users`) или задайте `docker_tarball_bin_dir: /usr/bin`.

### Compose

| Переменная | По умолчанию | Описание |
|---|---|---|
| `docker_compose_install` | `true` | Ставить compose |
| `docker_compose_install_binary` | `true` для tarball | Ставить бинарник с GitHub |
| `docker_compose_binary_fallback` | `true` | Бинарник, если пакет не дал Compose v2 |
| `docker_compose_version` | `2.40.2` | Версия бинарника |
| `docker_compose_arch` | по `ansible_architecture` | `x86_64`, `aarch64`, `armv7`... |
| `docker_compose_url` | GitHub releases | URL бинарника |
| `docker_compose_src` | `""` | Бинарник на контроллере |
| `docker_compose_checksum` | `sha256:<url>.sha256` | Проверка (пусто — без неё) |
| `docker_compose_plugin_dir` | `/usr/local/lib/docker/cli-plugins` | Каталог плагинов |
| `docker_compose_standalone_link` | `true` | `/usr/local/bin/docker-compose` |

### Firewall и демон

| Переменная | По умолчанию | Описание |
|---|---|---|
| `docker_replace_firewalld` | `true` | Заменить firewalld на iptables |
| `docker_firewalld_remove_package` | `true` | Удалить пакет firewalld |
| `docker_iptables_legacy_switch` | `true` | Переключить alternatives на legacy |
| `docker_iptables_packages` | по семейству | Пакеты iptables |
| `docker_kernel_modules` | `[overlay, br_netfilter]` | Модули ядра |
| `docker_daemon_json` | iptables + json-file логи | Содержимое `daemon.json` |
| `docker_daemon_json_extra` | `{}` | Сливается поверх (recursive) |

Пример `daemon.json` с зеркалом в Nexus и своими подсетями:

```yaml
docker_daemon_json_extra:
  registry-mirrors: ["http://10.0.0.13:8082"]
  insecure-registries: ["10.0.0.13:8082"]
  bip: 172.17.0.1/16
  default-address-pools:
    - {base: 172.30.0.0/16, size: 24}
  live-restore: true
```

## Теги

| Тег | Что выполняется |
|---|---|
| `docker` | всё |
| `docker-deps` | зависимости |
| `docker-firewall` | замена firewalld |
| `docker-kernel` | модули ядра |
| `docker-install` | установка Engine |
| `docker-compose` | бинарник compose |
| `docker-configure` | `daemon.json`, группа, служба |
| `docker-verify` | проверка версий |

Пример: `ansible-playbook play.yml --tags docker-configure` — только перечитать конфиг демона.

## Примеры для разных ОС

```yaml
# group_vars/fedora.yml -- Fedora 44, репозиторий Docker
docker_package_source: repo

# group_vars/alt.yml -- ALT p10, штатные пакеты
docker_package_source: distro

# group_vars/astra.yml -- Astra 1.8 из репозитория Docker (bookworm)
docker_package_source: repo

# group_vars/arch.yml -- закреплённая версия на rolling-дистрибутиве
docker_install_method: tarball
docker_version: "28.3.2"
```

## Проверка после установки

```bash
systemctl status docker
docker version
docker compose version
iptables --version          # ... (legacy)
systemctl is-enabled firewalld   # masked
docker run --rm hello-world
```

## Тестирование

```bash
pip install -r requirements-test.txt
molecule test              # все платформы основного сценария
molecule test -p fedora44  # одна платформа
```

Подробная инструкция: [molecule/README.md](molecule/README.md).

## Ограничения и замечания

- Закрепление версии в Arch не поддерживается, используйте tarball.
- В режиме `distro` версия определяется дистрибутивом.
- Для tarball обновление `containerd`/`runc` идёт вместе с архивом Docker.
- Изменение `daemon.json` перезапускает Docker, а контейнеры без `restart:` остановятся. Включите `live-restore`, если это критично.
- Добавление в группу `docker` применяется при следующем входе пользователя. Членство в группе равно root-доступу к хосту.

## Структура

```
defaults/main.yml       переменные пользователя
vars/<семейство>.yml    пакеты и особенности семейств ОС
tasks/detect.yml        определение ОС и проверка параметров
tasks/dependencies.yml  зависимости
tasks/firewall.yml      firewalld -> iptables-legacy
tasks/kernel.yml        модули ядра
tasks/install_package_*.yml  установка пакетами
tasks/install_tarball.yml    установка из tarball
tasks/install_compose.yml    compose бинарником
tasks/configure.yml     daemon.json, группа, служба
tasks/verify.yml        проверка
templates/              systemd units для tarball
```

## Лицензия

MIT
