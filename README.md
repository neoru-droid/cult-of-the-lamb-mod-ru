<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/cult-of-the-lamb/)

# Cult of the Lamb - Cult Codex Mod Menu v1.0 [EN / RU], Cheat Engine Table (.CT) & Starter Save

In-game Tarot Spread & Ritual Wheel mod menu (`winhttp.dll` + `CultCodex.dll`), standalone Cheat Engine table (`.CT`, +15), and Day-1 Starter Save verified on Steam build `27132732` (`v1.5.26.1060`). Open the overlay with `F1`, `F2`, or gamepad `L3 + R3`, switch `EN / RU` on the fly, and press `Alt+0` to roll back all active toggles. All packages and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/cult-of-the-lamb/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/826f5fae-c287-46a1-a2c5-bb9f72689da1)

Included packages:
- **Mod Menu (`CultOfTheLamb-CultCodex-v1.0.zip`)**: bilingual `EN / RU` overlay with Steam Deck 80% auto-scale.
- **Cheat Engine Table (`CultOfTheLamb-CheatTable-v1.0.zip`, `CultOfTheLamb_EN_v1.0.CT`, `CultOfTheLamb_RU_v1.0.CT`)**: +15 dynamic scripts for Cheat Engine `7.5+`.
- **Starter Save (`CultOfTheLamb-Save-v1.0.zip`)**: Day 1 rich early-game start in Save Slot 3 (`slot_2.mp` + `meta_2.mp`), all 4 Crusades untouched.

![Cult Codex v1.0 Floating Tarot Spread & Ritual Wheel](docs/screenshots/tab0_settlement_en.png)

## Features

- **Cult Base & Ritual Wheel**: interactive 6-orb wheel (auto-collect Devotion and structure resources, free 0-CD temple rituals, lock Faith 85/85, no hunger/illness/fatigue, ageless followers), 1-click base miracles (clear waste, grow crops, finish builds, instant Feast/Brainwash/Enrichment/Blood Moon rites), weather, simulation speed, **Freeze Time of Day**, **Unlock All Building Blueprints**, dual-branch Doctrines (unlock both opposing branches at once), Bishop/Boss summoner (Narinder, Leshy, Heket, Kallamar, Shamura, Webber), and all skins & fleeces.
- **Follower Forge**: live roster with search, loyalty bars, Disciple promotion, Golden Skull Necklace, negative-trait cleaner, 79-trait positive picker, summon, and resurrection.
- **Crusade Arsenal & Combat**: 3 one-click build presets, Lv.10 Demon Squad (3 companions), live Fleece switcher, searchable Weapons, Curses, Relics, and Tarot Cards with native icons, God Mode, **One-Hit Kill** (safe for boss invincible phases), Infinite Fervor, **Instant 0-CD Relic Charge**, 2x Damage, Lamb scale, floor boss warp, and full floor map reveal.
- **System & Backups**: 3-slot offline save snapshots (copies `slot_*` and `meta_*` in both `.mp` and `.json` formats without touching settings), Mini-HUD, and `Alt+0` full rollback.
- **Cheat Engine Table (+15)**: God Mode, One-Hit Kill, 2x Damage, Infinite Fervor, Instant 0-CD Relic Charge, Run Speed x1.5, Lock Faith 100%, No Hunger/Illness/Fatigue, Ageless Followers, Freeze Time of Day, Free Rituals 0 CD, Max Follower Loyalty, +5,000 Devotion, +5,000 Gold & +500 resources, and +4 Blue Hearts.
- **Starter Save (Slot 3, Day 1)**: prologue finished and cult grounds unlocked with 0 bosses defeated, 25,000 Gold, 5,000 Devotion, 100% Faith, large resource stockpile (Wood, Stone, Bones, Berries, Crystals, Silk, Refined Bars, Sin, God Tears), unlocked blueprints, skins, fleeces, and 4 healthy followers.

## Screenshots

| Cult Base & Ritual Wheel | Follower Forge & Trait Editor |
| :---: | :---: |
| ![Cult Base & Ritual Wheel](docs/screenshots/tab0_settlement_en.png) | ![Follower Forge](docs/screenshots/tab1_followers_en.png) |

| Crusade Arsenal & Combat Sandbox | System, Backups & Steam Deck 80% |
| :---: | :---: |
| ![Crusade Arsenal](docs/screenshots/tab2_crusade_en.png) | ![System & Backups](docs/screenshots/tab3_system_en.png) |

## Install

