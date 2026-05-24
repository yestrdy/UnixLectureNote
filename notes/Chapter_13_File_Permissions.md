# Бүлэг 13 — Файлын эрх (File Permissions)

> Эх сурвалж: `LPIC1_101_Chapter_13.pdf`

## 1. Танилцуулга

- Эрх (permission) нь файл, лавлахыг **хамгаалдаг**.
- 3 төрөл:
  - **read (r)** — унших
  - **write (w)** — бичих
  - **execute (x)** — ажиллуулах
- Файл болон лавлах дээр **өөр өөр утга**-тай.

## 2. Файлын эзэмшил (Ownership)

- Хэрэглэгч өөрийн үүсгэсэн файлын **эзэн** нь.
- Үүсгэсэн хэрэглэгчийн **анхдагч (primary) групп** нь файлын **group owner**.

## 3. `id` — өөрийн UID/GID-г харах

```bash
$ id
uid=1001(sysadmin) gid=1001(sysadmin) groups=1001(sysadmin),4(adm),27(sudo)
```

## 4. Хэрэглэгч сэлгэх — `su`, `sudo`

```bash
su [USERNAME]              # хэрэглэгч сэлгэх (default: root)
su - sysadmin              # login shell-ээр
su -l sysadmin             # ижил утга
su --login sysadmin

sudo COMMAND               # түр зуур root-оор гүйцэтгэх
sudo -i                    # root shell
sudo -u other COMMAND      # өөр хэрэглэгчээр
```

## 5. Эзэмшигч өөрчлөх — `chown`

```bash
chown USER FILE
chown USER:GROUP FILE
chown -R USER DIR          # recursive
```

- Зөвхөн **root** өөрчлөх эрхтэй.

```bash
sudo chown root nullfile
```

## 6. Анхдагч группыг сэлгэх — `newgrp`

```bash
$ groups
sysadmin adm sudo

$ newgrp adm
$ touch newfile.txt
$ ls -l newfile.txt
-rw-rw-r-- 1 sysadmin adm 0 ... newfile.txt
```

## 7. Группын эзэмшил өөрчлөх — `chgrp`

```bash
chgrp GROUP FILE
sudo chgrp nogroup newfile2.txt
```

## 8. Эрхийг харах — `ls -l`

```
-rwxr-xr-x  1  root  root  133792  Jan 18 2018  /bin/ls
└─┬─┘     └┬┘ └─┬──┘ └─┬──┘ └─┬───┘ └────┬────┘ └──┬──┘
type+perm #ln  user  group  size      mtime    name
```

### File type талбар

| Тэмдэг | Утга |
|--------|------|
| `-` | энгийн файл |
| `d` | лавлах |
| `l` | symbolic link |
| `c` | character device |
| `b` | block device |
| `p` | named pipe |
| `s` | socket |

### Permission-ийн 3 бүлэг

```
rwx r-x r-x
└┬┘ └┬┘ └┬┘
user group  others
(u)  (g)   (o)
```

`a` = бүгд (all = u + g + o).

## 9. Файл vs лавлах дээрх утга

| Эрх | Файл дээр | Лавлах дээр |
|-----|------------|-------------|
| `r` | агуулгыг унших, хуулах | файлуудын **нэрсийг жагсаах** |
| `w` | агуулгыг өөрчлөх | дотор нь файл нэмэх / устгах |
| `x` | программ ажиллуулах | `cd` хийж **орох**, замаар хандах |

## 10. `chmod` — эрх өөрчлөх

```bash
chmod MODE FILE...
```

Зөвхөн **эзэн** эсвэл **root** өөрчилнө.

### Symbolic (тэмдэгттэй) арга

```
[ugoa] [+-=] [rwx]
```

| Жишээ | Үр дүн |
|-------|--------|
| `chmod u+x script` | user-д x нэмэх |
| `chmod g-w file` | group-оос w хасах |
| `chmod o=r file` | other-ийг яг r болгох |
| `chmod a-x file` | бүгдээс x хасах |
| `chmod o=r,g-w,u+x script` | хослон |

### Octal (тоо) арга

| Тоо | Bits | Эрх |
|-----|------|-----|
| 0 | 000 | --- |
| 1 | 001 | --x |
| 2 | 010 | -w- |
| 3 | 011 | -wx |
| 4 | 100 | r-- |
| 5 | 101 | r-x |
| 6 | 110 | rw- |
| 7 | 111 | rwx |

3 цифр = u, g, o.

| Жишээ | Үр дүн |
|-------|--------|
| `chmod 644 file` | rw-r--r-- |
| `chmod 755 script` | rwxr-xr-x |
| `chmod 700 secret` | rwx------ |

## 11. Тусгай эрхүүд

| Эрх | Тэмдэг | Octal | Үүрэг |
|-----|--------|-------|-------|
| **setuid** | `u+s` | 4000 | файл нь **эзний** өмнөөс ажиллана |
| **setgid** (файл) | `g+s` | 2000 | файл нь **группын** өмнөөс ажиллана |
| **setgid** (лавлах) | `g+s` | 2000 | дотор үүсэх файлууд лавлахын **групптэй** болно |
| **sticky bit** | `o+t` | 1000 | лавлах дотроос файлыг зөвхөн **эзэн** нь устгаж чадна |

### Setuid жишээ — `passwd`

```bash
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root ...
```
- `s` — user execute байрлалд → setuid идэвхтэй.

### Setgid дээр

```bash
$ ls -l /usr/bin/wall
-rwxr-sr-x 1 root tty ...
```
- `s` — group execute байрлалд.

### Sticky bit — `/tmp`

```bash
$ ls -ld /tmp
drwxrwxrwt 1 root root ...
```
- `t` — others байрлалд → бүгд бичиж чадавч **зөвхөн өөрийнхөө файлыг л** устгаж чадна.

### Тусгай эрх нэмэх / хасах

```bash
chmod u+s file        # setuid
chmod 4755 file       # setuid + 755
chmod u-s file
chmod g+s file        # setgid
chmod 2755 file
chmod o+t directory   # sticky bit
chmod 1755 directory
```

> Том `S` / `T` — тухайн x эрхгүй гэсэн утгатай (executable биш).

## 12. `umask` — анхдагч эрхийг тохируулах

- Шинээр үүссэн файл / лавлахын анхдагч permission-ийг тогтооно.
- **Чухал**: `umask` бол `chmod`-той эсрэг — **хасах** утга юм.

| Объект | Default max |
|--------|-------------|
| Файл | 666 (rw-rw-rw-) |
| Лавлах | 777 (rwxrwxrwx) |

```
Effective permission = (default max) - umask
```

```bash
$ umask
0002

$ umask 027     # шинэ umask
```

| umask | Файл | Лавлах |
|-------|------|--------|
| 022 | 644 (rw-r--r--) | 755 (rwxr-xr-x) |
| 002 | 664 (rw-rw-r--) | 775 |
| 027 | 640 (rw-r-----) | 750 |
| 077 | 600 | 700 |

`umask` -ийг `~/.bashrc` дотор тогтоогоод байнгын болгож болно.

## Гол хураангуй

| Зорилго | Команд |
|---------|--------|
| Эрх харах | `ls -l` |
| Эрх өөрчлөх | `chmod 755 ...`, `chmod u+x ...` |
| Эзэмшигч | `chown user:group ...` |
| Группын эзэмшил | `chgrp group ...` |
| ID | `id`, `groups` |
| Sudo | `sudo`, `su -` |
| Тусгай | setuid (4), setgid (2), sticky (1) |
| Default | `umask` |
