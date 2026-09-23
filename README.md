# Дослідження REST API та аналіз мережевих HTTP-запитів

Цей проєкт присвячений практичному дослідженню методів протоколу REST API (GET, POST, PUT, DELETE) із використанням сервісу **DummyJSON**, а також аналізу мережевої взаємодії та часових фаз HTTP-запиту за допомогою браузерних інструментів **DevTools Network**.

---

## 🛠 Використані інструменти
* **IDE / Редактор коду:** Visual Studio Code
* **REST Клієнт:** Розширення *REST Client* (Huachao Mao) для запуску `.http` запитів
* **Браузерні інструменти:** DevTools (вкладка Network)
* **API Сервіс:** [DummyJSON](https://dummyjson.com)

---

## Інструкція із запуску HTTP-запитів

1. Відкрийте проєкт у **VS Code**.
2. Встановіть розширення **REST Client**.
3. Відкрийте файл `requests.http`.
4. Натискайте кнопку **`Send Request`** над кожним блоком запиту або скористайтеся комбінацією клавіш `Ctrl + Alt + R`.
5. Результати виконання відобразяться в окремій вкладці.

---

## 1. Дослідження методів REST API (`requests.http`)

### Зміст файлу `requests.http`
```http
### 1. GET 
GET [https://dummyjson.com/products/1](https://dummyjson.com/products/1) HTTP/1.1
Accept: application/json

###

### 2. POST 
POST [https://dummyjson.com/products/add](https://dummyjson.com/products/add) HTTP/1.1
Content-Type: application/json

{
  "title": "Acer Nitro V15",
  "price": 1000
}

###

### 3. PUT
PUT [https://dummyjson.com/products/1](https://dummyjson.com/products/1) HTTP/1.1
Content-Type: application/json

{
  "title": "Acer Nitro V12",
  "price": 1000
}

###

### 4. DELETE 
DELETE [https://dummyjson.com/products/1](https://dummyjson.com/products/1) HTTP/1.1

## Аналіз структури в DevTools

У веббраузері було відкрито адресу `https://dummyjson.com/products` з активною панеллю інструментів розробника **DevTools** (вкладка **Network**). У списку мережевої активності зафіксовано запит `products` та знято детальні параметри.

---

### 1. Загальні параметри запиту 

| Параметр | Значення | Опис |
| :--- | :--- | :--- |
| **Request URL** | `https://dummyjson.com/products` | Цільова адреса запитуваного ресурсу |
| **Request Method** | `GET` | HTTP-метод для читання даних |
| **Status Code** | `200 OK` | Успішна відповідь сервера |
| **Remote Address** | `172.67.205.42:443` | IP-адреса CDN Cloudflare та захищений порт HTTPS |

---

### 2. Заголовки відповіді сервера

| Заголовок | Зафіксоване значення | Призначення |
| :--- | :--- | :--- |
| **content-type** | `application/json; charset=utf-8` | Формат переданих даних (JSON у кодуванні UTF-8) |
| **date** | `Wed, 23 Sep 2026 18:19:18 GMT` | Точний час формування відповіді сервером |
| **server** | `cloudflare` | Серверне ПЗ / захисна CDN-мережа |
| **etag** | `W/"ac3a-Q0j5X7Zb/GG4CpZwhP3POutAwN4"` | Валідатор кешу для перевірки цілісності та змін контенту |

> **Додатково зафіксовані заголовки кешування Cloudflare:**  
> * `cf-cache-status: HIT` — відповідь віддано миттєво з кешу вузла Cloudflare.  
> * `content-encoding: br` — застосовано стиснення алгоритмом Brotli.

---

### 3. Заголовки запиту клієнта 

| Заголовок | Зафіксоване значення | Призначення |
| :--- | :--- | :--- |
| **accept** | `text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8` | Пріоритети типів даних, які браузер здатний розпарсити |
| **user-agent** | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36` | Ідентифікатор клієнтського браузера та ОС |
| **accept-encoding**| `gzip, deflate, br, zstd` | Підтримувані клієнтом алгоритми стиснення контенту |

---

### 4. Аналіз часових фаз

| Фаза | Тривалість | Аналіз та опис |
| :--- | :--- | :--- |
| **DNS Lookup** | `0 ms` (кешовано) | Перетворення домену в IP-адресу не вимагало часу, оскільки адреса вже збережена в DNS-кеші. |
| **Initial connection** | `0 ms` (кешовано) | З'єднання через сокет уже було встановлене або перевикористане в сесії HTTP/2 (`Stalled` тривав лише `0.61 ms`). |
| **Waiting for server response (TTFB)** | `29.50 ms` | Час до отримання першого байта відповіді. Завдяки спрацюванню кешу Cloudflare (`cfCacheStatus — HIT`, обробка на краю `cfEdge: 5.00 ms`), затримка мінімальна. |
| **Content Download** | `0.90 ms` | Завантаження отриманого тіла JSON. Завдяки невеликому розміру та стисненню Brotli дані завантажилися менш ніж за 1 ms. |

* **Загальний час очікування й обробки (Total):** `44.13 ms`  
* **Час у черзі браузера (Queueing):** `12.77 ms`  
* **Відправка запиту (Request sent):** `0.35 ms`

---

## Дослідження HTTP-запитів за допомогою команди cURL

Нижче наведено результати виконання HTTP-запитів до тестових API (`dummyjson.com` та `httpbin.org`) з використанням консольної утиліти `curl`.

### Отримання даних з параметрами (GET)
Запит до API для отримання двох користувачів, вибираючи лише їхні імена та email-адреси:
```bash
curl.exe -X GET "https://dummyjson.com/users?limit=2&select=firstName,email"
```
**Результат:**
```json
{"users":[{"id":1,"firstName":"Emily","email":"emily.johnson@x.dummyjson.com"},{"id":2,"firstName":"Michael","email":"michael.williams@x.dummyjson.com"}],"total":208,"skip":0,"limit":2}
```

### Створення нових даних (POST)
Відправка JSON-даних для створення нового запису:
```bash
curl.exe -X POST "https://dummyjson.com/posts/add" -H "Content-Type: application/json" -d '{\"title\": \"Network diagnostics\", \"userId\": 1}'
```
**Результат:**
```json
{"id":252,"title":"Network diagnostics","userId":1}
```

### Отримання лише заголовків відповіді (HEAD)
Використання параметру `-I` для отримання HTTP-заголовків без тіла відповіді:
```bash
curl.exe -I "https://dummyjson.com/products"
```
**Результат:**
```http
HTTP/1.1 200 OK
Date: Wed, 23 Sep 2026 18:38:22 GMT
Content-Type: application/json; charset=utf-8
...
cf-cache-status: HIT
Server: cloudflare
```

### Обробка помилок клієнта (404 Not Found)
Запит до неіснуючого ресурсу:
```bash
curl.exe -i "https://httpbin.org/status/404"
```
**Результат:**
```http
HTTP/1.1 404 NOT FOUND
Date: Wed, 23 Sep 2026 18:38:30 GMT
Content-Length: 0
```

### Обробка помилок сервера (500 Internal Server Error)
Симуляція внутрішньої помилки сервера:
```bash
curl.exe -i "https://httpbin.org/status/500"
```
**Результат:**
```http
HTTP/1.1 500 INTERNAL SERVER ERROR
Date: Wed, 23 Sep 2026 18:38:32 GMT
Content-Length: 0
```

### Авторизація та робота з токенами (POST / GET)
** Логін і отримання JWT токена**
```bash
curl.exe -X POST "https://dummyjson.com/auth/login" -H "Content-Type: application/json" -d '{\"username\": \"emilys\", \"password\": \"emilyspass\"}'
```

** Доступ до захищеного ресурсу з токеном**
```bash
curl.exe -X GET "https://dummyjson.com/auth/me" -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."
```
*(Отримано детальні дані авторизованого користувача Emily).*

### Аналіз часових показників запиту
Вимірювання швидкості DNS-резолву, встановлення TCP та TLS з'єднань, а також часу отримання першого байту (TTFB):
```bash
curl.exe -s -o NUL -w "DNS Lookup: %{time_namelookup}s\nTCP Connect: %{time_connect}s\nTLS Handshake: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal Time: %{time_total}s\n" "https://dummyjson.com/products"
```
**Результат:**
```text
DNS Lookup: 0.013933s
TCP Connect: 0.036687s
TLS Handshake: 0.068590s
TTFB: 0.099560s
Total Time: 0.102496s
```
**Аналіз:** Підключення та отримання даних відбулося швидко (~102 мс). DNS-запит зайняв ~14 мс, з'єднання TCP — ~37 мс, налаштування TLS — ~69 мс, а перший байт надійшов на ~100 мс.

---

### Скриншоти виконання команд cURL

Скриншоти виконаних команд:

![Виконання curl 1](png/Знімок%20екрана%202026-09-23%20215830.png)
![Виконання curl 2](png/Знімок%20екрана%202026-09-23%20215943.png)
![Виконання curl 3](png/Знімок%20екрана%202026-09-23%20220009.png)
