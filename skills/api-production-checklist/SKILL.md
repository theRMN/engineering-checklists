---
name: api-production-checklist
description: >-
  Production readiness and design checklist for HTTP/REST APIs across any backend
  stack (FastAPI, Django, Node.js, TypeScript, Go, etc.). Activate when designing,
  implementing, refactoring, reviewing, or auditing API endpoints, error handling,
  pagination, timeouts, auth/BOLA/BOPLA, healthchecks, rate limits, observability,
  or OpenAPI contracts.
---

# API Production Checklist

Обязательный аудит-стандарт при проектировании, разработке, рефакторинге и код-ревью любого HTTP/REST API независимо от языка и фреймворка.

## Правило уровней

1. **Базовый (v1):** применять по умолчанию для любого нового или изменяемого API-сервиса с первого релиза.
2. **Production+:** оценивать применимость и предлагать к внедрению при высоких нагрузках, финансовых/критичных мутациях или микросервисной топологии.

## Протокол проверки (при проектировании и ревью API)

Проверяй сервис последовательно по 4 контурам:

1. **Надёжность и эксплуатация:** таймауты (connect/read/write + общий deadline + `statement_timeout`/`lock_timeout` БД), пагинация (`default_limit` + `max_limit` + детерминированная сортировка), `Max Body Size`, Graceful Shutdown (`SIGTERM` → `Readiness=false` → пауза `preStop` → drain in-flight), Rate Limiting (`429` + `Retry-After`), а при необходимости — `Idempotency-Key`, Optimistic Locking (`ETag`/`If-Match`/`version`), ретраи с Exponential Backoff + Jitter и Circuit Breaker.
2. **Безопасность:** `AuthN` (подпись, `exp`/`iss`/`aud`, HTTPS/TLS, строгий CORS), `BOLA/IDOR` и `BFLA`, `BOPLA` (раздельные входные и выходные DTO), валидация схемы входа + параметризованные SQL/NoSQL-запросы + защита от XSS, отсутствие утечек стектрейсов/SQL/заголовков в `4xx`/`5xx`, `Log Scrubbing` секретов и PII, а при критичных операциях — append-only `Audit Trails`.
3. **Наблюдаемость:** структурированные JSON-логи + валидируемый `X-Request-ID`/`traceparent` (с возвратом в ответе), раздельные Liveness/Readiness пробы, а для Production+ — RED-метрики (`p50/p95/p99`, шаблоны маршрутов) + USE и OpenTelemetry.
4. **Контракт и жизненный цикл:** корректные HTTP-статусы и форматы (ISO 8601 UTC, деньги в decimal/минорных единицах), OpenAPI-контракт + проверка breaking changes, ошибки в формате **RFC 9457** (`application/problem+json` со стабильным машиночитаемым кодом), версионирование (`/v1/`) + `Deprecation`/`Sunset` (RFC 8594), контрактные и security-тесты в CI.

## Типовые антипаттерны (красные флаги при ревью)

При обнаружении любого из следующих нарушений обязательно отмечай его как дефект:
- **Liveness проверяет БД или внешние API** — вызывает каскадные рестарты подов в Kubernetes при кратковременном сбое зависимостей.
- **`default_limit` без жёсткого `max_limit` или без детерминированной сортировки** — риск OOM через `?limit=1000000` и плавающие дубли между страницами.
- **Сырой URL или `user_id` в лейблах метрик** — взрыв кардинальности (high cardinality) и падение мониторинга.
- **Ошибки по устаревшему RFC 7807 или `200 OK` с `{"error": ...}`** — используй **RFC 9457** и корректные HTTP-коды; клиент должен опираться на код ошибки, а не на текст.
- **Отсутствие `BOLA/IDOR`, `BFLA` или `BOPLA`** — проверка только аутентификации без проверки владения ресурсом, роли на действие и фильтрации полей входного/выходного DTO.
- **Логирование без `Log Scrubbing`** — попадание токенов, `Authorization`, паролей или PII в логи и трейсы.
- **Отсутствие `Max Body Size`** — риск OOM на входе при большом JSON/multipart-запросе.
- **Подмена понятий DDoS и Rate Limiting** — прикладной лимитер защищает от abuse/brute-force/шумных соседей, от объёмного DDoS защищает CDN/WAF.
- **Опора только на Input Validation против SQLi/XSS** — против SQL/NoSQLi обязательны параметризованные запросы, против XSS — `Content-Type` и экранирование на выходе.
- **Graceful Shutdown без drain readiness** — завершение процесса сразу по `SIGTERM` обрывает активные запросы и даёт `502` на балансировщике.
