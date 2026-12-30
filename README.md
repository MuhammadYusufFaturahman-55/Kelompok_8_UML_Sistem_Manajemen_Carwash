# Sistem Informasi Manajemen Car Wash (CleanDrive Car Wash)

Repositori ini memuat dokumentasi resmi Analisis dan Perancangan Berorientasi Objek (*Object-Oriented Analysis and Design* / OOAD) untuk **Sistem Informasi Manajemen Car Wash (CleanDrive Car Wash)**. Seluruh artefak pemodelan disusun secara sistematis mengacu pada standar *Unified Modeling Language* (UML) versi 2.x, mencakup pemodelan kebutuhan fungsional, skenario interaksi pengguna, alur aktivitas bisnis, urutan pertukaran pesan antar objek, struktur kelas statis, arsitektur komponen perangkat lunak, topologi penerapan fisik, hingga rancangan antarmuka pengguna (*Prototype UI/UX*).

Uraian naratif mendalam mengenai dasar perancangan, latar belakang studi kasus, dan justifikasi teknis setiap diagram didokumentasikan secara terpisah pada berkas `00_Deskripsi/deskripsi.md` di dalam repositori ini.

<p align="center">
  <img src="08_Prototype/prototype-WF-02-cleandrive.png" alt="Pratinjau Antarmuka Pendaftaran Antrean dan Pembaruan Status CleanDrive Car Wash" width="900">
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

## 2. Latar Belakang, Permasalahan, dan Tujuan Perancangan

### 2.1 Latar Belakang dan Permasalahan

Operasional harian usaha pencucian mobil melibatkan rangkaian aktivitas yang saling berkaitan erat, mulai dari penerimaan kendaraan pelanggan di lokasi, pencatatan nomor antrean, pemilihan paket layanan pencucian, perhitungan biaya dan potongan harga bagi pelanggan tetap (member), pencetakan bukti pembayaran fisik, pembaruan tahapan pengerjaan kendaraan, hingga penyusunan rekapitulasi omzet harian maupun bulanan bagi pemilik usaha.

Pada pengelolaan konvensional yang masih mengandalkan pencatatan manual di buku antrean atau nota kertas terpisah, sering muncul berbagai permasalahan operasional, antara lain:

1. **Ketidaktertiban Pencatatan Antrean:** Data kendaraan yang masuk rawan tercecer atau tertukar urutan pengerjaannya ketika jumlah pelanggan meningkat.
2. **Risiko Kesalahan Perhitungan Transaksi:** Perhitungan manual terhadap tarif paket layanan dan potongan diskon member aktif berpotensi menimbulkan selisih nominal pembayaran.
3. **Kurangnya Transparansi Progres Cucian:** Pelanggan harus bertanya secara berulang ke meja kasir untuk memastikan apakah kendaraannya masih menunggu, sedang dicuci, atau sudah selesai.
4. **Lambatnya Rekapitulasi Keuangan:** Pemilik usaha memerlukan waktu lama untuk mengumpulkan dan menjumlahkan nota fisik guna mengetahui total transaksi serta omzet pada periode tertentu.

### 2.2 Tujuan Perancangan Sistem

Perancangan **CleanDrive Car Wash** bertujuan untuk menyediakan cetak biru sistem informasi berbasis web yang terintegrasi dalam satu basis data terpusat. Melalui rancangan ini, seluruh proses pencatatan antrean di lokasi, pengelolaan data master paket dan member, pencatatan transaksi beserta cetak struk thermal 58mm, pembaruan status pengerjaan secara berurutan, pemantauan progres cucian secara mandiri oleh pelanggan menggunakan Kode Nota, serta pelaporan omzet yang dapat diekspor ke format PDF dan Excel oleh pemilik usaha dapat dijalankan secara terstruktur, akurat, dan mudah diaudit.

---

## 3. Arsitektur Alur Utama Sistem

Secara konseptual, interaksi lintas aktor terhadap komponen server, perangkat cetak, dan basis data pada sistem CleanDrive Car Wash digambarkan melalui alur berikut:

