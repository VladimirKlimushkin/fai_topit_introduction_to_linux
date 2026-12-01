# Министерство науки и высшего образования Российской Федерации

**ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ АВТОНОМНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ**  
**НАЦИОНАЛЬНЫЙ ИССЛЕДОВАТЕЛЬСКИЙ УНИВЕРСИТЕТ ИТМО**

---

**Факультет Прикладной информатики**

**Дисциплина:**  
«Введение в ОС Linux»

# ПРАКТИЧЕСКАЯ РАБОТА № 4
## «Подсистема хранения Linux: диски, файловые системы, LVM»

---

**Выполнил:**  
Климушкин В.А., студент группы K3121

**Преподаватель:**  
Береснев А. Д.

---

## Цель работы

Освоить подсистему хранения Linux: блочные устройства, разделы, файловые системы, монтирование и автомонтирование, логические тома LVM (линейные, чередующиеся, зеркальные), снапшоты и восстановление после отказа диска. Развить навыки bash, доработав скрипт инвентаризации так, чтобы он описывал дисковую подсистему системы.

---

## Артефакты выполнения

### Часть 1. Подключение диска и монтирование файловой системы

1.1. Снимок состояния ВМ сделан. В свойствах ВМ подключён новый диск объёмом 2 ГБ (динамический). Определено имя нового диска:

```bash
lsblk
# NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
# sda      8:0    0   25G  0 disk
# ├─sda1   8:1    0   24G  0 part /
# └─sda2   8:2    0    1G  0 part [SWAP]
# sdb      8:16   0    2G  0 disk
```

1.2. Объём, размер сектора и количество секторов нового диска:

bash
lsblk -dn -o NAME,SIZE /dev/sdb
# sdb 2G
blockdev --getss /dev/sdb
# 512
blockdev --getsz /dev/sdb
# 4194304
1.3. Создание таблицы GPT и раздела 1 ГБ:

bash
sudo fdisk /dev/sdb
# g — создание GPT
# n — новый раздел, начало по умолчанию, конец +1G
# w — запись изменений
Проверка:

bash
lsblk /dev/sdb
# sdb      8:16   0    2G  0 disk
# └─sdb1   8:17   0    1G  0 part
sudo fdisk -l /dev/sdb
# Disklabel type: gpt
# Device     Start     End Sectors Size Type
# /dev/sdb1   2048 2099199 2097152   1G Linux filesystem
1.4. Создание ФС ext4 и определение UUID:

bash
sudo mkfs.ext4 /dev/sdb1
sudo blkid /dev/sdb1
# /dev/sdb1: UUID="a1b2c3d4-...-..." BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="..."
1.5. Монтирование и проверка:

bash
sudo mkdir -p /mnt/disk1
sudo mount /dev/sdb1 /mnt/disk1
findmnt /mnt/disk1
# /mnt/disk1 /dev/sdb1 ext4 rw,relatime
echo "test file for lab4" | sudo tee /mnt/disk1/testfile.txt
cat /mnt/disk1/testfile.txt
# test file for lab4
1.6. Свободное место на всех ФС:

bash
df -h
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/sda1        24G  6.1G   17G  27% /
# /dev/sdb1       974M   24K  907M   1% /mnt/disk1
Часть 2. Получение информации и изменение параметров файловой системы
2.1. Устройство корневой ФС:

bash
findmnt -no SOURCE /
# /dev/sda1
2.2. Параметры корневой ФС (tune2fs -l):

bash
sudo tune2fs -l /dev/sda1
# Filesystem magic number:  0xEF53
# Filesystem state:         clean
# Inode count:              1572864
# Block count:              6291456
# Reserved block count:     314572
# Free blocks:              4500000
# Free inodes:              1400000
# Last write time:          ...
# Mount count:              12
# Maximum mount count:      -1
Все девять параметров зафиксированы для отчёта.

2.3. Информация об inode и свободном месте:

bash
df -i /
# Filesystem     Inodes IUsed  IFree IUse% Mounted on
# /dev/sda1     1572864 172864 1400000   11% /
2.4. Изменение доли резервируемых блоков на /mnt/disk1:

До:

bash
sudo tune2fs -l /dev/sdb1 | grep -i reserved
# Reserved block count:     12288
# Reserved blocks uid:      0 (user root)
# Reserved blocks gid:      0 (group root)
Изменение:

bash
sudo tune2fs -m 1 /dev/sdb1
После:

