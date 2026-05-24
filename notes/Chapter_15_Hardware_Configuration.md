# Бүлэг 15 — Тоног төхөөрөмжийн тохиргоо (Hardware Configuration)

> Эх сурвалж: `LPIC1_101_Chapter_15.pdf`

## 1. Танилцуулга

- Linux админ хувьд тоног төхөөрөмжийг **харах**, **тохируулах** ур чадвар чухал.
- Алдаа оношлох (debug)-д hardware-ийн ажиллагааг ойлгох нь шаардлагатай.

## 2. Core hardware (зайлшгүй шаардлагатай)

| Хэсэг | Тайлбар |
|-------|---------|
| **CPU** | тооцоолол гүйцэтгэх процессор |
| **RAM** | түр зуурын ажлын санах ой |
| **Firmware** | BIOS/UEFI |
| **Mass storage** | HDD, SSD, NVMe гэх мэт |

## 3. CPU

- Үндсэн төрлүүд:
  - **32-bit (x86)**
  - **64-bit (x86_64 / amd64)**
- Мэдээлэл харах:

```bash
cat /proc/cpuinfo
uname -a
lscpu
```

`lscpu` гаралтад: model, ядрууд (cores), thread, кэш, загвар гэх мэт.

## 4. RAM (Random Access Memory)

- **Түр зуурын** санах ой — програмын ажиллах ажлын зай.
- Хязгаарлалт:
  - **32-bit** ⇒ дээд тал нь **4 GiB**.
  - **64-bit** ⇒ онолын дээд **16 EiB** (бараг хязгааргүй).
- **Swap space** — RAM дүүрсэн үед диск дээр нөөцлөх зай.

```bash
cat /proc/meminfo            # дэлгэрэнгүй
free                          # хураангуй
free -h                       # хүн уншихад тохиромжтой формат
```

## 5. Firmware

- Эх хавтан дээрх анхдагч програм.
- Хувилбарууд:
  - **BIOS** (Basic Input/Output System) — хуучин, MBR ашигладаг.
  - **UEFI** (Unified Extensible Firmware Interface) — орчин үеийн орлуулагч.
- Үүрэг:
  - **POST** (Power-On Self Test) — hardware шалгах.
  - Боломжит төхөөрөмжүүдийг тооллох.
  - Bootloader (MBR/EFI partition) ачаалах.
- Орох товчлуурууд: `F2`, `F12`, `Esc`, `DEL` (machine-аас хамаарна).

## 6. Mass storage төрлүүд

| Нэр | Тайлбар |
|-----|---------|
| **SCSI** | Small Computer System Interface |
| **IDE** | Integrated Drive Electronics (хуучин) |
| **SATA** | Serial Advanced Technology Attachment |
| **USB** | Universal Serial Bus |
| **NVMe** | хурдан SSD-ийн интерфейс (PCIe) |

> S = Serial (SCSI, SATA, USB).

## 7. Plug and Play (Hot-plug ба Cold-plug)

- **Coldplug** — компьютер унтартал нь холбоно (RAM, CPU гэх мэт).
- **Hotplug** — асаалттай үед холбож болно (USB, eSATA гэх мэт).
- Linux нь plug-and-play-ийн хэсгийг **udev** ба **systemd** -ээр удирдана.

## 8. Hardware-ийн нөөцүүд

| Нөөц | Утга |
|------|------|
| **I/O Port** | hardware-тэй харьцах санах ойн хаяг |
| **I/O Memory** | data солилцох санах ойн муж |
| **IRQ** (Interrupt Request) | програм болон CPU-руу илгээх дохио |
| **DMA** (Direct Memory Access) | hardware шууд RAM руу хандах |

## 9. Bus ба Bridge

- **Internal bus** — компьютер дотор.
- **External bus** — гадаад төхөөрөмжтэй холбох.
- **Bridge** — bus-уудыг хооронд нь холбоно.

## 10. `/proc` ба `/sys` — мэдээллийн виртуал FS

- `/proc` — кернел, процессын талаарх мэдээлэл.
- `/sys` — sysfs (kernel object-ууд, sysfs interface).

## 11. Hardware жагсаах командууд

```bash
lspci                # PCI bus дээрх төхөөрөмжүүд
lspci -v             # дэлгэрэнгүй
lsusb                # USB төхөөрөмжүүд
lsusb -v -d 0624:0249  # тодорхой нэг
usb-devices          # USB-н дэлгэрэнгүй
lsblk                # block (disk) төхөөрөмж
lscpu                # CPU
lshw                 # бүх hardware (root шаарддаг)
dmidecode            # эх хавтан/BIOS-ийн мэдээлэл
```

## 12. Hardware subsystem-ууд

| Нэр | Үүрэг |
|------|-------|
| **udev** | `/dev` лавлахыг динамикаар удирдах |
| **sysfs** | `/sys` -ийн in-memory FS, kernel-ийн төлөв |
| **procfs** | `/proc` — процесс ба system-ийн мэдээлэл |
| **hald** | (HAL daemon) — хуучирсан, орлуулагдсан |
| **D-Bus** | процессуудын хооронд харилцах software bus (IPC) |

## 13. Kernel module

- **Kernel module** — kernel-д төхөөрөмжтэй харилцах драйвер.
- Жагсаах:
  ```bash
  lsmod
  ```
  Гаралт: `Module | Size | Used by`.

- Дэлгэрэнгүй:
  ```bash
  modinfo MODULE_NAME
  ```

## 14. Module ачаалах / буулгах — `modprobe`

```bash
sudo modprobe MODULE_NAME             # ачаалах
sudo modprobe -r MODULE_NAME          # буулгах
sudo modprobe MODULE_NAME param=val   # параметртэй
```

Боломжит сонголтууд:
| Параметр | Утга |
|----------|------|
| `modprobe -r` | rmmod-той ижил, хамаарлыг хамт |
| `modprobe -v` | verbose |

`/etc/modprobe.d/` лавлахад config файл байрлуулж module-уудын тохиргоог байнгын болгож болно.

## Гол хураангуй

| Зорилго | Команд |
|---------|--------|
| CPU | `lscpu`, `cat /proc/cpuinfo` |
| RAM | `free -h`, `cat /proc/meminfo` |
| PCI | `lspci -v` |
| USB | `lsusb -v` |
| Block dev | `lsblk` |
| Бүгд | `lshw`, `dmidecode` |
| Kernel modul | `lsmod`, `modinfo`, `modprobe` |
| Plug-and-play | `udev`, `systemd-udevd` |
