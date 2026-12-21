# Исследование модов — 21.12.2026

Цель: собрать атмосферный PvE/апокалиптический профиль на Escalation, не ломая встроенный арсенал карты.

## Подтверждённая основа

- Escalation — curated map, Workshop ID 3251926587.
- Карта 2048 × 2048 м; интерактивная карта показывает 1 572 zombie spawn points и 15 именованных локаций.
- Официальное описание подчёркивает собственный арсенал Escalation, анимации оружия и звуковой дизайн. Поэтому оружейные аддоны пока не нужны.

## Кандидаты для следующего этапа

- **Escalation Expansion Mod** — обнаружен в составе нескольких серверов на Escalation (около 36 MB). Точный Workshop ID и полный список зависимостей пока не подтверждены. Не включать до проверки страницы Workshop.
- **Zombie Patrol** — ID 3811886336, тип Server Curation. Требуется выяснить настройки и серверные требования; это не визуальный мод и не замена анимаций зомби.
- **AMOX Essentials+: Reactive FX** — ID 3581392894. Эффекты урона/состояний, но автор указывает на обязательный отдельный серверный плагин; работает в мультиплеере. Не включать в обычный клиентский набор.
- **Nordic Essentials - Effects** — ID 3172721713. Библиотека эффектов как зависимость Nordic Armory/Equipment; не самостоятельный графический мод.
- **Infected UI** — встречается на серверах Escalation, но это интерфейс, а не улучшение моделей/анимаций заражённых. Точный ID ещё не подтверждён.

## Исключения

- Escalation More Zombies (3695586730) — отдельная изменённая версия карты. Это альтернатива оригиналу, не аддон.
- M4A1 SOPMOD Block II (Animated) (2969353218) и Camera Mod (2778416233) — страницы показывают несовместимость/удаление; исключены.
- Глобальные шейдеры, переработку погоды и анимации зомби нельзя считать доступными, пока не найден конкретный совместимый мод с проверенными зависимостями.

## Источники

- Escalation Workshop: https://steamcommunity.com/sharedfiles/filedetails/?id=3251926587
- Данные карты Escalation: https://unturnedlord.com/maps/escalation/
- Zombie Patrol: https://steamcommunity.com/sharedfiles/filedetails/?id=3811886336
- AMOX Reactive FX: https://steamcommunity.com/sharedfiles/filedetails/?id=3581392894
- Nordic Essentials Effects: https://steamcommunity.com/sharedfiles/filedetails/?id=3172721713
- Escalation More Zombies: https://steamcommunity.com/sharedfiles/filedetails/?id=3695586730


## Дополнительная проверка Workshop — 21.12.2026

### Найдено по зомби

- **Zombie Patrol** — ID `3811886336`. По описанию это Server Curation с патрулированием/idle-поведением зомби на карте; автор заявляет работу в одиночной игре и в самостоятельно хостимой игре. Установка требует запуска `Install-OneClick.bat` из каталога Workshop. При этом текущая страница Steam показывает предупреждение об удалении/несовместимости. Поэтому мод НЕ включён в установочный список до выяснения статуса и безопасной проверки установщика.
- **Special Zombie Project: Framework** — ID `3815416212`. Технически интересен: заявлены собственные модели, анимации, звуки, AI и инъекция спавна новых мутантов. Но сам Framework не добавляет зомби; нужен отдельный mutant pack. В описании ID спринтера оставлен незаполненным (`{{SPRINTER_ID}}`). Страница также показывает предупреждение Steam об удалении/несовместимости. Не включать.
- Эти два проекта не подтверждают готовую замену анимаций всех обычных зомби на Escalation: один меняет поведение, второй требует отдельный пакет мутантов и ручную установку BepInEx.

### Графика, погода и освещение

