# Sistem Informasi Manajemen Car Wash (CleanDrive Car Wash)

Repositori ini merupakan dokumentasi resmi Analisis dan Perancangan Berorientasi Objek (*Object-Oriented Analysis and Design* / OOAD) untuk **Sistem Informasi Manajemen Car Wash (CleanDrive Car Wash)**. Seluruh artefak pemodelan disusun secara sistematis menggunakan standar *Unified Modeling Language* (UML) versi 2.x, mencakup pemodelan kebutuhan fungsional, skenario interaksi, alur aktivitas, interaksi objek, struktur kelas, arsitektur komponen, topologi perangkat keras, hingga rancangan antarmuka pengguna (*Prototype UI/UX*).

Uraian naratif yang lebih rinci mengenai latar belakang studi kasus dan dasar keputusan teknis setiap diagram dapat dibaca pada berkas `deskripsi.md` di dalam repositori ini.

<p align="center">
  <img src="Prototype/prototype-WF-02-cleandrive.png" alt="Pratinjau Antarmuka Pendaftaran Antrean dan Pembaruan Status CleanDrive Car Wash" width="900">
</p>

---

## 1. Identitas Kelompok

Dokumentasi dan pemodelan sistem ini disusun oleh **Kelompok 8**, Program Studi S1 Teknik Informatika (Kelas Informatika A), **Institut Teknologi Garut**:

| No | NIM | Nama Lengkap |
| :-: | :--- | :--- |
| 1 | `2406002` | Muhammad Yusuf Faturahman |
| 2 | `2406005` | Siti Maulida Rahayu |
| 3 | `2406018` | Hilma Putri Andriyani Lestari |
| 4 | `2406033` | Cecep Faisal Ahmad |

---

## 2. Latar Belakang dan Ringkasan Sistem

Pengelolaan operasional usaha pencucian mobil secara konvensional sering menghadapi berbagai kendala administratif, seperti pencatatan antrean kendaraan pada buku manual yang rawan tercecer, perhitungan tarif dan potongan harga pelanggan tetap yang kurang akurat, kesulitan pelanggan dalam mengetahui progres pengerjaan kendaraan tanpa bertanya langsung ke meja layanan, serta lamanya proses rekapitulasi laporan omzet harian maupun bulanan bagi pemilik usaha.

**CleanDrive Car Wash** dirancang sebagai solusi sistem informasi berbasis web yang mengintegrasikan seluruh rangkaian proses bisnis tersebut ke dalam satu basis data terpusat. Melalui sistem ini, pencatatan antrean di lokasi, pengelolaan paket layanan, pengelolaan keanggotaan member, pencatatan transaksi pembayaran, pencetakan bukti bayar menggunakan printer struk thermal 58mm, pembaruan status pengerjaan kendaraan, pemantauan progres cucian secara mandiri oleh pelanggan, serta penyusunan laporan keuangan bagi pemilik usaha dapat berjalan secara terstruktur, konsisten, dan terdokumentasi dengan baik.

---

## 3. Arsitektur Alur Utama Sistem

Diagram alir berikut menggambarkan interaksi utama antara ketiga aktor sistem terhadap server aplikasi, perangkat pencetak struk, dan basis data terpusat:

```mermaid
flowchart LR
    K[Kasir / Admin<br/>Desktop Browser] -->|Pendaftaran Antrean, Transaksi,<br/>Kelola Data Master, Update Status| S[Web & Application Server<br/>Node.js + Export Engine]
    K -->|Cetak Struk Thermal 58mm<br/>USB / ESC-POS| PR[Printer Struk Thermal]
    P[Pelanggan<br/>Mobile Browser] -->|Login & Pemantauan Status<br/>Menggunakan Kode Nota| S
    O[Owner<br/>Desktop Browser] -->|Laporan Omzet & Ekspor<br/>Berkas PDF / Excel| S
    S -->|Koneksi Basis Data<br/>TCP/IP :3306| DB[(Database Server<br/>MySQL)]
```

---

## 4. Aktor dan Aturan Bisnis Sistem

### 4.1 Pembagian Hak Akses Aktor

Sistem membagi wewenang operasional ke dalam tiga peran aktor utama sesuai dengan fungsi nyata di lapangan:

| Aktor | Perangkat Akses | Ruang Lingkup Tanggung Jawab |
| :--- | :--- | :--- |
| **Kasir / Admin** | Desktop Browser dan Printer Struk Thermal | Bertanggung jawab penuh atas operasional harian di lokasi usaha, meliputi pendaftaran antrean kendaraan masuk, pembuatan akun pelanggan reguler secara otomatis, pencatatan transaksi pembayaran dan diskon member, pencetakan serta pencetakan ulang nota thermal 58mm, pengelolaan data master paket layanan dan data member, serta pembaruan status pengerjaan cucian. |
| **Pelanggan** | Mobile Browser (390px) | Bertindak sebagai penerima layanan yang dapat masuk ke sistem dan memantau tahapan pengerjaan kendaraannya secara mandiri dengan memasukkan **Kode Nota** yang tertera pada struk fisik. |
| **Owner** | Desktop Browser | Bertindak sebagai pengawas dan pengambil keputusan usaha yang mengakses laporan transaksi serta total omzet berdasarkan rentang periode tertentu, dan dapat mengekspor laporan keuangan tersebut ke dalam format **PDF** maupun **Excel**. |

### 4.2 Aturan Bisnis Utama

Seluruh diagram dan antarmuka dalam repositori ini mematuhi aturan bisnis berikut secara konsisten:

1. **Pendaftaran Terpusat di Lokasi:** Pendaftaran antrean kendaraan hanya dapat dilakukan oleh **Kasir / Admin** di tempat usaha guna mencegah antrean fiktif. Apabila pelanggan reguler belum memiliki akun, sistem secara otomatis membuatkan akun pelanggan reguler dan menetapkan status cucian awal ke **Menunggu**.
2. **Autentikasi Wajib:** Seluruh aktor diwajibkan melalui proses **Login** beserta **Validasi Data** kredensial sebelum dapat mengakses fitur apa pun di dalam sistem.
3. **Pelacakan Menggunakan Kode Nota:** Pemantauan status pengerjaan kendaraan oleh pelanggan dilakukan sepenuhnya menggunakan input teks **Kode Nota** (sistem secara sengaja tidak menerapkan fitur *Scan QR Code* agar kompatibel dengan struk thermal 58mm standar tanpa ketergantungan pada kamera perangkat).
4. **Urutan Status Pengerjaan Tetap:** Tahapan pengerjaan kendaraan berjalan secara berurutan melalui tiga status baku, yaitu **Menunggu**, **Diproses**, dan **Selesai**.
5. **Penerapan Diskon Member Opsional:** Potongan harga khusus member hanya diterapkan secara opsional pada saat pencatatan transaksi apabila pelanggan terverifikasi memiliki status keanggotaan member aktif.
6. **Pencetakan Nota Fleksibel:** Pencetakan struk pembayaran 58mm dapat dijalankan langsung setelah transaksi tersimpan lunas maupun diakses secara terpisah melalui menu cetak nota untuk kebutuhan cetak ulang.

---

## 5. Kelengkapan Artefak Pemodelan

