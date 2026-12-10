<div align="center">

# ⚔️ Karos - Server Emulator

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
| Последняя сборка (10.12.2026) | [GitHub Releases](https://github.com/TAKKIRU/karos-server-file/releases/latest) — `karos_local_release_2026-12-10.zip` |
| Полный архив эмулятора | [Google Drive](https://drive.google.com/file/d/1T6kk2nGT5-hHxI9sE02ZVSPqN6w2tC_E/view?usp=sharing) |

### 🆕 Что нового (сборка 10.12.2026)

- **10.12:** игра вдвоём — ссылка «Второе окно» в лаунчере, общие мобы и чат на карте, отряд и друзья; вылет «…LEGALLUSS._OB File Not Found» на Гипогее (модели теперь в сборке); перетаскивание вещей больше не меняет количества; откат зелий; истёкшие вещи и маунты; камни в «своих» гнёздах; новые «Подарки новичка» каждые 10 уровней; открываются ~470 коробок и «упакованных» вещей (составы событий GameXP 2012–2026); свитки перемещения в подземелья; мобы не лежат после возрождения; пульт F2 — все предметы игры без повторов, деревом по разделам, как в комиссионке.
- **07.12:** название гильдии и расширение подвала; питомец идёт за персонажем; свиток возврата в прыжке и «Свиток возврата в Застава»; вход в Муравьиную пещеру; «Счастливый куб» с ключом; караты падают на землю, как в оригинале; установки инженера и «Провокация» паладина; МП вторых классов — по записям оригинала.
- **Вылет «Отключение от сервера»** при входе в подземелье (Логово Гельменко, катакомбы Легалуса) исправлен: при 16 и больше взятых заданиях их список не помещался в один пакет.
- **Питомцы:** сразу после высиживания питомец выглядит питомцем, а не яйцом. Мелиса принимает капсулы из магазина. Профессия выбирается на 3-м уровне. Навыки питомца действуют: крит, шанс выпадения, атака.
- **Классы:** «Развить класс» работает на всех ступенях у всех 8 классов. ОЗ классов — по записям оригинала.
- **Снаряжение:** совмещение и разделение PK-снаряжения, флеттоизделия чаруются до SS, работает перенос характеристик.
- **Персонаж:** смена имени, значок VIP, «Сброс характеристик флетты», Флетта Инь (+% ко всем характеристикам).
- **Мир:** мобы больше не лечатся; добыча боссов — по вики GameXP; персонаж не проваливается под пол в Логове Гельменко и Колокольне.
- **Сохранения** лежат вне папки игры (`%APPDATA%\KarosLocal`) и переживают обновление.

Полный список изменений — в [описании релиза](https://github.com/TAKKIRU/karos-server-file/releases/latest).

### 🚀 Быстрый старт

1. Запустите **`setup_client.bat`** — настройка клиента.
2. Запустите **`Launcher.exe`** и нажмите **«Играть»**.

Лаунчер сам поднимает игровой сервер, GM-пульт и клиент, следит за процессами и останавливает сервер при закрытии — ничего не остаётся висеть в фоне.

> ℹ️ Старая схема `start_dev.bat` → `AMo-local.cmd` заменена лаунчером.

<details>
<summary><b>🔄 Обновление с предыдущей версии</b></summary>

1. Распакуйте новую сборку в любую папку (можно поверх старой или рядом с ней) и запустите `Launcher.exe`.
2. Персонажи, сумки, хранилища и гильдии хранятся **вне папки игры**: `%APPDATA%\KarosLocal\accounts.json`. При первом запуске новая версия сама скопирует их из прошлой (`server/accounts.json` в этой же или соседней папке). Старая папка не меняется.
3. Если персонажи не появились, нажмите в лаунчере **«Перенести персонажей из предыдущей версии»**.
4. При каждом запуске делается резервная копия: `%APPDATA%\KarosLocal\backups` (последние 15).
5. Правки клиента лаунчер обновляет сам при первом «Играть».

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

**GM-пульт** открывается клавишей **`F2`** в игре: возрождение босса на карте, телепорт к боссу, автоподбор добычи, вытаскивание персонажа из-под текстур, смена языка, вкл/выкл GM-команд, время сброса дейликов. Множители задаются в процентах: опыт, дроп, скорость атаки, урон по боссам, удары боссов. ОЗ/ОМ можно задать числом. Ещё в пульте: «Снять все бафы», невидимость ГМа, комплект снаряжения класса. Пульт запоминает настройки между запусками.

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
| ⚔️ **Бой** | Формула урона сверена с трафиком оригинала (канонир, бродяга, паладин); вампиризм от каждого удара с суммированием; 16 аур паладина из таблиц клиента; флетта у всех классов, Флетта Инь +% ко всем характеристикам |
| 📈 **Прогресс** | Оригинальная таблица опыта и очков навыков (недостающие очки начисляются при входе); оригинальная регенерация ОЗ/ОМ |
| 🧙 **Классы** | «Развить класс» на всех ступенях у всех 8 классов (смена класса на 10 и 45 ур., ранги на 25/40 и 60/75); ОЗ всех классов по записям оригинала; смена имени персонажа; значок VIP |
| 💀 **Смерть и карма** | −3–5% опыта без потери уровня; автоматические ангелы-хранители и капсулы; надгробная табличка; красная/фиолетовая карма: стражники атакуют, выпадение 1–2 предметов, «Земля казнённых» |
| 💎 **Предметы** | Чарование камнями древнего знания (слоты по заточке, крылья до 4, флетта до 5); перенос характеристик у ремесленника; совмещение и разделение PK-снаряжения; флеттоизделия до SS; защита при заточке; костюмы и купоны с выбором опций; сетовые бонусы |
| 🎁 **Награды** | Гача-автоматы №2–4, «Счастливый куб», обмен ракушек, «Коробка на День рождения» по записям оригинала |
| 🗺️ **Мир** | Скорость и количество монстров как в оригинале; мобы не лечатся и не бросают бой; таймеры и ОЗ боссов как в оригинале, добыча боссов по вики GameXP; **+1294** связки «монстр → предмет»; добыча лежит на земле 60 с, питомец её собирает |
| 📜 **Квесты** | Проверены все **1621** квест — невыполнимые не выдаются; дейлики сбрасываются в 06:00 (настраивается) |
| 🏰 **Подземелья** | Катакомбы Люперской капеллы, Колокольня, Логово Гельменко, Мастерская и Лаборатория некроманта, Лаборатория другого мира; пропуска списываются как в оригинале |
| 🐾 **Питомцы и маунты** | Опыт яйца за монстров (не ниже ур. −10), высиживание, NPC Мелиса (в т.ч. капсулы из магазина); рост до 10 ур., тренировка, корм и голод; профессии: чарователь (атака +1…+8 %), счастливчик (крит +4…+12, выпадение +3…+13 %), помощник (продажа); исправлена посадка и скорость маунтов |
| 🏛️ **Гильдии** | Создание, список членов, уровни гильдии, название и эмблема над головой, подвал гильдии, взносы «Концентрата флетты» |
| 🎒 **Инвентарь и аукцион** | Объединение стопок, Shift+перетаскивание; особая сумка на 252 ячейки; **10 844** лота в комиссионке |
| 🛡️ **Стабильность** | Сохранения вне папки игры (`%APPDATA%\KarosLocal`) с бэкапами при каждом запуске, атомарная запись; ошибка пакета не кикает игрока; большие списки (задания) уходят частями, без разрыва соединения; автоспасение при проваливании под карту |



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
| Latest build (2026-12-10) | [GitHub Releases](https://github.com/TAKKIRU/karos-server-file/releases/latest) — `karos_local_release_2026-12-10.zip` |
| Full emulator archive | [Google Drive](https://drive.google.com/file/d/1T6kk2nGT5-hHxI9sE02ZVSPqN6w2tC_E/view?usp=sharing) |

### 🆕 What's New (2026-12-10 build)

- **Dec 10:** two-player mode — a «Second window» link in the launcher, shared mobs and chat on a map, party and friends; the «…LEGALLUSS._OB File Not Found» crash in the Hypogeum (models are now in the build); dragging items no longer swaps stack counts; potion cooldowns; expired items and mounts; gems go into their own sockets; new Newbie Gifts every 10 levels; ~470 boxes and «packaged» items now open (GameXP event contents 2012–2026); dungeon teleport scrolls; mobs no longer respawn lying down; F2 panel lists every item without duplicates, grouped by type like the auction house.
- **Dec 7:** guild name and guild storage expansion; the pet follows you; return scroll while jumping and the Return Scroll to Zastava; Ant Cave entrance; Lucky Cube with a key; karats drop on the ground like the original; Engineer installations and Paladin Provoke; second-class MP from original records.
- **"Disconnected from server"** when entering a dungeon (Gelmenco's Den, Legalus catacombs) is fixed. With 16 or more active quests, the quest list didn't fit in a single packet.
- **Pets:** a hatched pet now shows its own model instead of the egg. Melisa accepts capsules from the shop. A profession can be chosen at level 3. Pet skills now apply: crit, drop chance, attack.
- **Classes:** "Advance class" works at every tier for all 8 classes. Class HP matches original records.
- **Gear:** PK gear combining and splitting, Fletta items enchant up to SS, attribute transfer works.
- **Character:** name change, VIP badge, Fletta attribute reset, Yin Fletta (+% to all stats).
- **World:** monsters no longer heal; boss loot follows the GameXP wiki; no more falling through the floor in Gelmenco's Den and the Bell Tower.
- **Saves** live outside the game folder (`%APPDATA%\KarosLocal`) and survive updates.

Full changelog: [release notes](https://github.com/TAKKIRU/karos-server-file/releases/latest).

### 🚀 Quick Start

1. Run **`setup_client.bat`** to set up the client.
2. Run **`Launcher.exe`** and press **Play**.

The launcher starts the game server, GM panel, and client, monitors them, and shuts the server down when it is closed, so nothing keeps running in the background.

> ℹ️ The old `start_dev.bat` → `AMo-local.cmd` sequence has been replaced by the launcher.

<details>
<summary><b>🔄 Updating from a previous build</b></summary>

1. Extract the new build into any folder (over the old one or next to it) and run `Launcher.exe`.
2. Characters, bags, storage and guilds are stored **outside the game folder**: `%APPDATA%\KarosLocal\accounts.json`. On first launch the new build copies them from the previous one (`server/accounts.json` in the same or a neighbouring folder). The old folder is left as it is.
3. If your characters don't show up, press **"Transfer characters from previous version"** in the launcher.
4. A backup is made on every launch: `%APPDATA%\KarosLocal\backups` (last 15).
5. The launcher re-applies client fixes by itself on the first **Play**.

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

Press **`F2`** in game to open the **GM panel**: respawn a map's boss, teleport to a boss, auto-loot, unstuck from under terrain, change language, toggle GM commands, set the daily reset time. Multipliers are set in percent: EXP, drops, attack speed, damage to bosses, boss hits. HP/MP can be set as a number. The panel also has "Remove all buffs", GM invisibility and a class gear set. Settings are kept between launches.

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
| ⚔️ **Combat** | Damage formula verified against original traffic (Cannoneer, Vagabond, Paladin); per-hit life steal that stacks; 16 Paladin auras from client tables; Fletta on hit for all classes, Yin Fletta +% to all stats |
| 📈 **Progression** | Original EXP and skill point tables (missing points credited on login); original HP/MP regen |
| 🧙 **Classes** | "Advance class" at every tier for all 8 classes (class change at 10 and 45, ranks at 25/40 and 60/75); class HP from original records; character name change; VIP badge |
| 💀 **Death & Karma** | −3–5% EXP, no level loss; auto Guardian Angels and capsules; Gravestone; red/purple karma: guards attack, 1–2 item drops, Execution Grounds |
| 💎 **Items** | Ancient Knowledge Stone enchanting (slots by refinement, wings up to 4, Fletta up to 5); attribute transfer at the Crafter; PK gear combining and splitting; Fletta items up to SS; refinement protection; costume coupons with option selection; set bonuses |
| 🎁 **Rewards** | Gacha machines No. 2–4, Lucky Cube, shell exchange, Birthday Box restored from original records |
| 🗺️ **World** | Original monster speed and spawn counts; monsters don't heal or drop combat; original boss timers and HP, boss loot per the GameXP wiki; **+1,294** monster → item drops; loot stays on the ground for 60 s, pets pick it up |
| 📜 **Quests** | All **1,621** quests checked, so uncompletable ones are no longer offered; dailies reset at 06:00 (configurable) |
| 🏰 **Dungeons** | Lupert Chapel Catacombs, Bell Tower, Gelmenco's Den, Necromancer's Workshop & Laboratory, Otherworld Laboratory; entry passes consumed as in the original |
| 🐾 **Pets & Mounts** | Egg EXP from kills (monster level ≥ yours −10), hatching, NPC Melisa (shop capsules included); growth to level 10, training, food and hunger; professions: Enchanted (attack +1–8%), Lucky (crit +4–12, drop chance +3–13%), Helper (selling); fixed mounting and mount speed |
| 🏛️ **Guilds** | Creation, member list, guild levels, name and emblem overhead, guild vault, Fletta Concentrate donations |
| 🎒 **Inventory & Auction** | Stack merging, Shift+drag split; 252-slot Special Bag; **10,844** auction listings |
| 🛡️ **Stability** | Saves outside the game folder (`%APPDATA%\KarosLocal`) with a backup on every launch and atomic writes; a bad packet no longer disconnects the player; large lists (quests) are sent in parts, without dropping the connection; auto-recovery from falling under the map |



### 🔮 Roadmap

Remaining original features, bug fixes, server optimization, and GM panel expansion. New releases are published in this repository.

---

<div align="center">

**KAROS ONLINE SERVER EMULATOR**

*Восстанавливаем оригинальную механику. Возвращаем игровой мир.*
*Restoring the original mechanics. Bringing the world back to life.*

</div>
