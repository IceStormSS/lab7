# 🧪 Тестування застосунку (Лабораторна робота №7)

Документ описує автоматизовані тести Flask-застосунку «Outerwear Shop»: модульні
(unit) та інтеграційні (integration) тести, тестові дані, граничні випадки й
покриття коду.

---

## 👥 Розподіл роботи (50% / 50%)

| Учасник | Частина | Що зроблено |
| :--- | :--- | :--- |
| **Олександр** | **50% (виконано)** | Винесення логіки валідації та розрахунків у `services/validation.py`, 64 unit-тести, налаштування `pytest.ini`, фікстури з тимчасовою тестовою БД, звіт про покриття, цей документ. |
| **Матвій** | **50% (у процесі)** | Integration-тести API (`tests/test_integration_api.py`), негативні сценарії (400/404), GitHub Actions, фінальний звіт покриття зі знімком. Детальна інструкція: [`lab-reports/TODO_LAB07_FOR_TEAMMATE.md`](lab-reports/TODO_LAB07_FOR_TEAMMATE.md). |

> ⚠️ Розділ **8** цього файлу заповнює Матвій після написання integration-тестів.

---

## 1. 🚀 Як запустити тести

```powershell
# 1. Встановити залежності (pytest, pytest-cov)
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. Запустити всі тести
.\.venv\Scripts\python.exe -m pytest

# 3. Запустити лише unit-тести
.\.venv\Scripts\python.exe -m pytest -m unit

# 4. Запустити лише integration-тести (після частини Матвія)
.\.venv\Scripts\python.exe -m pytest -m integration

# 5. Перевірити покриття коду
.\.venv\Scripts\python.exe -m pytest --cov=services --cov=app --cov=routes --cov=models --cov-report=term-missing

# 6. Згенерувати HTML-звіт покриття
.\.venv\Scripts\python.exe -m pytest --cov=services --cov=app --cov=routes --cov=models --cov-report=html
```

Після команди №6 звіт відкривається у файлі `htmlcov/index.html`.

---

## 2. 📁 Структура тестів

```text
pytest.ini                      # testpaths, markers unit/integration, pythonpath
services/
└── validation.py               # чисті функції: валідація, розрахунок, пагінація
tests/
├── conftest.py                 # фікстури app/client з тимчасовою БД
├── test_unit_validation.py     # unit: валідація товарів, відгуків, замовлень
├── test_unit_calculations.py   # unit: сума замовлення, промокоди, пагінація
└── test_integration_api.py     # integration: API-ендпоінти (частина Матвія)
```

---

## 3. 🧠 Unit та integration: у чому різниця

| | **Unit-тести** | **Integration-тести** |
| :--- | :--- | :--- |
| Що перевіряють | Окрему функцію або невеликий модуль | Взаємодію компонентів: HTTP-маршрут → валідація → БД → JSON-відповідь |
| Залежності | Ізольовані: без Flask, без SQLite, без мережі | Реальні Flask `test_client` і тимчасова SQLite |
| Швидкість | Дуже швидкі (усі 64 тести — близько 0,2 с) | Повільніші (створення БД і запити) |
| Що показує | Чи правильно працює логіка сама по собі | Чи правильно зібрані маршрути, коди відповідей і формат JSON |
| Приклад у проєкті | `calculate_order_totals()` | `POST /api/v1/orders` → 201 + розрахована ціна |

---

## 4. ✅ Unit-тести (виконано, 64 тести)

Усі unit-тести не запускають Flask і не звертаються до бази даних: вони імпортують
чисті функції з `services/validation.py`. Логіку валідації винесено з маршрутів
`routes/api_v1.py` і `routes/api_v2.py` саме для того, щоб її можна було тестувати
окремо.

