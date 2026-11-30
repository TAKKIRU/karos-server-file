🇷🇺 KAROS ONLINE — КРУПНОЕ ОБНОВЛЕНИЕ ЭМУЛЯТОРА СЕРВЕРА
CHANGELOG | Обновления после релиза от 24.11.2026
Мы рады представить новое масштабное обновление Karos Online Server Emulator!
После публикации предыдущей сборки «karos_local_release.4.zip» от 24 ноября 2026 года проект получил огромное количество изменений, исправлений и новых возможностей.
Это обновление затрагивает практически все основные компоненты игры: серверную архитектуру, боевую систему, персонажей, предметы, экономику, питомцев, монстров, задания, подземелья, интерфейс и инструменты администрирования.
Особое внимание было уделено точности воспроизведения оригинальной Karos Online. При реализации и исправлении механик использовались записи сетевого трафика оригинального сервера, таблицы игрового клиента, а также материалы GameXP и ongab.
Ниже представлен полный список основных изменений.
🚀 1. НОВАЯ СИСТЕМА ЗАПУСКА И ОБНОВЛЕНИЯ
Единый Launcher.exe
Полностью переработан процесс запуска сервера и игры.
Теперь вместо отдельных файлов start_dev.bat и AMo-local.cmd используется единый лаунчер:
Launcher.exe
Запуск осуществляется через одну кнопку «Играть». Лаунчер автоматически управляет необходимыми компонентами:
    • Запуск игрового сервера.
    • Запуск GM-пульта (F2).
    • Запуск игрового клиента.
    • Контроль состояния запущенных процессов.
    • Автоматическое завершение сервера при закрытии лаунчера.
Теперь сервер не остаётся работать скрытым процессом после закрытия лаунчера.
Если игровой клиент закрывается сразу после запуска, лаунчер отображает соответствующее сообщение.
Инструкция по обновлению
Для перехода на новую версию выполните следующие действия:
    1. Распакуйте новую сборку непосредственно в папку старого клиента, заменив существующие файлы.
    2. Данные персонажей в server/accounts.json сохраняются и не перезаписываются.
    3. Повторно запустите setup_client.bat, чтобы применить обновлённые клиентские файлы.
Повторный запуск настройки клиента необходим, поскольку добавлены новые исправления, включая описание ауры паладина и исправленную таблицу эффектов снарядов (skillFireEffect) для пользователей, устанавливавших контент Arena.
Поддержка 8 языков
Добавлена полноценная поддержка восьми языков игрового клиента:
    • Русский (RU)
    • Английский (EN)
    • Немецкий (DE)
    • Испанский (ES)
    • Французский (FR)
    • Польский (PL)
    • Португальский (PT)
    • Турецкий (TR)
Переключение языка доступно непосредственно в GM-пульте:
F2 → Персонаж → Язык игры
Также язык можно изменить через команду:
python -X utf8 tools/set_language.py en
В зависимости от выбранного языка локализуются:
    • Игровой чат.
    • GM-команды и системные сообщения.
    • Игровая почта.
    • Имена питомцев.
    • GM-пульт.
    • Интерфейс и содержимое магазина GXP.
Магазин GXP заполнен для всех восьми языков.
Подключение с другого компьютера
Добавлена возможность подключения к серверу с другого компьютера через VPN или локальную сеть.
Для этого необходимо разрешить входящие TCP-подключения на порты:
    • 10001
    • 10110
    • 10101
На втором компьютере необходимо указать IP-адрес машины, на которой запущен сервер:
python -X utf8 tools/set_server_ip.py <IP сервера>
🛠️ 2. GM-СИСТЕМА И АДМИНИСТРИРОВАНИЕ
Значительно расширены возможности управления игровым миром и персонажами.
GM-команды непосредственно в игровом чате
Теперь основные административные команды можно выполнять прямо из игрового чата.
Доступные команды:
Команда	Назначение
/help	Список доступных команд
/level 50	Изменение уровня персонажа
/item 54002 10	Выдача предметов
/gold 100000	Выдача карат
/tp ...	Телепортация
/boss spawn	Призыв босса
/unstuck	Исправление положения персонажа

