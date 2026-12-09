# 🛍 ERD — Інтернет-магазин одягу (Django + HTMX + Alpine.js)

## 🌟 Особливості проєкту

- **Сучасний стек технологій**: Django + HTMX + Alpine.js
- **Дві платіжні системи**: Stripe та Heleket (криптовалюта)
- **Контейнеризація за допомогою Docker** з PostgreSQL
- **Кастомізована модель користувача**
- **Захищені налаштування** (CSRF, HTTPS, Security Headers)

## 🚀 Запуск проєкту

### 1. Локальний запуск (без Docker)

1. Встановіть залежності:

```bash
python -m pip install -r requirements.txt
```

2. Створіть та активуйте віртуальне середовище:

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate    # Windows
```

3. Налаштуйте змінні середовища:

```text
# Заповніть .env власними значеннями (приклад .env наведено нижче)
```

4. Виконайте міграції:

```bash
python manage.py migrate
```

5. Створіть суперкористувача:

```bash
python manage.py createsuperuser
```

6. Запустіть сервер:

```bash
python manage.py runserver
```

### 2. Запуск на сервері (з SSL)

1. Підготуйте домен:
   - Налаштуйте DNS-запис для `domen.com`, спрямувавши його на вашу IP-адресу.

2. Налаштуйте `.env`:

```ini
SECRET_KEY='example'

POSTGRES_DB=enfdb
POSTGRES_USER=enfdb
POSTGRES_PASSWORD=enfdb
POSTGRES_HOST=localhost # db, якщо запускаєте на VPS
POSTGRES_PORT=5432

STRIPE_SECRET_KEY='example'
STRIPE_WEBHOOK_SECRET='example'

HELEKET_API_KEY='example'
HELEKET_SECRET_KEY='example'
```

3. Отримайте SSL-сертифікати за допомогою Certbot:

```bash
sudo certbot --nginx -d domen.com -d www.domen.com
```

4. Зберіть та запустіть контейнери:

```bash
docker-compose up --build -d
```

5. Зберіть статичні файли:

```bash
docker-compose exec web python manage.py collectstatic --no-input
```

## 🔒 Налаштування безпеки

Проєкт попередньо налаштований із використанням:

- Захисту CSRF
- Захищених cookies
- Security Headers
- HTTPS під час роботи через Docker

## 🌍 Доступ до сайту

- Локально: [http://localhost:8000](http://localhost:8000)
- У Docker з SSL: [https://domen.com](https://domen.com)

## ⚙️ Важливі налаштування з settings.py

```python
# Безпека
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
SECURE_BROWSER_XSS_FILTER = True

# База даних
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('POSTGRES_DB'),
        # ... інші параметри
    }
}

# Платіжні системи
STRIPE_SECRET_KEY = os.getenv('STRIPE_SECRET_KEY')
HELEKET_API_KEY = os.getenv('HELEKET_API_KEY')
```

## 🛠 Інструкція з деплою

[https://github.com/s6ptember/for-deploy-guide.git]
