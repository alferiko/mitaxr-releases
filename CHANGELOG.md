## MitaXR 0.6.4 · Русский

### Предметы, ткань и исправления для Steam Frame

- **Предметы.** Теперь можно брать и бросать больше вещей, в том числе книги, кружки и геймпады. Захват учитывает форму предмета, а бросок — скорость и вращение руки. Если вытянуть нижнюю банку из стопки, верхняя упадёт.
- **Окружение.** В подвале можно открывать и закрывать дверцы шкафов рукой. У ряда предметов исправлены невидимые снизу поверхности.
- **Ткань.** Одежду и тряпки можно поднимать за край. Ткань свисает и соскальзывает с опоры, а бельё из корзины можно доставать по одной вещи.
- **Вид от первого лица.** Исправлена ситуация, когда при ходьбе и взгляде вниз шею и воротник персонажа было видно перед глазами.
- **Steam Frame.** Исправлен чёрный экран при переключении фиксированного фовеального рендеринга (FFR) со сглаживанием MSAA. При запуске игры Multiview теперь ждёт калибровки обоих глаз.
- **OpenXR.** Если система отклонит слой изображения, MitaXR сможет пропустить проблемный кадр и продолжить отрисовку.

**Обновление с 0.6.3.** На Quest откройте «О программе» → «Проверить обновления» или установите `MitaXR-0.6.4.apk` поверх текущей версии. Пересобирать кеш не нужно. На Steam Frame с настроенным Lepton завершите сеанс и замените `~/Applications/MitaXR/apk/base.apk` новым APK.

