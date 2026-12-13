# SmartTourism-IoT: Simulasi Internet of Things Kawasan Wisata (Cisco Packet Tracer)

<p align="center">
  <a href="https://yeriksinggalen.github.io/karya-inovasi/smart-tourism-iot/"><img alt="Coba Versi Online" src="https://img.shields.io/badge/Coba%20Versi%20Online-Buka%20Simulasi-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  <b>Versi online:</b> <a href="https://yeriksinggalen.github.io/karya-inovasi/smart-tourism-iot/">https://yeriksinggalen.github.io/karya-inovasi/smart-tourism-iot/</a><br>
  <sub>Latihan aturan otomatis di portal Karya Inovasi, dapat dibuka langsung di peramban tanpa instalasi dan tanpa login. Simulasi lengkap tetap dijalankan dengan Cisco Packet Tracer 9.0.</sub>
</p>

Repositori ini berisi simulasi jaringan **Internet of Things (IoT)** untuk sebuah kawasan wisata pintar (*smart tourism*), dibuat dengan **Cisco Packet Tracer 9.0**. Simulasi memperlihatkan bagaimana sensor di lapangan mengirim data ke server, bagaimana server menjalankan aturan otomatis, dan bagaimana pengelola memantau semuanya melalui portal web dan dasbor.

![Portal web kawasan wisata](images/06-portal-beranda.jpg)

Simulasi ini dipakai sebagai contoh spesifik dalam buku *Sistem Informasi Manajemen* (BUKU SIM), subbab 2.12 *Internet of Things dalam Sistem Informasi* dan subbab 7.23 *Internet of Things dan Smart Organization*.

![Topologi di Packet Tracer](images/01-topologi-packet-tracer.jpg)

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `SmartTourism-IoT.pkt` | Berkas simulasi Packet Tracer 9.0 |
| `images/01-topologi-packet-tracer.jpg` | Topologi logis di Packet Tracer |
| `images/02-dasbor-perangkat.jpg` | Dasbor IoT dengan 9 perangkat terdaftar |
| `images/03-aturan-otomatis.jpg` | Halaman *Conditions* berisi 6 aturan otomatis |
| `images/04-arsitektur-berlapis.png` | Arsitektur empat lapisan IoT kawasan wisata |
| `images/05-alur-aturan-otomatis.png` | Alur sensor, kondisi, dan aktuator |
| `images/06-portal-beranda.jpg`, `images/07-portal-tabel.jpg` | Tampilan portal web `portal.smarttourism.local` |
| `web/index.html`, `web/banner.jpg` | Sumber halaman portal yang dipasang di Server Portal Wisata |
| `docs/ALUR-SISTEM.md` | Panduan alur sistem untuk pemula (diagram Mermaid) |

## Skenario

Sebuah kawasan wisata dibagi menjadi tiga zona: **Zona Gerbang** (tiket dan pintu masuk), **Zona Atraksi** (area pengunjung), dan **Zona Taman** (area terbuka). Pengelola ingin:

1. Mengetahui kepadatan pengunjung dan menyalakan lampu penuh saat ada pengunjung, lalu meredupkannya saat sepi agar hemat energi.
2. Menjaga kualitas udara: bila kadar CO2 tinggi, kipas ventilasi dipercepat dan sirene peringatan berbunyi.
3. Mengendalikan pintu masuk: gerbang hanya terbuka bila kartu tiket RFID wisatawan valid.
4. Memantau suhu, kelembapan, dan kamera gerbang dari pusat kendali dan dari tablet petugas.

## Perangkat

| Lapisan | Perangkat (nama di simulasi) | Model Packet Tracer | Koneksi |
|---|---|---|---|
| Perangkat | Sensor Kepadatan | Motion Detector | Wi-Fi |
| Perangkat | Sensor Kualitas Udara (CO2) | Carbon Dioxide Detector | Wi-Fi |
| Perangkat | Sensor Suhu dan Kelembapan | Humiture Monitor | Wi-Fi |
| Perangkat | Pembaca Tiket RFID | RFID Reader | Kabel ke Switch Zona Gerbang |
| Perangkat | Kartu Tiket Wisatawan | RFID Card (Card ID 1001) | Didekatkan ke pembaca |
| Perangkat | Gerbang Pintar | Door | Wi-Fi |
| Perangkat | Lampu Pintar | Light | Wi-Fi |
| Perangkat | Kipas Ventilasi | Fan | Wi-Fi |
| Perangkat | Sirene Peringatan | Siren | Wi-Fi |
| Perangkat | Kamera Gerbang | Webcam | Wi-Fi |
| Jaringan | Router0 (*hostname* R-SmartTourism) | ISR4331 | G0/0/0 ke Switch Inti |
| Jaringan | Switch Inti, Switch Zona Gerbang | 2960-24TT | Kabel |
| Jaringan | AP Pusat Informasi, AP Zona Atraksi, AP Zona Taman | AccessPoint-PT | Kabel ke Switch Inti |
| Pemrosesan | Server IoT Wisata | Server-PT | Kabel ke Switch Inti |
| Aplikasi | Server Portal Wisata (portal web) | Server-PT | Kabel ke Switch Inti |
| Aplikasi | PC Pusat Kendali | PC-PT | Kabel ke Switch Inti |
| Aplikasi | Tablet Petugas | TabletPC-PT | Wi-Fi |

