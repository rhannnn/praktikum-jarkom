# Praktikum Jarkom Modul 4: VLSM, Static Route, dan OSPF

Dokumen ini berisi rencana alamat dan konfigurasi akhir (R1–R4 dan host) untuk kompleks laboratorium dengan alokasi **10.134.20.0/24**. Konfigurasi diambil dari hasil `/export` tiap router pada kondisi akhir **Problem D.2**, yaitu semua router terhubung lewat dua backbone dan memakai OSPF.

## 1. Topologi dan pemetaan

| Router | Ruang (ether1) | Host di LAN |
| --- | --- | --- |
| R1 | Ruang Dosen | Lungmen, Laterano |
| R2 | IF-105 | Yan |
| R3 | IF-106 | Kazdel |
| R4 | Ruang Baca | Higashi |

| Port | Fungsi |
| --- | --- |
| ether1 | LAN ruang (alamatnya menjadi default gateway host) |
| ether2 | Link point-to-point ke neighbor pertama |
| ether3 | Link point-to-point ke neighbor kedua |
| ether4 | Backbone A |
| ether5 | Backbone B |

## 2. Pembagian VLSM

Segmen diurutkan dari kebutuhan terbesar ke terkecil, lalu dialokasikan berurutan mulai dari `10.134.20.0`. Rumus prefix: `2^(32-prefix) - 2 >= kebutuhan host`. Broadcast = network + ukuran blok − 1.

| No | Segmen | Kebutuhan | Prefix | Network | Broadcast |
| --- | --- | --- | --- | --- | --- |
| 1 | IF-106 | ±50 | /26 | 10.134.20.0 | 10.134.20.63 |
| 2 | IF-105 | ±40 | /26 | 10.134.20.64 | 10.134.20.127 |
| 3 | Ruang Dosen | ±10 | /28 | 10.134.20.128 | 10.134.20.143 |
| 4 | Backbone A | hingga 6 router | /29 | 10.134.20.144 | 10.134.20.151 |
| 5 | Backbone B | hingga 6 router | /29 | 10.134.20.152 | 10.134.20.159 |
| 6 | Link R1–R2 | 2 | /30 | 10.134.20.160 | 10.134.20.163 |
| 7 | Link R2–R3 | 2 | /30 | 10.134.20.164 | 10.134.20.167 |
| 8 | Link R3–R1 | 2 | /30 | 10.134.20.168 | 10.134.20.171 |
| 9 | Ruang Baca (cadangan) | ±35 | /26 | 10.134.20.192 | 10.134.20.255 |

Ruang Baca dialokasikan terakhir dari sisa ruang (`.172 – .255`). Blok /26 harus dimulai di kelipatan 64, sehingga blok pertama yang valid setelah `.171` adalah `.192`. Alamat `.172 – .191` tidak terpakai karena tidak sejajar.

## 3. Rencana alamat interface

Aturan: ether1 memakai host pertama blok LAN. Pada tiap link /30, host pertama diberikan ke router bernomor lebih kecil. Pada backbone, alamat host mengikuti nomor router (R1 = .145/.153, dan seterusnya).

| Router | ether1 (LAN) | ether2 | ether3 | ether4 (Backbone A) | ether5 (Backbone B) |
| --- | --- | --- | --- | --- | --- |
| R1 | 10.134.20.129/28 | 10.134.20.161/30 | 10.134.20.169/30 | 10.134.20.145/29 | 10.134.20.153/29 |
| R2 | 10.134.20.65/26 | 10.134.20.162/30 | 10.134.20.165/30 | 10.134.20.146/29 | 10.134.20.154/29 |
| R3 | 10.134.20.1/26 | 10.134.20.166/30 | 10.134.20.170/30 | 10.134.20.147/29 | 10.134.20.155/29 |
| R4 | 10.134.20.193/26 | - | - | 10.134.20.148/29 | 10.134.20.156/29 |

