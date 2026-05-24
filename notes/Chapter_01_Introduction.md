# Бүлэг 01 — Танилцуулга (Introduction to Linux)

> Эх сурвалж: `LPIC1_101_Chapter_01.pdf`

## 1. Курсын танилцуулга

- Хичээлийн нэр: **Юникс / Linux үйлдлийн систем**
- Гол ном: *ЮНИКС / ЛИНУКС — Эхлэн сурах бичиг*, Б.Өсөхбаяр ба бусад, 2015
- Үнэлгээ:
  - Лаборатори — **50%** (practice, practice, and practice)
  - Явцын шалгалт — **20%**
  - Улирлын шалгалт — **30%**

## 2. Linux гэж юу вэ?

- **Linux** нь системийн **kernel** (цөм) юм.
- Kernel + хэрэгслүүдийн багц хамтдаа нийлээд **distribution** (түгээлт) гэж нэрлэгдэнэ.
  - Жишээ нь: Ubuntu, Debian, Fedora, CentOS, openSUSE, Arch гэх мэт.

## 3. Үйлдлийн системийн 3 үндсэн хэсэг

| Хэсэг | Тайлбар |
|-------|---------|
| **Kernel** | Компьютерийн ажиллагааг удирддаг (төхөөрөмж, санах ой, процесс). |
| **Shell** | Хэрэглэгч ба компьютерийн хоорондын харилцааг хангадаг. |
| **Filesystem** | Диск дээрх мэдээллийг зохион байгуулдаг. |

## 4. Kernel-ийн үүрэг

- Үндсэн ажиллагаа эхлэх үед хамгийн түрүүнд ачаалагддаг гол програм.
- Үүрэг:
  - Төхөөрөмж, санах ой, процессуудыг удирдах.
  - Программуудыг хооронд нь сэлгүүлэх (context switching).
- Аналоги: нисэх онгоцны буудлын **диспетчер** шиг.

## 5. Аппликейшнууд

- Аппликейшнууд kernel-ээс **CPU, санах ой, диск** зэрэг нөөц хүсдэг.
- Бүгд kernel-ийн **API (Application Programming Interface)**-ийг дагаж ажиллана.

## 6. Linux нь Open Source

- Уламжлалт софтвэр ихэвчлэн **closed-source** (эх кодыг нь үзэж болохгүй).
- Open Source-ийн зарчим:
  - Эх код руу нэвтрэх эрхтэй.
  - Өөрөө өөрчлөн засварлах эрхтэй.
- Linux-ийн хөгжил энэ философитой зэрэгцэн өсөж ирсэн.

## 7. Тоног төхөөрөмжийн платформ

- Анх 386 процессор дээр ажилласан.
- Одоо: **server, desktop, supercomputer, гар утас, таблет, router** гэх мэт өргөн ашиглагдана.
- Android, олон IoT төхөөрөмж — Linux дээр суурилдаг.

## 8. Shell

- Хэрэглэгч **command, option, argument** оруулдаг программ.
- Төрлүүд:
  - **GUI** — Graphical User Interface
  - **CLI** — Command Line Interface
- CLI-ийн давуу талууд:
  - Command repetition (давталт)
  - Command flexibility (уян хатан)
  - Scripting
  - Remote access (SSH-ээр алсаас удирдах)
  - Resources (бага нөөц)
  - Development

## 9. Bash Shell

- Хамгийн өргөн хэрэглэгддэг shell — **Bash (Bourne Again SHell)**.
- Хэрэглэгчийн оруулсан командыг тайлж, kernel руу үйлдлүүд болгож хувиргадаг.
- Bash-ийн онцлогууд:
  - Built-in commands (дотоод командууд)
  - Binary commands (`/bin`, `/usr/bin` гэх мэт)
  - **Alias** (товчилсон нэр)
  - **Functions**
  - **Scripts**
  - Wildcard matching, I/O redirection, pipes, background processing.

Жишээ:
```bash
sysadmin@localhost:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

## 10. Shell-д хандах

- **GUI**-ээс — Terminal программ нээж.
- **CLI**-ээс — шууд `tty`-руу нэвтрэн.

## 11. Filesystem (файлын систем)

- Лавлахууд (директор) ба файлуудын **шатлаг** (hierarchy) бүтэц.
- Дээд талд **root `/`** лавлах байрладаг.
- Дискний хуваалт (partition) дээр үүсгэгдэж, лавлах, дэд лавлах, файлуудыг зохион байгуулна.

```
/
├── bin
├── boot
├── etc
├── home
├── usr
└── var
```

## Гол хураангуй

- Linux = kernel.
- Үйлдлийн систем = kernel + shell + filesystem.
- Bash бол Linux-ийн стандарт shell.
- CLI нь GUI-ээс илүү хүчирхэг, уян хатан.
