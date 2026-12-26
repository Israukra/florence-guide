# Флоренция 2027 · Интерактивный аудиогид (PWA)

Готовый пакет для публикации на **GitHub Pages** и установки на Android как приложение (с GPS-трекингом, автогидом 45 м и 31 MP3-лекцией).

## Шаг 1. Загрузить на GitHub
1. Зайдите на [github.com](https://github.com) и нажмите **New repository**.
2. Назовите репозиторий, например `florence-guide`, выберите **Public** и нажмите **Create repository**.
3. Распакуйте `florence_pwa.zip` у себя на компьютере.
4. В репозитории нажмите **Add file → Upload files** и загрузите **содержимое папки `florence_pwa`** (чтобы `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, иконки и папка `audio/` лежали прямо в корне репозитория).
   *Примечание:* папка `audio/` весит ~21 МБ — если браузер ругается на объём при загрузке за один раз, загружайте её через Git (команды ниже) или загрузите MP3 двумя частями.
5. Нажмите **Commit changes**.

## Шаг 2. Включить GitHub Pages
1. Откройте **Settings → Pages**.
2. В разделе **Build and deployment → Source** выберите **Deploy from a branch**.
3. Выберите ветку `main` и папку `/ (root)`, нажмите **Save**.
4. Через 1–2 минуты сверху появится ссылка вида:
   `https://<ваш-логин>.github.io/florence-guide/`

## Шаг 3. Установить на Android
- **Самый быстрый способ (PWA):** откройте ссылку в Chrome на Android → меню `⋮` → **«Установить приложение»** (или «Добавить на главный экран»).
- **Если нужен `.apk`:** вставьте ту же ссылку на [pwabuilder.com](https://www.pwabuilder.com/) → **Package for Android** (TWA).

## Загрузка через терминал (если удобнее Git)
```bash
cd florence_pwa
git init
git add .
git commit -m "Florence 2027 PWA with audio guide"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/florence-guide.git
git push -u origin main
```
