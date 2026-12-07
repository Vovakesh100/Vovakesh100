# Vladimir Cosurco

**Python backend & automation developer** · Moldova 🇲🇩 · open to remote work

I build small, tested services in Python: HTTP APIs, Redis / PostgreSQL storage, Docker setups and n8n automations.
Money is stored as integers, business rules live in config, every change goes through a pull request with tests.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [DjangoStudyProject](https://github.com/Vovakesh100/DjangoStudyProject) — [**live demo**](https://vovakesh100.pythonanywhere.com/) | Small social network: authentication with `django.contrib.auth`, server-side permission checks (users change only their own data), profiles, posts, friend requests, a friends feed, comments and likes. Secrets and security settings come from the environment, registration is closed on the demo. 136 tests. Synthetic data only; the demo sign-in is shown on the login page. | Python · Django · SQLite · HTML/CSS · PythonAnywhere |
| [coupon-budget-services](https://github.com/Vovakesh100/coupon-budget-services) | HTTP service that issues coupons against campaign budgets. Concurrent redemptions never overspend: spend and the redemption check live in Redis (Lua), redeem is idempotent (`Idempotency-Key`), amounts are integer micro units, limits come from a versioned settings file. 115 tests incl. property-based and concurrency tests. *Work in progress.* | Python · FastAPI · Redis (Lua) · PostgreSQL · async SQLAlchemy · Alembic · Docker Compose · pytest · Hypothesis |
| [n8n-report-automation](https://github.com/Vovakesh100/n8n-report-automation) | Daily sales report: reads a CSV, builds a per-date summary in Python and sends it to Telegram every morning at 09:00 through an n8n workflow. Synthetic data only. | Python · n8n · Telegram Bot API · Docker Compose · pytest |
| [review-analyzer](https://github.com/Vovakesh100/review-analyzer) | Customer review analyzer for Russian text: reads a CSV, rates each review with a small local model (no key needed), ranks what negative reviews complain about and shows an HTML report, from the command line or a web page. Optional LLM summary with your own free-tier key (Gemini, with Groq and OpenRouter as fallbacks), so far tested with stubbed responses only. 53 tests, CI, Docker. Synthetic data only. | Python · FastAPI · transformers (rubert-tiny2) · pymorphy3 · SQLite · LLM APIs · Docker · pytest |
| [russian-text-analyzer](https://github.com/Vovakesh100/russian-text-analyzer) | Command-line analyzer for Russian text: character, word and n-gram frequencies, parts of speech with rule-based disambiguation by neighbouring words, SQLite storage with queries from the command line, charts and JSON/CSV reports. 57 tests, CI, Docker. *University coursework (RUDN).* | Python · pymorphy3 · NLTK · SQLite · matplotlib · pytest · Docker |

coupon-budget-services and n8n-report-automation start with `docker compose up`. The first four have public commit history and pull requests.

## 🛠️ Tech Stack

**Backend** `Python` `FastAPI` `Django` `REST APIs`

**Data & Storage** `SQL` `PostgreSQL` `Redis` `SQLAlchemy (async)` `Alembic`

**Automation** `n8n` `Telegram Bot API`

**Testing & Quality** `pytest` `Hypothesis` `ruff` `mypy`

**Tools** `Git` `GitHub` `Docker` `Docker Compose` `uv`

**Foundations** `Linear Algebra` `Probability Theory`

**Learning now** `Redis Streams` `TimescaleDB` `async Python` `LLM APIs`

## How I work

Task → branch → pull request → tests → merge. Commit history and pull requests are public in the first four projects.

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
| [DjangoStudyProject](https://github.com/Vovakesh100/DjangoStudyProject) — [**живое демо**](https://vovakesh100.pythonanywhere.com/) | Небольшая соцсеть: аутентификация на `django.contrib.auth`, проверка прав на сервере (пользователь меняет только свои данные), профили, посты, заявки в друзья, лента друзей, комментарии и лайки. Секреты и настройки безопасности берутся из окружения, регистрация на демо закрыта. 136 тестов. Только синтетические данные; вход в демо показан на странице логина. | Python · Django · SQLite · HTML/CSS · PythonAnywhere |
| [coupon-budget-services](https://github.com/Vovakesh100/coupon-budget-services) | HTTP-сервис выдачи купонов под бюджеты кампаний. Параллельные погашения не превышают бюджет: расход и проверка погашения живут в Redis (Lua), погашение идемпотентно (`Idempotency-Key`), суммы в целых micro-единицах, лимиты берутся из версионированного файла настроек. 115 тестов, включая property-based и конкурентные. *В разработке.* | Python · FastAPI · Redis (Lua) · PostgreSQL · async SQLAlchemy · Alembic · Docker Compose · pytest · Hypothesis |
| [n8n-report-automation](https://github.com/Vovakesh100/n8n-report-automation) | Ежедневный отчёт по продажам: читает CSV, считает сводку по датам на Python и каждое утро в 09:00 отправляет в Telegram через workflow n8n. Только синтетические данные. | Python · n8n · Telegram Bot API · Docker Compose · pytest |
| [review-analyzer](https://github.com/Vovakesh100/review-analyzer) | Анализатор отзывов клиентов на русском: читает CSV, оценивает каждый отзыв небольшой локальной моделью (ключ не нужен), показывает, на что чаще жалуются, и строит HTML-отчёт — из консоли или на веб-странице. По желанию пересказ нейросетью по вашему бесплатному ключу (Gemini, запасные — Groq и OpenRouter), пока проверен только на тестовых заменителях. 53 теста, CI, Docker. Только синтетические данные. | Python · FastAPI · transformers (rubert-tiny2) · pymorphy3 · SQLite · LLM API · Docker · pytest |
| [russian-text-analyzer](https://github.com/Vovakesh100/russian-text-analyzer) | Консольный анализатор русского текста: частоты символов, слов и n-грамм, части речи с разбором по соседним словам (на правилах), база SQLite с запросами из командной строки, графики и отчёты JSON/CSV. 57 тестов, CI, Docker. *Учебный проект (РУДН).* | Python · pymorphy3 · NLTK · SQLite · matplotlib · pytest · Docker |

### 🛠️ Стек технологий

**Бэкенд** `Python` `FastAPI` `Django` `REST API`

**Данные и хранилища** `SQL` `PostgreSQL` `Redis` `SQLAlchemy (async)` `Alembic`

**Автоматизация** `n8n` `Telegram Bot API`

**Тесты и качество** `pytest` `Hypothesis` `ruff` `mypy`

**Инструменты** `Git` `GitHub` `Docker` `Docker Compose` `uv`

**Основы** `Линейная алгебра` `Теория вероятностей`

**Изучаю сейчас** `Redis Streams` `TimescaleDB` `async Python` `LLM API`

### Как работаю

Задача → ветка → pull request → тесты → merge. История коммитов и pull request'ов в первых четырёх проектах открыта.

### Контакты

- Telegram: [@vovakoshurko](https://t.me/vovakoshurko)
- LinkedIn: [vladimir-cosurco](https://www.linkedin.com/in/vladimir-cosurco-491a5942a)

</details>
