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
1. Скопируйте `.env.example` в `.env` и задайте пароли.
2. Запустите стек: `docker compose up -d`.
3. Запустите генератор: `python emulator/main.py --devices 5`.
4. Откройте Grafana на `http://localhost:3000` (логин/пароль из `.env`).