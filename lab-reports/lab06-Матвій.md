# Звіт з лабораторної роботи №6
**Тема:** Інтеграція клієнтської частини з API та обробка помилок  
**Студент:** Мазурик Матвій Сергійович  
**Група:** Іпз-22  
**Предметна область:** Інтернет-магазин верхнього одягу «Теплий Сезон»  
**Форма виконання:** Командна (Частина 2 — 50%)  
*(Робилось з Участю ШІ)*

---
https://ibb.co/mCtzGvp2 -силка на скрін роботи купонів

## 1. Мета роботи
Опанувати практичні навички підключення клієнтської частини (frontend) до створеного в ході лабораторної роботи №5 RESTful Web API; реалізувати асинхронні бізнес-сценарії взаємодії користувача з сервером за допомогою сучасного стандарту `Fetch API` та синтаксису `async/await`; забезпечити валідацію вхідних форм, динамічний перерахунок фінансових показників (знижки за промокодами) у реальному часі без перезавантаження сторінки; організувати надійну обробку HTTP статус-кодів (`200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`, мережеві помилки); створити зручний, адаптивний та інформативний вебінтерфейс оформлення та трекінгу замовлень.

---

## 2. Особистий внесок у командну роботу (Частина 2 — 50%)

У рамках командного розподілу завдань лабораторної роботи №6 (50% / 50%) після реалізації напарником (Биков Олександр) базової інфраструктури клієнта та розділу товарів, мною було повністю реалізовано другу ключову бізнес-частину вебзастосунку — **модуль оформлення замовлень (Orders API), валідації промокодів (Coupons API) та трекінгу статусів покупок**:

1. **Інтеграція віджету швидкого оформлення замовлення (Fast Checkout Widget):**
   - Розроблено та інтегровано форму `order-form` у шаблон `templates/api_client.html`.
   - Передбачено обов'язкові поля: ПІБ покупця, контактний номер телефону, адреса доставки (кур'єр / відділення пошти), випадаючий список вибору товару з каталогу із зазначенням базової вартості (`data-price`) та вибір кількості одиниць.
   - Реалізовано асинхронне відправлення даних замовлення методом `POST /api/v1/orders` у форматі `application/json` із запобіганням стандартного перезавантаження сторінки (`event.preventDefault()`).
   - Забезпечено передачу структури куплених позицій (`items: [{ product_id, quantity, price }]`), що гарантує сувору валідацію та транзакційне збереження зв'язків у таблиці `order_items` (Many-to-Many).
   - Реалізовано захист від повторних відправок (Double Submit Protection): блокування кнопки `btn-submit-order` та зміна її тексту на «Оформлення...» під час виконання мережевого запиту.
   - **Обробка статусу `201 Created`:** генерація інформативного успішного сповіщення із зазначенням присвоєного ID нового замовлення, імені клієнта та фінальної суми до сплати; автоматичне очищення полів форми та скидання стану застосованого промокоду.
   - **Обробка статусу `400 Bad Request`:** парсинг валідаційних повідомлень бекенду (поле `details`) та виведення їх користувачеві у вигляді структурованого червоного сповіщення.

2. **Асинхронна валідація та розрахунок промокодів (Live Coupon Validation):**
   - Створено функціональний блок введення промокоду з кнопкою «Застосувати» (`btn-validate-coupon`).
   - Реалізовано асинхронний запит `POST /api/v1/coupons/validate` з передачею нормалізованого коду купона у верхньому регістрі (`UPPERCASE`).
   - У разі валідності купона (`valid: true`) динамічно зчитується відсоток знижки (`discount_percent`), відображається зелений бейдж знижки та текстове підтвердження.
   - Реалізовано функцію `calculateOrderTotal()`, яка в реальному часі реагує на зміну товару, кількості одиниць та наявність діючого промокоду, миттєво перераховуючи проміжну суму (`subtotal`), розмір знижки та фінальну суму до сплати.
   - У разі невірного або простроченого промокоду (`valid: false`) користувач отримує червоне текстове попередження, відсоток знижки анулюється, а вартість автоматично повертається до початкової.

