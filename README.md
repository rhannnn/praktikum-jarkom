# Praktikum Jaringan Komputer: VLSM, Routing, OSPF, DNS, HTTP, Firewall, dan SSH

Dokumentasi pengerjaan praktikum di GNS3 dengan router MikroTik CHR (RouterOS v7). Prefix jaringan yang dipakai: **10.134.0.0/23**.

## Daftar Isi

1. [Topologi dan Pemetaan Node](#1-topologi-dan-pemetaan-node)
2. [Bagian A: Perhitungan VLSM](#2-bagian-a-perhitungan-vlsm)
3. [Bagian B: Alamat, DHCP, dan Static Route](#3-bagian-b-alamat-dhcp-dan-static-route)
4. [Bagian C: OSPF dan Akses Internet](#4-bagian-c-ospf-dan-akses-internet)
5. [Bagian D: DNS, HTTP, Firewall, dan SSH pada SRV-Yan](#5-bagian-d-dns-http-firewall-dan-ssh-pada-srv-yan)
6. [Tabel Pengujian](#6-tabel-pengujian)
7. [Catatan dan Troubleshooting](#7-catatan-dan-troubleshooting)

---

## 1. Topologi dan Pemetaan Node

Topologi berbentuk rantai: **R1 - R2 - R3**. Setiap router melayani satu ruang.

| Node | Peran | Terhubung ke |
|---|---|---|
| R1 | Router Ruang Dosen | ether1: LAN Ruang Dosen, ether2: R2, ether3: node NAT (uplink) |
| R2 | Router IF-105 | ether1: LAN IF-105, ether2: R1, ether3: R3 |
| R3 | Router IF-106 | ether1: SW-106, ether2: R2 |
| Kazdel | Host Ruang Dosen | R1 |
| Aegir | Host IF-105 | R2 |
| Lungmen | Host IF-106 | SW-106 |
| SRV-Yan (SRV-106) | Server IF-106, static lease `10.134.1.20` (DNS, HTTP, SSH) | SW-106 |
| SW-106 | Switch LAN IF-106 | R3 ether1 |

---

## 2. Bagian A: Perhitungan VLSM

### Langkah perhitungan

1. **Kebutuhan alamat**: LAN = jumlah client + 1 alamat gateway; link point-to-point = 2 alamat.
2. **Host bit (n) terkecil** yang memenuhi `2^n - 2 >= kebutuhan`, lalu `prefix = 32 - n`.
3. **Urutkan** dari kebutuhan terbesar ke terkecil.
4. Tuliskan network, range host, dan broadcast.
5. Tentukan alamat router dan pool DHCP.

| Segmen | Client | Kebutuhan alamat | n | 2^n - 2 | Prefix | Subnet mask |
|---|---|---|---|---|---|---|
| IF-105 | 100 | 100 + 1 = 101 | 7 | 126 | /25 | 255.255.255.128 |
| Ruang Dosen | 75 | 75 + 1 = 76 | 7 | 126 | /25 | 255.255.255.128 |
| IF-106 | 45 | 45 + 1 = 46 | 6 | 62 | /26 | 255.255.255.192 |
| Link R2 - R3 | - | 2 | 2 | 2 | /30 | 255.255.255.252 |
| Link R1 - R2 | - | 2 | 2 | 2 | /30 | 255.255.255.252 |

Total alamat: 128 + 128 + 64 + 4 + 4 = 328 sehingga tidak muat di /24. Blok dasar yang dipakai adalah `10.134.0.0/23`.

### Tabel alokasi

| Segmen | Prefix | Network | Range Host | Broadcast | Pool DHCP |
|---|---|---|---|---|---|
| IF-105 | /25 | 10.134.0.0 | 10.134.0.1 - 10.134.0.126 | 10.134.0.127 | 10.134.0.10 - 10.134.0.126 |
| Ruang Dosen | /25 | 10.134.0.128 | 10.134.0.129 - 10.134.0.254 | 10.134.0.255 | 10.134.0.138 - 10.134.0.254 |
| IF-106 | /26 | 10.134.1.0 | 10.134.1.1 - 10.134.1.62 | 10.134.1.63 | 10.134.1.21 - 10.134.1.62 |
| Link R2 - R3 | /30 | 10.134.1.64 | 10.134.1.65 - 10.134.1.66 | 10.134.1.67 | - |
| Link R1 - R2 | /30 | 10.134.1.68 | 10.134.1.69 - 10.134.1.70 | 10.134.1.71 | - |

### Alamat interface router

Aturan: LAN memakai host pertama; pada link /30, router bernomor lebih kecil memakai host pertama dan router bernomor lebih besar memakai host kedua.

| Segmen | Router dan interface | Alamat |
|---|---|---|
| IF-105 | R2 ether1 | 10.134.0.1/25 |
| Ruang Dosen | R1 ether1 | 10.134.0.129/25 |
| IF-106 | R3 ether1 | 10.134.1.1/26 |
| Link R2 - R3 | R2 ether3 | 10.134.1.65/30 |
| | R3 ether2 | 10.134.1.66/30 |
| Link R1 - R2 | R1 ether2 | 10.134.1.69/30 |
| | R2 ether2 | 10.134.1.70/30 |

### Alamat tetap (di luar pool DHCP)

| Segmen | Alamat tetap | Pool |
|---|---|---|
| IF-105 | 10.134.0.2 - 10.134.0.9 | 10.134.0.10 - 10.134.0.126 |
| Ruang Dosen | 10.134.0.130 - 10.134.0.137 | 10.134.0.138 - 10.134.0.254 |
| IF-106 | 10.134.1.2 - 10.134.1.20 (termasuk SRV-Yan `.1.20`) | 10.134.1.21 - 10.134.1.62 |

---

## 3. Bagian B: Alamat, DHCP, dan Static Route

### B.1 Alamat interface

```
# R1
/ip address
add address=10.134.0.129/25 interface=ether1 comment="LAN Ruang Dosen"
add address=10.134.1.69/30 interface=ether2 comment="link ke R2"

# R2
/ip address
add address=10.134.0.1/25 interface=ether1 comment="LAN IF-105"
add address=10.134.1.70/30 interface=ether2 comment="link ke R1"
add address=10.134.1.65/30 interface=ether3 comment="link ke R3"

# R3
/ip address
add address=10.134.1.1/26 interface=ether1 comment="LAN IF-106"
add address=10.134.1.66/30 interface=ether2 comment="link ke R2"
```

Verifikasi: `/interface print` (interface yang dipakai harus berflag `R`), `/ip address print`, `/ip route print`. Kalau `ether2` tidak berflag `R`, route connected `10.134.1.68/30` berstatus `DIc` (inactive). Periksa node lawan dan link di GNS3.

### B.2 DHCP server

```
# R1
/ip pool add name=pool-lan ranges=10.134.0.138-10.134.0.254
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.134.0.128/25 gateway=10.134.0.129 comment="LAN Ruang Dosen"

# R2
/ip pool add name=pool-lan ranges=10.134.0.10-10.134.0.126
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.134.0.0/25 gateway=10.134.0.1 comment="LAN IF-105"

# R3
/ip pool add name=pool-lan ranges=10.134.1.21-10.134.1.62
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.134.1.0/26 gateway=10.134.1.1 comment="LAN IF-106"
```

### B.3 Static lease SRV-Yan

MAC diambil dari SRV-Yan dengan `cat /sys/class/net/eth0/address`.

```
# R3
/ip dhcp-server lease add address=10.134.1.20 mac-address=02:42:8b:19:17:00 server=dhcp-lan comment="SRV-Yan"
```

Kalau SRV-Yan sebelumnya sudah mendapat alamat dinamis (misalnya `10.134.1.62`), hapus lease lama di R3 (`/ip dhcp-server lease print`, lalu `remove`), kemudian di SRV-Yan jalankan `ip addr flush dev eth0` dan `udhcpc -i eth0`. Verifikasi dengan `ip -br addr` (harus `10.134.1.20/26`).

### B.4 Static route

```
# R1
/ip route
add dst-address=10.134.0.0/25 gateway=10.134.1.70 comment="IF-105 via R2"
add dst-address=10.134.1.0/26 gateway=10.134.1.70 comment="IF-106 via R2"

# R2
/ip route
add dst-address=10.134.0.128/25 gateway=10.134.1.69 comment="Ruang Dosen via R1"
add dst-address=10.134.1.0/26 gateway=10.134.1.66 comment="IF-106 via R3"

# R3
/ip route
add dst-address=10.134.0.128/25 gateway=10.134.1.65 comment="Ruang Dosen via R2"
add dst-address=10.134.0.0/25 gateway=10.134.1.65 comment="IF-105 via R2"
```

Pembuktian pentingnya **return route**: sebelum R3 punya route balik ke `10.134.0.128/25`, ping dari Kazdel ke `10.134.1.20` gagal (timeout). Permintaan sampai ke SRV-Yan, tetapi balasannya dibuang di R3.

Penjelasan alamat pada route: `dst-address` adalah **network address** subnet tujuan, sedangkan `gateway` adalah alamat router tetangga di link yang terhubung langsung (next hop).

### B.5 Summary route di R1

Perbandingan bit oktet ketiga: IF-105 = `00000000`, IF-106 = `00000001`. Tujuh bit pertama sama, bit kedelapan berbeda, jadi 16 + 7 = 23 bit yang sama. Summary: **10.134.0.0/23**.

```
# R1
/ip route remove [find where comment~"via R2"]
/ip route add dst-address=10.134.0.0/23 gateway=10.134.1.70 comment="IF-105 dan IF-106 via R2 (summary)"
/ip route print
```

Untuk tujuan `10.134.0.130`, R1 memakai **connected route `10.134.0.128/25`**, bukan summary, karena prefix /25 lebih spesifik daripada /23 (longest prefix match). Tidak terjadi routing loop karena paket untuk LAN R1 sendiri tidak pernah dikirim ke R2.

### B.6 Uji longest prefix match dengan blackhole

```
# R1
/ip route add dst-address=10.134.1.20/32 blackhole comment="uji LPM"
```

| Dari Kazdel | Prediksi | Alasan |
|---|---|---|
| `ping 10.134.1.20` | Gagal (timeout) | Route /32 blackhole lebih spesifik dari /23, paket dibuang di R1 |
| `ping 10.134.1.1` | Berhasil | Hanya summary /23 yang cocok |
| `ping 10.134.0.1` | Berhasil | Hanya summary /23 yang cocok |

Hapus setelah pengujian:

```
/ip route remove [find where comment="uji LPM"]
```

### B.7 Kegagalan logis (alamat R3 ether2 dinonaktifkan)

```
# R3
/ip address disable [find where interface=ether2]

# R1 dan R2
/interface print
/ip route print where dst-address~"10.134."

# R3 (setelah pengujian)
/ip address enable [find where interface=ether2]
```

Hasil: interface tetap `R` dan route static di R2 tetap `As`, tetapi ping ke arah R3 gagal karena next hop `10.134.1.66` tidak menjawab ARP. Status interface dan route aktif hanya membuktikan konfigurasi lokal valid, bukan bahwa next hop-nya hidup. Untuk mendeteksinya otomatis, pakai `check-gateway=ping` pada route static.

---

## 4. Bagian C: OSPF dan Akses Internet

### C.1 OSPF

Sebelum OSPF, hapus semua static route (`/ip route remove [find where static]`), karena static (distance 1) mengalahkan OSPF (distance 110).

```
# R1
/routing ospf instance add name=ospf1 version=2 router-id=1.1.1.1
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R2"
add area=backbone interfaces=ether1 passive comment="LAN"

# R2
/routing ospf instance add name=ospf1 version=2 router-id=2.2.2.2
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R1"
add area=backbone interfaces=ether3 type=ptp comment="link ke R3"
add area=backbone interfaces=ether1 passive comment="LAN"

# R3
/routing ospf instance add name=ospf1 version=2 router-id=3.3.3.3
/routing ospf area add name=backbone area-id=0.0.0.0 instance=ospf1
/routing ospf interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R2"
add area=backbone interfaces=ether1 passive comment="LAN"
```

Prediksi: R1 punya 1 neighbor, R2 punya 2, R3 punya 1, semuanya `Full` (link `ptp` tidak memilih DR/BDR). Route yang dipelajari R1 lewat OSPF: `10.134.0.0/25`, `10.134.1.64/30`, dan `10.134.1.0/26`, semuanya via `10.134.1.70`.

Verifikasi:

```
/routing ospf neighbor print
/routing ospf interface print
/ip route print where dst-address~"10.134."
```

Perbandingan dengan static/summary: OSPF membentuk route /25, /26, /30 yang tepat, sedangkan summary /23 juga mencakup alamat yang tidak terpakai. OSPF otomatis (termasuk route balik di R3) dan mencabut route saat neighbor mati (dead interval), sedangkan static tetap `As` walaupun next hop mati.

### C.2 Uplink NAT di R1

Node **NAT** GNS3 disambungkan ke R1 ether3.

```
# R1
/ip dhcp-client
add interface=ether3 disabled=no comment="uplink ke Node NAT"
/ip dhcp-client print
/ip route print where dst-address=0.0.0.0/0

/ip firewall nat
add chain=srcnat out-interface=ether3 action=masquerade comment="NAT internet via ether3"
/tool fetch url="http://google.com" mode=http
```

### C.3 Menyebarkan default route lewat OSPF

Sintaks `redistribute-default=as-type-1` adalah RouterOS v6. Pada **v7** gunakan `originate-default`:

```
# R1
/routing ospf instance set [find name=ospf1] originate-default=if-installed

# R2 dan R3
/ip route print where ospf
/ip route print where dst-address=0.0.0.0/0

# Aegir / SRV-Yan
ping -c 3 8.8.8.8
```

`if-installed` hanya mengiklankan default kalau R1 punya default route aktif dari DHCP client. `always` mengiklankannya tanpa syarat. R2 dan R3 mempelajari `0.0.0.0/0` sebagai route `DAo`.

---

## 5. Bagian D: DNS, HTTP, Firewall, dan SSH pada SRV-Yan

### D.1 Instalasi paket

```
apk update
apk add nginx bind
```

Catatan: `named` hanya menjawab zona lokal (`recursion no`). Kalau SRV-Yan memakai DNS-nya sendiri sebagai resolver, `apk update` gagal dengan `DNS: transient error`. Ganti sementara dengan `echo "nameserver 8.8.8.8" > /etc/resolv.conf` saat instalasi paket.

### D.2 DNS server (named)

Berkas `/root/named.conf`:

```
options {
    directory "/root";
    pid-file "/root/named.pid";
    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    allow-transfer { none; };
    recursion no;
};

zone "netics.org" {
    type master;
    file "/root/db.netics.org";
};
```

Berkas zona `/root/db.netics.org`:

```
$TTL 86400
@ IN SOA ns1.netics.org. admin.netics.org. (
  1          ; serial
  3600       ; refresh
  1800       ; retry
  604800     ; expire
  86400 )    ; minimum
  IN NS ns1.netics.org.
ns1 IN A 10.134.1.20
www IN A 10.134.1.20
```

Periksa dan jalankan (di tmux, split dengan `Ctrl-B` lalu `%`):

```
named-checkconf /root/named.conf
named-checkzone netics.org /root/db.netics.org
tmux
named -c /root/named.conf
```

Uji dari SRV-Yan: `netstat -tuln | grep :53`, lalu `nslookup www.netics.org 127.0.0.1`.

### D.3 HTTP server (nginx)

Berkas `/root/index.html` (ganti nama tim sesuai tim masing-masing):

```html
<!DOCTYPE html>
<html>
<head><title>www.netics.org</title></head>
<body>
  <h1>Selamat datang di www.netics.org</h1>
  <p>Dilayani oleh SRV-Yan (10.134.1.20) - B06</p>
</body>
</html>
```

Buat `/root/nginx.conf` dari prompt shell (jangan ditempel ke dalam editor, karena baris `cat` ikut tertulis dan memicu error `unknown directive "cat"`):

```
cat > /root/nginx.conf << 'EOF'
user root;
worker_processes 1;
pid /root/nginx.pid;
error_log /root/error.log;

events {
    worker_connections 1024;
}

http {
    default_type text/html;
    access_log /root/access.log;

    server {
        listen 80;
        server_name www.netics.org;
        root /root;
        index index.html;
    }
}
EOF
```

Baris `user root;` diperlukan supaya worker nginx boleh membaca `/root`. Tanpa itu, worker berjalan sebagai user biasa dan nginx membalas **403 Forbidden**. Alternatif lebih aman: pindahkan `index.html` ke `/var/www`, ubah `root /var/www;`, lalu `chmod -R a+rX /var/www`.

Uji dan jalankan (di panel tmux lain):

```
nginx -t -c /root/nginx.conf
nginx -c /root/nginx.conf -g "daemon off;"
```

Uji dari Kazdel: `curl http://www.netics.org`.

### D.4 Menyebarkan DNS lewat DHCP

```
# R1, R2, R3
/ip dhcp-server network set [find] dns-server=10.134.1.20
/ip dhcp-server network print
```

Pada Kazdel, Aegir, Lungmen, dan SRV-Yan, perbarui lease lalu periksa DNS:

```
ip addr flush dev eth0
sudo udhcpc -i eth0 -q
cat /etc/resolv.conf
```

Harus berisi `nameserver 10.134.1.20`. Sebelum DNS disebarkan, Kazdel bertanya ke `192.168.122.1` (DNS node NAT) dan mendapat alamat publik `netics.org` (non-authoritative). Setelah DNS disebarkan, jawabannya `10.134.1.20` (authoritative). Pesan `Got recursion not available` dari `nslookup` hanya peringatan, karena `named` memang tidak melayani rekursi.

### D.5 Firewall R3 (melindungi SRV-Yan)

```
# R3
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established,related"
add chain=forward connection-state=invalid action=drop comment="F: invalid"
add chain=forward dst-address=10.134.1.20 protocol=udp dst-port=53 action=accept comment="F: SRV-Yan DNS udp"
add chain=forward dst-address=10.134.1.20 protocol=tcp dst-port=53,80 action=accept comment="F: SRV-Yan DNS tcp, HTTP"
add chain=forward dst-address=10.134.1.20 protocol=icmp action=accept comment="F: SRV-Yan ICMP"
add chain=forward src-address=10.134.0.128/25 dst-address=10.134.1.20 protocol=tcp dst-port=22 action=accept comment="F: SRV-Yan SSH dari Ruang Dosen"
add chain=forward dst-address=10.134.1.20 action=drop log=yes log-prefix="DROP-SRVYAN" comment="F: SRV-Yan lainnya"
```

### D.6 Firewall R2 (membatasi IF-105)

Seluruh traffic IF-105 masuk R2 lewat ether1.

```
# R2
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established,related"
add chain=forward connection-state=invalid action=drop comment="F: invalid"
add chain=forward in-interface=ether1 dst-address=10.134.1.20 protocol=udp dst-port=53 action=accept comment="F: Aegir DNS udp"
add chain=forward in-interface=ether1 dst-address=10.134.1.20 protocol=tcp dst-port=53,80 action=accept comment="F: Aegir DNS tcp, HTTP"
add chain=forward in-interface=ether1 dst-address=10.134.1.20 protocol=icmp action=accept comment="F: Aegir ICMP ke SRV-Yan"
add chain=forward in-interface=ether1 action=drop log=yes log-prefix="DROP-AEGIR" comment="F: Aegir lainnya"
```

Urutan aturan menentukan hasil: `established,related` harus paling atas agar balasan koneksi tidak ikut terbuang, dan `drop` harus paling bawah. Aturan 5 (Ruang Dosen dan IF-106 ke IF-105) terpenuhi karena paket dari sisi itu masuk lewat ether2 atau ether3, sehingga tidak terkena `drop` yang hanya memeriksa ether1.

Aturan `forward` tidak memengaruhi ping Aegir ke gateway-nya sendiri (`10.134.0.1`), karena itu masuk chain `input`.

### D.7 SSH di SRV-Yan

```
# SRV-Yan
apk update
apk add openssh-server

ssh-keygen -A
cp /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub /root/
cat > /root/sshd_config << 'EOF'
Port 22
ListenAddress 0.0.0.0
HostKey /root/ssh_host_rsa_key
HostKey /root/ssh_host_ed25519_key
PidFile /root/sshd.pid
PermitRootLogin yes
PasswordAuthentication yes
EOF

passwd root
/usr/sbin/sshd -D -f /root/sshd_config
```

Jalankan di panel tmux tersendiri. Uji konfigurasi dengan `/usr/sbin/sshd -t -f /root/sshd_config`. Login dari klien memakai `ssh root@10.134.1.20` (tanpa tanda `< >`, karena shell membacanya sebagai pengalihan input).

---

## 6. Tabel Pengujian

### 6.1 Ping dari Kazdel sebelum routing (Bagian B)

| No | Pengujian | Prediksi | Hasil |
|---|---|---|---|
| 1 | `ping -c 3 10.134.1.69` | Berhasil (alamat R1 sendiri) | Berhasil, 0% loss, rtt rata-rata 0,499 ms |
| 2 | `ping -c 3 10.134.1.70` | Gagal (R2 belum punya route balik; saat itu ether2 R1 juga belum running) | Gagal, `Destination Net Unreachable` dari 10.134.0.129 |
| 3 | `ping -c 3 10.134.1.20` | Gagal (tidak ada routing ke IF-106) | Gagal, `Destination Net Unreachable` dari 10.134.0.129 |

### 6.2 Setelah OSPF

| Pengujian | Hasil |
|---|---|
| `ping 10.134.1.20` dari Kazdel | Berhasil, TTL 61 (melewati 3 router) |
| `nslookup www.netics.org` (DNS bawaan) | Alamat publik dari `192.168.122.1` (non-authoritative) |
| `nslookup www.netics.org 10.134.1.20` | `10.134.1.20` (authoritative) |
| `curl www.netics.org` | Awalnya 403 Forbidden (izin `/root`), selesai setelah `user root;` |

### 6.3 Pengujian firewall (isi kolom Hasil sesuai pengamatan)

| No | Dari | Pengujian | Prediksi | Hasil |
|---|---|---|---|---|
| 1 | Aegir | `nslookup www.netics.org` | Berhasil, jawaban `10.134.1.20` | |
| 2 | Aegir | `curl http://www.netics.org` | Berhasil | |
| 3 | Aegir | `ping 10.134.1.20` | Berhasil | |
| 4 | Aegir | `ssh root@10.134.1.20` | Gagal (timeout), dibuang di R2 (`DROP-AEGIR`) | |
| 5 | Aegir | `ping <IP Kazdel>` | Gagal (timeout), dibuang di R2 | |
| 6 | Aegir | `ping 10.134.0.1` | Berhasil (chain `input`, bukan `forward`) | |
| 7 | Kazdel | `ping <IP Aegir>` | Berhasil (masuk R2 lewat ether2, balasan lolos `established,related`) | |
| 8 | Kazdel | `ssh root@10.134.1.20` | Berhasil terhubung (aturan SSH di R3), butuh sshd aktif | |
| 9 | Lungmen | `ssh root@10.134.1.20` | Berhasil terhubung | |

Bukti pendukung: `/log print where message~"DROP"` dan `/ip firewall filter print stats` di R2 dan R3.

Untuk nomor 4, `ssh` tampak diam karena paket SYN dibuang tanpa balasan. Batasi waktunya dengan `ssh -o ConnectTimeout=5 root@10.134.1.20`.

Keterbatasan nomor 9: Lungmen berada di LAN IF-106, satu LAN dengan SRV-Yan lewat SW-106, sehingga paketnya tidak melewati R3 dan tidak tersaring oleh firewall R3. Penyaringan lalu lintas satu LAN harus dipasang di SRV-Yan sendiri atau lewat bridge filter.

---

## 7. Catatan dan Troubleshooting

| Gejala | Penyebab | Perbaikan |
|---|---|---|
| `ether2` tanpa flag `R`, route `DIc` | Link GNS3 putus atau node lawan belum menyala | Start node, periksa/tarik ulang link, `/interface enable` |
| `Destination Net Unreachable` dari gateway sendiri | Route ke subnet tujuan tidak ada atau inactive | Periksa `/ip route print`, pasang route atau OSPF |
| Route static muncul ganda (`As+`) | Perintah `add` dijalankan dua kali | Hapus salah satu dengan `/ip route remove numbers=...` |
| SRV-Yan mendapat `10.134.1.62`, bukan `.1.20` | Static lease belum ada atau MAC tidak cocok | Cek MAC `eth0`, buat ulang lease, flush alamat dan `udhcpc` |
| `apk` gagal `DNS: transient error` | Resolver mengarah ke `named` lokal tanpa rekursi | Ganti sementara ke `nameserver 8.8.8.8` |
| `apk` gagal `breaks: openssh-client-...` | Versi paket terpasang lebih lama dari repositori | `apk add --upgrade openssh-client-common openssh-server` atau `apk upgrade` |
| nginx 403 Forbidden | Worker tidak boleh membaca `/root` | Tambahkan `user root;` atau pindah ke `/var/www` |
| nginx `unknown directive "cat"` | Perintah `cat` ikut tertulis ke dalam berkas | Buat ulang berkas dari prompt shell |
| `ssh <user>@...` error `can't open user` | `<user>` dibaca shell sebagai pengalihan input | Ganti dengan nama user asli, misalnya `root` |
| `Permission denied` padahal kata sandi benar | `PermitRootLogin` bukan `yes` atau akun terkunci | Ubah `sshd_config`, jalankan ulang sshd, atur `passwd` |
| `redistribute-default` ditolak | Sintaks RouterOS v6 | Pakai `originate-default` di v7 |
| `dhcp-client ... disable=no` ditolak | Nama opsi yang benar `disabled` | Tulis `disabled=no` |
