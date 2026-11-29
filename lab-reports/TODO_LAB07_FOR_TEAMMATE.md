# 📋 Лабораторна робота №7 — інструкція для Матвія (друга половина, 50%)

Привіт, Матвій! Першу половину ЛР7 уже зроблено: логіку валідації винесено в
`services/validation.py`, написано **64 unit-тести**, налаштовано `pytest.ini`,
фікстури з тимчасовою БД і звіт `TESTING.md` (розділи 1–7).

Твоя половина — **integration-тести API** (мінімум 8 тестів), фінальний звіт
покриття та, за бажанням, GitHub Actions. Нижче — покроковий план.

---

## 0. Що вже готово (не переробляй)

| Файл | Призначення |
| :--- | :--- |
| `services/validation.py` | Чисті функції валідації, розрахунку суми, пагінації |
| `tests/conftest.py` | Фікстури `app` і `client` з **окремою тимчасовою БД** |
| `tests/test_unit_validation.py` | 34 unit-тести валідаторів |
| `tests/test_unit_calculations.py` | 30 unit-тестів розрахунків і пагінації |
| `pytest.ini` | `testpaths = tests`, маркери `unit` / `integration` |
| `TESTING.md` | Опис unit-тестів і покриття; **розділ 8 — твій** |

Перед початком переконайся, що все зелене:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest
```

Має бути `64 passed`.

---

## 1. Як працює тестова база (важливо!)

У `tests/conftest.py` є фікстура `app`:

```python
@pytest.fixture()
def app(tmp_path):
    from app import app as flask_app
    original_database = flask_app.config['DATABASE']
    flask_app.config.update(TESTING=True, DATABASE=str(tmp_path / 'test.sqlite'))
    with flask_app.app_context():
        models.init_db(flask_app)
    yield flask_app
    flask_app.config['DATABASE'] = original_database
```

Що це означає для тебе:

- кожен тест отримує **свій** файл `test.sqlite` у тимчасовій папці;
- робоча `db.sqlite` **не змінюється**;
- БД автоматично заповнюється початковими даними;
- фікстура `client` уже повертає `app.test_client()` — просто приймай її
  аргументом тесту.

Стартові дані в тестовій БД:

| Дані | Значення |
| :--- | :--- |
| Товарів | 20 (id 1–20) |
| Клієнтів | 3 |
| Промокодів | 4: `SALE10` (10 %), `WARM20` (20 %), `WINTER15` (15 %), `VIP30` (30 %) |
| Замовлень | 2: #1 на `3200.0`; #2 на `4680.0` зі знижкою `520.0` (`SALE10`) |
| Відгуків | 1 |

---

## 2. Створи файл `tests/test_integration_api.py`

На початку файлу обов'язково:

```python
"""Integration-тести REST API з тимчасовою тестовою базою даних."""
import pytest

pytestmark = pytest.mark.integration
```

Далі — тести. Кожен тест приймає фікстуру `client`:

```python
def test_get_products_returns_list(client):
    ...
```

### Обов'язковий мінімум — 8 тестів

| № | Тест | Запит | Очікування |
| :---: | :--- | :--- | :--- |
| 1 | `test_get_products_returns_seeded_list` | `GET /api/v1/products` | `200`, список, `len == 20`, у першого є `id`, `name`, `price` |
| 2 | `test_get_product_not_found` | `GET /api/v1/products/99999` | `404`, `json['status'] == 404`, є `error` |
| 3 | `test_create_product_success` | `POST /api/v1/products` | `201`, повертає `id`, назва/ціна збігаються |
| 4 | `test_create_product_validation_error` | `POST /api/v1/products` з `name=""`, `price=-1` | `400`, `details` непорожній |
| 5 | `test_create_feedback_invalid_email` | `POST /api/v1/feedbacks` з `email="not-an-email"` | `400`, у `details` згадується `email` |
| 6 | `test_create_order_with_coupon` | `POST /api/v1/orders` з `SALE10` | `201`, `total_price == 2880.0`, `discount_amount == 320.0`, `items` довжиною 1 |
| 7 | `test_get_order_not_found` | `GET /api/v1/orders/99999` | `404`, `json['status'] == 404` |
| 8 | `test_api_v2_products_pagination` | `GET /api/v2/products?page=1&per_page=4` | `200`, `version == 'v2'`, `len(items) == 4`, `pagination.total_items == 20` |
| 9 | `test_api_v2_invalid_page` | `GET /api/v2/products?page=0` | `400`, `json['status'] == 400` |

Можна додати більше — це плюс до оцінки:

- `PATCH /api/v1/orders/1/status` з `{"status": "Відправлено"}` → `200`;
- той самий запит з `{"status": "Невідомий"}` → `400`;
- `POST /api/v1/coupons/validate` з `{"code": "sale10"}` → `200`, `valid=True`,
  `discount_percent=10` (перевірка регістру);
- `POST /api/v1/coupons/validate` з неіснуючим кодом → `200`, `valid=False`;
- `GET /api/v2/orders/stats` → `200`, є `total_orders`, `total_revenue`, `by_status`;
- `DELETE /api/v1/products/<створений id>` → `204`, повторний `GET` → `404`.

### Приклад одного повного тесту (AAA)

```python
def test_create_order_with_coupon(client):
    # Arrange
    payload = {
        'name': 'Тестовий Клієнт',
        'phone': '+380509998877',
        'address': 'м. Дніпро, пр. Яворницького, 25',
        'coupon_code': 'SALE10',
        'items': [{'product_id': 1, 'quantity': 1, 'price': 3200.0}],
    }

    # Act
    response = client.post('/api/v1/orders', json=payload)

    # Assert
    assert response.status_code == 201
    data = response.get_json()
    assert data['total_price'] == 2880.0
    assert data['discount_amount'] == 320.0
    assert len(data['items']) == 1
