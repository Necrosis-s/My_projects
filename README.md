# My_projects
## Домашний сервер Linux
### О проекте
Развернула и настроила автономный домашний сервер на базе Ubuntu Server на ноутбуке (HP Laptop 15-rb0xx) для практики системного администрирования, безопасного удаленного доступа и запуска личных сервисов в контейнерах. Вместо аренды облака использовала локальное железо с настройкой круглосуточной работы с закрытой крышкой (systemd-logind).

### Используемые технологии и навыки
●	ОС и администрирование: Ubuntu Server, работа в CLI, права доступа, диски и LVM, настройка работы с закрытой крышкой.
●	Сеть и удаленный доступ: Tailscale (Mesh-VPN без настройки роутера), WireGuard (wg-easy), SSH (аутентификация по ключам ed25519, отключение входа по паролю, ~/.ssh/config, локальное туннелирование LocalForward).
●	Безопасность: межсетевой экран UFW (разрешение SSH и сервисов через интерфейс tailscale0), защита от перебора паролей Fail2ban.
●	Контейнеризация и БД: Docker, Docker Compose, постоянные тома (volumes), развертывание личного облака Nextcloud и реляционной базы данных PostgreSQL (postgres:15-alpine).

### Что реализовано:
### 1. Сетевой доступ и туннелирование
●	Подключила сервер и удаленные устройства (включая ноутбук в другом городе) в единую сеть через Tailscale, не меняя настройки домашнего роутера.
●	Дополнительно подняла WireGuard (wg-easy) в Docker для подключения клиентов.
●	Настроила вход по SSH-ключам ed25519, отключила вход по паролю в sshd_config, сделала быстрый алиас ssh homelab в ~/.ssh/config и локальный проброс порта через LocalForward.
Host homelab    HostName 100.x.x.x    User user    Port 22    IdentityFile ~/.ssh/id_ed25519    LocalForward 9000 127.0.0.1:8080

### 2. Защита сервера
●	Закрыла входящий трафик по умолчанию в UFW и разрешила доступ к SSH и нужным портам только через интерфейс tailscale0.
●	Включила Fail2ban для автоматической блокировки IP-адресов при неудачных попытках авторизации.
sudo ufw default deny incomingsudo ufw default allow outgoingsudo ufw allow in on tailscale0 to any port 22 proto tcpsudo ufw enable

### 3. Личное облако Nextcloud + PostgreSQL в Docker
●	Собрала связку из контейнеров nextcloud и db (postgres:15-alpine) в docker-compose.yml с подключением по внутреннему имени сервиса db и сохранением данных в томах db_data и nextcloud_data.
services:  db:    image: postgres:15-alpine    restart: always    volumes:      - db_data:/var/lib/postgresql/data    environment:      - POSTGRES_DB=nextcloud      - POSTGRES_USER=nextcloud      - POSTGRES_PASSWORD=***  nextcloud:    image: nextcloud:latest    restart: always    ports:      - "8080:80"    volumes:      - nextcloud_data:/var/www/html    environment:      - POSTGRES_HOST=db      - POSTGRES_DB=nextcloud      - POSTGRES_USER=nextcloud      - POSTGRES_PASSWORD=***    depends_on:      - dbvolumes:  db_data:  nextcloud_data:

### Что дальше развиваю в проекте
Планирую добавить обратный прокси Nginx с HTTPS, настроить регулярные бэкапы и подключить базовый мониторинг, а также продолжать практику с SQL и диагностикой в Linux.
