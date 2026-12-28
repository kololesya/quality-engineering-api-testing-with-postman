# Конспект: Quality Engineering — API Testing with Postman

Курс Pluralsight, Nate Taylor, 3 модуля, ~47 мин. Конспект собран по практике в этом репо; английская версия с готовыми ответами для собеседования — [NOTES.en.md](NOTES.en.md).

---

## Модуль 1. Testing Isolated Requests

### Где API-тесты в пирамиде тестирования

```
        UI / E2E        мало, медленные, хрупкие
      ─────────────
     API / интеграция   ← здесь: быстрые, стабильные, проверяют бизнес-логику
   ───────────────────
        Unit            много, самые быстрые
```

API-тест не зависит от вёрстки и браузера, выполняется за миллисекунды (вся коллекция здесь — ~0.3 с) и проверяет то же, что UI, только без UI.

### Запрос и скрипт — разные вещи

| | Запрос | Скрипт |
|---|---|---|
| Что это | метод + URL + headers + body | JavaScript во вкладке **Scripts** |
| Аналог в REST Assured | `given()...when().post()` | `then().statusCode(...)` |
| Без него | нечего проверять | проверяет человек глазами = ручное тестирование |

Запрос без скрипта в Runner/Newman считается «выполненным» даже на 500. Только assertions превращают его в автотест.

### Два вида скриптов

| Вкладка | Когда | Для чего |
|---|---|---|
| **Before request** (pre-request) | до отправки | подготовка данных: уникальное имя, токен, дата |
| **After response** (post-response, раньше «Tests») | после ответа | проверки, сохранение данных из ответа в переменные |

Типичная ошибка: проверки в Before request — там `pm.response` ещё нет.

### Синтаксис

```js
pm.test("Status code is 400", () => {           // имя = утверждение, видно в отчёте
    pm.response.to.have.status(400);            // встроенная проверка Postman
});

pm.test("Empty name is rejected", () => {
    const body = pm.response.json();            // текст ответа → JS-объект
    pm.expect(body.error).to.eql("Name is required");   // Chai BDD
});
```

| Что проверить | Как |
|---|---|
| статус | `pm.response.to.have.status(200)` |
| время | `pm.expect(pm.response.responseTime).to.be.below(500)` |
| поле равно | `pm.expect(body.id).to.eql(2)` |
| тип | `pm.expect(body.name).to.be.a("string")` |
| поля есть | `pm.expect(obj).to.include.keys("id", "name")` |
| пусто | `pm.expect(body).to.be.empty` |
| схема | `pm.response.to.have.jsonSchema(schema)` |
| сырой текст | `pm.response.text()` |

### Правила хорошего теста

1. **Статуса мало.** 400 приходит на любую ошибку валидации — проверяй и *причину* (текст ошибки), иначе сломанная проверка имени спрячется за ошибкой роли.
2. **Проверяй, что пришло то, что просили.** `GET /employees/2` с ответом про сотрудника 1 пройдёт тесты «есть поля» и «200». Нужен тест `body.id === requestedId`.
3. **Не хардкодь то, что лежит в переменной.** `Number(pm.collectionVariables.get("employeeId"))` — переменные всегда строки, в ответе число; `to.eql` строгий.
4. **`include.keys`, а не `have.keys`.** `have.keys` требует *точный* набор — упадёт на сотруднике с необязательным `managerId`.
5. **Сначала проверь, что массив не пустой**, потом `forEach` — иначе на `[]` ноль проверок и ложный зелёный.
6. **Граничные значения.** `"name": ""` сильнее, чем отсутствие поля: проверяет и `undefined`, и пустую строку.
7. **Имя теста совпадает с проверкой.** В отчёте видно только имя.
8. **`eql` vs `equal`**: `eql` — по содержимому, `equal` — `===` (на объектах упадёт).

### Известный баг ≠ красный прогон

```js
// BUG-1: non-existent managerId → 500 instead of 400
pm.test.skip("Non-existent manager is rejected with 400", () => { ... });
```

Тест написан, баг задокументирован, CI зелёный, в отчёте — *skipped*. После фикса убираешь `.skip` — это регрессионный тест.

