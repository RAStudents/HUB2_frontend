# HUB2 — интерфейс платформы разметки

Исходники текущего интерфейса: app/templates — страницы Jinja2; app/static — CSS и JavaScript, включая редактор на canvas.

## Запуск

Интерфейс отображается сервером FastAPI. Запускаемый проект с этими же файлами находится в [HUB2_backend](https://github.com/RAStudents/HUB2_backend).

```bash
git clone https://github.com/RAStudents/HUB2_backend.git
cd HUB2_backend
uv sync
uv run uvicorn app.main:app --port 8765
```

Откройте http://localhost:8765 и зарегистрируйтесь. Требуется uv; установка и демо-данные описаны в README backend.

Чтобы применить изменения интерфейса из этого репозитория, скопируйте app/templates и app/static в соответствующие папки backend. Отдельной сборки фронтенда нет.

TASK.md и BASE_TASK.md сохранены как требования команды. Их наличие не означает, что все функции уже реализованы.