[Инструкция на русском](https://github.com/alferiko/mitaxr-releases/blob/main/README.ru.md) · [Скачать APK](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.4/MitaXR-0.6.4.apk)

---

## MitaXR 0.6.4 · English

### Object interactions, cloth physics and Steam Frame fixes

- **Grabbing and throwing.** You can pick up and throw more objects, including books, mugs and gamepads. Grips follow the shape of the object. Throws carry the speed and spin of your hand. Pull the bottom can out of a stack and the one above it falls.
- **Environment.** You can open and close basement cabinet doors by hand. Several objects now have visible undersides when you turn them over.
- **Cloth.** Pick up clothes and rags by a corner, watch fabric drape and slide off its support, or take laundry out of the basket one piece at a time.
- **First-person view.** Fixed an issue where the character’s neck and collar could block your view when looking down while walking.
- **Steam Frame.** Fixed a black screen when toggling fixed foveated rendering (FFR) with MSAA enabled. Multiview now waits for both eyes to be calibrated before starting.
- **OpenXR.** When the runtime rejects a composition layer, MitaXR can skip the affected frame and continue rendering.

**Updating from 0.6.3.** On Quest, open **About → Check for updates** or install `MitaXR-0.6.4.apk` over your existing version. You can keep your current cache. On Steam Frame with Lepton configured, end the session and replace `~/Applications/MitaXR/apk/base.apk` with the new APK.

[English instructions](https://github.com/alferiko/mitaxr-releases/blob/main/README.md) · [Download APK](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.4/MitaXR-0.6.4.apk)

**SHA-256** `3ea6a9c6ef687c1b2641a7b1eb506683a2ba28e4ef01c693d8b4fc287ab796ff`

---

## MitaXR 0.6.3 · Русский

**Универсальный профиль OpenXR** добавлен для **Meta Quest 2, Meta Quest Pro, Meta Quest 3S** и **Valve Steam Frame через Lepton**. На других автономных шлемах OpenXR, включая **PICO 4**, приложение выбирает тот же профиль автоматически. На **Meta Quest 3** сохранены прежняя проекция и встроенные модели Touch.

- В меню и на экранах загрузки новый профиль рисует отдельное изображение для каждого глаза. В игре Multiview учитывает положение глаз и поле зрения конкретного шлема.
- Если OpenXR предоставляет совместимые модели контроллеров, MitaXR показывает их в цветах MiSide с родной разметкой кнопок. В остальных случаях используются встроенные модели Touch.
- Для Steam Frame добавлены привязки кнопок, скорректировано расстояние до загрузочных панелей и предусмотрено хранение данных между сеансами Lepton.

**Совместимость.** На ПК проверены выбор профиля и расчёты стереопроекции. Для Quest 2, Quest Pro, Quest 3S и PICO 4 ещё нужна проверка на самих шлемах. На других устройствах запуск APK и работа кнопок зависят от реализации OpenXR. После изменения межзрачкового расстояния перезапустите MitaXR.

**Обновление с 0.6.2.** Откройте «О программе» → «Проверить обновления» или установите `MitaXR-0.6.3.apk` поверх текущей версии. Пересобирать кеш для этого выпуска не требуется. На Steam Frame с подготовленным окружением Lepton обновите постоянный `base.apk` после завершения сеанса.

[Инструкция на русском](https://github.com/alferiko/mitaxr-releases/blob/main/README.ru.md) · [Скачать APK](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.3/MitaXR-0.6.3.apk)

---

## MitaXR 0.6.3 · English

The **universal OpenXR profile** now covers **Meta Quest 2, Meta Quest Pro, Meta Quest 3S** and **Valve Steam Frame via Lepton**. Other standalone OpenXR headsets, including **PICO 4**, select the same profile automatically. **Meta Quest 3** retains its existing projection and built-in Touch models.

- The new profile renders menus and loading screens separately for each eye. During gameplay, Multiview uses the headset’s eye positions and fields of view.
- When OpenXR provides compatible controller models, MitaXR applies the MiSide color palette and keeps the original button markings. Built-in Touch models serve as a fallback.
- Steam Frame gains controller bindings, adjusted loading panel distances and support for persistent storage across Lepton sessions.

**Compatibility.** Desktop tests cover profile selection and stereo projection. Quest 2, Quest Pro, Quest 3S and PICO 4 still need on-device verification. APK launch and button support on other headsets depend on the OpenXR runtime. Restart MitaXR after adjusting your headset’s IPD.

**Updating from 0.6.2.** Open **About → Check for updates** or install `MitaXR-0.6.3.apk` over your existing version. You can keep your current cache. On Steam Frame with a configured Lepton environment, end the session before replacing the persistent `base.apk`.

[English instructions](https://github.com/alferiko/mitaxr-releases/blob/main/README.md) · [Download APK](https://github.com/alferiko/mitaxr-releases/releases/download/v0.6.3/MitaXR-0.6.3.apk)

**SHA-256** `a595bca25873c7601dfcb4c8f07016188520892def84cd03b35d6107bccd0aa1`

---

## MitaXR 0.6.2 · Русский

Первый публичный выпуск автономного VR-порта [MiSide](https://store.steampowered.com/app/2527500/MiSide/) для Meta Quest. Основное устройство для тестов — Quest 3 с контроллерами Touch. Проект продолжает развиваться.

- Загрузка игровых файлов из собственной библиотеки Steam прямо на шлем. Требуется купленная MiSide.
- Лаунчер на 34 языках, настраиваемые повороты и выбор руки для указателя. Схема Touch обновляется при изменении настроек.
- Режимы Application SpaceWarp 36/72 и 45/90 Гц. В новой установке по умолчанию выбран режим 45/90.
- Автоматическая проверка и загрузка обновлений из GitHub Releases. Перед установкой проверяются размер файла, SHA-256, версия, имя пакета и подпись.

**Установка.** Скачайте `MitaXR-0.6.2.apk` из раздела Assets и установите поверх предыдущей версии или на чистый шлем. При первом запуске разрешите доступ к файлам, войдите в Steam и дождитесь подготовки ресурсов.

**Следующие обновления.** Лаунчер проверяет новые выпуски при открытии раз в шесть часов или реже. В разделе «О программе» можно проверить обновления вручную и отключить автозагрузку. Для установки нажмите «Установить обновление» и подтвердите действие в системном окне. [Инструкция на русском](https://github.com/alferiko/mitaxr-releases/blob/main/README.ru.md)

---

## MitaXR 0.6.2 · English

First public release of the standalone [MiSide](https://store.steampowered.com/app/2527500/MiSide/) VR port for Meta Quest. Testing has focused on Quest 3 with Touch controllers. Development is ongoing.

- Download game files from your Steam library directly on the headset. You need to own MiSide on Steam.
- Choose from 34 launcher languages, customize turning and select a pointer hand. The Touch diagram reflects your settings.
- Application SpaceWarp modes for 36 FPS at 72 Hz and 45 FPS at 90 Hz. New installations default to 45/90.
- Automatic update checks and downloads from GitHub Releases. The launcher verifies file size, SHA-256, version, package name and signing certificate before installation.

**Installation.** Download `MitaXR-0.6.2.apk` under Assets and install it on the headset, over any earlier MitaXR build. For a fresh installation, grant file access, sign in to Steam and wait for the launcher to prepare the game files.

**Future updates.** The launcher checks on opening, at most once every six hours. Open **About** to check manually or turn automatic downloads off. Select **Install update** and confirm in the system installer. [English instructions](https://github.com/alferiko/mitaxr-releases#installation)

**SHA-256** `9340617987165fa6fcfc5f549d4c5f0092c0f1b6f00fb0cb8acbc189a81869a9`