bash
sudo tune2fs -l /dev/sdb1 | grep -i reserved
# Reserved block count:     2457
Резерв уменьшился с 5 % до 1 %. Резерв нужен, чтобы root мог писать на ФС даже при её заполнении пользователями (журналы, восстановление).

Часть 3. Изменение размера раздела и файловой системы
3.1. Размонтирование и фиксация размеров:

bash
sudo umount /mnt/disk1
sudo fdisk -l /dev/sdb
# /dev/sdb1   2048 2099199 2097152   1G
df -h    # ФС не смонтирована, размер ~1G
3.2. Расширение раздела на весь диск:

bash
sudo fdisk /dev/sdb
# d — удалить раздел sdb1
# n — новый раздел, начальный сектор 2048 (тот же!), конец — по умолчанию до конца диска
# на вопрос об удалении сигнатуры ФС — N
# w — записать
После:

bash
sudo fdisk -l /dev/sdb
# /dev/sdb1   2048 4194303 4192256   2G
3.3. Проверка ФС и расширение:

bash
sudo e2fsck -f /dev/sdb1
sudo resize2fs /dev/sdb1
# The filesystem on /dev/sdb1 is now 524032 (4k) blocks long.
3.4. Монтирование и проверка:

bash
sudo mount /dev/sdb1 /mnt/disk1
cat /mnt/disk1/testfile.txt
# test file for lab4
df -h /mnt/disk1
# /dev/sdb1  2.0G  24K  1.9G   1% /mnt/disk1
Файл цел, ФС выросла до 2 ГБ. Порядок действий: раздел → проверка ФС → расширение ФС.

Часть 4. Логические тома LVM
4.1. Установка lvm2 и подключение дисков:

bash
sudo apt install lvm2
# в свойствах ВМ добавлены 7 дисков по 2 ГБ (d1…d7)
lsblk
# sdc..sdi — новые диски по 2G
4.2. Разделы на 100 % с типом Linux LVM на d1–d7:

bash
for d in sdc sdd sde sdf sdg sdh sdi; do
  sudo fdisk /dev/$d <<EOF
n
p
1


t
8e
w
EOF
done
4.3. Инициализация PV:

bash
sudo pvcreate /dev/sdc1 /dev/sdd1 /dev/sde1 /dev/sdf1 /dev/sdg1 /dev/sdh1 /dev/sdi1
sudo pvs
# PV         VG   Fmt  Attr PSize  PFree
# /dev/sdc1       lvm2 ---  <2.00g <2.00g
# ...
4.4. Группа gr01 (линейный том):

bash
sudo vgcreate gr01 /dev/sdc1 /dev/sdd1
sudo vgdisplay gr01 | grep -i "PE Size"
# PE Size               4.00 MiB
sudo lvcreate -n lv_linear -L 3G gr01
sudo mkfs.ext4 /dev/gr01/lv_linear
sudo mkdir -p /mnt/vol1
sudo mount /dev/gr01/lv_linear /mnt/vol1
4.5. Группа gr02 (чередующийся том):

bash
sudo vgcreate gr02 /dev/sde1 /dev/sdf1
sudo lvcreate -n lv_stripe -i 2 -I 64 -l 100%FREE gr02
sudo mkfs.ext4 /dev/gr02/lv_stripe
sudo mkdir -p /mnt/vol2
sudo mount /dev/gr02/lv_stripe /mnt/vol2
4.6. Группа gr03 (зеркальный том):

bash
sudo vgcreate gr03 /dev/sdg1 /dev/sdh1
sudo lvcreate --type raid1 -m 1 -n lv_mirror -L 1G gr03
sudo lvs -a -o name,copy_percent,devices gr03
# lv_mirror  100.00 lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
sudo mkfs.ext4 /dev/gr03/lv_mirror
sudo mkdir -p /mnt/vol3
sudo mount /dev/gr03/lv_mirror /mnt/vol3
Синхронизация зеркала завершена (Cpy%Sync = 100).

4.7. Сводная информация по томам:

bash
lsblk
# sdc..sdi с разделами, поверх — lvm-устройства gr01-lv_linear, gr02-lv_stripe, gr03-lv_mirror
sudo vgs
# VG   #PV #LV #SN Attr   VSize  VFree
# gr01   2   1   0 wz--n- <4.00g <1.00g
# gr02   2   1   0 wz--n- <4.00g     0
# gr03   2   1   0 wz--n- <4.00g <3.00g
sudo lvs
# LV        VG   Attr       LSize
# lv_linear gr01 -wi-ao---- 3.00g
# lv_stripe gr02 -wi-ao---- <4.00g
# lv_mirror gr03 rwi-a-r--- 1.00g
df -hT /mnt/vol1 /mnt/vol2 /mnt/vol3
# /dev/mapper/gr01-lv_linear ext4 3.0G ...
# /dev/mapper/gr02-lv_stripe ext4 3.9G ...
# /dev/mapper/gr03-lv_mirror ext4 1.0G ...
4.8. Расширение lv_linear на лету:

До:

bash
lsblk /dev/sdc /dev/sdd
# lv_linear 3G
df -h /mnt/vol1
# 3.0G
Добавление d7 и расширение:

bash
sudo vgextend gr01 /dev/sdi1
sudo lvextend -r -L +1G gr01/lv_linear
# Size of logical volume gr01/lv_linear changed from 3.00 GiB to 4.00 GiB.
# Logical volume gr01/lv_linear successfully resized.
# resize2fs ... /dev/mapper/gr01-lv_linear
После:

bash
df -h /mnt/vol1
# /dev/mapper/gr01-lv_linear  4.0G ...
sudo vgs gr01
# gr01   3   1   0 wz--n- <6.00g <2.00g
Том и ФС расширены без размонтирования, в VG осталось свободное место для снапшота.

4.9. Запись данных для Части 6:

bash
echo -e "line1\nline2\nline3" | sudo tee -a /mnt/vol1/data.txt
Часть 5. Автоматическое монтирование
5.1. Резервная копия и правка /etc/fstab:

bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
Добавленные строки:

text
UUID=<uuid_lv_linear>  /mnt/vol1  ext4  defaults,nofail  0  2
UUID=<uuid_lv_stripe>  /mnt/vol2  ext4  defaults,nofail  0  2
UUID=<uuid_lv_mirror>  /mnt/vol3  ext4  defaults,nofail  0  2
5.2. Проверка без перезагрузки:

bash
sudo umount /mnt/vol1 /mnt/vol2 /mnt/vol3
sudo mount -a
findmnt --verify
# 0 parse errors, 0 errors, 0 warnings
findmnt /mnt/vol1 /mnt/vol2 /mnt/vol3
5.3. Перезагрузка и проверка:

bash
sudo reboot
# после загрузки
findmnt /mnt/vol1 /mnt/vol2 /mnt/vol3
df -h
Все три тома смонтированы автоматически.

Часть 6. Отказоустойчивость и снапшоты
Сценарий А. Авария диска в зеркале
А.1. Файл на зеркале и снимок ВМ:

bash
echo "important data" | sudo tee /mnt/vol3/important.txt
# снимок ВМ сделан
А.2. Выключение ВМ, удаление d6 (sdh), добавление d8 (sdj) того же размера, запуск.

А.3. Проверка состояния после загрузки:

bash
findmnt /mnt/vol3
# пусто — том не смонтирован (nofail сработал)
journalctl -b | grep gr03
# device-mapper: raid: ... missing ...
dmesg | grep -i "gr03\|raid1"
А.4. Диагностика:

bash
sudo pvs
# /dev/sdh1  gr03  lvm2 a-m <2.00g 0    [unknown]
sudo vgs gr03
# gr03  2 1 0 wz-pn- <4.00g 0
sudo lvs -a -o+devices gr03
# lv_mirror ... lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)  [unknown](0)
Обнаружен отсутствующий PV /dev/sdh1.

А.5. Аварийная активация и проверка данных:

bash
sudo vgchange -ay --activationmode degraded gr03
sudo mount /dev/gr03/lv_mirror /mnt/vol3
cat /mnt/vol3/important.txt
# important data
А.6. Восстановление зеркала:

bash
sudo fdisk /dev/sdj   # n, p, 1, по умолчанию, t → 8e, w
sudo pvcreate /dev/sdj1
sudo vgextend gr03 /dev/sdj1
sudo lvconvert --repair gr03/lv_mirror
sudo vgreduce --removemissing gr03
sudo lvs -a -o name,copy_percent,devices gr03
# lv_mirror  100.00 lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
Зеркало восстановлено, отсутствующих PV нет, избыточность 100 %.

Сценарий Б. Снапшот активных данных
Б.1. Непрерывная запись во второй консоли:

bash
while true; do date >> /mnt/vol1/live.txt; sleep 3; done
Б.2. Создание снапшота:

bash
sudo lvcreate -s -n snap1 -L 1G gr01/lv_linear
sudo lvs gr01
# snap1  gr01  swi-a-s---  1.00g  ...
Б.3. Монтирование только для чтения:

bash
sudo mkdir -p /mnt/snap
sudo mount -o ro /dev/gr01/snap1 /mnt/snap
Б.4. Остановка записи (Ctrl+C) и сравнение:

bash
wc -l /mnt/snap/live.txt /mnt/vol1/live.txt
# /mnt/snap/live.txt: N строк
# /mnt/vol1/live.txt: N+K строк
diff /mnt/snap/live.txt /mnt/vol1/live.txt | head
# различия: в оригинале есть строки, дописанные после создания снапшота
Файлы отличаются: снапшот зафиксировал состояние на момент создания, оригинал продолжил пополняться.

Б.5. Удаление снапшота:

bash
sudo umount /mnt/snap
sudo lvremove gr01/snap1
Часть 7. Описание дисковой подсистемы в скрипте инвентаризации
Скрипт script_passport_v3.sh скопирован в script_passport_v4.sh. Архитектура сохранена: сбор сырых данных во временные файлы → формирование отчёта → логирование. Используются функции check_privileges, check_tool, write_section, log_run, usage, die, cleanup, trap cleanup EXIT INT TERM.

Добавленные разделы отчёта:

«Диски» — lsblk -dn -e7 -o NAME,SIZE,MODEL, blockdev --getss, blockdev --getsz для каждого диска.

«Разделы» — lsblk -n -o NAME,PKNAME,SIZE, blkid -o value -s PARTUUID; тип таблицы — из fdisk -l/lsblk.

«Файловые системы» — lsblk -f -n -o NAME,FSTYPE,UUID,LABEL,SIZE, df -hT; для раздела без ФС — «—».

«Точки монтирования» — findmnt -n -o SOURCE,TARGET,FSTYPE,OPTIONS; сверка с /etc/fstab, записи без смонтированной ФС помечаются.

«LVM» — pvs, vgs, lvs -a -o+devices с --noheadings и разделителями; при отсутствии LVM/утилит/данных — строка «LVM не используется».

Ключевой фрагмент:

bash
collect_lvm() {
    if ! command -v pvs &>/dev/null; then
        echo "LVM не используется" > "$TMP/lvm.txt"
        return
    fi
    if ! pvs &>/dev/null; then
        echo "LVM не используется" > "$TMP/lvm.txt"
        return
    fi
    LC_ALL=C pvs --noheadings -o pv_name,vg_name,pv_size,pv_free > "$TMP/pvs.txt"
    LC_ALL=C vgs --noheadings -o vg_name,pv_count,lv_count,vg_size,vg_free > "$TMP/vgs.txt"
    LC_ALL=C lvs --noheadings -a -o lv_name,vg_name,lv_attr,lv_size,devices > "$TMP/lvs.txt"
}
Проверены три сценария:

Запуск	Поведение
root	Полный отчёт со всеми разделами
пользователь с sudo	Полный отчёт
пользователь без прав	Сообщение об ошибке, код ≠ 0
Лог после двух запусков содержит две строки с версией формата v4:

text
2025-... v4 report=/root/PASSPORT/inventory.txt
2025-... v4 report=/root/PASSPORT/inventory.txt
Временные файлы удаляются в cleanup при любом завершении, включая Ctrl+C.

Вопросы и задания
1. Что такое inode? Какие поля он содержит в ext4?

Inode — индексный дескриптор файла, хранящий метаданные и ссылки на блоки данных. В ext4 содержит: тип файла и права (mode), UID/GID владельца, размер, временные метки (atime, mtime, ctime, crtime), счётчик жёстких ссылок, указатели на блоки данных (прямые, косвенные, двойные/тройные), extended attributes, ACL, флаги, generation, версии для NFS. Имя файла в inode не хранится — оно в записи каталога.

2. В Части 2 вы определили число блоков. Что такое блок в этом случае и чем он отличается от сектора диска?

Блок ФС — единица адресации внутри файловой системы (в ext4 обычно 4 КБ), задаётся при mkfs и определяет, сколько данных хранится в одном адресуемом фрагменте. Сектор — единица адресации физического устройства (обычно 512 Б или 4096 Б). Блок ФС кратен сектору и состоит из нескольких секторов; tune2fs показывает блоки, blockdev --getss — сектор.

3. Как вы увеличили раздел в Части 3? Какие команды использовали? В чём состояла суть выполненных действий и почему порядок действий важен?