### 4.1 Валідація товару — `validate_product_payload()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_valid_payload_is_cleaned` | Коректні дані проходять; пробіли обрізаються, ціна `"2800.5"` стає числом `2800.5` |
| `test_invalid_payload_returns_error` (8 наборів) | Порожній об'єкт, порожня/коротка назва, порожня категорія, відсутня ціна, ціна `0`, `-10`, `"abc"` — повертають відповідні повідомлення |
| `test_non_dict_payload_is_rejected` | Тіло запиту не словник (наприклад, список) — помилка формату JSON |
| `test_empty_description_is_allowed` | Порожній опис допустимий і нормалізується у `''` |

### 4.2 Валідація відгуку — `validate_feedback_payload()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_valid_feedback_is_cleaned` | Ім'я, email і повідомлення обрізаються від пробілів |
| `test_invalid_email_is_rejected` (6 наборів) | Порожній email, `not-an-email`, `user@`, `@example.com`, `user@example`, email з пробілом — усі відхиляються |
| `test_short_name_and_message_are_rejected` | Ім'я з 1 символу та повідомлення з 2 символів дають дві помилки |
| `test_non_dict_payload_is_rejected` | Рядок замість JSON-об'єкта відхиляється |

### 4.3 Валідація замовлення — `validate_order_payload()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_valid_order_is_cleaned` | Контактні дані обрізаються, промокод `" sale10 "` стає `"SALE10"`, ціна позиції — числом |
| `test_missing_coupon_becomes_none` | Порожній промокод перетворюється на `None` |
| `test_invalid_contact_fields_are_rejected` (3 набори) | Занадто короткі ім'я, телефон, адреса |
| `test_empty_or_invalid_items_are_rejected` (3 набори) | `items` = `None`, `[]`, рядок |
| `test_item_must_be_object` | Позиція у вигляді рядка замість об'єкта |
| `test_invalid_item_fields_are_rejected` (4 набори) | `product_id` рядком, `quantity = 0`, `price = 0`, `price` рядком |
| `test_non_dict_payload_is_rejected` | Число замість JSON-об'єкта |

### 4.4 Розрахунок вартості — `calculate_order_totals()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_totals_without_discount` | `100×2 + 50.5×1 = 250.5`, знижка `0` |
| `test_totals_with_ten_percent_discount` | `3200` зі знижкою 10 % → знижка `320`, підсумок `2880` |
| `test_empty_items_give_zero` | Порожній кошик → усі суми `0` |
| `test_discount_percent_boundaries` (6 наборів) | `0`, `100`, `150`, `-20`, `None`, `"bad"`: відсоток обмежується діапазоном 0–100 |
| `test_result_is_rounded_to_kopecks` | `1999.99` зі знижкою 15 % → `300.0` і `1699.99` (округлення до копійок) |

### 4.5 Нормалізація промокоду — `normalize_coupon_code()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_normalize_coupon_code` (7 наборів) | `" sale10 "` → `"SALE10"`, `"Warm20"` → `"WARM20"`; порожній рядок, пробіли, `None`, число → `None` |

### 4.6 Пагінація — `parse_pagination()` і `paginate()`

| Тест | Що перевіряє |
| :--- | :--- |
| `test_defaults` | За замовчуванням `page=1`, `per_page=6` |
| `test_custom_values` | `page=3`, `per_page=10` коректно перетворюються на числа |
| `test_invalid_pagination_is_rejected` (6 наборів) | `page=0`, `page=-5`, `page=abc`, `per_page=0`, `per_page=51`, `per_page=abc` → `ValueError` |
| `test_first_page` | 10 елементів, 3 на сторінку: перша сторінка `[1, 2, 3]`, `total_pages=4`, `has_next=True` |
| `test_last_page` | Остання сторінка містить 1 елемент, `has_next=False` |
| `test_page_out_of_range_returns_empty_list` | Сторінка за межами діапазону → порожній список, `has_prev=True` |
| `test_empty_list` | Порожній список → `total_pages=1`, `total_items=0` |
| `test_exact_multiple_has_no_extra_page` | 6 елементів по 3 → рівно 2 сторінки, зайвої немає |