Команды также поддерживают альтернативные префиксы «.» и «//».
Использование GM-команд можно отключить соответствующей галочкой в GM-пульте.
Дополнительные возможности GM-пульта (F2)
Добавлены новые инструменты:
    • Возрождение босса конкретной карты.
    • Телепортация непосредственно к боссу.
    • Автоматический подбор добычи в сумку.
    • Исправление положения персонажа, если он провалился под текстуры.
    • Переключение языка игры.
    • Управление доступностью GM-команд.
Массовое управление предметами через чат
Добавлена система массовой обработки предметов непосредственно из игрового чата.
Сначала необходимо отметить нужные предметы командой:
/отметка
Предмет также можно отметить при выбрасывании или использовании молотка.
После отметки доступны следующие действия:
    • /продать — продажа отмеченных предметов.
    • /разобрать — разбор предметов.
    • /склад — перемещение на склад.
    • /удалить — удаление предметов.
Также доступна обработка по категориям:
    • /продать расходники 40
    • /разобрать снаряжение
Улучшенные предметы, имеющие заточку, вставленные камни или жёлтые характеристики, исключаются из категорийных операций.
Поддерживаются английские команды: /mark, /sell, /dismantle, /stash, /destroy.
🛡️ 3. СТАБИЛЬНОСТЬ И НАДЁЖНОСТЬ СЕРВЕРА
Проведена серьёзная работа над стабильностью серверной части.
Основные исправления:
    • Безопасное сохранение персонажей: accounts.json теперь записывается по принципу «полностью или никак». При обнаружении повреждённого файла создаётся резервная копия, что позволяет избежать потери персонажей.
    • Защита от ошибок пакетов: ошибка обработки одного сетевого пакета больше не приводит к отключению игрока от сервера.
    • Защита от проваливания под карту: если персонаж проваливается под текстуры, система автоматически возвращает его на последнюю точку, где он находился на поверхности.
    • Исправление положения после смерти: персонаж появляется непосредственно на земле, а не зависает в воздухе.
⚔️ 4. БОЕВАЯ СИСТЕМА И ХАРАКТЕРИСТИКИ ПЕРСОНАЖА
Переработана формула урона
Формула расчёта урона приведена в соответствие с оригинальной Karos Online.
При проверке использовались записи атак канонира, бродяги и паладина.
Основные изменения:
    • Защита монстра теперь корректно вычитается из входящего урона.
    • Разница уровней между персонажем и монстром до +7 уровней больше не уменьшает урон.
    • Удалена дополнительная искусственная корректировка урона канонира.
Похищение здоровья
Исправлена механика похищения здоровья.
Теперь:
    • Похищение рассчитывается как процент от урона каждого удара.
    • Эффекты всех предметов суммируются.
    • При срабатывании над персонажем отображается зелёное число восстановленного здоровья, как в оригинальной игре.
Система опыта и очков навыков
Таблица получения опыта приведена к значениям оригинальной Karos Online по данным ongab и записям сервера.
    • На низких и средних уровнях требуется значительно меньше опыта.
    • Количество очков навыков за уровень соответствует оригинальной системе.
    • Например, на 45-м уровне предусмотрено 7 очков навыков.
    • Недополученные очки за предыдущие уровни автоматически начисляются при следующем входе персонажа.
Восстановление здоровья и маны
Скорость естественного восстановления ОЗ и ОМ изменена в соответствии с оригинальной игрой. Теперь восстановление происходит медленнее.
В окне выбора персонажа отображается его настоящий уровень.
Система смерти
Исправлена и дополнена механика смерти персонажа:
    • Потеря 3–5% опыта текущего уровня.
    • Уровень персонажа при смерти не понижается.
    • Ангел-хранитель (платиновый, большой или малый) активируется автоматически.
    • Защитная капсула также срабатывает автоматически.
    • «Надгробная табличка» позволяет воскреснуть непосредственно на месте смерти.
    • При смерти от другого игрока теряется 1 очко флетты, но опыт не снимается.
