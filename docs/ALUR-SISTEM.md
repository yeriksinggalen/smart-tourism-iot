# Alur Sistem SmartTourism-IoT

Panduan ini menjelaskan cara kerja simulasi untuk pembaca pemula.

## 1. Arsitektur berlapis

```mermaid
flowchart TB
  subgraph APL[Lapisan aplikasi]
    PC[PC Pusat Kendali<br>dasbor web]
    TB[Tablet Petugas]
  end
  subgraph PRO[Lapisan pemrosesan]
    SRV[Server IoT Wisata 192.168.10.10<br>Registration Server, DHCP, DNS, aturan]
  end
  subgraph JAR[Lapisan jaringan]
    R[Router 192.168.10.1] --- SW[Switch Inti]
    SW --- SG[Switch Zona Gerbang]
    SW --- AP1[AP Pusat Informasi]
    SW --- AP2[AP Zona Atraksi]
    SW --- AP3[AP Zona Taman]
  end
  subgraph PER[Lapisan perangkat]
    S1[Sensor Kepadatan]
    S2[Sensor CO2]
    S3[Sensor Suhu dan Kelembapan]
    RF[Pembaca Tiket RFID]
    A1[Lampu Pintar]
    A2[Kipas Ventilasi]
    A3[Sirene]
    A4[Gerbang Pintar]
    CAM[Kamera Gerbang]
  end
  PC --- SW
  SRV --- SW
  TB -.Wi-Fi.- AP1
  RF --- SG
  S1 & S2 & S3 & A1 & A2 & A3 & A4 & CAM -.Wi-Fi.- AP2
```

## 2. Alur registrasi perangkat

```mermaid
sequenceDiagram
  participant D as Perangkat IoT
  participant S as Server IoT Wisata
  participant P as Pengelola (browser)
  D->>S: Minta alamat IP (DHCP)
  S-->>D: 192.168.10.1xx
  D->>S: Daftar ke Registration Server (akun pengelola)
  S-->>D: Terdaftar
  P->>S: Buka smarttourism.local dan login
  S-->>P: Daftar perangkat beserta statusnya
```

## 3. Alur aturan otomatis

```mermaid
flowchart LR
  K[Sensor Kepadatan] -->|On true| L1[Lampu On]
  K -->|On false| L2[Lampu Dim]
  C[Sensor CO2] -->|Alarm true| V1[Kipas High + Sirene On]
  C -->|Alarm false| V2[Kipas Low + Sirene Off]
  T[Pembaca RFID] -->|Card ID 1001| G1[Gerbang Unlock, Valid]
  T -->|Card ID lain| G2[Gerbang Lock, Invalid]
```

## 4. Peran pengguna

| Peran | Akses |
|---|---|
| Pengelola kawasan | Login ke dasbor, memantau status, menambah atau mengubah aturan |
| Petugas lapangan | Memantau dasbor dari tablet |
| Wisatawan | Menempelkan kartu tiket RFID di gerbang |

## 5. Data yang dihasilkan

| Sumber | Data | Kegunaan manajerial |
|---|---|---|
| Sensor Kepadatan | ada atau tidak ada pengunjung | Pengaturan petugas dan energi |
| Sensor CO2 | status alarm kualitas udara | Kesehatan dan keselamatan pengunjung |
| Sensor Suhu dan Kelembapan | suhu, kelembapan | Kenyamanan area atraksi |
| Pembaca RFID | Card ID, status valid | Jumlah kunjungan dan pengendalian akses |
