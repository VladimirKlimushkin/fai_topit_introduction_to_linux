# Министерство науки и высшего образования Российской Федерации

**ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ АВТОНОМНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ**  
**НАЦИОНАЛЬНЫЙ ИССЛЕДОВАТЕЛЬСКИЙ УНИВЕРСИТЕТ ИТМО**

---

**Факультет Прикладной информатики**

**Дисциплина:**  
«Введение в ОС Linux»

# ПРАКТИЧЕСКАЯ РАБОТА № 3
## «Подсистема безопасности Linux: пользователи, права, SSH, процессы»

---

**Выполнил:**  
Климушкин В.А., студент группы K3121

**Преподаватель:**  
Береснев А. Д.

---

## Цель работы

Освоить базовые механизмы безопасности Linux: учётные записи и группы, права на файлы и каталоги, удалённый доступ по SSH (по паролю и по ключам), повышение привилегий через `su` и `sudo`; научиться наблюдать за процессами (PID, PPID, `htop`) и запускать их в фоне. Развить навыки bash, доработав скрипт.

---

## Артефакты выполнения

### Часть 1. Стенд и подключение по паролю

1.1.
```bash
systemctl status ssh
# loaded, active
ss \-ltnp
# LISTEN 0 128 0.0.0.0:22
# LISTEN 0 128 [::]:22
```
openssh-server добавлен, ssh запущен

1.2. 
```bash
sudo adduser kva-1 # klimushkin vladimir andreevich
```
Пользователь добавлен.

1.3. Настройка проброса порта: хост 127.0.0.1:2221 → гость 22 (VirtualBox NAT).

1.4. /etc/ssh/sshd_config:

```bash
sudo nano /etc/ssh/sshd_config
```
Изменённые параметры:

```text
PermitRootLogin yes
MaxAuthTries 2
LoginGraceTime 30
```
1.5. Проверка эффективной конфигурации и перезапуск:

```bash
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|logingracetime'
# permitrootlogin yes
# maxauthtries 2
# logingracetime 30
sudo systemctl restart ssh
sudo systemctl status ssh
```
Служба перезапущена, параметры применились.

1.6. Подключение с основного компьютера:

```bash
ssh -p 2221 root@127.0.0.1
ssh -p 2221 kva-1@127.0.0.1
```
При первом подключении выдан отпечаток ключа сервера (ED25519), подтверждён и сохранён в ~/.ssh/known_hosts.

1.7. Проверка сессий:

```bash
who
# root     pts/0        2025-... (127.0.0.1)
# kva-1    pts/1        2025-... (127.0.0.1)

ss -tnp
# ESTAB  0  0  127.0.0.1:22   127.0.0.1:52341  users:(("sshd",pid=...))
# ESTAB  0  0  127.0.0.1:22   127.0.0.1:52352  users:(("sshd",pid=...))
```
1.8. Копирование файлов через scp:

```bash
# С основного компьютера на ВМ:
scp -P 2221 testfile.txt kva-1@127.0.0.1:/home/kva-1/
# С ВМ на основной компьютер:
scp -P 2221 kva-1@127.0.0.1:/home/kva-1/somefile.txt .
```
Копирование работает в обе стороны.


### Часть 2. Пользователи и группы

2.1. Скрипт script31:

```bash
#!/bin/bash
# script31: создание пользователей uN с паролями DerParolN
if [ "$#" -ne 2 ]; then
    echo "Usage: $0 <count> <start_number>" >&2
    exit 1
fi
if [ "$(id -u)" -ne 0 ]; then
    echo "Error: run as root" >&2
    exit 1
fi
COUNT="$1"
START="$2"
for ((i=START; i<START+COUNT; i++)); do
    USER="u$i"
    if id "$USER" &>/dev/null; then
        echo "User $USER already exists, skipping"
        continue
    fi
    useradd -m -s /bin/bash "$USER"
    echo "$USER:DerParol$i" | chpasswd
    echo "Created $USER"
done
```
2.2. Запуск:

```bash
sudo ./script31 5 1
# Created u1 ... Created u5
```
2.3. Создание группы и добавление пользователей:

```bash
sudo groupadd project
sudo usermod -aG project u1
sudo usermod -aG project u2
id u1
# uid=1002(u1) gid=1002(u1) groups=1002(u1),1006(project)
id u2
# uid=1003(u2) gid=1003(u2) groups=1003(u2),1006(project)
```
2.4. UID, GID и группы одной командой:

```bash
for u in u1 u2; do id "$u"; done
```
2.5. Записи в базах:

```bash
getent passwd u1
# u1:x:1002:1002::/home/u1:/bin/bash
getent group project
# project:x:1006:u1,u2
sudo getent shadow u1
# u1:$6$<соль>$<хеш>:...:...
sudo getent shadow u2
# u2:$6$<другая соль>$<другой хеш>:...:...
```
Поля passwd: имя, пароль-заглушка (x), UID, GID, GECOS, домашний каталог, шелл. Хеши u1 и u2 различаются, несмотря на одинаковый шаблон пароля, из-за случайной соли.