Отрицательная карма
Доработана система красной и фиолетовой кармы.
    • Городские стражники атакуют и убивают персонажей с отрицательной кармой при приближении.
    • При смерти выпадает 1 или 2 предмета из экипировки и всех ячеек сумок.
    • Пустые ячейки не учитываются при выпадении предметов.
    • После смерти персонаж возрождается в «Земле казнённых» своей карты.
    • Команда /esc также переносит персонажа в соответствующую локацию.
Получение кармы за убийство монстров
Изменена формула получения положительной кармы:
    • Монстр своего уровня или выше: +100.
    • Монстр на 15 и более уровней ниже: +10.
    • Для промежуточной разницы уровней применяется пропорциональный расчёт.
Ауры паладина
Исправлены эффекты и описания аур паладина.
    • «Священная аура: страсть» увеличивает критический урон на +0,2 за каждый уровень навыка. На пятом уровне бонус составляет +1.
    • Защитная аура теперь действительно увеличивает физическую защиту на 2–10%. Ранее данный эффект не применялся.
    • Эффекты аур теперь берутся из таблиц игрового клиента — исправлены 16 аур.
Описание навыков также приведено в соответствие с фактическими эффектами.
Ездовые животные
Исправлена посадка на ездовых животных.
    • Персонаж больше не проваливается наполовину в землю.
    • Скорость передвижения верхом увеличена в соответствии с оригиналом.
Система флетты
Доработана механика флетты:
    • Шкала флетты на портрете персонажа теперь корректно заполняется.
    • Срабатывание флетты при атаке работает у всех классов.
    • Функция «Создать комбо» теперь действительно помещает предмет «Комбо движений» в сумку.
💎 5. ПРЕДМЕТЫ, ЗАТОЧКА И КАСТОМИЗАЦИЯ
Чарование камнями древнего знания
Механика чарования переработана на основании таблиц оригинального клиента.
Количество используемых камней и доступных слотов для жёлтых характеристик теперь зависит от уровня заточки:
Уровень заточки	Слоты характеристик
+7 … +9	1
+10 … +12	2
+13	3

Для отдельных категорий предусмотрены дополнительные слоты:
    • Крылья — до 4 характеристик.
    • Флетта — до 5 характеристик.
Дополнительные изменения:
    • Если все слоты заняты, одна из существующих характеристик перебрасывается.
    • Реализован полный набор оригинальных жёлтых характеристик для различных типов предметов по данным ongab.
    • Чаровать теперь можно крылья, а также аватары оружия, души и крыльев.
Перенос характеристик у ремесленника
Реализована система переноса характеристик через соответствующее окно игрового клиента.
    • Белые характеристики можно переносить на другой предмет того же типа.
    • Материалы для переноса соответствуют таблицам клиента.
    • Шансы успешного переноса также берутся из оригинальных таблиц.
Система заточки
Доработана механика защиты предметов при заточке.
    • Свитки «Защита оружия +N» и «Защита доспехов +N» теперь предотвращают поломку предмета.
    • «Счастливый камень» теперь корректно помещается в окно заточки.
Костюмы и купоны
Полностью доработана система костюмов.
    • Купон любого костюма теперь можно преобразовать в деталь соответствующего класса.
    • Окно «Выберите опции» при использовании купона работает по механике оригинала.
    • Выбранная характеристика записывается непосредственно в деталь костюма и действительно влияет на персонажа.
Поддерживаются характеристики:
    • Атака.
    • Защита.
    • Критический удар.
    • Скорость.
    • Похищение здоровья.
    • И другие доступные параметры.
