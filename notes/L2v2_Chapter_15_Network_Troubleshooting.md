# L2 Бүлэг 15 — Сүлжээний Алдаа Засварлалт (Network Troubleshooting)

> Эх сурвалж: `L2v2_Chapter_15_Network Troubleshooting.pdf`

## 1. Танилцуулга

Сүлжээний түгээмэл асуудлууд:
- **NIC** (Network Interface Card) системд танигдахгүй байх.
- IP хаяг буруу оноогдсон.
- **Router** -тай харилцаж чадахгүй.
- **DNS** үйлчилгээ хүрэхгүй байх.

Сурах хэрэгслүүд: `netstat`, `ss`, `ip`, `ifconfig`, `ping`, `traceroute`, `tracepath`, `ethtool`, `nslookup`, `host`, `netcat` (`nc`).

---

## 2. `netstat`

> Сүлжээний үйлчилгээний мэдээллийг харна (port, interface, routing table, connection).

```bash
netstat                        # идэвхтэй холболтууд
netstat -l                     # listen-д буй порт
netstat -s                     # протокол тус бүрийн дэлгэрэнгүй
netstat -r                     # routing table (kernel-ийн)
netstat -i                     # interface тус бүрийн статистик
netstat -i -c                  # 1 сек тутамд шинэчлэх
netstat -tulpn                 # бүх listening TCP/UDP, PID-тэй
```

> Орчин үеийн distro-уудад **`ss` -г илүүд үздэг**.

---

## 3. `ss` (socket statistics)

```bash
ss                             # идэвхтэй TCP холболтууд
ss -l                          # зөвхөн listening
ss -t                          # TCP
ss -u                          # UDP
ss -tulpn                      # бүх listening сокет, PID
ss -s                          # хураангуй
ss -tn state established       # filter
```

---

## 4. `ip` ба `ifconfig`

- `ifconfig` хуучирч байгаа (deprecated) → орчин үеийн дистрод **`ip`** ашиглана.
- Хоёулаа: interface-ийн төрөл, IP, MAC, mask, тооллого.

```bash
ip addr                        # бүх interface ба IP
ip a                           # товчлол
ip -s addr                     # статистик
ip link                        # interface-ийн төлөв
ip route                       # routing table
ip neigh                       # ARP cache

# Ажиллагааг өөрчлөх
sudo ip link set eth0 up
sudo ip link set eth0 down

# Хуучин ифконфиг
ifconfig
ifconfig eth0
```

---

## 5. `ping` — холболтыг шалгах

```bash
ping HOST
ping -c 5 192.168.1.2          # 5 пакет илгээж зогсоно
ping -i 0.2 HOST               # 0.2 сек тутамд
ping -s 1500 HOST              # пакетын хэмжээ
ping6 HOST                     # IPv6
```

Гаралтын утгууд:
- `time=` — RTT (round-trip).
- `packet loss` — алдагдсан пакет (хувиар).

---

## 6. `traceroute` ба `tracepath`

### `traceroute`

```bash
traceroute HOST
traceroute6 HOST               # IPv6
```

- Пакет аль router-уудаар явсныг харуулна.
- Сүлжээний асуудлыг **тусгаарлахад** хэрэглэнэ.
- Зарим distro дээр **root** шаардана.

### `tracepath`

```bash
tracepath HOST
```

- `traceroute`-той төстэй, **MTU** -г илрүүлэх боломжтой.
- ICMP + UDP хослуулдаг → ICMP filter хийсэн router-аар дамжихад тустай.
- Root эрх **шаарддаггүй**.

---

## 7. `ethtool` — NIC -ийн тохиргоо ба статистик

```bash
sudo ethtool eth0              # ерөнхий мэдээлэл
sudo ethtool -i eth0           # driver
sudo ethtool -S eth0           # дэлгэрэнгүй статистик
sudo ethtool -s eth0 speed 100 duplex full autoneg off
```

- Hardware-ийн алдааг олох, NIC-ийн **link** -ийг шалгах гол хэрэгсэл.

---

## 8. `ip neigh` — ARP cache

```bash
ip neigh                       # ARP-ийн жагсаалт
ip neigh show dev eth0
arp -a                         # хуучин стиль
```

> ARP — IP хаягийг **MAC** хаяг болгож хөрвүүлдэг.

---

## 9. `ip link` — interface-ийн төлөв

```bash
ip link
ip link show ens3
ip -br link                    # товчилсон формат
sudo ip link set ens3 up
sudo ip link set ens3 down
```

---

## 10. `netcat` (`nc`) — олон зориулалттай хэрэгсэл

