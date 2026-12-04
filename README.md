# Киноадвент 2026

Одна страница: `index.html`, без сборки и зависимостей.

- `index.html?all=1` — режим предпросмотра, все окошки открыты.
- Отметки хранятся в localStorage браузера (у каждого устройства свои).

## Хостинг бесплатно

### Вариант 1 — Netlify Drop (2 минуты, без git)
1. Зарегистрироваться на https://app.netlify.com (бесплатно).
2. Открыть https://app.netlify.com/drop и перетащить папку `advent-calendar`.
3. Site configuration → Change site name → например `nash-kinoadvent` → адрес `https://nash-kinoadvent.netlify.app`.
4. Обновить: Deploys → перетащить папку ещё раз.

### Вариант 2 — GitHub Pages (навсегда, через git)
```bash
cd ~/advent-calendar
git init && git add . && git commit -m "Kinoadvent 2026"
gh repo create kinoadvent --public --source=. --push
gh api -X POST repos/{owner}/kinoadvent/pages -f "source[branch]=main" -f "source[path]=/"
```
Адрес: `https://<логин>.github.io/kinoadvent/` (появится через 1–2 минуты).

### Вариант 3 — Cloudflare Pages
dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets → перетащить папку.
Адрес вида `https://kinoadvent.pages.dev`.