```text
+----------------------------------+
|         Kasir / Admin            |
|        (Desktop Browser)         |
+----------------+-----------------+
                 |
                 |  1. Pendaftaran Antrean, Transaksi,
                 |     Kelola Paket/Member, Update Status (HTTPS / REST)
                 v
+----------------+-----------------+      USB / ESC-POS      +-------------------------+
|    Web & Application Server      +------------------------>|  Printer Struk Thermal  |
|   (Node.js + Export Engine)      |    Cetak Struk 58mm     |        (58mm)           |
+----+------------------------+----+                         +-------------------------+
     ^                        |
     | 2. Login & Pantau      | 4. Baca / Tulis Data Operasional
     |    Status (Kode Nota)  |    (TCP/IP :3306)
     |                        v
+----+------------------+  +--+------------------------+
|       Pelanggan       |  |      Database Server      |
|   (Mobile Browser)    |  |         (MySQL)           |
+-----------------------+  +---------------------------+
     ^
     | 3. Laporan Omzet & Ekspor PDF / Excel (HTTPS / REST)
+----+------------------+
|         Owner         |
|   (Desktop Browser)   |
+-----------------------+
```

---

## 4. Aktor dan Aturan Bisnis Sistem

### 4.1 Pembagian Hak Akses Aktor

Sistem membagi wewenang operasional ke dalam tiga peran aktor utama sesuai dengan struktur tanggung jawab nyata di lapangan:

| Aktor | Perangkat Akses | Ruang Lingkup Tanggung Jawab |
| :--- | :--- | :--- |
| **Kasir / Admin** | Desktop Browser dan Printer Struk Thermal 58mm | Bertanggung jawab penuh atas operasional harian di meja layanan, meliputi pendaftaran antrean kendaraan di lokasi, pembuatan akun pelanggan reguler secara otomatis, pencatatan transaksi pembayaran dan penerapan diskon member, pencetakan serta pencetakan ulang nota thermal 58mm, pengelolaan data master paket layanan dan data member, serta pembaruan status pengerjaan cucian. |
| **Pelanggan** | Mobile Browser (390px) | Bertindak sebagai pengguna layanan yang masuk ke sistem melalui perangkat seluler untuk memantau status pengerjaan kendaraannya secara mandiri dengan memasukkan **Kode Nota** yang tertera pada struk fisik. |
| **Owner** | Desktop Browser | Bertindak sebagai pengawas dan pengambil keputusan usaha yang mengakses halaman laporan transaksi dan omzet berdasarkan rentang periode tanggal tertentu, serta mengunduh laporan keuangan dalam format **PDF** maupun **Excel**. |

### 4.2 Aturan Bisnis Utama

Seluruh diagram pemodelan dan rancangan antarmuka dalam repositori ini mematuhi enam aturan bisnis baku berikut secara konsisten:

1. **Pendaftaran Terpusat di Lokasi:** Pendaftaran antrean kendaraan hanya dapat dilakukan oleh **Kasir / Admin** di tempat usaha guna mencegah antrean fiktif dan memastikan kendaraan telah tiba. Apabila pelanggan reguler belum memiliki akun, sistem secara otomatis membuatkan akun pelanggan reguler dan menetapkan status cucian awal ke **Menunggu**.
2. **Autentikasi dan Validasi Wajib:** Seluruh aktor diwajibkan melalui proses **Login** beserta **Validasi Data** kredensial sebelum dapat mengakses fitur apa pun di dalam sistem.
3. **Pelacakan Menggunakan Kode Nota (Tanpa Scan QR):** Pemantauan status pengerjaan kendaraan oleh pelanggan dilakukan sepenuhnya menggunakan input teks **Kode Nota**. Sistem secara sengaja tidak menerapkan fitur *Scan QR Code* agar kompatibel dengan format struk thermal 58mm standar tanpa bergantung pada kamera perangkat pelanggan.
4. **Urutan Status Pengerjaan Baku:** Tahapan pengerjaan kendaraan berjalan secara berurutan melalui tiga status tetap, yaitu **Menunggu**, **Diproses**, dan **Selesai**.
5. **Penerapan Diskon Member Bersifat Opsional:** Potongan harga khusus member hanya diterapkan pada saat pencatatan transaksi apabila pelanggan terverifikasi memiliki status keanggotaan member aktif.
6. **Pencetakan Nota Fleksibel:** Pencetakan struk pembayaran 58mm dapat dijalankan langsung setelah transaksi tersimpan lunas maupun diakses secara terpisah melalui menu cetak nota untuk kebutuhan cetak ulang apabila struk sebelumnya rusak atau hilang.

