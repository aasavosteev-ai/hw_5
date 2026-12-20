# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ\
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
HTTP/1.1 200 OK\
date: Sun, 20 Dec 2026 18:40:23 GMT\
server: uvicorn\
content-type: application/json\
content-length: 275\

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

- `notifications/initialized`: моя команда и HTTP-статус \
curl -sS -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:45:46 GMT
server: uvicorn
content-type: application/json
content-length: 0

- `tools/list`: моя команда и ответ \
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

- `tools/call`: моя команда и ответ\
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:\
В inputSchema properties пусто, значит у инструмента нет аргументов, поэтому в arguments я передал тоже пустой объект.


## 6. Поиск аудитории на localhost

Изменённые server.py и tools.py я прикрепил в репозитории рядом как 6server.py и 6tools.py

- Вывод тестов:

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok\
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok\
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok\
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK

- Список инструментов после регистрации поиска:

Сделаем tools/list как в 4. Результат:\
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}\
То есть инструменты: ping (проверяет связь с сервером) и lookup_club_room (находит аудиторию клуба по точному идентификатору)

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

Для orbit:\
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "orbit"}
    }
  }'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

Для ORBIT:\
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 5,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "ORBIT"}
    }
  }'
{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

Dockerfile расписал в 8Dockerfile рядом в репозитории

- Мои команды сборки и запуска:

sudo docker build -t mcp-server:hw5 .
sudo docker run -d --name mcp-hw5 -p 127.0.0.1:8000:8000 mcp-server:hw5
sudo docker ps

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

CONTAINER ID   IMAGE            COMMAND                  CREATED        STATUS                  PORTS                      NAMES
2e51d56457c8   mcp-server:hw5   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   mcp-hw5

Дальше делаем внутри ВМ:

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
HTTP/1.1 200 OK\
date: Sun, 20 Dec 2026 19:39:14 GMT\
server: uvicorn\
content-type: application/json\
content-length: 275\

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

curl -sS -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:39:30 GMT
server: uvicorn
content-type: application/json
content-length: 0


Список инструментов: \
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

Результат для orbit: \
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "orbit"}
    }
  }'
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

Результат для ORBIT: \
curl -sS -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {"club_id": "ORBIT"}
    }
  }'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 10. Вопрос ассистенту

VS Code с Cline у меня работает на ноутбуке, а MCP-сервер — внутри виртуальной машины. Чтобы ноутбук мог до него достучаться, я настроил в VirtualBox проброс порта: порт на ноутбуке ведёт к серверу в ВМ.\
Для задания на 8 контейнер был запущен так, что его порт виден только с самой ВМ — как и требует задание. Все запросы для 8 я и делал прямо на ВМ.\
Для задания на 10 этого не хватило. Виртуальная машина в режиме NAT пересылает входящие пакеты не на внутренний адрес ВМ, а на свой сетевой интерфейс — а контейнер слушал только внутренний адрес. Из-за этого связь обрывалась. Поэтому я пересоздал контейнер так, чтобы он слушал все интерфейсы ВМ, — после этого ассистент с ноутбука смог подключиться.

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Клиент: расширение Cline для VS Code.\
Провайдер модели: Ollama, запущенная локально на ноутбуке (http://127.0.0.1:11434), сама модель qwen3.5:4b (установлена локально, без API-ключей и внешних сервисов).\
Способ подключения к MCP-серверу: В VS Code открыл Cline, в нём в разделе MCP Servers добавил мой сервер и внёс URL http://127.0.0.1:18000/mcp. Сервер в списке подключился, в разделе Tools стали видны ping и lookup_club_room.\
Сетевой путь: контейнер mcp-hw5 в ВМ слушает 0.0.0.0:8000; в VirtualBox настроен проброс портов 127.0.0.1:18000 → 8000; Cline на ноутбуке обращается к http://127.0.0.1:18000/mcp.

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

https://disk.yandex.ru/i/TmUsG5pzwC2FFw

ВМ была установлена на моём ноутбуке и использовала мою память. Ollama также была установлена мной на мой ноутбук. Публичные IP не использовались. Оплаты не было.
