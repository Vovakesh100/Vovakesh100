# Vladimir Cosurco

**Python backend & automation developer** · Moldova 🇲🇩 · open to remote work

I build small, tested services in Python: HTTP APIs, Redis / PostgreSQL storage, Docker setups and n8n automations.
Money is stored as integers, business rules live in config, every change goes through a pull request with tests.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [coupon-budget-services](https://github.com/Vovakesh100/coupon-budget-services) | HTTP service that issues coupons against campaign budgets. Concurrent redemptions never overspend: spend and the redemption check live in Redis (Lua), redeem is idempotent (`Idempotency-Key`), amounts are integer micro units, limits come from a versioned settings file. 115 tests incl. property-based and concurrency tests. *Work in progress.* | Python · FastAPI · Redis (Lua) · PostgreSQL · async SQLAlchemy · Alembic · Docker Compose · pytest · Hypothesis |
| [n8n-report-automation](https://github.com/Vovakesh100/n8n-report-automation) | Daily sales report: reads a CSV, builds a per-date summary in Python and sends it to Telegram every morning at 09:00 through an n8n workflow. Synthetic data only. | Python · n8n · Telegram Bot API · Docker Compose · pytest |

Both projects start with `docker compose up` and have the commit history and pull requests public.

## 🛠️ Tech Stack

**Backend** `Python` `FastAPI` `Django` `REST APIs`

**Data & Storage** `SQL` `PostgreSQL` `Redis` `SQLAlchemy (async)` `Alembic`

**Automation** `n8n` `Telegram Bot API`

**Testing & Quality** `pytest` `Hypothesis` `ruff` `mypy`

**Tools** `Git` `GitHub` `Docker` `Docker Compose` `uv`

**Foundations** `Linear Algebra` `Probability Theory`

**Learning now** `Redis Streams` `TimescaleDB` `async Python` `LLM APIs`

## How I work

Task → branch → pull request → tests → merge. I use an AI coding assistant (Claude Code) in this workflow, and the history shows it openly.

## Contact

- Telegram: [@vovakoshurko](https://t.me/vovakoshurko)
- LinkedIn: [vladimir-cosurco](https://www.linkedin.com/in/vladimir-cosurco-491a5942a)
<!-- Add real links below when the profiles are ready, then delete this comment:
- Fiverr: https://www.fiverr.com/YOUR_USERNAME
- Kwork: https://kwork.ru/user/YOUR_USERNAME
-->

<details>
<summary><b>🇷🇺 По-русски</b></summary>

## Владимир Кошурко

**Python-разработчик (бэкенд и автоматизация)** · Молдова 🇲🇩 · открыт к удалённой работе

Делаю небольшие сервисы на Python с тестами: HTTP API, хранилища на Redis и PostgreSQL, Docker-окружения и автоматизации на n8n.
Деньги храню целыми числами, бизнес-правила держу в конфиге, каждое изменение идёт через pull request с тестами.

### Проекты

| Проект | Что это | Стек |
|---|---|---|
| [coupon-budget-services](https://github.com/Vovakesh100/coupon-budget-services) | HTTP-сервис выдачи купонов под бюджеты кампаний. Параллельные погашения не превышают бюджет: расход и проверка погашения живут в Redis (Lua), погашение идемпотентно (`Idempotency-Key`), суммы в целых micro-единицах, лимиты берутся из версионированного файла настроек. 115 тестов, включая property-based и конкурентные. *В разработке.* | Python · FastAPI · Redis (Lua) · PostgreSQL · async SQLAlchemy · Alembic · Docker Compose · pytest · Hypothesis |
| [n8n-report-automation](https://github.com/Vovakesh100/n8n-report-automation) | Ежедневный отчёт по продажам: читает CSV, считает сводку по датам на Python и каждое утро в 09:00 отправляет в Telegram через workflow n8n. Только синтетические данные. | Python · n8n · Telegram Bot API · Docker Compose · pytest |

### 🛠️ Стек технологий

**Бэкенд** `Python` `FastAPI` `Django` `REST API`

**Данные и хранилища** `SQL` `PostgreSQL` `Redis` `SQLAlchemy (async)` `Alembic`

**Автоматизация** `n8n` `Telegram Bot API`

**Тесты и качество** `pytest` `Hypothesis` `ruff` `mypy`

**Инструменты** `Git` `GitHub` `Docker` `Docker Compose` `uv`

**Основы** `Линейная алгебра` `Теория вероятностей`

**Изучаю сейчас** `Redis Streams` `TimescaleDB` `async Python` `LLM API`

### Как работаю

Задача → ветка → pull request → тесты → merge. В этом процессе я использую ИИ-ассистента (Claude Code), и история коммитов это показывает открыто.

### Контакты

- Telegram: [@vovakoshurko](https://t.me/vovakoshurko)
- LinkedIn: [vladimir-cosurco](https://www.linkedin.com/in/vladimir-cosurco-491a5942a)

</details>
