# Отчёт по ДЗ 5

Я нарешал на **6**

Проверил обработчик `POST /mcp` внутри процесса через `Starlette TestClient`. Он передаёт HTTP-запросы приложению напрямую, без TCP-порта. Ниже приведены ответы приложения и команды `curl` для повторения тех же запросов на localhost. В этой среде запуск через `curl` не проверялся.

## 4. Готовый инструмент на localhost

Для первого шага использована [исходная версия](https://github.com/Nikfilk2030/mcp_server/tree/main/starter) с одним инструментом `ping`. Обе версии можно запустить из соответствующего каталога `starter` одними и теми же командами.

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

В ответах ниже JSON отформатирован для чтения.

### 1. Инициализация

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-curl","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Сервер вернул версию `2025-11-25`. В следующих запросах она указана в заголовке `MCP-Protocol-Version`.

### 2. Уведомление о готовности

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
content-type: application/json
content-length: 0
```

Сервер принял уведомление и вернул HTTP 202 с пустым телом. У уведомления нет `id`.

### 3. Список инструментов

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

### 4. Вызов ping

У `ping` в `inputSchema` нет обязательных параметров, поэтому в `arguments` передаю пустой объект `{}`.

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

## 6. Поиск аудитории на localhost

В `tools.py` функция `lookup_club_room` перебирает записи из `schedule.json` и сравнивает `club_id` с учётом регистра. При совпадении она возвращает `room`. Если совпадения нет, возвращает строку «Клуб не найден». В `server.py` поиск зарегистрирован рядом с `ping`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов после регистрации

Для приложения с поиском повторил `initialize` и `notifications/initialized` из раздела 4.

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/list","id":2}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 767

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

В списке есть `ping` и `lookup_club_room`. Для поиска нужен один обязательный строковый аргумент `club_id`.

### Поиск по `orbit`

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 135

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

### Поиск по `ORBIT`

```bash
curl -q -sS -i --noproxy '*' --max-time 15 http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
content-type: application/json
content-length: 175

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

Для `orbit` сервер вернул «Б-204», для `ORBIT` — «Клуб не найден». Оба вызова прошли без ошибки инструмента. Во втором случае в расписании нет точного совпадения.
