# Привет, я Никита

Делаю веб-сервисы от идеи до запуска и сопровождаю их в продакшене: проектирую данные и API, собираю интерфейсы, настраиваю деплой, мониторинг и резервное копирование.

[Сайт](https://kravlab.ru) · [Telegram](https://t.me/kita_raw)

## Коммерческие проекты

Основной коммерческий стек и исходный код — в моём приватном GitLab, публично он закрыт.

| Проект | Что это |
|---|---|
| [Стриж](https://getstrizh.ru) | VPN-сервис по подписке для iPhone, Android и компьютера: вход по email или Telegram, оплата с внутреннего баланса, одна подписка на все локации. Личный кабинет и панель управления серверами. Бэкенд на Go, фронтенд на Next.js. |
| [Лермонтов VPN](https://lermovpn.ru) | VPN-сервис в Telegram: бот и мини-приложение, конфигурации WireGuard, OpenVPN и Xray, в том числе для роутеров. Своя сеть серверов с автоматической настройкой и мониторингом. Бэкенд на Django и Celery, фронтенд на Next.js. |
| [Решебник24](https://reshebnik24.ru) | Решает задачи по фото или тексту и объясняет решение. Один бот работает в Telegram, MAX и VK, есть веб-приложение и сайт. Бэкенд на FastAPI и aiogram, фронтенд на Next.js. |
| [Your-Days](https://your-days.ru) | Каталог исполнителей для праздников: фотографы, ведущие, артисты, декораторы. Поиск по городам и категориям, отзывы, платное размещение профиля. Бэкенд на Django, фронтенд на Next.js. |
| [Inviwed](https://inviwed.ru) | Сервис сайтов-приглашений на свадьбу: авторские шаблоны, анкета гостя, персональный домен. |
| СпортПротокол | Платформа для подготовки и проведения спортивных соревнований: план и жеребьёвка, оценки судей с планшетов, протоколы по формам правил. Пилот, первый вид спорта — художественная гимнастика. |
| Электронное судейство | Программа для секретаря и судей по художественной гимнастике. Работает в локальной сети без интернета. |
| ГдеБензин | Карта АЗС с актуальным наличием топлива по голосам водителей. |
| Бизнес-системы и сайты | CRM со сквозным учётом сделок «от звонка до оплаты», сайты на Next.js с CMS. |

## Telegram-боты

Разрабатываю ботов целиком: сценарии, мини-приложения, оплату, админку и размещение на сервере.

| Бот | Что делает |
|---|---|
| [Лермонтов VPN](https://t.me/Lermontov_VPN_Bot) | Продажа и управление VPN: тарифы, оплата, выдача конфигураций и QR-кодов, уведомления, мини-приложение. |
| [Стриж](https://t.me/strizh_app_bot) | Вход в сервис, подписка и личный кабинет в мини-приложении. |
| [Решебник24](https://t.me/homework_ai_bot) | Принимает фото или текст задачи и присылает решение с объяснением. Тот же код обслуживает MAX и VK. |
| Служба поддержки | Общая система для нескольких проектов: у каждого свой бот, а сотрудники отвечают в одной веб-панели. Написана на Go. |

## Открытые проекты

Практические и учебные работы с описанием и проверкой результата. Большинство можно запустить самостоятельно.

### Разработка и автоматизация

- [smart-house-contract-demo](https://github.com/kitaraw/smart-house-contract-demo) — вентиляция и отопление дома на Wiren Board: интерактивная модель, правила, развёртывание.
- [wireguard-rotator](https://github.com/kitaraw/wireguard-rotator) — переключение WireGuard-конфигураций в Linux и Windows, вручную или по таймеру.
- [happ-incy-smproxy-guide](https://github.com/kitaraw/happ-incy-smproxy-guide) — инструкция по Happ, Incy и SMProxy: официальные приложения и добавление подписки на телефоне и компьютере.
- [bash-automation-labs](https://github.com/kitaraw/bash-automation-labs) — пять модульных задач по автоматизации на Bash с требованиями и примерами.
- [shortest-path-algorithms](https://github.com/kitaraw/shortest-path-algorithms) — алгоритмы Дейкстры и Беллмана — Форда с пошаговой трассировкой и тестами.
- [algorithm-labs](https://github.com/kitaraw/algorithm-labs) — подборка лабораторных по алгоритмам на MATLAB, GNU Octave и C++.

### Информационная безопасность

- [torrent-blocking-lab](https://github.com/kitaraw/torrent-blocking-lab) — как Лермонтов VPN находит и блокирует торренты: подробный разбор и стенд с настоящими пакетами в Docker.
- [alpha-ctf-writeups](https://github.com/kitaraw/alpha-ctf-writeups) — разборы заданий Alpha CTF: веб, криптография, реверс-инжиниринг.
- [stc-pentest-portfolio-2025](https://github.com/kitaraw/stc-pentest-portfolio-2025) — технический разбор пентест-лаборатории из четырёх хостов на Linux и Windows.
- [windows-security-hardening-labs](https://github.com/kitaraw/windows-security-hardening-labs) — локальное укрепление Windows с обратимой проверкой на PowerShell.
- [linux-administration-security-labs](https://github.com/kitaraw/linux-administration-security-labs) — администрирование и безопасность Kali Linux с безопасной автоматизацией.
- [kaspersky-drone-security-architecture](https://github.com/kitaraw/kaspersky-drone-security-architecture) — предложение по архитектуре безопасности для хакатона «Лаборатории Касперского».

### Сети

- [linux-network-lab](https://github.com/kitaraw/linux-network-lab) — воспроизводимый стенд на Ubuntu: 7 виртуальных машин, 8 заданий, 125 скриншотов проверок.
- [gns3-cisco-network-labs](https://github.com/kitaraw/gns3-cisco-network-labs) — VLAN, EtherChannel и OSPF на Cisco в GNS3.
- [gns3-network-services-labs](https://github.com/kitaraw/gns3-network-services-labs) — статическая маршрутизация, NTP, DNS, DHCP и SSH в GNS3.
- [packet-tracer-network-security-labs](https://github.com/kitaraw/packet-tracer-network-security-labs) — VLAN, trunk, маршрутизация между VLAN и ACL в Packet Tracer.
- [packet-tracer-basic-lan-lab](https://github.com/kitaraw/packet-tracer-basic-lan-lab) — базовая локальная сеть в Packet Tracer с проверкой через ping и ARP.
- [network-traffic-analysis-labs](https://github.com/kitaraw/network-traffic-analysis-labs) — анализ PCAP и задания на Scapy с описанием находок.

### Системное программирование

- [windows-memory-labs](https://github.com/kitaraw/windows-memory-labs) — управление кучей и виртуальной памятью Windows на C++17 и Win32: RAII, CMake, CI.
- [8085-assembly-labs](https://github.com/kitaraw/8085-assembly-labs) — упражнения на ассемблере Intel 8085 с листингами и результатами.
- [java-awt-concurrency-labs](https://github.com/kitaraw/java-awt-concurrency-labs) — небольшие задания по Java AWT и многопоточности.
