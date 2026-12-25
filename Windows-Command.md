# Windows и PowerShell: шпаргалка

## Если пользователь позвал из-за проблемы

**Не работает устройство.** Открываем Диспетчер устройств, смотрим код проблемы и активный драйвер. `pnputil /enum-devices /problem` помогает найти проблемные устройства; журнал установки находится в `C:\Windows\INF\setupapi.dev.log`.

**Компьютер тормозит.** Диспетчер задач: CPU, память, диск. Затем `Get-WinEvent -LogName System -MaxEvents 40`: смотрим события около времени сбоя.

**Не работает домен или политика.** `ipconfig /all` проверяет сетевые параметры; `klist` и `w32tm /query /status` помогают проверить билеты и время; `gpresult /r` показывает результат применения GPO.

Сначала выясняем причину. Изменения AD, реестра, разделов и драйверов выполняем только на разрешённом оборудовании.

<details>
<summary>Подробный справочник и примеры</summary>

> На рабочем оборудовании сначала диагностика и разрешение на изменение. Примеры с AD, дисками и реестром предназначены для согласованной лаборатории. Не хранить реальные пароли и учётные записи в командной истории или Git.

## 📁 Навигация и работа с файлами (cmd)

Команда | Что делает | Частые аргументы | Пример | Аналог в Linux
---|---|---|---|---
`cd <папка>` | Сменить папку | `cd ..` (на уровень вверх) | `cd C:\Windows` | `cd`
`dir` | Показать содержимое папки | `/a` (включая скрытые), `/s` (с подпапками) | `dir /a` | `ls`
`mkdir <папка>` | Создать папку | | `mkdir C:\script` | `mkdir`
`rmdir /s /q <папка>` | Удалить папку с содержимым | `/s` (с подпапками), `/q` (без спроса) | `rmdir /s /q C:\temp` | `rm -rf`
`copy <файл1> <файл2>` | Скопировать файл | `/y` (без подтверждения) | `copy a.txt b.txt` | `cp`
`move <файл1> <папка/>` | Переместить/переименовать | | `move file.txt C:\new\` | `mv`
`del <файл>` | Удалить файл | `/f` (принудительно), `/s` (рекурсивно) | `del /f /s *.tmp` | `rm`
`type <файл>` | Вывести содержимое файла | | `type C:\log.txt` | `cat`
`notepad <файл>` | Открыть в Блокноте | | `notepad C:\script.ps1` | `nano`

## ⚡️ PowerShell (современный инструмент)

Команда | Что делает | Пример | Аналог в Linux (bash)
---|---|---|---
`Get-ChildItem` (или `dir`, `ls`) | Показать содержимое папки | `Get-ChildItem -Recurse` | `ls -R`
`Set-Location` (или `cd`) | Сменить папку | `Set-Location C:\` | `cd`
`Get-Content <файл>` (или `cat`) | Прочитать файл | `Get-Content log.txt -Tail 50` | `tail -n 50`
`Select-String <паттерн>` | Найти текст в файлах | `Get-ChildItem -Recurse \*.log \| Select-String "ERROR"` | `grep -r "ERROR"`
`Get-Process` | Список процессов | `Get-Process \| Where-Object {$_.CPU -gt 50}` | `ps aux \| awk`
`Stop-Process -Name <имя>` | Остановить процесс | `Stop-Process -Name notepad` | `killall`
`Get-Service` | Список служб | `Get-Service \| Where-Object {$_.Status -eq "Running"}` | `systemctl list-units`
`Restart-Service <имя>` | Перезапустить службу | `Restart-Service Spooler` | `systemctl restart`
`Get-EventLog -LogName System` | Просмотр событий | `Get-EventLog -LogName System -Newest 50` | `journalctl -xe`
`Test-Connection <хост>` | Пинг (аналог ping) | `Test-Connection ya.ru -Count 2` | `ping -c 2`
`Resolve-DnsName <хост>` | NSLookup (аналог nslookup) | `Resolve-DnsName lab.local` | `nslookup` или `dig`
`Get-NetIPAddress` | Показать IP-адреса | `Get-NetIPAddress \| Where-Object {$_.AddressFamily -eq "IPv4"}` | `ip a`
`Get-NetTCPConnection` | Показать открытые порты | `Get-NetTCPConnection -State Listen` | `ss -tulpn` или `netstat`
`Invoke-WebRequest <URL>` | Скачать файл (аналог wget/curl) | `Invoke-WebRequest -Uri example.com/file.zip -OutFile file.zip` | `wget` или `curl`

## 🌐 Сеть и диагностика

Команда | Что делает | Пример | Аналог в Linux
---|---|---|---
`ipconfig` | Показать IP-конфигурацию | `ipconfig /all` (подробно) | `ip a`
`ping <хост>` | Проверить доступность | `ping -t ya.ru` (бесконечно) | `ping`
`tracert <хост>` | Трассировка маршрута | `tracert google.com` | `traceroute`
`nslookup <имя>` | Запрос DNS | `nslookup lab.local` | `nslookup` или `dig`
`netstat -an` | Показать все соединения и порты | `netstat -an \| findstr "LISTENING"` | `ss -an` или `netstat`
`route print` | Показать таблицу маршрутизации | | `route -n`
`arp -a` | Показать ARP-таблицу | | `arp -n`
`Get-NetNeighbor` (PowerShell) | То же, что arp -a | | `ip neigh`

## 👥 Управление Active Directory (PowerShell, модуль AD)

Команда | Что делает | Пример
---|---|---
`Get-ADUser -Filter *` | Получить всех пользователей | `Get-ADUser -Filter * -Properties *`
`New-ADUser` | Создать нового пользователя | `New-ADUser -Name "Иванов Иван" -SamAccountName i.ivanov -UserPrincipalName i.ivanov@lab.local -Enabled $true -AccountPassword (Read-Host "Пароль лабораторного пользователя" -AsSecureString)`
`Remove-ADUser <логин>` | Удалить пользователя | `Remove-ADUser -Identity i.ivanov -WhatIf`
`Get-ADGroup -Filter *` | Получить все группы | `Get-ADGroup -Filter "Name -like 'Dept*'"`
`Add-ADGroupMember` | Добавить пользователя в группу | `Add-ADGroupMember -Identity "Dept_IT" -Members i.ivanov`
`Get-ADComputer -Filter *` | Получить все компьютеры в домене | `Get-ADComputer -Filter "Name -like 'PC*'"`
`Get-ADOrganizationalUnit` | Получить список OU | `Get-ADOrganizationalUnit -Filter *`

## 🖥️ Конфигурация системы и реестр

Команда | Что делает | Пример
---|---|---
`regedit` | Открыть редактор реестра | (запуск из командной строки)
`Get-ItemProperty -Path <путь>` | Чтение значения реестра (PS) | `Get-ItemProperty -Path "HKCU:\Control Panel\Desktop" -Name Wallpaper`
`Set-ItemProperty -Path <путь>` | Запись значения реестра (PS) | `Set-ItemProperty -Path "HKCU:\Control Panel\Desktop" -Name WallpaperStyle -Value 2`
`systeminfo` | Информация о системе (версия ОС, патчи) |
`msinfo32` | Графическая утилита информации о системе |
`dxdiag` | Диагностика DirectX |

## 🛠️ Управление дисками и разделами

Команда | Что делает | Пример
---|---|---
`diskmgmt.msc` | Открыть оснастку "Управление дисками" | (запуск из командной строки)
`diskpart` | Утилита командной строки для работы с дисками | `list disk`: просмотр; `clean` уничтожает структуру разделов выбранного диска, не использовать без отдельной проверки и backup.
`Get-Disk` (PowerShell) | Просмотр дисков | `Get-Disk \| Where-Object {$_.OperationalStatus -eq "Online"}`
`New-Partition` (PowerShell) | Создать раздел | Только для проверенного пустого лабораторного диска; сначала `Get-Disk`.
`Format-Volume` (PowerShell) | Форматировать том | Только для правильно выбранного тестового тома, данные будут потеряны.
`Get-Volume` (PowerShell) | Просмотр томов | `Get-Volume -DriveLetter C`

## 🚀 Групповые политики (GPO)

Команда | Что делает | Пример
---|---|---
`gpmc.msc` | Открыть консоль управления групповыми политиками | (на сервере)
`gpupdate /force` | Принудительно обновить политики на клиенте |
`gpresult /r` | Показать применённые политики (на клиенте) |
`Get-GPO -All` (PowerShell) | Получить список всех GPO в домене | `Get-GPO -All \| Select DisplayName`
`New-GPO -Name <имя>` (PowerShell) | Создать новую GPO | `New-GPO -Name "TestPolicy"`

## 🔧 Полезное (для нашей лабы)

Команда/Действие | Описание | Пример
---|---|---
`Set-ExecutionPolicy RemoteSigned -Scope Process` | Разрешить запуск скриптов для текущей сессии PowerShell | Выполнять перед запуском `.ps1` скриптов.
`Add-WindowsCapability -Name Rsat.ActiveDirectory.DS-LDS.Tools... -Online` | Установка средств удалённого администрирования (RSAT) для AD на сервере |
`ConvertTo-SecureString <строка> -AsPlainText -Force` | Преобразовать строку в SecureString; AsPlainText не избавляет от утечки исходного литерала. Для интерактивного ввода Read-Host -AsSecureString. |
`Out-File -FilePath <путь> -Append` | Добавить строку в конец файла (для логов) | `"Лог: операция выполнена" \| Out-File -FilePath C:\log.txt -Append`
`Start-Transcript -Path <путь>` | Начать запись всего, что выводится в консоль, в лог-файл (полезно для отладки скриптов) |

## 🚫 Решение проблем (наши грабли)

Проблема | Причина | Решение
---|---|---
`Access is denied` при создании пользователя | Скрипт запущен без прав администратора домена | Проверить делегированные права и целевой OU. Использовать только необходимые разрешения, не повышать права вслепую.
`The password does not meet the requirements` | Пароль не соответствует политике сложности домена | Сформировать пароль, соответствующий действующей политике. Не ослаблять доменную политику ради одного теста.
Скрипт падает с ошибками про `-GivenName` | Неправильный перенос строк в команде `New-ADUser` | Сделать команду одной длинной строкой или расставить бэктики `` ` `` в конце строк.
Не работают политики для Edge | Нет ADMX-шаблонов Edge на сервере | Скачать и установить административные шаблоны Microsoft Edge.
Политика не применяется на клиенте | Не перелогинился или не та ветка GPO | Проверить `gpresult /r`. Применить политику к правильной OU (пользователи/компьютеры).

