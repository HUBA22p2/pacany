INFRA.md:
1. **Требования**: Docker Engine ≥20.10, Docker Compose ≥2.0.
2. **Клонирование**:
   bash
   git clone https://github.com/yourorg/iot-sim.git
   cd iot-sim
   
3. **Настройка окружения**:
   bash
   cp .env.example .env   # задать пароли и токены
   
4. **Запуск стека**:
   bash
   docker compose up -d
   
   - Mosquitto: `1883` (MQTT), `9001` (WebSocket)
   - InfluxDB: `8086`
   - Grafana: `3000`
   - Telegraf: `8125` (statsd) и подключение к MQTT
5. **Проверка**:
   - `docker compose ps` – все сервисы `Up`.
   - Логи: `docker compose logs -f <service>`.
   - Открыть Grafana `http://localhost:3000` и убедиться в наличии datasource InfluxDB.
6. **Остановка и очистка**:
   bash
   docker compose down --volumes --remove-orphans
   
7. **Структура папок**:
   - `/emulator` – код генератора, Dockerfile (ответственный: Никита).
   - `/deploy` – `docker-compose.yml`, конфиги Mosquitto, Telegraf (ответственный: лёха).
   - `/grafana` – provisioning dashboards и alerts (ответственный: Кирилл).
   - `/scripts` – backup, network utils (ответственный: Кирилл).
8. **Правила инфраструктуры**:
   - Всё разворачивается через `docker-compose`.
   - Версии образов фиксировать (например `eclipse-mosquitto:2.0.15`).
   - Конфиги находятся в репозитории, данные – в именованных томах (`mosquitto_data`, `influxdb_data`, `grafana_data`).
   - Никаких ручных правок на хосте после `docker compose up`.