---

## 5. Kelengkapan Artefak Pemodelan

| No | Artefak Pemodelan | Uraian Cakupan yang Dikerjakan | Format Berkas | Direktori |
| :-: | :--- | :--- | :--- | :--- |
| 0 | **Deskripsi Sistem** | Dokumen naratif lengkap mengenai latar belakang, aturan bisnis, dan penjelasan teknis setiap artefak. | `.md` | `00_Deskripsi/` |
| 1 | **Use Case Diagram** | Pemetaan 3 aktor dan 21 use case beserta relasi `«include»` dan `«extend»`. | `.drawio`, `.png` | `01_Usecase/` |
| 2 | **Skenario Use Case** | 9 tabel skenario utama berformat akademis yang merangkum seluruh 21 use case (alur normal, alternatif, dan skenario akhir). | `.drawio`, `.png`, `.pdf` | `02_Skenario/` |
| 3 | **Activity Diagram** | 10 diagram aktivitas *swimlane* (`AD-01` s.d. `AD-09` per skenario utama dan `AD-10` alur *end-to-end*). | `.drawio`, `.png`, `.svg` | `03_Activity/` |
| 4 | **Sequence Diagram** | 9 diagram interaksi objek (`SD-01` s.d. `SD-09`) dengan lifeline atas-bawah, pesan bernomor, *activation bar*, *self-call*, dan fragmen `alt`/`opt`. | `.drawio`, `.png`, `.svg` | `04_Squence/` |
| 5 | **Class Diagram** | 10 kelas utama dalam 4 domain, 1 enumerasi (`StatusCucian`), dan 14 relasi UML (*Generalization*, *Composition*, *Aggregation*, *Association*, *Dependency*). | `.drawio`, `.png`, `.svg` | `05_Class/` |
| 6 | **Component Diagram** | 5 komponen perangkat lunak, 5 *assembly connector* beserta *port*, dan 5 relasi `«dependency»`. | `.drawio`, `.png`, `.svg` | `06_Component/` |
| 7 | **Deployment Diagram** | 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artefak, dan 5 jalur komunikasi beserta protokol dan *multiplicity*. | `.drawio`, `.png`, `.svg` | `07_Deployment/` |
| 8 | **Prototype UI/UX** | 7 layar *wireframe mid-fidelity* (`WF-01` s.d. `WF-07`) lengkap dengan dokumentasi state Normal, Kosong, Memuat, dan Galat. | `.drawio`, `.png`, `.svg` | `08_Prototype/` |

---

## 6. Penjelasan Rinci dan Pratinjau Setiap Artefak

### 6.1 Use Case Diagram

Use Case Diagram memodelkan keseluruhan kebutuhan fungsional sistem dari sudut pandang tiga aktor utama. Sebanyak 21 use case dihubungkan menggunakan relasi `«include»` untuk proses yang wajib dieksekusi secara otomatis (seperti validasi data kredensial pada proses login) dan relasi `«extend»` untuk proses opsional atau percabangan tindakan (seperti penerapan diskon member saat transaksi, pencetakan nota setelah pembayaran, operasi tambah/ubah/hapus pada data paket dan member, serta pencetakan laporan keuangan dari halaman laporan omzet).

![Use Case Diagram CleanDrive Car Wash](01_Usecase/use-case-cleandrive-carwash.png)

### 6.2 Skenario Use Case (9 Skenario Utama)

Untuk menjaga efektivitas dokumentasi tanpa pengulangan isi, 21 use case pada Use Case Diagram dirangkum ke dalam 9 skenario utama. Setiap skenario disajikan dalam format tabel akademis yang memuat identitas use case, aktor, tujuan, deskripsi singkat, pasangan kegiatan aktor dan respon sistem pada *Skenario Normal* serta *Skenario Alternative*, hingga kondisi penutup pada *Skenario Akhir*.

