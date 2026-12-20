# ДЗ 5. MCP-сервер для поиска аудитории

[Отчёт на 6 баллов](report.md) · [Реализация поиска](starter/tools.py) · [Регистрация инструментов](starter/server.py) · [Условие и шкала](https://github.com/Nikfilk2030/mcp_server)

Сервер читает [расписание](starter/schedule.json) и ищет клуб по точному значению `club_id`. Регистр имеет значение.

| Вызов | Результат |
| --- | --- |
| `ping()` | `pong` |
| `lookup_club_room("orbit")` | `Б-204` |
| `lookup_club_room("ORBIT")` | `Клуб не найден` |

## Запуск и тесты

Выполните из корня репозитория с Python 3.14.

```bash
cd starter
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Адрес MCP-сервера — `http://127.0.0.1:8000/mcp`. В [отчёте](report.md) приведены команды для второго терминала и результаты проверки через Starlette TestClient.

## Сдача

[Отчёт](report.md) и [исходный код с тестами](starter/) соответствуют разделам 4 и 6 [исходного задания](https://github.com/Nikfilk2030/mcp_server#сдача).
