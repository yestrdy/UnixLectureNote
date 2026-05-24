# Бүлэг 24 — Пакеж удирдлага (Package Management)

> Эх сурвалж: `LPIC1_101_Chapter_24.pdf`

## 1. Танилцуулга

Хамгийн өргөн хэрэглэгддэг 2 пакеж удирдлагын систем:

| Систем | Үүсгэгч | Distribution |
|--------|----------|---------------|
| **RPM** (Red Hat Package Management) | Red Hat | RHEL, CentOS, Fedora, openSUSE |
| **Debian (.deb)** | Debian | Debian, Ubuntu, Mint |
| **Zypper** | SUSE | SUSE, openSUSE (RPM-ийг ашигладаг) |

Пакеж удирдлагын үүрэг:
- Татах, суулгах, тохируулах, асуумж тавих, шинэчлэх, устгах.
- **Dependency** (хамаарал) -ийг автоматаар шийдэх.

---

## 2. RPM — суурь команд `rpm`

### Файлын нэрлэх дүрэм

```
package_name-version-release.architecture.rpm
```

Жишээ: `bash-4.2.46-31.el7.x86_64.rpm`

| Хэсэг | Утга |
|-------|------|
| `bash` | пакежийн нэр |
| `4.2.46` | хувилбар |
| `31.el7` | release |
| `x86_64` | архитектур |

`.src.rpm` — source файл.
`.rpm` — binary (тодорхой архитектурт зориулан).

## 3. RPM Query (`-q`)

| Option | Үүрэг |
|--------|-------|
| `-q PACKAGE` | суулгасан эсэхийг |
| `-qa` | бүх суулгасан пакеж |
| `-qi PACKAGE` | мэдээлэл |
| `-ql PACKAGE` | дотор нь буй файлууд |
| `-qc PACKAGE` | config файлууд |
| `-qd PACKAGE` | documentation файлууд |
| `-qR PACKAGE` | хамаарлууд |
| `-qf /path/file` | файл аль пакежид багтсан |
| `--scripts` | install/uninstall скриптүүд |
| `-qp FILE.rpm` | **суулгаагүй** rpm файлд асуумж |

```bash
rpm -qi bash
rpm -qip bash-4.2.46-31.el7.src.rpm
rpm -ql bash
rpm -qa | wc -l
```

## 4. RPM intgrity (баталгаа)

- RPM файл нь **хувийн түлхүүрээр гарын үсэг зурагдсан** (signed).
- Public key-ийг суулгана:

```bash
rpm --import /etc/pki/rpm-gpg/*
```

- Шалгах:

```bash
rpm -qpK package.rpm
# OK = баталгаатай, NOT OK = эвдэрсэн
```

## 5. RPM суулгах / устгах / шинэчлэх

| Үйлдэл | Команд |
|--------|--------|
| Суулгах | `rpm -i package.rpm` |
| Шинэчлэх / суулгах | `rpm -U package.rpm` |
| Зөвхөн суулгасан байвал шинэчлэх | `rpm -F package.rpm` |
| Устгах | `rpm -e package` |

> Kernel-ийг **хэзээ ч `-U`-ээр шинэчилж болохгүй** — `-i`-ээр шинээр суулгана.

Hamaarлын алдааны жишээ:
```
error: Failed dependencies:
    libicuuc.so.42 is needed by package
```

## 6. `rpm2cpio` — RPM-ээс файл задлах

```bash
rpm2cpio telnet.rpm | cpio -t        # жагсаах
rpm2cpio telnet.rpm | cpio -idmv     # задлах
```

> Алдсан config файлыг **бүхэл пакежийг дахин суулгахгүйгээр** сэргээхэд тустай.

---

## 7. `yum` — Yellowdog Updater Modified

Давуу тал:
- **Hamaarлуудыг автоматаар шийдвэрлэнэ**.
- **Repository server**-ээс татна.
- Repo-оос асуумж хийнэ.

Тохиргоо:
- `/etc/yum.conf` — гол config.
- `/etc/yum.repos.d/*.repo` — repository файлууд.

### Чухал командууд

```bash
yum search KEYWORD                # хайх
yum provides /usr/lib/libfoo.so   # ямар пакеж энэ файл агуулсан
yum info package                  # мэдээлэл

yum install package               # суулгах
yum -y install pkg1 pkg2          # confirm асуухгүй
yum remove package                # устгах (= erase)
yum update                        # бүгдийг шинэчлэх
yum update package                # тодорхой пакежийг
yum list updates                  # шинэчилж болох пакежүүд

yum grouplist                     # бүлгүүд
yum groupinfo "Office Suite"
yum groupinstall "Office Suite"
```

## 8. `dnf` — Dandified Yum

- `yum`-ийн **дараагийн үе** (Fedora 22+, RHEL 8+).
- API нь сайн баримтжуулагдсан, хамаарлын алдаагүй.