### Mod Menu (Windows)
1. Close Cult of the Lamb.
2. Download `CultOfTheLamb-CultCodex-v1.0.zip` from [GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest).
3. Extract `winhttp.dll` and the `CultCodex` folder next to `Cult Of The Lamb.exe`.
4. Launch the game and press `F1` or `F2` (`L3 + R3` on gamepad). To remove, delete `winhttp.dll` and `CultCodex`.

### Mod Menu (Steam Deck / Linux)
1. Unpack the archive and run `sh install-steamdeck.sh`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Cheat Engine Table (.CT)
Open `CultOfTheLamb_EN_v1.0.CT` in Cheat Engine `7.5+`, attach to `Cult Of The Lamb.exe` after loading a save, and toggle the options you need.

### Starter Save
1. Close Cult of the Lamb and press `Win+R`, then paste `%USERPROFILE%\AppData\LocalLow\Massive Monster\Cult Of The Lamb\saves\` (create the folder if missing).
2. Copy `slot_2.mp` and `meta_2.mp` from `CultOfTheLamb-Save-v1.0.zip` into that folder and load Save Slot 3.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `CultOfTheLamb-CultCodex-v1.0.zip` | 0 / 66 | `ae84d47dcf0208e020a3cae023ea48e58bfa0819e399360cded12c684ce2d2bd` | [Open](https://www.virustotal.com/gui/file/ae84d47dcf0208e020a3cae023ea48e58bfa0819e399360cded12c684ce2d2bd) |
| `CultCodex.dll` (inside ZIP) | 0 / 69 | `a13883baced4cf1b9e36c22970c255558b433641f2477ac4e354ac585f57ebf2` | [Open](https://www.virustotal.com/gui/file/a13883baced4cf1b9e36c22970c255558b433641f2477ac4e354ac585f57ebf2) |
| `winhttp.dll` (inside ZIP) | 0 / 69 | `64a28ed4c60198fabcbea30f8db0fba42aed6ca7e94ae0484b4d8001ba656e8a` | [Open](https://www.virustotal.com/gui/file/64a28ed4c60198fabcbea30f8db0fba42aed6ca7e94ae0484b4d8001ba656e8a) |
| `CultOfTheLamb-CheatTable-v1.0.zip` | 0 / 64 | `c08a15b16b79f597882fec296a39c12e5dc7f5df6b90dbd599d06c199362e72e` | [Open](https://www.virustotal.com/gui/file/c08a15b16b79f597882fec296a39c12e5dc7f5df6b90dbd599d06c199362e72e) |
| `CultOfTheLamb_EN_v1.0.CT` | 0 / 61 | `913bc5d74aeeb7bf75cf4bda0df94949f516962cc84ee7fc286db3d15fec7cae` | [Open](https://www.virustotal.com/gui/file/913bc5d74aeeb7bf75cf4bda0df94949f516962cc84ee7fc286db3d15fec7cae) |
| `CultOfTheLamb_RU_v1.0.CT` | 0 / 60 | `bd9dd600d4ed10927ea0b7b73fb6c307f0a3251e4d9305850424a2a74323e5ef` | [Open](https://www.virustotal.com/gui/file/bd9dd600d4ed10927ea0b7b73fb6c307f0a3251e4d9305850424a2a74323e5ef) |
| `CultOfTheLamb-Save-v1.0.zip` | 0 / 63 | `27681edb97d847b037d5e7fc2247ee32e91b737f3c6fa6a9754f3de67598e9e7` | [Open](https://www.virustotal.com/gui/file/27681edb97d847b037d5e7fc2247ee32e91b737f3c6fa6a9754f3de67598e9e7) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.github.io/en/games/cult-of-the-lamb/)
- [Boosty (voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Cult of the Lamb - Мод-меню «Книга Культа» v1.0 [EN / RU], таблица .CT и стартовое сохранение

Сделал для Cult of the Lamb внутриигровой расклад Таро с живым Колесом Ритуалов (`winhttp.dll` + `CultCodex.dll`), отдельную таблицу Cheat Engine (`.CT`, +15) и стартовое сохранение Дня 1 (проверено на свежем билде Steam `27132732`, `v1.5.26.1060`). Меню открывается по `F1`, `F2` или `L3 + R3` на геймпаде, язык переключается на лету (`EN / RU`), а `Alt+0` откатывает все включённые режимы. Все файлы открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/cult-of-the-lamb/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/826f5fae-c287-46a1-a2c5-bb9f72689da1) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Книга Культа v1.0 - Расклад Таро и Колесо Ритуалов](docs/screenshots/tab0_settlement_ru.png)

## Что умеет комплект

- **Поселение и Колесо Ритуалов:** 6 печатей на вращающемся кольце (автосбор преданности и добычи, бесплатные ритуалы 0 КД, Вера 85/85, без голода/болезней/усталости, вечная молодость), чудеса базы в 1 клик (уборка, мгновенный урожай, достройка, мгновенные Пир/Грибной ритуал/Пожертвования/Кровавая луна), погода, ускорение поселения, **Заморозка времени суток**, **Открытие всех чертежей построек**, открытие обеих противоположных веток Доктрин сразу, призыв Епископов и Боссов (Нариндер, Леший, Хекат, Калламар, Шамура, Веббер), а также все облики и руны.
- **Кузница Адептов:** живой список культа с поиском, лояльностью, возведением в Ученики, Золотым Черепом, очисткой минусов, пикером 79 позитивных черт, призывом и воскрешением.
- **Поход и Боевая Песочница:** 3 готовых билда в 1 клик, Свита из 3 Демонов Lv.10, смена рун на лету, каталог оружия, проклятий, реликвий и карт Таро с поиском и родными иконками, бессмертие, **убийство с 1 удара** (не ломает неуязвимые фазы боссов), бесконечное рвение, **мгновенная перезарядка реликвии (0 КД)**, 2x урон, масштаб Ягнёнка, телепорт к боссу этажа и открытие всей карты этажа.
- **Система и бэкапы:** 3 слота офлайн-снимков сохранений (копирует `slot_*` и `meta_*` в форматах `.mp` и `.json`, не трогая настройки), мини-HUD, авто-масштаб 80% на Steam Deck и полный откат по `Alt+0`.
- **Таблица Cheat Engine (+15):** бессмертие, убийство с 1 удара, 2x урон, бесконечное рвение, заряд реликвии 0 КД, скорость бега x1.5, Вера 100%, без голода/болезней, вечная молодость, заморозка дня, бесплатные ритуалы 0 КД, макс. лояльность, +5 000 преданности, +5 000 золота и +500 ресурсов, +4 синих сердца.
- **Стартовое сохранение (Слот 3, День 1):** пролог пройден, база открыта, все 4 крестовых похода и сюжет впереди (0 боссов). На счёте 25 000 золота, 5 000 преданности, Вера 100%, крупный запас дерева, камня, костей, ягод, кристаллов, шёлка, слитков, 50 Греха и 25 Слёз Бога, открыты чертежи построек, облики, руны и 4 здоровых последователя.

## Скриншоты

| Поселение и Колесо Ритуалов | Кузница Адептов и редактор черт |
| :---: | :---: |
| ![Поселение и Колесо Ритуалов](docs/screenshots/tab0_settlement_ru.png) | ![Кузница Адептов](docs/screenshots/tab1_followers_ru.png) |

| Поход, Арсенал и Боевая Песочница | Система, Бэкапы и О программе |
| :---: | :---: |
| ![Поход и Арсенал](docs/screenshots/tab2_crusade_ru.png) | ![Система и Бэкапы](docs/screenshots/tab3_system_ru.png) |

| Таблица Cheat Engine v1.0 (+15) | Стартовое сохранение (День 1, 25 000 золота) |
| :---: | :---: |
| ![Таблица Cheat Engine в работе](docs/screenshots/ce_live.png) | ![Стартовое сохранение Дня 1](docs/screenshots/starter_save.png) |

## Установка

### Мод-меню (Windows)
1. Закрой Cult of the Lamb.
2. Скачай `CultOfTheLamb-CultCodex-v1.0.zip` из [GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest).
3. Распакуй `winhttp.dll` и папку `CultCodex` рядом с `Cult Of The Lamb.exe`.
4. Запусти игру и нажми `F1` или `F2` (`L3 + R3` на геймпаде). Для удаления просто убери `winhttp.dll` и папку `CultCodex`.

### Мод-меню (Steam Deck / Linux)
1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Таблица Cheat Engine (.CT)
Открой `CultOfTheLamb_RU_v1.0.CT` в Cheat Engine `7.5+`, выбери процесс `Cult Of The Lamb.exe` после загрузки сейва и отмечай нужные пункты.

### Стартовое сохранение
1. Закрой Cult of the Lamb, нажми `Win+R` и открой `%USERPROFILE%\AppData\LocalLow\Massive Monster\Cult Of The Lamb\saves\` (если папки `saves` нет, создай её).
2. Скопируй `slot_2.mp` и `meta_2.mp` из `CultOfTheLamb-Save-v1.0.zip` в эту папку и выбери 3-й слот в меню загрузки.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/cult-of-the-lamb-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/cult-of-the-lamb/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