| No | Artefak Pemodelan | Uraian Cakupan yang Dikerjakan | Format Berkas | Direktori |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Use Case Diagram** | Pemetaan 3 aktor dan 21 use case beserta relasi `«include»` dan `«extend»`. | `.drawio`, `.png` | `Use Case/` |
| 2 | **Skenario Use Case** | 9 tabel skenario utama berformat akademis yang merangkum seluruh 21 use case (alur normal, alternatif, dan skenario akhir). | `.drawio`, `.png`, `.pdf` | `Skenario/` |
| 3 | **Activity Diagram** | 10 diagram aktivitas *swimlane* (`AD-01` s.d. `AD-09` per skenario utama dan `AD-10` alur *end-to-end*). | `.drawio`, `.png`, `.svg` | `Activity/` |
| 4 | **Sequence Diagram** | 9 diagram interaksi objek (`SD-01` s.d. `SD-09`) lengkap dengan *activation bar*, *self-call*, dan bingkai `alt`/`opt`. | `.drawio`, `.png`, `.svg` | `Sequence/` |
| 5 | **Class Diagram** | 10 kelas utama dalam 4 domain, 1 enumerasi (`StatusCucian`), dan 14 relasi UML (*Generalization*, *Composition*, *Aggregation*, *Association*, *Dependency*). | `.drawio`, `.png`, `.svg` | `Class/` |
| 6 | **Component Diagram** | 5 komponen perangkat lunak, 5 *assembly connector* beserta *port*, dan 5 relasi `«dependency»`. | `.drawio`, `.png`, `.svg` | `Component/` |
| 7 | **Deployment Diagram** | 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artefak, dan 5 jalur komunikasi beserta protokol dan *multiplicity*. | `.drawio`, `.png`, `.svg` | `Deployment/` |
| 8 | **Prototype UI/UX** | 7 layar *wireframe mid-fidelity* (`WF-01` s.d. `WF-07`) lengkap dengan dokumentasi state Normal, Kosong, Memuat, dan Galat. | `.drawio`, `.png`, `.svg` | `Prototype/` |
| 9 | **Deskripsi Sistem** | Dokumen naratif lengkap mengenai latar belakang, aturan bisnis, dan penjelasan teknis setiap artefak. | `.md` | `deskripsi.md` |

---

## 6. Pratinjau dan Penjelasan Setiap Artefak

### 6.1 Use Case Diagram

Use Case Diagram memodelkan keseluruhan kebutuhan fungsional sistem dari sudut pandang tiga aktor utama. Sebanyak 21 use case dihubungkan menggunakan relasi `«include»` untuk proses yang wajib dieksekusi (seperti validasi data pada login) dan relasi `«extend»` untuk proses opsional atau percabangan tindakan (seperti penerapan diskon member, cetak nota setelah bayar, operasi CRUD data master, dan ekspor laporan keuangan).

![Use Case Diagram CleanDrive Car Wash](Use%20Case/use-case-cleandrive-carwash.png)

### 6.2 Skenario Use Case (9 Skenario Utama)

Untuk menjaga efektivitas dokumentasi tanpa pengulangan, 21 use case pada Use Case Diagram dirangkum ke dalam 9 skenario utama. Setiap tabel skenario menguraikan identitas use case, aktor, tujuan, deskripsi singkat, pasangan kegiatan aktor dan respon sistem pada *Skenario Normal* serta *Skenario Alternative*, hingga kondisi penutup pada *Skenario Akhir*.

| No | Nama Skenario Utama | Aktor Terkait | Cakupan Kode Use Case |
| :-: | :--- | :--- | :--- |
| 1 | Login | Pelanggan, Kasir / Admin, Owner | `UC-20`, `UC-21` |
| 2 | Input Pendaftaran Antrean | Kasir / Admin | `UC-01` |
| 3 | Catat Transaksi & Pembayaran | Kasir / Admin | `UC-02`, `UC-03`, opsi `UC-04` |
| 4 | Cetak Nota | Kasir / Admin | `UC-04` |
| 5 | Kelola Paket Layanan | Kasir / Admin | `UC-05`, `UC-06`, `UC-07`, `UC-08` |
| 6 | Kelola Data Member | Kasir / Admin | `UC-09`, `UC-10`, `UC-11`, `UC-12` |
| 7 | Update Status Cucian | Kasir / Admin | `UC-13` |
| 8 | Pantau Status Cucian | Pelanggan | `UC-16`, `UC-17`, `UC-18`, `UC-19` |
| 9 | Lihat Laporan Transaksi & Omzet | Owner | `UC-14`, `UC-15` |

<details>
<summary>Tampilkan Pratinjau 9 Tabel Skenario Use Case</summary>