### Переменные и окружения

Области видимости (от слабой к сильной): **global → collection → environment → data (CSV/JSON) → local**. При совпадении имён побеждает более сильная.

| Где | Пример здесь |
|---|---|
| Environment | `baseUrl`: QA = `:3001`, PROD = `:3000` — одна коллекция, разные стенды |
| Collection | `employeeId = 2`, `nonExistEmployeeId = 9999` |

**Подвох экспорта:** экспортируется только *initial / shared value*. Локальное *current value* остаётся у тебя → в Newman/CI переменная пустая.

Данные в QA и PROD разные (сотрудник 1 — Noah / Alice), поэтому проверяем структуру и правила, а не конкретные имена.

---

## Модуль 2. Testing Collections of Requests

### Коллекция и Runner

Коллекция = папки + запросы, выполняются **по порядку**. Collection Runner (или Newman) гонит все запросы и собирает результат: сколько assertions прошло/упало/пропущено.

### Цепочки (chaining)

Запросы обмениваются данными через переменные:

```js
// Before request — уникальные данные, повторные прогоны не конфликтуют
pm.collectionVariables.set("uniqueName", `Test Employee ${Date.now()}`);

// After response «Create employee» — передать id дальше
pm.collectionVariables.set("createdEmployeeId", pm.response.json().id);
```

Следующие запросы используют `{{createdEmployeeId}}` в URL.

### CRUD lifecycle

```
POST   /employees            → 201, имя совпадает     ← сохранили id
GET    /employees/{id}       → 200, тот же сотрудник
PATCH  /employees/{id}       → 200, роль изменилась, имя нет
DELETE /employees/{id}       → 200
GET    /employees/{id}       → 404                    ← проверка, что удалилось
```

Тест **сам за собой убирает** — база после прогона такая же, как до. Это делает тесты повторяемыми (idempotent).

### Изоляция vs цепочка

| | Изолированные (модуль 1) | Цепочка (модуль 2) |
|---|---|---|
| Порядок | не важен | важен |
| Падение одного | не влияет на другие | ломает следующие |
| Данные | заранее в базе (seed) | создаются тестом |
| Плюс | стабильно, легко дебажить | проверяет реальный сценарий пользователя |

---

## Модуль 3. Automating Test Runs

### Newman vs Postman CLI

| | Newman | Postman CLI |
|---|---|---|
| Ставится | `npm i newman` | скрипт с сайта Postman |
| Коллекция | JSON-файл из репо | из облака по ID (+ API key) |
| Отчёты | репортеры: `cli`, `junit`, `htmlextra` | результаты в Postman cloud |
| Здесь | ✓ — без аккаунта и секретов | так сделано в репо автора |

```bash
newman run postman/org-api.postman_collection.json \
  -e postman/qa.postman_environment.json \
  -r cli,htmlextra --reporter-htmlextra-export reports/qa-report.html
```

Exit code ≠ 0 при упавшем assertion → CI-джоба красная.

### CI (GitHub Actions)

1. `npm ci`
2. поднять API (`node index.js env:qa &`) и дождаться, пока ответит
3. `npm run test:api:qa`, `npm run test:api:prod` (второй с `if: always()` — бежит, даже если первый упал)
4. `upload-artifact` с HTML-отчётами (`if: always()` — отчёт нужен именно когда упало)

### Окружения в CI и прод

Мутирующие тесты (POST/PATCH/DELETE) на настоящий прод не запускают: на проде — только read-only smoke (GET + статусы). Здесь «PROD» — локальный стенд на `:3000`, поэтому полный прогон безопасен.

---

## Что спросят на собеседовании (кратко)

- Чем API-тест лучше UI-теста и где он в пирамиде
- Запрос vs скрипт, pre-request vs post-response
- Как проверить, что ответ правильный, кроме статуса
- Области видимости переменных, initial vs current
- Как запустить Postman-тесты в CI (Newman), что с секретами
- Как передать данные между запросами
- Что делать с известным багом в автотестах
- Как сделать тесты повторяемыми

Ответы на английском — в [NOTES.en.md](NOTES.en.md#interview-answers).
