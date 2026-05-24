# Бүлэг 17 — Bootloader-ууд

> Эх сурвалж: `LPIC1_101_Chapter_17.pdf`

## 1. Танилцуулга

- **Bootloader** — өөр программ (ихэвчлэн kernel) ачаалдаг **жижиг** программ.
- Linux дээр голцуу хэрэглэгддэг:
  - **GRUB** (Grand Unified Bootloader) — Legacy.
  - **GRUB 2** — орчин үеийн.
  - **LILO** (Linux Loader) — хуучин системд л үлдсэн.
- Үндсэн зорилго: **Linux kernel** -ийг санах ой руу ачаалж эхлүүлэх. Дараа нь kernel өөрөө boot процессыг авч явна.

## 2. GRUB Legacy ачаалах үе шатууд

1. **Stage 1** — MBR (Master Boot Record) дотор. Зөвхөн дараах шатыг олж ачаалах хэмжээний код.
2. **Stage 1.5** — MBR-ийн дараах диск дээрх жижиг муж (filesystem driver-уудыг ачаалах).
3. **Stage 2** — `/boot/grub/` -т байх бүрэн логик.
4. Kernel-ийг ачаалаад → `/sbin/init` (эсвэл systemd) -руу шилжүүлнэ.

> Шинэ хувилбар (GRUB 2) гарсны дараа хуучнийг **GRUB Legacy** гэж нэрлэх болсон.

## 3. GRUB Legacy — диск, partition нэрлэлт

- Анхны диск = `hd0`, дараагийн = `hd1`.
- Partition мөн **0 -оос эхэлж дугаарлагдана**.

| Нэр | Утга |
|-----|------|
| `(hd0,0)` | 1-р дискний 1-р partition |
| `(hd1,2)` | 2-р дискний 3-р partition |

## 4. GRUB Legacy — config файл

- `/boot/grub/grub.conf` (зарим дистро дээр `menu.lst`).
- Зөвхөн **root** өөрчилнө.

| Директив | Утга |
|----------|------|
| `default=` | timeout-ын дараа автоматаар ачаалах title |
| `fallback=` | анхны title амжилтгүй болбол ачаалах нөгөө title |
| `timeout=` | хүлээх секунд |
| `splashimage=` | ар талын зураг |
| `hiddenmenu` | menu-ийг далдалж зөвхөн default-ыг харах |
| `title` | title блок эхлэл |
| `root` | `/boot` лавлахыг зааж өгнө (hd-syntax) |
| `kernel` | kernel image + параметр |
| `initrd` | initial RAM disk |
| `password` | GRUB -т нэвтрэхэд шаардах нууц үг |
| `rootnoverify` | Linux биш ҮС-ний bootable partition |
| `chainloader` | өөр bootloader руу шилжих |

## 5. GRUB Legacy menu-тэй харьцах

| Товч | Үйлдэл |
|------|--------|
| `P` | password оруулах |
| `A` | kernel параметр нэмэх |
| `E` | title-ийг засварлах |
| `C` | GRUB command prompt |
| Enter | сонгосон title-ийг ачаалах |

## 6. GRUB 2 — давуу талууд

- **Динамикаар** module-уудыг ачаална.
- **Юникод** дэмжинэ (non-ASCII).
- **LVM, RAID** доторх partition-аас boot хийнэ.
- PC BIOS-гүй архитектурууд (UEFI, ARM ...) дэмжинэ.

## 7. GRUB 2 boot-ийн үе шатууд

1. **`boot.img`** — first stage. MBR эсвэл PBR (Partition Boot Record)-аас уншигдана.
2. **`diskboot.img`** — second stage. 3-р шат руу заана.
3. **`core.img`** — third stage. `/boot/grub/` -ийг ачаална.
4. Kernel + initrd → init.

## 8. GRUB 2 — config файлууд

| Зам | Утга |
|-----|------|
| `/boot/grub2/grub.cfg` (Fedora) | автоматаар үүсдэг — **гараар бичих хэрэггүй** |
| `/boot/grub/grub.cfg` (Ubuntu) | мөн ижил |
| `/etc/default/grub` | **админд зориулсан** үндсэн тохиргоо |
| `/etc/grub.d/` | grub.cfg үүсгэхэд хэрэглэгддэг скриптүүд |
| `/usr/lib/grub` | сангийн файлууд |
| `/sbin/grub2-mkconfig` | grub.cfg -г шинээр үүсгэх |

> `update-grub` (Ubuntu) ≡ `grub2-mkconfig -o /boot/grub2/grub.cfg` (Fedora).

## 9. GRUB 2 — суулгах / шинэчлэх

```bash
# GRUB 2-ийг диск рүү бичих
sudo grub2-install /dev/sda          # Fedora/CentOS
sudo grub-install /dev/sda           # Debian/Ubuntu

# config үүсгэх / шинэчлэх
sudo grub2-mkconfig -o /boot/grub2/grub.cfg     # Fedora
sudo update-grub                                  # Ubuntu
```

## 10. `/etc/default/grub` -ийн чухал тохиргоонууд

```bash
GRUB_DEFAULT=0                       # default entry дугаар (эсвэл "saved")
GRUB_TIMEOUT=5                       # хүлээх секунд
GRUB_DISTRIBUTOR="$(lsb_release -i -s 2>/dev/null || echo Debian)"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
GRUB_DISABLE_RECOVERY="true"
```

Тохиргоог өөрчилсний дараа **`update-grub`** -ийг ажиллуулж config-ыг шинэчилнэ.

## 11. Kernel параметр түр өөрчлөх

GRUB menu дээр:
1. Хүссэн entry дээр курсор тавиад **`e`** дар.
2. `linux ...` мөрд параметр (жишээ нь `single`, `init=/bin/bash`, `nomodeset`) нэмэх.
3. `Ctrl+X` эсвэл `F10` дарж ачаалах.

## Гол хураангуй

| Сэдэв | Мэдэх ёстой |
|-------|-------------|
| Bootloader-ийн төрөл | GRUB, GRUB 2, LILO, PXE |
| GRUB Legacy disk syntax | `hd0,0` |
| GRUB 2 config | `/etc/default/grub` + `/etc/grub.d/` → `grub.cfg` |
| Шинэчлэх команд | `update-grub` / `grub2-mkconfig -o ...` |
| Суулгах команд | `grub-install /dev/sdX` |
| GRUB menu товч | `e`, `c`, `Ctrl+X` |
