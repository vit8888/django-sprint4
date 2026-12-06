# Блогикум

Финальный проект спринта 4. Для локального запуска нужен Python 3.12.

## Запуск в Windows

Выполните из корня репозитория в PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe blogicum/manage.py migrate
.\.venv\Scripts\python.exe blogicum/manage.py runserver
```

Сайт откроется по адресу [http://127.0.0.1:8000/](http://127.0.0.1:8000/).
Создать администратора можно командой `python blogicum/manage.py createsuperuser`
из активированного виртуального окружения.

Для загрузки демонстрационных данных выполните `python blogicum/manage.py loaddata db.json`.
Письма при сбросе пароля сохраняются в `blogicum/sent_emails/`.

## Проверки

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m flake8 blogicum
```
