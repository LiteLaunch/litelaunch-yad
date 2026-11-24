# litelaunch-yad

Yandex Music downloader, a plugin (DLL) of [LiteLaunch](https://github.com/LiteLaunch/litelaunch)
(`yad <link>`). Lives in the launcher as the submodule `plugins/yad`.

- `yad.rs`: the native part, built into `yad.dll`. It checks the link, takes one from the
  clipboard, knows whether the token is saved, and starts the Python worker. It embeds the files below and
  unpacks them to `%APPDATA%\LiteLaunch\yad`.
- `yad.py`: the worker, run only for a download or for token work. It reports through LiteLaunch's tray icon.
- `ymd_fast.py`: runs the ymd CLI in-process with one keep-alive session, parallel tracks
  (`parallel_downloads`, default 3), a cover fetched once per album and decryption streamed to disk.
  11-track album: 53 s → 19 s, byte-identical files.
- `build_lib.py` and `requirements.txt`: install the dependencies into `lib` with pip.
- `icon.png` (results) and `yad.ico` (notifications: the launcher takes it from the data folder).

## Как получить токен

yad скачивает от вашего имени, поэтому ему нужен токен Яндекс Музыки — ключ, который выдаёт сам Яндекс
при входе в аккаунт. Пароль yad не видит, токен хранится на вашем компьютере зашифрованным (DPAPI).
Для скачивания в хорошем качестве нужна подписка Яндекс Плюс.

1. Откройте в браузере страницу входа (или выберите «Открыть вход в Яндекс» в `yad`):
   https://oauth.yandex.ru/authorize?response_type=token&client_id=23cabbbdc6cd418abb4b39c32c41195d
2. Войдите в аккаунт и разрешите доступ. Браузер перейдёт на адрес вида
   `https://music.yandex.ru/#access_token=y0_…&token_type=bearer&expires_in=…`
3. Скопируйте этот адрес целиком и вставьте в LiteLaunch после `yad ` — yad сам вынет из него токен и
   предложит его сохранить (Enter). Можно вставить и только токен: всё, что между `access_token=` и `&`.

**Адрес сразу меняется?** Сайт Яндекс Музыки быстро перенаправляет дальше и убирает токен из адреса.
Тогда до шага 1 откройте инструменты разработчика (F12), вкладку **Network** («Сеть») и включите замедление
сети (например, «Slow 3G»): так адрес с токеном продержится достаточно, чтобы его скопировать. Другие
способы получить токен описаны на [ym.marshal.dev](https://ym.marshal.dev/token/).

Токен действует около года. Сбросить сохранённый: `yad сбросить токен`.

Predecessor: the Flow Launcher plugin, [yad-flow-plugin](https://github.com/Slava-Gusak/yad-flow-plugin).

## Build

A `cdylib` against the launcher's SDK (`../../sdk`), so it is built inside the launcher's checkout:
`powershell -File scripts\build-plugins.ps1` there gives `target\plugins\out\<id>\<id>.dll`; the launcher loads it
from `%APPDATA%\LiteLaunch\plugins\<id>\`.
