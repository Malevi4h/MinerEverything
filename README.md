<div align="center">

<img src="logo.png" width="96" height="96" alt="Miner Everything">

# Miner Everything

**Автоматический фарм Twitch Drops, баллов канала, квестов Discord Orbs, карточек Steam и массовая продажа на Steam Market в одном окне**

*All-in-one portable Windows app for Twitch Drops, Channel Points, Discord Orbs, Steam Cards, and bulk Steam Market selling*

<p>
  <a href="https://github.com/Malevi4h/MinerEverything/releases/latest">
    <img src="https://img.shields.io/github/v/release/Malevi4h/MinerEverything?style=flat-square&label=Release&color=00e5ff&labelColor=101520" alt="Latest Release">
  </a>
  <a href="https://github.com/Malevi4h/MinerEverything/releases">
    <img src="https://img.shields.io/github/downloads/Malevi4h/MinerEverything/total?style=flat-square&label=Downloads&color=2bd576&labelColor=101520" alt="Total Downloads">
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-00b8d4?style=flat-square&labelColor=101520" alt="Windows 10 / 11 x64">
  <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20WebView2-e4a853?style=flat-square&labelColor=101520" alt="Rust + WebView2">
  <img src="https://img.shields.io/badge/Portable-Single%20.exe-68a8e8?style=flat-square&labelColor=101520" alt="Portable Single .exe">
</p>

