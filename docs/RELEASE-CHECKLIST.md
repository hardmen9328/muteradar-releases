# Чеклист публікації релізу QuietGuard

Для Сергія. Код лишається приватним, публічно виходять тільки APK, маніфест і сайт.
Плейсхолдер `hardmen9328` всюди замінити на свій логін GitHub.

## 0. Одноразова підготовка

- [ ] Двофакторна автентифікація на GitHub увімкнена.
- [ ] Резервна копія ключа підпису APK поза GitHub зроблена й перевірена (зашифрований архів, дві копії, паролі в менеджері паролів). Secrets назад не читаються.
- [ ] Згенерувати **окремий** Ed25519-ключ тільки для підпису маніфесту `update.json` (не ключ APK!):

```sh
openssl genpkey -algorithm ed25519 -out quietguard-manifest-private.pem
openssl pkey -in quietguard-manifest-private.pem -pubout -out quietguard-manifest-public.pem
```

- [ ] Приватний ключ маніфесту: зашифрований бекап у двох місцях, пароль окремо в менеджері паролів. У git його НЕ класти — ні в приватний, ні в публічний репозиторій.
- [ ] Публічний ключ маніфесту вбудувати в застосунок (див. `APP-UPDATE-CLIENT.md`) і зберегти копію в цьому репозиторії як `docs/manifest-public-key.pem` для прозорості.

## 1. Створити публічний репозиторій

- [ ] GitHub → New repository → назва `quietguard-releases`, **Public**, без README (пакет уже містить свій).
- [ ] Завантажити вміст пакета в корінь репозиторію (index.html, privacy.html, 404.html, assets/, update.json, update.schema.json, docs/, README.md), замінивши `hardmen9328` на свій логін.
- [ ] Settings → Pages → Source: Deploy from a branch → гілка `main`, папка `/ (root)` → Save.
- [ ] Дочекатися публікації й відкрити https://hardmen9328.github.io/quietguard-releases/ у приватному вікні браузера (без логіна): сайт має відкриватися анонімно.
- [ ] Перевірити privacy.html і що кнопка завантаження веде на Releases.

## 2. Підготувати APK

- [ ] Версія піднімається тільки після тесту на телефоні, по порядку.
- [ ] Зібрати й підписати APK у приватному репозиторії через GitHub Actions (ключ у Secrets).
- [ ] Встановити підписаний APK поверх попередньої версії на своєму телефоні, перевірити Play Protect і базовий сценарій.
- [ ] Порахувати SHA-256 і розмір:

```sh
sha256sum QuietGuard-X.Y.Z.apk
stat -c%s QuietGuard-X.Y.Z.apk
```

## 3. Опублікувати реліз на GitHub

- [ ] Releases → Draft a new release → тег `vX.Y.Z` (наприклад `v0.4.5`), назва `QuietGuard X.Y.Z`.
- [ ] Опис релізу трьома мовами коротко + SHA-256 APK у тексті.
- [ ] Прикріпити файл `QuietGuard-X.Y.Z.apk` саме з такою назвою (вона вказана в `apk_url` маніфесту).
- [ ] Publish release.
- [ ] Перевірити анонімне завантаження: у приватному вікні відкрити посилання на APK — має качатися без логіна.

## 4. Заповнити й підписати update.json

- [ ] Оновити поля: `version`, `versionCode`, `apk_url`, `apk_size_bytes`, `sha256`, `notes_uk/en/pl`, `released_at`.
- [ ] Підписати маніфест. Підписується канонічний JSON **без поля `signature`**: ключі відсортовані, без пробілів, UTF-8. Скрипт:

```sh
python3 - <<'PY'
import json
d = json.load(open('update.json'))
d.pop('signature', None)
open('update.canonical.json','wb').write(
    json.dumps(d, sort_keys=True, separators=(',',':'), ensure_ascii=False).encode())
PY
openssl pkeyutl -sign -inkey quietguard-manifest-private.pem -rawin \
  -in update.canonical.json -out update.sig
base64 -w0 update.sig
```

- [ ] Вставити результат base64 у поле `signature` файла `update.json`.
- [ ] Перевірити підпис публічним ключем перед комітом:

```sh
openssl pkeyutl -verify -pubin -inkey quietguard-manifest-public.pem -rawin \
  -in update.canonical.json -sigfile update.sig
```

- [ ] Закомітити оновлений `update.json` у `main`. Pages підхопить його автоматично.
- [ ] Перевірити анонімно: https://hardmen9328.github.io/quietguard-releases/update.json відкривається без логіна і містить нові дані (може бути затримка кешу Pages у кілька хвилин).

## 5. Фінальна перевірка

- [ ] Стара версія застосунку на телефоні бачить «є нова версія» (коли клієнт оновлень буде реалізовано).
- [ ] Завантаження з сайту й з Releases працює анонімно.
- [ ] SHA-256 скачаного APK збігається з маніфестом.
- [ ] Ключі (APK і маніфесту) ніде не засвітилися: перевірити git-історію публічного репозиторію.

## Пізніше

- [ ] Автооновлення списку HaGeZi тим самим механізмом: окремий файл списку + підпис тим самим ключем маніфесту.
- [ ] Власний домен для Pages, коли буде готовий; адреса маніфесту в застосунку має бути на домені, який контролює розробник.
