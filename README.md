## ДЗ 2: Хранилище метрик

### Контекст

Через неделю сбой повторился. Артём хотел сравнить нагрузку с прошлым
понедельником, но метрики уже удалились. Prometheus по умолчанию хранит
данные ограниченное время, и история быстро теряется.

Олег: «Получается, твой мониторинг помнит меньше, чем я?»

Без долговременного хранения observability бесполезна. Нужна история
для анализа трендов, поиска повторяющихся проблем и доказательства
влияния изменений.

### Решение

В качестве долговременного хранилища выбран VictoriaMetrics:

- Один контейнер, минимум конфигурации
- Прямая интеграция с Prometheus через remote_write
- Встроенный retention
- Встроенный UI (vmui) для проверки
- Не требует внешнего объектного хранилища

### Архитектура

Данные идут по цепочке:

    Prometheus -> remote_write -> VictoriaMetrics -> vmui / API

При записи Prometheus добавляет лейбл site=prod ко всем метрикам.
Это позволяет в будущем разделить метрики по окружениям
(prod / staging / dev).

### Структура файлов ДЗ 2

    GAP-1/
    ├── prometheus.yml          # Обновлён: добавлен remote_write
    ├── prometheus-star.yml     # Обновлён: добавлен remote_write
    └── victoriametrics.conf    # Новое: конфигурация хранилища

    docker-compose.yml          # Добавлен сервис victoriametrics

### Конфигурация VictoriaMetrics

Файл: GAP-1/victoriametrics.conf

Параметры передаются через флаги командной строки в docker-compose.yml:

| Параметр              | Значение | Описание                      |
|-----------------------|----------|-------------------------------|
| -storageDataPath      | /storage | Путь для хранения данных      |
| -retentionPeriod      | 2w       | Retention 2 недели (по ТЗ)    |
| -httpListenAddr       | :8428    | HTTP API                      |
| -search.disableCache  | true     | Отключение кэша запросов      |

### Конфигурация Prometheus remote_write

Файл: GAP-1/prometheus.yml (и GAP-1/prometheus-star.yml)

Ключевая секция:

    remote_write:
      - url: http://victoriametrics:8428/api/v1/write
        write_relabel_configs:
          - target_label: site
            replacement: prod

Что здесь важно:

- url — эндпоинт VictoriaMetrics для записи
- write_relabel_configs — добавление лейбла site=prod при записи
  (по ТЗ). Применяется только к потоку remote_write, не влияет
  на локальные метрики Prometheus.

### Запуск VictoriaMetrics

Сервис добавлен в docker-compose.yml:

    victoriametrics:
      image: victoriametrics/victoria-metrics:v1.106.1
      restart: unless-stopped
      command:
        - '-storageDataPath=/storage'
        - '-retentionPeriod=2w'
        - '-httpListenAddr=:8428'
        - '-search.disableCache=true'
      volumes:
        - vm_data:/storage
      ports:
        - "127.0.0.1:8428:8428"
      networks:
        - bakery

Порт 8428 намеренно слушает только localhost — так же, как
Prometheus и Alertmanager.

### Проверка работоспособности

#### 1. Проверка retention в логах

    docker compose --profile star logs victoriametrics | grep retention

Ожидаемый вывод:

    -retentionPeriod="2w"
    opening storage at "/storage" with -retentionPeriod=2w

#### 2. Проверка записи метрик с лейблом site=prod

Открыть vmui в браузере (через SSH tunnel):

    http://localhost:8428/vmui/

Выполнить запрос:

    up{site="prod"}

Все возвращённые метрики должны содержать лейбл site="prod".

Альтернатива через API:

    curl -s -G 'http://localhost:8428/api/v1/query' \
      --data-urlencode 'query=count(up{site="prod"})'

Должно вернуть число > 0.

#### 3. Проверка статуса TSDB

    curl -s 'http://localhost:8428/api/v1/status/tsdb'

В поле seriesCountByFocusLabelValue должно быть:

    {"name":"site=prod","value":3496}

Это подтверждает, что все метрики помечены лейблом site=prod.

### PromQL запросы для проверки

Количество метрик с лейблом site=prod:

    count(up{site="prod"})

Процент использования CPU (история за 2 недели):

    100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle",site="prod"}[5m])) * 100)

MySQL статус:

    mysql_up{site="prod"}

Blackbox probe:

    probe_success{job="blackbox-cms-http",site="prod"}

### Что даёт системе хранилище метрик

1. История за 2 недели — можно сравнивать нагрузку с прошлыми периодами
2. Поиск повторяющихся проблем — тренды становятся видны
3. Прогнозирование пиков — на основе исторических данных
4. Доказательство влияния изменений — «до деплоя было X, после — Y»
5. Разделение по окружениям — лейбл site=prod позволяет в будущем
   добавить staging и dev в ту же систему

### Доступ к веб-интерфейсам

| Сервис          | URL                                   | Доступ            |
|-----------------|---------------------------------------|-------------------|
| Prometheus      | http://localhost:9090                 | SSH tunnel        |
| Alertmanager    | http://localhost:9093                 | SSH tunnel        |
| VictoriaMetrics | http://localhost:8428/vmui/           | SSH tunnel        |

SSH tunnel (один раз для всех сервисов):

    ssh -L 9090:localhost:9090 \
        -L 9093:localhost:9093 \
        -L 8428:localhost:8428 \
        user@vm-ip

### Стек (обновление)

- Docker, Docker Compose
- Prometheus, Alertmanager
- VictoriaMetrics
- Node Exporter, Blackbox Exporter, Nginx Exporter, PHP-FPM Exporter, MySQLD Exporter
- WordPress, nginx, PHP-FPM, MariaDB
- OpenSSL, htpasswd
