# Конспект: Quality Engineering — API Testing with Postman

Курс Pluralsight, Nate Taylor, 3 модуля, ~47 мин. Сценарий курса: ты новый QA в Globomantics, тестируешь HR API (employees / departments / roles). Конспект сверен с транскриптом; блоки **«В этом репо»** — что сделано на практике сверх лекций. Английская версия с ответами для собеседования — [NOTES.en.md](NOTES.en.md).

---

## Модуль 1. Testing Isolated Requests

### Пирамида тестирования (версия курса)

```
          API tests        ← вершина: меньше всего, дороже всего
      ─────────────────
      Integration tests    логика + реальная БД
   ───────────────────────
         Unit tests        основание: много, дёшево
```

API-тесты **дороже** юнит-тестов в двух смыслах:
- **писать** — тест проходит весь путь: вызов → код → БД → ответ, а не одну функцию;
- **запускать** — выполняется весь код между клиентом и сервером, это медленнее.

Зато они дают уверенность, что все клиенты, которые ходят в один API, получают правильное поведение и данные.

> В классической пирамиде (Cohn) наверху UI/E2E, а API — посередине. В курсе UI нет, поэтому API на вершине. На собесе называй обе и объясняй логику: чем выше, тем дороже и меньше тестов.

### Анатомия запроса

Любой запрос в Postman — 5 частей: **verb**, **URL**, **headers**, **body**, **response**.

| Verb | Зачем |
|---|---|
| GET | получить |
| POST | создать |
| PATCH | частично обновить |
| DELETE | удалить |

Body почти всегда **raw**. Для POST указывают `Content-Type: application/json` — сервер должен знать, что за данные пришли (Postman ставит его сам, если выбрать raw → JSON).

### SOAP

- Тело — XML-**Envelope** с **Body**, внутри — вызываемая операция и её параметры (пример курса: `CelsiusToFahrenheit`).
- Ответ — тоже Envelope → Body → `...Response` → `...Result`.
- Обязателен заголовок `Content-Type: application/soap+xml; charset=utf-8`: без типа и кодировки сервер не разберёт запрос.
- Глагол обычно POST, всё остальное — как с REST.

### REST и запуск стенда

```bash
npm run start:dev   # :3000, первая сотрудница — Alice
npm run start:qa    # :3001, первый — Noah (код тот же, данные другие)
```

### Окружения и переменные

Проблема: один и тот же запрос нужно гонять на dev, QA, prod — менять URL руками больно.

Решение — **environment**: набор переменных со своими значениями.
- Два типичных отличия между окружениями: **host URL** и **аутентификация**.
- Создать `Development` → переменная `baseurl` = `http://localhost:3000` → **Save**.
- Environments → `⋯` → **Duplicate** → переименовать в `QA` → `:3001`.
- В URL: набрать `{{` — автодополнение предложит `baseurl` → `{{baseurl}}/employees`.
- Переключил окружение в правом верхнем углу → тот же запрос ушёл на другой сервер.
- Тип переменной: **default** или **secret** (для токенов).
- У переменной два значения: **initial** (уходит в экспорт и команде) и **current** (локальное, только у тебя).

> **В этом репо:** окружения `QA` (`:3001`) и `PROD` (`:3000`), переменная `baseUrl`. Подвох экспорта: в Newman/CI попадает только initial/shared value — current останется пустым.

---

## Модуль 2. Testing Collections of Requests

### Коллекции

Коллекция — переносимый набор запросов: можно переиспользовать, автоматизировать, шарить. Новому человеку достаточно открыть коллекцию, чтобы понять, что умеет API.

Создать: **New → Collection** или `+` у Collections → Blank collection. Добавить запрос: `⋯` у коллекции → **Add request**.

### Как организовать коллекции (практики курса)

| Паттерн | Что внутри | Зачем |
|---|---|---|
| **Endpoints** | папка на каждый эндпоинт (employee, role, department) | документация; у каждого эндпоинта есть запрос |
| **Key flows** | редкие или важные сценарии (пример: новый отдел → новая роль → сотрудник) | тестировать флоу ещё до UI и после него |
| **По типу тестов** | smoke, performance, regression | разные коллекции — разная частота запуска |