Бонусы комплектов за 3 и 4 части костюма приведены в соответствие с таблицами оригинального клиента.
Коробки, автоматы и случайные награды
Добавлены и исправлены системы получения случайных наград:
    • Игровые гача-автоматы №2 и №3 используют официальные наборы призов.
    • Автомат №4 содержит редкие предметы.
    • Добавлен случайный обмен ракушек у торговца рыбой.
    • Реализован «Счастливый куб».
    • Исправлено содержимое «Коробки на День рождения» на основании записей открытий оригинального сервера.
Расходные предметы
    • Значки эффектов расходников теперь соответствуют оригинальной игре.
    • «Цветок удачи» из магазина работает корректно.
    • «Зелье повышения репутации» теперь даёт 2000 MV.
Система выпадения предметов
Значительно расширена таблица добычи.
    • Добавлено 1294 новых связки «монстр — предмет».
    • Добавлено 14 новых видов монстров с добычей из вики GameXP.
    • Уникальные предметы, для которых в вики не указан конкретный монстр, выпадают с монстров соответствующего уровня.
    • Квестовые предметы выпадают с вероятностями, установленными в таблицах соответствующих заданий.
🎒 6. ИНВЕНТАРЬ И КОМИССИОННЫЙ МАГАЗИН
Исправления инвентаря
Проведена масштабная работа над системой сумок и отображением предметов.
    • Исправлена путаница иконок при перемещении предметов.
    • Одинаковые стопки предметов автоматически объединяются.
    • Разделение стопки работает через Shift + перетаскивание.
    • После снятия экипировки предмет корректно исчезает из окна персонажа.
    • Добавлена поддержка увеличенной особой сумки из пользовательских модификаций сообщества на 252 ячейки.
Комиссионный магазин
    • Исправлена сортировка лотов по уровню и заточке.
    • Добавлено ещё 476 пользовательских лотов, восстановленных по записям оригинального сервера.
    • Общее количество лотов составляет 10 844.
🌍 7. ИГРОВОЙ МИР, МОНСТРЫ И БОССЫ
Поведение монстров
Поведение монстров значительно приближено к оригинальной игре.
    • Скорость передвижения монстров соответствует скорости игрового клиента.
    • Устранены резкие телепортации монстров.
    • Количество обычных монстров и боссов в точках появления соответствует оригиналу.
    • Время возрождения боссов приведено к оригинальным значениям.
    • Для событийных боссов и боссов поздних игровых этапов используются данные времени возрождения из GameXP.
Выпадение добычи и питомцы
    • Предметы теперь падают непосредственно на землю, как в оригинальной Karos Online.
    • Призванный питомец автоматически собирает добычу.
    • Категории автоматического подбора настраиваются в GM-пульте.
Ежедневные задания
Исправлена система ежедневных заданий.
Ранее каждое ежедневное задание можно было выполнить только один раз за всю игру. Теперь они снова становятся доступными каждый игровой день.
    • Сброс ежедневных заданий происходит в 06:00.
    • Время определяется по системным часам компьютера, на котором запущен сервер.
    • Время ежедневного сброса можно изменить через GM-пульт.
Система заданий
Проведена проверка всех 1621 квеста на возможность выполнения.
Задания, которые невозможно выполнить в текущей сборке (например, праздничные задания или задания Arena, для которых отсутствуют соответствующие NPC), больше не предлагаются игрокам.
Это исключает ситуации, когда персонаж может застрять на невыполнимом задании.
Входы в подземелья
Исправлены и реализованы условия доступа к различным подземельям:
    • Катакомбы Люперской капеллы — вход осуществляется через метку входа.
    • Колокольня — требуется соответствующий пропуск.
    • Мастерская некроманта — доступна с 100-го уровня у Нумирии.
    • Лаборатория некроманта — требуется «Собранный ключ тьмы».
    • Лаборатория другого мира — требуется соответствующий ключ.
Система питомцев
Механика питомцев приведена к оригинальной Karos Online.
    • Яйцо питомца накапливает опыт за убийство монстров.
    • Опыт начисляется только за монстров, чей уровень не ниже уровня персонажа минус 10.
    • Исправлена механика высиживания.
    • Взаимодействие с NPC Мелиса и функция «Получить» работают по оригинальной логике.