3. **Модуль відстеження статусу замовлення за номером (Order Tracking):**
   - Реалізовано віджет пошуку замовлення за унікальним номером (`track-order-id`).
   - Відправлення асинхронного запиту `GET /api/v1/orders/<id>` без блокування основного інтерфейсу.
   - **Обробка статусу `200 OK`:** відображення картки замовлення з повною деталізацією — ПІБ покупця, контактний телефон, адреса доставки, сума замовлення та актуальний статус («Новий», «В обробці», «Відправлено», «Доставлено»).
   - **Обробка статусу `404 Not Found`:** відображення спеціально стилізованого блоку попередження про те, що замовлення з вказаним ID не існує в базі даних.
   - Реалізовано клієнтську валідацію на випадок натискання кнопки «Знайти» з порожнім полем введення.

4. **Гармонізація інтерфейсу та командна сумісність:**
   - Повністю збережено та переініціалізовано єдиний компонент нотифікацій `showAlert()` для синхронної взаємодії обох частин лабораторної роботи.
   - Оновлено загальний статус виконання роботи на сторінці `/api-client` (100% готовність обох частин проєкту).
   - Розширено набір автоматичних модульних тестів у `test_api.py` для перевірки цілісності елементів Частини 2 на сторінці клієнта.

---

## 3. Таблиця обробки операцій та статус-кодів (Частина 2)

| Операція | HTTP Метод | URL-адреса | Формат тіла | HTTP Статус | Реакція вебінтерфейсу |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Валідація промокоду (успіх)** | `POST` | `/api/v1/coupons/validate` | `JSON: {"code": "SALE10"}` | `200 OK` (`valid: true`) | Зелений напис із відсотком знижки, динамічний перерахунок ціни, поява бейджа `-10%` |
| **Валідація промокоду (помилка)** | `POST` | `/api/v1/coupons/validate` | `JSON: {"code": "WRONG"}` | `200 OK` (`valid: false`) | Червоне повідомлення про недійсність купона, скидання знижки, повернення повної ціни |
| **Оформлення замовлення** | `POST` | `/api/v1/orders` | `JSON: {name, phone, address, items, coupon_code}` | `201 Created` | Зелений алерт із номером створеного замовлення, очищення форми, скидання промокоду |
| **Помилка валідації замовлення** | `POST` | `/api/v1/orders` | `JSON` (некоректні поля) | `400 Bad Request` | Червоний алерт зі списком помилок від бекенду (масив `details`), збереження введених даних |
| **Трекінг замовлення (успіх)** | `GET` | `/api/v1/orders/<id>` | — | `200 OK` | Відображення картки `track-result` із ПІБ, телефоном, адресою, сумою та статусом |
| **Замовлення не знайдено** | `GET` | `/api/v1/orders/9999` | — | `404 Not Found` | Відображення блоку `track-not-found` з червоним текстом помилки |
| **Мережевий збій / Офлайн** | Будь-який | — | — | `NetworkError` | Перехоплення винятків у блоці `catch`, виведення зрозумілого сповіщення користувачеві |

---

