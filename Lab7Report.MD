# Report on bash homework

## Завдання на лабораторну роботу.

# 1. Розробка та практична перевірка скрипту мережевої діагностики (Завдання A)

Для виконання першого завдання розроблено bash-скрипт `network_scanner.sh`, у якому кожне підзавдання винесено в окрему функцію: вивід списку ключів при запуску без параметрів (`show_help`), сканування поточної підмережі з виводом IP-адрес і символічних імен (`scan_subnet` за ключем `--all`) та вивід відкритих системних TCP-портів (`show_open_tcp_ports` за ключем `--target`).

1. Створення скрипту та надання прав на виконання

Скрипт створено у робочій директорії та зроблено виконуваним за допомогою команди `chmod +x network_scanner.sh`

```
student@CsnKhai:~$ nano network_scanner.sh
student@CsnKhai:~$ chmod +x network_scanner.sh
```

Вміст першого файлу:

```
#!/bin/bash

# ------------------------------------------------------------------------------
# ФУНКЦІЯ 1: Вивід списку ключів та їхнього опису
# Викликається при запуску скрипту без аргументів або з ключами --help / -h
# ------------------------------------------------------------------------------
show_help() {
    echo "Використання: $0 [КЛЮЧ]"
    echo ""
    echo "Доступні ключі:"
    echo "  --all      Відображає IP-адреси та символічні імена (hostname) всіх активних хостів у поточній підмережі"
    echo "  --target   Відображає список відкритих системних TCP-портів"
    echo "  --help     Виводить цю довідку"
}

# ------------------------------------------------------------------------------
# ФУНКЦІЯ 2: Пошук IP-адрес та символічних імен усіх хостів у поточній підмережі
# ------------------------------------------------------------------------------
scan_subnet() {
    echo "=== Сканування поточної підмережі (--all) ==="

    local iface
    iface=$(ip route show default | awk '/default/ {print $5; exit}')
    if [[ -z "$iface" ]]; then
        iface=$(ip -4 -o addr show scope global | awk 'NR==1 {print $2}')
    fi

    local cidr
    cidr=$(ip -4 -o addr show dev "$iface" scope global | awk '{print $4; exit}')

    if [[ -z "$cidr" ]]; then
        echo "Помилка: не вдалося визначити поточну IPv4-підмережу."
        return 1
    fi

    echo "Інтерфейс: $iface | Підмережа: $cidr"
    printf "%-18s %s\n" "IP-АДРЕСА" "СИМВОЛІЧНЕ ІМ'Я"
    echo "--------------------------------------------------"

    if command -v nmap >/dev/null 2>&1; then
        nmap -sn "$cidr" | awk '
            /Nmap scan report for / {
                line = $0
                sub(/^Nmap scan report for /, "", line)
                if (line ~ /\(.*\)/) {
                    host = line
                    sub(/ \(.*/, "", host)
                    ip = line
                    sub(/^.*\(/, "", ip)
                    sub(/\)$/, "", ip)
                } else {
                    ip = line
                    host = "невизначено"
                }
                printf "%-18s %s\n", ip, host
            }'
    else
        local base_ip local_ip
        base_ip=$(echo "$cidr" | cut -d'/' -f1 | awk -F. '{print $1"."$2"."$3}')
        local_ip=$(echo "$cidr" | cut -d'/' -f1)

        # Очищаємо старі записи сусідів на інтерфейсі, щоб бачити свіжу картину
        ip neigh flush dev "$iface" >/dev/null 2>&1

        for i in $(seq 1 254); do
            ping -c 1 -W 1 "${base_ip}.${i}" >/dev/null 2>&1 &
        done
        wait

        {
            echo "$local_ip"
            ip neigh show dev "$iface" | awk '$1 ~ /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$/ && $NF ~ /REACHABLE|STALE|DELAY|PROBE/ {print $1}'
        } | sort -u -t. -k1,1n -k2,2n -k3,3n -k4,4n | while read -r ip; do
            local name=""
            if [[ "$ip" == "$local_ip" ]]; then
                name=$(hostname 2>/dev/null)
            elif command -v getent >/dev/null 2>&1; then
                name=$(getent hosts "$ip" 2>/dev/null | awk '{print $2; exit}')
            elif command -v host >/dev/null 2>&1; then
                name=$(host "$ip" 2>/dev/null | awk '/domain name pointer/ {print $NF; exit}' | sed 's/\.$//')
            fi
            [[ -z "$name" ]] && name="невизначено"
            printf "%-18s %s\n" "$ip" "$name"
        done
    fi
}

# ------------------------------------------------------------------------------
# ФУНКЦІЯ 3: Вивід списку відкритих системних TCP-портів
# ------------------------------------------------------------------------------
show_open_tcp_ports() {
    echo "=== Відкриті системні TCP-порти (--target) ==="

    # Використовуємо ss з ключами:
    #   -t : лише TCP-з'єднання
    #   -l : лише сокети у стані LISTEN (відкриті порти, що очікують підключень)
    #   -p : показує процес, який відкрив порт
    #   -n : не перетворює адреси та номери портів у символічні імена (виводить цифри)
    if command -v ss >/dev/null 2>&1; then
        ss -tlpn | awk '
            NR==1 {printf "%-8s %-24s %s\n", "СТАТУС", "ЛОКАЛЬНА АДРЕСА:ПОРТ", "ПРОЦЕС"; next}
            {
                proc = ""
                for (i=6; i<=NF; i++) proc = (proc == "" ? $i : proc " " $i)
                printf "%-8s %-24s %s\n", $1, $4, proc
            }'
    elif command -v netstat >/dev/null 2>&1; then
        # Якщо ss недоступний, використовуємо класичний netstat -tlpn та фільтруємо рядки LISTEN
        netstat -tlpn 2>/dev/null | awk '
            /LISTEN/ {
                printf "%-8s %-24s %s\n", $6, $4, $7
            }'
    else
        echo "Помилка: утиліти ss або netstat не знайдено."
        return 1
    fi
}

# ------------------------------------------------------------------------------
# ГОЛОВНА ФУНКЦІЯ: Маршрутизація аргументів командного рядка
# ------------------------------------------------------------------------------
main() {
    # Якщо параметри не передані ($# -eq 0), виводимо довідку та завершуємо роботу
    if [[ $# -eq 0 ]]; then
        show_help
        exit 0
    fi

    # Перевіряємо перший переданий аргумент і викликаємо відповідну функцію
    case "$1" in
        --all)
            scan_subnet
            ;;
        --target)
            show_open_tcp_ports
            ;;
        --help|-h)
            show_help
            exit 0
            ;;
        *)
            echo "Помилка: невідомий ключ '$1'"
            echo ""
            show_help
            exit 1
            ;;
    esac
}

# Передаємо всі аргументи скрипту у функцію main
main "$@"
```