NPC и городские стражники
    • Исправлено исчезновение NPC и городских стражников после изменения кармы персонажа.
    • Исправлено появление персонажей после смерти: теперь они корректно стоят на поверхности земли.
🧩 8. КОНТЕНТ KAROS ARENA (ПО ЖЕЛАНИЮ)
    • Шаг setup_client.bat (tools/arena_install.py) сливает таблицы, карты и ресурсы клиента Karos Arena с нашими. Работает, только если у вас есть клиент Arena — в сборку он не входит.
    • Откат: python -X utf8 tools/arena_install.py --revert.
    • Исправлен вылет клиента примерно через 3 секунды после запуска: при слиянии портилась таблица skillFireEffect. Если вы ставили Arena прежней версией — запустите setup_client.bat ещё раз.
📊 ИТОГИ ОБНОВЛЕНИЯ
Это одно из наиболее масштабных обновлений Karos Online Server Emulator.
В рамках данной версии была проведена большая работа по восстановлению оригинальных игровых механик, серверной логики, предметов, боевой системы, поведения монстров и множества других компонентов.
Особое внимание уделено точности реализации на основании оригинальных данных клиента и сервера, а не простому добавлению приблизительных аналогов игровых функций.
Разработка продолжается. Впереди новые исправления, улучшения и расширение функциональности эмулятора.
Спасибо всем, кто следит за развитием проекта!
KAROS ONLINE SERVER EMULATOR
Восстанавливаем оригинальную механику. Возвращаем игровой мир.

🇬🇧 KAROS ONLINE — MAJOR SERVER EMULATOR UPDATE
CHANGELOG | Updates Since November 24, 2026
We are pleased to announce another major update for the Karos Online Server Emulator!
Since the publication of the previous build, “karos_local_release.4.zip”, released on November 24, 2026, the project has received a substantial number of improvements, fixes, and new features.
This update affects almost every major component of the game, including server architecture, combat mechanics, character systems, items, economy, pets, monsters, quests, dungeons, interface functionality, and administration tools.
Special attention has been given to accurately reproducing the original Karos Online experience. The implementation and correction of game mechanics are based on original server network traffic captures, client data tables, and reference materials from GameXP and ongab.
Below is the complete overview of the major changes.
🚀 1. NEW LAUNCHER & UPDATE SYSTEM
Unified Launcher.exe
The server and game launching process has been completely redesigned.
Instead of manually launching start_dev.bat and AMo-local.cmd separately, the emulator now uses a unified launcher:
Launcher.exe
Everything is controlled through a single Play button. The launcher automatically manages all required components:
    • Game server startup.
    • GM Control Panel startup (F2).
    • Game client startup.
    • Monitoring of running processes.
    • Automatic server shutdown when the launcher is closed.
The server no longer remains running as a hidden background process after closing the launcher.
If the game client closes immediately after startup, the launcher now displays a corresponding notification.
How to Update
To update your existing installation, follow these steps:
    1. Extract the new build directly into your existing client directory, replacing the previous files.
    2. Character data stored in server/accounts.json is preserved and will not be overwritten.
    3. Run setup_client.bat again to apply the updated client files.
Running the client setup again is necessary because the client has received additional fixes, including the updated Paladin aura description and a corrected projectile effect table (skillFireEffect) for users who installed Arena content.
Support for 8 Languages
Full support for eight client languages has been added:
    • Russian (RU)
    • English (EN)
    • German (DE)
    • Spanish (ES)
    • French (FR)
    • Polish (PL)
    • Portuguese (PT)
    • Turkish (TR)
Language selection is available directly through the GM Control Panel:
F2 → Character → Game Language
You can also change the language using the following command:
python -X utf8 tools/set_language.py en
Depending on the selected language, the following components are localized:
    • In-game chat.
    • GM commands and system messages.
    • In-game mail.
    • Pet names.
    • GM Control Panel.
    • GXP Shop interface and content.