| No | Skenario | Pratinjau |
| :-: | :--- | :--- |
| 01 | Login | ![Skenario 01 Login](Skenario/K8_skenario_01_login_v01.png) |
| 02 | Input Pendaftaran Antrean | ![Skenario 02 Input Pendaftaran Antrean](Skenario/K8_skenario_02_input_pendaftaran_antrean_v01.png) |
| 03 | Catat Transaksi & Pembayaran | ![Skenario 03 Catat Transaksi dan Pembayaran](Skenario/K8_skenario_03_catat_transaksi_pembayaran_v01.png) |
| 04 | Cetak Nota | ![Skenario 04 Cetak Nota](Skenario/K8_skenario_04_cetak_nota_v01.png) |
| 05 | Kelola Paket Layanan | ![Skenario 05 Kelola Paket Layanan](Skenario/K8_skenario_05_kelola_paket_layanan_v01.png) |
| 06 | Kelola Data Member | ![Skenario 06 Kelola Data Member](Skenario/K8_skenario_06_kelola_data_member_v01.png) |
| 07 | Update Status Cucian | ![Skenario 07 Update Status Cucian](Skenario/K8_skenario_07_update_status_cucian_v01.png) |
| 08 | Pantau Status Cucian | ![Skenario 08 Pantau Status Cucian](Skenario/K8_skenario_08_pantau_status_cucian_v01.png) |
| 09 | Lihat Laporan Transaksi & Omzet | ![Skenario 09 Lihat Laporan Transaksi dan Omzet](Skenario/K8_skenario_09_lihat_laporan_transaksi_omzet_v01.png) |

</details>

### 6.3 Activity Diagram (AD-01 sampai AD-10)

Activity Diagram menggambarkan alur kerja proses bisnis secara prosedural menggunakan partisi *swimlane* untuk memisahkan tanggung jawab antara aktor, sistem, dan perangkat pendukung seperti printer thermal atau layanan ekspor. Diagram `AD-10` berikut merangkum satu siklus layanan penuh lintas aktor, sementara `AD-01` hingga `AD-09` merinci setiap skenario secara terpisah.

![Activity Diagram End-to-End CleanDrive Car Wash](Activity/K8_activity_10_alur_end_to_end_v01.png)

<details>
<summary>Tampilkan Pratinjau Activity Diagram AD-01 sampai AD-09</summary>

| Kode | Nama Activity Diagram | Pratinjau |
| :--- | :--- | :--- |
| `AD-01` | Login & Validasi Data | ![AD-01 Login dan Validasi Data](Activity/K8_activity_01_login_v01.png) |
| `AD-02` | Input Pendaftaran Antrean | ![AD-02 Input Pendaftaran Antrean](Activity/K8_activity_02_input_pendaftaran_antrean_v01.png) |
| `AD-03` | Catat Transaksi & Pembayaran | ![AD-03 Catat Transaksi dan Pembayaran](Activity/K8_activity_03_catat_transaksi_pembayaran_v01.png) |
| `AD-04` | Cetak Nota | ![AD-04 Cetak Nota](Activity/K8_activity_04_cetak_nota_v01.png) |
| `AD-05` | Kelola Paket Layanan | ![AD-05 Kelola Paket Layanan](Activity/K8_activity_05_kelola_paket_layanan_v01.png) |
| `AD-06` | Kelola Data Member | ![AD-06 Kelola Data Member](Activity/K8_activity_06_kelola_data_member_v01.png) |
| `AD-07` | Update Status Cucian | ![AD-07 Update Status Cucian](Activity/K8_activity_07_update_status_cucian_v01.png) |
| `AD-08` | Pantau Status Cucian | ![AD-08 Pantau Status Cucian](Activity/K8_activity_08_pantau_status_cucian_v01.png) |
| `AD-09` | Lihat Laporan Transaksi & Omzet | ![AD-09 Lihat Laporan Transaksi dan Omzet](Activity/K8_activity_09_lihat_laporan_transaksi_omzet_v01.png) |

</details>

### 6.4 Sequence Diagram (SD-01 sampai SD-09)

Sequence Diagram memodelkan kronologi pertukaran pesan antar objek sistem berdasarkan pola arsitektur *Boundary-Control-Entity* (BCE). Setiap diagram memisahkan jalur hidup (*lifeline*) aktor, antarmuka pengguna (`<<boundary>>`), pengendali logika bisnis (`<<control>>`), dan entitas data (`<<entity>>`), serta menyertakan *self-call* untuk validasi internal dan bingkai interaksi `alt`/`opt` untuk menangani kondisi percabangan maupun pengecualian.

<details>
<summary>Tampilkan Pratinjau Sequence Diagram SD-01 sampai SD-09</summary>

