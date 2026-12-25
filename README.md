<div align="center">

<img src="showcontroll.png" width="108" alt="ShowControll">

# ShowControll

**Управление звуком, видео и сценическими командами для живых шоу**  
Live show control for audio, video, MIDI and OSC

[![Windows x64 · EXE](https://img.shields.io/badge/Windows%20x64%20%C2%B7%20EXE-1769AA?style=for-the-badge)](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Setup.exe) [![macOS Apple Silicon · DMG](https://img.shields.io/badge/macOS%20Apple%20Silicon%20%C2%B7%20DMG-384657?style=for-the-badge)](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Mac.dmg)

[Последняя версия · Latest release](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest)　 • 　[Все версии · All releases](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases)　 • 　[English](#english)

</div>

## Установка

| Система | Скачать | Первый запуск |
| --- | --- | --- |
| Windows 10 / 11, 64 бита | [ShowControll-Setup.exe](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Setup.exe) | Запустите установщик из своей учётной записи. |
| macOS 12+, Apple Silicon (M1 и новее) | [ShowControll-Mac.dmg](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Mac.dmg) | Откройте образ, перетащите ShowControll в «Программы» и запустите оттуда. |

Для установки достаточно одного файла из таблицы. Файлы `.json` и `.nupkg` на странице релиза нужны для автообновления.

**Обновления** доступны в **Help → Check for updates…**. Для проверки при запуске включите **Check for updates at startup**. В **Update channel** выберите **Stable** для выступлений или **Beta** для тестирования.

<details>
<summary>Первый запуск и предупреждения системы</summary>

Установщик Windows не имеет цифровой подписи издателя. На Mac используется локальная подпись без нотариального заверения Apple. Система может показать предупреждение. Перед запуском проверьте источник файла и его SHA-256 в разделе Assets соответствующего релиза. При первом использовании камеры и микрофона macOS запросит разрешение.

</details>

## Работа с шоу

| Задача | Возможности |
| --- | --- |
| Запуск по GO | Кью-листы, группы, паузы, фейды, циклы и секции |
| Репетиции | Сетка BPM, маркеры, отсчёт перед стартом и таймкод |
| Звук и видео | Матрица маршрутизации, несколько аудиоустройств, видеовыходы, маппинг, камеры и микрофоны |
| Управление оборудованием | Секвенсоры MIDI и OSC, сетевой MIDI, приём OSC и широковещательная отправка |
| Работа команды | Экран сцены, веб-пульт для телефона или планшета, резервный компьютер и журнал шоу |

### Как перенести OSC-секвенцию

1. Откройте OSC cue и выберите **Network → Sequence… → Export…**.
2. Перенесите файл `.oscseq` на другой компьютер с ShowControll 1.3.37 или новее.
3. В новой OSC cue откройте **Network → Sequence… → Import…**, выберите файл и нажмите **Save track**.

Файл сохраняет команды, время, циклы и карту темпа. На втором компьютере остаются его IP и порт. Проверьте получателя перед **Play test** — кнопка отправляет реальные команды.

---

## English

**Windows 10 / 11 x64** · [Download the installer](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Setup.exe) and run it from your user account.  
**macOS 12+ on Apple Silicon** · [Download the disk image](https://github.com/ilyabaranovrul-rgb/ShowControll-release/releases/latest/download/ShowControll-Mac.dmg), drag ShowControll to Applications and launch it from there.

Use **Help → Check for updates…** or enable **Check for updates at startup**. Choose **Stable** for shows or **Beta** for testing. The updater reads the JSON and NUPKG files automatically.

The Windows installer is unsigned. The Mac app uses an ad hoc signature without Apple notarization. If your system shows a warning, check the source and SHA-256 digest in the release assets before opening the file.

### Running a show

- Launch cue lists, groups, fades, loops and slices with **GO**. Rehearse with beat grids, markers, count-ins and timecode.
- Route audio across devices, map video outputs and work with cameras and microphones.
- Sequence MIDI and OSC, receive OSC commands and connect network MIDI devices.
- Use the stage display, web remote, backup computer and show log.

### Transfer an OSC sequence

Choose **Network → Sequence… → Export…** and copy the `.oscseq` file to another computer running ShowControll 1.3.37 or later. Open a new OSC cue and choose **Network → Sequence… → Import… → Save track**.

Messages, timing, loops and the tempo map travel with the file. The destination IP and port stay local. Check the receiver before using **Play test**, which sends live commands.