## Rencana alamat IP

| Komponen | Alamat |
|---|---|
| Jaringan kawasan | 192.168.10.0/24 |
| Router (gerbang bawaan) | 192.168.10.1 |
| Server IoT Wisata (statis) | 192.168.10.10 |
| Server Portal Wisata (statis) | 192.168.10.11 |
| *Pool* DHCP | mulai 192.168.10.100, maksimal 100 alamat |
| DNS | `smarttourism.local` → 192.168.10.10 (dasbor IoT), `portal.smarttourism.local` → 192.168.10.11 (portal) |
| SSID Wi-Fi | `SmartTourism-IoT` |

Server IoT Wisata menjalankan layanan DHCP, DNS, dan *IoT Registration Server*. Semua perangkat lain memperoleh alamat dari DHCP.

## Portal web

Dasbor IoT bawaan Packet Tracer tidak dapat diubah tampilannya, sehingga simulasi menambahkan **Server Portal Wisata** dengan layanan HTTP. Halamannya (`web/index.html`) berisi banner, menu navigasi, kartu ringkasan, informasi zona, tabel perangkat dan jaringan, tabel aturan otomatis, serta tautan ke dasbor IoT. Gambar banner harus berformat JPG karena peramban Packet Tracer tidak menampilkan PNG di dalam halaman.

![Tabel perangkat dan aturan](images/07-portal-tabel.jpg)

## Aturan otomatis (IoT Conditions)

| No | Nama aturan | Kondisi (JIKA) | Tindakan (MAKA) |
|---|---|---|---|
| 1 | Kepadatan Tinggi - Lampu Nyala | Sensor Kepadatan *On* = *true* | Lampu Pintar *On* |
| 2 | Kepadatan Normal - Lampu Redup | Sensor Kepadatan *On* = *false* | Lampu Pintar *Dim* |
| 3 | CO2 Tinggi - Ventilasi dan Sirene | Alarm CO2 = *true* | Kipas *High*, Sirene *On* |
| 4 | CO2 Normal - Ventilasi Rendah | Alarm CO2 = *false* | Kipas *Low*, Sirene *Off* |
| 5 | Tiket Valid - Gerbang Terbuka | Card ID = 1001 | Gerbang *Unlock*, status RFID *Valid* |
| 6 | Tiket Tidak Valid - Gerbang Terkunci | Card ID ≠ 1001 | Gerbang *Lock*, status RFID *Invalid* |

![Aturan otomatis](images/03-aturan-otomatis.jpg)

## Cara menjalankan

1. Pasang **Cisco Packet Tracer 9.0** (unduh dari Cisco Networking Academy).
2. Buka `SmartTourism-IoT.pkt`.
3. Klik tombol **Fast Forward Time** beberapa kali agar DHCP dan registrasi perangkat selesai.
4. Klik **PC Pusat Kendali** → *Desktop* → *Web Browser*, buka `http://portal.smarttourism.local`. Portal menampilkan ringkasan kawasan, zona, perangkat, dan aturan otomatis. Bila banner belum tampil, buka sekali lagi `http://portal.smarttourism.local/index.html`.
5. Klik **Buka Dasbor IoT** (atau buka `http://smarttourism.local`), lalu masuk dengan akun simulasi `pengelola` / `wisata2026`. Halaman *Home* menampilkan sembilan perangkat; titik hijau berarti perangkat aktif.
6. Uji skenario:
   - Tahan **Alt** (Windows/Linux) atau **Option** (macOS) lalu klik **Sensor Kepadatan** untuk memicu deteksi pengunjung. Lampu Pintar menyala penuh.
   - Seret **Kartu Tiket Wisatawan** ke **Pembaca Tiket RFID**. Gerbang Pintar terbuka. Ubah Card ID kartu menjadi angka lain untuk melihat gerbang terkunci.
   - Pada dasbor, ubah nilai sensor CO2 atau lihat perubahan status kipas dan sirene.

## Catatan keamanan

- Akun `pengelola` / `wisata2026` dan jaringan Wi-Fi terbuka hanya ada **di dalam simulasi** untuk keperluan pembelajaran. Akun ini bukan kredensial layanan nyata.
- Pada penerapan sebenarnya, gunakan kata sandi yang kuat dan unik, enkripsi Wi-Fi WPA2/WPA3, SSID terpisah untuk perangkat IoT dan untuk pengunjung, segmentasi VLAN, serta pembaruan *firmware* berkala.
- Repositori ini tidak berisi kunci API, token, atau kredensial apa pun.

## Sitasi

Singgalen, Y. A. (2026). *SmartTourism-IoT: Simulasi Internet of Things kawasan wisata dengan Cisco Packet Tracer* [Berkas simulasi]. GitHub. https://github.com/yeriksinggalen/smart-tourism-iot

## Lisensi

MIT. Lihat `LICENSE`.