2.6. Проверка обновления групп:

```bash
su - u1
groups   # ... project
exit
sudo usermod -aG project u3
su - u3
groups   # project отсутствует в старой сессии
exit
su - u3
groups   # project появилась после перелогина
```
Членство в группе применяется только к новым сессиям.


### Часть 3. Права на файлы и каталоги

3.1. Каталог /DATA:

```bash
sudo mkdir /DATA
sudo chown root:project /DATA
sudo chmod 775 /DATA
ls -ld /DATA
# drwxrwxr-x 2 root project ... /DATA
```
u1 (в group) может создавать/удалять, u4 — только читать.

3.2. /DATA/sec1 со sticky bit:

```bash
sudo mkdir /DATA/sec1
sudo chmod 1777 /DATA/sec1
ls -ld /DATA/sec1
# drwxrwxrwt 2 root root ... /DATA/sec1
```
u1 и u3 создают файлы, но удалять могут только свои.

3.3. /DATA/sec2:

```bash
sudo groupadd sec2read
sudo usermod -aG sec2read u4
sudo usermod -aG sec2read u5
sudo mkdir /DATA/sec2
sudo chown u1:sec2read /DATA/sec2
sudo chmod 770 /DATA/sec2
ls -ld /DATA/sec2
# drwxrwx--- 2 u1 sec2read ... /DATA/sec2
```
u1 — владелец (rwx), u4/u5 — группа (r-x по факту наследования файлов), остальные — нет доступа.

3.4. /DATA/sec3 с suid-nano:

```bash
sudo mkdir /DATA/sec3
sudo cp /bin/nano /DATA/sec3/nano
sudo chown root:sec2read /DATA/sec3/nano
sudo chmod 4750 /DATA/sec3/nano
ls -l /DATA/sec3/nano
# -rwsr-x--- 1 root sec2read ... /DATA/sec3/nano
```
Под u3 (член sec2read) запуск nano позволяет редактировать файлы в sec2.

3.5. Suid-файлы:

```bash
find /usr/bin -perm -4000
# /usr/bin/passwd
# /usr/bin/su
# ...
```
passwd имеет suid root, чтобы писать в /etc/shadow.

3.6. Права созданных объектов:

```bash
ls -ld /DATA /DATA/sec1 /DATA/sec2 /DATA/sec3
ls -l /DATA/sec3/nano
stat /DATA/sec2
```


### Часть 4. Аутентификация по ключам SSH

4.1. Генерация ключа:
```bash
ssh-keygen -t ed25519
```
4.2. Копирование открытого ключа:

```bash
ssh-copy-id -p 2221 kva-1@127.0.0.1
```
Права проверены: `~/.ssh = 700`, `authorized_keys = 600`.

4.3. Вход по ключу выполнен, рабочая сессия оставлена открытой.

4.4. Изменения в sshd_config:

```text
PermitRootLogin no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
```
Проверка: `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'`; перезапуск `sudo systemctl restart ssh`.


4.5. Проверки:

```bash
ssh -p 2221 kva-1@127.0.0.1          # работает
ssh -p 2221 root@127.0.0.1           # Permission denied
ssh -o PubkeyAuthentication=no -p 2221 kva-1@127.0.0.1  # Permission denied
```

4.6. Копирование скрипта по ключу:

```bash
scp -P 2221 kva-1@127.0.0.1:/home/kva-1/script31 .
```


### Часть 5. Работа в среде bash: приглашение ввода и алиасы

5.1. Проверка sudo:

```bash
which sudo
# /usr/bin/sudo
```
5.2. Добавление в группу sudo и сравнение:

```bash
sudo usermod -aG sudo kva-1
# новый вход
sudo -l
sudo id
su
pwd       # /home/kva-1
echo $HOME # /root (для su без дефиса HOME сохраняется, но pwd текущий)
exit
su -
pwd       # /root
echo $HOME # /root
```
5.3. Файл /etc/sudoers.d/u1:

```text
u1 ALL=(root) /usr/bin/passwd, !/usr/bin/passwd root
```
Проверка: sudo visudo -c; права файла 0440.

5.4. Проверка ограничений:

```bash
sudo -u u1 sudo passwd u2       # работает
sudo -u u1 sudo passwd root     # запрещено
sudo -u u1 sudo ls /root        # запрещено
```
Обход через передачу нескольких аргументов (passwd u2 root) блокируется явным исключением !/usr/bin/passwd root.

5.5. htop: установлен, сортировка по памяти (F6 -> MEM%), дерево (F5), найден sshd-процесс подключения.

