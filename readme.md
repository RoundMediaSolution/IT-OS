# 🛠️ 41 Bit IT Service Desk OS (Rescue Edition)

[![Platform](https://img.shields.io/badge/Platform-GNU%2FLinux-orange.svg)]()
[![Base](https://img.shields.io/badge/Base-Lubuntu%2022.04%20LTS-blue.svg)]()
[![Desktop](https://img.shields.io/badge/DE-LXQt%20Custom-cyan.svg)]()
[![Kernel](https://img.shields.io/badge/Kernel-Linux%206.8%20HWE-green.svg)]()
[![University](https://img.shields.io/badge/Academic-Universitas%20Dian%20Nuswantoro-blueviolet.svg)]()

> **Sistem Operasi Portabel Berbasis GNU/Linux Khusus Teknisi IT, Helpdesk, dan Network Administrator.**  
> *Dikembangkan sebagai Proyek Akhir Mata Kuliah Sistem Operasi — Universitas Dian Nuswantoro (UDINUS).*

---

## 📌 1. Latar Belakang & Deskripsi Proyek

Dalam ekosistem korporat dan laboratorium komputer, teknisi IT (*Service Desk / Helpdesk*) sering menghadapi masalah kritis seperti sistem operasi Windows klien yang mengalami *Blue Screen* (BSOD), akun lokal yang terkunci/lupa kata sandi, partisi drive *corrupt*, hingga infeksi malware yang melumpuhkan sistem.

**41 Bit IT Service Desk OS** dirancang sebagai **"Plug & Play Rescue Appliance"** berbentuk Live USB mandiri. Sistem ini berjalan sepenuhnya di atas memori virtual (RAM) menggunakan teknologi **OverlayFS**, sehingga **sama sekali tidak menyentuh, mengubah, atau merusak data harddisk internal klien** kecuali diinstruksikan oleh teknisi.

Dilengkapi dengan antarmuka bertema **NOC Cyber-Dark (Rainmeter Style)**, sistem ini secara otomatis mendeteksi informasi perangkat keras, kesehatan baterai, alamat jaringan, serta latensi koneksi secara *real-time* begitu komputer dinyalakan.

---

## 🌟 2. Fitur Utama

### 🖥️ A. Interactive Rainmeter-Style Desktop HUD
Widget pemantau performa yang terintegrasi langsung di desktop tanpa bingkai (*frameless*):
* **Draggable Window:** Dapat diklik dan digeser (*drag-and-drop*) ke posisi mana pun di layar.
* **System Audit Card:** Menampilkan Merk/Model laptop, Serial Number/Service Tag resmi, utilisasi CPU, konsumsi RAM, tipe Storage, dan status persentase baterai secara real-time.
* **Network Monitor Card:** Menampilkan interface aktif, IPv4 Address, Gateway router, DNS server, dan Physical MAC Address.
* **Real-Time Latency Graph:** Grafik visual latensi ICMP (Ping) dengan fitur **Auto-Detect Gateway** serta kolom input kustom (bisa diarahkan ke IP lokal atau domain publik seperti `www.google.com`).

### 📄 B. One-Click IT Hardware Audit Report
* Teknisi cukup mengklik satu tombol di desktop untuk mengekstrak seluruh spesifikasi fisik perangkat klien (CPU, RAM, Serial Number, Storage, Battery Health).
* Laporan otomatis tersimpan dalam format teks terstruktur yang siap dilampirkan ke dalam sistem **Tiket Helpdesk / Inventaris Aset**.

### 🔐 C. Windows Rescue & Account Recovery
* **Reset Password Windows (`chntpw`):** Membuka akun Windows lokal yang terkunci atau lupa kata sandi tanpa instal ulang.
* **BitLocker Unlocker (`dislocker`):** Membaca dan mendekripsi partisi Windows yang terkunci BitLocker menggunakan *Recovery Key*.
* **NTFS File System Repair:** Memperbaiki partisi Windows yang mengalami kerusakan *dirty bit*.

### 💾 D. Penyelamatan Data & Diagnostik Storage
* **S.M.A.R.T SSD/HDD Health (`GSmartControl`):** Mengetahui sisa umur SSD (TBW) dan mendeteksi *bad sector* pada harddisk mekanik.
* **File & Partition Recovery (`TestDisk` & `PhotoRec`):** Memulihkan dokumen, foto, atau partisi yang tidak sengaja terhapus/terformat.
* **Partition Manager (`GParted`):** Utilitas partisi grafis untuk resize, pembagian partisi, dan format storage.
* **Disk Cloning (`DDRescue-GUI`):** Menyelamatkan file dari harddisk fisik yang sudah sekarat secara sektor-per-sektor.

### 🌐 E. Network Auditing & Remote Support
* **Packet Analyzer (`Wireshark`):** Sudah dikonfigurasi dengan izin akses *non-root packet capture*.
* **Wi-Fi Signal Diagnostic (`Wavemon`):** Memantau kekuatan sinyal nirkabel (dBm) dan interferensi kanal di lokasi klien.
* **Throughput & Speed Test:** Dilengkapi dengan `iperf3`, `speedtest-cli`, `mtr`, dan pemindai subnet `arp-scan`.
* **Multi-Protocol Remote Desktop (`Remmina`):** Akses remote support via RDP, VNC, dan SSH.

### 🛡️ F. Offline Malware Cleaning
* **ClamTk / ClamAV Antivirus:** Memindai dan membasmi virus pada partisi Windows saat sistem operasi Windows dalam kondisi mati (*offline scan*), mencegah malware melakukan perlawanan atau menyembunyikan diri.

---

## 💻 3. Spesifikasi Minimum Komputer Target

Karena dibangun di atas kernel yang sangat efisien dan desktop LXQt yang telah dioptimasi, sistem ini sangat ringan:

| Komponen | Spesifikasi Minimum | Rekomendasi |
| :--- | :--- | :--- |
| **Arsitektur CPU** | 64-bit (x86_64) Intel / AMD | Intel Core i3 / AMD Ryzen setara |
| **Kapasitas RAM** | 1 GB | 2 GB atau lebih |
| **Media Boot** | Flashdisk USB 2.0 (8 GB) | Flashdisk USB 3.0 (16 GB+) |
| **Firmware Boot** | BIOS Standar (Legacy) / UEFI | **UEFI dengan Secure Boot ON** |

> 🔒 **Secure Boot Support:** Sistem ini mendukung tanda tangan digital Microsoft (*Signed Kernel & Shim Bootloader*), sehingga **dapat menyala langsung tanpa perlu mematikan Secure Boot pada menu BIOS klien**.

---

## 📥 4. Unduh File ISO

File citra sistem operasi (*ISO Image*) siap pakai dapat diunduh melalui tautan resmi Google Drive berikut:

[![Download ISO](https://img.shields.io/badge/Google%20Drive-Unduh%20ISO%20NETADMIN%20OS-1DA1F2?style=for-the-badge&logo=google-drive&logoColor=white)](https://drive.google.com/drive/folders/1E4KlHpReXRtD0f3LRowR2SoXXy4I6sWq?usp=sharing)

> **Link Alternatif:** [Google Drive Mirror](https://drive.google.com/drive/folders/1E4KlHpReXRtD0f3LRowR2SoXXy4I6sWq?usp=sharing)

---

## 🚀 5. Panduan Penggunaan (Bakar ke Flashdisk)

Sistem operasi ini **TIDAK PERLU DIINSTAL KE LAPTOP**. Cukup jalankan langsung dari Flashdisk (*Live USB*):

### Opsi A: Menggunakan Linux Mint / Ubuntu
1. Colokkan Flashdisk (minimal 8 GB).
2. Buka aplikasi bawaan **USB Image Writer** (Pembuat Bootable USB).
3. Pilih file ISO yang telah diunduh, lalu pilih drive flashdisk Anda.
4. Klik **Tulis (Write)** dan tunggu hingga selesai.

### Opsi B: Menggunakan Windows (Rufus)
1. Buka aplikasi **Rufus**.
2. Pilih drive flashdisk Anda dan masukkan file ISO.
3. Pada **Skema Partisi**, pilih **GPT**.
4. Pada **Sistem Target**, pilih **UEFI (non-CSM)**.
5. Klik **Start**. Jika muncul pop-up konfirmasi, pilih **Write in ISO Image mode** (atau **DD mode**).

### Cara Menjalankan di Laptop Klien:
1. Colokkan flashdisk ke komputer/laptop yang ingin diperiksa.
2. Nyalakan laptop, tekan tombol Boot Menu (misal: `F12` pada ThinkPad/Lenovo, `F8` pada Asus, `F9` pada HP).
3. Pilih Flashdisk Anda pada daftar booting.
4. Sistem akan otomatis memuat desktop, menampilkan wallpaper hitam pekat, menyajikan seluruh ikon alat teknisi di sebelah kiri, dan memunculkan widget **IT Service Desk HUD** di sebelah kanan.

---

## 🎓 6. Informasi Akademis

Proyek ini disusun dan diajukan untuk memenuhi penilaian Tugas Akhir Mata Kuliah:

* **Mata Kuliah:** Sistem Operasi
* **Program Studi:** S1 Teknik Informatika
* **Fakultas:** Fakultas Ilmu Komputer (FIK)
* **Perguruan Tinggi:** **Universitas Dian Nuswantoro (UDINUS)**
* **Tahun Akademik:** 2024 / 2025

---

## ⚖️ Lisensi & Catatan Etika
* Sistem operasi ini didistribusikan di bawah lisensi terbuka **GNU General Public License v3.0 (GPLv3)**.
* Segala utilitas pemulihan (*password reset* dan *data recovery*) ditujukan secara ketat untuk **pemeliharaan sah, penyelamatan data legal, dan tujuan akademis/edukasi**.
