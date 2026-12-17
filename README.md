# Miner Everything

**[Русский](#русский) | [English](#english)**

---

## Русский

**Miner Everything** - компактное приложение для Windows, которое объединяет автоматический фарм **Twitch Drops**, **баллов канала**, квестов **Discord Orbs** и **коллекционных карточек Steam** в одном окне. Программа не загружает видео стримов и не требует установки тяжёлых игр.

### Возможности

- **Twitch Drops и баллы канала**
  - Автоматический фарм активных кампаний по вашей очереди приоритетов и списку избранных игр.
  - Работа без загрузки видеопотока: минимальная нагрузка на процессор и сеть.
  - Автоматическое переключение канала, если стример завершил эфир или сменил категорию.
  - Отдельный блок для кампаний, требующих платную подписку Twitch.
  - Автоматический сбор бонусных сундуков и баллов канала, включая автопереключение на онлайн-каналы из подписок во время простоя.
  - Планировщик работы по расписанию и история полученных наград с экспортом в CSV.

- **Discord Orbs**
  - Выполнение игровых ПК-квестов Discord через лёгкое окно-заглушку без установки самих игр.
  - Поиск по актуальной базе игр Discord, выбор исполняемого файла и таймеры (15 мин, 30 мин или вручную).
  - Синхронизация квестов с десктопным клиентом Discord, в том числе для ПК-квестов, принятых с телефона.

- **Steam Cards**
  - Автоматический фарм коллекционных карточек Steam через локальный клиент Steam без скачивания игр.
  - Защита окна возврата: опция пропуска игр с наигранным временем меньше 2 часов.
  - Чёрный список игр, настройка интервала проверки и одновременного фарма.

- **Удобство работы**
  - Главная панель с краткой сводкой по всем модулям и общим графиком активности.
  - Один исполняемый файл `MinerEverything.exe` (служебные файлы хранятся отдельно в `%LOCALAPPDATA%`, папка с программой остаётся чистой).
  - Сворачивание в системный трей, автозапуск с Windows и встроенная проверка обновлений через GitHub Releases.

### Установка и запуск

1. Скачайте последний `MinerEverything.exe` со страницы [Releases](https://github.com/Malevi4h/MinerEverything/releases/latest).
2. Запустите файл. При первом старте программа подготовит рабочее окружение и откроет интерфейс.
3. Войдите в нужные сервисы (Twitch / Steam) прямо в окне программы.

> **Требования:** Windows 10/11 (64-bit). Для Discord Orbs нужен запущенный клиент Discord на ПК, для Steam Cards нужен запущенный клиент Steam.

---

## English

**Miner Everything** is a lightweight Windows desktop application that brings **Twitch Drops**, **Channel Points**, **Discord Orbs** quests, and **Steam trading cards** farming together in a single window. It works without downloading stream video or installing full games.

### Features

- **Twitch Drops & Channel Points**
  - Automatically farms active drop campaigns based on your priority queue and favorite games.
  - No video playback: uses lightweight watch heartbeats for minimal CPU and bandwidth usage.
  - Automatically switches channels when a streamer goes offline or changes categories.
  - Separates paid Twitch subscription drop campaigns into their own collapsible section.
  - Auto-claims channel point bonus chests and can automatically switch to farming points on live followed channels while idle.
  - Built-in time scheduler and drop history with CSV export.

- **Discord Orbs**
  - Completes Discord desktop game quests via a lightweight Windows stub window without installing the actual game.
  - Searchable Discord game catalog, executable selection, and built-in timers (15 min, 30 min, or manual).
  - Quest sync support with the desktop Discord client, including PC quests accepted on mobile.

- **Steam Cards**
  - Farms Steam trading cards through your local Steam desktop client without downloading games.
  - Refund window protection: optional skip for games with under 2 hours played.
  - Game blacklist, configurable check intervals, and batch idling controls.

- **Desktop Experience**
  - Unified Home dashboard with quick status cards and a combined farming activity chart.
  - Single portable `MinerEverything.exe` launcher (runtime files are unpacked into `%LOCALAPPDATA%`, keeping your folder clean).
  - System tray support, optional Windows autostart, and built-in GitHub Releases auto-updater.

### Installation

1. Download the latest `MinerEverything.exe` from [Releases](https://github.com/Malevi4h/MinerEverything/releases/latest).
2. Run the executable. On first launch, it sets up its runtime and opens the app window.
3. Sign in to Twitch and/or Steam directly inside the app.

> **Requirements:** Windows 10/11 (64-bit). Discord desktop client is required for Discord Orbs, and Steam desktop client is required for Steam Cards.
