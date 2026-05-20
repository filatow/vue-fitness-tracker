# Fitness Tracker MVP — План проекта

## Финальный стек

| Слой | Инструмент | Зачем |
|---|---|---|
| Фреймворк | **Nuxt 3** (включает Vue 3 + Nitro-сервер) | Клиент, SSR, API — всё в одном проекте |
| UI | **Nuxt UI** (Tailwind внутри) | Готовые компоненты: формы, модалки, селекты, тосты |
| State | **Pinia** | Глобальное состояние (авторизация, список упражнений) |
| БД | **SQLite** (файл, локально) | Нулевая настройка, идеально для MVP |
| ORM | **Drizzle ORM** | Type-safe доступ к БД из серверного кода |
| Авторизация | **nuxt-auth-utils** | Сессии в sealed cookies + встроенный `hashPassword()`/`verifyPassword()` на scrypt |
| Валидация | **Zod** | Одни схемы на клиенте и сервере |
| Email | **Resend** | Отправка письма подтверждения (бесплатно, без домена на старте) |
| Типизация | **TypeScript** | Сквозная типизация от БД до компонента |
| Хостинг | см. раздел «Хостинг» | — |

---

## Что такое ORM и зачем Drizzle

### ORM в двух словах

ORM (Object-Relational Mapping) — это прослойка между твоим JS/TS-кодом и базой данных. Вместо написания сырых SQL-запросов ты работаешь с объектами и функциями.

Без ORM (сырой SQL):
```sql
SELECT * FROM exercises WHERE user_id = 5 AND name LIKE '%пресс%';
```

С Drizzle ORM:
```ts
const results = await db
  .select()
  .from(exercises)
  .where(
    and(
      eq(exercises.userId, 5),
      like(exercises.name, '%пресс%')
    )
  );
// results уже типизирован как Exercise[]
```

### Что конкретно делает Drizzle в проекте

1. **Схема** — ты описываешь таблицы в TS-файле (`server/db/schema.ts`). Из неё Drizzle генерирует SQL-миграции и TypeScript-типы.
2. **Миграции** — команда `drizzle-kit generate` создаёт SQL-файлы для изменения структуры БД. `drizzle-kit migrate` применяет их. Это версионирование структуры БД.
3. **Запросы** — type-safe функции `select`, `insert`, `update`, `delete` вместо строковых SQL-запросов. Автодополнение в IDE, ошибки при компиляции вместо runtime.
4. **Типы** — из схемы автоматически генерируются TS-типы, которые ты используешь и в серверных роутах, и в клиентских компонентах.

### Почему Drizzle, а не Prisma

Drizzle легче (нет отдельного «клиента» на генерацию), его синтаксис ближе к SQL (ты видишь, что происходит), и он отлично работает с SQLite. Для твоего масштаба — идеальный баланс между удобством и прозрачностью.

---

## Схема базы данных

```
users
├── id            INTEGER PRIMARY KEY AUTOINCREMENT
├── email         TEXT UNIQUE NOT NULL
├── passwordHash  TEXT NOT NULL
├── isVerified    INTEGER DEFAULT 0  (SQLite не имеет boolean)
├── verifyToken   TEXT                (токен из email-ссылки)
├── createdAt     TEXT DEFAULT CURRENT_TIMESTAMP

exercises
├── id            INTEGER PRIMARY KEY AUTOINCREMENT
├── userId        INTEGER NOT NULL → users.id
├── name          TEXT NOT NULL
├── description   TEXT
├── format        TEXT NOT NULL ('reps' | 'timed')
├── createdAt     TEXT DEFAULT CURRENT_TIMESTAMP

exercise_logs
├── id            INTEGER PRIMARY KEY AUTOINCREMENT
├── userId        INTEGER NOT NULL → users.id
├── exerciseId    INTEGER NOT NULL → exercises.id
├── sets          TEXT NOT NULL  (JSON-строка: [{set: 1, reps: 12}, ...] или [{cycle: 1, seconds: 60}, ...])
├── performedAt   TEXT DEFAULT CURRENT_TIMESTAMP
```

