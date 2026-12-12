# Книжная полка
Учебная работа по вёрстке с Django, HTML и CSS по примеру Open Library (https://openlibrary.org/). Обложки выполнены средствами CSS.

## Запуск
Откройте терминал в папке с manage.py и выполните:
```
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
Адрес: http://127.0.0.1:8000/

## Статическая страница
В папке docs находится HTML-версия для GitHub Pages. Она не запускает Django. В Settings → Pages выберите Deploy from a branch, main и /docs.
