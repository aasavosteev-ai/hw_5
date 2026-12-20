# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
curl -sS -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "curl-client", "version": "1.0"}
    }
  }'

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:10:12 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

- `notifications/initialized`: моя команда и HTTP-статус
curl -sS -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:11:15 GMT
server: uvicorn
content-type: application/json
content-length: 0

- `tools/list`: моя команда и ответ
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'

{"jsonrpc": "2.0","id": 2,"result": {"tools": [{"name": "ping","description": "Health check","inputSchema": {"type": "object","properties": {},"required": []}}]}}

- `tools/call`: моя команда и ответ
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-06-18' \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Клиент: расширение Cline для VS Code.
Провайдер модели: Ollama, запущенная локально на ноутбуке (http://127.0.0.1:11434), сама модель qwen3.5:4b (установлена локально, без API-ключей и внешних сервисов).
Способ подключения к MCP-серверу: В VS Code открыл Cline, в нём в разделе MCP Servers добавил мой сервер и внёс URL http://127.0.0.1:18000/mcp. Сервер в списке подключился, в разделе Tools стали видны ping и lookup_club_room.
Сетевой путь: контейнер mcp_server в ВМ слушает 0.0.0.0:8000; в VirtualBox настроен проброс портов 127.0.0.1:18000 → 8000; Cline на ноутбуке обращается к http://127.0.0.1:18000/mcp.

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

https://disk.yandex.ru/i/TmUsG5pzwC2FFw

ВМ была установлена на моём ноутбуке и использовала мою память. Ollama также была установлена мной на мой ноутбук. Публичные IP не использовались. Оплаты не было.
