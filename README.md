<div align="center">

# ⚔️ Karos Online — Server Emulator

**Сохраняем наследие. Воссоздаём игровой мир.**
*Preserving the legacy. Rebuilding the experience.*

![status](https://img.shields.io/badge/progress-~90%25-brightgreen)
![languages](https://img.shields.io/badge/client%20languages-8-blue)
![quests](https://img.shields.io/badge/quests%20checked-1621-orange)
![platform](https://img.shields.io/badge/platform-Windows-lightgrey)

[🇷🇺 Русский](#-русский) · [🇬🇧 English](#-english)

</div>

---

## 🇷🇺 Русский

Эмулятор сервера **Karos Online**, цель которого — восстановить оригинальную серверную архитектуру и игровые механики. Реализовано **~90%** функционала оригинального сервера: игровые системы, серверная логика, работа с данными и встроенный GM-пульт.

Механики восстанавливаются по **записям сетевого трафика оригинального сервера**, **таблицам игрового клиента** и материалам **GameXP** и **ongab**, а не по приблизительным аналогам.

> Проект предназначен для разработчиков, исследователей и энтузиастов, которым интересно техническое устройство Karos Online.

### 📦 Скачать

| Пакет | Ссылка |
|---|---|
| Отдельные файлы эмулятора | [GitHub Releases](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator) |
| Полный архив эмулятора | [Google Drive](https://drive.google.com/file/d/1UgfJoFlVlX4c68zTyLmSjnpYD212pHJX/view?usp=drive_link) |

### 🚀 Быстрый старт

1. Запустите **`setup_client.bat`** — настройка клиента.
2. Запустите **`Launcher.exe`** и нажмите **«Играть»**.

Лаунчер сам поднимает игровой сервер, GM-пульт и клиент, следит за процессами и останавливает сервер при закрытии — ничего не остаётся висеть в фоне.

> ℹ️ Старая схема `start_dev.bat` → `AMo-local.cmd` заменена лаунчером.

<details>
<summary><b>🔄 Обновление с предыдущей версии</b></summary>

1. Распакуйте новую сборку прямо в папку старого клиента с заменой файлов.
2. Персонажи в `server/accounts.json` сохраняются и не перезаписываются.
3. Повторно запустите `setup_client.bat` — в клиенте есть новые исправления (описание ауры паладина, таблица `skillFireEffect` для Arena).

</details>

<details>
<summary><b>🌐 Подключение с другого компьютера (LAN / VPN)</b></summary>

На сервере откройте входящие TCP-порты **10001**, **10110**, **10101**.
На втором ПК укажите IP сервера:

```bash
python -X utf8 tools/set_server_ip.py <IP сервера>
```

</details>

<details>
<summary><b>🗣️ Язык игры</b></summary>

Поддерживается 8 языков: **RU · EN · DE · ES · FR · PL · PT · TR** (чат, GM-команды, почта, имена питомцев, GM-пульт, магазин GXP).

- В игре: `F2 → Персонаж → Язык игры`
- Из консоли:

```bash
python -X utf8 tools/set_language.py en
```

</details>

### 🛠️ GM-инструменты

**GM-пульт** открывается клавишей **`F2`** в игре: возрождение босса на карте, телепорт к боссу, автоподбор добычи, вытаскивание персонажа из-под текстур, смена языка, вкл/выкл GM-команд, время сброса дейликов.

**Команды в чате** (префиксы `/`, `.`, `//`):

| Команда | Действие |
|---|---|
| `/help` | Список команд |
| `/level 50` | Установить уровень |
| `/item 54002 10` | Выдать предмет |
| `/gold 100000` | Выдать караты |
| `/tp ...` | Телепорт |
| `/boss spawn` | Призвать босса |
| `/unstuck` | Исправить положение персонажа |

**Массовая работа с инвентарём:** отметьте предметы `/mark` (`/отметка`), затем `/sell`, `/dismantle`, `/stash`, `/destroy`. Можно и по категориям: `/sell consumables 40`, `/dismantle equipment`. Заточенные предметы, предметы с камнями и жёлтыми характеристиками в категорийные операции не попадают.

### ✨ Что реализовано

| Область | Основное |
|---|---|
| ⚔️ **Бой** | Формула урона сверена с трафиком оригинала (канонир, бродяга, паладин); вампиризм от каждого удара с суммированием; 16 аур паладина из таблиц клиента; флетта у всех классов |
| 📈 **Прогресс** | Оригинальная таблица опыта и очков навыков (недостающие очки начисляются при входе); оригинальная регенерация ОЗ/ОМ |
| 💀 **Смерть и карма** | −3–5% опыта без потери уровня; автоматические ангелы-хранители и капсулы; надгробная табличка; красная/фиолетовая карма: стражники атакуют, выпадение 1–2 предметов, «Земля казнённых» |
| 💎 **Предметы** | Чарование камнями древнего знания (слоты по заточке, крылья до 4, флетта до 5); перенос характеристик у ремесленника; защита при заточке; костюмы и купоны с выбором опций; сетовые бонусы |
| 🎁 **Награды** | Гача-автоматы №2–4, «Счастливый куб», обмен ракушек, «Коробка на День рождения» по записям оригинала |
| 🗺️ **Мир** | Скорость и количество монстров как в оригинале; таймеры боссов; **+1294** связки «монстр → предмет»; добыча падает на землю, питомец её собирает |
| 📜 **Квесты** | Проверены все **1621** квест — невыполнимые не выдаются; дейлики сбрасываются в 06:00 (настраивается) |
| 🏰 **Подземелья** | Катакомбы Люперской капеллы, Колокольня, Мастерская и Лаборатория некроманта, Лаборатория другого мира |
| 🐾 **Питомцы и маунты** | Опыт яйца за монстров (не ниже ур. −10), высиживание, NPC Мелиса; исправлена посадка и скорость маунтов |
| 🎒 **Инвентарь и аукцион** | Объединение стопок, Shift+перетаскивание; особая сумка на 252 ячейки; **10 844** лота в комиссионке |
| 🛡️ **Стабильность** | Атомарное сохранение `accounts.json` с бэкапом; ошибка пакета не кикает игрока; автоспасение при проваливании под карту |

### 🧩 Karos Arena (опционально)

`setup_client.bat` (`tools/arena_install.py`) может влить таблицы, карты и ресурсы клиента **Karos Arena** — только если у вас есть этот клиент, в сборку он не входит.

```bash
python -X utf8 tools/arena_install.py --revert   # откат
```

### 🔮 Планы

Реализация оставшегося функционала оригинала, исправление ошибок, оптимизация сервера и расширение GM-пульта. Новые версии публикуются в этом репозитории.

---

## 🇬🇧 English

A server emulator for **Karos Online** that aims to restore the original server architecture and gameplay. About **90%** of the original server's functionality is implemented: core gameplay systems, server logic, data management, and a built-in GM panel.

Mechanics are rebuilt from **original server traffic captures**, **client data tables**, and reference material from **GameXP** and **ongab**, not from approximate stand-ins.

> Intended for developers, researchers, and enthusiasts interested in how Karos Online works under the hood.

### 📦 Downloads

| Package | Link |
|---|---|
| Individual emulator files | [GitHub Releases](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator) |
| Full emulator archive | [Google Drive](https://drive.google.com/file/d/1UgfJoFlVlX4c68zTyLmSjnpYD212pHJX/view?usp=drive_link) |

### 🚀 Quick Start

1. Run **`setup_client.bat`** to set up the client.
2. Run **`Launcher.exe`** and press **Play**.

The launcher starts the game server, GM panel, and client, monitors them, and shuts the server down when it is closed, so nothing keeps running in the background.

> ℹ️ The old `start_dev.bat` → `AMo-local.cmd` sequence has been replaced by the launcher.

<details>
<summary><b>🔄 Updating from a previous build</b></summary>

1. Extract the new build directly into your existing client folder, replacing files.
2. Characters in `server/accounts.json` are preserved.
3. Run `setup_client.bat` again to apply new client fixes (Paladin aura description, `skillFireEffect` table for Arena).

</details>

<details>
<summary><b>🌐 Connecting from another computer (LAN / VPN)</b></summary>

Allow incoming TCP ports **10001**, **10110**, **10101** on the server machine.
On the second PC, set the server IP:

```bash
python -X utf8 tools/set_server_ip.py <server IP>
```

</details>

<details>
<summary><b>🗣️ Game language</b></summary>

8 languages supported: **RU · EN · DE · ES · FR · PL · PT · TR** (chat, GM commands, mail, pet names, GM panel, GXP shop).

- In game: `F2 → Character → Game Language`
- From the console:

```bash
python -X utf8 tools/set_language.py en
```

</details>

### 🛠️ GM Tools

Press **`F2`** in game to open the **GM panel**: respawn a map's boss, teleport to a boss, auto-loot, unstuck from under terrain, change language, toggle GM commands, set the daily reset time.

**Chat commands** (prefixes `/`, `.`, `//`):

| Command | Action |
|---|---|
| `/help` | List commands |
| `/level 50` | Set level |
| `/item 54002 10` | Give item |
| `/gold 100000` | Give karats |
| `/tp ...` | Teleport |
| `/boss spawn` | Spawn a boss |
| `/unstuck` | Fix character position |

**Bulk inventory:** mark items with `/mark`, then use `/sell`, `/dismantle`, `/stash`, `/destroy`. Category mode also works: `/sell consumables 40`, `/dismantle equipment`. Items with refinement, stones, or yellow attributes are skipped by category operations.

### ✨ What's Implemented

| Area | Highlights |
|---|---|
| ⚔️ **Combat** | Damage formula verified against original traffic (Cannoneer, Vagabond, Paladin); per-hit life steal that stacks; 16 Paladin auras from client tables; Fletta on hit for all classes |
| 📈 **Progression** | Original EXP and skill point tables (missing points credited on login); original HP/MP regen |
| 💀 **Death & Karma** | −3–5% EXP, no level loss; auto Guardian Angels and capsules; Gravestone; red/purple karma: guards attack, 1–2 item drops, Execution Grounds |
| 💎 **Items** | Ancient Knowledge Stone enchanting (slots by refinement, wings up to 4, Fletta up to 5); attribute transfer at the Crafter; refinement protection; costume coupons with option selection; set bonuses |
| 🎁 **Rewards** | Gacha machines No. 2–4, Lucky Cube, shell exchange, Birthday Box restored from original records |
| 🗺️ **World** | Original monster speed and spawn counts; boss timers; **+1,294** monster → item drops; loot drops on the ground, pets pick it up |
| 📜 **Quests** | All **1,621** quests checked, so uncompletable ones are no longer offered; dailies reset at 06:00 (configurable) |
| 🏰 **Dungeons** | Luper Chapel Catacombs, Bell Tower, Necromancer's Workshop & Laboratory, Otherworld Laboratory |
| 🐾 **Pets & Mounts** | Egg EXP from kills (monster level ≥ yours −10), hatching, NPC Melisa; fixed mounting and mount speed |
| 🎒 **Inventory & Auction** | Stack merging, Shift+drag split; 252-slot Special Bag; **10,844** auction listings |
| 🛡️ **Stability** | Atomic `accounts.json` saves with backup; a bad packet no longer disconnects the player; auto-recovery from falling under the map |

### 🧩 Karos Arena (optional)

`setup_client.bat` (`tools/arena_install.py`) can merge **Karos Arena** client tables, maps, and resources. This only works if you own the Arena client; it is not included in the build.

```bash
python -X utf8 tools/arena_install.py --revert   # undo
```

### 🔮 Roadmap

Remaining original features, bug fixes, server optimization, and GM panel expansion. New releases are published in this repository.

---

<div align="center">

**KAROS ONLINE SERVER EMULATOR**

*Восстанавливаем оригинальную механику. Возвращаем игровой мир.*
*Restoring the original mechanics. Bringing the world back to life.*

</div>
