# Сети и Windows-инфраструктура

## Если нет связи

1. Есть линк? Проверяем кабель, интерфейс, состояние порта.
2. Есть правильный IP и шлюз? Windows: `ipconfig /all`. Linux: `ip -br addr`, `ip route`.
3. Работает DNS? `Resolve-DnsName example.com` или `getent hosts example.com`.
4. Доступен нужный порт? `Test-NetConnection <host> -Port 443`. Даже при успешном ping приложение может быть недоступно.

**Если не работает доменный вход:** обязательно проверить DNS, доступность контроллера домена и время. Если вход работает, но политика не применяется, смотрим `gpresult /r`.

<details>
<summary>Подробный справочник и примеры</summary>

Шпаргалка для диагностики и собеседования. Все адреса условные; это не описание рабочей сети.

| Механизм | Что делает |
| --- | --- |
| Физический уровень | Кабель, радио, линк и скорость интерфейса. Линк не гарантирует IP. |
| MAC / Ethernet | Адрес в локальном канальном сегменте. Коммутатор учит, за каким портом виден MAC. |
| VLAN | Разделение на L2-сегменты; access обычно отдаёт кадры без тега, trunk переносит несколько VLAN с тегами (есть особенности native VLAN). |
| ARP | В IPv4 находит MAC следующего локального адресата или шлюза. IPv6 использует NDP. |
| IP / маска | Адрес и граница подсети. Для другой подсети нужен маршрут. |
| Шлюз / routing | Куда отправлять пакет в другую сеть; таблица маршрутов выбирает путь. |
| DHCP | Выдача IP, маски, шлюза, DNS, срока аренды. IPv4: Discover → Offer → Request → Ack. |
| DNS | Преобразование имён и поиск служб; A/AAAA: адреса; PTR: обратное имя; SRV: расположение службы. |
| TCP / UDP | TCP устанавливает надёжное соединение с портом, UDP передаёт датаграммы без такого же встроенного подтверждения. |
| HTTP / TLS | HTTP: запросы и ответы приложения; TLS защищает передачу и проверяет сторону по сертификату. |
| NAT | Преобразование адресов/портов, не равно firewall, маршрутизации или VPN. |

## Отказ связи: слой за слоем

| Шаг | Windows | Linux |
| --- | --- | --- |
| Интерфейс и адрес | `Get-NetAdapter`, `ipconfig /all` | `ip -br link`, `ip -br addr` |
| Соседи | `arp -a`, `Get-NetNeighbor` | `ip neigh` |
| Маршрут и шлюз | `route print` | `ip route` |
| ICMP | `ping <IP>` | `ping -c 3 <IP>` |
| Имя | `Resolve-DnsName example.com` | `getent hosts example.com`, `dig example.com` при наличии |
| TCP порт | `Test-NetConnection <host> -Port 443` | `curl -I https://example.com` для HTTPS; `ss -ltnp` для локального listener |
| HTTP ответ | `curl.exe -I https://example.com` | `curl -I https://example.com` |
| Служба на сервере | `Get-Service`, `Get-NetTCPConnection -State Listen` | `systemctl status <service>`, `ss -ltnp` |

ICMP может блокироваться, поэтому ping не доказывает доступность HTTP/SSH/RDP. 401 обычно означает необходимость аутентификации или ошибку при её проверке. 403 означает отказ в доступе, 404 сообщает об отсутствии ресурса, 500 указывает на ошибку приложения. При 502/503 нужно проверить прокси, upstream и готовность сервиса. Проверять конкретный ответ и лог.

При эскалации: время, физическая точка/порт, MAC/IP, VLAN (если известно), наблюдение линка и счётчиков, ожидаемая подсеть, что проверено. Не публиковать реальные служебные адреса.

## Домен: DNS, Kerberos, GPO, сертификаты

Клиент через DNS SRV находит DC, выполняет аутентификацию и получает доступ к ресурсам. DHCP выдаёт сетевые параметры, DNS помогает найти DC, синхронизация времени необходима для Kerberos.

- AD DS: каталог пользователей, компьютеров, групп, других объектов. OU: структура для делегирования и применения GPO; группа: членство для разрешений.
- Kerberos: клиент получает TGT, затем билет к конкретной службе. Время важно; наличие объекта компьютера в AD не доказывает, что с ним сейчас есть связь.
- GPO может быть создана, но не примениться из-за scope, OU, фильтрации или связи. Проверять результат на клиенте.
- Configuration Manager: развёртывание ПО, ОС, пакетов и конфигураций; не заменяет AD или DNS.
- 802.1X: контроль доступа через коммутатор/точку и RADIUS/NPS. При EAP-TLS клиент и сервер используют сертификаты для установления доверия. Это не просто «компьютер получил Kerberos и значит подключён к Wi-Fi». Конкретное решение зависит от метода EAP и политики.

Read-only проверки в лаборатории:

```powershell
ipconfig /all
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.lab.example
nltest /dsgetdc:lab.example
w32tm /query /status
klist
gpresult /r
whoami /groups
```

Заменять lab.example только на разрешённый домен. Политики, сертификаты и пароль менять исключительно после определения причины и согласования.

## Лабораторная (план, не зачёт)

Стенд с одним DC, клиентом и отдельной сетью: IP вручную и через DHCP; правильный/неправильный DNS; проверить поиск DC; создать OU/группу, применить одну GPO, посмотреть gpresult; безопасно смоделировать потерю доступа на одноразовой VM, вернуть конфигурацию. Не устраивать отказ в рабочей инфраструктуре.

Источники: [AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview), [DNS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds), [Kerberos](https://learn.microsoft.com/troubleshoot/windows-server/windows-security/kerberos-authentication-troubleshooting-guidance), [EAP-TLS](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/certificate-requirements-eap-tls-peap).

</details>