| Kode | Nama Sequence Diagram | Pratinjau |
| :--- | :--- | :--- |
| `SD-01` | Login & Validasi Data | ![SD-01 Login](Sequence/K8_sequence_01_login_v01.png) |
| `SD-02` | Input Pendaftaran Antrean | ![SD-02 Input Pendaftaran Antrean](Sequence/K8_sequence_02_input_pendaftaran_antrean_v01.png) |
| `SD-03` | Catat Transaksi & Pembayaran | ![SD-03 Catat Transaksi dan Pembayaran](Sequence/K8_sequence_03_catat_transaksi_pembayaran_v01.png) |
| `SD-04` | Cetak Nota | ![SD-04 Cetak Nota](Sequence/K8_sequence_04_cetak_nota_v01.png) |
| `SD-05` | Kelola Paket Layanan | ![SD-05 Kelola Paket Layanan](Sequence/K8_sequence_05_kelola_paket_layanan_v01.png) |
| `SD-06` | Kelola Data Member | ![SD-06 Kelola Data Member](Sequence/K8_sequence_06_kelola_data_member_v01.png) |
| `SD-07` | Update Status Cucian | ![SD-07 Update Status Cucian](Sequence/K8_sequence_07_update_status_cucian_v01.png) |
| `SD-08` | Pantau Status Cucian | ![SD-08 Pantau Status Cucian](Sequence/K8_sequence_08_pantau_status_cucian_v01.png) |
| `SD-09` | Lihat Laporan Transaksi & Omzet | ![SD-09 Lihat Laporan Transaksi dan Omzet](Sequence/K8_sequence_09_lihat_laporan_transaksi_omzet_v01.png) |

</details>

### 6.5 Class Diagram

Class Diagram mendefinisikan struktur statis perangkat lunak yang menjadi landasan perancangan skema basis data dan kelas program. Rancangan ini terdiri atas 10 kelas utama yang dikelompokkan ke dalam empat domain (Domain Pengguna, Domain Pelanggan, Domain Operasional, dan Domain Pelaporan), dilengkapi 1 enumerasi `StatusCucian` (`MENUNGGU`, `DIPROSES`, `SELESAI`) untuk menjaga konsistensi nilai status, serta 14 relasi UML yang menggambarkan pewarisan, komposisi, agregasi, asosiasi, dan ketergantungan antar kelas.

![Class Diagram CleanDrive Car Wash](Class/class-cleandrive-carwash.png)

### 6.6 Component Diagram

Component Diagram memetakan pengelompokan kelas menjadi lima modul perangkat lunak yang bersifat modular dan terpisah tanggung jawabnya, yaitu **Antarmuka CleanDrive**, **Pengelola Autentikasi**, **Pengelola Operasional**, **Pengelola Paket & Member**, dan **Pengelola Laporan**. Komunikasi antar komponen dimodelkan melalui 5 *assembly connector* beserta *port* penyedia layanan dan 5 relasi `«dependency»` untuk memastikan keterikatan antar modul tetap terukur.

![Component Diagram CleanDrive Car Wash](Component/component-cleandrive-carwash.png)

### 6.7 Deployment Diagram

Deployment Diagram menggambarkan pemetaan fisik perangkat keras (*device*), lingkungan eksekusi (*execution environment*), dan artefak perangkat lunak saat sistem diterapkan pada lingkungan operasional. Topologi terdiri atas 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artefak, dan 5 jalur komunikasi. Layanan ekspor laporan PDF/Excel (`:ReportExportService.js`) ditempatkan terintegrasi di dalam `:Web & Application Server` agar infrastruktur tetap efisien untuk skala usaha pencucian mobil.

![Deployment Diagram CleanDrive Car Wash](Deployment/deployment-cleandrive-carwash.png)

### 6.8 Prototype UI/UX (WF-01 sampai WF-07)