The GXP Shop has been populated for all eight supported languages.
Connecting from Another Computer
Support has been added for connecting to the server from another computer over a VPN or local network.
The following incoming TCP ports must be allowed on the server machine:
    • 10001
    • 10110
    • 10101
On the second computer, specify the IP address of the machine hosting the server:
python -X utf8 tools/set_server_ip.py <Server IP>
🛠️ 2. GM SYSTEM & ADMINISTRATION
The administration system has received significant improvements, providing more control over the game world and player characters.
GM Commands Directly in In-Game Chat
Administrative commands can now be executed directly through the in-game chat.
Available commands:
Command	Description
/help	Display available commands
/level 50	Change character level
/item 54002 10	Give items
/gold 100000	Give karats
/tp ...	Teleportation
/boss spawn	Spawn a boss
/unstuck	Fix character position

Commands also support alternative prefixes: “.” and “//”.
GM chat commands can be disabled using the corresponding checkbox in the GM Control Panel.
Additional GM Control Panel Features (F2)
New administration tools have been added:
    • Respawn bosses on a selected map.
    • Teleport directly to a boss.
    • Automatically collect loot into the inventory.
    • Recover characters stuck underneath the terrain.
    • Change the game language.
    • Enable or disable GM chat commands.
Bulk Inventory Management Through Chat
A new system for processing multiple inventory items directly through in-game chat has been implemented.
First, mark the desired items using:
/mark
Items can also be marked when dropping them or using a hammer.
After marking, the following operations become available:
    • /sell — sell marked items.
    • /dismantle — dismantle items.
    • /stash — move items to storage.
    • /destroy — destroy items.
Category-based operations are also supported:
    • /sell consumables 40
    • /dismantle equipment
Enhanced items containing refinement levels, inserted stones, or yellow bonus attributes are excluded from category-based operations.
Russian equivalents are also supported: /отметка, /продать, /разобрать, /склад, /удалить.
🛡️ 3. SERVER STABILITY & RELIABILITY
Major improvements have been made to the stability and reliability of the server infrastructure.
Key fixes include:
    • Safe character data saving: accounts.json is now written atomically. Either the complete file is saved or the operation is cancelled. If a corrupted file is detected, a backup copy is created to prevent character data loss.
    • Improved packet error handling: an error while processing a single network packet no longer disconnects the player from the game.
    • Automatic recovery from falling through the map: if a character falls beneath the terrain, the system automatically returns them to the last recorded position where they were standing on solid ground.
    • Correct positioning after death: characters now respawn directly on the ground instead of appearing suspended in the air.
⚔️ 4. COMBAT SYSTEM & CHARACTER MECHANICS
Damage Formula Reworked
The damage calculation formula has been adjusted to match the original Karos Online mechanics.
The implementation was verified against original attack traffic captures from the Cannoneer, Vagabond, and Paladin classes.
Key changes:
    • Monster defense is now correctly subtracted from incoming damage.
    • Level differences do not reduce damage when the monster is up to 7 levels higher than the character.
    • The additional artificial damage adjustment previously applied to the Cannoneer has been removed.
Life Steal
The life-steal mechanic has been corrected.
Now:
    • Life steal is calculated as a percentage of the damage dealt by each individual hit.
    • Bonuses from all equipped items are accumulated.
    • When life steal activates, a green healing number appears above the character, just like in the original game.
Experience & Skill Points
The experience progression table has been adjusted to match the original Karos Online values, based on ongab data and original server captures.
    • Significantly less experience is now required at low and mid-levels.
    • Skill points awarded per level now follow the original progression.
    • For example, characters receive 7 skill points at level 45.
    • Previously missing skill points from earlier levels are automatically credited when the character logs in.
Health & Mana Regeneration
Natural HP and MP regeneration has been adjusted to match the original game. Both now regenerate more slowly.
The character selection screen also displays the character's actual level.
Death System
The character death mechanics have been improved and expanded:
    • Death results in a loss of 3–5% of the current level's experience.
    • Character levels are never reduced upon death.
    • Guardian Angels (Platinum, Large, and Small) activate automatically.
    • Protection Capsules also activate automatically.
    • The Gravestone item allows the character to resurrect at the location of death.
    • Death caused by another player results in the loss of 1 Fletta point, without any experience penalty.
