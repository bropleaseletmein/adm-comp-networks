# Лабораторная работа N 1. Loki + Zabbix + Grafana

Подключим к Nextcloud сбор логов и мониторинг, затем выведем данные в Grafana. Стенд развернём локально на Windows через Docker Desktop и WSL 2.

## 1. Создадим и запустим стенд

Создадим [docker-compose.yml](docker-compose.yml): добавим Nextcloud, Loki, Promtail, Grafana, сервер и веб-интерфейс Zabbix, а также PostgreSQL для Zabbix.

<details>
<summary>docker-compose.yml</summary>

```yaml
services:
  nextcloud:
    image: nextcloud:29.0.6
    container_name: nextcloud
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - nc-html:/var/www/html
      - nc-data:/var/www/html/data

  loki:
    image: grafana/loki:2.9.0
    container_name: loki
    ports:
      - "127.0.0.1:3100:3100"
    command: -config.file=/etc/loki/local-config.yaml

  promtail:
    image: grafana/promtail:2.9.0
    container_name: promtail
    volumes:
      - nc-data:/opt/nc_data:ro
      - ./promtail_config.yml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml
    depends_on:
      - loki

  grafana:
    image: grafana/grafana:11.2.0
    container_name: grafana
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: Admin
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana

  postgres-zabbix:
    image: postgres:15
    container_name: postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
    volumes:
      - zabbix-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "zabbix", "-d", "zabbix"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:ubuntu-6.4-latest
    container_name: zabbix-back
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix
    ports:
      - "127.0.0.1:10051:10051"
    depends_on:
      postgres-zabbix:
        condition: service_healthy

  zabbix-web-nginx-pgsql:
    image: zabbix/zabbix-web-nginx-pgsql:ubuntu-6.4-latest
    container_name: zabbix-front
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix
      ZBX_SERVER_HOST: zabbix-back
      PHP_TZ: Europe/Moscow
    ports:
      - "127.0.0.1:8082:8080"
    depends_on:
      postgres-zabbix:
        condition: service_healthy
      zabbix-server:
        condition: service_started

volumes:
  nc-html:
  nc-data:
  grafana-data:
  zabbix-db:
```

</details>

Добавим [promtail_config.yml](promtail_config.yml). Подключим к Promtail том с логами Nextcloud и настроим отправку записей в Loki с меткой `job="nextcloud_logs"`.

<details>
<summary>promtail_config.yml</summary>

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: nextcloud
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```

</details>

Проверим конфигурацию, запустим стенд и посмотрим состояние семи контейнеров:

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps -a
```

![Запуск и состояние контейнеров](screens/01-containers.png)

## 2. Инициализируем Nextcloud и проверим сбор логов

Откроем `http://localhost:8080`, создадим учётную запись администратора и выберем SQLite для учебного стенда.

![Интерфейс Nextcloud после установки](screens/02-nextcloud.png)

Проверим наличие `nextcloud.log` и сообщения Promtail о начале чтения файла:

```powershell
docker exec nextcloud ls -lh /var/www/html/data/nextcloud.log
docker logs --tail 50 promtail
```

![Файл nextcloud.log и его обнаружение Promtail](screens/03-promtail.png)

## 3. Настроим мониторинг в Zabbix

Разрешим обращение к Nextcloud по имени контейнера:

```powershell
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nextcloud
```

Создадим [template.yml](template.yml) и импортируем его в **Data collection - Templates**. Будем раз в 30 секунд проверять `status.php`: выключенному режиму обслуживания сопоставим `healthy`, включённому - `unhealthy`.

<details>
<summary>template.yml</summary>

```yaml
zabbix_export:
  version: '6.4'
  template_groups:
    - uuid: a571c0d144b14fd4a87a9d9b2aa9fcd6
      name: Templates/Applications
  templates:
    - uuid: a615dc391a474a9fb24bee9f0ae57e9e
      template: 'Test ping template'
      name: 'Test ping template'
      groups:
        - name: Templates/Applications
      items:
        - uuid: a987740f59d54b57a9201f2bc2dae8dc
          name: 'Nextcloud: ping service'
          type: HTTP_AGENT
          key: nextcloud.ping
          delay: '30s'
          value_type: TEXT
          trends: '0'
          preprocessing:
            - type: JSONPATH
              parameters:
                - $.body.maintenance
            - type: STR_REPLACE
              parameters:
                - 'false'
                - healthy
            - type: STR_REPLACE
              parameters:
                - 'true'
                - unhealthy
          url: 'http://{HOST.HOST}/status.php'
          output_format: JSON
          triggers:
            - uuid: a904f3e66ca042a3a455bcf1c2fc5c8e
              expression: 'last(/Test ping template/nextcloud.ping)="unhealthy"'
              recovery_mode: RECOVERY_EXPRESSION
              recovery_expression: 'last(/Test ping template/nextcloud.ping)="healthy"'
              name: 'Nextcloud is in maintenance mode'
              priority: DISASTER
```

