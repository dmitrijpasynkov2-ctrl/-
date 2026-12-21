# Исследование карт и модов — 21.12.2026

## Решение: Rio de Janeiro Remastered

Пользователь выбрал Rio de Janeiro Remastered как основу UNTURNED BODYCAM APOCALYPSE. Направление: городской survival-horror с плотной застройкой, тактическими столкновениями и bodycam-подачей.

### Подтверждённые сведения о карте

- Workshop ID: `3416057692`.
- Официальные заметки Unturned от 19 марта 2025 года подтверждают релиз в версии 3.25.3.0 и точное имя карты `Rio de Janeiro Remastered`.
- Для dedicated server официальный формат: ID в `File_IDs` файла `WorkshopDownloadConfig.json`, имя карты в `Commands.dat`.
- Steam-описание: до 37 видов оружия, собственный предметный пул, переработанные локации, безопасная зона Brocoió Island, NPC, задания и собственные транспортные средства.
- FAQ авторов: более 1500 уникальных предметов, 11 новых животных и переработанные визуальные ассеты; карта смешивает PvE/PvP.
- Wiki указывает Screamer как уникальный тип зомби, новые модели/локации и музыку.
- Сторонний индекс Restore Monarchy показывает Workshop-пакет около 507 MB и активное использование карты на серверах.

### Противоречие со статусом Steam

Страница Workshop при прямом открытии показывает сообщение об удалении по правилам Steam Community и несовместимости с Unturned. Однако страница сохраняет более 2 млн подписчиков, а Restore Monarchy продолжает индексировать серверы на Rio Remastered. Нельзя утверждать, что новый пользователь точно сможет подписаться/скачать карту. Проверить фактическую доступность в Steam-клиенте. Не использовать сторонние перепаковки без подтверждения подлинности и совместимости.

### Конфликты и производительность

- FAQ авторов: если земля чёрная или карта пустая, отписаться от Rio de Janeiro Classic.
- Rio Classic и Remastered могут конфликтовать из-за общих ассетов; авторы рекомендуют отключить/удалить Classic.
- Classic снята с поддержки.
- В отзывах Workshop есть сообщения о тяжёлой загрузке и высокой нагрузке на ПК. Нужен тест на целевой системе до добавления тяжёлых модов.

## Результаты поиска модов для BODYCAM

- Поиск не подтвердил ни одного отдельного глобального shader/weather/camera mod, который был бы доказанно совместим с Rio Remastered.
- Не добавлять неподтверждённые названия вроде PostProcessFX/gWeather и не путать серверные плагины с Workshop-модами.
- Rio уже содержит собственный оружейный пул (до 37 видов оружия), уникальные предметы, переработанные модели/локации, собственную музыку и Screamer. Внешний weapon pack с большой вероятностью создаст лишнее дублирование и нарушит баланс.
- Special Zombie Project: Framework (3815416212) — экспериментальный BepInEx framework; сам по себе не добавляет зомби, требует отдельные mutant packs. Пока не включать.
- Zombie Patrol (3811886336) — серверно-ориентированная настройка поведения/спавна, отдельная установка и предупреждения Steam; не включать без проверки.
- AMOX Essentials+: Reactive FX (3581392894) — требует отдельный серверный plugin; не является универсальным клиентским графическим модом.
- Nordic Essentials - Effects (3172721713) — зависимость экосистемы Nordic, не самостоятельный универсальный графический мод.
- Infected UI — интерфейсный мод, не перерабатывает модели/анимации зомби; точный ID не подтверждён.

### Практические наблюдения по серверам Rio

- Restore Monarchy показывает серверы Rio, работающие без plugin framework и только с Workshop-картой. Это подтверждает, что карта не требует обязательного RocketMod/OpenMod для базового запуска.
- На серверных листингах есть варианты настроек зомби с изменённым Spawn_Chance и шансами Sprinter/Acid/Burner/Flanker. Это серверные параметры, не отдельные Workshop-моды. Не копировать без теста; использовать как будущие настройки сложности.
- На части серверов Rio встречаются дополнительные UI/utility mods и More Farming Mod - Rio. Они не решают задачи графики, bodycam или анимаций, поэтому пока не включать.

## Текущие конфигурационные файлы

- `workshop-ids.json`: Rio de Janeiro Remastered / 3416057692; статус ожидает проверки свежей установки.
- `WorkshopDownloadConfig.json`: `File_IDs: [3416057692]`.
- `Commands.dat`: `Map Rio de Janeiro Remastered`.