2. Запуск скрипту без параметрів (перевірка довідки)

При запуску `./network_scanner.sh` без аргументів скрипт викликає функцію `show_help` та виводить список доступних ключів і їхній опис

```
student@CsnKhai:~$ ./network_scanner.sh
Використання: ./network_scanner.sh [КЛЮЧ]

Доступні ключі:
  --all      Відображає IP-адреси та символічні імена (hostname) всіх активних хостів у поточній підмережі
  --target   Відображає список відкритих системних TCP-портів
  --help     Виводить цю довідку
student@CsnKhai:~$
```

3. Практична перевірка ключа `--all` та ключа `--target`

Виконано запуск `./network_scanner.sh --all` для виявлення активних хостів у поточній підмережі та `./network_scanner.sh --target` для перегляду відкритих TCP-портів у системі

```
student@CsnKhai:~$ ./network_scanner.sh --all
=== Сканування поточної підмережі (--all) ===
Інтерфейс: eth0 | Підмережа: 192.168.0.215/24
IP-АДРЕСА    СИМВОЛІЧНЕ ІМ'Я
--------------------------------------------------
192.168.0.1        невизначено
192.168.0.104      невизначено
192.168.0.123      невизначено
192.168.0.149      невизначено
192.168.0.196      невизначено
192.168.0.203      невизначено
192.168.0.215      CsnKhai
192.168.0.235      невизначено
student@CsnKhai:~$
```

