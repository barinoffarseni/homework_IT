# homework_IT

Учебный репозиторий: статический сайт и динамический сайт (Joomla + MariaDB + Caddy).

| Папка | Что это |
|---|---|
| `static _site/` | статический сайт: `index.html`, `gallery.html`, `audio.html`, `video.html` |
| `dynamic_site/` | динамический сайт в Docker: `docker-compose.yml`, `Caddyfile`, исходники в `client/` |

## Статический сайт

Открыть `static _site/index.html` в браузере.

## Динамический сайт

Чтобы запустить динамический сайт, напишите в терминале:

```bash
cd dynamic_site
docker compose up -d
```

Сайт откроется по адресу https://localhost. Остановить:

```bash
docker compose down
```
