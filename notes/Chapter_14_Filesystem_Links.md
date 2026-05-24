# Бүлэг 14 — Файл системийн холбоосууд (Filesystem Links)

> Эх сурвалж: `LPIC1_101_Chapter_14.pdf`

## 1. Танилцуулга

- **Link (холбоос)** нь нэг файлын мэдээллийг **олон нэрээр** хандах боломжийг олгоно.
- Хоёр төрөл:
  - **Soft link** (Symbolic link)
  - **Hard link**

## 2. inode — товч ойлголт

- **inode** = "index node" — файлын мета-мэдээлэл (төрөл, эрх, эзэн, диск дээрх байршил гэх мэт) хадгалдаг.
- Файлын **нэр** нь зөвхөн лавлах дотор inode-той холбогдсон **бичлэг**.
- inode-ыг харах:
  ```bash
  ls -i file.txt
  ```

## 3. Soft link (Symbolic link)

- **Зам** (path) ашиглан өөр файл руу заадаг тусгай файл.
- `ls -l` -ээр харахад **`l`** төрөлтэй харагдана.

```
lrwxrwxrwx 1 root root 20 Feb 28 21:03 /bin/systemd -> /lib/systemd/systemd
```

### Soft link үүсгэх

```bash
ln -s TARGET LINK_NAME
```

```bash
$ ln -s file1.txt file2.txt
$ ls -l file*
-rw-rw-r-- 1 sysadmin sysadmin 0 May 9 02:48 file1.txt
lrwxrwxrwx 1 sysadmin sysadmin 9 May 9 02:49 file2.txt -> file1.txt
```

### Онцлог

- ✅ **Лавлах руу** холбоос үүсгэж болно.
- ✅ **Өөр filesystem** руу заасан байж болно.
- ✅ "Богино зам" (shortcut) шиг ажиллана.
- ❌ Эх файл устгагдвал → **broken link** болно (зүгээр л “suspended”).
- ❌ link count нэмэгдэхгүй (target-ийн).

## 4. Hard link

- Хоёр (эсвэл түүнээс олон) файлын нэр **нэг inode** -г хуваалцана.
- Бараг **бүх талаар адилхан**, зөвхөн нэр нь өөр.

### Hard link үүсгэх

```bash
ln TARGET LINK_NAME
```

```bash
$ ln file1.txt file2.txt        # -s байхгүй!
$ ls -li file*
123456 -rw-rw-r-- 2 sysadmin sysadmin 0 ... file1.txt
123456 -rw-rw-r-- 2 sysadmin sysadmin 0 ... file2.txt
       (ижил inode)  (link count = 2)
```

### Онцлог

- ❌ **Лавлах руу** үүсгэж болохгүй.
- ❌ **Зөвхөн нэг filesystem** дотор.
- ✅ Аль нэг нэрийг устгасан ч **бодит data хэвээр** үлдэнэ — link count 0 болсны дараа л устдаг.

## 5. Soft vs Hard линк — харьцуулалт

| Шинж | Hard link | Soft link |
|------|-----------|-----------|
| inode хуваалцах уу? | ✅ | ❌ |
| Лавлах руу? | ❌ | ✅ |
| Filesystem дамжих уу? | ❌ | ✅ |
| `ls -l` дээр харагдах уу? | энгийн файл шиг | `l...` + ` -> target` |
| Эх файл устгасан тохиолдолд? | data хэвээр (өөр нэрээр хүрнэ) | broken (хог үлдэнэ) |
| `target -ийн link count` -т нөлөөлнө үү? | ✅ нэмнэ | ❌ нэмэхгүй |

## 6. Hard link-ийн давуу тал

- Программ ялгахгүй — энгийн файл шиг ажиллана.
- Нэг л filesystem дотор тул найдвартай.
- Hard linked файлуудыг олоход хялбар (`find -inum`).
- Бүх linked нэр устах хүртэл data устахгүй.

## 7. Soft link-ийн давуу тал

- **Лавлах** руу үүсгэж болно.
- **Өөр filesystem** дамжина.
- `ls -l` -ээр **зорилтот файлыг** шууд харна.
- Configuration management-д өргөн ашиглагддаг (жишээ нь `/etc/alternatives/`).

## 8. Линк хайх / удирдах

```bash
# Тухайн файл руу заасан бүх hard link
find / -inum 123456 2>/dev/null

# Сүүлийн нь устсан соулсан-symlink-уудыг хайх
find . -type l ! -exec test -e {} \; -print

# Symlink устгах (зөвхөн линкийг)
rm symlink_name

# Symlink-ийг дагаж унших
readlink symlink_name
readlink -f symlink_name        # бүхэл замыг шийдвэрлэх
```

## Гол хураангуй

- **Hard link** = ижил inode, өөр нэр (зөвхөн нэг FS, лавлах руу болохгүй).
- **Soft link (symlink)** = өөр inode, зам ашиглан target руу заана (хаашаа ч заах боломжтой, broken болж магадгүй).
- `ln target name` — hard.
- `ln -s target name` — symbolic.
- `ls -l`, `ls -i` — линк ба inode харах.