Negative Karma
The red and purple karma systems have been further developed.
    • City guards attack and kill negatively aligned characters when they approach.
    • Upon death, 1 or 2 items can drop from equipped gear and all inventory bag slots.
    • Empty inventory slots are excluded from item drop calculations.
    • After death, the character respawns in the Execution Grounds of their current map.
    • The /esc command also teleports the character to the corresponding location.
Karma Gained from Monsters
The positive karma calculation has been adjusted:
    • Monster of the same level or higher: +100.
    • Monster at least 15 levels below the character: +10.
    • Intermediate level differences use proportional scaling.
Paladin Auras
Paladin aura effects and descriptions have been corrected.
    • Holy Aura: Passion increases critical damage by +0.2 per skill level. At level 5, the total bonus is +1.
    • The defensive aura now correctly increases physical defense by 2–10%. Previously, this effect was not applied.
    • Aura effects are now taken from the original client data tables — 16 auras were fixed.
Skill descriptions have also been synchronized with their actual effects.
Mounts
Mount functionality has been corrected.
    • Characters no longer sink halfway into the ground when mounting.
    • Movement speed while mounted has been increased to match the original game.
Fletta System
The Fletta mechanics have received several improvements:
    • The Fletta gauge on the character portrait now fills correctly.
    • Fletta activation on hit now works for all character classes.
    • The Create Combo function now correctly places the Movement Combo item into the inventory.
💎 5. ITEMS, REFINEMENT & CUSTOMIZATION
Ancient Knowledge Stone Enchanting
The enchanting system has been reworked using the original client data tables.
The number of stones required per attempt and the number of available yellow attribute slots now depend on the item's refinement level:
Refinement Level	Attribute Slots
+7 … +9	1
+10 … +12	2
+13	3

Additional slots are available for specific categories:
    • Wings — up to 4 attributes.
    • Fletta — up to 5 attributes.
Additional improvements:
    • If all available slots are occupied, one existing attribute is rerolled.
    • The complete set of original yellow attributes for different item types has been implemented using ongab data.
    • Enchanting is now supported for wings, as well as weapon, soul and wing avatars.
Attribute Transfer at the Crafter
The attribute transfer system has been implemented through the corresponding client interface.
    • White attributes can be transferred to another item of the same type.
    • Required materials are based on the original client tables.
    • Transfer success rates also follow the original data tables.
Refinement System
Item protection during refinement has been improved.
    • Weapon Protection +N and Armor Protection +N scrolls now prevent items from breaking.
    • Lucky Stones can now be correctly placed in the refinement window.
Costumes & Coupons
The costume system has received significant improvements.
    • Coupons for any costume can now be converted into a costume piece of the corresponding character class.
    • The Select Options window displayed when using a coupon now works according to the original mechanics.
    • The selected attribute is permanently recorded on the costume piece and actually affects the character.
Supported attributes include:
    • Attack.
    • Defense.
    • Critical Hit.
    • Movement Speed.
    • Life Steal.
    • Other available character attributes.
Three-piece and four-piece costume set bonuses now follow the original client data tables.
Boxes, Gacha Machines & Random Rewards
Several reward systems have been added and corrected:
    • Gacha Machines No. 2 and No. 3 now use their official reward pools.
    • Gacha Machine No. 4 contains rare items.
    • Random Shell exchange with the Fish Merchant has been added.
    • The Lucky Cube has been implemented.
    • The Birthday Box contents have been restored based on original server opening records.
Consumable Items
    • Consumable effect icons now match the original game.
    • The Lucky Flower from the shop now works correctly.
    • The Reputation Boost Potion now grants 2,000 MV.
