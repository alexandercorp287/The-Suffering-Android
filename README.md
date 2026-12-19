# The Suffering — Android (Xbox static recompilation)

Unofficial Android **arm64** port of *The Suffering* (Xbox, 2004, USA). **Source code is published in this repository.** The main code is based on [Anthonyp85/TheSuffering-Recomp](https://github.com/Anthonyp85/TheSuffering-Recomp) and was adapted for Android by [alexandercorp287](https://github.com/alexandercorp287). No game ISO, Xbox executable or generated game code is included.

> **See also / См. также:** the second part is also ported to Android — **[The Suffering: Ties That Bind — Android](https://github.com/alexandercorp287/The-Suffering2-Android)**.

## Video overview / Видео-обзор

[![The Suffering Android — video overview](https://img.youtube.com/vi/90tG1u91QdY/hqdefault.jpg)](https://www.youtube.com/watch?v=90tG1u91QdY&t=229s)

▶ [Watch on YouTube / Смотреть на YouTube](https://www.youtube.com/watch?v=90tG1u91QdY&t=229s)

---

## English

### What's new in 1.6.4

- **Soft aim assist (`AIM` button, on by default):** triggers only when you press **FIRE / RT** (with a short follow-through window after a quick tap), quickly snaps the camera to a hostile enemy near the crosshair and tracks it. Targets are filtered by aim cone, range and floor height; vertical aim direction is fixed.
- **Brightness control (`BRIGHT` button):** cycles host gamma boost **100% / 130% / 160% / 195% / 235%**, saved on the device.
- **Source code published** with build instructions and credits; RU/EN interfaces, full-screen aspect stretch, touch menus and the button layout editor are included.

### Download

Open the **[Releases](../../releases)** page and download one of the APKs:

| Build | Description |
|---|---|
| `TheSuffering-Android-1.6.4-EN.apk` | English interface (launcher, on-screen buttons, layout editor, aim assist, brightness) |
| `TheSuffering-Android-1.6.4-RU.apk` | Русский интерфейс (лаунчер, экранные кнопки, редактор раскладки, автоаим, яркость) |

Both builds run the same game and the same original English Xbox audio/video; only the app's own interface language differs. Pick the one you prefer.

### Requirements

- Android **8.0+** (API 26), **arm64-v8a** phone or tablet.
- GPU with **Vulkan 1.2** support (most Mali/Adreno GPUs from ~2018 onward; tested on Mali-G57 MC2 / Android 15).
- About **8 GB** of free storage for the Xbox disc image.
- Your own copy of the Xbox disc image **The Suffering (USA)**, e.g. `Suffering, The (USA).iso` (the game's `default.xbe` SHA-1 is `55c902f622047484bc6c7ea4b1b1d714da2096fc`). **The ISO is not included** in this repository or in the releases.
- A touchscreen; a Bluetooth/USB gamepad can also be used.

### Where to get the disc image

The port is built from the **USA** Xbox version (`default.xbe` SHA-1 `55c902f622047484bc6c7ea4b1b1d714da2096fc`). The ISO is not stored in this repository; download it from the Internet Archive:

- **The Suffering (USA) [Xbox ISO].zip** (~6.3 GB):
  https://archive.org/download/TheSufferingPrisonIsHell-LivBs/Xbox/The%20Suffering%20%28USA%29%20%5BXbox%20ISO%5D.zip
  MD5 of the ZIP: `c6226d53fb15fb040a1c9f2018ab05fb`

Unzip the archive and put the `.iso` file into the `thesuffering` folder as described below.

### Installation

1. **Install the APK**
   Download the EN or RU APK from **Releases**, open it on the phone and allow installing from unknown sources.

2. **Put the ISO into the right folder**
   On the phone's internal storage, create (or copy from this repository) the folder `thesuffering` in the storage root and put the ISO inside:

   ```
   Internal storage/
   └── thesuffering/
       └── Suffering, The (USA).iso
   ```

   Full path: `/storage/emulated/0/thesuffering/` (also shown as `/sdcard/thesuffering/`). Subfolders one level deep are also scanned. You can copy the files over USB (MTP) or with any file manager. This repository includes the `thesuffering` folder with a `PUT_ISO_HERE.txt` reminder.

3. **Grant "All files access"**
   Launch **The Suffering**. The app asks for file access — allow **All files access** (Android 11+: *Settings → Apps → The Suffering → Permissions → Files and media / All files access*). This is required to read the ISO from phone storage. Nothing is uploaded anywhere.

4. **Select the disc image (if needed)**
   The launcher finds `.iso` files in `/storage/emulated/0/thesuffering/` automatically. If it did not, tap **CHOOSE ISO** and pick `Suffering, The (USA).iso` manually.

5. **Start the game**
   Tap **START GAME**. The first start takes 15–40 seconds (loading the image and compiling/caching shaders); the opening Midway/Surreal logos follow. Wait for the main menu.

### Controls

- **Move / look:** touch the left half of the screen for the floating left stick, and the right half (not on a button) for the floating right stick.
- **On-screen buttons** (can be moved and resized in the layout editor):

  | Button | Xbox control | Action |
  |---|---|---|
  | **FIRE** | RT | Fire weapon / attack |
  | **JUMP** | A | Jump / climb / dismount |
  | **USE** | X | Interact (doors, items, hold for crates) |
  | **RELOAD** | B | Reload weapon |
  | **GRENADE** | LT | Throw grenade / creature swipe |
  | **INSANITY** | Y | Insanity / creature transformation |
  | **HEAL** | Black | Heal with Xombium |
  | **SWITCH** | D-Pad Right | Next weapon / item |
  | **TYPE** | D-Pad Up | Next inventory category (weapons, throwables, etc.) |
  | **FLASH** | R3 | Flashlight toggle |
  | **MENU** | Start | Pause / exit to menu |
  | **AIM** | toggle | Soft aim assist on/off (on by default; active while FIRE/RT is pressed) |
  | **BRIGHT** | toggle | Game brightness gamma: 100% / 130% / 160% / 195% / 235% |

- **Menus:** the gamepad is hidden while you are in menus; touching the screen works as a mouse pointer/click to select menu items. The **◄ Back** button in the top-left corner sends Back/Cancel (and skips opening logos). It returns automatically to the in-game pad once 3D gameplay is active.
- **Physical gamepad:** connect a Bluetooth or USB controller; it works together with (or instead of) the touch controls.

### Moving and resizing buttons

- Tap **⚙ EDIT** in the top-left corner (available in gameplay and in menus) to open the layout editor.
- **Drag** any button to move it.
- Tap a button to select it, then drag the **round corner handle** to resize it.
- Use **− / +** for fine size steps.
- Press **DONE** to save and close, or **RESET** to restore the default layout.
- The layout is saved automatically on the device (per-app storage) and survives restarts. The editor overlays live gameplay, so close it when you are done.

### Source code & credits

- **Base project (original static recompilation):** [Anthonyp85/TheSuffering-Recomp](https://github.com/Anthonyp85/TheSuffering-Recomp) — Xbox to native Windows (D3D12) and Linux/Steam Deck (Vulkan + SDL3). Many thanks to its author.
- **Android arm64 port and adaptation:** [alexandercorp287](https://github.com/alexandercorp287) — Android Vulkan runtime, SDL3 shell, touch controls with layout editor, mouse-like touch menus, soft aim assist, brightness gamma control, RU/EN launcher and build scripts.
- **Build instructions and source layout:** [BUILD_ANDROID.md](BUILD_ANDROID.md).
- The repository contains the port's own source code and **no game data**: no ISO, no `default.xbe` and no generated game translation units (`generated/`). Generate the game code locally from your own USA Xbox disc using the upstream recompiler.

### Notes & troubleshooting

- **"ISO not found":** make sure the file is in `/storage/emulated/0/thesuffering/`, the permission *All files access* is granted, and the image is the **USA** Xbox version; otherwise pick it with **CHOOSE ISO**.
- **Black screen / Vulkan error:** the device needs Vulkan 1.2. If the app refuses to start, report your phone model and GPU.
- **Low FPS:** wait for the first shader prewarm to finish, close background apps, and keep the phone from throttling.
- **Saves** are stored in the app's private data. Clearing app data or uninstalling the app will delete them.
- **Video/audio** is the original English Xbox version in both builds.

---

## Русский

> **Вторая часть также портирована на Android:** [The Suffering: Ties That Bind — Android](https://github.com/alexandercorp287/The-Suffering2-Android).

### Что нового в 1.6.4

- **Мягкий автоаим (кнопка «АИМ», включён по умолчанию):** срабатывает только при нажатии **ОГОНЬ / RT** (с коротким доводом после быстрого тапа), быстро доворачивает камеру на ближайшего врага у прицела и сопровождает его. Цели фильтруются по конусу, дальности и этажу; исправлено направление вертикальной доводки.
- **Регулировка яркости (кнопка «ЯРК»):** переключает гамма-усиление **100% / 130% / 160% / 195% / 235%**, выбор сохраняется на устройстве.
- **Исходный код опубликован** вместе с инструкцией по сборке и указанием авторства; также входят RU/EN интерфейс, растяжение на весь экран, сенсорные меню и редактор раскладки кнопок.

### Скачать

Откройте раздел **[Releases](../../releases)** и скачайте один из APK:

| Сборка | Описание |
|---|---|
| `TheSuffering-Android-1.6.4-RU.apk` | Русский интерфейс (лаунчер, экранные кнопки, редактор раскладки, автоаим, яркость) |
| `TheSuffering-Android-1.6.4-EN.apk` | English interface (лаунчер, кнопки и редактор на английском) |

Обе сборки запускают одну и ту же игру с оригинальными английскими видео и звуком Xbox; отличается только язык интерфейса самого приложения. Выбирайте удобный вариант.

### Требования

- Android **8.0+** (API 26), телефон или планшет **arm64-v8a**.
- Видеочип с поддержкой **Vulkan 1.2** (большинство Mali/Adreno примерно с 2018 года; проверено на Mali-G57 MC2 / Android 15).
- Около **8 ГБ** свободного места под образ диска Xbox.
- Свой образ диска Xbox **The Suffering (USA)**, например `Suffering, The (USA).iso` (`default.xbe` внутри имеет SHA-1 `55c902f622047484bc6c7ea4b1b1d714da2096fc`). **ISO не входит** в репозиторий и релизы.
- Сенсорный экран; при желании можно подключить Bluetooth/USB-геймпад.

### Где взять ISO

Порт собран на основе **USA**-версии Xbox (`default.xbe` SHA-1 `55c902f622047484bc6c7ea4b1b1d714da2096fc`). Сам ISO в репозитории не хранится — скачайте его с Internet Archive:

- **The Suffering (USA) [Xbox ISO].zip** (~6,3 ГБ):
  https://archive.org/download/TheSufferingPrisonIsHell-LivBs/Xbox/The%20Suffering%20%28USA%29%20%5BXbox%20ISO%5D.zip
  MD5 архива ZIP: `c6226d53fb15fb040a1c9f2018ab05fb`

Распакуйте архив и положите файл `.iso` в папку `thesuffering`, как описано ниже.

### Установка

1. **Установите APK**
   Скачайте RU или EN сборку из **Releases**, откройте файл на телефоне и разрешите установку из неизвестных источников.

2. **Положите ISO в нужную папку**
   Во внутренней памяти телефона создайте (или скопируйте из этого репозитория) папку `thesuffering` в корне хранилища и положите туда ISO:

   ```
   Внутренняя память/
   └── thesuffering/
       └── Suffering, The (USA).iso
   ```

   Полный путь: `/storage/emulated/0/thesuffering/` (он же `/sdcard/thesuffering/`). Подпапки на один уровень вглубь тоже проверяются. Файл можно закинуть по USB (MTP) или через любой файловый менеджер. В репозитории лежит готовая папка `thesuffering` с файлом-напоминанием `PUT_ISO_HERE.txt`.

3. **Дайте доступ ко всем файлам**
   Запустите **The Suffering**. Приложение попросит доступ к файлам — разрешите **«Доступ ко всем файлам»** (Android 11+: *Настройки → Приложения → The Suffering → Разрешения → Файлы и медиа / Доступ ко всем файлам*). Без этого нельзя прочитать ISO с памяти телефона. Никакие данные никуда не отправляются.

4. **Выберите образ (если нужно)**
   Лаунчер сам находит `.iso` в `/storage/emulated/0/thesuffering/`. Если не нашёл — нажмите **ВЫБРАТЬ ISO** и укажите `Suffering, The (USA).iso` вручную.

5. **Запустите игру**
   Нажмите **ЗАПУСТИТЬ ИГРУ**. Первый запуск занимает 15–40 секунд (загрузка образа и компиляция/кэширование шейдеров), затем идут логотипы Midway/Surreal. Дождитесь главного меню.

### Управление

- **Ходьба / обзор:** касание левой половины экрана создаёт плавающий левый стик, правой половины (не на кнопке) — правый стик.
- **Экранные кнопки** (их можно двигать и менять размер в редакторе):

  | Кнопка | Кнопка Xbox | Действие |
  |---|---|---|
  | **ОГОНЬ** | RT | Стрельба / атака |
  | **ПРЫЖОК** | A | Прыжок / залезть / спрыгнуть |
  | **ДЕЙСТВИЕ** | X | Взаимодействие (двери, предметы, удерживать для ящиков) |
  | **ПЕРЕЗАРЯД** | B | Перезарядка |
  | **ГРАНАТА** | LT | Бросок гранаты / удар существом |
  | **БЕЗУМИЕ** | Y | Превращение в существо (Insanity) |
  | **ЛЕЧИТЬ** | Black | Лечение ксобиумом |
  | **СМЕНА** | D-Pad вправо | Следующее оружие / предмет |
  | **ТИП** | D-Pad вверх | Следующая категория инвентаря (оружие, гранаты и т.д.) |
  | **ФОНАРЬ** | R3 | Вкл/выкл фонарь |
  | **МЕНЮ** | Start | Пауза / выход в меню |
  | **АИМ** | переключатель | Мягкий автоаим вкл/выкл (включён по умолчанию; работает при нажатии ОГОНЬ/RT) |
  | **ЯРК** | переключатель | Яркость игры: 100% / 130% / 160% / 195% / 235% |

- **Меню:** в меню игровой пад скрыт; касание экрана работает как курсор/клик мыши для выбора пунктов. Кнопка **«◄ Назад»** слева сверху отправляет «назад/отмена» (и пропускает вступительные логотипы). Когда начинается активный 3D-геймплей, пад появляется снова.
- **Физический геймпад:** Bluetooth/USB-контроллер работает вместе с сенсорным управлением (или вместо него).

### Как двигать и уменьшать кнопки

- Нажмите **⚙ РЕД.** слева сверху (доступно и в игре, и в меню) — откроется редактор раскладки.
- **Перетаскивайте** кнопки пальцем куда нужно.
- Коснитесь кнопки, чтобы выбрать её, затем тяните **круглый маркер у угла** — размер изменится.
- Кнопки **− / +** меняют размер точнее.
- **ГОТОВО** — сохранить и закрыть, **СБРОС** — вернуть раскладку по умолчанию.
- Раскладка сохраняется автоматически в памяти приложения и остаётся после перезапуска. Редактор рисуется поверх идущей игры — закрывайте его, когда закончили.

### Исходный код и авторство

- **Основной проект (статическая рекомпиляция Xbox):** [Anthonyp85/TheSuffering-Recomp](https://github.com/Anthonyp85/TheSuffering-Recomp) — Xbox → Windows (D3D12) и Linux/Steam Deck (Vulkan + SDL3). Большое спасибо автору.
- **Порт и адаптация под Android arm64:** [alexandercorp287](https://github.com/alexandercorp287) — Android Vulkan-рантайм, SDL3-оболочка, сенсорное управление с редактором раскладки, меню с сенсором как мышью, мягкий автоаим, регулировка яркости, RU/EN интерфейс и скрипты сборки.
- **Инструкция по сборке и структура исходников:** [BUILD_ANDROID.md](BUILD_ANDROID.md).
- В репозитории лежит только собственный код порта и **нет игровых данных**: ISO, `default.xbe` и сгенерированного кода игры (`generated/`). Код игры генерируется локально из вашего собственного диска Xbox USA с помощью рекомпилятора из основного проекта.

### Примечания и проблемы

- **«ISO не найден»:** проверьте, что файл лежит в `/storage/emulated/0/thesuffering/`, выдано разрешение «Доступ ко всем файлам», и образ именно **USA**-версии Xbox; иначе выберите файл через **ВЫБРАТЬ ISO**.
- **Чёрный экран / ошибка Vulkan:** нужен Vulkan 1.2. Если игра не запускается — напишите модель телефона и видеочип.
- **Низкий FPS:** дождитесь окончания первой компиляции шейдеров, закройте фоновые приложения, следите за нагревом.
- **Сохранения** хранятся во внутренних данных приложения. Очистка данных или удаление приложения удалит их.
- **Видео и звук** в обеих сборках — оригинальные, на английском.

---

## Disclaimer / Отказ от ответственности

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Midway Games, Surreal Software, Warner Bros. or any rights holder. *The Suffering* and all related trademarks, audio, video and game data belong to their respective owners. No game data or ISO is included in this repository or its releases; you must own the original Xbox disc to use it.

Неофициальный некоммерческий фанатский проект. Не связан с Midway Games, Surreal Software, Warner Bros. и правообладателями. Все права на *The Suffering*, звук, видео и игровые данные принадлежат их владельцам. Игровые данные и ISO в репозиторий и релизы не входят; для игры нужен собственный оригинальный диск Xbox.