Поле `sets` хранит JSON-строку — для MVP это проще, чем отдельная таблица `sets`. Когда дойдёшь до графиков, данные легко распарсить.

---

## Структура проекта (Nuxt 3)

```
fitness-tracker/
├── nuxt.config.ts
├── app.vue
├── pages/
│   ├── index.vue              — лендинг / редирект
│   ├── login.vue              — форма входа
│   ├── register.vue           — форма регистрации
│   ├── verify.vue             — страница подтверждения email (?token=xxx)
│   └── dashboard/
│       ├── index.vue          — основная страница (формы упражнений)
│       └── settings.vue       — смена пароля
├── components/
│   ├── ExerciseSearch.vue     — поиск + подсказки + кнопка выбора
│   ├── ExerciseForm.vue       — создание нового упражнения
│   ├── LogModal.vue           — модальное окно (подходы/циклы)
│   └── AppHeader.vue          — навигация, logout
├── composables/
│   ├── useExercises.ts        — логика работы с упражнениями
│   └── useAuth.ts             — обёртка над сессией
├── stores/
│   ├── auth.ts                — Pinia-стор авторизации
│   └── exercises.ts           — Pinia-стор упражнений
├── layouts/
│   ├── default.vue            — для авторизованных (header + sidebar)
│   └── auth.vue               — для login/register (минимальный)
├── middleware/
│   └── auth.ts                — редирект неавторизованных на /login
├── server/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── register.post.ts
│   │   │   ├── login.post.ts
│   │   │   ├── logout.post.ts
│   │   │   ├── session.get.ts
│   │   │   ├── verify.get.ts
│   │   │   └── change-password.post.ts
│   │   ├── exercises/
│   │   │   ├── index.get.ts       — список упражнений пользователя
│   │   │   ├── index.post.ts      — создание упражнения
│   │   │   └── search.get.ts      — поиск (query ?q=пресс)
│   │   └── exercise-logs/
│   │       └── index.post.ts      — сохранение выполненного упражнения
│   ├── db/
│   │   ├── index.ts               — инициализация Drizzle + SQLite
│   │   └── schema.ts              — схема таблиц
│   ├── middleware/
│   │   └── auth.ts                — серверный middleware: проверка сессии
│   └── utils/
│       ├── email.ts               — отправка через Resend
│       └── validation.ts          — Zod-схемы
├── drizzle/
│   └── migrations/                — SQL-миграции (генерируются автоматически)
├── drizzle.config.ts
└── .env
```

---

## Этапы разработки

### ✅ Этап 0: Инициализация проекта (2–3 часа) — ЗАВЕРШЕНО

> Фактически встал Nuxt **4.4.6** (структура `app/`), Vue 3.5.34, Nitro 2.13.4, Vite 7.3.3, Nuxt UI v3 (Tailwind v4 + Reka UI). План был написан под Nuxt 3 — концептуально совпадает, отличия только в путях: `app.vue`, `pages/`, `layouts/`, `components/`, `composables/`, `middleware/`, `assets/` живут внутри `app/`. `server/` и `public/` — в корне.

**📚 Материалы (для понимания того, что сделано):**