## 4. Konfigurasi host

| Host | Alamat | Default gateway |
| --- | --- | --- |
| Lungmen | 10.134.20.130/28 | 10.134.20.129 |
| Laterano | 10.134.20.131/28 | 10.134.20.129 |
| Yan | 10.134.20.70/26 | 10.134.20.65 |
| Kazdel | 10.134.20.10/26 | 10.134.20.1 |
| Higashi | 10.134.20.200/26 | 10.134.20.193 |

```sh
# Lungmen
ip addr add 10.134.20.130/28 dev eth0
ip route add default via 10.134.20.129

# Laterano
ip addr add 10.134.20.131/28 dev eth0
ip route add default via 10.134.20.129

# Yan
ip addr add 10.134.20.70/26 dev eth0
ip route add default via 10.134.20.65

# Kazdel
ip addr add 10.134.20.10/26 dev eth0
ip route add default via 10.134.20.1

# Higashi
ip addr add 10.134.20.200/26 dev eth0
ip route add default via 10.134.20.193
```

## 5. Penjelasan konfigurasi OSPF

Pada kondisi akhir, routing antar ruang memakai **OSPF**, bukan static route. Alasannya: dengan static route, setiap penambahan ruang memaksa semua router lama diubah (jumlah route tumbuh kuadratik, n(n−1)). Dengan OSPF, router baru cukup mengumumkan LAN-nya sendiri.

| Bagian konfigurasi | Fungsi |
| --- | --- |
| `/routing ospf instance` dengan `router-id` unik (1.1.1.1 sampai 4.4.4.4) | Membuat proses OSPF. Router-id dibedakan per router agar tidak bentrok |
| `/routing ospf area` bernama `backbone` | Semua router berada di satu area (area 0) |
| Template `interfaces=ether1 passive` | Mengumumkan jaringan LAN ke router lain **tanpa** mengirim paket OSPF ke host |
| Template `interfaces=ether4,ether5` | Membentuk adjacency antar router lewat Backbone A dan B. Karena ada dua jalur, jika satu backbone putus, trafik pindah ke backbone lainnya |
| Template `interfaces=ether2,ether3 type=ptp` | Untuk link point-to-point. Tipe `ptp` tidak melakukan pemilihan DR/BDR |
| `priority=0` pada backbone R1 | R1 tidak pernah menjadi DR atau BDR di segmen backbone |
| `ether2` dan `ether3` pada R1–R3 `disabled=yes` | Link point-to-point dimatikan sehingga seluruh trafik antar ruang lewat backbone. Alamat link tetap terpasang untuk kebutuhan skenario lain |

### Bukti Problem D.2

Soal D.2 meminta Ruang Baca dapat dijangkau dari seluruh ruang **hanya dengan mengonfigurasi R4**. Konfigurasi R1, R2, dan R3 di bawah tidak memuat satu pun route atau template khusus untuk Ruang Baca. R4 hanya mengumumkan `10.134.20.192/26` lewat OSPF di kedua backbone, dan ketiga router lama mempelajarinya otomatis. Jumlah static route yang ditambahkan manual pada R1–R3 adalah **0**.

## 6. Konfigurasi router

Hasil `/export` yang sudah dirapikan. Header tanggal, `system id`, parameter bawaan (`disable-running-check=no`), dan parameter `network=` (dihitung otomatis dari alamat dan prefix) dihapus.

### R1