---

## 5. 🧩 Схема AAA (Arrange – Act – Assert)

Кожен тест побудований за трьома кроками. Приклад із
`tests/test_unit_calculations.py`:

```python
def test_totals_with_ten_percent_discount(self):
    # Arrange — готуємо вхідні дані
    items = [{'price': 3200.0, 'quantity': 1}]

    # Act — викликаємо функцію, яку тестуємо
    totals = calculate_order_totals(items, discount_percent=10)

    # Assert — перевіряємо очікуваний результат
    assert totals['discount_amount'] == 320.0
    assert totals['total_price'] == 2880.0
```

---

## 6. 🔍 Перевірені граничні випадки

- **Порожні рядки та пробіли:** назва `"   "`, email `""`, промокод `"   "`.
- **Нуль і від'ємні значення:** ціна `0` і `-10`, кількість `0`, знижка `-20 %`.
- **Завеликі значення:** знижка `150 %` обмежується 100 %, `per_page=51` відхиляється.
- **Неправильні типи:** ціна `"abc"`, `product_id` рядком, `items` не список,
  тіло запиту не словник.
- **Межі пагінації:** перша сторінка, остання сторінка, сторінка за межами,
  порожній список, точний кратний поділ.
- **Округлення:** сума `1999.99` зі знижкою 15 % округлюється до копійок.
- **Регістр промокоду:** `sale10`, `Sale10`, `SALE10` — усі нормалізуються до `SALE10`.

---

## 7. 📊 Покриття коду (pytest-cov)

Команда:

```powershell
.\.venv\Scripts\python.exe -m pytest --cov=services --cov-report=term-missing --cov-report=html:htmlcov
```

Результат для сервісного шару (частина Олександра):

```text
=============================== tests coverage ================================
_______________ coverage: platform win32, python 3.14.7-final-0 _______________

Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
services\__init__.py         0      0   100%
services\validation.py     120      0   100%
------------------------------------------------------
TOTAL                      120      0   100%
Coverage HTML written to dir htmlcov
```

**64 passed** — усі unit-тести проходять, сервісний шар покритий на 100 %.
Фінальний звіт покриття всього застосунку (`app.py`, `routes/`, `models.py`)
генерується після додавання integration-тестів і додається Матвієм у розділ 8.

---

## 8. 🔗 Integration-тести API (частина Матвія — заповнити)

> Цей розділ заповнюється після написання `tests/test_integration_api.py`.
> Орієнтовні сценарії — у [`lab-reports/TODO_LAB07_FOR_TEAMMATE.md`](lab-reports/TODO_LAB07_FOR_TEAMMATE.md).

| № | Метод і URL | Сценарій | Очікуваний код |
| :---: | :--- | :--- | :---: |
| 1 | `GET /api/v1/products` | Список товарів із тестової БД | `200` |
| 2 | `GET /api/v1/products/99999` | Неіснуючий товар | `404` |
| 3 | `POST /api/v1/products` | Коректний товар | `201` |
| 4 | `POST /api/v1/products` | Некоректні дані (порожня назва, ціна `-1`) | `400` |
| 5 | `POST /api/v1/feedbacks` | Некоректний email | `400` |
| 6 | `POST /api/v1/orders` | Замовлення з промокодом `SALE10` | `201`, ціна зі знижкою |
| 7 | `GET /api/v1/orders/99999` | Неіснуюче замовлення | `404` |
| 8 | `GET /api/v2/products?page=1&per_page=4` | Пагінація API v2 | `200`, 4 елементи |
| 9 | `GET /api/v2/products?page=0` | Некоректна сторінка | `400` |

Після завершення сюди також додаються:

- знімок фінального звіту покриття (`docs/coverage-report.png`);
- посилання на прогін GitHub Actions;
- підсумковий рядок `N passed`.
