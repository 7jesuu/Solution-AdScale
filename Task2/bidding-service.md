# Сервис ставок (Bidding / Auction Service)

## 1. Границы сервиса

Сервис ставок — это критичный по компонент, отвечающий исключительно за проведение аукциона.

### Что входит в границы сервиса:
- Приём кандидатов рекламы (список объявлений + ставки + контекст запроса).
- Применение бизнес-правил взвешивания (качество, релевантность, CTR-прогнозы, floor-price, black/white lists, frequency caps и т.д.).
- Расчёт итоговых score / eCPM.
- Определение победителя (или нескольких победителей при multi-winner аукционе).
- Формирование результата аукциона (winner, price, second-price / VCG / first-price логика).
- Возврат результата вызывающей стороне в жёстком SLA (P95 ≤ 100 ms).

### Что НЕ входит в границы сервиса:
- Приём HTTP-запроса от SSP/DSP и первичный парсинг (это остаётся в Ad Server / Bid Request Gateway).
- Подбор кандидатов (candidate selection / targeting matching) — либо отдельный сервис, либо часть Ad Server.
- Формирование HTML/JS-разметки баннера (Ad Serving / Creative Renderer).Формирование HTML/JS-разметки баннера (Ad Serving / Creative Renderer).
- Финансовые операции (списание, балансы, биллинг).
- Тяжёлая аналитика и отчётность.
- UI рекламного кабинета.

---

## 2. API сервиса

Сервис должен быть максимально «тонким» и быстрым. Основной контракт — синхронный RPC (gRPC предпочтительнее REST из-за latency и бинарного протокола).


## 3. Зависимости сервиса ставок

# Синхронные зависимости:
- Ad Server / Bid Request Gateway (Основной потребитель. Должен быть максимально близко (один кластер / один регион))
- In-memory cache ( Обязательная. Redis Cluster / собственный in-memory cache. Синхронный доступ только сюда.)

# Асинхронные зависимости
- Event (Публикация в очередь Kafka / RabbitMQ)
- Billing / Financial Service (Через очередь)
- Analytics (Асинхронно)
- Campaign Managemen (Через очередь событий или CDC из основной БД)

# Операционные и инфраструктурные зависимости
- Service Discovery / Load Balancer
- Metrics & Tracing (Prometheus, OpenTelemetry)
- Config Service
- Health / Readiness probes (оркестрация)
## 3. Модель данных

# Campaign
- campaign_id
- advertiser_id
- status (active / paused / archived)
- bid_strategy
- daily_budget
- total_budget
- remaining_daily_budget
- remaining_total_budget
- updated_at

# Ad / Creative
- ad_id
- campaign_id
- creative_id
-  base_bid
- bid_type (cpm / cpc / cpa)
- quality_score
- status
- targeting_rules (ссылка или snapshot)

# AuctionRule
- rule_id
- name
- priority
- conditions (json)
- multiplier / adjustment
- is_active

# AuctionResult (для логирования, не в hot path)
- request_id
- winner_ad_id
- final_bid
- clearing_price
- candidates_count
- processing_time_ms
- timestamp



