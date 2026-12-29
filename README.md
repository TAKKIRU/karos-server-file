<div align="center">

# ⚔️ Karos Online — Server Emulator

![release](https://img.shields.io/badge/release-Emulator%20V7-red)
![status](https://img.shields.io/badge/progress-~90%25-brightgreen)
![languages](https://img.shields.io/badge/client%20languages-8-blue)
![quests](https://img.shields.io/badge/quests%20checked-723-orange)
![platform](https://img.shields.io/badge/platform-Windows-lightgrey)

[🇷🇺 Русский](#-русский) · [🇬🇧 English](#-english)

</div>

---

## 🇷🇺 Русский

Эмулятор сервера **Karos Online**: играйте на своём компьютере — одному, с ботами или с друзьями по сети. Цель проекта — восстановить оригинальную серверную архитектуру и игровые механики. Реализовано **~90%** функционала оригинального сервера: игровые системы, серверная логика, работа с данными и встроенный GM-пульт.

> Проект предназначен для разработчиков, исследователей и энтузиастов, которым интересно техническое устройство Karos Online.

### 📦 Скачать

| Что                                             | Где                                                                                                                                     |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Сборка эмулятора — Emulator V7** (26.12.2026) | [`karos_local_release_v7.4.1.zip`](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_v7)        |
| **Полный клиент игры**                          | ([local server_v7.zip - Google Диск](https://drive.google.com/file/d/1UHibILV3h10MqyMIM42oi1kblZYXVBGG/view?usp=sharing)) |

### 🚀 Быстрый старт

1. Скачайте и распакуйте [полный клиент](https://drive.google.com/file/d/1QGLokO1nk4eHabpvHWCL2pi9TguWicWf/view?usp=sharing).
2. Откройте архив сборки и скопируйте **содержимое** папки из него в папку клиента — туда, где лежит `AMo.exe`, с заменой файлов.
3. Запустите **`Launcher.exe`**. Язык игры выбирается там же, в списке «Язык игры» («Game language»).
4. Нажмите **«Играть»**. Если на компьютере нет Python, лаунчер предложит его поставить.

В первый раз лаунчер две-три минуты готовит клиент. Дальше он сам запускает сервер и игру, а при закрытии останавливает сервер.

При первом запуске создаются четыре готовых персонажа из оригинальной игры, от 18 до 91 уровня. Своих можно создавать как обычно.

> Если подготовка клиента не удалась, закройте игру и запустите `setup_client.bat`: он сделает то же самое и покажет, на каком шаге ошибка.

<details>
<summary><b>🔄 Обновление с предыдущей версии</b></summary>

1. Закройте игру и лаунчер.
2. Скопируйте содержимое новой сборки в папку игры поверх старой, с заменой файлов.
3. Запустите `Launcher.exe` и нажмите «Играть» — правки клиента лаунчер обновит сам.

Персонажи, сумки, хранилища и гильдии хранятся **вне папки игры**, в `%APPDATA%\KarosLocal`, и переживают обновление. При каждом запуске делается резервная копия: `%APPDATA%\KarosLocal\backups` (последние 15).

Если персонажи не появились, нажмите в лаунчере **«Перенести персонажей из предыдущей версии»**.

</details>

<details>
<summary><b>👥 Игра с друзьями по сети</b></summary>

Версия сборки у всех должна быть одна.

**Кто держит сервер:**

1. В лаунчере нажмите «Сеть (онлайн)» и выберите «Я хост».
2. Нажмите «Открыть порты» и подтвердите запрос Windows.
3. Скопируйте свой адрес, отправьте друзьям и нажмите «Сохранить и применить».
4. Нажмите «Играть» или «Запустить сервер». Не закрывайте лаунчер, пока друзья играют: вместе с ним остановится и сервер.

**Кто подключается:**

1. Закройте игру, если она открыта. Нажмите «Сеть (онлайн)», выберите «Подключиться к другу», введите адрес и нажмите **«Сохранить и применить»**.
2. Нажмите «Регистрация» (в следующий раз — «Вход»), затем «Играть».

Проще всего через Radmin VPN, Hamachi или локальную сеть. Через интернет без VPN нужен белый IP и проброс TCP-портов **10001**, **10101**, **10110**, **10200** на роутере.

Пароль передаётся без шифрования — придумайте отдельный, не от почты и других сайтов.

</details>

<details>
<summary><b>🪟 Несколько окон на одном компьютере</b></summary>

Нажмите в лаунчере **«Открыть дополнительное окно»**, дальше — «Ещё окно». Всего до пяти окон, у каждого свой пульт F2. Одним и тем же персонажем в два окна войти нельзя. В одной учётной записи четыре персонажа, поэтому для пятого окна нужна вторая.

</details>

<details>
<summary><b>🗣️ Язык игры</b></summary>

Клиент есть на 8 языках: **RU · EN · DE · ES · FR · PL · PT · TR**. Язык выбирается в лаунчере, в списке «Язык игры», при закрытой игре. Сообщения сервера и пульт F2 — на русском и английском.

С версии v7.3 клиент на всех языках одинаков: отличается только текст.

Сервер пишет по-русски, если у того, кто его держит, русский клиент, иначе — по-английски. Если играете по сети, выберите у всех один язык.

</details>

### 🆕 Что нового в v7.4.1 (30.12.2026)

- **Игра по сети заработала:** друг снова может войти на ваш сервер. Обновиться нужно тому, кто подключается.

### Что нового в v7.4 (30.12.2026)

Большое обновление по наработкам игрока **Colovorod**.

- **Боты-компаньоны:** дружат с вами, растут в уровне, носят переданные вещи, выбирают профессию и разговаривают в чате отряда.
- **Гномофон:** Канонир-компаньон включает музыку в Бернео.
- **Гильдию можно распустить** или передать другому магистру.
- **Оружие Вечности чаруется,** добавлены костюмы Драконоборца.
- **Не теряются** паки снаряжения, флетта и опыт из писем; после переноса снова видны боты и игроки.

### Что нового в v7.3.1 (29.12.2026)

- **Игра больше не зависает** на размерах интерфейса 112, 137, 162, 188 % и «Авто».
- **Лавки ботов стоят в самих городах,** рядом с торговцами.
- **Боты больше не появляются под картой** и не проваливаются на мостах и лестницах.

### Что нового в v7.3 (28.12.2026)

- **С официального сервера:** «Катакомбы Вечности» и оружие 110 уровня, зимние задания, костюмы, коробки, снежинки и печати событий.
- **Предел уровня — 120.** «Подарки новичка» — каждые 10 уровней, на 50 уровне — крылья на 14 дней.
- **Опыт в отряде — как в оригинале:** получают все рядом, но каждый меньше, чем в одиночку, и тем меньше, чем больше разница уровней.
- **Боссы:** здоровье и опыт из официальной базы и записей. Нео-боссов бьют командой.
- **Чарование:** характеристики вещи можно закрепить замочком прямо в окне.
- **Цены:** комиссионка — по лотам игроков оригинала, магазин GXP сильно подорожал: он теперь не дешевле рынка.
- **Все восемь языков клиента одинаковы:** стопки, паки, «Почтовый голубь» и наши кнопки — не только на русском.

### Что нового — Emulator V7 (26.12.2026)

- **Вылеты:** игра больше не закрывается при открытии лавки бота, в магазине GXP, на комиссионке и при повторном входе.
- **Игра с друзьями по сети** прямо из лаунчера, с регистрацией и паролем.
- **Бой между игроками:** клавиша X включает режим PK, оба персонажа — не ниже 36 уровня. В городах у торговцев и в Бернео драться нельзя.
- **Отряд:** опыт за моба получают все, кто рядом, глава настраивает добычу, лечение и бафы действуют друг на друга. Боты в отряде тоже лечат и бафают.
- **Письма другим игрокам** с вещами и каратами, личные сообщения.
- **Крупный интерфейс:** размер окон и текста — в настройках игры, от 100 до 200 %.
- **Добыча:** караты с каждого моба и обычно ещё две вещи. Если моба убил бот из вашего отряда, вы получаете и опыт, и добычу.
- **Задания из любого места:** взять и сдать через журнал (клавиша L) за «Почтового голубя». Задания высокого уровня дают весь опыт.
- **Питомцы:** можно призвать сразу нескольких и выбрать, что они подбирают.
- **Заточка:** урон и защита растут на каждой ступени до +18.
- **Сумка:** при полной сумке вещи не пропадают; руны, черепа и камни складываются в стопки, бижутерия с мобов — в паки; молотком можно разобрать много вещей сразу.
- **Вещи делают то, что обещают:** заработали прибавки к шансу заточки, каратам, флетте и другие.
- **Флетта:** кнопка «Авто» и исправленное «Преобразование характеристик».
- **Помощник и автоохота:** до 35 метров, частота вписывается сама, лечение и бафы на отряд, более прямой автопуть.
- **Навыки и подземелья:** супер-навыки держатся по своему уровню, телепорт не обнуляет откаты, двери «светофора» открываются по своей комнате.
- **Цены** магазина GXP, гачи и комиссионки подогнаны под цены игроков оригинала.

> **Важно после обновления:** опыта и карат с мобов будет меньше, а бег медленнее. В V6 по умолчанию стояли множители ×10, ×15 и ×2 — вернуть их можно на пульте F2, в разделе «Множители».

Полный список — в [описании релиза Emulator V7](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_v7).

<details>
<summary><b>Emulator V6 (12.12–16.12)</b></summary>

- **Боты-игроки** (пульт F2 → «Боты»): бегают и бьют как люди, вступают в отряд, бегут за вами, бьют вашу цель, накладывают бафы своего класса; в городах стоят их лавки с товаром, как у игроков оригинала.
- **Паки снаряжения** (механика Ильи): подобранная броня и оружие складываются в паки по качеству, крылья — в общий пак; до 200 000 вещей в ячейке.
- **Заточка до +18**, защиты «+N» и защищённое чарование («Защищенное (N)») — при неудаче сгорают защиты, вещь цела.
- **Комиссионка:** цены как у игроков оригинала; рынок покупает выставленное по цене ±3 % от рыночной, и пока вы не в игре.
- **Стопки до 9999** в сумке и всех хранилищах; истёкшие вещи исчезают через минуту; почта — страницами.
- **Задания:** сдаются «зависшие» выполненные; работают задания коалиции, повторяемые, «Обучение», дневник событий.
- **Гильдия и коалиция:** выход, исключение, роспуск; вступление и смена коалиции.
- **Мир:** автоохота с запасом до 200 %, прочность кирки и удочки, щедрая добыча боссов и их реплики при появлении.
- **Магазин и персонаж:** костюмы с выбором уровня, срока и опций, причёски и цвет волос.
- **До пяти окон игры**, у каждого свой пульт F2.

Подробно — в [описании Emulator V6](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_V6).

</details>

Более ранние версии — на странице [Releases](https://github.com/TAKKIRU/karos-server-file/releases).

### ✨ Что реализовано

| Область                        | Основное                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ⚔️ **Бой**                      | Формула урона сверена с трафиком оригинала (канонир, бродяга, паладин); вампиризм от каждого удара с суммированием; 16 аур паладина из таблиц клиента; флетта у всех классов, Флетта Инь +% ко всем характеристикам; **бой между игроками** (режим PK, мирные зоны из файлов клиента, ослабления навыков) |
| 📈 **Прогресс**                | Оригинальная таблица опыта и очков навыков (недостающие очки начисляются при входе); оригинальная регенерация ОЗ/ОМ                                                                                                                                                                                       |
| 🧙 **Классы**                  | «Развить класс» на всех ступенях у всех 8 классов (смена класса на 10 и 45 ур., ранги на 25/40 и 60/75); ОЗ всех классов по записям оригинала; смена имени персонажа                                                                                                                                      |
| 💀 **Смерть и карма**          | −2–5% опыта без потери уровня; автоматические ангелы-хранители и капсулы; надгробная табличка; красная/фиолетовая карма: стражники атакуют, выпадение 1–2 предметов, «Земля казнённых»                                                                                                                    |
| 👥 **Игра с друзьями**         | По сети из лаунчера или до пяти окон на одном компьютере; общие мобы на открытых картах; отряд до 5 человек с делением опыта, правилами добычи, лечением и бафами на товарищей; друзья, личные сообщения, письма с вещами                                                                                 |
| 🤖 **Боты-игроки**             | Охота, отряд с игроком (бег следом, бой по цели, лечение и бафы), снаряжение среднего игрока, общая добыча в отряде, лавки в городах с товаром игроков оригинала                                                                                                                                          |
| 💎 **Предметы**                | Заточка до +18 (защиты «+N» и защищённое чарование); чарование камнями древнего знания (слоты по заточке, крылья до 4, флетта до 5); перенос характеристик у ремесленника; совмещение и разделение PK-снаряжения; флеттоизделия до SS; костюмы и купоны с выбором опций; сетовые бонусы; паки снаряжения  |
| 🎁 **Награды**                 | Четыре гача-автомата, «Счастливый куб», обмен ракушек, «Коробка на День рождения» по записям оригинала                                                                                                                                                                                                    |
| 🗺️ **Мир**                     | Скорость и количество монстров как в оригинале; мобы не лечатся и не бросают бой; таймеры и ОЗ боссов как в оригинале; караты с каждого моба; **+1294** связки «монстр → предмет»; добыча лежит на земле 60 с                                                                                             |
| 📜 **Квесты**                  | Проверены все **723** квеста клиента — невыполнимые не выдаются; взять и сдать можно через журнал за «Почтового голубя»; дейлики сбрасываются в 06:00 (настраивается)                                                                                                                                     |
| 🏰 **Подземелья**              | Катакомбы Люперской капеллы, Колокольня, Логово Гельменко, Мастерская и Лаборатория некроманта, Лаборатория другого мира; пропуска списываются как в оригинале                                                                                                                                            |
| 🐾 **Питомцы и маунты**        | Опыт яйца за монстров, высиживание, NPC Мелиса; рост до 10 ур., тренировка, корм и голод; несколько питомцев сразу и выбор, что они подбирают; профессии: чарователь (атака +1…+8 %), счастливчик (крит +4…+12, выпадение +3…+13 %), помощник (продажа)                                                   |
| 🏛️ **Гильдии и коалиции**      | Создание, выход, исключение, роспуск; уровни гильдии, название и эмблема над головой, подвал гильдии, взносы «Концентрата флетты»; вступление и смена коалиции                                                                                                                                            |
| 🎒 **Инвентарь и комиссионка** | Стопки до 9999 в сумке и хранилищах, Shift+перетаскивание; паки снаряжения; **10 844** лота в комиссионке, рынок покупает выставленное по рыночной цене                                                                                                                                                   |
| 🛡️ **Стабильность**             | Сохранения вне папки игры с резервной копией при каждом запуске; ошибка пакета не выкидывает игрока; автоспасение при проваливании под карту                                                                                                                                                              |

### 🛠️ GM-инструменты

**GM-пульт** открывается клавишей **`F2`** в игре: возрождение босса на карте, телепорт к боссу, выдача предметов, комплект снаряжения класса, боты, невидимость, смена языка, время сброса дейликов. Множители задаются в процентах: опыт, караты, дроп, скорость, урон, шанс заточки. Пульт запоминает настройки между запусками.

Пульт и GM-команды работают только на компьютере, где запущен сервер. `/help`, `/unstuck` и команды для сумки доступны и тем, кто играет по сети.

| Команда          | Действие                                                          |
| ---------------- | ----------------------------------------------------------------- |
| `/help`          | Список команд                                                     |
| `/level 50`      | Установить уровень                                                |
| `/item 54002 10` | Выдать предмет                                                    |
| `/gold 100000`   | Выдать караты                                                     |
| `/tp ...`        | Телепорт                                                          |
| `/boss spawn`    | Сразу возродить убитых боссов карты                               |
| `/unstuck`       | Исправить положение персонажа                                     |
| `/goto Имя`      | Перенестись к другому игроку                                      |
| `/god`           | Бессмертие себе; `/all god` — всем, `/to Имя god` — одному игроку |

**Массовая работа с сумкой:** включите режим отметок командой `/отметка`, отметьте вещи молотком разборки или действием «выбросить» (в этом режиме они не удаляются), затем введите `/продать`, `/разобрать`, `/склад` или `/удалить`.

Можно и по категориям, до нужного уровня: `/продать расходники 40`, `/разобрать снаряжение`. Категории: `снаряжение`, `расходники`, `материалы`, `прочее`, `всё`. Заточенные вещи, вещи с камнями и жёлтыми характеристиками так не продаются и не разбираются.

### 🚧 Чего пока нет

- арены, дуэлей, осады замков и войны коалиций;
- действия примерно у 200 предметов — список в `docs/reference/items_not_working.md` внутри сборки.

### 🐞 Нашли ошибку?

Создайте [Issue](https://github.com/TAKKIRU/karos-server-file/issues): напишите, что делали, приложите снимок экрана и файлы `server\emu_*.log` из папки игры. В этих файлах есть IP-адреса: если играли по сети, удалите их перед отправкой.

---

## 🇬🇧 English

A server emulator for **Karos Online**: play on your own computer — alone, with bots, or with friends over the network. The project aims to restore the original server architecture and gameplay. About **90%** of the original server's functionality is implemented: core gameplay systems, server logic, data management, and a built-in GM panel.

Mechanics are rebuilt from **original server traffic captures**, **client data tables**, and reference material from **GameXP** and **ongab**, not from approximate stand-ins.

> Intended for developers, researchers, and enthusiasts interested in how Karos Online works under the hood.

### 📦 Downloads

| What                                          | Where                                                                                                                                   |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Emulator build — Emulator V7** (2026-12-26) | [`karos_local_release_v7.4.1.zip`](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_v7)        |
| **Full game client**                          | ([local server_v7.zip - Google Диск](https://drive.google.com/file/d/1UHibILV3h10MqyMIM42oi1kblZYXVBGG/view?usp=sharing)) |

### 🚀 Quick Start

1. Download and extract the [full client](https://drive.google.com/file/d/1QGLokO1nk4eHabpvHWCL2pi9TguWicWf/view?usp=sharing).
2. Open the build archive and copy the **contents** of the folder inside it into the client folder, next to `AMo.exe`. Agree to replace files.
3. Run **`Launcher.exe`** and choose the game language.
4. Press **Play**. If Python is missing, the launcher offers to install it.

The first launch takes two or three minutes while the launcher prepares the client. After that it starts the server and the game by itself, and stops the server when you close it.

On first launch you get four ready-made characters from the original game, levels 18 to 91. You can create your own as usual.

> If preparing the client fails, close the game and run `setup_client.bat`: it does the same job and shows which step went wrong.

<details>
<summary><b>🔄 Updating from a previous build</b></summary>

1. Close the game and the launcher.
2. Copy the contents of the new build into the game folder over the old one, replacing files.
3. Run `Launcher.exe` and press **Play** — the launcher updates the client fixes by itself.

Characters, bags, storage and guilds are stored **outside the game folder**, in `%APPDATA%\KarosLocal`, and survive updates. A backup is made on every launch: `%APPDATA%\KarosLocal\backups` (last 15).

If your characters don't show up, press **"Import characters from previous version"** in the launcher.

</details>

<details>
<summary><b>👥 Playing with friends over the network</b></summary>

Everyone must have the same build.

**The player who hosts the server:**

1. Press "Network (online)" in the launcher and choose "I am the host".
2. Press "Open ports" and confirm the Windows prompt.
3. Copy your address, send it to your friends and press "Save and apply".
4. Press **Play** or "Start server". Keep the launcher open while your friends play: closing it stops the server.

**Players who connect:**

1. Close the game if it is open. Press "Network (online)", choose "Connect to a friend", enter the address and press **"Save and apply"**.
2. Press "Register" ("Log in" next time). Fill in the login (3–20 Latin letters, digits or _) and the password (6 or more characters), then press "Create account".
3. Press **Play**.

Radmin VPN, Hamachi or a local network is the easiest way. Over the internet without a VPN, the host needs a public IP and TCP ports **10001**, **10101**, **10110**, **10200** forwarded on the router.

The password is sent without encryption, so choose a separate one that you don't use for email or other sites.

</details>

<details>
<summary><b>🪟 Several windows on one computer</b></summary>

Press **"Open another window"** in the launcher, then "One more window". Up to five windows, each with its own F2 panel. The same character can't be used in two windows. An account holds four characters, so the fifth window needs a second account.

</details>

<details>
<summary><b>🗣️ Game language</b></summary>

The client comes in 8 languages: **RU · EN · DE · ES · FR · PL · PT · TR**. Choose one from the game language list in the launcher while the game is closed. Server messages and the F2 panel are in Russian and English.

Since v7.3 the client is the same in every language: only the text differs.

The server writes in Russian if the host uses the Russian client, and in English otherwise. If you play over the network, pick one language for everyone.

</details>

### 🆕 What's New in v7.4.1 (2026-12-30)

- **Online play works:** a friend can enter your server again. The player who connects needs this update.

### What's New in v7.4 (2026-12-30)

A big update based on the work of the player **Colovorod**.

- **Bot companions:** they befriend you, gain levels, wear the items you give them, choose a class and chat in party chat (Russian client).
- **Gnomophone:** a Gunner companion plays music in Berneo.
- **A guild can be disbanded** or handed over to another master.
- **Eternity weapons can be enchanted;** Dragonslayer costumes added.
- **No more lost** gear packs, fletta and experience from letters; bots and players are visible again after a teleport.

### What's New in v7.3.1 (2026-12-29)

- **The game no longer freezes** at interface sizes 112, 137, 162, 188% and Auto.
- **Bot shops stand inside the towns,** next to the merchants.
- **Bots no longer appear under the map** and no longer sink into bridges and stairs.

### What's New in v7.3 (2026-12-28)

- **From the official server:** the Catacombs of Eternity, level 110 weapons, winter quests, costumes, boxes, event snowflakes and seals.
- **The level cap is 120.** Newcomer gifts every 10 levels, with 14-day wings at level 50.
- **Party EXP works as in the original:** everyone nearby gets it, but less than when playing solo, and the bigger the level gap, the less.
- **Bosses:** health and EXP come from the official database and recordings. Neo bosses need a party.
- **Enchanting:** lock item stats with a padlock right in the window.
- **Prices:** the auction house follows the original's player listings, and the GXP shop costs much more: it is no longer cheaper than the market.
- **All eight client languages are the same:** stacks, packs, the Carrier Pigeon and our buttons are no longer Russian-only.

### What's New — Emulator V7 (2026-12-26)

- **Crashes:** the game no longer closes when you open a bot's shop, use the GXP shop or the auction house, or log in again.
- **Play with friends over the network** right from the launcher, with registration and a password.
- **PvP:** press X for PK mode; both characters must be level 36 or higher. No fighting near town merchants or anywhere in Berneo.
- **Party:** everyone nearby gets EXP for a mob, the leader sets the loot rules, healing and buffs work on each other. Bots in your party heal and buff too.
- **Mail to other players** with items and karats, private messages.
- **Larger interface:** choose the size of windows and text in the game settings, from 100 to 200%.
- **Loot:** karats from every mob and usually two more items. If a bot in your party kills a mob, you get both EXP and loot.
- **Quests from anywhere:** accept and turn in through the journal (L key) for a Carrier Pigeon. High-level quests give all their EXP.
- **Pets:** summon several at once and choose what they pick up.
- **Enchanting:** damage and defense grow at every step up to +18.
- **Bag:** items aren't lost when the bag is full; runes, skulls and gems stack, and jewelry from mobs goes into packs; the hammer can dismantle many items at once.
- **Items do what they promise:** bonuses to enchant chance, karats, Fletta and others now work.
- **Fletta:** an auto-invest button and a fixed attribute conversion.
- **Helper and auto-hunt:** up to 35 meters, intervals fill in by themselves, healing and buffs for the party, a straighter auto-path.
- **Skills and dungeons:** super skills last by their level, teleporting doesn't reset cooldowns, catacomb doors open room by room.
- **Prices** in the GXP shop, gacha and auction house follow what players paid in the original.

> **Important after updating:** mobs give less EXP and fewer karats, and you run slower. V6 had multipliers of ×10, ×15 and ×2 by default — you can bring them back in the multipliers section of the F2 panel.

Full list: [Emulator V7 release notes](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_v7).

<details>
<summary><b>Emulator V6 (Dec 12–16)</b></summary>

- **Player bots** (F2 panel → «Боты»): they run and fight like players, join your party, follow you, attack your target and cast their class buffs; their shops stand in towns, stocked like the original players' shops.
- **Gear packs** (Ilya's mechanic): looted armor and weapons go into packs by quality, wings into one shared pack; up to 200,000 items per cell.
- **Enchanting up to +18**, "+N" protections and protected enchanting ("Protected (N)") — on failure the protections burn, the item survives.
- **Auction house:** original player prices; the market buys your listings within ±3% of the market price, even while you're offline.
- **Stacks up to 9999** in the bag and all storage; expired items vanish after a minute; mail is paged.
- **Quests:** stuck completed quests turn in; coalition quests, repeatables, the Tutorial and the event diary work.
- **Guild and coalition:** leave, kick, disband; join and switch coalitions.
- **World:** an auto-hunt reserve of up to 200%, pickaxe and rod durability, generous boss loot and boss shouts on spawn.
- **Shop and character:** costumes with level, duration and option choice, hairstyles and hair colour.
- **Up to five game windows**, each with its own F2 panel.

Details: [Emulator V6 release notes](https://github.com/TAKKIRU/karos-server-file/releases/tag/Emulator_V6).

</details>

Earlier versions are on the [Releases](https://github.com/TAKKIRU/karos-server-file/releases) page.

### ✨ What's Implemented

| Area                        | Highlights                                                                                                                                                                                                                                                                                                           |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ⚔️ **Combat**                | Damage formula verified against original traffic (Cannoneer, Vagabond, Paladin); per-hit life steal that stacks; 16 Paladin auras from client tables; Fletta for all classes, Yin Fletta +% to all stats; **PvP** (PK mode, safe zones from the client files, skill debuffs)                                         |
| 📈 **Progression**          | Original EXP and skill point tables (missing points credited on login); original HP/MP regen                                                                                                                                                                                                                         |
| 🧙 **Classes**              | "Advance class" at every tier for all 8 classes (class change at 10 and 45, ranks at 25/40 and 60/75); class HP from original records; character name change                                                                                                                                                         |
| 💀 **Death & Karma**        | −2–5% EXP, no level loss; auto Guardian Angels and capsules; Gravestone; red/purple karma: guards attack, 1–2 item drops, Execution Grounds                                                                                                                                                                          |
| 👥 **Playing with friends** | Over the network from the launcher, or up to five windows on one computer; shared mobs on open maps; parties of up to 5 with EXP sharing, loot rules, healing and buffs on each other; friends, private messages, mail with items                                                                                    |
| 🤖 **Player bots**          | Hunting, partying with you (following, attacking your target, healing and buffs), average-player gear, shared loot in a party, town shops stocked like the original players'                                                                                                                                         |
| 💎 **Items**                | Enchanting up to +18 ("+N" protections and protected enchanting); Ancient Knowledge Stone enchanting (slots by refinement, wings up to 4, Fletta up to 5); attribute transfer at the Crafter; PK gear combining and splitting; Fletta items up to SS; costume coupons with option selection; set bonuses; gear packs |
| 🎁 **Rewards**              | Four gacha machines, Lucky Cube, shell exchange, Birthday Box restored from original records                                                                                                                                                                                                                         |
| 🗺️ **World**                | Original monster speed and spawn counts; monsters don't heal or drop combat; original boss timers and HP; karats from every mob; **+1,294** monster → item drops; loot stays on the ground for 60 s                                                                                                                  |
| 📜 **Quests**               | All **723** client quests checked, so uncompletable ones are not offered; accept and turn in through the journal for a Carrier Pigeon; dailies reset at 06:00 (configurable)                                                                                                                                         |
| 🏰 **Dungeons**             | Lupert Chapel Catacombs, Bell Tower, Gelmenco's Den, Necromancer's Workshop & Laboratory, Otherworld Laboratory; entry passes consumed as in the original                                                                                                                                                            |
| 🐾 **Pets & Mounts**        | Egg EXP from kills, hatching, NPC Melisa; growth to level 10, training, food and hunger; several pets at once and a choice of what they pick up; professions: Enchanted (attack +1–8%), Lucky (crit +4–12, drop chance +3–13%), Helper (selling)                                                                     |
| 🏛️ **Guilds & coalitions**  | Creation, leaving, kicking, disbanding; guild levels, name and emblem overhead, guild vault, Fletta Concentrate donations; joining and switching coalitions                                                                                                                                                          |
| 🎒 **Inventory & Auction**  | Stacks up to 9999 in the bag and storage, Shift+drag split; gear packs; **10,844** auction listings, the market buys listings at market price                                                                                                                                                                        |
| 🛡️ **Stability**             | Saves outside the game folder with a backup on every launch; a bad packet no longer disconnects the player; auto-recovery from falling under the map                                                                                                                                                                 |

### 🛠️ GM Tools

Press **`F2`** in game to open the **GM panel**: respawn a map's boss, teleport to a boss, give items, a class gear set, bots, invisibility, language, daily reset time. Multipliers are set in percent: EXP, karats, drops, speed, damage, enchant chance. Settings are kept between launches.

The panel and GM commands work only on the computer that runs the server. `/help`, `/unstuck` and the bag commands also work for players who join over the network.

| Command          | Action                                                                        |
| ---------------- | ----------------------------------------------------------------------------- |
| `/help`          | List commands                                                                 |
| `/level 50`      | Set level                                                                     |
| `/item 54002 10` | Give item                                                                     |
| `/gold 100000`   | Give karats                                                                   |
| `/tp ...`        | Teleport                                                                      |
| `/boss spawn`    | Respawn the map's killed bosses at once                                       |
| `/unstuck`       | Fix character position                                                        |
| `/goto Name`     | Teleport to another player                                                    |
| `/god`           | God mode for yourself; `/all god` for everyone, `/to Name god` for one player |

**Bulk bag actions:** turn on marking with `/mark`, mark items with the dismantling hammer or by dropping them (in this mode nothing is deleted), then type `/sell`, `/dismantle`, `/stash` or `/destroy`.

You can also work by category, up to a given level: `/sell use 40`, `/dismantle gear`. Categories: `gear`, `use` (consumables), `mat` (materials), `other`, `all`. Items that are enchanted, socketed or have yellow attributes are skipped.

### 🚧 Not available yet

- arena, duels, castle sieges and coalition war;
- about 200 items don't do anything yet — listed in `docs/reference/items_not_working.md` inside the build.

### 🐞 Found a bug?

Open an [Issue](https://github.com/TAKKIRU/karos-server-file/issues): tell us what you were doing, attach a screenshot and the `server\emu_*.log` files from the game folder. These files contain IP addresses: if you played over the network, remove them first.

---

<div align="center">

**KAROS ONLINE SERVER EMULATOR**

</div>
