# Access to Internet

Windows (WinDivert, прозрачный перехват без изменения системного прокси) и Android (VpnService): доступ к сайтам, которые не открываются напрямую.

## Скачать

Последняя версия: https://github.com/vavil555/access-to-internet/releases/latest

- **Windows:** `Access-to-Internet-1.9.1-Windows.zip` — распаковать и запустить `Access to Internet.exe` (приложение само запросит права администратора). Внутри архива exe, WinDivert и README.
- **Android:** `Access-to-Internet-1.0.3.apk` (versionCode 4) и инструкция `Access-to-Internet-1.0.3-Android-README.txt`.

## Обновления

- **Windows:** кнопка «Проверить обновления…» читает `https://github.com/vavil555/access-to-internet/releases/latest/download/update.json`, скачивает файлы из Releases, проверяет SHA256 и заменяет их в папке программы. В `update.json` указываются `version` и `files` (`name`, `url`, `sha256`).
- **Android:** кнопка «Проверить обновления» в приложении читает `https://github.com/vavil555/access-to-internet/releases/latest/download/android-update.json`, скачивает APK из Releases, проверяет SHA256 и запускает системную установку. В `android-update.json` указываются `version` и `files` (`name`, `url`, `sha256`).

## Примечание

WinDivert может определяться антивирусами (например, Kaspersky Free) как RiskTool — это штатный драйвер прозрачного перехвата. При ручной загрузке архива антивирус может предложить подтвердить загрузку; автообновление скачивает только exe и антивирусом не блокируется.