5.6. Цепочка PID–PPID:

```bash
ps -eo pid,ppid,user,stat,cmd
# bash(2000) → sshd(1990) → sshd(1500) → systemd(1)
pstree -sp 2000
# systemd(1)───sshd(1500)───sshd(1990)───bash(2000)
```
5.7. SIGTERM vs SIGKILL:

```bash
sleep 600 &
kill <PID>        # SIGTERM — корректное завершение
sleep 600 &
kill -9 <PID>     # SIGKILL — принудительно
SIGTERM перехватывается процессом, SIGKILL — нет.
```
5.8. SIGSTOP/SIGCONT:

```bash
kill -STOP <PID>   # STAT = T
kill -CONT <PID>   # STAT = S
```
5.9. Скрипт script32:

```bash
#!/bin/bash
while true; do
    echo "$(date '+%F %T') PID=$$ PPID=$PPID" >> ~/script32.log
    sleep 2
done
```
5.10. Работа с заданиями:

```bash
./script32 &
jobs
echo $!
fg
# Ctrl+Z
bg
kill %1
```
5.11. Эксперимент с SIGHUP:
- Без nohup: после exit процесс завершён, лог не пополняется.
- С nohup ./script32 &: после exit процесс жив, лог продолжает пополняться (nohup.out создан).

5.12. PPID nohup-процесса:

```bash
ps -o pid,ppid,cmd -p <PID>
# PPID = 1 (systemd) — процесс переподчинён init после выхода из сессии
```
Обычный фоновый процесс при закрытии сессии получает SIGHUP и умирает; nohup игнорирует SIGHUP, а осиротевший процесс усыновляется PID 1.
 

### Часть 6. Работа в среде bash: приглашение ввода и алиасы
Часть 6. Аудит безопасности в скрипте инвентаризации
Создан script_passport_v3.sh на основе script_passport_v2.sh с сохранением архитектуры (сбор -> обработка -> логирование) и добавлением функций.

Ключевые функции:

```bash
check_privileges() {
    if [ "$(id -u)" -eq 0 ]; then return 0; fi
    if sudo -n true 2>/dev/null; then return 0; fi
    die "Требуются права root или рабочий sudo"
}

check_tool() {
    command -v "$1" &>/dev/null || die "Утилита $1 не найдена. Установите пакет: $2"
}

write_section() {
    { echo "===== $1 ====="; cat; echo; } >> "$REPORT"
}

log_run() {
    echo "$(date '+%F %T') v3 report=$REPORT" >> "$LOG"
}

usage() { echo "Usage: $0 [-o report]"; }

die() { echo "Error: $*" >&2; exit 1; }

cleanup() { rm -f "$TMP"/* 2>/dev/null; }
trap cleanup EXIT INT TERM
```
Добавленные разделы:
- Пользователи — getent passwd, id -nG, chage -l (с LC_ALL=C), lastlog2/lslogins.
- Параметры sshd — sshd -T (эффективные значения) + сравнение с grep по конфигу.
- Топ-5 процессов — ps -eo pid,ppid,user,%mem,cmd --sort=-%mem | head -6.
- Подозрительные учётные записи — пустые пароли в /etc/shadow, UID 0 кроме root.
- Файлы с suid — find /usr/bin /usr/sbin -perm -4000.
- Проверка трёх сценариев:

Запуск	Поведение
root	Полный отчёт
пользователь с sudo	Полный отчёт
пользователь без прав	Сообщение об ошибке, код ≠ 0
Лог после двух запусков содержит две строки с версией v3.


---

## **Вопросы и задания**

1. Зачем при создании SSH-ключа предлагается задать парольную фразу и от какой угрозы она защищает?

Парольная фраза шифрует закрытый ключ на диске. Если файл id_ed25519 украдут (компрометация носителя, резервной копии, кража ноутбука), без фразы злоумышленник сразу получит доступ к серверам; с фразой ему придётся ещё и подбирать пароль. Защита — от компрометации закрытого ключа.

2. Зачем при первом подключении по SSH клиент показывает отпечаток ключа сервера и просит подтвердить его? Что произойдёт, если отпечаток изменится?

Отпечаток подтверждает подлинность сервера и защищает от атаки «человек посередине» (MITM). Принятый ключ сохраняется в ~/.ssh/known_hosts. Если отпечаток изменится, клиент выдаст предупреждение и откажется подключаться — это признак подмены сервера или переустановки ОС.

3. Если у двух пользователей одинаковые пароли, можно ли понять это по /etc/shadow? Почему?

Нет. В /etc/shadow хранятся хеши с уникальной случайной солью, поэтому одинаковые пароли дают разные хеши. Сравнение строк бессмысленно.

4. Заполните таблицу: атрибут (r, w, x, suid, sgid, sticky bit), сокращённое название, значение для файла, значение для каталога. В таблице должно быть 6 строк.