### Первый тест

**Scripts → Post-response** — выполняется после ответа сервера, здесь живут проверки.

```js
pm.test("Status code is 201", () => {
    pm.expect(pm.response.code).to.eql(201);
});
```

- `pm` — глобальный объект Postman, подключается автоматически.
- `pm.test(имя, функция)` — имя видно во вкладке **Test Results**; внутри функции — любой JS.
- `pm.expect(...)` — сама проверка; `pm.response` — ответ, `.code` — HTTP-статус.
- Негативный кейс: **Duplicate** запроса → убрать `name` из body → ждать `400`. Статус в ответе красный, а тест зелёный — так и должно быть: тест проверяет ожидание, а не «успешность» запроса.

### Collection variables и управление флоу

Задача курса — регрессия на починенный баг: **PATCH сотрудника с несуществующей ролью** должен давать 400. Ограничения: TestEmployee есть не во всех окружениях, id разные, роли разные → хардкодить нельзя.

Коллекция **Regression Tests** → папка **Update Employee With Invalid Role**:

```
1. GET   {{baseurl}}/employees?name=TestEmployee
         post-response: есть результат → set testEmployeeId
                        пусто         → unset testEmployeeId
2. POST  {{baseurl}}/employees  (создать TestEmployee)
         pre-request:   testEmployeeId уже есть → пропустить запрос
         post-response: set testEmployeeId из ответа
3. PATCH {{baseurl}}/employees/{{testEmployeeId}}  body: roleId 99
         post-response: статус 400
```

```js
// 1. post-response
const employees = pm.response.json();
if (employees.length === 0) {
    pm.collectionVariables.unset("testEmployeeId");
} else {
    pm.collectionVariables.set("testEmployeeId", employees[0].id);
}

// 2. pre-request
if (pm.collectionVariables.get("testEmployeeId")) {
    pm.execution.skipRequest();
}
```

Ключевые моменты:
- **Query-параметры** можно писать в URL (`?name=TestEmployee`) или в таблицу **Params** — синхронизируются.
- Без проверки на пустой массив скрипт падает: `TypeError: Cannot read properties of undefined (reading 'id')` — ошибки скриптов смотри в **Console** (внизу окна).
- Переменная коллекции видна во вкладке **Variables** коллекции (зелёная точка = есть значения).
- Нерезолвленная переменная в URL подсвечивается **красным**.
- Запуск всей коллекции: `⋯` → **Run** → Advanced settings → **Keep variable values** ✓ — иначе значения, выставленные в прогоне, не сохранятся.
- **Pre-request** скрипт может не только готовить данные, но и **управлять флоу** — пропускать запрос.

Курс предлагает доработать: добавить позитивный кейс (валидная роль → успех) и в pre-request брать список ролей, чтобы «несуществующая» роль гарантированно не существовала.

### Скрипты уровня коллекции

У коллекции тоже есть **Scripts** (pre-request / post-response) — выполняются **для каждого** запроса. Пример — логирование:

```js
console.log("Just executed", pm.execution.location);  // [коллекция, папка, запрос]
```

> **В этом репо:**
> - папки Employees / Departments / Roles = паттерн **Endpoints**;
> - **Employee lifecycle (chained)**: POST → GET → PATCH → DELETE → 404, id передаётся через `pm.collectionVariables.set`, уникальное имя — `Date.now()` в pre-request; цепочка за собой убирает;
> - чего нет и стоит добавить: курсовой **PATCH с несуществующей ролью**.

### Правила хорошего теста (из практики)

1. **Статуса мало** — проверяй и причину (текст ошибки): 400 приходит на любую ошибку валидации.
2. **Пришло то, что просили:** `body.id === Number(pm.collectionVariables.get("employeeId"))` — переменные всегда строки.
3. **`include.keys`, а не `have.keys`** — у части сотрудников есть `managerId`, у части нет.
4. **Массив не пустой** до `forEach`, иначе `[]` даст ложный зелёный.
5. **Граничные значения:** `"name": ""` сильнее, чем отсутствие поля.
6. **Имя теста = проверка** — в отчёте видно только имя.
7. **Известный баг** → `pm.test.skip` с ID бага: прогон зелёный, баг виден, после фикса убрать `.skip`.
8. **`eql` vs `equal`:** `eql` — по содержимому, `equal` — `===`.