- Кросс-платформ (Linux, Mac, Windows).
- Хэрэглээ: data илгээх, прокси, port scan.

```bash
nc -z -v 192.168.1.2 20-35     # 20-35 портыг сканнердах
nc -l 1234                     # 1234 портыг сонсох
nc HOST 80                     # HTTP тестлэх
echo "GET / HTTP/1.0" | nc google.com 80
```

| Option | Утга |
|--------|------|
| `-z` | data илгээхгүй, зөвхөн порт нээлттэй эсэхийг шалгах |
| `-v` | verbose |
| `-l` | listen mode |
| `-u` | UDP |

---

## 11. OSI Model — 7 давхрага

| Давхрага | Нэр | Жишээ протокол |
|----------|-----|------------------|
| 7 | Application | HTTP, SSH, DNS |
| 6 | Presentation | TLS, ASCII |
| 5 | Session | NetBIOS |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP |
| 2 | Data Link | Ethernet, MAC |
| 1 | Physical | utp кабель, оптик |

> Алдаа засварлахад **доороос дээш** (Layer 1 → 7) системтэйгээр шалгах нь зөв.

---

## 12. Layer 1 — Physical

- Hardware холболт, цахилгаан / гэрэл / радио дохио.
- `ip link` -д `NO CARRIER` эсвэл `DOWN` гэж байна уу шалгах:

```bash
ip link show eth0
```

---

## 13. Layer 2 — Data Link

- **MAC** хаягаар төхөөрөмжүүд харилцана.

```bash
ip neigh                       # ижил сегмент дэх MAC-ууд
ethtool eth0                   # NIC статистик
```

---

## 14. Layer 3 — Network (IP)

### Routing table

```bash
ip route show
ip route
# default via 192.168.141.1 dev wlp2s0 ...
```

### Gateway -тай холбоо

```bash
ping -c 4 192.168.0.1
```

### Firewall шалгах

```bash
sudo ufw status                # Ubuntu
sudo systemctl status firewalld  # CentOS/Fedora
sudo iptables -L
```

### Гадагш хүрэх

```bash
tracepath -n -m 4 1.1.1.1
traceroute -n 8.8.8.8
```

### DNS resolution

```bash
nslookup netdevgroup.com
host netdevgroup.com
dig netdevgroup.com
```

### Interface асаах / унтраах

```bash
sudo ifup eth1
sudo ifdown eth1
sudo ip link set eth1 up
sudo ip link set eth1 down
```

### Interface-ийг бүрмөсөн устгах

- **Red Hat**: `/etc/sysconfig/network-scripts/ifcfg-eth1` -г устгах эсвэл өөр газар руу зөөх.
- **Debian/Ubuntu**: `/etc/network/interfaces` файлаас бичилтийг хасах. Орчин үеийн Ubuntu-д **netplan** (`/etc/netplan/*.yaml`).

---

## 15. Layer 4 — Transport (TCP/UDP)

| Протокол | Онцлог |
|----------|--------|
| **TCP** | найдвартай, error recovery, flow control |
| **UDP** | "хамгийн сайн чармайлт" (best effort), найдваргүй ч хурдан |

Шалгах:
```bash
ss -tulpn
nc -zv HOST PORT
telnet HOST PORT
curl -v HOST
```

---

## 16. Layer 5–7 — Session, Presentation, Application

- 1–4 давхрагыг бүгдийг шалгасан хирнээ ажиллахгүй бол:
  - **Програм өөртөө асуудал**.
  - Жишээ: log харах (`journalctl`, `/var/log/...`), config-ийг шалгах.

---

## Системтэй troubleshooting процесс

1. **Layer 1**: `ip link` — карт асаалттай уу?
2. **Layer 2**: `ip neigh`, `ethtool` — MAC түвшинд ярьж байгаа юу?
3. **Layer 3**: `ip addr`, `ip route`, `ping gateway` → `ping 8.8.8.8` → `nslookup site` — IP, маршрут, DNS зөв үү?
4. **Layer 4**: `ss -tulpn`, `nc -zv host port` — холбогдох портууд нээлттэй юу?
5. **Layer 5-7**: программын log, config.

## Гол хураангуй

| Сэдэв | Команд |
|-------|--------|
| Холболт шалгах | `ping`, `ping6` |
| Маршрут | `traceroute`, `tracepath`, `ip route` |
| Сокет | `ss`, `netstat` |
| ARP | `ip neigh`, `arp -a` |
| NIC | `ethtool`, `ip link` |
| Порт сканнер | `nc -zv` |
| DNS | `nslookup`, `host`, `dig` |
| Firewall | `iptables -L`, `ufw status`, `firewall-cmd --list-all` |
