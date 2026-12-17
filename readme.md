# 🛠️ 41 Bit IT Service Desk OS (Rescue Edition)

![License](https://img.shields.io/badge/License-GPLv3-blue.svg)
![Architecture](https://img.shields.io/badge/Arch-x86__64-orange.svg)
![Base](https://img.shields.io/badge/Base-Lubuntu%2022.04%20LTS-purple.svg)
![Kernel](https://img.shields.io/badge/Kernel-6.8%20HWE-green.svg)
![Mode](https://img.shields.io/badge/Execution-Pure%20Live%20USB-red.svg)

> **The Ultimate Plug-and-Play Live USB Rescue & Diagnostic Appliance for IT Helpdesk, Field Technicians, and Network Engineers.**

---

## 📌 Tentang Sistem Operasi

**41 Bit IT Service Desk OS** adalah sistem operasi mandiri (*independent rescue OS*) berbasis Linux yang dirancang khusus untuk memenuhi kebutuhan teknisi IT lapangan dan *Helpdesk Support*. 

Sistem ini beroperasi **100% dari media USB (Live Session)** tanpa perlu instalasi ke harddisk dan tidak mengubah sistem berkas (*filesystem*) bawaan laptop klien. Dilengkapi dengan antarmuka **NOC Pitch-Black Theme**, dashboard diagnostik real-time bergaya Rainmeter, dan senjata lengkap untuk perbaikan sistem Windows, pemulihan data, audit hardware, hingga inspeksi jaringan.

---

## ⚡ Fitur Utama (Key Features)

### 1. 🛡️ Pure Live USB & Non-Destructive
* Berjalan sepenuhnya di dalam **Virtual RAM (OverlayFS)**.
* Menjamin keamanan data harddisk klien: tidak ada data internal yang terhapus atau tertimpa saat pengujian berlangsung.

### 2. 🔐 Lolos UEFI Secure Boot Out-of-the-Box
* Dilengkapi dengan sertifikasi tanda tangan resmi (*Microsoft-signed shim loader*).
* Dapat dinyalakan langsung pada laptop enterprise modern (keluaran 2020–2025) **tanpa perlu mematikan fitur Secure Boot di BIOS**.

### 3. 🖥️ Interactive Draggable Desktop HUD (Rainmeter Style)
Widget pemantau real-time yang menyatu langsung dengan latar belakang desktop (dapat diklik dan digeser bebas menggunakan mouse):
* **Hardware Audit Card:** Membaca Merk, Model, Nomor Seri / Service Tag, CPU Load, RAM Usage, Model Storage/SSD, dan *Battery Health*.
* **Network Monitor Card:** Menampilkan status koneksi, IPv4 Address, Gateway Router, DNS Server, dan Physical MAC Address.
* **Real-Time Latency Graph:** Kurva grafik latensi (Ping) dinamis dengan fitur *Auto-Detect Gateway* serta kolom input untuk mengubah target host/domain secara manual.

### 4. 🚀 Zero Bloatware & Minimalist NOC Look
* Seluruh aplikasi perkantoran, game, dan efek visual yang tidak relevan telah dipangkas habis.
* Menghasilkan efisiensi memori tingkat tinggi (konsumsi RAM idle hanya ~350 MB) dan kecepatan boot yang sangat responsif.

---

## 🧰 Daftar Senjata & Utilitas Bawaan

| Kategori | Alat / Tool | Fungsi Utama di Lapangan |
| :--- | :--- | :--- |
| **Windows Recovery** | `chntpw` | Mereset kata sandi akun Administrator/User Windows yang terkunci secara offline tanpa merusak sistem. |
| | `dislocker` | Membuka dan membaca partisi Windows yang terenkripsi oleh **BitLocker** menggunakan Recovery Key. |
| | `ntfs-3g` / `ntfsfix` | Memperbaiki partisi harddisk Windows yang corrupt atau terkena *dirty-bit* akibat mati mendadak. |
| **Storage & Data Rescue** | `TestDisk` | Memulihkan partisi harddisk yang hilang atau berubah format menjadi `RAW`. |
| | `PhotoRec` | Menyelamatkan dokumen (Word/Excel/PDF), foto, dan arsip data yang terhapus permanen dari storage. |
| | `GSmartControl` | Membaca atribut kesehatan S.M.A.R.T, persentase umur SSD, dan deteksi *bad sector* fisik harddisk. |
| | `GParted` | Manajemen partisi disk modern (Resize, Partition, Format NTFS/EXT4/FAT32). |
| | `DDRescue & GUI` | Kloning data sektor-per-sektor dari harddisk yang sudah mengalami kerusakan fisik parah. |
| **Hardware & Asset Audit** | **Generate IT Audit Report** | Fitur signature satu-klik di desktop untuk mencetak spesifikasi lengkap laptop dan Service Tag ke dalam file teks tiket helpdesk. |
| | `HardInfo` | Profiler perangkat keras visual menyerupai *Device Manager* di Windows. |
| | `inxi` & `dmidecode` | Audit informasi BIOS, motherboard, dan slot RAM secara mendalam. |
| **Network Troubleshooting** | `Wireshark` | Analisis protokol dan lalu lintas paket jaringan (dapat berjalan langsung tanpa hak akses root). |
| | `Wavemon` | Pemantau sinyal Wi-Fi real-time untuk memeriksa kekuatan dBm dan interferensi kanal nirkabel. |
| | `Speedtest-CLI` | Uji kecepatan throughput internet kantor langsung melalui terminal. |
| | `iperf3` | Pengujian kapasitas bandwidth kabel LAN lokal dari titik meja klien ke server. |
| | `Nmap` & `Arp-Scan` | Pemindaian perangkat yang aktif (*Who-is-on-my-LAN*) dan audit port terbuka. |
| **Keamanan & Remote** | `ClamTk / ClamAV` | Pemindai virus offline untuk membersihkan drive Windows yang terinfeksi ransomware/trojan tanpa menyalakan Windows-nya. |
| | `Remmina` | Klien remote desktop multi-protokol (RDP, VNC, SSH). |

---

## 💻 Kebutuhan Sistem Minimum (System Requirements)

* **Processor:** 64-bit Dual-Core x86_64 (Intel Core i3/i5/i7/Celeron atau AMD Ryzen/Athlon).
* **RAM:** Minimal **1 GB** (Direkomendasikan 2 GB atau lebih).
* **Media Penyimpanan:** Flashdisk USB berkapasitas minimal **8 GB** (USB 3.0 sangat direkomendasikan untuk kecepatan maksimal).
* **Display:** Resolusi layar 1024 x 768 atau lebih tinggi.

---

## 📥 Panduan Penulisan ke Flashdisk (How to Flash)

Anda dapat membakar file ISO **41 Bit IT Service Desk OS** ke flashdisk menggunakan salah satu aplikasi berikut:

### Opsi A: Menggunakan Linux Mint / Ubuntu (Paling Direkomendasikan)
1. Colokkan flashdisk Anda ke komputer.
2. Buka aplikasi bawaan: **USB Image Writer** (*Pembuat Diska USB*).
3. Pilih file ISO `41_Bit_IT_Service_Desk_OS.iso`.
4. Pilih drive Flashdisk Anda, lalu klik **Tulis (Write)**.

### Opsi B: Menggunakan Rufus (Pengguna Windows)
1. Colokkan flashdisk dan buka **Rufus**.
2. Pilih file ISO sistem operasi.
3. Skema Partisi: **GPT**
4. Sistem Target: **UEFI (non-CSM)**
5. Klik **Mulai (Start)**. Jika muncul konfirmasi, pilih opsi **Write in DD Image mode**.

### Opsi C: Menggunakan Ventoy (Multi-Boot)
1. Cukup salin file `.iso` langsung ke dalam flashdisk yang telah terpasang **Ventoy**.

---

## 🚀 Cara Penggunaan di Laptop Klien

1. Colokkan Flashdisk ke laptop klien yang bermasalah (dalam keadaan mati).
2. Nyalakan laptop dan langsung tekan tombol **Boot Menu Key** (biasanya `F12`, `Fn+F12`, `F9`, atau `Esc` tergantung merk laptop).
3. Pilih flashdisk Anda pada daftar boot.
4. Sistem akan menampilkan animasi boot splash dan langsung masuk ke desktop:
   * **Sisi Kiri:** Semua ikon alat perbaikan (GParted, TestDisk, Wireshark, dll) siap digunakan.
   * **Sisi Kanan:** Dashboard spesifikasi hardware dan grafik jaringan langsung menyala otomatis.
5. Setelah perbaikan selesai, cukup lakukan *Shutdown*, cabut flashdisk, dan laptop klien siap dikembalikan ke pengguna!

---

## 📜 Lisensi & Catatan Akademis

Proyek ini dikembangkan sebagai karya **Tugas Akhir / Skripsi** di bidang Sistem Operasi dan Infrastruktur Jaringan. Didistribusikan di bawah lisensi terbuka [GNU General Public License v3.0](LICENSE).