```

> 💡 Використовуй `json=payload` замість `data=json.dumps(...)` — Flask сам
> виставить `Content-Type: application/json`.

### Шаблон для решти тестів

```python
def test_get_product_not_found(client):
    # Arrange
    missing_id = 99999

    # Act
    response = client.get(f'/api/v1/products/{missing_id}')

    # Assert
    assert response.status_code == 404
    assert response.get_json()['status'] == 404
```

---

## 3. Запусти та перевір

```powershell
# лише integration
.\.venv\Scripts\python.exe -m pytest -m integration -v

# уся лабораторна
.\.venv\Scripts\python.exe -m pytest
```

Усі тести мають пройти. Якщо падає — спочатку перевір, чи правильно вказані
очікувані коди та поля JSON, і чи не змінює тест дані, від яких залежить
інший тест (кожен тест має бути незалежним).

---

## 4. Покриття всього застосунку

```powershell
.\.venv\Scripts\python.exe -m pytest --cov=app --cov=routes --cov=models --cov=services --cov-report=term-missing --cov-report=html:htmlcov
```

Що зробити з результатом:

1. Відкрий `htmlcov/index.html` у браузері.
2. Зроби знімок екрана з таблицею відсотків.
3. Збережи його як `docs/coverage-report.png` (папку `docs` створи).
4. Додай у `TESTING.md` після таблиці integration-тестів:

```markdown
![Звіт про покриття](docs/coverage-report.png)
```

Не женіться за 100 %: головне — щоб було видно реальні відсотки для `app.py`,
`routes/api_v1.py`, `routes/api_v2.py`, `models.py`, `services/validation.py`.

---

## 5. Онови `TESTING.md` (розділ 8)

Заміни рядок «заповнити» на фактичний опис. Додай:

- таблицю своїх тестів: назва → що перевіряє → очікуваний код;
- приклад одного тесту за схемою AAA (можна взяти з цієї інструкції);
- рядок на кшталт `89 passed in 1.2s`;
- знімок покриття;
- (якщо зробиш CI) бейдж або посилання на успішний прогін GitHub Actions.

---

## 6. GitHub Actions (необов'язково, але дає бонус)

Створи `.github/workflows/tests.yml`:

```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest --cov=services --cov-report=term-missing
```

Закоміть і запуш — на GitHub у вкладці **Actions** має з'явитися зелений прогін.
Посилання на нього додай у `TESTING.md`.

---

## 7. Коміт і пуш

```powershell
git status --short
git add tests/test_integration_api.py TESTING.md docs .github
git commit -m "test: add API integration tests and CI"
git push origin main
```

Перевір перед комітом, що випадково не додав `htmlcov/`, `.coverage` або
`db.sqlite` — вони вже в `.gitignore`.

---

## 8. Чек-лист перед захистом

- [ ] `pytest` — усі тести зелені (`64 + твої`).
- [ ] `pytest -m integration` — мінімум 8 integration-тестів.
- [ ] Є негативні сценарії: `400` (некоректні дані) і `404` (неіснуючий ресурс).
- [ ] Тести не змінюють робочу `db.sqlite` (використовується фікстура `client`).
- [ ] У `TESTING.md` розділ 8 заповнений, є знімок покриття.
- [ ] Можеш пояснити: чим integration-тест відрізняється від unit, навіщо
      тимчасова БД, чому перевіряються і `201`, і `400`, і `404`.

Якщо знайдеш справжній баг у коді — не «підганяй» тест під нього, а напиши
Олександру: спочатку виправляємо застосунок, потім тест.