## Следующий этап

1. Проверить свежую загрузку и запуск Rio.
2. Убедиться, что Rio Classic отключена.
3. Провести тест производительности на чистой карте.
4. Найти и проверить отдельные UI/audio/camera дополнения.
5. Настроить атмосферный PvE-профиль зомби после теста базовой карты.
6. Добавлять только точные Workshop ID с проверенными зависимостями; не объявлять мод verified без фактического запуска.

## Проверенные источники

- Официальные заметки Unturned о релизе Rio: https://store.steampowered.com/news/posts/?appids=304930&enddate=1743182406&feed=steam_community_announcements
- Официальный FAQ Rio Remastered: https://steamcommunity.com/workshop/filedetails/discussion/3416057692/601895505111348993/
- Steam Workshop Rio: https://steamcommunity.com/sharedfiles/filedetails/?id=3416057692
- Change Notes Rio: https://steamcommunity.com/sharedfiles/filedetails/changelog/3416057692
- Wiki Rio Remastered: https://unturned.wiki.gg/wiki/Rio_de_Janeiro_Remastered
- Restore Monarchy server index: https://restoremonarchy.com/servers?map=Rio+de+Janeiro+Remastered


## Дополнительное исследование: камера, графика и погода — 21.12.2026

### Нативные средства Unturned

Официальные патчноуты описывают штатные first-person параметры: Arms Bobbing, Explosion Camera Shake, Damage Flinch, FirstPerson_RecoilMultiplier, FirstPerson_AimingRecoilMultiplier, FirstPerson_AimingZoomRecoilReduction, Viewmodel_AimingMisalignmentMultiplier и Viewmodel_AimingJumpLandMultiplier. Они позволяют сформировать более тяжёлую и менее аркадную подачу оружия, но не дают полноценной bodycam-линзы.

Патчноуты также отмечают SMAA как дополнительный вариант сглаживания после обновления Unity 2022 LTS. Это штатная графическая опция, а не отдельный мод.

### Погода и атмосферный звук

Официальная документация Unturned WeatherAsset подтверждает настраиваемые параметры Ambient_Audio_Clip, Override_Fog, Override_Atmospheric_Fog, Shadow_Strength_Multiplier, Wind_Main и Effects. Эти данные относятся к созданию погодных ассетов/контента карты. Они не подтверждают существование универсального Workshop-мода для глобальной смены погоды на Rio.

### Проверка ложного совпадения

[UNRECORD] CAMERA (Workshop ID 3779403128) — мод для Garry's Mod, а не Unturned. Отброшен, не включать.

### Решение

Не добавлять новых Workshop ID без доказанной совместимости. Следующий реальный шаг — найти конкретные Unturned UI/audio/camera дополнения с прямыми Steam-страницами и проверить их зависимости; если таких нет, оставить чистую базу карты и использовать штатные игровые настройки. Bodycam lens effects пока не подтверждены.

### Новые официальные источники

- Unturned official patch notes / first-person options: https://store.steampowered.com/news/posts/?appids=304930&enddate=1759331843&feed=steam_community_announcements
- Unturned official 3.25.10.0 notes (Unity 2022 LTS, SMAA): https://store.steampowered.com/news/posts/?appgroupname=Unturned&appids=304930&enddate=1769932800&feed=steam_community_announcements
- Unturned modding docs — WeatherAsset: https://smartlydressedgames.github.io/Unturned-Docs/WeatherAsset.html
- False match, Garry's Mod camera addon: https://steamcommunity.com/sharedfiles/filedetails/?id=3779403128


### Дополнительная проверка Workshop camera/UI (21.12.2026)

- Найденные Unturned Camera Mod / Camera Mod 2 — это RP/CCTV-системы с размещаемыми камерами и наблюдением, а не first-person bodycam camera replacement. В описании Camera Mod 2 есть предупреждение о заметной нагрузке на клиент и сервер. Для одиночной атмосферной сборки Rio не подходят; не включать.
- По точечному поиску не найден подтверждённый универсальный Unturned audio overhaul, погодный мод или first-person camera replacement, совместимый с Rio Remastered.
- Не добавлять tactical apparel/weapon collections только ради реализма: они добавляют предметы, а не меняют визуальную подачу; Rio уже имеет большой собственный предметный и оружейный набор.