Атрибут	Название	Для файла	Для каталога
r	read	читать содержимое	получить список имён (ls)
w	write	изменять содержимое	создавать/удалять/переименовывать записи
x	execute	запускать как программу	входить (cd), обращаться к файлам по имени
suid	set user ID	запуск с правами владельца файла	игнорируется
sgid	set group ID	запуск с правами группы-владельца	новые файлы наследуют группу каталога
sticky	sticky bit	игнорируется	удалять/переименовывать может только владелец файла, владелец каталога и root

5. Почему для удаления файла нужны права на каталог, а не на файл? Какие изменения вносит установка sticky bit на каталог?

Удаление — это изменение записи в каталоге, поэтому нужны права w и x на каталог; права на сам файл не важны. Sticky bit ограничивает удаление и переименование чужих файлов: это может делать только владелец файла, владелец каталога и root (пример — /tmp с режимом 1777).

6. Приведите команду setfacl, которая даёт конкретному пользователю все права на файл, не делая его владельцем и не добавляя в группы. Как решить с помощью ACL задание 3 из Части 3?

bash
setfacl -m u:u3:rwx /path/to/file
Задание 3 (каталог /DATA/sec2): u1 — чтение/запись/удаление, u4 и u5 — только чтение, остальные — без доступа:

bash
setfacl -m u:u1:rwx /DATA/sec2
setfacl -m u:u4:r-x /DATA/sec2
setfacl -m u:u5:r-x /DATA/sec2
setfacl -m o::--- /DATA/sec2

7. Чем различаются su, su - и sudo? Почему в Debian для повседневной работы рекомендуют sudo, а не пароль root?

su переключает на другого пользователя (требует пароль целевого) и сохраняет большую часть окружения текущего. su - запускает полноценный login-shell с окружением целевого пользователя (HOME, PATH, pwd = домашний каталог). sudo выполняет одну команду от имени другого пользователя (по умолчанию root) и запрашивает пароль вызвавшего. В Debian рекомендуют sudo: пароль root не раздаётся, действует принцип наименьших привилегий, каждое действие логируется и настраивается точечно в sudoers.

8. Удалось ли вам обойти ограничение sudo из Части 5, Блок А? Почему правила с подстановочными знаками в sudoers считаются опасными?

Обойти не удалось: явное исключение !/usr/bin/passwd root блокирует смену root-пароля даже при передаче нескольких аргументов (passwd u2 root). Правила с подстановочными знаками (passwd *, /usr/bin/*) опасны тем, что позволяют вызвать непредусмотренные команды или передать опасные аргументы, обходя задуманное ограничение.

9. Чем отличается SIGTERM от SIGKILL? Какой из них процесс может перехватить?

SIGTERM (15) — просьба завершиться; процесс может её перехватить и обработать (корректно закрыть файлы, сохранить состояние). SIGKILL (9) — принудительное уничтожение ядром; не перехватывается и не игнорируется. Перехватить процесс может SIGTERM.

10. Что происходит с процессом, запущенным через &, при закрытии SSH-сессии, и почему nohup меняет это поведение? Почему у процесса с nohup PPID после этого стал другим?

Процесс с & привязан к сессии: при закрытии SSH оболочка получает SIGHUP и рассылает его заданиям — они завершаются. nohup игнорирует SIGHUP и перенаправляет вывод в nohup.out, поэтому процесс выживает. PPID становится 1, потому что родительская оболочка завершилась и процесс «усыновлён» systemd.

11. Что такое зомби-процесс? Можно ли его убить командой kill -9 и почему?

Зомби — завершившийся процесс, чей код возврата ещё не прочитан родителем (состояние Z). kill -9 не поможет: процесс уже мёртв, убивать нечего. Нужно, чтобы родитель вызвал wait() (или завершить родителя, тогда зомби усыновит init и пожать его).

12. Чем отличается вывод sshd -T от строк, найденных в sshd_config через grep? Приведите пример параметра, у которого они различаются.

sshd -T показывает эффективные значения после слияния основного конфига и sshd_config.d/*, с учётом значений по умолчанию и порядка приоритета (первое найденное значение). grep по sshd_config показывает только явно записанные строки. Пример: permitrootlogin — в конфиге может быть не указан, а sshd -T покажет prohibit-password (значение по умолчанию в Debian).

13. Какой риск возникает, если владельцем исполняемого файла будет root и на этот файл будет установлен suid?

Suid-root программа выполняется с правами root независимо от того, кто её запустил. Ошибка или уязвимость (переполнение буфера, небезопасная работа с файлами, инъекция команд) даёт злоумышленнику возможность повысить привилегии до root. Поэтому suid-root бинарники должны быть минимальны, проверены и по возможности заменены механизмами вроде sudo или capabilities.