## 🔑 Работа с паролями и учётными записями

Действие | Команда (PowerShell)
---|---
Сбросить пароль пользователя | `Set-ADAccountPassword -Identity <логин> -NewPassword (Read-Host "Новый пароль" -AsSecureString)`
Включить учётную запись | `Enable-ADAccount -Identity <логин>`
Отключить учётную запись | `Disable-ADAccount -Identity <логин>`
Разблокировать учётную запись | `Unlock-ADAccount -Identity <логин>`
Запретить смену пароля при входе | `Set-ADUser -Identity <логин> -ChangePasswordAtLogon $false`

## 📜 История команд в PowerShell
*   `Get-History`: показать историю команд текущей сессии.
*   `history`: алиас для `Get-History`.
*   Стрелки вверх/вниз: прокрутка ранее введённых команд.
*   `Ctrl+R`: поиск по истории команд (как в Linux).

## Быстрая диагностика системного инженера

- `Get-ComputerInfo`, `Get-CimInstance Win32_OperatingSystem`: версия системы, разрядность, окружение.
- `Get-Command git,node,python,docker -ErrorAction SilentlyContinue`: какие команды действительно доступны в текущем PowerShell. Если Docker есть на Ubuntu VM, это не означает, что он установлен в Windows.
- `Get-WinEvent -LogName System -MaxEvents 40`: недавние системные события. Смотреть время, provider, ID, конкретный текст, а не только красный значок.
- `Get-Service`, `Get-Process`: живы ли процессы/службы. Не перезапускать без локализации причины.
- `pnputil /enum-devices /problem`: проблемные PnP-устройства (поддержка опций зависит от версии Windows; сверить `pnputil /?`). Журнал установки драйверов: `C:\Windows\INF\setupapi.dev.log`.
- Диспетчер задач → Память: доступно, committed/limit, paged/non-paged pool. Кеш или заполненная ОЗУ сами по себе не доказывают утечку; сравнивать в двух режимах.
- `whoami`, `whoami /groups`: текущая учётная запись и группы. Не публиковать вывод со служебными именами/ID.
- `w32tm /query /status`, `klist`: время и Kerberos-билеты. Рассинхрон времени может вызвать отказ входа даже при правильном пароле.
- `gpresult /r`: фактически применённые политики. GPO существует в консоли ≠ клиент её получил.

[Сети и домен](network-notes.md) · [Microsoft: диагностика Kerberos](https://learn.microsoft.com/troubleshoot/windows-server/windows-security/kerberos-authentication-troubleshooting-guidance) · [Безопасный ввод пароля](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/read-host).

</details>