```
student@CsnKhai:~$ ./network_scanner.sh --target
=== Відкриті системні TCP-порти (--target) ===
СТАТУС ЛОКАЛЬНА АДРЕСА:ПОРТ ПРОЦЕС
LISTEN   127.0.0.1:6010
LISTEN   *:53
LISTEN   *:22
LISTEN   ::1:6010
LISTEN   :::53
LISTEN   :::22
student@CsnKhai:~$
```

Отриманий результат: скрипт коректно обробляє відсутність параметрів, знаходить хости у поточній підмережі за ключем `--all` та виводить відкриті системні TCP-порти за ключем `--target`.

---

# 2. Аналіз логів веб-сервера Apache за допомогою awk (Завдання B)

Для аналізу файлу `apache_logs.txt` створено скрипт `apache_log_parser.sh` з використанням `awk`, який відповідає на всі шість поставлених запитань: визначає IP з найбільшою кількістю запитів, найчастіше запитувану сторінку, кількість запитів з кожної IP-адреси, сторінки зі статусом `404`, годину пікового навантаження та пошукових ботів (`User-Agent` + `IP`).

1. Підготовка файлу логів та запуск скрипту аналізу

Вміст другого файлу:

```
#!/bin/bash

# Задаємо ім'я вхідного файлу логів у змінну для зручності
LOG_FILE="apache_logs.txt"

# Перевіряємо, чи існує файл у поточній директорії (-f перевіряє наявність звичайного файлу)
if [[ ! -f "$LOG_FILE" ]]; then
    echo "Помилка: Файл $LOG_FILE не знайдено у поточній директорії."
    exit 1 # Завершуємо скрипт з кодом помилки 1
fi

echo "=== Аналіз логу Apache ($LOG_FILE) ==="

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 1: IP-адреса з найбільшою кількістю запитів
# ------------------------------------------------------------------------------
echo -e "\n1. IP-адреса з найбільшою кількістю запитів:"
# 1. awk '{ip[$1]++} ...' — створює асоціативний масив 'ip', де ключем є 1-ше поле ($1 — IP-адреса),
#    і збільшує лічильник на 1 для кожного рядка з цим IP.
# 2. END {for (i in ip) print ip[i], i} — після читання всього файлу виводить: <кількість> <IP>.
# 3. sort -nr — сортує рядки за числовим значенням (-n) у зворотному порядку (-r, від більшого до меншого).
# 4. head -n 1 — залишає лише перший рядок (з максимальним значенням).
# 5. awk '{print ...}' — форматує фінальний вивід у зручний для читання вигляд.
awk '{ip[$1]++} END {for (i in ip) print ip[i], i}' "$LOG_FILE" | sort -nr | head -n 1 | awk '{print "IP: " $2 " (" $1 " запитів)"}'

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 2: Найчастіше запитувана сторінка
# ------------------------------------------------------------------------------
echo -e "\n2. Найчастіше запитувана сторінка:"
# У стандартному форматі логу Apache запит виглядає як: "GET /index.html HTTP/1.1"
# За пробілами: $6 = "GET, $7 = /index.html, $8 = HTTP/1.1"
# Використовуємо той самий алгоритм підрахунку через масив page[$7]++, що й для IP.
awk '{page[$7]++} END {for (p in page) print page[p], p}' "$LOG_FILE" | sort -nr | head -n 1 | awk '{print "Сторінка: " $2 " (" $1 " запитів)"}'

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 3: Кількість запитів з кожної IP-адреси
# ------------------------------------------------------------------------------
echo -e "\n3. Кількість запитів з кожної IP-адреси:"
# 1. printf "%-16s : %d\n", i, ip[i] — форматований вивід: вирівнює IP по лівому краю на 16 символів,
#    ставить двокрапку та виводить ціле число (%d) запитів.
# 2. sort -k3 -nr — сортує за 3-м стовпцем (-k3, де стоїть число запитів) у спадному порядку (-nr).
awk '{ip[$1]++} END {for (i in ip) printf "%-16s : %d\n", i, ip[i]}' "$LOG_FILE" | sort -k3 -nr

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 4: Неіснуючі сторінки (помилка 404)
# ------------------------------------------------------------------------------
echo -e "\n4. Неіснуючі сторінки, на які посилалися клієнти (код 404):"
# $9 у лозі Apache — це HTTP статус-код відповіді сервера (200, 301, 404, 500 тощо).
# Умова '$9 == 404' змушує awk обробляти лише ті рядки, де сервер повернув статус 404.
# Далі підраховуємо унікальні шляхи ($7) у масиві not_found.
awk '$9 == 404 {not_found[$7]++} END {for (p in not_found) printf "%-40s (%d разів)\n", p, not_found[p]}' "$LOG_FILE" | sort -k2 -nr

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 5: Час, коли сайт отримав найбільше запитів
# ------------------------------------------------------------------------------
echo -e "\n5. Час (година), коли сайт отримав найбільше запитів:"
# Поле $4 має вигляд: [17/May/2015:10:05:03
# Щоб згрупувати запити по годинах (а не по секундах), розбиваємо $4 за символом ":".
awk '{
    # split($4, t, ":") розрізає рядок на масив t:
    # t[1] = "[17/May/2015", t[2] = "10" (година), t[3] = "05" (хвилина), t[4] = "03" (секунда)
    split($4, t, ":");
    
    # substr(t[1], 2) відрізає перший символ "[" від дати, отримуємо "17/May/2015"
    # Формуємо ключ вигляду "17/May/2015 10:00"
    hour = substr(t[1], 2) " " t[2] ":00";
    
    # Збільшуємо лічильник запитів для цієї години
    req_time[hour]++;
} END {
    # Виводимо кількість запитів та часовий проміжок для подальшого сортування
    for (h in req_time) print req_time[h], h
}' "$LOG_FILE" | sort -nr | head -n 1 | awk '{print "Час: " $2 " " $3 " (" $1 " запитів)"}'

# ------------------------------------------------------------------------------
# ЗАВДАННЯ 6: Пошукові боти (User-Agent + IP)
# ------------------------------------------------------------------------------
echo -e "\n6. Пошукові боти, які заходили на сайт (IP + User-Agent):"
# User-Agent містить пробіли, тому стандартне розділення за пробілами не підходить.
# Використовуємо прапорець -F'"', щоб розділити рядок за подвійними лапками:
#   $1 -> IP, дата, час (все до перших лапок)
#   $2 -> HTTP-запит ("GET /... HTTP/1.1")
#   $3 -> статус-код та розмір відповіді
#   $4 -> Referer (звідки прийшов користувач)
#   $5 -> пробіл між лапками
#   $6 -> User-Agent (рядок ідентифікації браузера або бота)
awk -F'"' '
# Переводимо User-Agent у нижній регістр (tolower) і шукаємо типові ключові слова ботів (~)
tolower($6) ~ /bot|crawler|spider|slurp|yandex|bing|google/ {
    # Оскільки $1 містить IP і дату, розбиваємо $1 за пробілом, щоб дістати чистий IP (first_part[1])
    split($1, first_part, " ");
    ip = first_part[1];
    
    # Зберігаємо унікальну пару "IP | User-Agent" у масив bots, щоб уникнути дублювання рядків
    bots[ip " | " $6]++;
} END {
    # Виводимо всі знайдені унікальні пари та кількість їхніх звернень
    for (b in bots) print b " (запитів: " bots[b] ")"
}' "$LOG_FILE" | sort
```

