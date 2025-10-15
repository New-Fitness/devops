# 🔍 Observability Guide

Руководство по мониторингу, логированию и трассировке для микросервисов **New Fitness**.  
Используется стек **Grafana + Prometheus + Loki + Tempo**.

---

## 📈 Что видно в Grafana

После запуска DevOps-стека:

1. Grafana автоматически подключает источники данных:
    - **Prometheus** — метрики микросервисов
    - **Loki** — логи
    - **Tempo** — трейсы (если подключен OpenTelemetry)

2. Автоматически разворачивается дашборд  
   **`New Fitness - Services Overview`**, который показывает:

   | Метрика | Описание |
      |----------|-----------|
   | **CPU Usage (%)** | Загруженность процессора по каждому сервису |
   | **Memory Usage (MB)** | Использование памяти (heap) |
   | **HTTP Requests (Count)** | Частота входящих запросов |
   | **Error Rate (%)** | Процент неудачных ответов (код ≠ 2xx) |
   | **Uptime (seconds)** | Время непрерывной работы сервиса |

3. Можно добавить свои собственные дашборды, поместив `.json` в  
   `monitoring/grafana/dashboards/` — Grafana подхватит их автоматически при старте.

---

## ⚙️ Как добавить свой сервис

Чтобы добавить новый микросервис в мониторинг Prometheus:

1. Убедись, что в `application.yml` сервиса включён endpoint:
   ```yaml
   management:
     endpoints:
       web:
         exposure:
           include: prometheus
2. Добавь сервис в monitoring/prometheus.yml:
    ```yaml
   - job_name: 'new-service'
     metrics_path: '/actuator/prometheus'
     static_configs:
       - targets: ['host.docker.internal:8090']
3. Перезапусти Prometheus:
    ```bash
   docker restart prometheus
4. Через несколько секунд новые метрики появятся в Grafana — либо на готовом дашборде, либо в разделе Explore, где можно строить графики вручную.
   
💡 Совет:
Для удобства можно назначать метку application в application.yml:
```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
```
---

## 🧾 Как работают логи (Loki + Promtail)

### 🪶 Promtail

Promtail — агент, который читает логи и отправляет их в Loki.

По умолчанию он сканирует `/var/log/*.log`, но ты можешь подключить логи сервисов напрямую.

Пример: добавить папку логов `meal-service` как volume в `docker-compose.yml`:
```yaml
promtail:
  volumes:
    - ../meal-service/logs:/logs/meal-service
```
И расширить promtail-config.yml:
```yaml
scrape_configs:
  - job_name: meal-service
    static_configs:
      - targets: ['localhost']
        labels:
          job: meal-service
          __path__: /logs/meal-service/*.log
```
Теперь Promtail будет читать все файлы .log из meal-service/logs/ и отправлять их в Loki.
### 📜 Loki
Loki хранит логи и позволяет искать их через Grafana.
Примеры запросов в Explore → Loki:
```
{job="meal-service"} |= "ERROR"
{job="gateway-service"} |~ "Timeout"
{job="varlogs"} |~ "Exception"

```

---

## 🕸 Как работают трейсы (Tempo)

Tempo отвечает за **distributed tracing** — отслеживание запроса через несколько сервисов.

### 1. Зачем это нужно

Когда запрос проходит цепочку микросервисов, Tempo показывает:
- кто его обрабатывал;
- сколько занял каждый вызов;
- где “узкие места” (slow span);
- где произошла ошибка.

---

### 2. Как подключить

Добавь зависимости в `build.gradle.kts`:
```kotlin
implementation("io.opentelemetry:opentelemetry-exporter-otlp")
implementation("io.opentelemetry.instrumentation:opentelemetry-spring-boot-starter:2.5.0")
```
Настрой `application.yml`:
```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://localhost:4317
```
Tempo слушает OTLP-трейсы на порту 4317 (gRPC).
### 3. Как смотреть трейсы
   - Открой Grafana → Explore → Tempo
   - Найди service.name своего микросервиса
   - Посмотри цепочку вызовов (trace tree)
### 4. Корреляция с логами

   Tempo и Loki связаны через traceID.

   В Grafana можно перейти:
    - из трейса в соответствующие логи;
    - или из логов к трейсу запроса.