```routeros
/system identity
set name=R1

/interface ethernet
set [ find default-name=ether2 ] disabled=yes
set [ find default-name=ether3 ] disabled=yes

/ip address
add address=10.134.20.129/28 interface=ether1 comment="LAN Ruang Dosen"
add address=10.134.20.161/30 interface=ether2 comment="link ke R2"
add address=10.134.20.169/30 interface=ether3 comment="link ke R3"
add address=10.134.20.145/29 interface=ether4 comment="Backbone A"
add address=10.134.20.153/29 interface=ether5 comment="Backbone B"

/routing ospf instance
add name=ospf1 router-id=1.1.1.1

/routing ospf area
add name=backbone instance=ospf1

/routing ospf interface-template
add area=backbone interfaces=ether1 passive comment="LAN Ruang Dosen"
add area=backbone interfaces=ether2,ether3 type=ptp comment="link inter-router"
add area=backbone interfaces=ether4,ether5 priority=0 comment="backbone ganda"
```

### R2

```routeros
/system identity
set name=R2

/interface ethernet
set [ find default-name=ether2 ] disabled=yes
set [ find default-name=ether3 ] disabled=yes

/ip address
add address=10.134.20.65/26 interface=ether1 comment="LAN IF-105"
add address=10.134.20.162/30 interface=ether2 comment="link ke R1"
add address=10.134.20.165/30 interface=ether3 comment="link ke R3"
add address=10.134.20.146/29 interface=ether4 comment="Backbone A"
add address=10.134.20.154/29 interface=ether5 comment="Backbone B"

/routing ospf instance
add name=ospf1 router-id=2.2.2.2

/routing ospf area
add name=backbone instance=ospf1

/routing ospf interface-template
add area=backbone interfaces=ether1 passive comment="LAN IF-105"
add area=backbone interfaces=ether2,ether3 type=ptp comment="link inter-router"
add area=backbone interfaces=ether4,ether5 comment="backbone ganda"
```

### R3

```routeros
/system identity
set name=R3

/interface ethernet
set [ find default-name=ether2 ] disabled=yes
set [ find default-name=ether3 ] disabled=yes

/ip address
add address=10.134.20.1/26 interface=ether1 comment="LAN IF-106"
add address=10.134.20.166/30 interface=ether2 comment="link ke R2"
add address=10.134.20.170/30 interface=ether3 comment="link ke R1"
add address=10.134.20.147/29 interface=ether4 comment="Backbone A"
add address=10.134.20.155/29 interface=ether5 comment="Backbone B"

/routing ospf instance
add name=ospf1 router-id=3.3.3.3

/routing ospf area
add name=backbone instance=ospf1

/routing ospf interface-template
add area=backbone interfaces=ether1 passive comment="LAN IF-106"
add area=backbone interfaces=ether2,ether3 type=ptp comment="link inter-router"
add area=backbone interfaces=ether4,ether5 comment="backbone ganda"
```

### R4 (Ruang Baca)

R4 adalah satu-satunya router yang dikonfigurasi pada D.2.

```routeros
/system identity
set name=R4

/ip address
add address=10.134.20.193/26 interface=ether1 comment="LAN Ruang Baca"
add address=10.134.20.148/29 interface=ether4 comment="Backbone A"
add address=10.134.20.156/29 interface=ether5 comment="Backbone B"

/routing ospf instance
add name=ospf1 router-id=4.4.4.4

/routing ospf area
add name=backbone instance=ospf1

/routing ospf interface-template
add area=backbone interfaces=ether1 passive comment="LAN"
add area=backbone interfaces=ether4,ether5 comment="backbone ganda"
```

## 7. Verifikasi

Jalankan di tiap router:

```routeros
/routing ospf neighbor print
/ip route print
```

- Setiap router harus melihat neighbor di kedua backbone (R1 sampai R4).
- Route jaringan ruang lain muncul dengan flag `DAo` (dynamic, active, OSPF).

Uji konektivitas dari Higashi (Ruang Baca) ke semua ruang:

```sh
ping -c 3 10.134.20.10    # Kazdel (IF-106)
ping -c 3 10.134.20.70    # Yan (IF-105)
ping -c 3 10.134.20.130   # Lungmen (Ruang Dosen)
```

Jalur yang dilewati dapat dilihat dengan `mtr -n -r -c 5 <alamat tujuan>`.
