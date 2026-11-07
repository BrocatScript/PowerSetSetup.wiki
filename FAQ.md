[![← Back to README](https://img.shields.io/badge/←%20Back%20to%20README-blue?style=for-the-badge&logo=github)](https://github.com/BrocatScript/PowerSetSetup)

**[English](#english)** &nbsp;&nbsp; 🌐 &nbsp;&nbsp; **[Русский](#русский)**

---

<a id="english"></a>

# FAQ

**Automatic setup deleted my other power plans. Is that a bug?**
No, it is intended: after choosing a mode only that plan remains. The program warns about it on the screen. To switch without deleting, use [Advanced settings → Activate a plan](Advanced-settings).

**How do I restore the standard Windows plans?**
Advanced settings → *Reset plans*. Custom plans may be removed by this.

**The plan "Maximum performance" is missing in Windows.**
Add it in Advanced settings → *Add a plan*, or just choose it in [Automatic setup](Automatic-setup): the program creates it if needed.

**The program says it supports only Windows.**
It works only on Windows 10 and 11, because it uses the system `powercfg` tool.

**Windows or my antivirus blocks the file.**
The program is new and not digitally signed. Download it only from [Releases](https://github.com/BrocatScript/PowerSetSetup/releases) and check the source before allowing it to run.

**Update check shows an error.**
Check your internet connection and try again. If it persists, send the log (see below).

**How do I report a problem?**
Create an [Issue](https://github.com/BrocatScript/PowerSetSetup/issues) or write to [brocatscript.support@gmail.com](mailto:brocatscript.support@gmail.com). Attach `logs/logs.txt` (it is next to the program and is rewritten on each launch, so send it right after the problem).

---

<a id="русский"></a>

# FAQ

**Автоматическая настройка удалила мои другие схемы. Это баг?**
Нет, так задумано: после выбора режима остаётся только эта схема. Программа предупреждает об этом на экране. Чтобы переключиться без удаления, используйте [Расширенные параметры → Активировать схему](Advanced-settings).

**Как вернуть стандартные схемы Windows?**
Расширенные параметры → *Сбросить схемы*. При этом пользовательские схемы могут быть удалены.

**В Windows нет схемы «Максимальная производительность».**
Добавьте её в Расширенные параметры → *Добавить схему* или просто выберите в [Автоматической настройке](Automatic-setup): при необходимости программа создаст её.

**Программа пишет, что работает только в Windows.**
Она работает только в Windows 10 и 11, потому что использует системную утилиту `powercfg`.

**Windows или антивирус блокирует файл.**
Программа новая и не имеет цифровой подписи. Скачивайте её только со страницы [Релизов](https://github.com/BrocatScript/PowerSetSetup/releases) и проверьте источник, прежде чем разрешать запуск.

**Проверка обновлений показывает ошибку.**
Проверьте подключение к интернету и повторите. Если не помогло, отправьте лог (см. ниже).

**Как сообщить о проблеме?**
Создайте [Issue](https://github.com/BrocatScript/PowerSetSetup/issues) или напишите на [brocatscript.support@gmail.com](mailto:brocatscript.support@gmail.com). Приложите `logs/logs.txt` (он лежит рядом с программой и перезаписывается при каждом запуске, поэтому отправляйте его сразу после проблемы).
