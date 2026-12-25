<p align="center"><img src="assets/banner.svg" alt="Баннер AssetStudio для Android" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">AssetStudio для Android</h1>

<p align="center">Экспериментальный порт AssetStudio на .NET для Android: выбор папки и экспорт поддерживаемых ассетов Unity прямо на устройстве.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square" alt="Платформа: Android">
  <img src="https://img.shields.io/badge/.NET-C%23-512BD4?style=flat-square" alt=".NET / C#">
  <img src="https://img.shields.io/badge/status-experimental-orange?style=flat-square" alt="Статус: экспериментальный">
  <a href="https://github.com/FoxCoderGit/assetstudio-android/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/assetstudio-android?style=flat-square" alt="Звёзды на GitHub"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="Лицензия: MIT">
</p>

<p align="center">
  <a href="https://github.com/Perfare/AssetStudio">Исходный AssetStudio</a> ·
  <a href="#-сборка">Сборка</a> ·
  <a href="#-область-применения-и-ограничения">Область применения и ограничения</a> ·
  <a href="NOTICE.md">NOTICE.md</a>
</p>

> **Статус: экспериментальный.** Это исходники экспериментального порта, а не готовый к распространению продакшен-Release APK. Проверена компиляция Debug; проверка работы на устройствах и полный аудит зависимостей/безопасности остаются отдельной работой.

## ✨ Что умеет

Экспериментальный порт [AssetStudio](https://github.com/Perfare/AssetStudio) на .NET для Android. Выберите папку через Storage Access Framework Android и экспортируйте поддерживаемые объекты Unity через foreground-сервис с отображением прогресса — прямо на устройстве, без отдельной копии AssetStudio: проект приложения ссылается на включённое ядро на C#.

| Возможность | Подробности |
| --- | --- |
| 📁 Выбор папки | Через Storage Access Framework Android |
| ⚙️ Фоновый экспорт | Foreground-сервис с отображением прогресса |
| 🧩 Пути экспорта | Текстуры, текст, аудио и сырые объекты |
| 📱 Включённые ABI | Библиотеки текстур Android для **arm64-v8a** и **x86_64** (другие ABI не поставляются) |
| 🎯 Минимальный Android | API 24 |

## 🔨 Сборка

Установите .NET SDK 10, его Android-workload и поддерживаемые Android SDK/JDK:

```sh
dotnet workload install android
dotnet build AssetStudio.Android/AssetStudio.Android.csproj -c Debug
```

- Минимальный Android API — 24.
- `build_debug.cmd` и `install_debug.cmd` — ярлыки для Windows.
- Debug APK появляются в обычном выводе `bin/Debug` .NET Android.

### Нативные декодеры

Чтобы воспроизвести включённые нативные декодеры, установите Android NDK r27+ и CMake/Ninja:

```sh
python tools/build_native.py --ndk /path/to/ndk
```

Используйте `--cmake` / `--ninja`, чтобы указать пути к исполняемым файлам. Линкер использует выравнивание ELF 16 КБ; оба включённых ABI пересобраны из включённых исходников.

## 🗂️ Структура репозитория

| Путь | Содержимое |
| --- | --- |
| `AssetStudio.Android/` | Слой Android |
| `AssetStudio-0.16.47/` | Исходный код на C# |
| `tools/build_native.py` | Пересобирает включённые нативные декодеры |

## ⚠️ Область применения и ограничения

- Фактическая поддержка экспорта зависит от версии Unity, объекта и наличия декодера. Некоторые форматы и необязательные операции на базе FBX/FMOD могут завершаться ошибкой или откатываться к сырым данным. Эта первая публикация — не гарантия совместимости с каждым ассетом Unity.
- Публичный снимок обновляет утилиту работы с изображениями до .NET 8 и актуальных совместимых API ImageSharp. У зависимостей SixLabors свои условия, отдельные от исходников под MIT: см. <https://sixlabors.com/pricing/>. Закреплённый пакет ImageSharp 3.2 требует подходящего лицензионного ключа SixLabors для Release-сборок; ключ не включён.
- Restore/build по-прежнему сообщают о предупреждениях совместимости устаревшего фреймворка BitStream и анализатора уровня Android API.
- У ImageSharp 3.2 также есть опубликованная проблема с tiled-TIFF ([GHSA-v76p-62qx-wwq2](https://github.com/advisories/GHSA-v76p-62qx-wwq2)); этот снимок исходников не рекламируется как усиленный парсер для враждебных файлов. Его текстурный путь строит изображения из декодированных пикселей Unity.
- Игр, извлечённых коммерческих ассетов, личных экспортов и ключей подписи не включено. При распространении сохраняйте исходные уведомления в [NOTICE.md](NOTICE.md) и LICENSE.

---

Русский: экспериментальный перенос AssetStudio на Android с выбором папки и фоновым экспортом.

## Другие проекты FoxCoderGit

- [adb-scrcpy-orchestrator](https://github.com/FoxCoderGit/adb-scrcpy-orchestrator) — автопереподключающиеся беспроводные сессии ADB для нескольких устройств с зеркалами scrcpy в сетке.
- [epk3-emoji-pack](https://github.com/FoxCoderGit/epk3-emoji-pack) — компактный формат паков emoji 64×64 с оптимизатором на Python и декодером на Java для Android.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — просмотр файлов APK/XAPK/APKM/ZIP локально в браузере, без загрузки на сервер.
- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — неофициальный клиент Telegram для Android с плагинами на Python.
