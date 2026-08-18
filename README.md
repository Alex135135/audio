# Wedding Audio — Vercel

Статический проект с тремя MP3 для свадебных приглашений в Tilda.

## Размещение

1. Создайте новый пустой репозиторий на GitHub.
2. Загрузите в него всё содержимое этого архива:
   - `index.html`
   - `vercel.json`
   - папку `audio`
3. Откройте Vercel.
4. Нажмите **Add New → Project**.
5. Импортируйте созданный GitHub-репозиторий.
6. Framework Preset оставьте **Other**.
7. Build Command и Output Directory оставьте пустыми.
8. Нажмите **Deploy**.

После публикации Vercel выдаст домен, например:

`https://wedding-audio.vercel.app`

## Прямые ссылки

Подставьте свой домен Vercel:

### Виктор и Анна

`https://ВАШ-ДОМЕН.vercel.app/audio/let-me-entertain-you.mp3`

### Пётр и Екатерина

`https://ВАШ-ДОМЕН.vercel.app/audio/extreme-ways.mp3`

### Александр и Вероника

`https://ВАШ-ДОМЕН.vercel.app/audio/feel.mp3`

Каждая ссылка должна открывать встроенный аудиоплеер или начинать загрузку MP3, а не HTML-страницу.

## Что заменить в Tilda

В `tilda-code.html` найдите:

`PASTE_DIRECT_MP3_URL_HERE`

или:

`PASTE_TILDA_MUSIC_URL_HERE`

и замените на соответствующую прямую ссылку.

Пример:

```html
<audio id="weddingAudio"
       preload="metadata"
       loop
       playsinline
       style="display:none"
       src="https://wedding-audio.vercel.app/audio/feel.mp3">
</audio>
```

Музыку запускайте только после нажатия ENTER — браузеры блокируют автоматическое воспроизведение со звуком без действия пользователя.
