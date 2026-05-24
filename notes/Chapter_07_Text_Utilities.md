# Бүлэг 07 — Текстийн хэрэгслүүд (Text Utilities)

> Эх сурвалж: `LPIC1_101_Chapter_07.pdf`

## 1. Танилцуулга

- Linux command-ууд ихэвчлэн **текст файл боловсруулах** зорилгоор зохиогдсон.
- Олон команд **filter** мэт ажилладаг — текстийг уншаад өөрчлөөд гаргадаг.

## 2. `cat` — файлын агуулгыг харах

```bash
cat [OPTION]... [FILE]...
```

- `cat` нь **concatenate** гэдгээс гаралтай.
- Олон файл нийлүүлж нэг гаралт өгч болно.

```bash
cat alpha-first.txt alpha-second.txt
cat -n file.txt        # мөр дугаарлах
```

## 3. `nl` — мөр дугаарлах

```bash
nl [OPTION]... [FILE]...
```

```bash
$ nl newhome.txt
     1  Thanks for purchasing your new home!!
     2  **Warning** it may be haunted.
     3  ...
```

## 4. `head` — эхлэлийг харах

```bash
head [OPTION]... [FILE]...
```

- Default: **эхний 10 мөр**.

```bash
head -n 3 alpha.txt
head -3 alpha.txt
```

## 5. `tail` — төгсгөлийг харах

```bash
tail [OPTION]... [FILE]...
```

- Default: **сүүлийн 10 мөр**.
- `-f` — файлыг **бодит цагт** дагаж харах (log файлд хэрэглэхэд тустай).

```bash
tail -n 3 alpha.txt
tail -f /var/log/syslog
```

## 6. `paste` — мөрөөр нийлүүлэх

```bash
paste [OPTION]... [FILE]...
```

- Default delimiter: **TAB**.
- `-d` — өөр delimiter тогтоох.

```bash
$ paste numbers.txt letters.txt
1   a
2   b

$ paste -d , numbers.txt letters.txt
1,a
2,b
```

## 7. `join` — нэгдмэл талбараар нийлүүлэх

```bash
join [OPTION]... FILE1 FILE2
```

- Эхний талбараар нь нийлүүлнэ (default).
- `-t` — delimiter тогтоох.

```bash
$ join adjectives.txt animals.txt
1 golden retriever
2 honey badger
3 fruit bat
```

## 8. Pipes (`|`)

- Нэг командын **гаралтыг** дараагийн командын **оролт** болгоно.

```bash
COMMAND1 | COMMAND2 | COMMAND3
```

```bash
ls | head -3
ps -ef | grep nginx
cat /etc/passwd | sort | head
```

## 9. `cut` — талбар салгах

```bash
cut [OPTION]... [FILE]...
```

| Option | Үүрэг |
|--------|-------|
| `-d` | delimiter |
| `-f` | талбарын дугаар(ууд) |
| `-c` | тэмдэгтийн позиц |

```bash
$ head -1 /etc/passwd | cut -d: -f1,5,6,7
root:root:/root:/bin/bash
```

## 10. `sort` — эрэмбэлэх

```bash
sort [OPTION]... [FILE]...
```

| Option | Үүрэг |
|--------|-------|
| `-r` | урвуу |
| `-n` | тоогоор |
| `-u` | давхардсаныг хасах |
| `-t` | delimiter |
| `-k` | эрэмбэлэх талбар |

```bash
sort people.csv
sort -t, -k2 -n people.csv
```

## 11. `uniq` — давхардсан мөрийг хасах

- **Зэргэлдээ** давхардсан мөрийг л хасна → ихэвчлэн `sort` -той хослуулна.
- `-c` — тоолох.

```bash
$ cut -f7 -d: /etc/passwd | sort | uniq -c
   3 /bin/bash
   1 /bin/sync
  23 /usr/sbin/nologin
```

## 12. `od` — octal dump

```bash
od [OPTION]... [FILE]...
```

- Файлыг octal/hex/decimal хэлбэрээр харуулна.
- Файл сэргээх, virus задлахад тустай.

```bash
od -x hidden.txt
od -c hidden.txt
```

## 13. `tr` — тэмдэгтийн орлуулга

```bash
tr [OPTION]... SET1 [SET2]
```

- Stdin-ээс уншиж, тэмдэгтүүдийг орлуулна.

```bash
cat alpha-first.txt | tr 'a-z' 'A-Z'    # жижиг → том
echo "hello   world" | tr -s ' '        # давхардсан зайг хасах
echo "hello" | tr -d 'l'                # 'l' тэмдэгтийг устгах
```

## 14. `sed` — stream editor

```bash
sed [OPTION]... 'SCRIPT' [FILE]...
```

- Интерактив биш текст редактор.
- `s/PATTERN/REPLACEMENT/` — search & replace.

```bash
sed 's/Animal/Apple/' alpha-first.txt        # эхний таарсан
sed 's/Animal/Apple/g' alpha-first.txt       # бүх таарсан
sed -i 's/old/new/g' file.txt                # файл дээр шууд
```

## 15. `wc` — мөр/үг/тэмдэгт тоолох

```bash
wc [OPTION]... [FILE]...
```

| Option | Үр дүн |
|--------|--------|
| `-l` | мөрийн тоо |
| `-w` | үгийн тоо |
| `-m` | тэмдэгтийн тоо |
| `-c` | байтын тоо |

```bash
$ wc alpha-first.txt
6 24 90 alpha-first.txt
# (мөр) (үг) (байт) (нэр)
```

## Гол хураангуй

| Зорилго | Команд |
|---------|--------|
| Унших | `cat`, `head`, `tail`, `nl` |
| Хайх / шүүх | `grep`, `cut` |
| Эрэмбэлэх | `sort`, `uniq` |
| Хослуулах | `paste`, `join` |
| Орлуулах | `tr`, `sed` |
| Тоолох | `wc` |
| Pipe | `|` |