Файл `apache_logs.txt` розміщено у каталозі зі скриптом `apache_log_parser.sh`, після чого виконано запуск скрипту

```
student@CsnKhai:~$ chmod +x apache_log_parser.sh
student@CsnKhai:~$ ./apache_log_parser.sh
=== Аналіз логу Apache (apache_logs.txt) ===

1. IP-адреса з найбільшою кількістю запитів:
IP: 157.55.39.250 (62 запитів)

2. Найчастіше запитувана сторінка:
Сторінка: /sitemap1.xml.gz (8 запитів)

3. Кількість запитів з кожної IP-адреси:
157.55.39.250    : 62
46.29.2.62       : 61
207.46.13.48     : 34
178.76.227.154   : 10
176.59.119.104   : 7
157.55.39.174    : 4
37.140.141.30    : 3
66.249.78.58     : 2
217.69.134.29    : 2
157.55.39.182    : 2
95.108.158.190   : 1
93.158.178.129   : 1
66.249.78.72     : 1
66.249.78.65     : 1
66.249.69.39     : 1
5.255.253.74     : 1
5.255.253.45     : 1
217.69.134.39    : 1
217.69.134.15    : 1
217.69.134.13    : 1
217.69.134.12    : 1
217.69.134.11    : 1
213.87.151.38    : 1
185.53.44.186    : 1

4. Неіснуючі сторінки, на які посилалися клієнти (код 404):

5. Час (година), коли сайт отримав найбільше запитів:
Час: 30/Sep/2015 02:00 (129 запитів)

6. Пошукові боти, які заходили на сайт (IP + User-Agent):
157.55.39.174 | Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 3)
157.55.39.174 | Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 1)
157.55.39.182 | Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 1)
157.55.39.182 | Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 1)
157.55.39.250 | Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 62)
185.53.44.186 | Mozilla/5.0 (compatible; XoviBot/2.0; +http://www.xovibot.net/) (запитів: 1)
207.46.13.48 | Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) (запитів: 33)
207.46.13.48 | Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0;  http://www.bing.com/bingbot.htm) (запитів: 1)
217.69.134.11 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 1)
217.69.134.12 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 1)
217.69.134.13 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 1)
217.69.134.15 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 1)
217.69.134.29 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 2)
217.69.134.39 | Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots) (запитів: 1)
37.140.141.30 | Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots) (запитів: 3)
5.255.253.45 | Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots) (запитів: 1)
5.255.253.74 | Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots) (запитів: 1)
66.249.69.39 | Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html) (запитів: 1)
66.249.78.58 | Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html) (запитів: 1)
66.249.78.58 | Mozilla/5.0 (iPhone; U; CPU iPhone OS 4_1 like Mac OS X; en-us) AppleWebKit/532.9 (KHTML, like Gecko) Version/4.0.5 Mobile/8B117 Safari/6531.22.7 (compatible; Mediapartners-Google/2.1; +http://www.google.com/bot.html) (запитів: 1)
66.249.78.65 | Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html) (запитів: 1)
66.249.78.72 | Mediapartners-Google (запитів: 1)
93.158.178.129 | Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots) (запитів: 1)
95.108.158.190 | Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots) (запитів: 1)
student@CsnKhai:~$
```

