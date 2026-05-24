# Бүлэг 06 — Файл хайх (Finding Files)

> Эх сурвалж: `LPIC1_101_Chapter_06.pdf`

## 1. Filesystem Hierarchy Standard (FHS)

- **FHS** — Linux/Unix-ийн **стандарт лавлах бүтэц**.
- Программ зохиогчдод олон системд ажиллах боломжийг олгодог.
- Түүх:
  - Анх **FSSTND** (Filesystem Standard) гэдэг.
  - 1997 онд **FHS** болж нэр өөрчлөгдсөн (2-р цуврал).
  - 2.3 хувилбар — 2004 онд.
  - 3-р цуврал draft — 2011.
- Linux-ийн файлын бүтэц нь **доош харсан мод** мэт, дээд талд `/` (root).

## 2. Гол лавлахууд

| Лавлах | Зориулалт |
|--------|------------|
| `/` | Үндсэн (root) лавлах |
| `/bin` | Хэрэглэгчийн зайлшгүй executable-ууд |
| `/boot` | Kernel ба bootloader |
| `/dev` | Төхөөрөмжийг төлөөлөх файлууд |
| `/etc` | Хост-д тусгай тохиргооны файлууд |
| `/home` | Хэрэглэгчдийн home directory |
| `/lib` | `/bin` ба `/sbin`-д шаардлагатай сан (library) |
| `/mnt` | Түр зуурын mount point |
| `/opt` | Гуравдагчийн нэмэлт софтвэр |
| `/root` | root хэрэглэгчийн home |
| `/sbin` | системийн / админы executable |
| `/usr/share/doc` | Програмуудын баримт бичиг |
| `/usr/share/info` | info хуудсууд |
| `/usr/share/locale` | Локал тохиргоо |
| `/usr/share/man` | man хуудсууд |
| `/usr/share/nls` | Native language support |

## 3. Лавлахуудын онцлог

- **Shareable** — олон системд хуваалцаж болох (тохиргоо агуулдаггүй).
- **Static** — өөрчлөгддөггүй, read-only mount хийж болох.
- **Variable** — өөрчлөгдөж байдаг, унших/бичих ёстой.

## 4. Файл хайх

GUI-д ихэвчлэн **search tool** байдаг. CLI-д:

| Команд | Үндсэн утга |
|--------|-------------|
| `locate` | өгөгдлийн санд (database) суурилсан хайлт |
| `find` | filesystem-д бодит цагт хайх |
| `whereis` | командын binary, source, man-ийг олох |
| `which` | `$PATH` дотроос command-ийн файлын байршил |
| `type` | command-ийн төрөл |

## 5. `locate`

```bash
locate [OPTION]... PATTERN...
```

```bash
$ locate passwd
/etc/passwd
/etc/passwd-
/etc/pam.d/passwd
```

- Database-аас хайдаг тул **маш хурдан**.
- `updatedb` ажилласны дараа л шинэ файлууд харагдана.
- Сул тал: зөвхөн **нэрээр** хайна.

## 6. `find`

```bash
find [OPTIONS]... [starting-point...] [expression]
```

| Шалгуур | Тайлбар |
|---------|---------|
| `-iname FILE` | нэрээр (том/жижиг үсэг хамаагүй) |
| `-mtime -3` | сүүлийн 3 хоногт өөрчлөгдсөн |
| `-size +1M` | 1MB-аас том |
| `-user jane` | jane-ий эзэмшилтэй |
| `-type f`/`d` | файл / лавлах |
| `-perm 644` | эрхээр |
| `-exec ... {} \;` | олдсон файлд команд ажиллуулах |

```bash
find /etc -name "*.conf"
find . -type f -mtime -1
find /home -size +10M -exec ls -lh {} \;
```

- Бодит цагт хайдаг тул хуучирсан мэдээлэлгүй.
- `locate`-аас **удаан**.

## 7. `whereis`

```bash
whereis [OPTION]... NAME...
```

```bash
$ whereis grep
grep: /bin/grep /usr/share/man/man1/grep.1.gz
```

- `$PATH` дотроос binary, source, man хуудсыг олно.
- `-s` — source code.
- `-u` — өгөгдсөн attribute байхгүй командууд.

## 8. `which`

```bash
$ which bash
/bin/bash
```

- `$PATH`-аас командын **бодит байршлыг** буцаана.

## 9. `type`

```bash
$ type echo
echo is a shell builtin

$ type -a echo
echo is a shell builtin
echo is /bin/echo
```

- Командын төрлийг харуулна (alias, builtin, function, file).

## Гол хураангуй

| Шаардлага | Команд |
|-----------|--------|
| Хурдан, нэрээр | `locate` |
| Дэлгэрэнгүй шалгуур | `find` |
| Командын байршил | `which`, `whereis` |
| Командын төрөл | `type -a` |
| Лавлах бүтэц | FHS-ийг сурах нь чухал |
