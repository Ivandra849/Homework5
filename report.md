# Отчет по ДЗ 5

Я нарешал на 4

## 4. Готовый инструмент на localhost

- `initialize` \
Команда:
```
ivan@HomePC:~/Homework5/mcp_server/starter (main)$ curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d @requests/initialize.json
```
requests/initialize.json:
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {
            "name": "my-client",
            "version": "1.0.0"
        }
    }
}
```
Ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:04:18 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized` \
Команда:
```
ivan@HomePC:~/Homework5/mcp_server/starter (main)$ curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d @requests/notifications.json
```
requests/notifications.json:
```
{
    "jsonrpc": "2.0",
    "method": "notifications/intialized"
}
```
Ответ:
```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 20:04:57 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`
Команда:
```
ivan@HomePC:~/Homework5/mcp_server/starter (main)$ curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d @requests/tools_list.json
```
requests/tools_list.json:
```
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
}
```
Ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:07:09 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`
Команда:
```
ivan@HomePC:~/Homework5/mcp_server/starter (main)$ curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d @requests/ping.json
```
requests/ping.json:
```
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}
```
Ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:10:58 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: \
Поле properties - пустое, а список обязательных аргументов(required) - отсутсвует, значит можно передеать пустое поле с аргументами

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