Отриманий результат: скрипт успішно проаналізував `apache_logs.txt` та вивів усі запитувані статистичні показники.

---

# 3. Автоматичне резервне копіювання з логуванням та планувальником cron (Завдання C)

Для автоматичної синхронізації директорій розроблено скрипт `backup_sync.sh`, який приймає два параметри (шлях до директорії-джерела та шлях до директорії резервних копій) і записує у лог-файл дату й час, тип операції та ім'я файлу при додаванні або видаленні файлів.

1. Створення скрипту та перевірка роботи на тестових директоріях

Вміст третього файлу:

```
#!/bin/bash

# ------------------------------------------------------------------------------
# ПЕРЕВІРКА АРГУМЕНТІВ ТА ШЛЯХІВ
# ------------------------------------------------------------------------------
# Перевіряємо, чи передано рівно два параметри:
#   $1 — шлях до директорії, що синхронізується (джерело)
#   $2 — шлях до директорії, де зберігатимуться копії файлів (призначення)
if [ $# -ne 2 ]; then
    echo "Використання: $0 <шлях_до_джерела> <шлях_до_бекапу>"
    exit 1 # Завершуємо скрипт з кодом помилки 1
fi

# Прибираємо зайвий кінцевий слеш "/" (якщо він є), щоб уникнути неоднозначностей у шляхах
SRC_DIR="${1%/}"
DST_DIR="${2%/}"
LOG_FILE="/var/log/backup_sync.log"

# Якщо у поточного користувача немає прав на запис у /var/log (наприклад, запуск не через sudo),
# перенаправляємо лог-файл у домашню директорію користувача ($HOME/backup_sync.log)
if [ ! -w "$(dirname "$LOG_FILE")" ] && [ ! -w "$LOG_FILE" ]; then
    LOG_FILE="$HOME/backup_sync.log"
fi

# Перевіряємо, чи існує директорія-джерело (-d перевіряє наявність каталогу)
if [ ! -d "$SRC_DIR" ]; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ПОМИЛКА: Директорія джерела '$SRC_DIR' не існує." >> "$LOG_FILE"
    exit 1
fi

# Якщо директорія для резервних копій ще не створена — створюємо її разом із батьківськими каталогами (-p)
if [ ! -d "$DST_DIR" ]; then
    mkdir -p "$DST_DIR"
fi

# ------------------------------------------------------------------------------
# СИНХРОНІЗАЦІЯ ДАНИХ ТА ЛОГУВАННЯ ОПЕРАЦІЙ
# ------------------------------------------------------------------------------
# Запускаємо rsync для синхронізації:
#   -a               : режим архівування (рекурсивне копіювання зі збереженням прав, власників, дат тощо)
#   --delete         : видаляє в директорії бекапу файли, яких більше немає в директорії-джерелі
#   --itemize-changes: виводить детальний код зміни для кожного обробленого файлу/каталогу
# Результат передаємо через конвеєр (|) у цикл while, який читає кожен рядок без обрізання пробілів (IFS= read -r line)
rsync -a --delete --itemize-changes "$SRC_DIR/" "$DST_DIR/" | while IFS= read -r line; do
    # Формуємо поточну мітку часу у форматі РРРР-ММ-ДД ГГ:ХВ:СС
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

    # Якщо рядок починається з "*deleting", файл було видалено з директорії бекапу
    if [[ "$line" == \*deleting* ]]; then
        # Відрізаємо префікс "*deleting   ", щоб отримати чисте ім'я видаленого файлу
        FILENAME="${line#\*deleting   }"
        echo "[$TIMESTAMP] ВИДАЛЕНО: $FILENAME" >> "$LOG_FILE"

    # Якщо рядок починається з ">f+++++++++", це абсолютно новий файл, скопійований у бекап уперше
    elif [[ "$line" == \>f+++++++++* ]]; then
        # Відрізаємо перші 12 символів службового коду rsync та пробілу, залишаючи ім'я файлу
        FILENAME="${line:12}"
        echo "[$TIMESTAMP] ДОДАНО: $FILENAME" >> "$LOG_FILE"

    # Якщо рядок починається з ">f" (але не збігся з попереднім шаблоном), існуючий файл було оновлено
    elif [[ "$line" == \>f* ]]; then
        FILENAME="${line:12}"
        echo "[$TIMESTAMP] ОНОВЛЕНО: $FILENAME" >> "$LOG_FILE"

    # Якщо рядок починається з "cd+++++++++", у директорії бекапу створено нову піддиректорію
    elif [[ "$line" == cd+++++++++* ]]; then
        DIRNAME="${line:12}"
        echo "[$TIMESTAMP] СТВОРЕНО ДИРЕКТОРІЮ: $DIRNAME" >> "$LOG_FILE"
    fi
done
```

