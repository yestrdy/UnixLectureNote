# Бүлэг 12 — Архивлах командууд

> Эх сурвалж: `LPIC1_101_Chapter_12.pdf`

## 1. Танилцуулга

- **Archive (архив)** — олон файлыг **нэг файл** болгож нийлүүлэх (хэмжээ багасгах гэсэн үг биш).
- **Compression (шахалт)** — давтагдсан мэдээллийг хасч **хэмжээг багасгах**.

## 2. Гол утилитуудын жагсаалт

| Утилит | Шахах? | Архивлах? |
|--------|--------|------------|
| `tar` | (option-аар) | ✅ |
| `gzip` / `gunzip` | ✅ | ❌ |
| `bzip2` / `bunzip2` | ✅ | ❌ |
| `xz` / `unxz` | ✅ | ❌ |
| `zip` / `unzip` | ✅ | ✅ |
| `cpio` | ❌ | ✅ |
| `dd` | ❌ (хувилах) | ❌ |

## 3. `gzip`

```bash
gzip [OPTION]... [FILE]...
```

- Файл бүрийг дангаар шахна.
- **Эх файлыг солино** (`.gz` нэмж).

```bash
$ gzip red.txt
$ ls red*
red.txt.gz
```

| Option | Утга |
|--------|------|
| `-c` | stdout руу гаргах (эх файл хэвээр) |
| `-d` | задлах (gunzip-тэй адил) |
| `-r` | recursive |
| `-9` | максимум шахалт |

```bash
gzip -c numbers.txt > numbers.txt.gz
```

## 4. `gunzip` ба `zcat`

```bash
gunzip red.txt.gz                # задлах
gunzip -l numbers.txt.gz         # компресс мэдээлэл
zcat letters.txt.gz              # задлахгүйгээр харах
```

## 5. `bzip2` / `bunzip2` / `bzcat`

- `gzip` -тэй адил, гэхдээ **өөр алгоритм**, ихэвчлэн илүү жижиг үр дүн.

```bash
bzip2 profile.txt                # → profile.txt.bz2
bunzip2 profile.txt.bz2
bzcat profile.txt.bz2
```

## 6. `xz` / `unxz` / `xzcat`

- Маш үр ашигтай шахалт.
- Ихэвчлэн `tar` -тай хослуулдаг.

```bash
xz file.txt              # → file.txt.xz
xz -d file.txt.xz        # decompress
xzcat file.txt.xz
```

| Option | Утга |
|--------|------|
| `-z` / `--compress` | шахах (default) |
| `-d` / `--decompress` | задлах |
| `-k` | эх файлыг хадгалах |

## 7. `tar` — Tape ARchive

- **Олон файлыг нэг файл** болгоно.
- Файлын нэр: `.tar` (ихэвчлэн `.tar.gz`, `.tar.bz2`, `.tar.xz`).

### `tar`-ийн 3 үндсэн функц

| Функц | Option |
|-------|--------|
| **Create** | `-c` |
| **Extract** | `-x` |
| **List** | `-t` |

### Modifier-ууд

| Option | Утга |
|--------|------|
| `-f ARCHIVE` | архив файлын нэр (заавал) |
| `-v` | verbose |
| `-z` | gzip-ээр шахах |
| `-j` | bzip2-оор |
| `-J` | xz-ээр |
| `-C DIR` | extract хийх лавлах |

### Жишээнүүд

```bash
# Үүсгэх
tar -cvf docs.tar ~/Documents
tar -czvf docs.tar.gz ~/Documents
tar -cJvf docs.tar.xz ~/Documents

# Жагсаах
tar -tf docs.tar.gz

# Задлах
tar -xvf docs.tar
tar -xzvf docs.tar.gz
tar -xvf docs.tar -C /tmp        # /tmp руу задлах
```

## 8. `zip` / `unzip`

```bash
zip package ./example/*           # → package.zip
zip -r logfiles /var/log/apt/     # recursive
unzip package.zip                 # задлах
unzip -l package.zip              # жагсаалт
```

> `.zip` бол кросс-платформ — Windows-той хамт ажиллахад тохиромжтой.

## 9. `cpio`

- `tar`-тай төстэй боловч жагсаалтыг **stdin** -ээс авдаг.

3 горим:
| Горим | Option | Үүрэг |
|-------|--------|-------|
| Copy-out | `-o` | архив үүсгэх |
| Copy-in | `-i` | архиваас задлах |
| Copy-pass | `-p` | нэг лавлахаас нөгөө руу хувилах |

```bash
# Copy-out
ls | cpio -ov > archive.cpio

# Copy-in
cpio -idu < archive.cpio

# Copy-pass
find ~ | cpio -pd /tmp/destination
```

| Option | Утга |
|--------|------|
| `-v` | verbose |
| `-d` | шаардлагатай лавлахуудыг үүсгэх |
| `-u` | байгаа файлыг дарж бичих |

## 10. `dd` — bit-түвшний хувилалт

- Дискний клон, MBR backup, virtual memory файл үүсгэх зэрэгт.
- ⚠️ Маш хүчтэй — буруу ажиллуулбал **диск устгана**.

```bash
dd if=SOURCE of=DEST [bs=SIZE] [count=N]
```

| Параметр | Утга |
|----------|------|
| `if=` | input file |
| `of=` | output file |
| `bs=` | block size (1M, 4K гэх мэт) |
| `count=` | хэдэн блок |

Жишээнүүд:
```bash
# 500 МБ хоосон файл
dd if=/dev/zero of=/tmp/swapex bs=1M count=500

# Дискний клон
dd if=/dev/sda of=/dev/sdb

# ISO USB-д бичих
dd if=ubuntu.iso of=/dev/sdb bs=4M status=progress
```

## Гол хураангуй

| Хэрэгцээ | Команд |
|----------|--------|
| Олон файлыг 1 болгох | `tar -cvf` |
| Шахалттай архив | `tar -czvf` (gz), `-cjvf` (bz2), `-cJvf` (xz) |
| Задлах | `tar -xvf` |
| Кросс-платформ архив | `zip` / `unzip` |
| Зөвхөн нэг файл шахах | `gzip`, `bzip2`, `xz` |
| Бөөнөөр унших | `zcat`, `bzcat`, `xzcat` |
| Дискийн клон | `dd` |
