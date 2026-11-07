[![← Back to README](https://img.shields.io/badge/←%20Back%20to%20README-blue?style=for-the-badge&logo=github)](https://github.com/BrocatScript/PowerSetSetup)

**[English](#english)** &nbsp;&nbsp; 🌐 &nbsp;&nbsp; **[Русский](#русский)**

---

<a id="english"></a>

# Settings and updates

## Settings menu

| Item | What it does |
|---|---|
| Language settings | Interface language |
| Advanced scheme settings | Timeouts of the current power plan |
| Update settings | Beta versions, update format or method |
| Interface settings | Emoji in the interface on / off |

## Language

- Languages: **English** and **Русский**.
- **Auto language**: when on, the language follows the system language.
- You can also type `ru` or `en` in the main menu or in Settings.

## Advanced scheme settings (timeouts)

Shows the settings of the current plan and lets you change:

| Setting | Presets |
|---|---|
| Display off time | 0, 10, 15, 20 minutes or manual input |
| Time to enter sleep mode | 0, 10, 15, 20 minutes or manual input |
| Hard disk shutdown time | 0, 10, 15, 20 minutes or manual input |

- `0` means "never".
- Manual input understands units: `10m`, `1h 30m`, `90s`, `15h`.
- The values are set **for the mode "plugged in" (AC)** of the current plan.

## Checking for updates

Main menu → **Check for updates**. The program downloads the version information from the project's GitHub and shows one of the results:

- you have the latest version;
- a new version is available, with the changelog. If the update is marked as required, a warning is shown.

What happens next depends on how the program is installed:

| Version | How it updates |
|---|---|
| **Portable** | Offers to download an archive: ZIP, 7-Zip or RAR. The format can be remembered in *Update settings → Portable update format* |
| **Installed** | Opens the download or the release page. The method (Winget or GitHub) can be remembered in *Update settings → Update method* |

Downloads and links are allowed only from the project's GitHub (`github.com/BrocatScript`).

### Beta versions

*Update settings → Beta updates* includes beta versions in the check. By default they are off.

---

<a id="русский"></a>

# Настройки и обновления

## Меню настроек

| Пункт | Что делает |
|---|---|
| Настройки языка | Язык интерфейса |
| Расширенные настройки схемы | Таймауты текущей схемы электропитания |
| Настройки обновлений | Бета-версии, формат или способ обновления |
| Настройки интерфейса | Эмодзи в интерфейсе вкл / выкл |

## Язык

- Языки: **English** и **Русский**.
- **Автоопределение языка**: когда включено, язык берётся из системы.
- Язык также можно переключить вводом `ru` или `en` в главном меню или в настройках.

## Расширенные настройки схемы (таймауты)

Показывает параметры текущей схемы и позволяет изменить:

| Параметр | Варианты |
|---|---|
| Время отключения дисплея | 0, 10, 15, 20 минут или ручной ввод |
| Время перехода в спящий режим | 0, 10, 15, 20 минут или ручной ввод |
| Время отключения жёсткого диска | 0, 10, 15, 20 минут или ручной ввод |

- `0` означает «никогда».
- Ручной ввод понимает единицы: `10m`, `1h 30m`, `90s`, `15ч`.
- Значения задаются **для режима «от сети» (AC)** текущей схемы.

## Проверка обновлений

Главное меню → **Проверить обновления**. Программа загружает информацию о версиях с GitHub проекта и показывает один из результатов:

- у вас последняя версия;
- доступна новая версия, с описанием изменений. Если обновление отмечено как обязательное, выводится предупреждение.

Что будет дальше, зависит от типа установки:

| Версия | Как обновляется |
|---|---|
| **Портативная** | Предлагает скачать архив: ZIP, 7-Zip или RAR. Формат можно запомнить в *Настройки обновлений → Формат портативного обновления* |
| **Установленная** | Открывает загрузку или страницу релиза. Способ (Winget или GitHub) можно запомнить в *Настройки обновлений → Способ обновления* |

Скачивание и открытие ссылок разрешено только с GitHub проекта (`github.com/BrocatScript`).

### Бета-версии

*Настройки обновлений → Бета-обновления* добавляет бета-версии в проверку. По умолчанию выключено.
