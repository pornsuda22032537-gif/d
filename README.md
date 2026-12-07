# Cloudflare Worker: CloakingFlow + Keitaro + Папки по доменах

## Структура архіву
- `src/index.js` — код Cloudflare Worker
- `wrangler.toml` — конфігурація воркера та змінні середовища
- `package.json` — залежності для деплою через Wrangler
- `global_domains_example/example.com/` — приклад структури глобальної папки на вашому сервері

## Де і що замінити
1. У файлі `wrangler.toml`:
   - `DOMAINS_ROOT_URL` — вкажіть URL вашої глобальної папки (наприклад, `https://files.site.com/global_domains`)
   - `KEITARO_DOMAIN` — вкажіть домен вашого Keitaro (наприклад, `tracker.site.com`)
   - `TDS_SECRET` — перевірте/замініть секретний ключ із кабінету CloakingFlow
2. У вашій глобальній папці для кожного домену створіть підпапку `<домен>/` і покладіть туди:
   - `white.html` (або `index.html`) — сторінка вайту для ботів
   - `keitaro_id.txt` — ідентифікатор (alias) кампанії в Keitaro (або `config.json` із полями `keitaro_id` та `cloakingflow_hash`)