Item Drop System
The item drop database has been significantly expanded.
    • 1,294 new monster-to-item drop associations have been added.
    • 14 new monster types with drops have been added from the GameXP wiki.
    • Unique items without a specific monster listed in the wiki now drop from monsters of the corresponding level.
    • Quest items drop according to the probabilities defined in their respective quest tables.
🎒 6. INVENTORY & AUCTION HOUSE
Inventory Improvements
Major work has been completed on inventory management and item display.
    • Fixed incorrect item icons when moving items between inventory slots.
    • Identical item stacks now merge automatically.
    • Stack splitting works using Shift + drag and drop.
    • Unequipped items correctly disappear from the character equipment window.
    • Added support for the expanded Special Bag from community modifications, supporting up to 252 inventory slots.
Auction House
    • Fixed incorrect sorting of listings by refinement level and item level.
    • Added 476 additional player listings restored from original server records.
    • The total number of listings is now 10,844.
🌍 7. GAME WORLD, MONSTERS & BOSSES
Monster Behavior
Monster behavior has been brought significantly closer to the original game.
    • Monster movement speed now matches the original client.
    • Fixed sudden monster teleportation.
    • Monster and boss spawn counts now match the original spawn locations.
    • Boss respawn timers have been adjusted to the original values.
    • Event bosses and late-game bosses use respawn timing information from GameXP.
Loot Drops & Pets
    • Items now drop directly onto the ground, as in the original Karos Online.
    • Summoned pets automatically collect dropped loot.
    • Automatic loot collection categories can be configured through the GM Control Panel.
Daily Quests
The daily quest system has been fixed.
Previously, each daily quest could be completed only once for the whole game. They are now available again every in-game day.
    • Daily quest reset occurs at 06:00.
    • Reset time is based on the system clock of the computer hosting the server.
    • The daily reset time can be changed through the GM Control Panel.
Quest System
All 1,621 quests have been checked for completion feasibility.
Quests that cannot currently be completed in this build, such as seasonal quests or Arena quests requiring unavailable NPCs, are no longer offered to players.
This prevents characters from getting stuck on quests that cannot be completed.
Dungeon Entrances
Access requirements for several dungeons have been corrected and implemented:
    • Luper Chapel Catacombs — access through the entrance mark.
    • Bell Tower — requires the corresponding pass.
    • Necromancer's Workshop — available from level 100 through Numiria.
    • Necromancer's Laboratory — requires the Assembled Key of Darkness.
    • Otherworld Laboratory — requires the corresponding key.
Pet System
Pet mechanics have been adjusted to match the original Karos Online.
    • Pet eggs accumulate experience from monster kills.
    • Experience is awarded only for monsters whose level is no lower than the character's level minus 10.
    • Hatching mechanics have been corrected.
    • Interaction with the NPC Melisa and the Receive function now follow the original logic.
NPCs & City Guards
    • Fixed NPCs and city guards disappearing after a character's karma changes.
    • Fixed character positioning after death: characters now correctly stand on the ground.
🧩 8. KAROS ARENA CONTENT (OPTIONAL)
    • The setup_client.bat step (tools/arena_install.py) merges the tables, maps and resources of the Karos Arena client with ours. It works only if you have the Arena client — it is not included in the build.
    • To revert: python -X utf8 tools/arena_install.py --revert.
    • Fixed a client crash about 3 seconds after startup: the merge corrupted the skillFireEffect table. If you installed Arena content with the previous version, run setup_client.bat again.
📊 UPDATE SUMMARY
This is one of the most extensive updates to the Karos Online Server Emulator so far.
A substantial amount of work has gone into restoring original gameplay mechanics, server logic, item systems, combat calculations, monster behavior, and numerous other game components.
Special attention has been given to implementing mechanics based on original client and server data rather than simply creating approximate replacements for the original game functionality.
Development is still ongoing. More fixes, improvements, and functionality expansions are planned for future releases.
Thank you to everyone following the development of this project!
KAROS ONLINE SERVER EMULATOR
Restoring the original mechanics. Bringing the world back to life.
