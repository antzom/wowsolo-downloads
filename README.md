# WoW Solo 0.01

Локальный мир для одного игрока и друзей на Windows.  
A local world for solo play and friends on Windows.

## Загрузки / Downloads

| Пакет / Package | Размер / Size | Скачать / Download | SHA-256 |
| --- | ---: | --- | --- |
| Сервер и клиент / Server + client | 18.58 GB | [Torrent](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ServerClient-20261118.7z.torrent) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ServerClient-20261118.7z.sha256) |
| Только сервер / Server only · 0.1.20 Preview | 1.83 GB | [ZIP](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ServerOnly-Preview-0.1.20.zip) · [Torrent](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ServerOnly-Preview-0.1.20.zip.torrent) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ServerOnly-Preview-0.1.20.zip.sha256) |
| Только клиент / Client only | 17.78 GB | [Torrent](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ClientOnly-20261118.zip.torrent) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-ClientOnly-20261118.zip.sha256) |
| Графика / Graphics · 0.2.1 | 14.32 GB | [Torrent](https://github.com/antzom/wowsolo-downloads/releases/download/graphics-v0.2.1/WoWSolo-Graphics-0.2.1.zip.torrent) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/graphics-v0.2.1/WoWSolo-Graphics-0.2.1.zip.sha256) |
| Расы и классы / Race & class patch · 0.3.1 | 41 KB | [ZIP](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-RaceClass-Patch-0.3.1.zip) · [Torrent](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-RaceClass-Patch-0.3.1.zip.torrent) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-RaceClass-Patch-0.3.1.zip.sha256) |
| Патч «5000 ботов» / Bots5000 patch | 10 MB | [ZIP](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Bots5000-Patch.zip) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Bots5000-Patch.zip.sha256) |
| Восстановление рейда / Raid recovery patch | 13 MB | [ZIP](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-RaidRecovery-Patch.zip) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-RaidRecovery-Patch.zip.sha256) |
| Исправление аукциона / Auction patch · 0.1.1 | 13 MB | [ZIP](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Auction-0.1.1-Patch.zip) | [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Auction-0.1.1-Patch.zip.sha256) |

Для торрентов нужен активный раздающий. Размер в таблице относится к архиву.  
Torrent downloads require an active seeder. The sizes listed are for the archives.

## Установка / Setup

- **Сервер и клиент / Server + client.** Распакуйте архив целиком и запустите `WoWSolo-Setup-0.01.exe`. Extract the entire archive and run the installer.
- **Только сервер / Server only.** Распакуйте ZIP и запустите `WoWSolo-Server-Setup-0.01.exe`. Подключите отдельный клиент **Wrath of the Lich King 3.3.5a (12340)**. Extract the ZIP, run the server setup and use a separate **3.3.5a (12340)** client. [Инструкция RU](START_HERE_RU.md) · [EN guide](START_HERE_EN.md).
- **Графика / Graphics.** Дополнение для русского клиента 3.3.5a. Распакуйте ZIP целиком, запустите `WoWSolo-HD-Graphics-Setup.exe` и выберите модули. Для полного или частичного отката используйте `Client/.WoWSolo-Graphics/WoWSolo-Graphics-Uninstall.exe`. Optional pack for the Russian 3.3.5a client. The ZIP includes RU/EN guides and asset credits. [Описание и авторы / Release notes and credits](https://github.com/antzom/wowsolo-downloads/releases/tag/graphics-v0.2.1).
- **Патч «5000 ботов» / Bots5000 patch.** Для прежней установки с лаунчером 0.1.19. В серверной сборке 0.1.20 этот лимит уже включён. For launcher 0.1.19 installations. Server release 0.1.20 already includes this limit.

- **Расы и классы / Race & class patch.** Для русской сборки WoW Solo 3.3.5a. Выберите дополнительные сочетания и при желании включите наставницу в домах гильдий. В ZIP есть установщик с откатом и инструкция. For the Russian 3.3.5a build. Choose optional race/class combinations and a guild-house trainer. Setup and rollback are included.

- **Восстановление рейда / Raid recovery patch.** Для WoW Solo 0.01, в том числе с предыдущим патчем механик. Остановите сервер, распакуйте ZIP и запустите `WoWSolo-RaidRecovery-Setup.exe`. Для отката запустите `RaidRecoveryPatch/unins000.exe` из папки WoW Solo. Stop the server, extract the ZIP, then run the installer. To roll back, run `RaidRecoveryPatch/unins000.exe` from the WoW Solo folder. [Исходники / Source](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-RaidRecovery-Source.zip) · [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-RaidRecovery-Source.zip.sha256).

- **Исправление аукциона / Auction patch · 0.1.1.** Solomarket проверяет до десяти лотов за цикл раз в десять минут. Базовые цены сырья зависят от вида и уровня предмета. Выкуп ограничен 1,5 расчётной цены и ценой более дешёвого предложения Solomarket. Stop the server before running WoWSolo-Auction-0.1.1-Setup.exe from the ZIP. [Исходники / Source](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Auction-0.1.1-Source.zip) · [SHA-256](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-0.01-Auction-0.1.1-Source.zip.sha256).

[Материалы проекта / Media kit](https://github.com/antzom/wowsolo-downloads/releases/download/v0.01-downloads/WoWSolo-ByRutGame-Media.zip)