- [Nuxt — Directory Structure](https://nuxt.com/docs/guide/directory-structure/nuxt) — что куда складывать
- [Nuxt — `nuxt.config.ts`](https://nuxt.com/docs/api/nuxt-config) — справочник опций
- [Nuxt UI v3 — Installation (Nuxt)](https://ui.nuxt.com/getting-started/installation/nuxt) — почему нужен `assets/css/main.css` и `<UApp>`
- [Drizzle ORM — Get Started with SQLite](https://orm.drizzle.team/docs/get-started-sqlite-new) — `drizzle()`, `sqliteTable`, типы через `$inferSelect/$inferInsert`
- [Drizzle Kit — generate / migrate](https://orm.drizzle.team/docs/kit-overview) — версионирование схемы

**Что было сделано:**
1. `npx nuxi@latest init . -t minimal --no-gitInit --force` — создан Nuxt 4 проект
2. Установлены зависимости:
   - `@nuxt/ui` — UI-компоненты (Tailwind v4 + Reka UI)
   - `@pinia/nuxt` + `pinia` — state management
   - `drizzle-orm` + `better-sqlite3` — ORM + драйвер SQLite
   - `drizzle-kit` (dev) — CLI для миграций
   - `nuxt-auth-utils` — сессии + встроенный `hashPassword`/`verifyPassword` (scrypt, отдельный bcryptjs больше не нужен)
   - `zod` — валидация
   - `resend` — email
3. `nuxt.config.ts` — подключены модули, `css: ['~/assets/css/main.css']`, `runtimeConfig`
4. `app/assets/css/main.css` — `@import "tailwindcss"; @import "@nuxt/ui";`
5. `app/app.vue` — обёрнут в `<UApp>`
6. `server/db/schema.ts` — три таблицы (users, exercises, exercise_logs)
7. `server/db/index.ts` — синглтон Drizzle на `better-sqlite3`
8. `drizzle.config.ts` + `npx drizzle-kit generate && migrate` — БД создана в `data/fitness.db`
9. `app/layouts/{default,auth}.vue` — скелеты
10. `app/pages/index.vue` — заглушка с кнопками `/login` и `/register`
11. `.env` (с сгенерированным `NUXT_SESSION_PASSWORD`) и `.env.example`
12. Верификация: `npm run dev` → `http://localhost:3000` → HTTP 200, HTML содержит заголовок и кнопки.

---

### Этап 1: Регистрация и вход (1–2 дня)

**📚 Материалы перед стартом:**

- [Vue — Reactivity Fundamentals (`ref`, `reactive`)](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) — фундамент Composition API
- [Vue — Lifecycle Hooks (`onMounted`)](https://vuejs.org/guide/essentials/lifecycle.html) — для страницы `/verify`
- [Nuxt — Server directory (API routes)](https://nuxt.com/docs/guide/directory-structure/server) — `server/api/*.{get,post,put,delete}.ts`
- [Nuxt — Data Fetching (`useFetch`, `$fetch`, `useAsyncData`)](https://nuxt.com/docs/getting-started/data-fetching) — разница «GET в setup» vs «POST по событию»
- [Nuxt — Route Middleware (`defineNuxtRouteMiddleware`)](https://nuxt.com/docs/guide/directory-structure/middleware) — клиентский редирект на `/login`
- [Nuxt — Server Middleware](https://nuxt.com/docs/guide/directory-structure/server#server-middleware) — отличие от route middleware
- [Nuxt — Error Handling (`createError`)](https://nuxt.com/docs/getting-started/error-handling)
- [nuxt-auth-utils — README](https://github.com/atinux/nuxt-auth-utils) — `setUserSession`, `getUserSession`, `clearUserSession`, `hashPassword`, `verifyPassword`
- [Pinia — Core Concepts (`defineStore`, `storeToRefs`)](https://pinia.vuejs.org/core-concepts/)
- [Zod — Basic Usage](https://zod.dev/basics) — `z.object`, `safeParse`, переиспользование на клиенте и сервере
- [Resend — Send with Node.js](https://resend.com/docs/send-with-nodejs) — отправка письма верификации
- [Nuxt UI — Form](https://ui.nuxt.com/components/form), [Input](https://ui.nuxt.com/components/input), [Button](https://ui.nuxt.com/components/button) — компоненты для login/register

**Серверная часть:**
- `POST /api/auth/register` — принимает email + password. Валидация через Zod (email формат, пароль ≥ 8 символов). Хеширование пароля через `hashPassword()` (встроено в nuxt-auth-utils, scrypt). Генерация `verifyToken` (crypto.randomUUID). Сохранение в БД. Отправка email через Resend со ссылкой `/verify?token=xxx`.
- `GET /api/auth/verify` — находит пользователя по токену, ставит `isVerified = 1`, очищает токен. Сессия НЕ создаётся автоматически — пользователь идёт на /login.
- `POST /api/auth/login` — проверка email + password через `verifyPassword()`, проверка isVerified. Создание сессии через `setUserSession` из nuxt-auth-utils.
- `POST /api/auth/logout` — `clearUserSession`.
- `GET /api/auth/session` — `getUserSession`, вернуть данные пользователя или 401.

**Клиентская часть:**
- Страница `/register` — форма (email, пароль, подтверждение пароля). UInput, UButton из Nuxt UI. Отправка через `$fetch('/api/auth/register', { method: 'POST', body: {...} })`.
- Страница `/login` — форма (email, пароль). После успешного входа — `navigateTo('/dashboard')`.
- Страница `/verify` — при монтировании читает `?token` из URL, делает запрос к API, показывает результат.
- `middleware/auth.ts` — `defineNuxtRouteMiddleware`, проверяет сессию, редиректит на `/login`.

**Pinia store (auth.ts):**
- `user` — ref с данными пользователя или null
- `isLoggedIn` — computed
- `fetchUser()` — запрос к `/api/auth/session`
- `logout()` — запрос к `/api/auth/logout` + `navigateTo('/login')`

**Что изучишь:**
- Серверные роуты Nuxt (`server/api/`)
- `defineEventHandler`, `readBody`, `getQuery`, `createError`
- Разница между серверным middleware (`server/middleware/`) и route middleware (`middleware/`)
- `navigateTo`, `useRoute`, `useRouter`
- Nuxt UI: UForm, UFormGroup, UInput, UButton
- Pinia: defineStore, storeToRefs
- Lifecycle: `onMounted` (верификация на клиенте)

---

### Этап 2: Страница смены пароля (2–3 часа)

**📚 Материалы перед стартом:**

- [nuxt-auth-utils — `requireUserSession`](https://github.com/atinux/nuxt-auth-utils#hybrid-rendering) — компактная защита API-роутов без отдельного middleware
- [Nuxt — Server Middleware](https://nuxt.com/docs/guide/directory-structure/server#server-middleware) — глобальная защита группы роутов (альтернатива)
- [Zod — Schema methods (`pick`, `merge`, `extend`)](https://zod.dev/api?id=pickomit) — как переиспользовать «password» из регистрационной схемы
- [Nuxt UI — Alert](https://ui.nuxt.com/components/alert) — для отображения успеха/ошибки

**Серверная часть:**
- `POST /api/auth/change-password` — принимает текущий пароль и новый. Проверяет сессию через `requireUserSession(event)`, находит пользователя, сравнивает текущий пароль через `verifyPassword()`, обновляет хеш через `hashPassword()`.

**Клиентская часть:**
- Страница `/dashboard/settings` — форма (текущий пароль, новый пароль, подтверждение). UAlert для успеха/ошибки.

**Что изучишь:** серверный middleware для защиты API-роутов, переиспользование Zod-схем.

---

### Этап 3: Создание упражнений (0.5–1 день)

**📚 Материалы перед стартом:**

- [Vue — Computed Properties](https://vuejs.org/guide/essentials/computed.html) — для валидации формы (disabled, errors)
- [Vue — Component Basics (`props`, `emits`)](https://vuejs.org/guide/essentials/component-basics.html)
- [Vue — Component v-model](https://vuejs.org/guide/components/v-model.html) — `defineModel` (Vue 3.4+)
- [Pinia — State, Getters, Actions](https://pinia.vuejs.org/core-concepts/state.html) — глубже, чем «просто defineStore»
- [Nuxt — `useFetch` vs `$fetch`](https://nuxt.com/docs/getting-started/data-fetching#usefetch) — когда что
- [Drizzle — Select / Insert / Update](https://orm.drizzle.team/docs/select) — type-safe запросы
- [Nuxt UI — Select / Select Menu](https://ui.nuxt.com/components/select), [Textarea](https://ui.nuxt.com/components/textarea), [Input Number](https://ui.nuxt.com/components/input-number)

**Серверная часть:**
- `POST /api/exercises` — валидация (name обязательно, format — 'reps' | 'timed'), привязка к userId из сессии, INSERT в БД.
- `GET /api/exercises` — SELECT всех упражнений пользователя.

**Клиентская часть:**
- Компонент `ExerciseForm.vue`:
  - UInput для названия
  - UTextarea для описания
  - USelect для формата: [{ label: 'Подход/Повторения', value: 'reps' }, { label: 'Цикл/Время', value: 'timed' }]
  - UButton «Сохранить» — disabled пока форма невалидна
  - После сохранения — обновить список в Pinia store

**Pinia store (exercises.ts):**
- `exercises` — ref<Exercise[]>
- `fetchExercises()` — GET /api/exercises, заполнить store
- `addExercise(data)` — POST /api/exercises, добавить в массив

**Что изучишь:**
- `v-model` на компонентах Nuxt UI
- `computed` для валидации формы (кнопка активна / неактивна)
- `defineProps`, `defineEmits` — если выносишь форму в отдельный компонент
- Pinia actions и reactivity
- `useFetch` vs `$fetch`: `useFetch` — для GET в setup (SSR-friendly), `$fetch` — для POST по событию

---

### Этап 4: Поиск и логирование тренировки (1–2 дня)

**📚 Материалы перед стартом:**

- [Vue — Watchers (`watch`, `watchEffect`)](https://vuejs.org/guide/essentials/watchers.html) — реакция на ввод в поиске
- [Vue — List Rendering (`v-for` + `key`)](https://vuejs.org/guide/essentials/list.html) — список подсказок и подходов
- [Vue — Conditional Rendering (`v-if` / `v-else`)](https://vuejs.org/guide/essentials/conditional.html) — разная UI для `reps` и `timed`
- [Vue — Template Refs](https://vuejs.org/guide/essentials/template-refs.html) — фокус на поле ввода
- [Vue — `nextTick`](https://vuejs.org/api/general.html#nexttick) — после добавления подхода
- [Vue — Reactivity in Depth (когда теряется)](https://vuejs.org/guide/extras/reactivity-in-depth.html) — вложенные массивы/объекты
- [VueUse — `watchDebounced`](https://vueuse.org/shared/watchDebounced/) и [`useDebounceFn`](https://vueuse.org/shared/useDebounceFn/) — debounce для поиска
- [Nuxt UI — Modal](https://ui.nuxt.com/components/modal) — для лог-окна
- [Drizzle — `like` / `ilike`](https://orm.drizzle.team/docs/operators#like) — для поиска `%q%`

**Серверная часть:**
- `GET /api/exercises/search?q=пресс` — SELECT с LIKE '%q%', минимум 3 символа, лимит 10 результатов.
- `POST /api/exercise-logs` — валидация (exerciseId обязательно, sets — массив объектов), INSERT.

**Клиентская часть:**

Компонент `ExerciseSearch.vue`:
- UInput с `@update:model-value` + debounce (300ms)
- `watch` на значение поля: если ≥ 3 символов → `$fetch('/api/exercises/search?q=...')`
- Список подсказок (выпадающий) — рендерить через `v-for`, клик выбирает упражнение
- UButton «Выбрать» — disabled пока упражнение не выбрано
- Клик по кнопке → открыть модалку

Компонент `LogModal.vue`:
- `UModal` из Nuxt UI
- Props: `exercise` (выбранное упражнение, включая format)
- Если format === 'reps': поля «Подход №» (auto), «Повторения» (UInput type=number)
- Если format === 'timed': поля «Цикл №» (auto), «Время (сек)» (UInput type=number)
- Кнопка «Добавить подход/цикл» — push в реактивный массив
- Кнопка «Удалить» у каждого подхода
- Кнопка «Сохранить» — disabled пока массив пуст → POST /api/exercise-logs

**Что изучишь:**
- `watch` с debounce (можно через `watchDebounced` из VueUse или вручную через setTimeout)
- Динамические списки: `v-for` + `key` + реактивные массивы
- Условный рендеринг: `v-if` / `v-else` по формату упражнения
- UModal — как работают модалки в Vue (v-model для открытия/закрытия)
- `defineModel` (Vue 3.4+) или `v-model` + emit паттерн
- Вложенные реактивные объекты: массив подходов внутри ref

---

### Этап 5: Полировка (0.5–1 день)

**📚 Материалы перед стартом:**

- [Nuxt — Error Handling (`error.vue`, `clearError`, `showError`)](https://nuxt.com/docs/getting-started/error-handling)
- [Nuxt — SEO and Meta (`useHead`, `useSeoMeta`)](https://nuxt.com/docs/getting-started/seo-meta)
- [Nuxt — Layouts (`definePageMeta`)](https://nuxt.com/docs/guide/directory-structure/layouts)
- [Nuxt — Transitions (page и layout)](https://nuxt.com/docs/getting-started/transitions)
- [Vue — Transition / TransitionGroup](https://vuejs.org/guide/built-ins/transition.html) — анимации подсказок и подходов
- [Nuxt UI — Toast (`useToast`)](https://ui.nuxt.com/components/toast) — нотификации
- [Nuxt UI — Theme & Dark Mode](https://ui.nuxt.com/getting-started/theme) — тёмная тема через `useColorMode`

1. **Error handling:**
   - Серверные ошибки: `createError({ statusCode: 400, message: '...' })`
   - Клиентские: `useToast()` из Nuxt UI для нотификаций
   - Глобальный `error.vue` для 404/500

2. **Loading states:**
   - `useFetch` возвращает `{ data, pending, error }` — используй `pending` для спиннеров/скелетонов
   - UButton имеет prop `loading`

3. **SEO и meta:**
   - `useHead({ title: 'Дашборд' })` в каждой странице
   - `useSeoMeta` для описания

4. **Layouts:**
   - `layouts/default.vue` — хедер с навигацией (Дашборд, Настройки, Выход)
   - `layouts/auth.vue` — центрированная карточка для login/register
   - В `pages/login.vue`: `definePageMeta({ layout: 'auth' })`

5. **Тёмная тема:**
   - Nuxt UI поддерживает из коробки: `useColorMode()`

**Что изучишь:** layouts и `definePageMeta`, глобальная обработка ошибок, `error.vue`, `useHead`.

---

### Этап 6: Деплой (1 день)

**📚 Материалы перед стартом:**

- [Nuxt — Deployment Overview](https://nuxt.com/docs/getting-started/deployment) — Nitro билд, `.output/`
- [Nitro — Deployment Presets](https://nitro.build/deploy) — Docker, Node, Vercel, Cloudflare и др.
- [Nuxt — Runtime Config](https://nuxt.com/docs/guide/going-further/runtime-config) — `NUXT_*` env vars в проде
- [Drizzle — Migrations in production](https://orm.drizzle.team/docs/migrations) — как накатывать `drizzle/migrations` на проде
- [better-sqlite3 — File locations on deploy](https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md) — persistent volume, путь к БД
- [Resend — Production checklist (домены, sender)](https://resend.com/docs/dashboard/domains/introduction) — нужно при выходе из песочницы

(Подробности — в разделе «Хостинг» ниже)

1. Создание `Dockerfile`
2. Настройка переменных окружения (.env → хостинг)
3. Настройка SQLite: файл БД на persistent volume
4. Сборка: `npm run build` → `.output/`
5. Деплой на выбранный хостинг
6. Проверка: регистрация → email → вход → создание упражнения → лог тренировки

---

## Хостинг: варианты

### Вариант 1: Amvera Cloud (рекомендую для старта)

Российский PaaS, максимально простой деплой — git push и готово.

- Поддерживает Docker и Node.js напрямую
- Есть persistent storage для SQLite-файла
- Бесплатный тариф для MVP (с ограничениями)
- Сервера в России — минимальная задержка
- Деплой: привязываешь git-репозиторий, пишешь amvera.yml — всё

За: простейший деплой, сервера в РФ, бесплатный старт, SQLite работает из коробки с persistent volume.
Против: менее известен, меньше документации, чем у Yandex Cloud.

### Вариант 2: Yandex Cloud (Serverless Containers)

- Docker-контейнер с автоскейлингом
- Managed PostgreSQL (если решишь мигрировать с SQLite)
- Бесплатный пробный период с грантом
- Большая экосистема (S3, CDN, мониторинг)

За: крупный провайдер, много сервисов, пробный грант.
Против: сложнее для новичка (IAM, сети, Container Registry), persistent volume для SQLite настраивается через Object Storage или Compute VM. Для MVP — overkill.

### Вариант 3: Timeweb Cloud

Российский VPS-провайдер. Берёшь виртуалку, ставишь Node.js + PM2 + nginx.

За: дёшево (~150-300₽/мес за минимальную VPS), полный контроль, сервера в РФ.
Против: ручная настройка (nginx, SSL, PM2, firewall), нет автоскейлинга.

### Рекомендация

**Amvera** для максимально быстрого старта. Если хочешь показать на собеседовании знание Yandex Cloud — бери его, но заложи дополнительное время на настройку инфраструктуры. Timeweb — если хочешь опыт с настройкой Linux-сервера.

---

## Переменные окружения (.env)

```
# Сессии (nuxt-auth-utils)
NUXT_SESSION_PASSWORD=минимум-32-символа-случайная-строка

# Resend
RESEND_API_KEY=re_xxxxxxxx

# Адрес приложения (для ссылки в email)
APP_URL=http://localhost:3000

# БД (путь к файлу SQLite)
DATABASE_URL=file:./data/fitness.db
```

---

## Ключевые концепции Vue/Nuxt для собеседования, которые ты затронешь в проекте

| Концепция | Где в проекте |
|---|---|
| Composition API (ref, reactive, computed, watch) | Все компоненты |
| v-model на кастомных компонентах | ExerciseSearch, LogModal |
| defineProps / defineEmits / defineModel | Все дочерние компоненты |
| Lifecycle hooks (onMounted) | verify.vue, начальная загрузка |
| provide / inject | Можно использовать для темы или тостов |
| Slots | Layouts, модалки |
| Pinia (defineStore, storeToRefs) | auth store, exercises store |
| useFetch / useAsyncData / $fetch | Загрузка данных, отправка форм |
| Серверные роуты (Nitro) | Весь server/api/ |
| Route middleware | middleware/auth.ts |
| Server middleware | server/middleware/auth.ts |
| Layouts + definePageMeta | auth layout, default layout |
| SSR hydration | Всё приложение (ssr: true по умолчанию) |
| Error handling (createError, error.vue) | Валидация, 401, 404 |
| useHead / useSeoMeta | Каждая страница |
| Динамические классы и стили | Формы, кнопки, состояния |
| Transitions / TransitionGroup | Список подсказок, список подходов |
| v-for + key | Подсказки, подходы в модалке |
| v-if / v-show | Условный рендеринг по формату |
| Template refs | Фокус на поле ввода |
| nextTick | После обновления DOM |

---

## Порядок изучения (что читать параллельно с кодом)

1. **Перед началом:** Composition API guide (vuejs.org) — ref, reactive, computed, watch. Ты знаешь это из React (useState, useMemo, useEffect), так что пойдёт быстро.
2. **Этап 0:** Nuxt 3 directory structure, modules, nuxt.config.
3. **Этап 1:** Nuxt server routes, defineEventHandler, middleware (route + server), useFetch.
4. **Этап 2:** Nuxt UI forms, Zod integration.
5. **Этап 3:** Pinia — defineStore, getters, actions, storeToRefs, persistence.
6. **Этап 4:** Vue reactivity deep dive — когда reactivity «ломается» (замена массива, вложенные объекты), watch vs watchEffect.
7. **Этап 5:** Nuxt rendering modes (ssr, spa, hybrid), useHead, error handling.
8. **Этап 6:** Nuxt deployment, Nitro presets.

---

## Итого: минимальный набор для запуска

**npm-пакеты (dependencies):**
- `@nuxt/ui`
- `@pinia/nuxt`, `pinia`
- `drizzle-orm`, `better-sqlite3`
- `nuxt-auth-utils` (встроены `hashPassword`/`verifyPassword`)
- `zod`
- `resend`

**npm-пакеты (devDependencies):**
- `drizzle-kit`
- `@types/better-sqlite3`

**Внешние сервисы:**
- Resend (бесплатный аккаунт)
- Хостинг (Amvera / Yandex Cloud / Timeweb)

**Инструменты разработки:**
- Node.js 18+
- VS Code + Volar (расширение для Vue)
- Git