| Что проверить | Как |
|---|---|
| статус | `pm.response.to.have.status(200)` или `pm.expect(pm.response.code).to.eql(200)` |
| время | `pm.expect(pm.response.responseTime).to.be.below(500)` |
| поле | `pm.expect(body.id).to.eql(2)` |
| тип | `pm.expect(body.name).to.be.a("string")` |
| поля есть | `pm.expect(obj).to.include.keys("id", "name")` |
| пусто | `pm.expect(body).to.be.empty` |
| схема | `pm.response.to.have.jsonSchema(schema)` |

---

## Модуль 3. Automating Test Runs

### Postman CLI vs Newman

Оба от Postman.

| | Postman CLI | Newman |
|---|---|---|
| Исходники | закрытые | open source |
| Результаты | отправляются в Postman автоматически (вкладка **Runs** коллекции) | локально: репортеры `cli`, `junit`, `htmlextra` |
| Логин | `postman login` с API key | не нужен |
| Коллекция | по ID из облака | JSON-файл |
| Доп. | проверка API-определений на security policies | — |
| Выбор автора курса | ✓ | пользовался раньше |

### Postman CLI по шагам

```bash
postman -v                                   # установлен?
postman login                                # вставить API key
postman collection run <collectionId>        # упадёт: нет переменных окружения
postman collection run <collectionId> --environment <envId>   # или -e
postman collection run <collectionId> --env-var "baseurl=http://localhost:3000"
```

- **API key:** аватар → Settings → **API Keys** → Generate → скопировать сразу (второй раз полностью не покажут).
- **ID коллекции / окружения:** выбрать → иконка **Info** справа → Copy.
- Полезные флаги: `--bail` (стоп на первой ошибке), `--timeout-request <ms>`, `--verbose` (запрос + ответ целиком — для дебага).

### CI/CD

- Коллекция → **Run** → **Automate runs via CLI** → готовая команда + ссылка **Configure CI/CD** → выбрать провайдера (GitHub Actions) и ОС → скопировать YAML.
- Шаги YAML: установить CLI → `postman login --with-api-key ${{ secrets.POSTMAN_API_KEY }}` → `postman collection run ... -e ...`.
- **API key никогда не в файле пайплайна** — только через secrets.
- `-i <folderId>` — запустить только папку; можно вызвать run несколько раз для разных папок.
- Тест против `localhost` в облачном CI упадёт — нужно отдельное окружение для CI.
- Типичная ошибка: забыли добавить секрет → падает шаг **login**, а не шаг тестов.

> **В этом репо** выбран Newman: коллекция и окружения лежат JSON-ом в `postman/`, CI сам поднимает API на `:3000` и `:3001` — ни аккаунта, ни секретов не нужно, проблемы «localhost в облаке» нет. Отчёты — `htmlextra` в артефактах.

### Стратегии тестирования: вершина пирамиды — сама пирамида

| Коллекция | Что внутри | Когда запускать |
|---|---|---|
| **Full regression** | все запросы с тестами | при деплое на staging/prod, по ночам — долгая |
| **Smoke** | самые частые запросы (список сотрудников, создать, обновить; без delete, ролей, отделов) | на **каждый** билд/пуш |
| **Performance** | проверки времени ответа | раз в день или в неделю |

Smoke ловит крупное сразу; что пропустил — найдёт ночная регрессия.

---

## Вопросы для собеседования

- Где API-тесты в пирамиде и почему они дороже юнитов
- Из чего состоит запрос; чем SOAP отличается от REST в Postman
- Environment vs collection variables; initial vs current value
- Pre-request vs post-response; как скрипт может пропустить запрос
- Как проверить ответ, кроме статуса
- Как сделать тест, не зависящий от данных окружения
- Postman CLI vs Newman; как подключить к CI, где хранить API key
- Smoke vs regression vs performance — что и когда запускать
- Что делать с известным багом в автотестах

Ответы — в [NOTES.en.md](NOTES.en.md#interview-answers).
