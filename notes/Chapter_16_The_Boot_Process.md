# Бүлэг 16 — Системийн ачаалах процесс (The Boot Process)

> Эх сурвалж: `LPIC1_101_Chapter_16_.pdf`

## 1. Танилцуулга

- **Boot** — компьютерийг **унтарсан** төлвөөс **ажиллаж буй ҮС**-руу авчрах процесс.
- 4 үндсэн үе шат:
  1. **Firmware stage** (BIOS/UEFI)
  2. **Bootloader stage** (GRUB/GRUB2)
  3. **Kernel stage**
  4. **Init stage** (systemd / SysV / Upstart)

## 2. Firmware stage (1-р шат)

- Компьютер асаасны дараа хамгийн анхны үе шат.
- PC-ийн firmware = **BIOS** (эсвэл UEFI).
- Эх хавтан дээрх **non-volatile** санах ойд хадгалагддаг (ROM эсвэл flash).
- Үндсэн үүрэг:
  1. **POST** (Power-On Self Test) — hardware ажиллаж байгааг шалгах.
  2. Боломжит hardware-ийг (RAM, диск, USB гэх мэт) тооллох.
  3. Bootable төхөөрөмжөөс **MBR** -ийг (эсвэл UEFI бол EFI partition-ы EFI app-ыг) уншиж ачаалах.

## 3. Bootloader stage (2-р шат)

- **MBR** -т **first stage bootloader** байрлана (хэмжээ: 446 byte).
- First stage bootloader → **second stage bootloader** -ийг ачаална.
- Second stage bootloader → **Linux kernel** -ийг санах ой руу унших, эхлүүлэх.

### Гол bootloader-ууд

| Bootloader | Тайлбар |
|------------|---------|
| **GRUB / GRUB 2** | Хамгийн өргөн хэрэглэгддэг, UEFI дэмждэг |
| **LILO** | Хуучирсан, legacy системд |
| **SILO** | Sun SPARC hardware-д |
| **YABOOT** | PowerPC hardware-д |
| **PXE** | Сүлжээгээр boot хийх (TFTP) |

### PXE — Network boot

- **PXE** (Preboot Execution Environment).
- **TFTP** (Trivial FTP) ашиглан server-ээс bootloader-ыг татна.

## 4. Kernel stage (3-р шат)

- Kernel нь **`/boot`** partition дотор байрладаг (`vmlinuz-...`).
- Үүрэг:
  1. **Hardware driver-уудыг** инициализ хийх.
  2. Танигдсан төхөөрөмжүүдийг ҮС-ийн бусад хэсэг рүү нээх.
  3. **root filesystem** -ийг mount хийх.
  4. Эцэст нь анхны процесс — **PID 1, init**-ийг ажиллуулна.

## 5. init stage (4-р шат)

- ҮС-ийн **анхны процесс** (PID 1).
- Үүрэг:
  - **Boot процессыг үргэлжлүүлэх** (services, login screen, console).
  - Бусад **системийн процессуудыг** ажиллуулах.
  - **Эцэг нь үхсэн** процессуудыг өөртөө **үрчлэх (adopt)**.

### init-ийн төрлүүд

| Систем | Configuration лавлах |
|--------|----------------------|
| **SysV init** (хуучин) | `/etc/init.d/`, `/etc/rc*.d/` |
| **Upstart** | `/etc/init/` |
| **Systemd** (орчин үеийн) | `/etc/systemd/` |

> Systemd ба Upstart хоёул `/sbin/init` -г байрлуулж backward-compatible болгодог.

## 6. initramfs (initial RAM filesystem)

- Linux-ийн **түр зуурын** root filesystem.
- Бодит root FS -г mount хийхэд шаардлагатай driver-ууд агуулна.
- **cpio archive** хэлбэртэй.
- Kernel задлаж RAM disk дээр байрлуулна → дотроос `init` script ажиллана.

```bash
mkinitramfs        # шинээр үүсгэх
update-initramfs   # шинэчлэх (Debian/Ubuntu)
dracut             # Red Hat системд
```

### Яагаад initramfs ашигладаг вэ?

- Real root FS mount хийхэд шаардлагатай driver-уудыг (RAID, LVM, encrypted disk, network FS гэх мэт) **kernel дотор шууд биш**, түр RAM-д ачаалах боломж олгоно.
- Бодит root FS mount хийгдсэний дараа initramfs-ийг **чөлөөлж** болно.

## 7. Kernel-ийн мэдээ — `dmesg`

```bash
dmesg              # kernel-ийн boot үеийн мэдээнүүд
dmesg | less
dmesg | grep -i usb
```

- Boot үеийн log: `/var/log/dmesg` (дараагийн boot үед дарж бичигдэнэ).
- Шинэ төхөөрөмж залгасны дараа `dmesg` гүйлгэж танигдсан эсэхийг шалгана.

## 8. `/var/log/messages` ба `/var/log/syslog`

- Системийн **гол log** файл.
- Distribution-аас хамаарч нэр өөр:
  - Red Hat / CentOS: `/var/log/messages`
  - Debian / Ubuntu: `/var/log/syslog`
- Бичих daemon-ууд:
  - **syslogd** + **klogd** (хуучин)
  - **rsyslogd** (орчин үеийн)
  - **syslog-ng**

## 9. Systemd journal

- **systemd-based** систем дээр **journald** үндсэн log mechanism.
- Тохиргоо: `/etc/systemd/journald.conf`.
- Унших:

```bash
journalctl                       # бүх log
journalctl -b                    # энэ удаагийн boot
journalctl -u nginx.service      # тодорхой service
journalctl -f                    # follow (tail -f мэт)
journalctl --since "1 hour ago"
journalctl -p err                # priority — алдаа л
```

## Гол хураангуй

| Үе шат | Үндсэн ажиллагаа |
|--------|-------------------|
| **Firmware** | POST → MBR/EFI ачаалах |
| **Bootloader** | Kernel-ийг RAM руу ачаалах |
| **Kernel** | Hardware init → root FS mount → init эхлүүлэх |
| **init** | services, login |

| Зорилго | Команд / Файл |
|---------|----------------|
| Kernel мэдээ | `dmesg`, `/var/log/dmesg` |
| Систем log | `/var/log/messages`, `/var/log/syslog` |
| Systemd log | `journalctl` |
