# Инструкция по запуску RateIT

## Быстрый старт

### 1. Установка зависимостей

```bash
# Frontend
npm install

# Backend
cd server
npm install
cd ..
```

### 2. Настройка переменных окружения

Файл `.env` уже создан с вашими данными:
- База данных MySQL (sql301.infinityfree.com)
- SMTP Mail.ru (buzzdev@bk.ru)
- JWT секрет

### 3. Инициализация базы данных

```bash
npm run init-db
```

Или вручную:
```bash
cd server
node init-db.js
```

**Важно:** Убедитесь, что база данных `if0_41203512_rateit` существует на сервере MySQL.

### 4. Запуск проекта

**Терминал 1 - Backend:**
```bash
cd server
npm run dev
```

Backend будет доступен на `http://localhost:3001`

**Терминал 2 - Frontend:**
```bash
npm run dev
```

Frontend будет доступен на `http://localhost:8080`

## Проверка работы

1. Откройте `http://localhost:8080`
2. Перейдите на страницу регистрации (`/login`)
3. Зарегистрируйте нового пользователя
4. Проверьте почту для получения кода подтверждения
5. Введите код в модальном окне
6. Войдите в систему
7. Перейдите в профиль (`/profile`)

## Структура API

### Регистрация
```
POST /api/auth/register
Body: { email, password, username }
```

### Подтверждение email
```
POST /api/auth/verify
Body: { email, code }
```

### Вход
```
POST /api/auth/login
Body: { email, password }
Response: { token, user }
```

### Текущий пользователь
```
GET /api/auth/me
Headers: Authorization: Bearer <token>
```

### Премиум подписка
```
GET /api/subscription/info
POST /api/subscription/activate
Headers: Authorization: Bearer <token>
```

## Возможные проблемы

### Ошибка подключения к БД
- Проверьте, что MySQL сервер доступен
- Убедитесь, что база данных создана
- Проверьте credentials в `.env`

### Ошибка отправки email
- Проверьте SMTP настройки в `.env`
- Убедитесь, что пароль приложения правильный для Mail.ru

### CORS ошибки
- Убедитесь, что `FRONTEND_URL` в `.env` правильный
- Проверьте, что backend запущен на порту 3001

## Дополнительная информация

- Все пароли хешируются с помощью bcrypt
- JWT токены действительны 7 дней
- Коды подтверждения действительны 10 минут
- Премиум активируется на 1 месяц (для тестирования)

## Следующие шаги

1. Настройте платежную систему для реальной активации премиума
2. Добавьте функционал матчей и рейтинга
3. Реализуйте систему уведомлений
4. Добавьте больше статистики и аналитики