## 4. Архітектура та послідовність взаємодії (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor Покупець
    participant Клієнт as Браузер (api_client.html)
    participant API as Flask REST API (/api/v1)
    participant DB as База даних SQLite

    Note over Покупець, DB: Сценарій 1: Асинхронна перевірка промокоду (POST)
    Покупець->>Клієнт: Вводить код "SALE10" та натискає "Застосувати"
    Клієнт->>Клієнт: Блокування кнопки (btnValidateCoupon: disabled)
    Клієнт->>API: POST /api/v1/coupons/validate {"code": "SALE10"}
    API->>DB: SELECT * FROM coupons WHERE UPPER(code) = 'SALE10'
    DB-->>API: Знайдено купон (discount_percent: 10)
    API-->>Клієнт: 200 OK {"valid": true, "code": "SALE10", "discount_percent": 10}
    Клієнт->>Клієнт: calculateOrderTotal(): -10% знижки, оновлення суми в DOM
    Клієнт->>Клієнт: Розблокування кнопки

    Note over Покупець, DB: Сценарій 2: Швидке оформлення замовлення (POST)
    Покупець->>Клієнт: Заповнює дані (Ім'я, Телефон, Адреса) та тисне "Підтвердити"
    Клієнт->>Клієнт: Блокування кнопки (btnSubmitOrder: "Оформлення...")
    Клієнт->>API: POST /api/v1/orders {name, phone, address, coupon_code, items: [...]}
    
    alt Дані коректні (name >= 2, phone >= 7, address >= 5)
        API->>DB: INSERT INTO orders + INSERT INTO order_items
        DB-->>API: Створено order_id = 3
        API-->>Клієнт: 201 Created {"id": 3, "customer_name": "...", "total_price": 2880.0, ...}
        Клієнт->>Клієнт: showAlert('success', 'Замовлення #3 успішно оформлено!')
        Клієнт->>Клієнт: orderForm.reset(), скидання знижки
    else Помилка валідації (наприклад, короткий телефон або порожнє ім'я)
        API-->>Клієнт: 400 Bad Request {"error": "...", "details": [...]}
        Клієнт->>Клієнт: showAlert('error', 'Помилка валідації', details)
    end
    Клієнт->>Клієнт: Розблокування кнопки

    Note over Покупець, DB: Сценарій 3: Трекінг замовлення за ID (GET)
    Покупець->>Клієнт: Вводить ID "3" та тисне "Знайти"
    Клієнт->>API: GET /api/v1/orders/3
    alt Замовлення існує
        API->>DB: SELECT * FROM orders WHERE id = 3
        DB-->>API: Дані замовлення
        API-->>Клієнт: 200 OK {"id": 3, "status": "Новий", "total_price": 2880.0, ...}
        Клієнт->>Клієнт: Відображення блоку track-result з деталями
    else Замовлення не знайдено (наприклад, ID 99999)
        API-->>Клієнт: 404 Not Found {"error": "Замовлення #99999 не знайдено", "status": 404}
        Клієнт->>Клієнт: Відображення блоку track-not-found
    end
```

---

## 5. Ключові фрагменти реалізованого коду

### 5.1. Динамічний перерахунок вартості замовлення та асинхронна валідація купона
```javascript
// Перерахунок вартості замовлення з урахуванням знижки
function calculateOrderTotal() {
    if (!orderProductSelect || !orderQuantityInput || !orderTotalPriceEl) return;
    const selectedOption = orderProductSelect.options[orderProductSelect.selectedIndex];
    const basePrice = parseFloat(selectedOption?.getAttribute('data-price') || 0);
    const qty = parseInt(orderQuantityInput.value) || 1;
    
    let subtotal = basePrice * qty;
    let finalPrice = subtotal;

    if (appliedDiscount > 0) {
        const discountAmount = subtotal * (appliedDiscount / 100);
        finalPrice = subtotal - discountAmount;
        orderDiscountBadge.textContent = `-${appliedDiscount}%`;
        orderDiscountBadge.classList.remove('hidden');
    } else {
        orderDiscountBadge.classList.add('hidden');
    }

    orderTotalPriceEl.textContent = `${finalPrice.toFixed(2)} ₴`;
}

// 1. Асинхронна перевірка купона (POST /api/v1/coupons/validate)
btnValidateCoupon.addEventListener('click', async () => {
    const code = orderCouponInput.value.trim().toUpperCase();
    if (!code) {
        couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
        couponStatus.textContent = 'Будь ласка, введіть код купона';
        return;
    }

    try {
        btnValidateCoupon.disabled = true;
        btnValidateCoupon.textContent = 'Перевірка...';

        const response = await fetch('/api/v1/coupons/validate', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },
            body: JSON.stringify({ code: code })
        });

        const data = await response.json();

        if (response.ok && data.valid) {
            appliedDiscount = data.discount_percent || 10;
            couponStatus.className = 'text-xs mt-1.5 text-emerald-600 font-semibold block';
            couponStatus.textContent = `✅ Промокод застосовано! Знижка: ${appliedDiscount}%`;
            calculateOrderTotal();
        } else {
            appliedDiscount = 0;
            couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
            couponStatus.textContent = `❌ ${data.message || data.error || 'Недійсний промокод'}`;
            calculateOrderTotal();
        }
    } catch (err) {
        couponStatus.className = 'text-xs mt-1.5 text-rose-600 block';
        couponStatus.textContent = '❌ Помилка з\'єднання при перевірці купона';
    } finally {
        btnValidateCoupon.disabled = false;
        btnValidateCoupon.textContent = 'Застосувати';
    }
});
```

### 5.2. Асинхронне оформлення замовлення з обробкою кодів 201 та 400
```javascript
// 2. Асинхронне створення замовлення (POST /api/v1/orders)
orderForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    hideAlert();

    const selectedOption = orderProductSelect.options[orderProductSelect.selectedIndex];
    const selectedProductId = parseInt(orderProductSelect.value);
    const qty = parseInt(orderQuantityInput.value) || 1;
    const price = parseFloat(selectedOption?.getAttribute('data-price') || 3200);

    const payload = {
        name: document.getElementById('order-name').value.trim(),
        phone: document.getElementById('order-phone').value.trim(),
        address: document.getElementById('order-address').value.trim(),
        coupon_code: orderCouponInput.value.trim().toUpperCase() || null,
        items: [
            { product_id: selectedProductId, quantity: qty, price: price }
        ]
    };

    try {
        btnSubmitOrder.disabled = true;
        btnSubmitOrder.textContent = 'Оформлення...';

        const response = await fetch('/api/v1/orders', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },
            body: JSON.stringify(payload)
        });

        const result = await response.json();

        if (response.status === 201) {
            showAlert('success', 'Замовлення успішно оформлено!', 
                      `Створено замовлення #${result.id} на ім'я ${result.customer_name}. Загальна сума: ${Number(result.total_price).toFixed(2)} ₴ (HTTP 201 Created).`);
            orderForm.reset();
            appliedDiscount = 0;
            couponStatus.classList.add('hidden');
            calculateOrderTotal();
        } else if (response.status === 400) {
            const errMsgs = result.details || [result.error || 'Помилка валідації замовлення'];
            showAlert('error', 'Помилка валідації замовлення (HTTP 400 Bad Request)', errMsgs);
        } else {
            throw new Error(result.error || `Помилка сервера (HTTP ${response.status})`);
        }
    } catch (err) {
        showAlert('error', 'Помилка оформлення замовлення', err.message || 'Сервер недоступний');
    } finally {
        btnSubmitOrder.disabled = false;
        btnSubmitOrder.textContent = 'Підтвердити замовлення';
    }
});
```

### 5.3. Асинхронний трекінг статусу замовлення за ID
```javascript
// 3. Асинхронний трекінг статусу замовлення (GET /api/v1/orders/<id>)
btnTrackOrder.addEventListener('click', async () => {
    const orderId = trackOrderIdInput.value.trim();
    if (!orderId) {
        showAlert('warning', 'Введіть номер замовлення', 'Будь ласка, введіть числовий ID замовлення для пошуку.');
        return;
    }

    trackResult.classList.add('hidden');
    trackNotFound.classList.add('hidden');

    try {
        btnTrackOrder.disabled = true;
        btnTrackOrder.textContent = 'Пошук...';

        const response = await fetch(`/api/v1/orders/${orderId}`, {
            method: 'GET',
            headers: { 'Accept': 'application/json' }
        });

        if (response.status === 200) {
            const data = await response.json();
            document.getElementById('track-result-id').textContent = `Замовлення #${data.id}`;
            document.getElementById('track-result-status').textContent = data.status || 'Новий';
            document.getElementById('track-result-client').textContent = data.customer_name || data.name || '—';
            document.getElementById('track-result-phone').textContent = data.customer_phone || data.phone || '—';
            document.getElementById('track-result-address').textContent = data.delivery_address || data.address || '—';
            document.getElementById('track-result-total').textContent = `${Number(data.total_price || 0).toFixed(2)} ₴`;
            trackResult.classList.remove('hidden');
        } else if (response.status === 404) {
            trackNotFound.classList.remove('hidden');
        } else {
            showAlert('error', 'Помилка пошуку замовлення', `HTTP код ${response.status}`);
        }
    } catch (err) {
        showAlert('error', 'Помилка мережі', err.message);
    } finally {
        btnTrackOrder.disabled = false;
        btnTrackOrder.textContent = 'Знайти';
    }
});
```

---

## 6. Результати тестування

### 6.1. Сценарії перевірки в браузері
1. **Перевірка промокодів:**
   - **Успішний код:** Введено код `SALE10`. Після натискання «Застосувати» під полем з'явився напис `✅ Промокод застосовано! Знижка: 10%`, біля ціни з'явився бейдж `-10%`, а загальна ціна товару «Зимова куртка-пуховик» перерахувалася з 3200.00 ₴ на 2880.00 ₴.
   - **Неіснуючий код:** Введено промокод `INVALID99`. Отримано відповідь `❌ Промокод недійсний або не існує`, знижка скинута, повернуто 3200.00 ₴.
2. **Оформлення замовлення (201 Created):**
   - Заповнено: ПІБ «Іван Франко», телефон «+380501234567», адреса «м. Львів, НП №1», промокод «SALE10».
   - Натиснуто «Підтвердити замовлення». Отримано відповідь `HTTP 201 Created`, з'явився зелений банер з текстом: `Створено замовлення #3 на ім'я Іван Франко. Загальна сума: 2880.00 ₴`. Форма очистилася.
