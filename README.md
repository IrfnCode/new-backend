# Workorder Insera (Scraper Only)

Project ini hanya berisi:
- Scraping Insera
- Auto-login (termasuk TOTP)
- Kontrol browser dasar untuk bantu login/debug

Tidak ada fitur sync sheet, telegram, atau modul lain.

## Setup

1. Copy `config/credentials.example.json` menjadi `config/credentials.json`.
2. Isi kredensial Insera dan `totpSecret`.
3. Copy `.env.example` menjadi `.env`, isi `TARGET_URL`.
4. Install dependency:

```bash
npm install
```

5. Jalankan:

```bash
npm run start
```

## Endpoint utama

- `GET /api/config`
- `POST /api/config` (set `targetUrl`, `scrapeIntervalMs`)
- `POST /api/scrape` (manual scrape sekali)
- `POST /api/scrape/start` (mulai auto scrape)
- `POST /api/scrape/stop`
- `GET /api/scrape/status`

Browser + login:
- `POST /api/browser/start`
- `POST /api/browser/login`
- `POST /api/browser/auto-login`
- `GET /api/browser/auto-login`
- `POST /api/browser/clear-cache`

Hasil tersimpan di `data/workorders.json`.
