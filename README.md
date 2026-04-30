# Лабораторная работа: Веб-сервер и веб-технологии


**Курс:** Операционные системы и приложения  
**Модуль:** 16. NP4  Веб-сервер / Веб-технологии  
**Среда:** Ubuntu Server 24.04 LTS (Oracle VirtualBox)  
**Сеть:** Host-Only Adapter + NAT 10.x.x.x  
**Подключение:** SSH из Windows / Linux VM  

---

## Оглавление

- [Фаза 1. Подготовка и проверка готовности](#фаза-1-подготовка-и-проверка-готовности)
- [Фаза 2. Финальная проверка и аттестация](#фаза-2-финальная-проверка-и-аттестация)
- [Задание 1. Nginx, HTTP/HTTPS и статические сайты](#задание-1-nginx-httphttps-и-статические-сайты)
- [Задание 2. Веб-сервер на Python (сокеты)](#задание-2-веб-сервер-на-python-сокеты)
- [Задание 3. Улучшенный Python-сервер](#задание-3-улучшенный-python-сервер)
- [Задание 4. Flask и обратный прокси Nginx](#задание-4-flask-и-обратный-прокси-nginx)
- [Задание 5. Веб-скрапинг](#задание-5-веб-скрапинг)
- [Задание 6. Оформление результатов скрапинга](#задание-6-оформление-результатов-скрапинга)
- [Задание 7. Панели управления VPS](#задание-7-панели-управления-vps)
- [Задание 8. Финальная сборка](#задание-8-финальная-сборка)
- [Архитектура системы](#архитектура-системы)
- [Устранение неполадок](#устранение-неполадок)
- [Чеклист скриншотов](#чеклист-скриншотов)
- [Вопросы для защиты](#вопросы-для-защиты)
- [Полезные ссылки](#полезные-ссылки)

---

## Архитектура системы

```mermaid
graph LR
    subgraph Клиент
        B[Браузер / curl]
    end

    subgraph Ubuntu_Server
        subgraph Nginx_Блок
            N[Nginx<br/>Порты 80, 443]
            VH1[site1.local<br/>HTTPS]
            VH2[site2.local<br/>HTTP]
            VH3[flask.local<br/>Reverse Proxy]
        end

        subgraph Файловая_система
            D1[/var/www/site1.local/]
            D2[/var/www/site2.local/]
        end

        subgraph Python_Приложения
            F[Flask<br/>127.0.0.1:5000]
            S1[Socket Server<br/>0.0.0.0:8080]
            S2[Threaded Server<br/>0.0.0.0:8081]
            R[Report Server<br/>0.0.0.0:8888]
        end
    end

    B -->|HTTP/HTTPS| N
    N --> VH1 --> D1
    N --> VH2 --> D2
    N --> VH3 --> F
    B -->|HTTP| S1
    B -->|HTTP| S2
    B -->|HTTP| R

    style N fill:#e8f5e9,stroke:#2e7d32
    style F fill:#fff3e0,stroke:#ef6c00
    style S1 fill:#e3f2fd,stroke:#1565c0
    style S2 fill:#e3f2fd,stroke:#1565c0
    style R fill:#f3e5f5,stroke:#6a1b9a
```
---
## Фаза 1. Подготовка и проверка готовности

> **Цель фазы:** убедиться, что рабочее окружение готово, а студент понимает базовые концепции. Не начинайте лабораторную, пока не выполните все пункты.

### 1.1. Технические требования

| Параметр | Требование |
|----------|------------|
| ОС | Ubuntu Server 24.04 LTS (чистая или после семинаров 1–4) |
| Сеть | Доступен SSH-сервер; известен IP-адрес VM (`ip a`) |
| Права | Пользователь в группе `sudo` |
| Диск | Минимум 2 ГБ свободного места (`df -h`) |
| RAM | Минимум 1 ГБ (`free -h`) |

### 1.2. Предварительные проверки системы

Выполните команды и зафиксируйте результат:

```bash
# Проверка версии системы
lsb_release -a

# Проверка сетевых интерфейсов
ip a | grep inet

# Проверка SSH
sudo systemctl status ssh --no-pager

# Проверка доступа к интернету
ping -c 3 8.8.8.8

# Проверка свободного места
df -h /

# Проверка прав sudo
sudo whoami
```

**Если хотя бы один пункт не сработал**  устраните проблему до начала работы.

### 1.3. Самопроверка знаний (entry quiz)

Ответьте себе на вопросы. Если ответ не ясен  перечитайте материалы семинаров 1–4.

| # | Вопрос | Правильный ответ (проверьте себя) |
|---|--------|-----------------------------------|
| 1 | Чем отличается TCP от UDP? | TCP  надёжный, с установлением соединения; UDP  быстрый, без гарантии доставки |
| 2 | Зачем нужен порт 22? | Протокол SSH (безопасное удалённое управление) |
| 3 | Что делает команда `sudo`? | Выполняет команду с правами суперпользователя (root) |
| 4 | Как посмотреть IP-адрес? | `ip a`, `hostname -I` |
| 5 | Что такое символическая ссылка (`ln -s`)? | Указатель на файл/каталог в другом месте |

### 1.4. Подготовка рабочего каталога

```bash
mkdir -p ~/lab16/{python-server,flask-app,scraping,reports}
cd ~/lab16
ls -la
```

Ожидаемая структура:

```
/home/student/lab16/
├── python-server/
├── flask-app/
├── scraping/
└── reports/
```

### 1.5. Обновление системы

```bash
sudo apt update
sudo apt upgrade -y
```

**Фаза 1 считается пройденной, когда:**
- [ ] Система обновлена
- [ ] IP-адрес VM известен и доступен по SSH
- [ ] Рабочие каталоги созданы
- [ ] Все 5 вопросов самопроверки понятны

---

## Задание 1. Nginx, HTTP/HTTPS и статические сайты

### 1.1. Теоретическая база

**HTTP/1.1 (HyperText Transfer Protocol)**  протокол прикладного уровня модели TCP/IP. Работает по схеме запрос–ответ: клиент (браузер) отправляет текстовый запрос, сервер возвращает ответ со статусом и телом. Порт по умолчанию: **80**. Данные передаются в открытом виде, что делает протокол уязвимым для перехвата.

**HTTPS (HTTP over TLS)**  защищённая версия HTTP, где канал шифруется протоколом **TLS 1.2/1.3** (преемник SSL). Порт по умолчанию: **443**. Обеспечивает:
- **Конфиденциальность**  данные нельзя прочитать при перехвате.
- **Целостность**  данные не могут быть изменены в пути.
- **Аутентификация**  клиент проверяет подлинность сервера по сертификату.

> **Самоподписанный сертификат** не подтверждается глобальным центром сертификации (CA), поэтому браузер выдаёт предупреждение. Для учебных целей это нормально. В production используют Let's Encrypt или коммерческий CA.

**HTML** (HyperText Markup Language)  язык разметки гипертекста. Описывает структуру документа (заголовки, абзацы, таблицы, формы).

**CSS** (Cascading Style Sheets)  язык описания внешнего вида. Отвечает за цвета, шрифты, отступы, адаптивную вёрстку.

**JavaScript**  язык сценариев, исполняемый в браузере. Добавляет интерактивность (обработка событий, динамическая подгрузка данных, валидация форм).

**Как работает веб-сервер:**
1. Браузер открывает TCP-соединение с сервером (порт 80 или 443).
2. Отправляет HTTP-запрос: метод (`GET`, `POST`), путь (`/`), заголовки (`Host`, `User-Agent`).
3. Сервер анализирует запрос, находит соответствующий виртуальный хост и файл.
4. Формирует HTTP-ответ: строка статуса (`HTTP/1.1 200 OK`), заголовки (`Content-Type`, `Content-Length`), тело (HTML/JSON/изображение).
5. Браузер получает ответ, закрывает соединение (при HTTP/1.1) и отрисовывает страницу.

### 1.2. Установка и проверка Nginx

```bash
# Проверяем, установлен ли Nginx
nginx -v

# Если не установлен:
sudo apt update
sudo apt install nginx -y

# Запускаем и включаем автозагрузку
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx --no-pager
```

Проверьте доступность. На хост-машине (Windows/Linux) откройте браузер:

```
http://192.168.56.101
```

Узнать IP можно командой:

```bash
ip -4 addr show | grep inet
```

Вы должны увидеть страницу **«Welcome to nginx!»**.

### 1.3. Создание двух статических сайтов

Создайте каталоги и установите права:

```bash
sudo mkdir -p /var/www/site1.local/html
sudo mkdir -p /var/www/site2.local/html
sudo chown -R $USER:$USER /var/www/site1.local/html
sudo chown -R $USER:$USER /var/www/site2.local/html
```

#### Сайт 1: site1.local

```bash
nano /var/www/site1.local/html/index.html
```

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Site 1  Nginx + HTTPS</title>
    <style>
        :root { --primary: #2c3e50; --accent: #3498db; --danger: #e74c3c; }
        * { box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: #333;
            max-width: 800px;
            margin: 40px auto;
            padding: 20px;
            line-height: 1.6;
            min-height: 100vh;
        }
        .info {
            background: #fff;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.12);
        }
        h1 { color: var(--primary); border-bottom: 3px solid var(--accent); padding-bottom: 12px; }
        .highlight { color: var(--danger); font-weight: 600; }
        button {
            background: var(--accent);
            color: #fff;
            border: none;
            padding: 12px 24px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.2s;
        }
        button:hover { background: #2980b9; }
        #time { margin-top: 15px; font-style: italic; color: #555; }
    </style>
</head>
<body>
    <div class="info">
        <h1>Добро пожаловать на Site1.local</h1>


        <p>Студент: <span class="highlight" id="student-name">   Your Name here </span></p>
        <p>Группа: <span class="highlight" id="group"> Your group here </span></p>


        <p>Это статический сайт, обслуживаемый Nginx с поддержкой HTTPS.</p>
        <button onclick="showTime()">Показать текущее время</button>
        <p id="time"></p>
    </div>
    <script>
        function showTime() {
            const now = new Date();
            document.getElementById('time').innerText =
                `Текущее время: ${now.toLocaleTimeString('ru-RU')} | Дата: ${now.toLocaleDateString('ru-RU')}`;
        }
    </script>
</body>
</html>
```

> **Замените** "Иванов Иван Иванович" и "ИВТ-101" на свои данные.

#### Сайт 2: site2.local

```bash
nano /var/www/site2.local/html/index.html
```

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Site 2  Nginx Static</title>
    <style>
        * { box-sizing: border-box; }
        body {
            font-family: Georgia, 'Times New Roman', serif;
            background: #1a252f;
            color: #ecf0f1;
            max-width: 800px;
            margin: 40px auto;
            padding: 20px;
            line-height: 1.6;
        }
        h1 { color: #f1c40f; letter-spacing: 1px; }
        .card {
            background: #2c3e50;
            padding: 25px;
            border-radius: 12px;
            margin-top: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: transform 0.2s;
        }
        .card:hover { transform: translateY(-4px); }
        a { color: #1abc9c; text-decoration: none; }
        a:hover { text-decoration: underline; }
        .meta { color: #bdc3c7; font-size: 0.95rem; }
    </style>
</head>
<body>
    <div class="card">
        <h1>Site2.local</h1>
        <p class="meta">Автор: <strong>Иванов И.И.</strong> | Группа: <strong>ИВТ-101</strong></p>
        <p>Этот сайт демонстрирует возможности CSS: тёмная тема, тени, анимации и адаптивный дизайн.</p>
        <p><a href="http://site1.local">← Перейти на Site1</a></p>
    </div>
    <script>
        console.log('Site2.local: DOM загружен');
        document.addEventListener('DOMContentLoaded', () => {
            const card = document.querySelector('.card');
            card.addEventListener('click', () => {
                card.style.transform = 'scale(1.02)';
                setTimeout(() => card.style.transform = 'translateY(-4px)', 200);
            });
        });
    </script>
</body>
</html>
```

### 1.4. Настройка виртуальных хостов Nginx

Создайте конфигурации:

```bash
sudo nano /etc/nginx/sites-available/site1.local
```

```nginx
server {
    listen 80;
    server_name site1.local;

    root /var/www/site1.local/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
}
```

```bash
sudo nano /etc/nginx/sites-available/site2.local
```

```nginx
server {
    listen 80;
    server_name site2.local;

    root /var/www/site2.local/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Включите сайты и проверьте синтаксис:

```bash
sudo ln -sf /etc/nginx/sites-available/site1.local /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/site2.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

> `nginx -t` проверяет синтаксис без перезагрузки. **Всегда** выполняйте её перед `reload`.

### 1.5. Настройка HTTPS (самоподписанный сертификат TLS)

Nginx будет слушать **оба порта**: 80 (HTTP) и 443 (HTTPS).

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/selfsigned.key \
  -out /etc/nginx/ssl/selfsigned.crt \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=University/CN=server.local"
```

Параметры `openssl`:
- `-x509`  формат сертификата X.509.
- `-nodes`  не шифровать приватный ключ (иначе Nginx не сможет читать его без пароля).
- `-days 365`  срок действия.
- `-newkey rsa:2048`  создать новую пару ключей RSA длиной 2048 бит.

Обновите `site1.local` для работы по HTTPS:

```bash
sudo nano /etc/nginx/sites-available/site1.local
```

```nginx
# Перенаправление HTTP → HTTPS
server {
    listen 80;
    server_name site1.local;
    return 301 https://$server_name$request_uri;
}

# HTTPS-сервер
server {
    listen 443 ssl;
    server_name site1.local;

    ssl_certificate /etc/nginx/ssl/selfsigned.crt;
    ssl_certificate_key /etc/nginx/ssl/selfsigned.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/site1.local/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 1.6. Тестирование

В аудитории Windows обычно нет прав на редактирование `C:\Windows\System32\drivers\etc\hosts`. Поэтому используем `curl` с параметром `--resolve`, который локально разрешает имя в IP без изменения системных файлов:


```
192.168.56.101  site1.local
192.168.56.101  site2.local
```

Тогда сайты откроются в браузере:
- `http://site1.local` → автоматический редирект на `https://site1.local`
- `https://site1.local` (браузер предупредит о сертификате  нажмите «Перейти»)
- `http://site2.local`


---

## Задание 2. Веб-сервер на Python (сокеты)

### 2.1. Цель

Понять механизм работы веб-сервера на уровне TCP/IP и HTTP, написав свой на модулях стандартной библиотеки.

### 2.2. Код сервера

```bash
cd ~/lab16/python-server
nano server.py
```

```python
"""
Простой HTTP-сервер на TCP-сокетах.
Демонстрирует: приём соединения, разбор HTTP-запроса,
формирование HTTP-ответа с корректными заголовками.
"""
import socket

HOST = '0.0.0.0'   # Слушаем на всех интерфейсах
PORT = 8080        # Нестандартный порт (не требует root)

HTML_BODY = """<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Python Socket Server</title>
    <style>
        body { font-family: sans-serif; max-width: 700px; margin: 40px auto; padding: 20px; background: #fafafa; }
        .box { background: #fff; padding: 30px; border-radius: 10px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        h1 { color: #2c3e50; }
        code { background: #ecf0f1; padding: 2px 6px; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="box">
        <h1>Сервер на Python сокетах</h1>
        <p>Студент: <strong>Иванов И.И.</strong>, Группа: <strong>ИВТ-101</strong></p>
        <p>Этот сервер работает без Nginx и сторонних фреймворков.</p>
        <p>Использованы модули: <code>socket</code>, стандартная библиотека.</p>
    </div>
</body>
</html>"""

# Кодируем тело в байты один раз, чтобы Content-Length был точным
BODY_BYTES = HTML_BODY.encode('utf-8')

RESPONSE = (
    b"HTTP/1.1 200 OK\r\n"
    b"Content-Type: text/html; charset=utf-8\r\n"
    b"Connection: close\r\n"
    b"Server: PythonSocket/1.0\r\n"
    b"\r\n"
    + BODY_BYTES
)


def main():
    # AF_INET = IPv4, SOCK_STREAM = TCP
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        # SO_REUSEADDR позволяет немедленно повторно использовать порт после остановки сервера
        s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        s.bind((HOST, PORT))
        s.listen(5)
        print(f"[+] Сервер запущен на http://{HOST}:{PORT}")
        print("[+] Нажмите Ctrl+C для остановки\n")

        while True:
            conn, addr = s.accept()
            with conn:
                # Читаем до 1024 байт запроса
                request_bytes = conn.recv(1024)
                request = request_bytes.decode('utf-8', errors='ignore')
                print(f"--- Запрос от {addr} ---")
                print(request[:600])
                print("--- Конец запроса ---\n")
                conn.sendall(RESPONSE)


if __name__ == '__main__':
    try:
        main()
    except KeyboardInterrupt:
        print("\n[!] Сервер остановлен")
```

### 2.3. Запуск и проверка

```bash
cd ~/lab16/python-server
python3 server.py
```

В другом терминале (с хост-машины или второй VM):

```bash
curl -v http://192.168.56.101:8080
```

Флаг `-v` покажет весь HTTP-диалог. Убедитесь, что:
- Сервер принимает TCP-соединение.
- В консоли сервера видны строки запроса (`GET / HTTP/1.1`, `Host`, `User-Agent`).
- Клиент получает `HTTP/1.1 200 OK`.

### 2.4. Разбор алгоритма

| Шаг | Действие | Системный вызов/метод |
|-----|----------|----------------------|
| 1 | Создание TCP-сокета | `socket(AF_INET, SOCK_STREAM)` |
| 2 | Разрешение повторного использования порта | `setsockopt(SO_REUSEADDR)` |
| 3 | Привязка к адресу и порту | `bind((HOST, PORT))` |
| 4 | Переход в режим ожидания соединений | `listen(backlog=5)` |
| 5 | Извлечение соединения из очереди | `accept()` → возвращает `(conn, addr)` |
| 6 | Чтение данных из сокета | `recv(1024)` |
| 7 | Отправка HTTP-ответа | `sendall(RESPONSE)` |
| 8 | Закрытие соединения | `conn.close()` (через контекстный менеджер) |

---

## Задание 3. Улучшенный Python-сервер

### 3.1. Что улучшаем

| Улучшение | Зачем нужно |
|-----------|-------------|
| **Многопоточность** (`threading`) | Обработка нескольких клиентов параллельно без блокировки |
| **Статические файлы** | Отдача CSS, JS, изображений (бинарный режим `rb`) |
| **MIME-типы** | Корректный заголовок `Content-Type` для каждого формата |
| **404-ответ** | Правильная обработка несуществующих ресурсов |
| **Параметры URL** | Отбрасываем `?foo=bar` при поиске файла |

### 3.2. Код улучшенного сервера

```bash
cd ~/lab16/python-server
mkdir -p static
nano server_advanced.py
```

```python
"""
Многопоточный HTTP-сервер с поддержкой статических файлов.
Соответствует минимальному подмножеству HTTP/1.1.
"""
import socket
import threading
import mimetypes
import os

HOST = '0.0.0.0'
PORT = 8081
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_DIR = os.path.join(BASE_DIR, 'static')


def build_response(status: int, body: bytes, mime: str) -> bytes:
    """Формирует корректный HTTP-ответ с учётом Content-Length в байтах."""
    reason = {200: "OK", 404: "Not Found", 500: "Internal Server Error"}.get(status, "")
    headers = (
        f"HTTP/1.1 {status} {reason}\r\n"
        f"Content-Type: {mime}\r\n"
        f"Content-Length: {len(body)}\r\n"
        "Connection: close\r\n"
        "Server: PythonAdvanced/1.0\r\n"
        "\r\n"
    ).encode('utf-8')
    return headers + body


def handle_client(conn: socket.socket, addr: tuple) -> None:
    """Обработчик клиента в отдельном потоке."""
    with conn:
        try:
            request = conn.recv(4096).decode('utf-8', errors='ignore')
            if not request:
                return

            first_line = request.split('\r\n')[0]
            parts = first_line.split()
            method = parts[0] if parts else 'GET'
            path = parts[1] if len(parts) > 1 else '/'
            print(f"[{threading.current_thread().name}] {addr} → {method} {path}")

            # Отбрасываем query string
            path = path.split('?')[0]
            if path == '/':
                path = '/index.html'

            filepath = os.path.join(STATIC_DIR, path.lstrip('/'))
            filepath = os.path.normpath(filepath)

            # Защита от directory traversal
            if not filepath.startswith(STATIC_DIR):
                "<h1>403 Forbidden</h1>".encode("utf-8")
                conn.sendall(build_response(404, body, "text/html; charset=utf-8"))
                return

            if os.path.isfile(filepath):
                with open(filepath, 'rb') as f:
                    body = f.read()
                mime, _ = mimetypes.guess_type(filepath)
                mime = mime or "application/octet-stream"
                conn.sendall(build_response(200, body, mime))
            else:
                body = "<h1>404 Not Found</h1><p>Запрашиваемый ресурс не существует.</p>".encode("utf-8")
                conn.sendall(build_response(404, body, "text/html; charset=utf-8"))

        except Exception as e:
            print(f"[!] Ошибка обработки {addr}: {e}")


def init_static() -> None:
    """Создаёт тестовые файлы, если их нет."""
    os.makedirs(STATIC_DIR, exist_ok=True)

    index_path = os.path.join(STATIC_DIR, 'index.html')
    if not os.path.exists(index_path):
        with open(index_path, 'w', encoding='utf-8') as f:
            f.write("""<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Advanced Server</title>
    <style>
        body { font-family: system-ui, sans-serif; max-width: 700px; margin: 40px auto; padding: 20px; background: #f4f4f4; }
        .box { background: #fff; padding: 30px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        h1 { color: #2c3e50; }
    </style>
</head>
<body>
    <div class="box">
        <h1>Улучшенный Python-сервер</h1>
        <p>Многопоточность, статические файлы, MIME-типы, защита от directory traversal.</p>
        <p>Студент: <strong>Иванов И.И.</strong>, Группа: <strong>ИВТ-101</strong></p>
    </div>
</body>
</html>""")

    # Тестовый CSS-файл для проверки MIME
    css_path = os.path.join(STATIC_DIR, 'style.css')
    if not os.path.exists(css_path):
        with open(css_path, 'w', encoding='utf-8') as f:
            f.write("body { background: #e8f5e9; color: #1b5e20; }\n")


def main():
    init_static()
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        s.bind((HOST, PORT))
        s.listen(10)
        print(f"[+] Улучшенный сервер: http://{HOST}:{PORT}")
        print(f"[+] Статика: {STATIC_DIR}")
        print("[+] Ctrl+C для остановки\n")

        while True:
            conn, addr = s.accept()
            thread = threading.Thread(
                target=handle_client,
                args=(conn, addr),
                daemon=True,
                name=f"Worker-{addr[1]}"
            )
            thread.start()


if __name__ == '__main__':
    try:
        main()
    except KeyboardInterrupt:
        print("\n[!] Сервер остановлен")
```

### 3.3. Запуск и проверка

```bash
cd ~/lab16/python-server
python3 server_advanced.py
```

```bash
# Основная страница
curl http://192.168.56.101:8081


# Статический CSS с правильным MIME
curl -I http://192.168.56.101:8081/style.css
```
Browser:

 http://192.168.56.101:8081
  http://192.168.56.101:8081/style.css

## Задание 4. Flask и обратный прокси Nginx

### 4.1. Обзор фреймворков

| Фреймворк | Тип | Ключевые особенности | Когда использовать |
|-----------|-----|----------------------|-------------------|
| **Flask** | Микрофреймворк | Минимум «магии», гибкость, расширения | Обучение, малые/средние проекты, API |
| **Django** | Full-stack | ORM, админка, авторизация, формы из коробки | Крупные проекты, CMS, e-commerce |
| **FastAPI** | Микрофреймворк | Асинхронность, автоматическая валидация (Pydantic), OpenAPI-документация | Высоконагруженные API, микросервисы |

### 4.2. Установка и изоляция окружения

```bash
cd ~/lab16/flask-app
sudo apt install python3 python3-pip python3-venv -y
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install flask
```

### 4.3. Приложение Flask

```bash
nano app.py
```

```python
from flask import Flask, render_template_string, jsonify

app = Flask(__name__)

HTML = """
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask + Nginx Reverse Proxy</title>
    <style>
        body { font-family: system-ui, sans-serif; background: #f5f6fa; margin: 0; padding: 40px 20px; }
        .container { max-width: 700px; margin: 0 auto; background: #fff; padding: 40px; border-radius: 16px;
                    box-shadow: 0 10px 40px rgba(0,0,0,0.1); }
        h1 { color: #2c3e50; margin-bottom: 10px; }
        .badge { display: inline-block; background: #27ae60; color: #fff; padding: 6px 14px; border-radius: 20px;
                  font-size: 0.85rem; margin-bottom: 20px; }
        .meta { color: #7f8c8d; margin-top: 25px; padding-top: 20px; border-top: 1px solid #ecf0f1; }
        code { background: #f4f4f4; padding: 2px 8px; border-radius: 4px; font-size: 0.95rem; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Привет из Flask!</h1>
        <span class="badge">Работает через Nginx Reverse Proxy</span>
        <p>Это динамическое веб-приложение, написанное на Python с использованием микрофреймворка Flask.</p>
        <p>В production такое приложение запускается через WSGI-сервер (Gunicorn/Waitress), а Nginx выступает обратным прокси.</p>
        <p><a href="/api/status">JSON API: /api/status</a></p>
        <div class="meta">
            Студент: <strong>Иванов И.И.</strong> | Группа: <strong>ИВТ-101</strong>
        </div>
    </div>
</body>
</html>
"""

@app.route('/')
def index():
    return render_template_string(HTML)

@app.route('/api/status')
def api_status():
    return jsonify({
        "status": "ok",
        "service": "flask-app",
        "version": "1.0",
        "stack": "Flask + Nginx Reverse Proxy"
    })

if __name__ == '__main__':
    # host=127.0.0.1  слушаем только локальный интерфейс (безопасно)
    app.run(host='127.0.0.1', port=5000, debug=False)
```

Проверка вручную:

```bash
python3 app.py
```

В другом терминале:

```bash
curl http://127.0.0.1:5000/
curl http://127.0.0.1:5000/api/status | python3 -m json.tool
```

Остановите Flask (`Ctrl+C`) после проверки.

### 4.4. Nginx как обратный прокси

**Зачем обратный прокси?**
1. **Безопасность**: Flask не торчит наружу напрямую.
2. **Статика**: Nginx отдаёт картинки/CSS быстрее, чем Python.
3. **Балансировка**: можно распределить нагрузку между несколькими процессами Flask.
4. **SSL/TLS**: шифрование терминирует на Nginx.

```bash
sudo nano /etc/nginx/sites-available/flask.local
```

```nginx
server {
    listen 80;
    server_name flask.local;

    access_log /var/log/nginx/flask_access.log;
    error_log  /var/log/nginx/flask_error.log;

    location / {
        proxy_pass         http://127.0.0.1:5000;
        proxy_redirect     off;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

Включение:

```bash
sudo ln -sf /etc/nginx/sites-available/flask.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4.5. Запуск Flask в фоне

Для лабораторной  через `nohup`. В production  через systemd или Docker.

```bash
cd ~/lab16/flask-app
source venv/bin/activate
nohup python3 app.py > flask.log 2>&1 &
echo $! > flask.pid   # сохраняем PID для остановки
```

Остановка Flask при необходимости:

```bash
kill $(cat ~/lab16/flask-app/flask.pid)
```

Проверка через Nginx:

```bash
VM_IP=$(hostname -I | awk '{print $1}')
curl http://flask.local --resolve flask.local:80:$VM_IP
curl http://flask.local/api/status --resolve flask.local:80:$VM_IP | python3 -m json.tool
```

### 4.6. Примечание о production-запуске

Встроенный сервер Flask (`app.run`) не предназначен для production. Он однопоточный и неустойчив к сбоям. Используйте **WSGI-сервер**:

```bash
# Gunicorn (стандарт для Linux)
pip install gunicorn
gunicorn -w 4 -b 127.0.0.1:5000 app:app

# Waitress (кроссплатформенный)
pip install waitress
waitress-serve --listen=127.0.0.1:5000 app:app
```

> **WSGI** (Web Server Gateway Interface)  стандарт взаимодействия между веб-сервером и Python-приложением. Nginx → Gunicorn → Flask.

---

## Задание 5. Веб-скрапинг

### 5.1. Правила ответственного скрапинга

Скрапинг  это автоматизированное извлечение данных из веб-страниц. Соблюдайте принципы:

1. **Законность**  работайте только с публично доступными данными. Не скрапьте персональные данные.
2. **Вежливость**  не отправляйте запросы чаще, чем раз в 1–2 секунды (`time.sleep`).
3. **robots.txt**  технический стандарт, указывающий, какие разделы сайта можно сканировать. Это соглашение, а не закон, но его соблюдение  признак профессионализма.
4. **User-Agent**  всегда указывайте осмысленный заголовок, чтобы владелец сайта понимал, кто обращается.
5. **Обучение**  в рамках университетской работы используйте только учебные и публичные ресурсы.

### 5.2. Установка зависимостей

```bash
cd ~/lab16/scraping
pip3 install --user requests beautifulsoup4 lxml matplotlib
```

### 5.3. Пример 1: Учебный сайт web-scraping.dev

Этот ресурс создан специально для безопасного обучения скрапингу.

```bash
nano scraper_dev.py
```

```python
"""
Скрапинг учебного ресурса web-scraping.dev.
Цель: извлечение структурированных данных из HTML.
"""
import requests
from bs4 import BeautifulSoup
import re
import time

URL = "https://web-scraping.dev/products"
HEADERS = {
    "User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml",
    "Accept-Language": "ru-RU,ru;q=0.9,en-US;q=0.8",
}


def fetch(url: str) -> str:
    """Безопасное получение страницы с обработкой ошибок."""
    try:
        resp = requests.get(url, headers=HEADERS, timeout=15)
        resp.raise_for_status()
        return resp.text
    except requests.RequestException as e:
        print(f"[!] Ошибка сети: {e}")
        return ""


def parse_products(html: str) -> list[dict]:
    """Парсинг HTML-структуры с помощью BeautifulSoup."""
    soup = BeautifulSoup(html, 'lxml')
    products = []

    # Ищем контейнеры товаров (структура сайта может меняться)
    items = soup.find_all('div', class_=re.compile('product', re.I))

    for item in items[:5]:
        title_tag = item.find(['h2', 'h3', 'h4', 'span', 'p'], class_=re.compile('title|name', re.I))
        price_tag = item.find(['span', 'div', 'p'], class_=re.compile('price', re.I))

        title = title_tag.get_text(strip=True) if title_tag else 'N/A'
        price = price_tag.get_text(strip=True) if price_tag else 'N/A'

        # Нормализация пробелов
        title = re.sub(r'\s+', ' ', title)
        price = re.sub(r'\s+', ' ', price)

        products.append({'title': title, 'price': price})

    return products


def save_html_report(products: list[dict], filename: str = 'report_dev.html') -> None:
    """Сохранение результатов в HTML-таблицу."""
    rows = "\n".join(
        f"    <tr><td>{p['title']}</td><td>{p['price']}</td></tr>" for p in products
    )
    html = f"""<!DOCTYPE html>
<html lang="ru">
<head><meta charset="UTF-8"><title>Отчёт</title>
<style>
    body {{ font-family: sans-serif; max-width: 800px; margin: 40px auto; padding: 20px; background: #f8f9fa; }}
    table {{ width: 100%; border-collapse: collapse; background: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }}
    th, td {{ padding: 12px; text-align: left; border-bottom: 1px solid #dee2e6; }}
    th {{ background: #495057; color: #fff; }}
    tr:hover {{ background: #f1f3f5; }}
</style>
</head>
<body>
    <h1>Результаты скрапинга: web-scraping.dev</h1>
    <table>
        <tr><th>Название</th><th>Цена</th></tr>
{rows}
    </table>
</body>
</html>"""
    with open(filename, 'w', encoding='utf-8') as f:
        f.write(html)
    print(f"[+] Отчёт сохранён: {filename}")


def main():
    print("[*] Загрузка страницы...")
    html = fetch(URL)
    if not html:
        return

    time.sleep(1)  # вежливый скрапинг

    print("[*] Парсинг данных...")
    products = parse_products(html)

    print("\nРезультаты:")
    print("-" * 45)
    for p in products:
        print(f"{p['title']:<30} | {p['price']}")
    print("-" * 45)

    save_html_report(products)


if __name__ == '__main__':
    main()
```

### 5.4. Пример 2: Yahoo Finance (публичные данные)

> **Важно:** финансовые сайты часто меняют разметку. Если селекторы устарели, используйте пример как демонстрацию подхода.

```bash
nano scraper_yahoo.py
```

```python
"""
Извлечение публичных котировок с Yahoo Finance.
Демонстрирует: headers, timeout, fallback-парсинг.
"""
import requests
from bs4 import BeautifulSoup
import re

HEADERS = {
    "User-Agent": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Accept-Language": "en-US,en;q=0.5",
}


def get_price(ticker: str) -> str | None:
    url = f"https://finance.yahoo.com/quote/{ticker}"
    try:
        resp = requests.get(url, headers=HEADERS, timeout=15)
        resp.raise_for_status()
    except requests.RequestException:
        return None

    soup = BeautifulSoup(resp.text, 'lxml')

    # Первичный поиск по data-field
    price_elem = soup.find('fin-streamer', {'data-field': 'regularMarketPrice'})
    if price_elem:
        price = price_elem.get_text(strip=True)
        return re.sub(r'[^\d.,]', '', price)

    # Fallback: регулярное выражение по сырому HTML
    match = re.search(r'regularMarketPrice.*?value="([\d.]+)"', resp.text)
    if match:
        return match.group(1)

    return None


def main():
    tickers = ["AAPL", "GOOGL", "MSFT", "TSLA", "AMZN"]
    print(f"{'Тикер':<8} | {'Цена (USD)':<12}")
    print("-" * 25)
    for t in tickers:
        price = get_price(t)
        status = price if price else "N/A"
        print(f"{t:<8} | {status}")


if __name__ == '__main__':
    main()
```

### 5.5. Пример 3: httpbin.org (тестирование HTTP)

```bash
nano scraper_httpbin.py
```

```python
"""
Тестирование HTTP-запросов через сервис httpbin.org.
Полезно для отладки заголовков, параметров и метода POST.
"""
import requests
import json

BASE = "https://httpbin.org"


def test_get() -> None:
    resp = requests.get(f"{BASE}/get", params={"course": "os", "module": "16"}, timeout=10)
    data = resp.json()
    print("[GET] URL:", data['url'])
    print("[GET] Args:", data['args'])


def test_post() -> None:
    payload = {"login": "student", "role": "user"}
    resp = requests.post(f"{BASE}/post", data=payload, timeout=10)
    data = resp.json()
    print("[POST] Form:", data['form'])
    print("[POST] Headers['Content-Type']:", data['headers'].get('Content-Type'))


def test_headers() -> None:
    resp = requests.get(f"{BASE}/headers", headers={"X-Custom": "Lab16"}, timeout=10)
    received = resp.json()['headers']
    print("[HEADERS] X-Custom:", received.get('X-Custom'))


def main():
    test_get()
    test_post()
    test_headers()


if __name__ == '__main__':
    main()
```

### 5.6. Запуск

```bash
cd ~/lab16/scraping
python3 scraper_dev.py
python3 scraper_yahoo.py
python3 scraper_httpbin.py
```

---

## Задание 6. Оформление результатов скрапинга

### 6.1. Генерация HTML-отчёта

```bash
cd ~/lab16/reports
nano report_generator.py
```

```python
"""
Генерация полноценного HTML-отчёта с CSS-стилизацией.
"""
import os
from datetime import datetime

DATA = [
    {"source": "web-scraping.dev", "items": 5, "status": "OK", "type": "HTML"},
    {"source": "httpbin.org", "items": 3, "status": "OK", "type": "API"},
    {"source": "Yahoo Finance", "items": 5, "status": "OK", "type": "HTML"},
]

TEMPLATE = """<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Отчёт по скрапингу  Лаб. 16</title>
    <style>
        :root {{ --primary: #2c3e50; --accent: #3498db; --success: #27ae60; --bg: #f8f9fa; }}
        body {{ font-family: 'Segoe UI', system-ui, sans-serif; background: var(--bg); margin: 0; padding: 30px 20px; color: #333; }}
        .wrapper {{ max-width: 900px; margin: 0 auto; background: #fff; padding: 40px; border-radius: 16px;
                    box-shadow: 0 10px 40px rgba(0,0,0,0.08); }}
        h1 {{ color: var(--primary); margin-bottom: 8px; }}
        .subtitle {{ color: #6c757d; margin-bottom: 30px; font-size: 0.95rem; }}
        table {{ width: 100%; border-collapse: collapse; margin-top: 20px; }}
        th, td {{ padding: 14px 16px; text-align: left; border-bottom: 1px solid #e9ecef; }}
        th {{ background: var(--primary); color: #fff; font-weight: 500; }}
        tr:hover {{ background: #f8f9fa; }}
        .badge {{ padding: 4px 12px; border-radius: 12px; font-size: 0.8rem; font-weight: 600; }}
        .ok {{ background: #d4edda; color: #155724; }}
        .tag {{ background: #e2e3e5; color: #495057; padding: 2px 8px; border-radius: 4px; font-size: 0.8rem; }}
        .footer {{ margin-top: 30px; padding-top: 20px; border-top: 1px solid #e9ecef; color: #6c757d; font-size: 0.9rem; }}
    </style>
</head>
<body>
    <div class="wrapper">
        <h1>Отчёт по веб-скрапингу</h1>
        <div class="subtitle">Модуль 16  Веб-технологии | {date}</div>
        <table>
            <tr><th>Источник</th><th>Тип</th><th>Извлечено элементов</th><th>Статус</th></tr>
{rows}
        </table>
        <div class="footer">
            Студент: <strong>Иванов И.И.</strong> | Группа: <strong>ИВТ-101</strong>
        </div>
    </div>
</body>
</html>
"""


def generate() -> str:
    rows = "\n".join(
        f"            <tr><td>{d['source']}</td><td><span class='tag'>{d['type']}</span></td>"
        f"<td>{d['items']}</td><td><span class='badge ok'>{d['status']}</span></td></tr>"
        for d in DATA
    )
    html = TEMPLATE.format(date=datetime.now().strftime("%d.%m.%Y %H:%M"), rows=rows)
    path = os.path.join(os.path.dirname(__file__), 'scraping_report.html')
    with open(path, 'w', encoding='utf-8') as f:
        f.write(html)
    print(f"[+] Отчёт создан: {path}")
    return path


if __name__ == '__main__':
    generate()
```

### 6.2. Построение графика

```bash
nano plot_chart.py
```

```python
"""
Визуализация результатов скрапинга с помощью matplotlib.
"""
import matplotlib.pyplot as plt

SOURCES = ['web-scraping.dev', 'httpbin.org', 'Yahoo Finance']
ITEMS   = [5, 3, 5]
COLORS  = ['#3498db', '#2ecc71', '#e74c3c']

fig, ax = plt.subplots(figsize=(9, 5))
bars = ax.bar(SOURCES, ITEMS, color=COLORS, width=0.6, edgecolor='white', linewidth=1.2)

ax.set_title('Количество извлечённых элементов по источникам', fontsize=14, fontweight='bold', pad=15)
ax.set_ylabel('Элементов', fontsize=11)
ax.set_xlabel('Источник данных', fontsize=11)
ax.set_ylim(0, max(ITEMS) + 2)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

for bar in bars:
    height = bar.get_height()
    ax.text(bar.get_x() + bar.get_width()/2., height + 0.2, f'{int(height)}',
            ha='center', va='bottom', fontsize=11, fontweight='bold')

plt.tight_layout()
plt.savefig('scraping_chart.png', dpi=150, bbox_inches='tight')
plt.close()
print("[+] График сохранён: scraping_chart.png")
```

### 6.3. Запуск и интеграция

```bash
cd ~/lab16/reports
python3 report_generator.py
python3 plot_chart.py

# Копируем отчёт в site1 для демонстрации
sudo mkdir -p /var/www/site1.local/html/reports
sudo cp scraping_report.html scraping_chart.png /var/www/site1.local/html/reports/
```

Теперь отчёт доступен по адресу:

```
http://site1.local/reports/scraping_report.html
```

---

## Задание 7. Панели управления VPS

### 7.1. Роль панелей в реальной работе

Когда администратор управляет десятками серверов и сайтов, ручное редактирование конфигураций становится неэффективным. **Панели управления (Control Panels)** автоматизируют рутину через веб-интерфейс.

### 7.2. Сравнение панелей

| Панель | Лицензия | Стек | Ключевые возможности | Применение |
|--------|----------|------|----------------------|------------|
| **cPanel** | Платная | LAMP/LEMP | Домены, почта, БД, резервные копии, Softaculous | Коммерческий хостинг |
| **Plesk** | Платная | Кроссплатформенная | Windows/Linux, Docker, Git, WordPress Toolkit | Хостинг-провайдеры |
| **CloudPanel** | Бесплатная | Nginx, PHP, MySQL, Redis | Управление через CLI + Web, Let's Encrypt, мониторинг | Современные VPS |
| **HestiaCP** | Open Source | Nginx/Apache, PHP, PostgreSQL | Форк VestaCP, firewall, почта, резервное копирование | Малый бизнес, self-hosting |
| **Webmin + Virtualmin** | Open Source | Универсальная | Полный контроль ОС, DNS, почта, БД | Опытные администраторы |

### 7.3. Что автоматизируют панели

- **Виртуальные хосты**  создание сайта в несколько кликов.
- **SSL/TLS**  выпуск и автообновление Let's Encrypt.
- **Базы данных**  создание пользователей, дампы, доступ через phpMyAdmin.
- **FTP/SFTP**  управление учётными записями.
- **DNS-зоны**  A, CNAME, MX, TXT записи.
- **Мониторинг**  графики нагрузки CPU, RAM, диска, сети.
- **Резервное копирование**  автоматические бэкапы на S3/FTP.

### 7.4. Вывод для студента

На учебном сервере ручная настройка важнее: вы понимаете каждый файл конфигурации. Но в production панели экономят часы работы. Рекомендуется освоить **CloudPanel** или **HestiaCP** для личных проектов  они бесплатны и современны.

---

## Задание 8. Финальная сборка

### 8.1. Итоговая карта сервисов

| Сервис | URL / Порт | Технология | Назначение |
|--------|------------|------------|------------|
| site1.local | `https://site1.local` (443) | Nginx + TLS | Статический сайт с HTTPS |
| site2.local | `http://site2.local` (80) | Nginx | Статический сайт |
| flask.local | `http://flask.local` (80) | Nginx → Flask (5000) | Динамическое приложение |
| Socket Server | `http://<IP>:8080` | Python `socket` | Учебный TCP-сервер |
| Threaded Server | `http://<IP>:8081` | Python `socket` + `threading` | Многопоточный сервер |
| Reports | `http://<IP>:8888` | Python `http.server` | Отчёты скрапинга |

### 8.2. Автозапуск всех служб

```bash
# 1. Nginx
sudo systemctl start nginx

# 2. Flask в фоне
cd ~/lab16/flask-app
source venv/bin/activate
nohup python3 app.py > flask.log 2>&1 &
echo $! > flask.pid

# 3. Python-серверы
cd ~/lab16/python-server
nohup python3 server.py > server.log 2>&1 &
nohup python3 server_advanced.py > server_adv.log 2>&1 &

# 4. Отчётный мини-сервер
cd ~/lab16/reports
nohup python3 -m http.server 8888 > report_server.log 2>&1 &
```

### 8.3. Проверка всех портов

```bash
sudo ss -tlnp | grep -E ':80|:443|:8080|:8081|:5000|:8888'
```

Ожидаемый вывод (пример):

```
LISTEN 0  128  0.0.0.0:80    users:("nginx")
LISTEN 0  128  0.0.0.0:443   users:("nginx")
LISTEN 0  5    127.0.0.1:5000 users:("python3")
LISTEN 0  5    0.0.0.0:8080  users:("python3")
LISTEN 0  10   0.0.0.0:8081  users:("python3")
LISTEN 0  5    0.0.0.0:8888  users:("python3")
```

---


## Фаза 2. Финальная проверка и аттестация

> **Цель фазы:** объективно подтвердить, что все компоненты лабораторной работы функционируют корректно, а студент готов к защите.

### 2.1. Матрица приёмочных тестов

| # | Компонент | Команда/метод проверки | Критерий успеха | Выполнено |
|---|-----------|------------------------|-----------------|-----------|
| 1 | Nginx активен | `sudo systemctl is-active nginx` | `active` | [ ] |
| 2 | Конфигурация корректна | `sudo nginx -t` | `syntax is ok` | [ ] |
| 3 | site1 по HTTPS | `curl -k -I https://site1.local --resolve ...` | `HTTP/1.1 200 OK` | [ ] |
| 4 | site1 редирект HTTP→HTTPS | `curl -I http://site1.local --resolve ...` | `301 Moved Permanently` | [ ] |
| 5 | site2 по HTTP | `curl -I http://site2.local --resolve ...` | `HTTP/1.1 200 OK` | [ ] |
| 6 | Сертификат на месте | `ls /etc/nginx/ssl/` | `.crt` и `.key` присутствуют | [ ] |
| 7 | Flask через прокси | `curl http://flask.local/api/status --resolve ...` | JSON с `"status": "ok"` | [ ] |
| 8 | Flask локально | `curl http://127.0.0.1:5000/api/status` | JSON с `"status": "ok"` | [ ] |
| 9 | Python socket (8080) | `curl http://<IP>:8080` | HTML с ФИО | [ ] |
| 10 | Python threaded (8081) | `curl http://<IP>:8081` | HTML с ФИО | [ ] |
| 11 | CSS MIME на 8081 | `curl -I http://<IP>:8081/style.css` | `Content-Type: text/css` | [ ] |
| 12 | 404 на 8081 | `curl -I http://<IP>:8081/none` | `HTTP/1.1 404 Not Found` | [ ] |
| 13 | Скрапинг web-scraping | `python3 scraper_dev.py` | Таблица с данными + `report_dev.html` | [ ] |
| 14 | Скрапинг httpbin | `python3 scraper_httpbin.py` | JSON-ответы без ошибок | [ ] |
| 15 | HTML-отчёт | `ls ~/lab16/reports/scraping_report.html` | Файл существует | [ ] |
| 16 | График | `ls ~/lab16/reports/scraping_chart.png` | Файл существует | [ ] |
| 17 | Все порты слушаются | `sudo ss -tlnp | grep -E '80|443|5000|8080|8081|8888'` | 6 процессов в LISTEN | [ ] |

## Чеклист скриншотов

Сделайте **6 скриншотов** и вставьте в отчёт:

1. **Nginx работает**  `systemctl status nginx` или страница приветствия.
2. **site1.local в браузере**  виден ваш текст, CSS и кнопка.
3. **HTTPS работает**  страница `https://site1.local` (с замком или предупреждением о сертификате).
4. **Flask через прокси**  страница `http://flask.local` с бейджем «Reverse Proxy».
5. **Custom Python Server**  вывод `curl -v http://<IP>:8080` или браузер.
6. **Scraping Results**  консоль с результатами или открытый `scraping_report.html`.

---

## Вопросы для защиты

1. Чем HTTP отличается от HTTPS на уровне сетевой модели OSI/TCP-IP?
2. Какие заголовки HTTP-ответа обязательны для корректной работы браузера?
3. Почему `Content-Length` должен измеряться в байтах, а не в символах?
4. Зачем нужен `SO_REUSEADDR` при создании серверного сокета?
5. Как Nginx определяет, какой виртуальный хост выбрать?
6. Чем многопоточный сервер лучше однопоточного? Какие у него ограничения?
7. Зачем нужен обратный прокси перед Flask? Назовите 3 причины.
8. Что такое WSGI и почему встроенный сервер Flask не годится для production?
9. Какие библиотеки Python используются для скрапинга и какова роль каждой?
10. Что такое `robots.txt` и почему его соблюдение важно с этической точки зрения?
11. Как выпускаются доверенные SSL-сертификаты и чем они отличаются от самоподписанных?
12. Назовите 2 бесплатные панели управления VPS и их ключевые особенности.

---

## Полезные ссылки

- [Курс ОС и приложений  koroteev.site](https://koroteev.site/os/)
- [Предыдущая лабораторная: VHosts](https://github.com/Mohanad0101/LAB16_VHosts)
- [Nginx Documentation (RU)](https://nginx.org/ru/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Requests: HTTP for Humans](https://requests.readthedocs.io/)
- [Beautiful Soup Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [web-scraping.dev  учебный ресурс](https://web-scraping.dev)
- [httpbin.org  тестирование HTTP](https://httpbin.org)
- [CloudPanel](https://www.cloudpanel.io/)
- [Hestia Control Panel](https://hestiacp.com/)

---

**Дата:** 2026