- В поиске всплыли **PostProcessFX**, LUT/Color Correction, **gWeather**, **IFL Improved Flashlight** и другие визуальные аддоны, но проверенные совпадения относятся к Garry's Mod либо к другим играм/старым коллекциям, а не к Unturned. Не переносить их ID в конфиг Unturned.
- **Weather+ Expansion** (UnturnedForge) требует отдельный серверный Weather+ плагин и относится к серверной инфраструктуре, а не к обычному Steam Workshop клиентскому паку. Не включать в текущий Steam Workshop config.
- Текущая страница Escalation продолжает показывать её описание, контент и миллионы подписчиков, но также отображает системное предупреждение Steam «removed/incompatible». Это противоречивое состояние страницы: сохраняем Escalation как выбранную пользователем карту, однако перед финальной выдачей нужно проверить фактическую доступность подписки/загрузки в Steam-клиенте.

### Вывод

На этом этапе не найдено ни одного нового графического/погодного Workshop-мода, который можно безопасно подтвердить именно для Unturned + Escalation. В конфиги не добавлены неподтверждённые ID. Следующий поиск должен быть по точным Unturned-страницам и реальным тестам, а не по общим подборкам с одинаковыми названиями из других игр.


## Уточнение по Workshop ID и конфигурации — 21.12.2026

- **Escalation Stacking Mod** имеет точный ID `3339976367`, однако его собственная страница Steam прямо сообщает, что предмет удалён из сообщества и несовместим с Unturned. Несмотря на присутствие в списках серверов Escalation, в сборку НЕ добавлять.
- **Escalation Expansion Mod** подтверждён как элемент серверных списков Escalation (36 MB; несколько серверов), но доступный источник не раскрывает Steam Workshop ID. До получения точного ID и прямой страницы Workshop оставляем его кандидатом, не устанавливаем.
- Важное исправление конфигурации: официальная публикация разработчиков Unturned для Escalation указывает, что ID карты `3251926587` необходимо добавить в `File_IDs` файла `WorkshopDownloadConfig.json`, а в `Commands.dat` указать `Map Escalation`. Предыдущая пустая конфигурация была неполной для dedicated server.
- Steam-страница самой Escalation сейчас показывает системную пометку removed/incompatible, хотя карта продолжает отображаться в серверных списках. Поэтому окончательную доступность следует подтвердить загрузкой через Steam-клиент; не трактовать серверную статистику как гарантию, что новая подписка работает у каждого пользователя.

Источники:
- Официальное объявление Unturned с инструкцией `File_IDs` и `Map Escalation`: https://store.steampowered.com/news/posts/?appgroupname=Unturned&appids=304930&enddate=1720019899&feed=steam_community_announcements
- Escalation Stacking Mod (ID 3339976367): https://steamcommunity.com/sharedfiles/filedetails/?id=3339976367
- Серверный список с Expansion и Stacking: https://restoremonarchy.com/servers/85568392936538243/workshop


## Bodycam-камера и погода — дополнительная проверка

- Поиск "bodycam camera" дал популярные совпадения для Garry's Mod, не для Unturned. Их нельзя использовать в этой сборке. Подтверждённого актуального client-side camera sway/bodycam Workshop-мода для Unturned + Escalation пока нет.
- В Unturned уже есть штатные погодные системы: дождь/туман, грозы, снег и метели. Дополнительные типы погоды реализуются через Weather Assets и конфигурацию уровня; это работа с ассетами/настройками карты, а не универсальный графический Workshop-фильтр.
- Параметры погоды зависят от того, как конкретная карта настроена на поддерживаемые погодные типы. Поэтому нельзя гарантировать, что команда или сторонний погодный аддон изменит погоду на Escalation без тестирования самой карты.
- В текущем поиске не найдено проверенного клиентского Workshop-мода, который безопасно добавляет глобальные шейдеры, bodycam camera motion или переработанные погодные эффекты именно для Unturned + Escalation.

Источники:
- Unturned Weather: https://unturned.wiki.gg/wiki/Weather
- Weather Assets documentation: https://unturned-docs.readthedocs.io/en/latest/assets/weather-asset.html
- Level Config weather properties: https://unturned-docs.readthedocs.io/en/latest/mapping/level-config.html


