# Engineering Checklists

Личная инженерная база знаний: практические чек-листы для проектирования, ревью и запуска сервисов в production, шаблоны для Pull Request и готовые скиллы для AI-агентов.

## Принцип уровней

Каждый чек-лист разделён на два уровня, чтобы не переусложнять проект на старте:
- **Базовый (v1)** — обязателен уже с первого production-релиза.
- **Production+** — подключается при росте нагрузки, финансовых/критичных мутациях и в микросервисной архитектуре.

## Чек-листы

| Тема | Статус | Что внутри |
| :--- | :--- | :--- |
| [Production API](./checklists/api-production.md) | Готов | Таймауты, пагинация с `max_limit`, `Max Body Size`, Graceful Shutdown, Rate Limiting, `Idempotency-Key`, BOLA/BFLA/BOPLA, RFC 9457, Liveness/Readiness, метрики RED+USE |

Планируемые темы: PostgreSQL & Migrations, Docker & Kubernetes Deploy, Auth & Application Security, Redis & Caching, Observability & Alerting.

## Шаблоны для PR

- [api-pr-checklist.md](./templates/api-pr-checklist.md) — компактный чек-лист с чекбоксами для копирования в `.github/PULL_REQUEST_TEMPLATE.md` или в описание релиза.

## AI-скиллы (Agent Skills)

Папка `skills/` содержит готовые инструкции для coding-агентов (совместимы с форматом `SKILL.md`):

- [api-production-checklist](./skills/api-production-checklist/SKILL.md) — обязательный аудит HTTP/REST API по 4 контурам и проверка типовых продакшн-антипаттернов.

Чтобы подключить скилл:
- **Для конкретного проекта:** скопируйте нужную папку из `skills/<name>/` в `.agents/skills/<name>/` в корне проекта.
- **Глобально для всех проектов:** скопируйте её в `~/.gemini/config/skills/<name>/`.

## Структура репозитория

```text
engineering-checklists/
├── README.md
├── LICENSE
├── .gitignore
├── checklists/
│   └── api-production.md
├── templates/
│   └── api-pr-checklist.md
└── skills/
    └── api-production-checklist/
        └── SKILL.md
```

## Лицензия

Распространяется под лицензией [MIT](./LICENSE).