</details>

Откроем Zabbix по адресу `http://localhost:8082` с данными `Admin` / `zabbix`. Создадим хост `nextcloud`, зададим отображаемое имя `Nextcloud`, выберем группу `Applications` и подключим `Test ping template`.

![Создание хоста Nextcloud и подключение шаблона](screens/04-zabbix-host.png)

В **Monitoring - Latest data** проверим получение значения `healthy`.

![Значение healthy в Zabbix](screens/05-zabbix-healthy.png)

Включим режим обслуживания и проверим появление проблемы **Nextcloud is in maintenance mode**:

```powershell
docker exec -u www-data nextcloud php occ maintenance:mode --on
```

![Срабатывание триггера Nextcloud](screens/06-zabbix-problem.png)

Выключим режим обслуживания. Проверим восстановление `healthy` и закрытие проблемы со статусом **RESOLVED**:

```powershell
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

![Закрытие проблемы Nextcloud](screens/07-zabbix-resolved.png)

## 4. Подключим источники данных в Grafana

Установим плагин Zabbix, перезапустим Grafana и включим плагин в **Administration - Plugins and data - Plugins**:

```powershell
docker exec grafana grafana cli plugins install alexanderzobnin-zabbix-app 5.0.0
docker restart grafana
```

![Включённый плагин Zabbix версии 5.0.0](screens/08-zabbix-plugin.png)

Откроем `http://localhost:3000`. Через **Connections - Data sources** добавим два источника и проверим их кнопкой **Save & test**.

| Источник | URL | Авторизация |
|---|---|---|
| Loki | `http://loki:3100` | Не требуется |
| Zabbix | `http://zabbix-front:8080/api_jsonrpc.php` | Zabbix Connection: `Admin` / `zabbix` |

![Успешное подключение Loki](screens/09-loki-connection.png)

![Успешное подключение к Zabbix API 6.4.21](screens/10-zabbix-connection.png)

## 5. Попробуем запросы в Explore

Выберем Loki и получим все записи Nextcloud:

```logql
{job="nextcloud_logs"}
```

![Запрос всех логов Nextcloud](screens/11-loki-query.png)

Разберём JSON и оставим предупреждения и ошибки с уровнем `2` и выше:

```logql
{job="nextcloud_logs"} | json | level >= 2
```

![Фильтрация логов по уровню](screens/12-loki-warnings.png)

Выведем только текст сообщений:

```logql
{job="nextcloud_logs"} | json | line_format "{{.message}}"
```

![Вывод поля message](screens/13-loki-messages.png)

Переключимся на Zabbix. Выберем тип запроса **Text**, группу `Applications`, хост `Nextcloud` и элемент `Nextcloud: ping service`. Проверим переходы `healthy - unhealthy - healthy`.

![История состояний Nextcloud в Grafana](screens/14-zabbix-query.png)

## 6. Создадим два дашборда

Создадим **Nextcloud status** с панелью **Stat** из источника Zabbix. Выберем последнее непустое значение, зададим `healthy - HEALTHY` с зелёным цветом и `unhealthy - UNHEALTHY` с красным. Включим окраску фона **Background solid**.

![Настройка соответствий значений и цветов](screens/15-value-mappings.png)

![Дашборд состояния Nextcloud](screens/15-status-dashboard.png)

Создадим **Nextcloud logs** с панелью **Table** из Loki и запросом `{job="nextcloud_logs"}`. Через **Organize fields by name** оставим столбцы `Time` и `Line`.

![Настройка столбцов через Organize fields by name](screens/16-organize-fields.png)

![Дашборд с таблицей логов Nextcloud](screens/16-logs-dashboard.png)

Сохраним оба дашборда кнопкой **Save dashboard** и проверим их наличие в списке.

![Два сохранённых дашборда](screens/17-saved-dashboards.png)

## Ответы на вопросы

1. **Чем SLO отличается от SLA?** SLO - целевое значение показателя качества сервиса, например доступность 99,9 %. SLA - соглашение с пользователем о качестве сервиса, обязательствах сторон и последствиях нарушения условий, например компенсациях.

2. **Чем инкрементальный бэкап отличается от дифференциального?** Инкрементальный сохраняет изменения с последнего бэкапа - полного или инкрементального. Дифференциальный сохраняет изменения с последнего полного бэкапа. Для восстановления в первом случае нужны полный бэкап и вся последующая цепочка инкрементальных, во втором - полный и последний дифференциальный.

3. **В чём разница между мониторингом и observability?** Мониторинг отслеживает заранее выбранные показатели и сигнализирует об отклонениях. Observability - возможность по телеметрии, включая метрики, логи и трассировки, понять внутреннее состояние системы и исследовать причины проблем, в том числе заранее неизвестных.