| No | Nama Skenario Utama | Aktor Terkait | Cakupan Kode Use Case | Berkas Artefak |
| :-: | :--- | :--- | :--- | :--- |
| 01 | Login | Pelanggan, Kasir / Admin, Owner | `UC-20`, `UC-21` | `K8_skenario_01_login_v01` |
| 02 | Input Pendaftaran Antrean | Kasir / Admin | `UC-01` | `K8_skenario_02_input_pendaftaran_antrean_v01` |
| 03 | Catat Transaksi & Pembayaran | Kasir / Admin | `UC-02`, `UC-03`, opsi `UC-04` | `K8_skenario_03_catat_transaksi_pembayaran_v01` |
| 04 | Cetak Nota | Kasir / Admin | `UC-04` | `K8_skenario_04_cetak_nota_v01` |
| 05 | Kelola Paket Layanan | Kasir / Admin | `UC-05`, `UC-06`, `UC-07`, `UC-08` | `K8_skenario_05_kelola_paket_layanan_v01` |
| 06 | Kelola Data Member | Kasir / Admin | `UC-09`, `UC-10`, `UC-11`, `UC-12` | `K8_skenario_06_kelola_data_member_v01` |
| 07 | Update Status Cucian | Kasir / Admin | `UC-13` | `K8_skenario_07_update_status_cucian_v01` |
| 08 | Pantau Status Cucian | Pelanggan | `UC-16`, `UC-17`, `UC-18`, `UC-19` | `K8_skenario_08_pantau_status_cucian_v01` |
| 09 | Lihat Laporan Transaksi & Omzet | Owner | `UC-14`, `UC-15` | `K8_skenario_09_lihat_laporan_transaksi_omzet_v01` |

### 6.3 Activity Diagram (AD-01 sampai AD-10)

Activity Diagram menggambarkan alur kerja proses bisnis secara prosedural menggunakan partisi *swimlane* untuk memisahkan tanggung jawab antara aktor, sistem, dan perangkat pendukung seperti printer struk thermal atau layanan ekspor laporan. Setiap titik percabangan kondisi (*decision*) dilengkapi label *guard* yang jelas beserta *merge node* sebelum alur berlanjut ke tahap berikutnya. Diagram `AD-10` di bawah ini merangkum satu siklus layanan penuh lintas aktor, sementara `AD-01` hingga `AD-09` merinci masing-masing skenario secara terpisah di dalam direktori `03_Activity/`.

![Activity Diagram End-to-End CleanDrive Car Wash](03_Activity/K8_activity_10_alur_end_to_end_v01.png)

| Kode | Nama Activity Diagram | Cakupan Use Case | Berkas Artefak |
| :--- | :--- | :--- | :--- |
| `AD-01` | Login & Validasi Data | `UC-20`, `UC-21` | `K8_activity_01_login_v01` |
| `AD-02` | Input Pendaftaran Antrean | `UC-01` | `K8_activity_02_input_pendaftaran_antrean_v01` |
| `AD-03` | Catat Transaksi & Pembayaran | `UC-02`, `UC-03`, `UC-04` | `K8_activity_03_catat_transaksi_pembayaran_v01` |
| `AD-04` | Cetak Nota | `UC-04` | `K8_activity_04_cetak_nota_v01` |
| `AD-05` | Kelola Paket Layanan | `UC-05`, `UC-06`, `UC-07`, `UC-08` | `K8_activity_05_kelola_paket_layanan_v01` |
| `AD-06` | Kelola Data Member | `UC-09`, `UC-10`, `UC-11`, `UC-12` | `K8_activity_06_kelola_data_member_v01` |
| `AD-07` | Update Status Cucian | `UC-13` | `K8_activity_07_update_status_cucian_v01` |
| `AD-08` | Pantau Status Cucian | `UC-16`, `UC-17`, `UC-18`, `UC-19` | `K8_activity_08_pantau_status_cucian_v01` |
| `AD-09` | Lihat Laporan Transaksi & Omzet | `UC-14`, `UC-15` | `K8_activity_09_lihat_laporan_transaksi_omzet_v01` |
| `AD-10` | Alur End-to-End CleanDrive Car Wash | `UC-01` s.d. `UC-21` | `K8_activity_10_alur_end_to_end_v01` |

### 6.4 Sequence Diagram (SD-01 sampai SD-09)

