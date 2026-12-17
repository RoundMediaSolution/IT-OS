# 41 Bit IT Service Desk OS

Tugas Akhir Mata Kuliah Sistem Operasi  
Program Studi Teknik Informatika / Sistem Informasi  
Fakultas Ilmu Komputer  
Universitas Dian Nuswantoro  

---

## 1. Deskripsi Proyek

41 Bit IT Service Desk OS adalah distribusi sistem operasi berbasis Linux yang dirancang khusus sebagai *Live USB Rescue Appliance* untuk kebutuhan teknisi komputer, IT Support, dan administrator sistem. Sistem operasi ini bekerja sepenuhnya di dalam memori utama (RAM) secara *stateless* tanpa melakukan modifikasi atau instalasi permanen pada media penyimpanan internal perangkat target.

Sistem operasi ini dikembangkan untuk menjawab tantangan operasional penanganan insiden perangkat keras, kegagalan sistem operasi utama (khususnya Microsoft Windows), pemulihan data pasca-kerusakan partisi, serta audit kepatuhan perangkat keras dan jaringan secara cepat di lingkungan korporasi maupun institusi pendidikan.

---

## 2. Fitur dan Kemampuan Utama

### A. Penyelamatan dan Pemulihan Sistem Windows
* Reset Kredensial Akun: Mengedit file Security Account Manager (SAM) untuk mereset kata sandi akun lokal Windows secara luring (offline) tanpa instalasi ulang.
* Akses Partisi BitLocker: Membuka dan membaca partisi Windows yang terenkripsi BitLocker menggunakan kunci pemulihan (Recovery Key).
* Perbaikan Sistem Berkas NTFS: Memperbaiki inkonsistensi struktur data, atribut *dirty bit*, dan metadata partisi Windows yang gagal *booting*.

### B. Diagnostik dan Pemantauan Perangkat Keras
* Analisis S.M.A.R.T. Penyimpanan: Memeriksa sisa umur SSD (TBW), keberadaan *bad sector* pada HDD, serta histori suhu perangkat penyimpanan.
* Audit Profil Perangkat Keras: Membaca informasi BIOS/UEFI, tipe motherboard, serial number, service tag pabrikan, dan nomor model prosesor secara akurat.
* Uji Stabilitas Komponen: Memantau utilisasi inti prosesor, pemakaian memori kerja, dan status kapasitas serta degradasi baterai laptop.

### C. Pemulihan Data dan Manajemen Partisi
* Pemulihan Partisi Hilang: Mencari dan merekonstruksi tabel partisi yang korup atau terhapus (*partition table reconstruction*).
* File Carving: Menyelamatkan berkas dokumen dan multimedia yang terhapus secara permanen dari drive yang rusak atau terformat.
* Manajemen Partisi Tingkat Lanjut: Mengubah ukuran, memformat, dan memeriksa integritas sistem berkas multi-platform (NTFS, FAT32, exFAT, EXT4).
* Kloning Sektor Darurat: Menyalin data blok-per-blok dari media penyimpanan yang mengalami kerusakan fisik (*bad sector*) ke media target yang sehat.

### D. Audit Jaringan dan Dukungan Jarak Jauh
* Analisis Paket Data: Fasilitas penangkapan dan inspeksi lalu lintas data jaringan tingkat rendah (*packet sniffing*) tanpa eskalasi hak akses administrator.
* Monitoring Kualitas Wi-Fi: Pemantauan kekuatan sinyal (dBm), rasio *Signal-to-Noise* (SNR), dan deteksi interferensi kanal frekuensi secara langsung.
* Remote Desktop Client: Akses jarak jauh ke server atau stasiun kerja lain melalui protokol RDP, VNC, dan SSH.
* Uji Bandwidth dan Latensi: Diagnostik *throughput* jaringan lokal dan deteksi titik putus rute jaringan secara berkelanjutan.

### E. Pembersih Malware Luring (Offline Antivirus)
* Memindai dan mengeliminasi infeksi berkas jahat (virus, trojan, spyware) pada partisi Windows tanpa memuat sistem operasi target, sehingga malware tidak dapat memblokir proses pembersihan.

---

## 3. Fitur Eksklusif Terintegrasi

### A. Rainmeter-Style Desktop Live HUD
Sistem menyajikan antarmuka pemantau real-time yang terintegrasi langsung pada latar belakang desktop dengan karakteristik:
* Desain minimalis tanpa bingkai jendela (*frameless*) bertema *Dark NOC Mode*.
* Fleksibilitas navigasi: Modul dapat digeser (*drag-and-drop*) secara bebas ke seluruh area layar menggunakan kursor mouse.
* Pemantauan Identitas & Jaringan: Menampilkan serial number perangkat klien, alamat IPv4, Gateway lokal, DNS Server, dan Physical MAC Address secara otomatis.
* Grafik Latensi Interaktif: Mengukur stabilitas koneksi jaringan melalui visualisasi grafik garis *real-time* dengan mekanisme penentuan target IP otomatis ke Gateway lokal serta opsi modifikasi target secara manual.

### B. Generator Laporan Audit Otomatis (One-Click Hardware Audit)
Fasilitas skrip terpadu di desktop yang secara otomatis mengekstrak data identitas mesin, nomor seri pabrikan, spesifikasi prosesor, kapasitas RAM, daftar drive penyimpanan, dan status kapasitas baterai ke dalam format dokumen teks siap cetak untuk lampiran tiket helpdesk.

---

## 4. Spesifikasi Minimum Perangkat Keras

Sistem operasi ini dioptimalkan untuk efisiensi sumber daya tinggi:
* Arsitektur: 64-bit (x86_64)
* Prosesor: Intel Core 2 Duo / AMD Athlon 64 atau yang lebih baru
* Memori Utama (RAM): 1 GB (Rekomendasi: 2 GB untuk simulasi berat)
* Media Boot: Flashdisk USB minimal kapasitas 8 GB (Direkomendasikan USB 3.0)
* Tipe Firmware: Mendukung Legacy BIOS dan UEFI dengan Secure Boot aktif

---

## 5. Tautan Unduhan Citra Sistem (ISO)

Berkas citra resmi sistem operasi dapat diunduh melalui tautan repositori berikut:

Tautan Unduh ISO:  
https://drive.google.com/drive/folders/1E4KlHpReXRtD0f3LRowR2SoXXy4I6sWq?usp=sharing

---

## 6. Petunjuk Penggunaan Media USB

1. Unduh berkas citra ISO melalui tautan yang tersedia.
2. Siapkan media penyimpanan Flashdisk kosong berkapasitas minimal 8 GB.
3. Tulis berkas ISO ke media USB menggunakan utilitas penulisan citra diska:
   * Pada Linux: Gunakan utilitas bawaan seperti USB Image Writer atau perintah berbasis `dd`.
   * Pada Windows: Gunakan perangkat lunak Rufus dengan skema partisi **GPT** dan target sistem **UEFI (non-CSM)**.
4. Hubungkan Flashdisk ke komputer target yang akan diperiksa.
5. Masuk ke Boot Menu perangkat target (umumnya menekan F12, F9, atau Esc saat menyalakan komputer) dan pilih media USB.
6. Sistem operasi akan langsung memuat lingkungan kerja teknisi di dalam memori tanpa menyentuh penyimpanan internal komputer target.

---

## 7. Identitas Akademik

* Mata Kuliah: Sistem Operasi
* Institusi: Fakultas Ilmu Komputer, Universitas Dian Nuswantoro
* Tahun Akademik: 2024
