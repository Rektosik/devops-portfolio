# Лабораторна робота 6 — Безперервне розгортання (CD) та середовища

## Репозиторії проєкту

* **Бекенд (`wishlist-api-test`):** https://github.com/Rektosik/wishlist-api-test/tree/lab6_branch
* **Фронтенд (`wishlist-ui-test`):** https://github.com/Rektosik/wishlist-ui-test/tree/lab6_branch

---

## Розгорнуті середовища (Render)

* **API (Staging):** `https://wishlist-api-staging-0jyu.onrender.com` (`/health`, `/docs`)
* **API (Production):** `https://wishlist-api-prod.onrender.com` (`/health`, `/docs`)
* **UI (Staging):** `https://wishlist-ui-staging-b044.onrender.com`
* **UI (Production):** `https://wishlist-ui-sha-839fc9b.onrender.com`

---

## Мій внесок

*Wishlist* складається з REST API на Python / FastAPI (з PostgreSQL, Redis та міграціями Alembic) і веб-інтерфейсу на Vue 3 / Vite (роздача через Nginx). У 6-й лабораторній моїм завданням було перетворити CI-конвеєр на повноцінний CD-пайплайн із багатоступеневим розгортанням на PaaS (Render), ізольованими середовищами `staging` і `production`, автоматичними міграціями БД та захистом продакшену через ручне схвалення.

### Що зроблено в `wishlist-api-test` (гілка `lab6_branch`)
* **Повноцінний CD-конвеєр (`.github/workflows/ci.yml`):**
  * Налаштовано послідовний граф виконання: `Tests` → `Docker Image (API)` → `Migrate DB (staging)` → `Deploy API (staging)` → `Migrate DB (production)` → `Deploy API (production)`.
  * У job `Tests` піднято сервіс `postgres:16` із healthcheck (`pg_isready`), додано застосування міграцій `alembic upgrade head` перед запуском `pytest`, щоб інтеграційні тести перевіряли реальну схему PostgreSQL, а не порожню БД чи SQLite.
  * Налаштовано збірку та публікацію Docker-образу `ghcr.io/rektosik/wishlist-api-test` у GitHub Container Registry з тегуванням за комітами (`sha-...`), гілками та релізами без використання `latest`.
  * Реалізовано окремі етапи застосування міграцій (`alembic upgrade head`) до баз даних `staging` і `production` перед оновленням відповідних сервісів на Render через `RENDER_DEPLOY_HOOK_URL`.
* **Вирішені проблеми під час відлагодження:**
  * Усунуто помилку `UndefinedTable: relation "items" does not exist` під час `pytest` завдяки запуску `postgres:16` у `services` та виконанню `alembic upgrade head` у тестовому кроці.
  * Вирішено `permission_denied: write_package` при пуші в GHCR шляхом узгодження імені образу (`wishlist-api-test`) з назвою репозиторію, з якого запускається `GITHUB_TOKEN`.
  * Усунуто помилку `HTTP 400 Bad Request` від Render Deploy Hook, замінивши виклик із query-параметром `imgURL` на прямий `POST`-запит до `RENDER_DEPLOY_HOOK_URL`.
  * Налаштовано прокидання `DATABASE_URL` на рівні `env` та секретів GitHub Environments (`staging` і `production`), що усунуло падіння Alembic із помилкою відсутності змінної середовища.

### Що зроблено в `wishlist-ui-test` (гілка `lab6_branch`)
* **CD-конвеєр фронтенду (`.github/workflows/ci.yml`):**
  * Налаштовано ланцюжок: `Build UI` (`npm ci` + `npm run build`) → `Docker Image (UI)` → `Deploy UI (staging)` → `Deploy UI (production)`.
  * Налаштовано збірку та публікацію Docker-образу `ghcr.io/rektosik/wishlist-ui-test` у GHCR і автоматичний деплой на `staging` та `production` сервіси Render.
  * Виправлено структуру YAML-відступів, ім'я пакета GHCR та формат виклику Render Deploy Hook за аналогією з бекендом.

---

## Архітектура конвеєра та середовищ

| Етап / Job | Репозиторій | Середовище | Що виконує |
| :--- | :--- | :--- | :--- |
| `Tests` / `Build UI` | API / UI | CI Runner | Піднімає PostgreSQL, проганяє міграції й `pytest` (для API) або встановлює залежності та збирає бандл (для UI) |
| `Docker Image (API / UI)` | API / UI | GHCR | Будує багатоетапний Docker-образ і пушить його в `ghcr.io/rektosik/...` з тегами гілки та `sha-<commit>` |
| `Migrate DB (staging)` | API | `staging` | Застосовує міграції Alembic до staging-бази PostgreSQL через секрет `DATABASE_URL` |
| `Deploy API / UI (staging)` | API / UI | `staging` | Тригерить розгортання staging-сервісу на Render через `RENDER_DEPLOY_HOOK_URL` |
| `Migrate DB (production)` | API | `production` | Чекає ручного підтвердження (`Required reviewers`), після чого оновлює схему production-бази |
| `Deploy API / UI (production)` | API / UI | `production` | Розгортає той самий перевірений реліз у production-середовище на Render |

---

## Секрети та змінні середовища

Жоден секрет не зберігається у коді чи шарах Docker-образів — усі чутливі параметри ізольовані в **GitHub Environments** (`staging` та `production`) і налаштуваннях сервісів **Render**:

* **GitHub Environments (`staging` і `production` у `wishlist-api-test`):**
  * `DATABASE_URL` — рядок підключення до відповідної бази даних PostgreSQL для запуску `alembic upgrade head`.
  * `RENDER_DEPLOY_HOOK_URL` — унікальний URL вебхуку для запуску деплою API-сервісу на Render.
* **GitHub Environments (`staging` і `production` у `wishlist-ui-test`):**
  * `RENDER_DEPLOY_HOOK_URL` — URL вебхуку для запуску деплою UI-сервісу на Render (`DATABASE_URL` для фронтенду не потрібен).
* **Захист середовища `production`:**
  * Увімкнено правило **Required reviewers** (обов'язкове ручне схвалення перед міграцією та деплоєм у продакшен) і обмежено перелік гілок, з яких дозволено деплой.
* **Змінні на стороні Render:**
  * Для API: `DATABASE_URL`, `REDIS_URL` (за наявності), `ALLOWED_ORIGINS` (точна адреса відповідного UI без `/` у кінці для роботи CORS).
  * Для UI: `API_BASE_URL` (точна адреса відповідного API на Render без `/` у кінці).

---

## Перевірка працездатності після розгортання

1. **GitHub Actions:** у вкладці **Actions** обох репозиторіїв (`wishlist-api-test` та `wishlist-ui-test`) на гілці `lab6_branch` усі етапи конвеєра мають статус **Success**.
2. **GHCR Packages:** у профілі GitHub у розділі **Packages** опубліковані актуальні теги образів `wishlist-api-test` та `wishlist-ui-test`.
3. **Render Dashboard:** усі чотири сервіси (`API staging`, `API production`, `UI staging`, `UI production`) мають статус **Live** без помилок у логах запуску.
4. **Перевірка в браузері:**
   * Запит до `https://<api-url>/health` повертає `{"status": "ok"}`, а на `/docs` відкривається Swagger UI.
   * Веб-інтерфейс UI відкривається у браузері, успішно завантажує список елементів і створює нові записи без помилок CORS у DevTools (`Console` / `Network`).