```bash
dnf list --available
dnf list --installed
dnf install cowsay
dnf remove cowsay
dnf update
dnf search keyword
```

---

## 9. Debian Package Management

- Файлын өргөтгөл: **`.deb`**.
- Source: **`.dsc`**.
- Distribution: Debian, Ubuntu, Mint, Pop_OS! гэх мэт.

### Файлын нэрлэх дүрэм

```
package-name_version-release_architecture.deb
```

Жишээ: `joe_3.7-2.3_i386.deb`

### Эхэндээ — repository шинэчлэх

```bash
sudo apt-get update
```

## 10. `dpkg` — суурь команд

| Үйлдэл | Команд |
|--------|--------|
| Суулгах | `dpkg -i package.deb` |
| Устгах (config үлдээх) | `dpkg -r package` |
| Бүрэн устгах | `dpkg -P package` (purge) |
| Жагсаалт | `dpkg -l` |
| Суулгасан эсэх | `dpkg -l package` |
| Файлууд | `dpkg -L package` |
| Файл аль пакежид? | `dpkg -S /path/file` |
| Reconfig | `sudo dpkg-reconfigure package` |

> `dpkg` өөрөө **hamaarлыг шийдвэрлэдэггүй** → `apt-get` ашиглах нь зөв.

## 11. `apt-cache` — мэдээлэл / хайлт

```bash
apt-cache search KEYWORD
apt-cache show package
apt-cache depends package          # хамаарлууд
apt-cache rdepends package         # урвуу хамаарал
```

## 12. `apt-get` / `apt`

```bash
sudo apt-get update                # repo мэдээллийг шинэчлэх
sudo apt-get upgrade               # бүх пакеж шинэчлэх
sudo apt-get dist-upgrade          # хамаарал багц өөрчлөлттэй

sudo apt-get install package
sudo apt-get install pkg1 pkg2
sudo apt-get --only-upgrade install package
sudo apt-get remove package        # config үлдээж устгах
sudo apt-get purge package         # бүрэн устгах
sudo apt-get autoremove            # хэрэггүй болсон хамаарлуудыг
```

> Шинэ нэгдсэн команд **`apt`** (`apt update`, `apt install`) — найрсаг (interactive) хувилбар.

---

## 13. Файлын checksum (Бүрэн бүтэн байдал)

Файлыг татаж авсныхаа дараа **бүрэн бүтэн** байгаа эсэхийг **hash** -аар шалгана.

| Команд | Bit | Алгоритм |
|--------|-----|----------|
| `md5sum` | 128 | MD5 |
| `sha256sum` | 256 | SHA-256 |
| `sha512sum` | 512 | SHA-512 |

```bash
md5sum file.txt > file.md5
md5sum -c file.md5

sha256sum file.iso > file.sha256
sha256sum -c file.sha256

sha512sum file.tar > file.sha512
sha512sum -c file.sha512
```

Гаралт: `OK` ⇒ зөв, `FAILED` ⇒ эвдэрсэн.

> MD5 нь хуучирсан тул **аюулгүйн зорилгод SHA-256/512** -ыг ашиглах хэрэгтэй.

---

## 14. SUSE — `zypper`

- Хөдөлгүүр: **ZYpp / libzypp**.
- Front-end: **`zypper`**.
- RPM ашигладаг боловч `yum` -аас өөр интерфейстэй.

| Үйлдэл | Команд |
|--------|--------|
| Тусламж | `zypper help` |
| Repo шинэчлэх | `zypper ref` |
| Хайх | `zypper se KEYWORD` |
| Repo жагсаах | `zypper lr` |
| Repo нэмэх | `zypper ar -f URL nickname` |
| Суулгах | `zypper in PACKAGE` |
| Устгах | `zypper rm PACKAGE` |
| Шинэчлэх | `zypper update` |
| Шинэчлэгдэх жагсаалт | `zypper list-updates` |

```bash
zypper se gvim
zypper in gvim
```

---

## Гол хураангуй

| Distro гэр бүл | Доод түвшин | Дээд түвшин |
|------------------|--------------|--------------|
| Red Hat / Fedora | `rpm` | `yum`, `dnf` |
| Debian / Ubuntu | `dpkg` | `apt-get`, `apt` |
| openSUSE / SLES | `rpm` | `zypper` |

| Зорилго | Команд |
|---------|--------|
| Багцыг суулгах | `apt install pkg` / `yum install pkg` / `zypper in pkg` |
| Бүгдийг шинэчлэх | `apt update && apt upgrade` / `yum update` / `zypper up` |
| Хайх | `apt search` / `yum search` / `zypper se` |
| Файл аль пакежид? | `dpkg -S` / `rpm -qf` / `yum provides` |
| Pакеж бүрэн устгах | `apt purge` / `yum remove` / `zypper rm` |
| Файлын checksum | `md5sum -c`, `sha256sum -c` |