Sequence Diagram memodelkan kronologi pertukaran pesan antar objek sistem berdasarkan urutan waktu dari atas ke bawah. Setiap diagram menampilkan kotak *lifeline* aktor, objek pengendali sistem, dan entitas data terkait di bagian atas dan bawah, dilengkapi garis *lifeline* putus-putus, *activation bar* selama objek memproses pesan, panah pesan bernomor yang berurutan, *self-call* untuk pemrosesan validasi internal, serta fragmen kombinasi `alt` dan `opt` untuk alur percabangan dan opsional.

| Kode | Nama Sequence Diagram | Cakupan Use Case | Berkas Artefak |
| :--- | :--- | :--- | :--- |
| `SD-01` | Login & Validasi Data | `UC-20`, `UC-21` | `K8_sequence_01_login_v01` |
| `SD-02` | Input Pendaftaran Antrean | `UC-01` | `K8_sequence_02_input_pendaftaran_antrean_v01` |
| `SD-03` | Catat Transaksi & Pembayaran | `UC-02`, `UC-03`, `UC-04` | `K8_sequence_03_catat_transaksi_pembayaran_v01` |
| `SD-04` | Cetak Nota | `UC-04` | `K8_sequence_04_cetak_nota_v01` |
| `SD-05` | Kelola Paket Layanan | `UC-05`, `UC-06`, `UC-07`, `UC-08` | `K8_sequence_05_kelola_paket_layanan_v01` |
| `SD-06` | Kelola Data Member | `UC-09`, `UC-10`, `UC-11`, `UC-12` | `K8_sequence_06_kelola_data_member_v01` |
| `SD-07` | Update Status Cucian | `UC-13` | `K8_sequence_07_update_status_cucian_v01` |
| `SD-08` | Pantau Status Cucian | `UC-16`, `UC-17`, `UC-18`, `UC-19` | `K8_sequence_08_pantau_status_cucian_v01` |
| `SD-09` | Lihat Laporan Transaksi & Omzet | `UC-14`, `UC-15` | `K8_sequence_09_lihat_laporan_transaksi_omzet_v01` |

### 6.5 Class Diagram

Class Diagram mendefinisikan struktur statis perangkat lunak yang menjadi landasan perancangan skema basis data dan implementasi kelas program. Rancangan ini terdiri atas 10 kelas utama yang dikelompokkan ke dalam empat domain (Domain Pengguna, Domain Pelanggan, Domain Operasional, dan Domain Pelaporan), dilengkapi 1 enumerasi `StatusCucian` (`MENUNGGU`, `DIPROSES`, `SELESAI`) untuk menjaga konsistensi nilai status, serta 14 relasi UML yang menggambarkan pewarisan (*Generalization*), komposisi (*Composition*), agregasi (*Aggregation*), asosiasi (*Association*), dan ketergantungan (*Dependency*).

![Class Diagram CleanDrive Car Wash](05_Class/class-cleandrive-carwash.png)

### 6.6 Component Diagram

Component Diagram memetakan pengelompokan kelas menjadi lima modul perangkat lunak yang bersifat modular dan terpisah tanggung jawabnya, yaitu **Antarmuka CleanDrive**, **Pengelola Autentikasi**, **Pengelola Operasional**, **Pengelola Paket & Member**, dan **Pengelola Laporan**. Komunikasi antar komponen dimodelkan melalui 5 *assembly connector* beserta *port* penyedia layanan dan 5 relasi `«dependency»` untuk memastikan keterikatan antar modul tetap terkendali dan mudah dipelihara.

![Component Diagram CleanDrive Car Wash](06_Component/component-cleandrive-carwash.png)

### 6.7 Deployment Diagram

Deployment Diagram menggambarkan pemetaan fisik perangkat keras (*device*), lingkungan eksekusi (*execution environment*), dan artefak perangkat lunak saat sistem diterapkan pada lingkungan operasional nyata. Topologi terdiri atas 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artefak, dan 5 jalur komunikasi. Layanan ekspor laporan PDF/Excel (`:ReportExportService.js`) ditempatkan terintegrasi di dalam `:Web & Application Server` agar infrastruktur tetap efisien untuk skala usaha pencucian mobil.

![Deployment Diagram CleanDrive Car Wash](07_Deployment/deployment-cleandrive-carwash.png)

### 6.8 Prototype UI/UX (WF-01 sampai WF-07)

