# Лабораторна робота 4: Безперервна інтеграція

## Репозиторії команди

- Бекенд, `wishlist-api`: https://github.com/<власник>/wishlist-api
- Фронтенд, `wishlist-ui`: https://github.com/<власник>/wishlist-ui

Документація перевірок і результати вимірювань кешу:
[wishlist-api/docs/checks.md]([https://github.com/<власник>/wishlist-api/blob/main/docs/checks.md](https://github.com/Rektosik/wishlist-ui)),
[wishlist-ui/docs/checks.md]([https://github.com/<власник>/wishlist-ui/blob/main/docs/checks.md](https://github.com/Rektosik/wishlist-api)).

## Склад команди

Команда складається з двох GitHub-акаунтів одного студента: основного (`@Rektosik`) і додаткового (`@IvanKhatser`). Pull request'и одного акаунта завжди рецензував і схвалював інший, інакше правила репозиторію не дозволили б їх злити.

## Мій внесок

Wishlist це застосунок зі списком бажань. Він складається з бекенду (REST API на Python і FastAPI, що працює з базою даних Postgres і кешем Redis) та веб-інтерфейсу (Vue 3). Мої завдання були не в написанні застосунку, а в побудові конвеєра безперервної інтеграції (CI) на GitHub Actions: набору автоматичних перевірок, які запускаються на кожну пропозицію змін і не дозволяють злити в головну гілку зламаний код.

**У `wishlist-api`** я написав конвеєр із двох job'ів: швидкий лінтер Ruff і тести `pytest`, які запускаються лише після успіху лінтера. Для тестів у конвеєрі піднімаються справжні Postgres і Redis як сервіси job'а, з перевіркою готовності, а рядки підключення передаються змінними середовища. Увімкнув кеш залежностей `pip`. Під час першого запуску з'ясувалося, що тести не бачать пакет `app`, і я виправив це файлом `pytest.ini` (pull request [#<номер>](<посилання>)). Конвеєр: [#<номер>](<посилання>).

**У `wishlist-ui`** я написав конвеєр із лінтера ESLint і окремого job'а з перевіркою типів та збіркою Vite, що стартує після лінтера. Увімкнув кеш `npm`. Додав `package-lock.json`, без якого `npm ci` не працює, виправив зауваження лінтера та налаштування PostCSS для Tailwind (pull request [#<номер>](<посилання>)). Конвеєр: [#<номер>](<посилання>).

**В обох репозиторіях** я налаштував правило захисту гілки `main`: злиття лише через pull request зі схваленням другого учасника та лише після проходження обох перевірок, без можливості обходу навіть для власника. Щоб довести, що правило працює, я відкрив pull request із навмисно зламаним кодом, перевірка стала червоною і злиття було заблоковано (PR [#<номер>](<посилання>) у `wishlist-api`, PR [#<номер>](<посилання>) у `wishlist-ui`). Також я виміряв, наскільки кеш прискорює встановлення залежностей, і описав результати в `docs/checks.md`.

## Як влаштовані конвеєри

| Репозиторій | Перевірки (за порядком виконання) |
|---|---|
| `wishlist-api` | `Lint (Ruff)`, потім `API Tests (Postgres & Redis)` |
| `wishlist-ui` | `Lint (ESLint)`, потім `Typecheck & Build (Vite)` |

Конвеєри запускаються на кожен pull request і на push у `main`. Усі версії закріплені: `runs-on: ubuntu-24.04`, кожна дія з явною версією, образи `postgres:16-alpine` і `redis:7-alpine`.

## Локальний запуск

Нижче моя інструкція, яку я виконав на власному комп'ютері (Windows, Git Bash).

### Потрібне

- Git, Docker Desktop (запущений), Python 3.12, Node.js 22 (через менеджер версій).

### wishlist-api

1. Клонувати репозиторій і створити віртуальне середовище:
   ```bash
   git clone https://github.com/<власник>/wishlist-api.git
   cd wishlist-api
   python -m venv .venv
   source .venv/Scripts/activate
   ```
   (У PowerShell активація: `.venv\Scripts\Activate.ps1`.)

2. Встановити залежності:
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-lint.txt
   ```

3. Запустити Postgres і Redis у Docker:
   ```bash
   docker run -d --name wishlist-pg -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=wishlist -p 5432:5432 postgres:16-alpine
   docker run -d --name wishlist-redis -p 6379:6379 redis:7-alpine
   ```
   Перевірити, що обидва контейнери працюють: `docker ps`.

4. Задати рядки підключення (у коді вони читаються зі змінних середовища; у PowerShell замість `export` пишіть `$env:DATABASE_URL = "..."`):
   ```bash
   export DATABASE_URL="postgresql+psycopg2://postgres:postgres@localhost:5432/wishlist"
   export REDIS_URL="redis://localhost:6379/0"
   ```

5. Запустити ті самі перевірки, що й конвеєр, потім сам застосунок:
   ```bash
   ruff check .
   pytest -v
   uvicorn app.main:app --reload
   ```
   Застосунок відповідає на http://127.0.0.1:8000/health (очікується `{"status":"ok"}`), інтерактивна документація на http://127.0.0.1:8000/docs.

6. Після роботи прибрати контейнери:
   ```bash
   docker rm -f wishlist-pg wishlist-redis
   ```

### wishlist-ui

```bash
git clone https://github.com/<власник>/wishlist-ui.git
cd wishlist-ui
npm ci
npm run lint
npm run build
npm run dev
```

Інтерфейс відкривається за адресою http://localhost:5173.
