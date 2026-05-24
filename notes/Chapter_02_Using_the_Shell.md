# Бүлэг 02 — Shell ашиглах (Using the Shell)

> Эх сурвалж: `LPIC1_101_Chapter_02.pdf`

## 1. Command (тушаал) гэж юу вэ?

- Command line дээр ажилладаг **программ**.
- Command-ийн эх үүсвэрүүд:
  - **Internal (built-in)** — shell-д суурилагдсан.
  - **External** — `/bin`, `/usr/bin` зэрэг лавлахад байрлах binary файл.
  - **Aliases** — товчилсон нэр.
  - **Functions** — shell function.
  - **Scripts** — bash скрипт.

## 2. Aliases (товчилсон нэр)

- Урт командыг богино хувилбараар орлуулах.
- Одоогийн alias-уудыг харах: `alias`
- Шинэ alias үүсгэх:
  ```bash
  alias name=command
  ```
- Жишээ: `alias ll='ls -l'`
- Зөвхөн идэвхтэй shell-д хадгалагдана. Shell хаахад устана. Байнгын болгох бол `~/.bashrc` дотор бичих.

## 3. Үндсэн синтакс

```
command [options...] [arguments...]
```

- **Том/жижиг үсэг ялгаатай** (case-sensitive).
- Эхлээд command-ийн нэр.
- Дараа нь option, argument.

## 4. Argument-ууд

- Ихэвчлэн option-ийн дараа.
- Файл эсвэл лавлахын нэр байж болно.
- `touch`, `cp` зэрэг командад argument **заавал** хэрэгтэй.
- Тусгай тэмдэгттэй argument-ийг **'нэг хашилт'** дотор бичих:
  ```bash
  touch 'my file.txt'
  ```

## 5. Option-ууд

| Хэлбэр | Тайлбар | Жишээ |
|--------|---------|-------|
| Short | `-` + 1 үсэг | `ls -a` |
| Long | `--` + үг | `ls --all` |
| `--` | бүх option-ийн төгсгөл | `ls -- -file` |
| BSD style | зураасгүй | `ps aux` |

## 6. Системийн мэдээлэл — `uname`

```bash
uname [OPTION]
```

| Option | Үр дүн |
|--------|--------|
| `-a`, `--all` | бүх мэдээллийг харуулах |
| `-s` | kernel-ийн нэр |
| `-n` | network node name (host name) |
| `-r` | kernel release |
| `-v` | kernel version |

## 7. Одоогийн лавлах — `pwd`

```bash
sysadmin@localhost:~$ pwd
/home/sysadmin
```

## 8. Команд тухай мэдээлэл

| Command | Үүрэг |
|---------|-------|
| `type` | command-ийн төрлийг харуулах (alias, builtin, file). `type -a` бол бүх байршлыг |
| `which` | `$PATH`-аас файлын байршлыг хайх |

```bash
$ type -a ls
ls is aliased to `ls --color=auto'
ls is /bin/ls
```

## 9. Tab Completion

- Командын эхэн хэдэн үсгийг бичээд **Tab дээр 2 удаа** дарвал боломжит хувилбарууд харагдана.

## 10. Тусламж — `man`

```bash
$ man pwd
```

man хуудсаар хөдлөх товчлуурууд:

| Товч | Үйлдэл |
|------|--------|
| Space | нэг хуудас доош |
| `b` | нэг хуудас дээш |
| `1G` | эхлэл рүү |
| `G` | төгсгөл рүү |
| `h` | help |
| `/term` Enter | хайх |
| `q` | гарах |

## 11. man хуудасны бүтэц

| Хэсэг | Тайлбар |
|-------|---------|
| **NAME** | товч тодорхойлолт |
| **SYNOPSIS** | command-ийг хэрхэн ажиллуулах |
| **DESCRIPTION** | дэлгэрэнгүй тайлбар |
| **OPTIONS** | option-уудын жагсаалт |
| **FILES** | хэрэглэдэг файлууд |
| **AUTHOR** | зохиогч |
| **REPORTING BUGS** | алдаа мэдээлэх |
| **COPYRIGHT** | зохиогчийн эрх |
| **SEE ALSO** | холбогдох мэдээлэл |

## 12. man-ээс хайлт хийх

```bash
man -f passwd       # яг ийм нэртэй хуудас
man -k password     # түлхүүр үгээр хайх
```

`man -f` ≈ `whatis`, `man -k` ≈ `apropos`.

## Гол хураангуй

- `command [options] [arguments]` бол bash-ийн үндсэн загвар.
- `man` бол анхдагч баримт бичгийн систем.
- `alias`, `which`, `type`, `pwd`, `uname` нь өдөр тутам ашиглагддаг хэрэгслүүд.