Rancangan antarmuka pengguna disusun dalam format *mid-fidelity wireframe* dengan palet warna abu-abu slate dan aksen biru laut guna menonjolkan hierarki informasi dan aksi utama. Layar operasional Kasir / Admin serta laporan Owner dirancang untuk tampilan Desktop Browser, sedangkan layar pemantauan status bagi Pelanggan (`WF-06`) dirancang khusus untuk tampilan Mobile Browser (390px). Setiap layar juga mendokumentasikan empat kondisi antarmuka: Normal, Kosong, Memuat, dan Galat.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Prototype/prototype-WF-03-cleandrive.png" alt="WF-03 Catat Transaksi dan Pratinjau Cetak Nota" width="100%"><br>
      <sub><b>WF-03:</b> Catat Transaksi dan Pratinjau Struk 58mm (Kasir / Admin)</sub>
    </td>
    <td align="center" width="50%">
      <img src="Prototype/prototype-WF-06-cleandrive.png" alt="WF-06 Pantau Status Cucian Mobile" width="100%"><br>
      <sub><b>WF-06:</b> Pantau Status Cucian via Kode Nota (Pelanggan Mobile)</sub>
    </td>
  </tr>
</table>

<details>
<summary>Tampilkan Pratinjau Lengkap 7 Layar Prototype (WF-01 sampai WF-07)</summary>

| Kode | Nama Layar | Aktor | Perangkat | Pratinjau |
| :--- | :--- | :--- | :--- | :--- |
| `WF-01` | Login Sistem | Semua Aktor | Desktop | ![WF-01 Login Sistem](Prototype/prototype-WF-01-cleandrive.png) |
| `WF-02` | Pendaftaran Antrean & Update Status | Kasir / Admin | Desktop | ![WF-02 Pendaftaran Antrean dan Update Status](Prototype/prototype-WF-02-cleandrive.png) |
| `WF-03` | Catat Transaksi & Pratinjau Cetak Nota | Kasir / Admin | Desktop | ![WF-03 Catat Transaksi dan Pratinjau Nota](Prototype/prototype-WF-03-cleandrive.png) |
| `WF-04` | Kelola Paket Layanan | Kasir / Admin | Desktop | ![WF-04 Kelola Paket Layanan](Prototype/prototype-WF-04-cleandrive.png) |
| `WF-05` | Kelola Data Member | Kasir / Admin | Desktop | ![WF-05 Kelola Data Member](Prototype/prototype-WF-05-cleandrive.png) |
| `WF-06` | Pantau Status Cucian | Pelanggan | Mobile (390px) | ![WF-06 Pantau Status Cucian Mobile](Prototype/prototype-WF-06-cleandrive.png) |
| `WF-07` | Laporan Transaksi & Omzet | Owner | Desktop | ![WF-07 Laporan Transaksi dan Omzet](Prototype/prototype-WF-07-cleandrive.png) |

</details>

---

## 7. Struktur Direktori Repositori

```text
.
├── Use Case/        # Use Case Diagram (.drawio, .png)
├── Skenario/        # 9 Skenario Use Case K8_skenario_01 s.d. 09 (.drawio, .png, .pdf)
├── Activity/        # 10 Activity Diagram K8_activity_01 s.d. 10 (.drawio, .png, .svg)
├── Sequence/        # 9 Sequence Diagram K8_sequence_01 s.d. 09 (.drawio, .png, .svg)
├── Class/           # Class Diagram (.drawio, .png, .svg)
├── Component/       # Component Diagram (.drawio, .png, .svg)
├── Deployment/      # Deployment Diagram (.drawio, .png, .svg)
├── Prototype/       # 7 Layar Prototype WF-01 s.d. WF-07 (.drawio, .png, .svg)
├── deskripsi.md     # Penjelasan naratif lengkap latar belakang dan setiap artefak
└── README.md        # Dokumentasi utama repositori dan galeri pratinjau diagram
```

---

## 8. Petunjuk Membuka Berkas Diagram

1. **Melihat pratinjau gambar:** Berkas berformat `.png` dan `.svg` pada masing-masing direktori dapat dibuka dan diperiksa secara langsung melalui antarmuka repositori GitHub.
2. **Menyunting berkas sumber diagram:** Unduh berkas berformat `.drawio`, kemudian buka menggunakan aplikasi desktop **Draw.io** atau layanan web `app.diagrams.net`. Berkas sumber tersedia dalam format satuan per diagram (dengan pola penamaan `K8_[jenis]_[nomor]_[nama]_v01.drawio`) maupun berkas gabungan multi-tab untuk memudahkan peninjauan menyeluruh.