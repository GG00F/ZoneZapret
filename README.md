# ZoneZapret

Моя нативная сборка и движок на C++ поверх драйвера WinDivert. Писал с нуля под себя и подписчиков, чтобы всё работало быстро, без прослоек вроде Cygwin и лишней нагрузки на систему.

YouTube: [https://youtube.com/@ZoneTools](https://youtube.com/@ZoneTools)

---

## Что внутри

* **Свой движок (`bin/zonews.exe`)** — написан на чистом C++, компилируется в один компактный бинарник. Умеет резать пакеты по SNI, работать с TLS/HTTP, QUIC, голосовыми каналами Discord (RTC) и Telegram (MTProto).
* **Белый список РФ** — российские сайты (госсервисы, банки, маркетплейсы, карты, СМИ) зашиты в исключения и идут напрямую, чтобы ничего не тормозило. Свои домены можно докинуть в `lists/list-exclude.txt`.
* **14 профилей (`ALT 1` — `ALT 14`)** — разные комбинации стратегий (`fake`, `disorder2`, `multisplit`, разный TTL и точки разреза) под разных провайдеров.
* **`service.bat`** — консольное меню для установки в автозапуск, проверки статуса драйвера, сброса кэша DNS и полного удаления служб.

## Как пользоваться

1. Качаете архив из раздела **Releases** и распаковываете куда угодно (лучше в путь без русских букв, например `C:\ZoneZapret`).
2. Запускаете `general (ALT 1).bat` от имени администратора.
3. Если на вашем провайдере первый профиль не завел нужные сервисы — пробуете по очереди `ALT 2` — `ALT 14`.
4. Если нужно, чтобы всё запускалось само вместе с Windows — открываете `service.bat` и ставите службу.

*Примечание: перед запуском лучше закрыть другие похожие программы (GoodbyeDPI, обычный zapret и т.д.), иначе драйвер WinDivert не сможет нормально стартовать из-за конфликта.*

---

## English

Native C++ packet-processing engine and build based on the WinDivert driver. Written from scratch to keep things lightweight, fast, and free of heavy runtime layers like Cygwin.

YouTube: [https://youtube.com/@ZoneTools](https://youtube.com/@ZoneTools)

### What's included

* **Custom engine (`bin/zonews.exe`)** — pure C++ binary supporting SNI splitting, TLS/HTTP, QUIC, Discord voice (RTC), and Telegram (MTProto).
* **RU Whitelist** — local Russian services (banking, gov portals, marketplaces, media) are excluded from filtering by default so they connect directly without extra latency. You can add custom exclusions to `lists/list-exclude.txt`.
* **14 presets (`ALT 1` — `ALT 14`)** — different desync combinations (`fake`, `disorder2`, `multisplit`, various TTL values and split positions) to match different ISPs.
* **`service.bat`** — simple CLI manager to install/remove the background service, check driver status, and flush DNS cache.

### Usage

1. Download the archive from **Releases** and extract it to a folder without Cyrillic characters (e.g. `C:\ZoneZapret`).
2. Run `general (ALT 1).bat` as Administrator.
3. If the first preset doesn't work on your ISP, try `ALT 2` through `ALT 14`.
4. To run it automatically on Windows startup, open `service.bat` and install the service.

*Note: make sure to stop any other WinDivert-based tools (like GoodbyeDPI or original zapret) before running to avoid driver conflicts.*
