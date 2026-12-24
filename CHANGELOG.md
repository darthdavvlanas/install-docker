# Changelog

## 2026.12.24-2

Добавлено тестирование в Molecule (`molecule/README.md`).

Исправлено по результатам тестов:
- EL: конфликт пакетов `curl` и `curl-minimal`.
- Fedora/EL: повторный запуск пытался удалить `docker-ce` (dnf удаляет по Provides).
- Fedora 43/44: не переключался iptables на legacy (alternatives зарегистрированы на `/usr/bin`).
- Arch: пакет `iptables` теперь с nft-бэкендом, ставится `iptables-legacy`.
- ALT p11: Compose v2 называется `docker-compose`.
- Минимальные системы без `/etc/modules-load.d`.
- EL: проверка установки из tarball не находила `docker` под `sudo` (`/usr/local/bin` вне `secure_path`).
- Debian 12 (`distro`): пакет `docker-compose` — это v1; теперь ставится бинарник Compose v2 (`docker_compose_binary_fallback`).

## 2026.12.24-1

- Первый выпуск роли.
- Семейства ОС: Debian и производные, Fedora/RHEL и производные, ALT Linux 10+, Astra Linux 1.7/1.8, Arch Linux и производные.
- Способы установки: репозиторий download.docker.com, репозитории дистрибутива, готовые пакеты, статический tarball заданной версии.
- Docker Compose v2 пакетом или бинарником заданной версии с проверкой sha256.
- Замена firewalld на iptables-legacy (iptables-legacy + iptables-utils на Fedora/EL).