Створено тестові каталоги `~/source_dir` та `~/backup_dir`, після чого виконано запуск скрипту та перевірено вміст лог-файлу

```
student@CsnKhai:~$ chmod +x backup_sync.sh
student@CsnKhai:~$ mkdir -p ~/source_dir ~/backup_dir
student@CsnKhai:~$ echo "test data" > ~/source_dir/note.txt
student@CsnKhai:~$ ./backup_sync.sh ~/source_dir ~/backup_dir
student@CsnKhai:~$ rm ~/source_dir/note.txt
student@CsnKhai:~$ ./backup_sync.sh ~/source_dir ~/backup_dir
student@CsnKhai:~$ cat ~/backup_sync.log
[2026-12-03 23:39:29] ДОДАНО: note.txt
[2026-12-03 23:39:52] ВИДАЛЕНО: note.txt
student@CsnKhai:~$
```

2. Додавання завдання до crontab із запуском щохвилини

Відкрито планувальник завдань (`crontab -e`) та додано рядок для запуску скрипту кожну хвилину з абсолютними шляхами

```
# Edit this file to introduce tasks to be run by cron.
#
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command

* * * * * /home/student/backup_sync.sh /home/student/source_dir /home/student/backup_dir
```

Перевірка доданого правила виконана командою `crontab -l`