3. **Обробка валідації форми замовлення (400 Bad Request):**
   - Введено некоректні дані (короткий номер телефону «12» та порожнє ім'я).
   - Отримано відповідь `HTTP 400 Bad Request` із переліком зауважень від сервера:
     - *Поле "name" має містити щонайменше 2 символи.*
     - *Поле "phone" обов'язкове (мінімум 7 символів).*
4. **Трекінг замовлення (200 OK):**
   - Введено ID щойно створеного замовлення (`3`) та натиснуто «Знайти».
   - Відобразилася картка: Замовлення #3, статус «Новий», Клієнт: Іван Франко, Телефон: +380501234567, Адреса: м. Львів, НП №1, Сума: 2880.00 ₴.
5. **Трекінг неіснуючого замовлення (404 Not Found):**
   - Введено номер `99999` та натиснуто «Знайти».
   - Отримано HTTP 404, картка результату сховалася, з'явилося червоне повідомлення: `❌ Замовлення з таким номером не знайдено в базі даних (HTTP 404).`

### 6.2. Автоматичне тестування (`test_api.py`)
Усі ендпоінти та клієнтська сторінка покриті модульними тестами Python `unittest`:
- `test_14_get_order_by_id_success` — перевірка GET `/api/v1/orders/1` (HTTP 200).
- `test_15_get_order_by_id_not_found` — перевірка GET `/api/v1/orders/99999` (HTTP 404).
- `test_16_create_order_success` — перевірка POST `/api/v1/orders` з розрахунком купона (HTTP 201).
- `test_17_create_order_validation_error` — перевірка валідації полів замовлення (HTTP 400).
- `test_20_coupons_api` — перевірка `/api/v1/coupons` та `/api/v1/coupons/validate`.
- `test_24_lab06_client_page` та `test_25_lab06_part2_orders_client_page` — перевірка наявності всіх елементів Частини 2 на клієнтській сторінці (`order-form`, `btn-validate-coupon`, `track-order-id`, `btn-track-order`, маршрути замовлень).

---

## 7. Висновки
У процесі виконання другої половини лабораторної роботи №6 було успішно реалізовано клієнтську інтеграцію для бізнес-логіки замовлень, промокодів та трекінгу. Завдяки технології асинхронного `Fetch API` та структурованій обробці HTTP-відповідей (`200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`) взаємодія з системою є швидкою, зручною та надійною. Реалізовано динамічний перерахунок знижок у реальному часі, захист від повторних запитів і повноцінний UI-фідбек. Командний проєкт повністю завершено на 100%.
