# 🧠 MLGym DevOps Stack

Локальный **наблюдаемый стек (Observability Stack)** для микросервисов `new-fitness`:
> включает **Prometheus**, **Grafana**, **Loki**, **Promtail**, и **Tempo**.

---

## 📜 Что это и зачем

| Компонент | Назначение | UI порт | Файл конфигурации |
|------------|-------------|----------|--------------------|
| 🧭 **Prometheus** | Сбор метрик с микросервисов (`/actuator/prometheus`) | `9090` | `monitoring/prometheus.yml` |
| 📊 **Grafana** | Визуализация метрик, логов и трейсов | `3000` | `monitoring/grafana/` |
| 📜 **Loki** | Хранение логов (аналог Elasticsearch) | `3100` | `monitoring/loki-config.yml` |
| 🪶 **Promtail** | Отправка логов из локальной машины в Loki | — | `monitoring/promtail-config.yml` |
| 🕸 **Tempo** | Трассировка запросов (distributed tracing) | `3200` | `monitoring/tempo-config.yml` |

---

## 🧩 Как это работает

```text
┌─────────────────────────────────────────────────────────┐
│                      Grafana UI                         │
│          ┌────────────┬──────────────┬────────────┐     │
│          │ Prometheus │     Loki     │    Tempo   │     │
│          └────────────┴──────────────┴────────────┘     │
│                ↑              ↑              ↑          │
│       metrics  │      logs    │     traces   │          │
└────────────────┴──────────────┴──────────────┴──────────┘
                         ↑
              [Микросервисы MLGYM]
