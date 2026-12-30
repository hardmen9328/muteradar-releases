# QuietGuard — releases & website

Публічний репозиторій релізів і сайту **QuietGuard** — локального DNS-фільтра для Android («Тиша під контролем»).

> Код застосунку лишається в приватному репозиторії. Тут публікуються тільки готовий підписаний APK, маніфест оновлень і сайт.

- 🌐 Сайт: https://hardmen9328.github.io/quietguard-releases/
- ⬇️ Завантаження: https://github.com/hardmen9328/quietguard-releases/releases/latest
- 🔒 Приватність: https://hardmen9328.github.io/quietguard-releases/privacy.html
- 🔄 Маніфест оновлень: https://hardmen9328.github.io/quietguard-releases/update.json

## Структура репозиторію

| Файл | Призначення |
|---|---|
| `index.html` | Головна сторінка сайту (GitHub Pages) |
| `privacy.html` | Політика приватності |
| `404.html` | Сторінка помилки |
| `assets/` | Іконка й зображення сайту |
| `update.json` | Підписаний маніфест останнього релізу, який читає застосунок |
| `update.schema.json` | Схема/опис полів маніфесту |
| `docs/RELEASE-CHECKLIST.md` | Покроковий чеклист публікації релізу для розробника |
| `docs/APP-UPDATE-CLIENT.md` | Дизайн клієнта оновлень у застосунку |

## Як працюють оновлення

1. APK кожної версії публікується у GitHub Releases, підписаний ключем розробника.
2. `update.json` містить версію, versionCode, посилання на APK, його SHA-256 і Ed25519-підпис маніфесту окремим ключем.
3. Застосунок перевіряє підпис маніфесту вбудованим публічним ключем, порівнює versionCode і лише показує користувачу «є нова версія». Жодного тихого встановлення.

## Плейсхолдери, які треба замінити перед публікацією

- `hardmen9328` — логін власника на GitHub (у всіх файлах пакета; в HTML він записаний як `hardmen9328` — замінювати разом з екрануванням).
- `<SHA256_APK_HEX_64>` — SHA-256 фінального підписаного APK в `update.json`.
- `<ED25519_SIGNATURE_BASE64>` — підпис маніфесту в `update.json`.
- `<YYYY-MM-DD>` — дата релізу в `update.json`.
- `apk_size_bytes: 0` — реальний розмір APK у байтах.

Деталі: `docs/RELEASE-CHECKLIST.md`.
