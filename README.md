Laravel Todo API REST API для управления задачами (To-Do List), разработанный на Laravel.

📋 Описание Простое и эффективное REST API для управления списком задач с полной поддержкой CRUD операций.

🚀 Быстрый старт Предварительные требования PHP 8.0 или выше

Composer

SQLite (или MySQL)

Установка Клонируйте репозиторий:

bash git clone https://github.com/yourusername/todo-api.git cd todo-api Установите зависимости:

bash composer install Настройте окружение:

bash cp .env.example .env Создайте файл базы данных SQLite:

bash touch database/database.sqlite Настройте .env файл:

env DB_CONNECTION=sqlite DB_DATABASE=/absolute/path/to/database/database.sqlite Сгенерируйте ключ приложения:

bash php artisan key:generate Запустите миграции:

bash php artisan migrate Запустите сервер разработки:

bash php artisan serve API будет доступен по адресу: http://localhost:8000/api

📖 Документация API Базовый URL text http://localhost:8000/api Модель задачи Поля задачи:

json { "id": 1, "title": "Task title", "description": "Task description", "status": "pending", "created_at": "2024-01-01T10:00:00.000000Z", "updated_at": "2024-01-01T10:00:00.000000Z" } Статусы задач pending - ожидает выполнения (значение по умолчанию)

in_progress - выполняется

completed - завершена

🔧 Эндпоинты API

Получить все задачи GET /tasks
Ответ:

json [ { "id": 1, "title": "First task", "description": "Description of first task", "status": "pending", "created_at": "2024-01-01T10:00:00.000000Z", "updated_at": "2024-01-01T10:00:00.000000Z" }, { "id": 2, "title": "Second task", "status": "completed", "description": null, "created_at": "2024-01-01T11:00:00.000000Z", "updated_at": "2024-01-01T12:00:00.000000Z" } ] 2. Создать задачу POST /tasks

Тело запроса:

json { "title": "New task", "description": "Task description (опционально)", "status": "pending" } Поля:

title (обязательно) - заголовок задачи

description (опционально) - описание задачи

status (опционально) - статус задачи

Ответ (201 Created):

json { "id": 3, "title": "New task", "description": "Task description", "status": "pending", "created_at": "2024-01-01T13:00:00.000000Z", "updated_at": "2024-01-01T13:00:00.000000Z" } 3. Получить конкретную задачу GET /tasks/{id}

Ответ:

json { "id": 1, "title": "First task", "description": "Description of first task", "status": "pending", "created_at": "2024-01-01T10:00:00.000000Z", "updated_at": "2024-01-01T10:00:00.000000Z" } Ошибки:

404 Not Found - если задача не найдена

Обновить задачу PUT /tasks/{id}
Тело запроса:

json { "title": "Updated title", "description": "Updated description", "status": "in_progress" } Поля (все опциональны при обновлении):

title - заголовок задачи

description - описание задачи

status - статус задачи

Ответ:

json { "id": 1, "title": "Updated title", "description": "Updated description", "status": "in_progress", "created_at": "2024-01-01T10:00:00.000000Z", "updated_at": "2024-01-01T14:00:00.000000Z" } 5. Удалить задачу DELETE /tasks/{id}

Ответ (200 OK):

json { "message": "Task deleted successfully" } Ошибки:

404 Not Found - если задача не найдена

📝 Примеры запросов с cURL Получить все задачи bash curl http://localhost:8000/api/tasks Создать задачу bash curl -X POST http://localhost:8000/api/tasks
-H "Content-Type: application/json"
-d '{ "title": "Learn Laravel", "description": "Study Laravel framework for backend development", "status": "in_progress" }' Получить задачу по ID bash curl http://localhost:8000/api/tasks/1 Обновить задачу bash curl -X PUT http://localhost:8000/api/tasks/1
-H "Content-Type: application/json"
-d '{ "title": "Learn Laravel API Development", "status": "completed" }' Удалить задачу bash curl -X DELETE http://localhost:8000/api/tasks/1 ⚠️ Валидация Создание задачи title - обязательное поле, строка, максимум 255 символов

description - опциональное поле, строка

status - опциональное поле, одно из: pending, in_progress, completed

Обновление задачи Все поля опциональны, но при их наличии применяются те же правила валидации.

Пример ошибки валидации json { "message": "Validation error", "errors": { "title": ["The title field is required."], "status": ["The status must be one of: pending, in_progress, completed."] } } Статус код: 422 Unprocessable Entity