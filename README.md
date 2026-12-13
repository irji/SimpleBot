
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/irji/SimpleBot)


*Примечание: кнопка Google Cloud собирает `Dockerfile` из репозитория и деплоит сервис, но не настраивает секреты. После деплоя задайте `BOT_TOKEN` и `SENDER_TOKEN` — проще всего запустить [`deploy-gcp.sh`](#альтернативный-деплой-в-google-cloud-run), который заодно настроит Secret Manager.*

# Message Webhook Forwarder (Cloudflare Worker)

Этот проект — простой воркер Cloudflare, который выступает мостом между вашим приложением (например, n8n) и Telegram. Он принимает HTTP POST-запросы с текстом сообщения и пересылает его в указанный чат Telegram через бота.

## Возможности

- **Безопасность**: используются два токена:
  - `BOT_TOKEN`: токен API вашего Telegram-бота (хранится как секрет).
  - `SENDER_TOKEN`: произвольный токен для аутентификации запросов от вашего приложения (хранится как секрет).
- **Простота**: принимает только запросы `POST /message`.
- **Однонаправленность**: игнорирует входящие сообщения от Telegram (вебхуки используются только для отправки, а не для получения обновлений).
- **Простой деплой**: есть скрипт, который разворачивает всё одной командой.

## Необходимые условия

1. Установленный на вашей машине Node.js.
2. Аккаунт Cloudflare.
3. Telegram-бот, созданный через @BotFather.
4. Chat ID чата, куда будут отправляться сообщения.

## Настройка и деплой
1. Чтобы использовать **Cloudflare Workers**, нажмите кнопку в начале файла.

2. **Вас попросят ввести** ваш `BOT_TOKEN` (от @BotFather) и ваш `SENDER_TOKEN` (можно сгенерировать любую случайную строку, например командой

`-join ((48..57) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})`).

3. **Чтобы получить chat id** для `DEFAULT_CHAT_ID`, выполните команду

`$token = "ВАШ_BOT_TOKEN"` \
`(Invoke-RestMethod "https://api.telegram.org/bot$token/getUpdates").result |` \
`  ForEach-Object { $_.message.chat.id } | Select-Object -Unique`

и посмотрите поле `id`.

Либо можно использовать команды:

1. **Склонируйте или скопируйте проект** на свою машину.

2. **Запустите скрипт деплоя**:
   ```bash
   chmod +x deploy.sh
   ./deploy.sh
   ```
   - Скрипт установит `wrangler`.
   - Попросит ввести ваш `BOT_TOKEN` (от @BotFather).
   - Попросит ввести ваш `SENDER_TOKEN` (можно сгенерировать любую случайную строку, например командой `openssl rand -hex 32`).
   - В конце развернёт воркер в Cloudflare.

3. **Получите URL воркера**:
   После деплоя скрипт выведет URL вида `https://message-webhook-forwarder.<ваш-поддомен>.workers.dev`. Сохраните этот URL.

### Альтернативный деплой в Google Cloud Run

[![Run on Google Cloud](https://deploy.cloud.run/button.svg)](https://deploy.cloud.run?git_repo=https://github.com/irji/SimpleBot)

Тот же код работает на **Google Cloud Run** — `src/index.js` использует только веб-стандартные API (`Request` / `Response` / `fetch`), а `server.js` — тонкий HTTP-адаптер на Node.js. Все эндпоинты (`/message`, `/mcp`) работают одинаково.

Необходимые условия: [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) (`gcloud`) и проект GCP с включённым биллингом.

```bash
export GCP_PROJECT_ID=my-project       # или: gcloud config set project my-project
export GCP_REGION=europe-west1         # необязательно, это значение по умолчанию
export DEFAULT_CHAT_ID=123456789       # необязательная несекретная переменная
chmod +x deploy-gcp.sh
./deploy-gcp.sh
```

Скрипт:

1. включает API Cloud Run, Cloud Build и Secret Manager;
2. сохраняет `BOT_TOKEN` и `SENDER_TOKEN` в **Secret Manager** (читает их из переменных окружения или спрашивает интерактивно; уже существующие секреты не перезаписываются);
3. собирает контейнер из `Dockerfile`, деплоит сервис и выводит URL.

> **Важно:** после деплоя переменная окружения `DEFAULT_CHAT_ID` **не создаётся автоматически** — ни кнопкой «Run on Google Cloud», ни скриптом (скрипт задаёт её, только если вы экспортировали `DEFAULT_CHAT_ID` перед запуском). Без неё бот не знает, куда слать сообщения, если `chat_id` не передан в запросе. Добавьте переменную вручную:
>
> ```bash
> gcloud run services update message-webhook-forwarder \
>     --region europe-west1 \
>     --update-env-vars "DEFAULT_CHAT_ID=123456789"
> ```
>
> или через консоль: **Cloud Run → ваш сервис → Изменить и развернуть новую редакцию → Variables & Secrets** (если меняли имя сервиса или регион — подставьте свои значения).

На Windows запускайте скрипт из Git Bash или WSL.

Сервис использует публичный ingress: приложение само аутентифицирует вызывающих по заголовку `SENDER_TOKEN` — так же, как и версия для Cloudflare. Чтобы дополнительно требовать аутентификацию Google IAM, деплойте без `--allow-unauthenticated` и вызывайте сервис с подписанными ID-токенами.

Адаптер на Node.js можно запускать и локально (удобно при разработке под Cloud Run):

```bash
BOT_TOKEN=... SENDER_TOKEN=... DEFAULT_CHAT_ID=... npm start   # слушает порт 8080
```

## Использование из n8n

В рабочем процессе n8n используйте узел **HTTP Request** со следующими настройками:

- **Метод**: `POST`
- **URL**: `https://<ваш-url-воркера>/message`
- **Аутентификация**: `Generic` → `Header Auth`
  - **Имя**: `Authorization`
  - **Значение**: `Bearer <ВАШ_SENDER_TOKEN>`
- **Отправлять тело**: `JSON`
- **Тело**:
  ```json
  {
    "text": "Привет из n8n!",
    "chat_id": "123456789",
    "parse_mode": "MarkdownV2"
  }
  ```
  *(Примечание: если задать `DEFAULT_CHAT_ID` в `wrangler.toml`, поле `chat_id` в теле можно не указывать.)*

## MCP-сервер

Воркер также предоставляет встроенный **MCP-сервер (Model Context Protocol)** на эндпоинте `/mcp` с транспортом Streamable HTTP (JSON-RPC 2.0). Он защищён тем же `SENDER_TOKEN`, что и `/message`.

Доступный инструмент: **`send_message(text)`** — конвертирует лёгкую разметку в безопасный для Telegram HTML и отправляет:

```json
{ "text": "<сконвертированный текст>", "parse_mode": "HTML" }
```

Поддерживаемая разметка:

| Что вы пишете                 | Что увидит Telegram           |
| ----------------------------- | ----------------------------- |
| `*bold*`                      | **bold**                      |
| `_italic_`                    | *italic*                      |
| `~strikethrough~`             | ~~strikethrough~~             |
| `\|\|spoiler\|\|`             | спойлер (скрыт до нажатия)    |
| `` `inline code` ``           | `inline code`                 |
| `` ```code block``` ``        | code block                    |
| `[текст](https://example.com)` | [ссылка](https://example.com) |

Всё остальное отправляется в точности как написано. Воркер больше не использует `parse_mode: "MarkdownV2"` (где символы вроде `. ! - ( )` приходилось экранировать, и это легко было сделать неправильно) — при `parse_mode: "HTML"` специальными являются только `&`, `<` и `>`, и все три экранируются автоматически, поэтому обычный текст никогда не сломает разметку сообщения.

Чтобы вывести служебный символ разметки как обычный текст, экранируйте его обратным слешем: `\*`, `\_`, `` \` ``, `\~`, `\|`, `\\`.

### Подключение MCP-клиента

Направьте ваш MCP-клиент (Claude Desktop через прокси, Cursor, Windsurf, узел MCP-клиента в n8n AI Agent и т. п.) на:

```
URL:       https://<ваш-url-воркера>/mcp
Заголовок: Authorization: Bearer <ВАШ_SENDER_TOKEN>
```

Пример ручной проверки с помощью curl:

```bash
# Список инструментов
curl -s https://<ваш-url-воркера>/mcp \
  -H "Authorization: Bearer <ВАШ_SENDER_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# Вызов send_message
curl -s https://<ваш-url-воркера>/mcp \
  -H "Authorization: Bearer <ВАШ_SENDER_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"send_message","arguments":{"text":"*Привет* из MCP"}}}'
```

Поддерживаемые методы JSON-RPC: `initialize`, `notifications/initialized`, `ping`, `tools/list`, `tools/call`.

## Конфигурация

Переменные окружения можно менять после деплоя в **Workers → Settings**.

### Переменные окружения (секреты)
Задаются при деплое через `wrangler secret put`:
- `BOT_TOKEN`: токен API вашего Telegram-бота.
- `SENDER_TOKEN`: токен, который ваше приложение использует для аутентификации.

### Несекретные переменные (`wrangler.toml`)
- `DEFAULT_CHAT_ID`: этот chat ID будет использоваться, если в теле запроса не передан другой. Чтобы получить chat id, выполните `curl "https://api.telegram.org/bot<ВАШ_BOT_TOKEN>/getUpdates"`

## Локальная разработка

Чтобы протестировать проект локально перед деплоем:

1. Задайте переменные окружения в файле `.dev.vars` (создайте его):
   ```
   BOT_TOKEN="ваш-bot-token"
   SENDER_TOKEN="ваш-sender-token"
   DEFAULT_CHAT_ID=""
   ```
2. Запустите dev-сервер:
   ```bash
   npm run dev
   ```
3. Отправьте тестовый запрос через curl:
   ```bash
   curl -X POST http://localhost:8787/message \
     -H "Authorization: Bearer your-sender-token" \
     -H "Content-Type: application/json" \
     -d '{"text": "Тестовое сообщение", "chat_id": "ваш-chat-id"}'
   ```

## Структура файлов

- `src/index.js`: основная логика воркера.
- `src/mcp.js`: MCP-сервер (эндпоинт `/mcp`).
- `server.js`: тонкий Node.js-адаптер для запуска `src/index.js` на Cloud Run / локально.
- `wrangler.toml`: конфигурация Cloudflare Workers.
- `deploy.sh`: скрипт автоматического деплоя (Cloudflare).
- `deploy-gcp.sh`: скрипт деплоя в Google Cloud Run (секреты в Secret Manager).
- `Dockerfile`: образ для деплоя в Google Cloud Run.
- `test-local.mjs`: локальный smoke-тест воркера (`npm test`).
- `package.json`: зависимости и скрипты проекта.
