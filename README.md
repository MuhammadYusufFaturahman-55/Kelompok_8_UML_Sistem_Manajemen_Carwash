# CleanDrive Car Wash

Dokumentasi Analisis dan Perancangan Berorientasi Objek (OOAD) untuk **Sistem Informasi Manajemen Car Wash (CleanDrive Car Wash)**. Repositori ini memuat seluruh artefak pemodelan UML mulai dari Use Case, Skenario, Activity, Sequence, Class, Component, Deployment, hingga rancangan antarmuka Prototype UI/UX.

> Uraian naratif lengkap mengenai latar belakang dan alasan perancangan tiap diagram tersedia di [deskripsi.md](deskripsi.md).

<!-- Ganti nama file di bawah ini jika nama file PNG hasil ekspor di folder kamu berbeda -->
<p align="center">
  <img src="Prototype/prototype-WF-02-cleandrive.png" alt="Pratinjau Antarmuka Pendaftaran Antrean dan Update Status CleanDrive Car Wash" width="900">
</p>

## Daftar Isi

1. [Identitas Kelompok](#identitas-kelompok)
2. [Ringkasan Sistem](#ringkasan-sistem)
3. [Alur Utama Sistem](#alur-utama-sistem)
4. [Aktor dan Batasan Sistem](#aktor-dan-batasan-sistem)
5. [Kelengkapan Artefak](#kelengkapan-artefak)
6. [Pratinjau Diagram dan Prototype](#pratinjau-diagram-dan-prototype)
7. [Struktur Repositori](#struktur-repositori)
8. [Cara Membuka File Diagram](#cara-membuka-file-diagram)

---

## Identitas Kelompok

Disusun oleh **Kelompok 8**, Program Studi S1 Teknik Informatika (Kelas Informatika A), **Institut Teknologi Garut**:

| No | NIM | Nama Anggota |
| :-: | :--- | :--- |
| 1 | `2406002` | Muhammad Yusuf Faturahman |
| 2 | `2406005` | Siti Maulida Rahayu |
| 3 | `2406018` | Hilma Putri Andriyani Lestari |
| 4 | `2406033` | Cecep Faisal Ahmad |

---

## Ringkasan Sistem

**CleanDrive Car Wash** adalah sistem informasi berbasis web yang dirancang untuk mencatat operasional harian usaha pencucian mobil dalam satu basis data terpusat. Sistem mencakup pendaftaran antrean kendaraan di tempat, pencatatan transaksi dan diskon member, pencetakan struk thermal 58mm, pembaruan status pengerjaan, pemantauan progres cucian oleh pelanggan lewat Kode Nota, serta pelaporan transaksi dan omzet bagi pemilik usaha.

---

## Alur Utama Sistem

Diagram berikut merangkum alur kerja lintas aktor dan topologi server pada CleanDrive Car Wash (otomatis tampil sebagai gambar di GitHub):

```mermaid
flowchart LR
    K[Kasir / Admin<br/>Desktop Browser] -->|Daftar Antrean, Transaksi,<br/>Kelola Data, Update Status| S[Web & Application Server<br/>Node.js + Export Engine]
    K -->|Cetak Struk 58mm<br/>USB / ESC-POS| PR[Printer Struk Thermal]
    P[Pelanggan<br/>Mobile Browser] -->|Login & Pantau Status<br/>via Kode Nota| S
    O[Owner<br/>Desktop Browser] -->|Lihat Omzet & Ekspor<br/>PDF / Excel| S
    S -->|TCP/IP :3306| DB[(Database Server<br/>MySQL)]
```

---

## Aktor dan Batasan Sistem

### Pembagian Aktor

| Aktor | Perangkat | Tanggung Jawab Utama |
| :--- | :--- | :--- |
| **Kasir / Admin** | Desktop Browser + Printer Struk Thermal | Mendaftarkan antrean di lokasi, mencatat transaksi dan diskon member, mencetak atau mencetak ulang nota, mengelola paket layanan dan data member, serta memperbarui status cucian. |
| **Pelanggan** | Mobile Browser (390px) | Melakukan login dan memantau status pengerjaan kendaraan dengan memasukkan **Kode Nota**. |
| **Owner** | Desktop Browser | Melihat laporan transaksi dan omzet berdasarkan periode serta mengunduh laporan keuangan dalam format **PDF** atau **Excel**. |

### Aturan Bisnis Utama

* Pendaftaran antrean hanya dilakukan di lokasi oleh **Kasir / Admin**, sekaligus pembuatan akun pelanggan reguler jika belum terdaftar, dengan status awal otomatis **Menunggu**.
* Seluruh aktor wajib melalui proses **Login** dan **Validasi Data** sebelum menggunakan fitur sistem.
* Pelacakan status cucian oleh pelanggan hanya menggunakan **Kode Nota** (tanpa fitur Scan QR Code).
* Status pengerjaan kendaraan berjalan berurutan melalui tiga tahap tetap: **Menunggu**, **Diproses**, dan **Selesai**.
* Penerapan **Diskon Member** bersifat opsional khusus pelanggan berstatus member aktif saat transaksi dicatat.
* Pencetakan **Nota Struk Thermal 58mm** dapat dilakukan langsung setelah pembayaran atau diakses terpisah untuk cetak ulang.

---

## Kelengkapan Artefak

| No | Artefak | Cakupan yang Dikerjakan | Format File | Lokasi |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Use Case Diagram** | 3 aktor dan 21 use case lengkap dengan relasi `«include»` dan `«extend»`. | `.drawio`, `.png` | `Use Case/` |
| 2 | **Skenario Use Case** | 9 tabel skenario utama yang mencakup seluruh 21 use case (alur normal, alternatif, dan gagal). | `.drawio`, `.png`, `.pdf` | `Skenario/` |
| 3 | **Activity Diagram** | 10 diagram swimlane (`AD-01` s.d. `AD-09` per skenario + `AD-10` alur end-to-end). | `.drawio`, `.png`, `.svg` | `Activity/` |
| 4 | **Sequence Diagram** | 9 diagram interaksi objek (`SD-01` s.d. `SD-09`) dengan self-call dan bingkai `alt`/`opt`. | `.drawio`, `.png`, `.svg` | `Sequence/` |
| 5 | **Class Diagram** | 10 class (4 domain), 1 enumeration (`StatusCucian`), dan 14 relasi UML. | `.drawio`, `.png`, `.svg` | `Class/` |
| 6 | **Component Diagram** | 5 komponen perangkat lunak, 5 assembly connector + port, dan 5 relasi `«dependency»`. | `.drawio`, `.png`, `.svg` | `Component/` |
| 7 | **Deployment Diagram** | 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artifact, dan 5 jalur komunikasi + multiplicity. | `.drawio`, `.png`, `.svg` | `Deployment/` |
| 8 | **Prototype UI/UX** | 7 layar wireframe mid-fidelity (`WF-01` s.d. `WF-07`) beserta state Normal, Kosong, Memuat, dan Galat. | `.drawio`, `.png`, `.svg` | `Prototype/` |
| 9 | **Deskripsi Sistem** | Uraian naratif latar belakang, aturan bisnis, dan penjelasan tiap diagram. | `.md` | `deskripsi.md` |

---

## Pratinjau Diagram dan Prototype

> Sesuaikan nama berkas `.png` pada setiap tautan gambar di bawah ini dengan nama file hasil ekspor di masing-masing folder lokal kamu agar seluruh gambar tampil di GitHub.

### 1. Use Case Diagram (3 Aktor, 21 Use Case)

![Use Case Diagram CleanDrive Car Wash](Use%20Case/use-case-cleandrive-carwash.png)

### 2. Skenario Use Case (9 Skenario Utama)

| No | Skenario Utama | Aktor | Kode Use Case Terkait |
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
<summary>Buka Pratinjau Dokumen Skenario Use Case</summary>

![Skenario Use Case CleanDrive Car Wash Bagian 1](Skenario/skenario-cleandrive-part1.png)
![Skenario Use Case CleanDrive Car Wash Bagian 2](Skenario/skenario-cleandrive-part2.png)

</details>

### 3. Activity Diagram (AD-01 sampai AD-10)

Menampilkan alur aktivitas utama pada `AD-10` (End-to-End), serta sembilan diagram rinci per skenario di dalam panel lipat.

![Activity Diagram End-to-End CleanDrive Car Wash](Activity/activity-ad10-alur-end-to-end-cleandrive.png)

<details>
<summary>Buka Daftar Pratinjau AD-01 sampai AD-09</summary>

| Kode | Nama Activity Diagram | Pratinjau |
| :--- | :--- | :--- |
| `AD-01` | Login & Validasi Data | ![AD-01 Login dan Validasi Data](Activity/activity-ad01-login-validasi-data.png) |
| `AD-02` | Input Pendaftaran Antrean | ![AD-02 Input Pendaftaran Antrean](Activity/activity-ad02-input-pendaftaran-antrean.png) |
| `AD-03` | Catat Transaksi & Pembayaran | ![AD-03 Catat Transaksi dan Pembayaran](Activity/activity-ad03-catat-transaksi-pembayaran.png) |
| `AD-04` | Cetak Nota | ![AD-04 Cetak Nota](Activity/activity-ad04-cetak-nota.png) |
| `AD-05` | Kelola Paket Layanan | ![AD-05 Kelola Paket Layanan](Activity/activity-ad05-kelola-paket-layanan.png) |
| `AD-06` | Kelola Data Member | ![AD-06 Kelola Data Member](Activity/activity-ad06-kelola-data-member.png) |
| `AD-07` | Update Status Cucian | ![AD-07 Update Status Cucian](Activity/activity-ad07-update-status-cucian.png) |
| `AD-08` | Pantau Status Cucian | ![AD-08 Pantau Status Cucian](Activity/activity-ad08-pantau-status-cucian.png) |
| `AD-09` | Lihat Laporan Transaksi & Omzet | ![AD-09 Lihat Laporan Transaksi dan Omzet](Activity/activity-ad09-lihat-laporan-transaksi-omzet.png) |

</details>

### 4. Sequence Diagram (SD-01 sampai SD-09)

<details>
<summary>Buka Daftar Pratinjau SD-01 sampai SD-09</summary>

| Kode | Nama Sequence Diagram | Pratinjau |
| :--- | :--- | :--- |
| `SD-01` | Login & Validasi Data | ![SD-01 Login](Sequence/sequence-sd01-login.png) |
| `SD-02` | Input Pendaftaran Antrean | ![SD-02 Input Pendaftaran Antrean](Sequence/sequence-sd02-input-pendaftaran-antrean.png) |
| `SD-03` | Catat Transaksi & Pembayaran | ![SD-03 Catat Transaksi dan Pembayaran](Sequence/sequence-sd03-catat-transaksi-pembayaran.png) |
| `SD-04` | Cetak Nota | ![SD-04 Cetak Nota](Sequence/sequence-sd04-cetak-nota.png) |
| `SD-05` | Kelola Paket Layanan | ![SD-05 Kelola Paket Layanan](Sequence/sequence-sd05-kelola-paket-layanan.png) |
| `SD-06` | Kelola Data Member | ![SD-06 Kelola Data Member](Sequence/sequence-sd06-kelola-data-member.png) |
| `SD-07` | Update Status Cucian | ![SD-07 Update Status Cucian](Sequence/sequence-sd07-update-status-cucian.png) |
| `SD-08` | Pantau Status Cucian | ![SD-08 Pantau Status Cucian](Sequence/sequence-sd08-pantau-status-cucian.png) |
| `SD-09` | Lihat Laporan Transaksi & Omzet | ![SD-09 Lihat Laporan Transaksi dan Omzet](Sequence/sequence-sd09-lihat-laporan-transaksi-omzet.png) |

</details>

### 5. Class Diagram

Mencakup 10 class pada 4 domain (Pengguna, Pelanggan, Operasional, Pelaporan), 1 enumeration `StatusCucian` (`MENUNGGU`, `DIPROSES`, `SELESAI`), dan 14 relasi UML.

![Class Diagram CleanDrive Car Wash](Class/class-cleandrive-carwash.png)

### 6. Component Diagram

Membagi sistem ke dalam 5 komponen utama (**Antarmuka CleanDrive**, **Pengelola Autentikasi**, **Pengelola Operasional**, **Pengelola Paket & Member**, dan **Pengelola Laporan**) dengan 5 assembly connector, port, dan 5 relasi `«dependency»`.

![Component Diagram CleanDrive Car Wash](Component/component-cleandrive-carwash.png)

### 7. Deployment Diagram

Memetakan 6 node `<<device>>`, 7 `<<executionEnvironment>>`, 11 artifact, dan 5 jalur komunikasi. Layanan ekspor PDF/Excel (`:ReportExportService.js`) tergabung di dalam `:Web & Application Server` agar arsitektur efisien untuk skala usaha car wash.

![Deployment Diagram CleanDrive Car Wash](Deployment/deployment-cleandrive-carwash.png)

### 8. Prototype UI/UX (WF-01 sampai WF-07)

Dirancang bergaya mid-fidelity wireframe (skema slate dengan aksen biru laut). Layar Kasir dan Owner memakai tata letak Desktop, sedangkan layar Pelanggan (`WF-06`) memakai tata letak Mobile 390px.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Prototype/prototype-WF-03-cleandrive.png" alt="WF-03 Catat Transaksi dan Pratinjau Cetak Nota" width="100%"><br>
      <sub><b>WF-03:</b> Catat Transaksi &amp; Pratinjau Struk 58mm (Kasir)</sub>
    </td>
    <td align="center" width="50%">
      <img src="Prototype/prototype-WF-06-cleandrive.png" alt="WF-06 Pantau Status Cucian Mobile" width="100%"><br>
      <sub><b>WF-06:</b> Pantau Status Cucian via Kode Nota (Pelanggan Mobile)</sub>
    </td>
  </tr>
</table>

<details>
<summary>Buka Daftar Lengkap 7 Layar Prototype (WF-01 sampai WF-07)</summary>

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

## Struktur Repositori

```text
.
├── Use Case/        # Use Case Diagram (.drawio, .png)
├── Skenario/        # 9 Skenario Use Case (.drawio, .png, .pdf)
├── Activity/        # 10 Activity Diagram AD-01 s.d. AD-10 (.drawio, .png, .svg)
├── Sequence/        # 9 Sequence Diagram SD-01 s.d. SD-09 (.drawio, .png, .svg)
├── Class/           # Class Diagram (.drawio, .png, .svg)
├── Component/       # Component Diagram (.drawio, .png, .svg)
├── Deployment/      # Deployment Diagram (.drawio, .png, .svg)
├── Prototype/       # 7 Layar Prototype WF-01 s.d. WF-07 (.drawio, .png, .svg)
├── deskripsi.md     # Penjelasan lengkap latar belakang dan setiap artefak
└── README.md        # Ringkasan repositori dan galeri pratinjau
```

---

## Cara Membuka File Diagram

1. **Melihat pratinjau cepat:** Buka berkas `.png` atau `.svg` di dalam masing-masing folder langsung melalui halaman GitHub.
2. **Mengedit diagram sumber:** Unduh berkas `.drawio`, lalu buka melalui aplikasi desktop **Draw.io** atau situs [app.diagrams.net](https://app.diagrams.net). Untuk folder yang memiliki banyak diagram (`Skenario`, `Activity`, `Sequence`, dan `Prototype`), berkas gabungan `.drawio` memuat seluruh halaman dalam tab terpisah.