# AEGIS Mini App

Prototype monitor surface for AEGIS, prepared as a Telegram Mini App.

## Deploy

- `index.html` is the current v2 surface.
- `index-v1.html` is the preserved earlier version.
- Enable GitHub Pages from `main` / root.
- Set Telegram Menu Button with BotFather: `/setmenubutton`, then the Pages URL.

## Behavior

- Loads Telegram Web App SDK.
- Uses Telegram theme variables when opened inside WebView.
- `MainButton` closes the app.
- Action buttons call `Telegram.WebApp.sendData(...)`; in local preview they show a toast.
- Data is embedded from `AEGIS-MultiAgent/reports/fallback_live.json` and `kenari_heavy_health.json`.

No keys, tokens or account data are included.