Rancangan antarmuka pengguna disusun dalam format *mid-fidelity wireframe* dengan palet warna abu-abu slate dan aksen biru laut guna menonjolkan hierarki informasi serta aksi utama. Layar operasional Kasir / Admin serta laporan Owner dirancang untuk tampilan Desktop Browser, sedangkan layar pemantauan status bagi Pelanggan (`WF-06`) dirancang khusus untuk tampilan Mobile Browser (390px). Setiap layar juga mendokumentasikan empat kondisi antarmuka: Normal, Kosong, Memuat, dan Galat.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="08_Prototype/prototype-WF-03-cleandrive.png" alt="WF-03 Catat Transaksi dan Pratinjau Cetak Nota" width="100%"><br>
      <sub><b>WF-03:</b> Catat Transaksi dan Pratinjau Struk 58mm (Kasir / Admin)</sub>
    </td>
    <td align="center" width="50%">
      <img src="08_Prototype/prototype-WF-06-cleandrive.png" alt="WF-06 Pantau Status Cucian Mobile" width="100%"><br>
      <sub><b>WF-06:</b> Pantau Status Cucian via Kode Nota (Pelanggan Mobile)</sub>
    </td>
  </tr>
</table>

| Kode | Nama Layar Prototype | Aktor | Perangkat | Berkas Artefak |
| :--- | :--- | :--- | :--- | :--- |
| `WF-01` | Login Sistem | Semua Aktor | Desktop | `prototype-WF-01-cleandrive` |
| `WF-02` | Pendaftaran Antrean & Update Status | Kasir / Admin | Desktop | `prototype-WF-02-cleandrive` |
| `WF-03` | Catat Transaksi & Pratinjau Cetak Nota | Kasir / Admin | Desktop | `prototype-WF-03-cleandrive` |
| `WF-04` | Kelola Paket Layanan | Kasir / Admin | Desktop | `prototype-WF-04-cleandrive` |
| `WF-05` | Kelola Data Member | Kasir / Admin | Desktop | `prototype-WF-05-cleandrive` |
| `WF-06` | Pantau Status Cucian | Pelanggan | Mobile (390px) | `prototype-WF-06-cleandrive` |
| `WF-07` | Laporan Transaksi & Omzet | Owner | Desktop | `prototype-WF-07-cleandrive` |

---

## 7. Konvensi Penamaan Berkas dan Struktur Direktori Repositori

Untuk memudahkan pemeriksaan, pengelolaan versi, dan pengurutan otomatis pada VS Code maupun GitHub, berkas artefak satuan menggunakan pola penamaan standar `K8_[jenis_artefak]_[nomor_urut]_[nama_use_case]_v01.[ekstensi]`.

```text
Kelompok_8_UML_Sistem_Manajemen_Carwash/
├── 00_Deskripsi/     # Penjelasan naratif lengkap latar belakang dan setiap artefak (deskripsi.md)
├── 01_Usecase/       # Use Case Diagram (.drawio, .png)
├── 02_Skenario/      # 9 Skenario Use Case K8_skenario_01 s.d. 09 (.drawio, .png)
├── 03_Activity/      # 10 Activity Diagram K8_activity_01 s.d. 10 (.drawio, .png)
├── 04_Squence/       # 9 Sequence Diagram K8_sequence_01 s.d. 09 (.drawio, .png)
├── 05_Class/         # Class Diagram (.drawio, .png)
├── 06_Component/     # Component Diagram (.drawio, .png)
├── 07_Deployment/    # Deployment Diagram (.drawio, .png)
├── 08_Prototype/     # 7 Layar Prototype WF-01 s.d. WF-07 (.drawio, .png)
└── README.md         # Dokumentasi utama repositori dan ringkasan seluruh artefak
```

---

## 8. Petunjuk Membuka Berkas Diagram

1. **Melihat pratinjau gambar:** Berkas berformat `.png` dan `.svg` pada masing-masing direktori dapat dibuka secara langsung melalui antarmuka repositori GitHub.
2. **Menyunting berkas sumber diagram:** Unduh berkas berformat `.drawio`, kemudian buka menggunakan aplikasi desktop **Draw.io** atau melalui peramban pada alamat `app.diagrams.net`. Berkas sumber tersedia dalam format satuan per diagram maupun berkas gabungan multi-tab untuk memudahkan peninjauan menyeluruh.