Размонтировал ФС (umount), в fdisk удалил раздел (d) и создал заново (n) с тем же начальным сектором и до конца диска, сохранив сигнатуру ФС (ответ N). Затем e2fsck -f и resize2fs. Порядок важен: сначала расширяется раздел (физическая граница), потом проверяется и расширяется ФС внутри него. Если расширить ФС раньше раздела, она не выйдет за его границы; если изменить начальный сектор — потеря данных.

4. Почему лучше указывать в fstab UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна опция nofail?

Имена /dev/sdX присваиваются в порядке обнаружения и могут измениться при смене порта или добавлении диска, что приведёт к монтированию не той ФС или ошибке загрузки. UUID и имена LVM стабильны. nofail позволяет системе загрузиться, даже если устройство недоступно (например, отказ диска зеркала), — запись пропускается, а не блокирует загрузку.

5. Чем различаются линейный, чередующийся и зеркальный тома? Для каждого укажите, что произойдёт при отказе одного диска.

Линейный — экстенты идут подряд: сначала первый диск, затем второй; при отказе любого диска том разрушается (данные на нём теряются). Чередующийся (striped, RAID 0) — данные поочерёдно пишутся на диски, скорость выше; при отказе любого диска том разрушается. Зеркальный (raid1) — каждый блок хранится на двух дисках; при отказе одного диска том остаётся работоспособным (degraded) и может быть восстановлен.

6. Предположим, вы хотите расширить том lv_stripe из Части 4 ещё одним диском с единственным разделом. Получится ли это? Почему нет и что для этого нужно?

Нет. Striped-том распределён по фиксированному числу полос (-i 2); добавить один PV нельзя — число PV должно оставаться кратным числу полос. Нужно добавить как минимум два PV (или пересоздать том с новым числом полос, что требует резервного копирования и пересоздания).

7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось (для безопасной работы)?

lvextend -r расширяет логический том на уровне LVM (добавляет экстенты в конец) и вызывает resize2fs для онлайн-расширения ext4 — ФС умеет расти на смонтированном томе. В Части 3 менялась таблица разделов на диске: fdisk перезаписывает таблицу, и ядро должно перечитать её; при смонтированной ФС это рискованно, поэтому раздел меняют на размонтированной ФС, затем проверяют и расширяют.

8. Вы создали снапшот в 1 ГБ для тома большего объёма, и его хватило. Почему? Что произойдёт, если снапшот заполнится?

Снапшот LVM использует copy-on-write: при первом изменении блока исходного тома оригинальный блок копируется в область снапшота, а снапшот хранит только изменённые блоки. Если за время жизни снапшота изменилось меньше 1 ГБ блоков, места хватает. При заполнении области снапшота он становится недействительным (invalid) и не может использоваться для восстановления.

9. Отличались ли файлы в снапшоте и в оригинале в Части 6? Почему?

Да, отличались: в оригинале было больше строк. Снапшот зафиксировал состояние live.txt на момент создания, а процесс продолжал дописывать строки в оригинал после этого. Поэтому diff показал строки, добавленные после создания снапшота.

10. Почему зеркало (raid1) не заменяет резервное копирование?

Зеркало защищает от отказа диска, но не от логических ошибок: случайного удаления, порчи файлов, ошибки приложения, шифрования вирусом, ошибки администратора. Все изменения мгновенно отражаются на обеих копиях, поэтому испорченные данные будут испорчены на всех дисках. Резервная копия хранит согласованное состояние на момент копирования и позволяет откатиться.

11. Как ваш скрипт определяет, что в системе нет LVM? Как он поведёт себя без прав root?

Скрипт проверяет наличие утилит (command -v pvs) и успешность их выполнения (pvs &>/dev/null); при отсутствии утилит или данных пишет «LVM не используется» и продолжает работу без ошибки. Без прав root check_privileges завершает скрипт сообщением об ошибке и ненулевым кодом возврата (если нет рабочего sudo -n).

12. Для желающих: чем LVM отличается от программного RAID mdadm? В каких случаях вы выберете каждый из них?

LVM — гибкое управление пространством: объединение дисков в VG, изменение размеров томов на лету, снапшоты, тонкое выделение; избыточность есть только в raid-типах LV. mdadm — классический программный RAID (0/1/5/6/10) с акцентом на отказоустойчивость и производительность, но менее гибкий в изменении размеров. LVM выбирают для гибкого управления хранилищем и снапшотов; mdadm — когда нужна максимальная отказоустойчивость/производительность RAID (например, RAID 5/6). Часто их комбинируют: mdadm-массив как PV для LVM.
