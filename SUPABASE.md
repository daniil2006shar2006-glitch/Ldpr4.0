# Настройка базы данных Supabase

1. **Создайте проект** на [supabase.com](https://supabase.com) (Sign in → New project).

2. **Создайте таблицы.** В проекте откройте **SQL Editor** → **New query**, вставьте содержимое файла `supabase-schema.sql` и нажмите **Run**.

3. **Укажите ключи.** В разделе **Project Settings** → **API** скопируйте:
   - **Project URL**
   - **anon public** (ключ)

4. **Подключите к приложению.** Откройте файл `supabase-config.js` и вставьте:
   - `url`: ваш Project URL
   - `anonKey`: ваш anon public key

Пример:
```js
window.ldprSupabaseConfig = {
  url: 'https://xxxxxxxx.supabase.co',
  anonKey: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
};
```

После этого все данные (пользователи, волонтёры, мероприятия, заявки) хранятся **только в Supabase**. В браузере сохраняются лишь сессия входа и настройки интерфейса (тема, последний раздел).

При первом запуске старые ключи `ldpr_*` в localStorage автоматически удаляются.