**[⬇ Скачать / Download](https://github.com/Malevi4h/MinerEverything/releases/latest) · [Русский](#русский) · [English](#english)**

</div>

---

## Русский

**Miner Everything** - лёгкое портативное приложение для Windows в одном файле `MinerEverything.exe` (~8 МБ на Rust). Без скачивания видео стримов, без установки тяжёлых игр и без лишних папок рядом с программой.

### Модули программы

| Модуль | Назначение | Что внутри |
| :--- | :--- | :--- |
| **Twitch Drops и баллы** | Дропы и баллы канала без видео | Очередь приоритетов и избранное, автопереключение стримов, отдельный блок платных подписок, значок привязки аккаунта на карточке, автосбор бонусных сундуков и Моментов, просмотр в простое и расписание |
| **Discord Orbs** | Игровые ПК-квесты Discord | Поиск по базе игр Discord, синхронизация ПК-квестов, принятых с телефона, очередь квестов, таймеры (`15 мин`, `30 мин`, `Вручную`) и чистая остановка с удалением временных файлов |
| **Steam Cards** | Фарм коллекционных карточек Steam | Умная ротация до 32 игр одновременно, несколько режимов работы, защита возврата (`< 2 ч`), скрытие игр, звуковой сигнал при выпадении карточки |
| **Steam Market** | Массовая продажа предметов Steam | Встроенный чистый Инвентарь, Торговая площадка и История продаж, фильтр `Только продаваемые` по умолчанию, группировка дубликатов, массовый выбор, живые цены, графики истории, `Мгновенная продажа` и `Автопродажа` с подтверждением в Steam Guard Mobile |

### Что ещё удобно

- **Главная и Аналитика** - на Главной собраны активные дропы из очереди и избранного, последняя игра Discord Orbs, карточки Steam и живая лента **Недавно проданные** со Steam Market. В Аналитике находятся карточки всех 4 систем, общий график фарма за `7 / 14 / 30` дней и история дропов с экспортом в CSV.
- **Единый вход в Steam** - достаточно войти один раз на любой вкладке, и сессия сразу подключается и к Steam Cards, и к Steam Market.
- **Игровой режим** - программа автоматически ставит фарм карточек Steam или квестов Discord на паузу, пока запущена ваша игра.
- **Тихая работа в фоне** - запуск свёрнутым в трей, автозапуск с Windows, звуковые и системные уведомления, удобные резервные копии и обновление в один клик с проверкой `SHA-256`.

### Установка и запуск

1. Скачайте последний `MinerEverything.exe` со страницы [Releases](https://github.com/Malevi4h/MinerEverything/releases/latest).
2. Запустите файл - программа сразу откроет рабочее окно (рядом ничего не распаковывается).
3. Войдите в Twitch и/или Steam прямо внутри интерфейса.

> [!NOTE]
> **Требования:** Windows 10 / 11 (64-bit) и WebView2 Runtime (обычно уже установлен в Windows). Для работы **Discord Orbs** держите запущенным клиент Discord, для **Steam Cards** - клиент Steam.

<details>
<summary><b>Частые вопросы (FAQ)</b></summary>

<br>

- **Где хранятся настройки и история?**  
  В папке `%APPDATA%\TwitchDropsMiner`. Быстро открыть её можно кнопкой `Открыть папку данных` в разделе **Настройки → Система**.
- **Сохраняются ли пароли?**  
  Нет. Вход идёт напрямую через официальные страницы Twitch и Steam, а локальные сессии дополнительно шифруются средствами Windows DPAPI.
- **Как обновиться до новой версии?**  
  Нажмите кнопку `Проверить обновления` внизу левого меню - программа сама скачает свежий релиз, проверит контрольную сумму `SHA-256` и аккуратно обновится.

</details>

---

## English

**Miner Everything** is a lightweight, portable Windows app bundled into a single `MinerEverything.exe` (~8 MB, built with Rust). No stream video is downloaded, no full games need to be installed, and no extra runtime folder clutters your directory.

### Modules

| Module | Purpose | Highlights |
| :--- | :--- | :--- |
| **Twitch Drops & Points** | Drops and channel points without video | Priority queue and favorites, automatic channel switching, collapsed paid-sub section, inline account link icon on cards, auto-claim for bonus chests and Moments, idle watch, and time scheduler |
| **Discord Orbs** | Discord desktop game quests | Searchable Discord game catalog, sync for PC quests accepted on mobile, quest queue, built-in timers (`15 min`, `30 min`, `Manual`), and clean stop that removes temp files |
| **Steam Cards** | Steam trading card farming | Smart batch rotation up to 32 simultaneous games, multiple farming modes, refund guard (`< 2h`), game exclusions, and card drop sound alerts |
| **Steam Market** | Bulk selling on Steam Market | Clean built-in Inventory, Community Market, and Sold History, default `Marketable only` filter, duplicate grouping, bulk selection, live prices, price history charts, `Instant Sell`, and `Auto-Sell` with native Steam Guard Mobile confirmation |

### Everyday Extras

- **Home & Analytics** - Home shows active drops from your queue and favorites, your last Discord Orbs game, Steam games with remaining cards, and a live **Recently Sold** Steam Market feed. Analytics brings together summary cards for all 4 systems, a unified `7 / 14 / 30`-day activity chart, and drop history with CSV export.
- **Unified Steam Sign-In** - sign in once from any tab to connect both Steam Cards and Steam Market at the same time.
- **Game Mode** - automatically pauses Steam Cards or Discord Orbs while you are actively playing a game.
- **Quiet Background Operation** - start minimized to tray, optional Windows autostart, sound and desktop alerts, ZIP backups, and one-click GitHub updates verified with `SHA-256`.

### Installation

1. Download the latest `MinerEverything.exe` from [Releases](https://github.com/Malevi4h/MinerEverything/releases/latest).
2. Run the executable - the interface opens directly with no extra folders created next to it.
3. Sign in to Twitch and/or Steam directly inside the app.

> [!NOTE]
> **Requirements:** Windows 10 / 11 (64-bit) with WebView2 Runtime (preinstalled on modern Windows). Keep the **Discord** desktop app running for Discord Orbs and the **Steam** desktop client running for Steam Cards.

<details>
<summary><b>FAQ</b></summary>

<br>

- **Where are settings and history stored?**  
  In `%APPDATA%\TwitchDropsMiner`. You can open it directly via `Open data folder` in **Settings → System**.
- **Are passwords saved anywhere?**  
  No. Sign-in runs directly through the official Twitch and Steam login pages, and stored sessions are protected with Windows DPAPI.
- **How do I update?**  
  Click `Check for Updates` at the bottom of the left sidebar - the app downloads the latest release, verifies its `SHA-256` checksum, and updates in place.

</details>