```
student@CsnKhai:~$ crontab -l
# Edit this file to introduce tasks to be run by cron.
#
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
* * * * * /home/student/backup_sync.sh /home/student/source_dir /home/student/backup_dir
student@CsnKhai:~$ 
```

Тест додавання та видалення файлу за розкладом (раз на хвилину):

Спочатку я створив новий файл у ~/source_dir:

```
student@CsnKhai:~$ echo "hello cron" > ~/source_dir/cron_test.txt
```

Потім через 1 хвилину (щоб спрацював cron) перевірив лог та папку бекапу:

```
student@CsnKhai:~$ ls -la ~/backup_dir
total 12
drwxrwxr-x 2 student student 4096 Dec  3 23:47 .
drwxr-xr-x 7 student student 4096 Dec  3 23:41 ..
-rw-rw-r-- 1 student student   11 Dec  3 23:47 cron_test.txt
student@CsnKhai:~$ cat ~/backup_sync.log
[2026-12-03 23:39:29] ДОДАНО: note.txt
[2026-12-03 23:39:52] ВИДАЛЕНО: note.txt
[2026-12-03 23:48:01] ДОДАНО: cron_test.txt
student@CsnKhai:~$
```

У логу з'явився запис про додавання cron_test.txt.

Після цього я видалив файл із ~/source_dir, знову зачекав 1 хвилину і ще раз перевірив лог:

```
student@CsnKhai:~$ rm ~/source_dir/cron_test.txt
student@CsnKhai:~$ cat ~/backup_sync.log
[2026-12-03 23:39:29] ДОДАНО: note.txt
[2026-12-03 23:39:52] ВИДАЛЕНО: note.txt
[2026-12-03 23:48:01] ДОДАНО: cron_test.txt
[2026-12-03 23:53:01] ВИДАЛЕНО: cron_test.txt
student@CsnKhai:~$
```

Отриманий результат: резервне копіювання та логування операцій додавання/видалення файлів працюють коректно, а завдання додано до `crontab` із періодичністю раз на хвилину.

---

### Висновки:

У ході виконання лабораторного завдання з адміністрування Linux за допомогою bash було розроблено та практично перевірено три скрипти: мережевий сканер із функціями для виводу довідки, пошуку хостів у підмережі та перегляду відкритих TCP-портів, аналізатор логів Apache на базі `awk`, а також скрипт синхронізації й резервного копіювання з веденням логу та запуском щохвилини через `crontab`.

Усі завдання реалізовано та протестовано у середовищі Linux, що дозволило на практиці закріпити навички роботи з мережевими утилітами, обробкою текстових логів і автоматизацією рутинних адміністративних задач. Це було дуже цікаво