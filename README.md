# IoT-Sim — Эмулятор сети IoT-устройств

Платформа для симуляции парка виртуальных датчиков, сбора телеметрии и мониторинга без использования реального оборудования.

### Стек технологий
- **Эмулятор:** Python 3.11, paho-mqtt, asyncio
- **Инфраструктура:** Docker, Docker Compose, Eclipse Mosquitto, InfluxDB 2.x, Grafana
- **CI/CD & Ops:** GitHub Actions, Bash, Docker Hub

### Структура репозитория
- `/emulator` — код генератора датчиков на Python и Dockerfile
- `/deploy` — конфигурации docker-compose, Telegraf/Mosquitto configs
- `/grafana` — провижининг дашбордов и алертов
- `/scripts` — утилиты для бэкапа и сетевой настройки

### Быстрый старт
1. cd ./deploy
2. Скопируйте `.env.example` в `.env` и задайте пароли.
3. Запустите стек: `docker compose up -d`.
4. Запустите генератор: `python emulator/main.py --devices 5`.
5. Откройте Grafana на `http://localhost:3000` (логин/пароль из `.env`).

### How to add password file to mosquitto
1. Create file for passwords
mosquitto_passwd -c mosquitto/config/passwd iot_user
2. Don't push file in git
git check-ignore -v mosquitto/config/passwd .env
3. Change config. Change parameter "allow_anonymous" to false
4. Create file mosquitto/config/passwd and set strong password into this file(min 8 characters)
4. Add parametr password_file /mosquitto/config/passwd
5. Restart and check
docker compose up -d --force-recreate mosquitto
docker compose logs mosquitto
