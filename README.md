# RateIT - Система рейтинга игроков

Полнофункциональный сервис для рейтинга игроков с системой авторизации, премиум-подпиской и базой данных.

## Технологии

### Frontend
- React 18 + TypeScript
- Vite
- Tailwind CSS + shadcn/ui
- Framer Motion (анимации)
- React Router
- React Query
- React Hook Form + Zod (валидация)

### Backend
- Node.js + Express
- MySQL
- JWT (аутентификация)
- Nodemailer (SMTP)
- bcrypt (хеширование паролей)

## Установка и запуск

### 1. Установка зависимостей

```bash
# Frontend зависимости
npm install

# Backend зависимости
cd server
npm install
```

### 2. Настройка переменных окружения

Скопируйте `.env.example` в `.env` и заполните данные:

```bash
cp .env.example .env
```

Отредактируйте `.env` файл с вашими данными:
- Database credentials (MySQL)
- SMTP credentials (Mail.ru)
- JWT secret

### 3. Инициализация базы данных

```bash
cd server
node init-db.js
```

Это создаст необходимые таблицы:
- `users` - пользователи
- `profiles` - профили пользователей
- `subscriptions` - подписки (премиум)

### 4. Запуск проекта

**Backend сервер:**
```bash
cd server
npm run dev
```

Сервер запустится на `http://localhost:3001`

**Frontend сервер:**
```bash
npm run dev
```

Фронтенд запустится на `http://localhost:8080`

## Функционал

### ✅ Реализовано

1. **Система авторизации**
   - Регистрация с валидацией
   - Подтверждение email через SMTP
   - Логин с JWT токенами
   - Защищенные маршруты

2. **База данных**
   - MySQL подключение
   - Безопасное хеширование паролей (bcrypt)
   - Защита от SQL-инъекций (prepared statements)

3. **Премиум система**
   - Страница оформления подписки
   - Визуальные отличия для премиум-аккаунтов
   - API для активации премиума

4. **Профиль пользователя**
   - Личный кабинет с статистикой
   - Рейтинг, уровень, винрейт
   - История матчей

5. **UI/UX**
   - Плавные анимации (Framer Motion)
   - Skeleton loaders
   - Адаптивный дизайн
   - Современный интерфейс

6. **Интеграция**
   - Все кнопки функциональны
   - Редиректы после логина
   - Модальные окна для подтверждения email

## API Endpoints

### Auth
- `POST /api/auth/register` - Регистрация
- `POST /api/auth/verify` - Подтверждение email
- `POST /api/auth/login` - Вход
- `GET /api/auth/me` - Текущий пользователь (требует токен)

### Subscription
- `GET /api/subscription/info` - Информация о подписке
- `POST /api/subscription/activate` - Активация премиума

## Структура проекта

```
RateIT/
├── src/
│   ├── components/     # React компоненты
│   ├── pages/          # Страницы приложения
│   ├── contexts/        # React Context (Auth)
│   ├── lib/             # Утилиты и API клиент
│   └── ...
├── server/
│   ├── routes/          # API маршруты
│   ├── middleware/      # Middleware (auth)
│   ├── db.js            # Подключение к БД
│   ├── mailer.js        # SMTP настройки
│   └── server.js        # Express сервер
├── .env                 # Переменные окружения
└── package.json
```

## Безопасность

- ✅ Хеширование паролей (bcrypt)
- ✅ Защита от SQL-инъекций
- ✅ JWT токены для аутентификации
- ✅ Валидация данных (Zod)
- ✅ CORS настройки
- ✅ Переменные окружения для секретов

## Разработка

Проект готов к разработке. Все основные функции реализованы и работают.

Для добавления новых функций:
1. Создайте API endpoint в `server/routes/`
2. Добавьте метод в `src/lib/api.ts`
3. Создайте компонент/страницу во фронтенде
4. Добавьте маршрут в `src/App.tsx`

## Лицензия

MIT
