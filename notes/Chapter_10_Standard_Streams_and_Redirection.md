# Бүлэг 10 — Стандарт текст урсгал ба Redirection

> Эх сурвалж: `LPIC1_101_Chapter_10.pdf`

## 1. Танилцуулга

- Текстийг уншаад → өөрчлөөд → гаргадаг командуудыг **filter** гэдэг.
- Filter ашиглахад дараах redirection-ийг ойлгох нь чухал:
  - **Pipelines (`|`)**
  - **Standard output redirection (`>`, `>>`)**
  - **Error output redirection (`2>`, `2>>`)**
  - **Standard input redirection (`<`)**

## 2. Гурван стандарт урсгал

| Нэр | Тэмдэг | FD (file descriptor) |
|-----|--------|----------------------|
| Standard input | `stdin` | **0** |
| Standard output | `stdout` | **1** |
| Standard error | `stderr` | **2** |

## 3. Standard Output (`stdout`, FD=1)

- Командын ердийн (амжилттай) гаралт.
- Файл руу чиглүүлэхэд `>` тэмдэгт ашиглана.

```bash
ls ~ > /tmp/home.txt          # шинээр үүсгэх / хуучныг дарж бичих
ls ~ >> /tmp/home.txt         # төгсгөлд нь нэмэх
ls ~ 1> /tmp/home.txt         # FD-ыг тодорхой бичих
```

| Хэлбэр | Утга |
|--------|------|
| `> FILE` | шинээр (overwrite) |
| `>> FILE` | append |
| `1> FILE` | FD=1-ыг (stdout) тодорхой |

## 4. Standard Error (`stderr`, FD=2)

```bash
ls /junk 2> /tmp/ls.err       # алдааг файл руу
ls /junk 2>> /tmp/ls.err      # append
```

## 5. Stdout + stderr-г хамт зөөх

```bash
COMMAND &> FILE               # хоёуланг overwrite
COMMAND &>> FILE              # хоёуланг append
COMMAND > FILE 2>&1           # stdout → FILE, stderr → stdout-ийн (буюу мөн FILE)
```

`2>&1` — "FD2-г FD1-ийн очих газар руу". **Дараалал чухал**:
- `> FILE 2>&1` ✅ — stderr нь FILE рүү очно.
- `2>&1 > FILE` ❌ — stderr нь анхны stdout (terminal) дээр үлдэнэ.

## 6. /dev/null руу хаях

```bash
command > /dev/null           # stdout үгүйсгэх
command 2> /dev/null          # stderr үгүйсгэх
command &> /dev/null          # хоёуланг үгүйсгэх
```

## 7. Standard Input (`stdin`, FD=0)

- Анхдагч нь **гарнаас**.
- Файлаас оруулах: `<`

```bash
tr 'a-z' 'A-Z' < animals.txt
sort < unsorted.txt
```

## 8. Here-document (`<<`)

```bash
cat << EOF
First line
Second line
EOF
```

## 9. Pipelines (`|`)

- Нэг командын **stdout** -ыг дараагийн командын **stdin** болгоно.

```bash
COMMAND1 | COMMAND2 | COMMAND3
```

```bash
history | less
history | grep "ls"
ps -ef | grep nginx | wc -l
```

## 10. `tee` — нэгэн зэрэг файл болон terminal-д бичих

```bash
date | tee timer.txt          # both terminal & file
date | tee -a timer.txt       # append
ls -la | tee filelist.txt | grep ".sh"
```

## 11. `xargs` — оролтоос аргументууд бэлдэх

- Pipe-аар ирсэн утгыг **аргумент** болгож команд руу дамжуулна.
- Default-аар `echo` дуудна.

```bash
echo '1a 1b 1c 1d' | xargs touch          # 4 файл үүсгэнэ
find . -name "*.bak" | xargs rm
ls *.txt | xargs -n 1 cat                # тус бүрд cat дуудах
```

| Option | Үүрэг |
|--------|-------|
| `-n N` | нэг командад N argument |
| `-I {}` | аргумент байрлуулах placeholder |
| `-0` | null-terminated input (`find -print0`-той) |

```bash
find . -name "*.log" -print0 | xargs -0 rm
```

## Гол хураангуй

| Symbol | Үүрэг |
|--------|-------|
| `>` | stdout → file (overwrite) |
| `>>` | stdout → file (append) |
| `2>` | stderr → file |
| `&>` | stdout + stderr → file |
| `<` | stdin ← file |
| `|` | stdout → дараагийн команд |
| `tee` | stdout → файл + terminal |
| `xargs` | stdin → command argument |
