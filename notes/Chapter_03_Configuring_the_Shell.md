# Бүлэг 03 — Shell-ийг тохируулах (Configuring the Shell)

> Эх сурвалж: `LPIC1_101_Chapter_03.pdf`

## 1. Танилцуулга

- Bash shell-ийн гол элементийн нэг — **shell хувьсагч (variable)**.
- Хувьсагчид:
  - Системийн чухал мэдээллийг хадгалдаг.
  - Bash болон бусад командуудын ажиллагааг өөрчилдөг.
- `PATH` хувьсагч → команд хэрхэн олдох, түүхийн (history) тохиргоо гэх мэт.
- **Initialization файлууд** нь хувьсагчийг **байнгын** (persistent) болгодог.

## 2. Shell хувьсагч

Үндсэн дүрэм:
```bash
name="value"
```

- Нэр нь **үсэг эсвэл `_`** -ээс эхлэх ёстой.
- Үсэг, тоо, `_` -г агуулж болно.

Жишээ:
```bash
a=1
_1=a
LONG_VARIABLE='OK'
Name='Jose Romero'
```

## 3. Local ба Environment хувьсагчид

- **Local** — зөвхөн үүсгэсэн shell-д л ашиглах боломжтой.
- **Environment** — үүсгэсэн shell болон түүний эхлүүлсэн дэд процессуудад ч хүртэл хүрнэ.

```bash
name='julie'                  # local
echo $name                    # julie
export JOB=engineer           # environment
```

## 4. Хувьсагчдыг харах

| Команд | Юу харуулах |
|--------|--------------|
| `set` | бүх хувьсагч (local + environment) |
| `env`, `declare -x`, `typeset -x`, `export -p` | зөвхөн environment |
| `echo $NAME` | нэг хувьсагчийн утга |

```bash
echo $PATH
```

## 5. Хувьсагч устгах — `unset`

```bash
unset VARIABLE
```

⚠️ **Анхааруулга:** `PATH` зэрэг чухал хувьсагчийг битгий устга. Систем эвдэрнэ.

## 6. PATH хувьсагч

- Команд хайх лавлахуудын **жагсаалт** агуулна.
- `:` (colon)-оор тусгаарлана.

```bash
$ echo $PATH
/home/sysadmin/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

## 7. PATH-д байхгүй командыг ажиллуулах

Сонголтууд:
1. **Absolute path**: `/usr/bin/ls`
2. **Relative path**: `./test/newfile`
3. PATH-д лавлахыг нэмэх.
4. Командыг PATH дотор хуулах.

## 8. Initialization файлууд

Shell эхлэх үед автоматаар ажилладаг файлууд.

**Global (бүх хэрэглэгчид):**
- `/etc/profile`
- `/etc/bashrc`

**Local (нэг хэрэглэгчийн):**
- `~/.bash_profile`
- `~/.bash_login`
- `~/.profile`
- `~/.bashrc`

## 9. Initialization файлыг өөрчлөх

Жишээ — `~/.bash_profile` дотор:
```bash
PATH=$PATH:$HOME/bin
export PATH
```
- 1-р мөр: PATH-д хувийн `bin` лавлахыг нэмэв.
- 2-р мөр: local хувьсагчийг environment болгов.

## 10. Bash-ийн гарах (exit) скриптүүд

- `~/.bash_logout`
- `/etc/bash_logout`

## 11. Командын түүх (history)

- `~/.bash_history` файлд хадгалагдана.
- Гарны товчлуурууд:
  - **↑ / ↓** — өмнөх / дараагийн команд.
  - **Ctrl + R** — урвуу хайлт (reverse search).
- Команд №-ээр сэргээж ажиллуулах.

## 12. `history` команд

```bash
history          # бүх түүх
history -c       # түүхийг устгах
history -r       # түүхийн файлыг унших
history -w       # одоогийн түүхийг файлд бичих
```

## 13. history-г тохируулдаг хувьсагчид

| Хувьсагч | Үүрэг |
|----------|-------|
| `HISTFILE` | түүхийн файлын замыг өөрчлөх |
| `HISTFILESIZE` | файлд бичих командын тоо |
| `HISTSIZE` | санах ойд хадгалах командын тоо |
| `HISTCONTROL` | хоосон зайтай / давхардсан командыг үл тоох |
| `HISTIGNORE` | тодорхой командуудыг бичихгүй байх |

## 14. Өмнөх командыг ажиллуулах — `!`

| Хэлбэр | Үр дүн |
|--------|--------|
| `!!` | хамгийн сүүлийн команд |
| `!-4` | 4 команд өмнөх |
| `!55` | 55-р командыг ажиллуулах |
| `!to` | `to` -оор эхэлсэн сүүлийн команд |
| `!?bob` | `bob` агуулсан сүүлийн команд |

## Гол хураангуй

- `name=value` — local; `export name=value` — environment.
- `set`, `env`, `echo $VAR` — хувьсагч харах.
- `~/.bashrc`, `~/.bash_profile` — байнгын тохиргоо.
- `history`, `!` — өмнөх командыг хурдан ажиллуулах.