## Проверка актуальных серверов Escalation — 21.12.2026

### Подтверждённые серверные наборы
- На действующем сервере **[EU] Infected #6** с картой Escalation обнаружены 4 Workshop items: Escalation, Infected UI (16.9 MB), Escalation Stacking Mod (1.4 MB), PSBEx | Infected (979 KB). Сервер использует Unturned 3.26.3.16 и RocketMod 4.9.3.18. Это подтверждает реальное использование, но два из трёх аддонов требуют проверки ID и того, нужны ли они в одиночной игре.
- На сервере **DeadAlive Escalation PVE #7** обнаружены Escalation, Vanilla Vehicles Legacy, DeadAlive Clothing и Escalation Stacking Mod. Это показывает, что Stacking Mod фактически загружается на работающих серверах Escalation, хотя статус его Workshop-страницы противоречив. Пока не добавлять в одиночный пак без прямого подтверждения доступности и совместимости.
- Список серверов показывает, что Infected UI используется на 25 серверах, Escalation Stacking Mod — на 43, Nordic Essentials Effects и Nordic Armory — по одному серверу. Это данные серверного мониторинга, не гарантия совместимости/качества для одиночной игры.

### Полезная настройка камеры (без модов)
- В официальном обновлении Unturned 3.28 добавлены настройки Viewmodel_AimingZoomRecoilReduction, Viewmodel_AimingMisalignmentMultiplier, Viewmodel_AimingJumpLandMultiplier, а также отключение motion sickness effects. В обновлении 3.25.8 добавлена отдельная настройка First-Person Arms Bobbing и возможность отключать camera shake / damage flinch на сервере.
- Эти штатные настройки позволяют приблизить ощущение bodycam без стороннего camera mod. Их следует тестировать отдельно: слишком сильное покачивание ухудшает прицеливание и может вызывать дискомфорт.
- Официальное обновление 3.25.8 добавило шаги зомби и ползунок их громкости, что уже улучшает атмосферу без модов.

Источники:
- Мониторинг серверов Escalation и список аддонов: https://www.restoremonarchy.com/servers?hasworkshop=true&map=escalation&pluginframework=rm
- EU Infected server: https://www.restoremonarchy.com/servers/85568392935927647
- DeadAlive PVE server: https://www.restoremonarchy.com/servers/85568392925889739
- Официальные обновления Unturned: https://store.steampowered.com/news/posts/?appgroupname=unturned&appids=304930&enddate=1757617659&feed=steam_community_announcements


## Уточнение по Escalation Expansion Mod — 21.12.2026

- Мониторинг серверов показывает Escalation Expansion Mod как отдельный Workshop item размером 36.0 MB, использовавшийся на 3–4 серверах и обновлявшийся в октябре 2026 года. Это подтверждает, что мод существует и используется с Escalation.
- Точный Workshop ID и публичная прямая страница Steam в доступных результатах пока не получены. Не добавлять ID по догадке.
- Escalation Stacking Mod (3339976367) остаётся исключённым из пользовательского пакета: несмотря на серверную статистику и свежую дату изменения, Steam-страница показывает удаление/несовместимость. Для dedicated server его нельзя считать надёжным элементом установки.
- В текущем серверном списке есть ещё несколько UI/предметных дополнений (Infected UI, PSBEx | Infected, DarkDamageDetector, Player Stats UI, HPBar, KillFeed++), но они не улучшают графику/анимации зомби и не должны засорять минималистичную bodycam-сборку без конкретной игровой пользы.

Дополнительные источники:
- Список Workshop items Pandahut #342: https://www.restoremonarchy.com/servers/85568392936538243/embed
- Поиск серверов Escalation по конкретным Workshop ID: https://www.restoremonarchy.com/servers?hasworkshop=true&map=Escalation
