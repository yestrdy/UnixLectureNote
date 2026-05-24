# Бүлэг 11 — Процесс удирдах (Managing Processes)

> Эх сурвалж: `LPIC1_101_Chapter_11.pdf`

## 1. Танилцуулга

Процесс удирдлагын гол сэдвүүд:
- Процессыг **background** / **foreground** -д ажиллуулах.
- Хооронд нь сэлгэх.
- **Signal** ашиглаж процессыг удирдах (`kill`).
- Процессын нөөцийг хянах.
- Процессын **priority (нэн чухал чанар)** -ийг тохируулах.
- Олон сесстэй ажиллах (`screen`, `tmux`).

## 2. Процесс гэж юу вэ?

- Команд ажиллуулахад **процесс** үүснэ.
- Процесс өөр **дэд процесс** үүсгэж болох — **parent / child** харьцаа.
- Хэрэглэгч өөрийн процессыг л удирдана.
- **root** хэрэглэгч **бүх** процессыг удирдана.

## 3. `ps` — процесс жагсаах

```bash
ps                # одоогийн terminal-ийн процессууд
ps -ef            # бүх процесс (full format)
ps aux            # BSD style — бүх процесс + хэрэглэгч
ps -u sysadmin    # тодорхой хэрэглэгчийн процесс
```

`ps -ef` гаралтын баганууд:
| Багана | Тайлбар |
|--------|---------|
| UID | эзэмшигч |
| PID | процессын ID |
| PPID | parent процессын ID |
| C | CPU ашиглалт |
| STIME | эхэлсэн цаг |
| TTY | холбогдсон terminal |
| TIME | CPU-ийн нийт хугацаа |
| CMD | команд |

## 4. `pgrep` — процессыг нэрээр хайх

```bash
pgrep sshd            # PID-уудыг харах
pgrep -i SSHD         # case-insensitive
pgrep -l sshd         # PID + нэр
pgrep -u sysadmin     # тодорхой хэрэглэгчийн процесс
```

## 5. `watch` — процессыг бодит цагт хянах

```bash
watch ps aux          # default: 2 секунд тутамд шинэчлэх
watch -n 5 ps aux     # 5 секунд тутамд
```

## 6. Олон команд нэг мөрөнд

```bash
COMMAND1; COMMAND2; COMMAND3
```

```bash
alias welcome="whoami; date; ls"
welcome
```

## 7. Background процесс — `&`

```bash
sleep 3 &
# [1] 85
# (job number) (PID)
```

- `&` -г команд төгсгөлд нэмэх → background-д ажиллана.
- Output: **job # + PID**.

## 8. Job удирдах

| Команд | Үүрэг |
|--------|-------|
| `jobs` | background ажлуудыг харах |
| `bg %1` | job 1-ийг background-д үргэлжлүүлэх |
| `fg %2` | job 2-ийг foreground руу авчрах |
| `Ctrl+Z` | foreground-ийн процессыг **түр зогсоох** |
| `Ctrl+C` | foreground-ийн процессыг таслах |

```bash
sleep 1000        # ажиллана
^Z                # түр зогсоох
[1]+ Stopped sleep 1000
bg %1             # background-д үргэлжлүүлэх
fg %1             # буцаагаад foreground
```

## 9. Signal — процесст илгээх мессеж

| Signal | № | Утга |
|--------|---|------|
| `SIGHUP` | 1 | hang up (sshd-ийн config дахин ачаалах) |
| `SIGINT` | 2 | Ctrl+C |
| `SIGKILL` | 9 | хүчээр зогсоох (барьж авч болохгүй) |
| `SIGTERM` | 15 | хүсэлтэй зогсоох (default) |
| `SIGSTOP` | 19 | түр зогсоох |
| `SIGCONT` | 18 | үргэлжлүүлэх |
| `SIGTSTP` | 20 | Ctrl+Z |

`kill -l` — бүх signal-ийн жагсаалт.

## 10. `kill` команд

```bash
kill 2901                 # default SIGTERM
kill %1                   # job 1-д
kill -9 2901              # SIGKILL — хүчтэй
kill -KILL %1             # тэмдэгтэн нэрээр
kill -SIGTERM 2901
```

## 11. `killall`, `pkill`

```bash
killall firefox           # нэрээр нь бүх процессыг
killall -u bob            # bob-ын бүх процесс
pkill -i sshd             # case-insensitive нэрээр
```

## 12. HUP signal ба `nohup`

- Хэрэглэгч системээс гарвал бүх процесст **SIGHUP** автоматаар илгээгдэнэ → ихэвчлэн зогсдог.
- `nohup` ашиглавал HUP signal-ийг үл тоомсорлоно.

```bash
nohup myjob.sh &
```

- Output: `nohup.out` файлд автоматаар.

## 13. Процессын приорити (Niceness)

- Хэрэглэгч **niceness** утгаар приоритыг тохируулна.
- Range: `-20` (хамгийн өндөр) ... `0` (default) ... `19` (хамгийн доод).
- Зөвхөн **root** утгыг 0-ээс доош тогтоож чадна.

```bash
nice -n 10 long_task              # niceness 10-аар эхлүүлэх
renice -n 5 -p 12345              # ажиллаж буй процессыг өөрчлөх
```

## 14. `top` — бодит цагт хянах

```bash
top
```

`top` дотор:
| Товч | Үүрэг |
|------|-------|
| `h` | help |
| `r` | renice |
| `k` | kill |
| `q` | quit |
| `M` | санах ойгоор эрэмбэлэх |
| `P` | CPU-аар эрэмбэлэх |

`htop` — илүү ойлгомжтой хувилбар (тусдаа суулгах).

## 15. `uptime` — системийн төлөв

```bash
$ uptime
18:24:58 up 5 days, 10:43, 1 user, load average: 0.08, 0.03, 0.05
```

- Load average: 1 / 5 / 15 минутын дундаж ачаалал.

## 16. Олон сесс — `screen`, `tmux`

### `screen`

```bash
screen                     # шинэ session эхлүүлэх
screen -list               # session-уудыг харах
screen -r 85               # PID-аар буцаж холбогдох
Ctrl+A, D                  # detach (салгах)
```

### `tmux` (terminal multiplexer)

```bash
tmux                       # шинэ session
tmux ls                    # session-уудыг харах
tmux attach -t 0           # буцаж холбогдох
```

`tmux` доторх товчлуурууд (prefix: `Ctrl+B`):
| Товч | Үүрэг |
|------|-------|
| `Ctrl+B, %` | босоо хуваах |
| `Ctrl+B, "` | хэвтээ хуваах |
| `Ctrl+B, D` | detach |
| `Ctrl+B, ←/→/↑/↓` | pane солих |
| `Ctrl+B, c` | шинэ window |
| `Ctrl+B, n/p` | дараагийн / өмнөх window |

## Гол хураангуй

| Зорилго | Команд |
|---------|--------|
| Жагсаах | `ps -ef`, `top`, `htop` |
| Хайх | `pgrep`, `pidof` |
| Зогсоох | `kill`, `killall`, `pkill` |
| Background | `&`, `Ctrl+Z`, `bg`, `fg`, `jobs` |
| Удаан ажил | `nohup ... &` |
| Приорити | `nice`, `renice` |
| Олон сесс | `screen`, `tmux` |
