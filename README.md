# Access to Internet

Windows (WinDivert, прозрачный перехват без изменения системного прокси) и Android (VpnService): доступ к сайтам, которые не открываются напрямую.

## Скачать

Последняя версия: https://github.com/vavil555/access-to-internet/releases/latest

- **Windows:** `Access-to-Internet-1.9.1-Windows.zip` — распаковать и запустить `Access to Internet.exe` (приложение само запросит права администратора). Внутри архива exe, WinDivert и README.
- **Android:** `Access-to-Internet-1.9.1.apk` и инструкция `Access-to-Internet-1.9.1-Android-README.txt`.

## Обновления

Windows-версия проверяет обновления кнопкой «Проверить обновления…» по адресу:
`https://github.com/vavil555/access-to-internet/releases/latest/download/update.json`

Файлы скачиваются из Releases, проверяются по SHA256 и заменяются в папке программы. В `update.json` указываются `version` и `files` (`name`, `url`, `sha256`).

## Примечание

WinDivert может определяться антивирусами (например, Kaspersky Free) как RiskTool — это штатный драйвер прозрачного перехвата. При ручной загрузке архива антивирус может предложить подтвердить загрузку; автообновление скачивает только exe и антивирусом не блокируется.
