# Deskripsi Perancangan Sistem CleanDrive Car Wash

Dokumen ini menjelaskan latar belakang, ruang lingkup, aturan bisnis, serta uraian setiap artefak pemodelan berorientasi objek (OOAD) dan rancangan antarmuka untuk Sistem Informasi Manajemen Car Wash **CleanDrive Car Wash**.

## Identitas Kelompok

Proyek ini disusun oleh **Kelompok 8**, Program Studi S1 Teknik Informatika (Kelas Informatika A), **Institut Teknologi Garut**:

| No | NIM | Nama Anggota |
| :-: | :--- | :--- |
| 1 | `2406002` | Muhammad Yusuf Faturahman |
| 2 | `2406005` | Siti Maulida Rahayu |
| 3 | `2406018` | Hilma Putri Andriyani Lestari |
| 4 | `2406033` | Cecep Faisal Ahmad |

## 1. Gambaran Umum dan Latar Belakang Sistem

Operasional usaha cuci mobil sehari-hari mencakup beberapa tahapan yang saling bergantung, mulai dari penerimaan kendaraan di lokasi, pencatatan antrean, pemilihan paket cuci, perhitungan biaya dan potongan member, pencetakan bukti bayar, pembaruan status pengerjaan, hingga rekapitulasi omzet harian atau bulanan. Jika seluruh proses tersebut masih dicatat secara manual di buku atau nota kertas terpisah, risiko kesalahan hitung, antrean yang tidak tercatat rapi, dan lambatnya rekap laporan keuangan menjadi tinggi. Pelanggan juga sering harus bertanya langsung ke kasir untuk mengetahui apakah kendaraannya masih menunggu, sedang dicuci, atau sudah selesai.

**CleanDrive Car Wash** dirancang sebagai sistem informasi berbasis web untuk menyatukan seluruh alur kerja tersebut dalam satu basis data. Sistem membagi tanggung jawab ke tiga jenis pengguna, yaitu **Kasir / Admin**, **Pelanggan**, dan **Owner**. Kasir / Admin mengoperasikan seluruh proses di lokasi usaha, Pelanggan memantau progres kendaraannya dari ponsel menggunakan Kode Nota, dan Owner memantau kinerja omzet serta mengunduh laporan keuangan.

## 2. Penjelasan Aktor dan Aturan Bisnis

Sistem membatasi hak akses dan alur kerja berdasarkan peran nyata di lapangan agar proses operasional tetap terkendali.

**Kasir / Admin** bertindak sebagai operator utama di meja layanan. Semua pendaftaran antrean kendaraan dilakukan oleh Kasir / Admin di lokasi, bukan oleh pelanggan secara mandiri, untuk mencegah antrean fiktif dan memastikan kendaraan benar-benar sudah tiba. Saat mendaftarkan pelanggan reguler yang belum pernah berkunjung, Kasir / Admin sekaligus membuatkan akun pelanggan dan sistem menetapkan status cucian awal ke **Menunggu**. Selain pendaftaran, Kasir / Admin mencatat pembayaran, menerapkan diskon khusus bagi pelanggan yang terdaftar sebagai member aktif, mencetak atau mencetak ulang nota struk thermal, mengelola daftar paket layanan, mengelola data member, serta memperbarui status cucian secara berurutan.

**Pelanggan** berperan sebagai pengguna layanan yang ingin memeriksa status kendaraannya tanpa harus bolak-balik bertanya ke meja kasir. Setelah masuk ke sistem, pelanggan cukup mengetikkan **Kode Nota** yang tertera pada struk fisik. Sistem sengaja tidak memakai fitur pemindaian QR Code (Scan QR) agar pelanggan tetap bisa mengecek status hanya dengan kode teks dari struk thermal 58mm standar tanpa bergantung pada kamera perangkat. Progres cucian ditampilkan dalam tiga status tetap, yaitu **Menunggu**, **Diproses**, dan **Selesai**.

**Owner** berperan sebagai pengawas dan pengambil keputusan usaha. Owner mengakses halaman laporan untuk melihat rincian transaksi dan total omzet berdasarkan rentang periode tertentu, lalu dapat mengekspor laporan keuangan tersebut ke format **PDF** untuk kebutuhan arsip cetak atau **Excel** untuk pengolahan data lebih lanjut.

Seluruh fitur yang digunakan oleh ketiga aktor mewajibkan proses **Login** beserta validasi data kredensial terlebih dahulu agar akses data operasional dan laporan keuangan tetap aman.

## 3. Penjelasan Use Case Diagram dan 9 Skenario Utama

Pemodelan kebutuhan fungsional pada **Use Case Diagram** memetakan 3 aktor dan 21 use case yang saling terhubung melalui relasi `«include»` dan `«extend»`. Relasi `«include»` digunakan pada proses yang selalu wajib berjalan, seperti validasi data setiap kali pengguna melakukan login serta syarat login sebelum aktor menjalankan fitur utama. Relasi `«extend»` digunakan pada proses opsional atau percabangan tindakan, seperti penerapan diskon member saat transaksi, pencetakan nota setelah pembayaran, operasi tambah/edit/hapus pada pengelolaan paket dan member, serta pencetakan laporan keuangan dari halaman laporan omzet.

Pada tahap dokumentasi **Skenario Use Case**, 21 use case tersebut diringkas menjadi **9 skenario utama** agar laporan tidak berulang dan setiap tabel mewakili satu tujuan kerja yang utuh dari aktor:

1. **Login:** Menjelaskan proses masuk bagi Pelanggan, Kasir / Admin, dan Owner yang mencakup validasi data akun (`UC-20`, `UC-21`), termasuk penanganan kondisi gagal saat username atau password tidak sesuai.
2. **Input Pendaftaran Antrean:** Menjelaskan pencatatan kendaraan masuk oleh Kasir / Admin (`UC-01`), mulai dari input data pelanggan dan jenis paket, pembuatan akun pelanggan reguler jika belum ada, hingga penyimpanan antrean dengan status awal Menunggu.
3. **Catat Transaksi & Pembayaran:** Menjelaskan pencatatan pembayaran oleh Kasir / Admin (`UC-02`). Pada alur normal sistem menghitung tarif reguler, sedangkan pada alur alternatif sistem menerapkan diskon member (`UC-03`) jika pelanggan berstatus member aktif dan menyediakan opsi langsung lanjut ke pencetakan nota (`UC-04`).
4. **Cetak Nota:** Dipisahkan menjadi skenario sendiri (`UC-04`) karena pada Use Case Diagram aktor Kasir / Admin memiliki akses langsung untuk mencetak ulang nota apabila struk sebelumnya rusak, hilang, atau perlu salinan tambahan.
5. **Kelola Paket Layanan:** Menjelaskan pembukaan daftar paket layanan oleh Kasir / Admin (`UC-05`) dengan cabang alur alternatif untuk menambah paket baru (`UC-06`), mengubah harga atau deskripsi paket (`UC-07`), dan menghapus paket yang tidak lagi ditawarkan (`UC-08`).
6. **Kelola Data Member:** Menjelaskan pengelolaan daftar pelanggan member oleh Kasir / Admin (`UC-09`) dengan cabang alur alternatif untuk pendaftaran member baru (`UC-10`), pembaruan data atau status keaktifan (`UC-11`), dan penghapusan data member (`UC-12`).
7. **Update Status Cucian:** Menjelaskan pembaruan tahapan pengerjaan kendaraan oleh Kasir / Admin (`UC-13`) secara berurutan dari Menunggu ke Diproses, lalu ke Selesai.
8. **Pantau Status Cucian:** Menjelaskan pengecekan progres cucian oleh Pelanggan (`UC-16`) setelah login menggunakan Kode Nota, yang menampilkan salah satu dari tiga status aktif: Menunggu (`UC-17`), Diproses (`UC-18`), atau Selesai (`UC-19`).
9. **Lihat Laporan Transaksi & Omzet:** Menjelaskan tampilan rekapitulasi transaksi dan total omzet per periode bagi Owner (`UC-14`), lengkap dengan alur alternatif untuk mengekspor dan mencetak laporan keuangan ke format PDF atau Excel (`UC-15`).

## 4. Penjelasan Activity Diagram (AD-01 sampai AD-10)

**Activity Diagram** memodelkan alur kerja dan titik keputusan (*decision*) dari setiap proses bisnis menggunakan lajur *swimlane* untuk memisahkan tindakan aktor, proses sistem, dan perangkat pendukung seperti printer struk. Total terdapat **10 Activity Diagram** yang disusun mengikuti 9 skenario utama ditambah satu diagram alur gabungan.

Diagram **AD-01 (Login & Validasi Data)** menggambarkan alur pengisian kredensial, pengecekan ke sistem, pengulangan form jika data salah, hingga pengalihan ke halaman sesuai peran pengguna. Diagram **AD-02 (Input Pendaftaran Antrean)** menunjukkan langkah kasir memasukkan data kendaraan dan memilih paket hingga sistem membentuk nomor antrean berstatus Menunggu. Diagram **AD-03 (Catat Transaksi & Pembayaran)** memodelkan percabangan pengecekan status member untuk potongan diskon, validasi nominal pembayaran, hingga keputusan apakah kasir langsung mencetak nota atau menyelesaikan transaksi tanpa cetak langsung. Diagram **AD-04 (Cetak Nota)** menguraikan alur khusus pencarian transaksi berdasarkan Kode Nota, penyusunan format struk 58mm, dan pengiriman perintah ke printer thermal.

Untuk pengelolaan data master, **AD-05 (Kelola Paket Layanan)** dan **AD-06 (Kelola Data Member)** memperlihatkan percabangan aksi Tambah, Edit, dan Hapus setelah data daftar ditampilkan, termasuk validasi input dan konfirmasi sebelum penghapusan. Diagram **AD-07 (Update Status Cucian)** memodelkan pemilihan antrean aktif oleh kasir dan penyimpanan perubahan status secara berurutan hingga Selesai. Di sisi pelanggan, **AD-08 (Pantau Status Cucian)** menjelaskan penginputan Kode Nota, pemeriksaan keberadaan kode di basis data, penanganan pesan jika kode tidak ditemukan, serta penayangan status Menunggu, Diproses, atau Selesai. Diagram **AD-09 (Lihat Laporan Transaksi & Omzet)** memetakan pemilihan rentang tanggal oleh Owner, penghitungan total omzet oleh sistem, dan pilihan ekspor berkas ke PDF atau Excel.

Sebagai penutup rangkaian aktivitas, **AD-10 (Alur End-to-End CleanDrive Car Wash)** menyatukan perjalanan satu siklus layanan secara utuh lintas aktor, mulai dari pendaftaran antrean oleh Kasir / Admin, pencatatan pembayaran dan cetak nota, pengerjaan dan pembaruan status, pemantauan oleh Pelanggan lewat Kode Nota, hingga pencatatan omzet pada laporan Owner.

## 5. Penjelasan Sequence Diagram (SD-01 sampai SD-09)

Jika Activity Diagram berfokus pada alur proses bisnis, **Sequence Diagram** menjelaskan urutan pertukaran pesan antar objek sistem berdasarkan waktu dari atas ke bawah. Terdapat **9 Sequence Diagram (`SD-01` sampai `SD-09`)** yang masing-masing berpasangan langsung dengan 9 skenario utama.

Setiap diagram memisahkan jalur hidup (*lifeline*) ke dalam peran objek yang jelas: aktor pemicu di sisi kiri, antarmuka pengguna (*boundary*) tempat input diterima, pengelola logika sistem, basis data sebagai penyimpanan, serta tampilan hasil atau perangkat keluaran. Pada proses pengecekan internal seperti validasi login, verifikasi keaktifan member, perhitungan diskon, pemeriksaan validitas Kode Nota, dan penyusunan berkas laporan, diagram menampilkan *self-call* beserta *nested activation bar* untuk menandakan bahwa pemrosesan dilakukan di dalam objek itu sendiri sebelum mengembalikan respons.

Kondisi percabangan seperti kredensial salah pada `SD-01`, pelanggan member vs reguler pada `SD-03`, pilihan operasi CRUD pada `SD-05` dan `SD-06`, Kode Nota tidak ditemukan pada `SD-08`, serta pilihan format ekspor PDF atau Excel pada `SD-09` dimodelkan menggunakan bingkai interaksi alternatif (`alt` dan `opt`) agar pesan balasan sukses maupun gagal terbaca secara kronologis.

## 6. Penjelasan Class Diagram

**Class Diagram** memodelkan struktur statis sistem yang menjadi dasar perancangan kode program dan tabel basis data. Rancangan terdiri atas **10 class utama**, **1 enumeration (`StatusCucian`)**, dan **14 relasi UML** yang dikelompokkan ke dalam empat domain utama:

1. **Domain Pengguna:** Menggunakan konsep pewarisan (*Generalization*) dari kelas induk pengguna ke peran spesifik (Kasir / Admin, Pelanggan, dan Owner) agar atribut autentikasi serta metode login tidak ditulis berulang di setiap aktor, sementara perilaku khas tiap peran tetap terpisah.
2. **Domain Pelanggan:** Menyimpan informasi pelanggan reguler dan keanggotaan member, termasuk status keaktifan serta besaran hak diskon yang dirujuk saat pencatatan transaksi.
3. **Domain Operasional:** Memuat inti proses bisnis harian yang mencakup antrean cucian, paket layanan, transaksi pembayaran, dan nota struk. Relasi *Composition* diterapkan pada hubungan objek yang masa hidupnya terikat penuh (misalnya nota terhadap transaksi), sedangkan *Aggregation* dan *Association* diterapkan pada data referensi yang tetap berdiri sendiri meskipun transaksi berubah (seperti paket layanan yang dipakai di banyak antrean).
4. **Domain Pelaporan:** Memodelkan kelas pengelola laporan yang membaca kumpulan data transaksi berdasarkan periode melalui relasi *Dependency* (`«use»`) untuk menyusun ringkasan omzet dan menghasilkan keluaran PDF maupun Excel tanpa mengubah data transaksi asli.

Penambahan **Enumeration `StatusCucian`** dengan nilai tetap `MENUNGGU`, `DIPROSES`, dan `SELESAI` bertujuan menjaga integritas data status cucian agar seluruh fitur pembaruan status kasir dan pemantauan pelanggan memakai kosakata nilai yang sama dan terhindar dari kesalahan ketik bebas.

## 7. Penjelasan Component Diagram

**Component Diagram** menjelaskan bagaimana kelas-kelas pada Class Diagram dikemas ke dalam modul perangkat lunak yang saling berkomunikasi lewat antarmuka layanan (*interface*). Sistem CleanDrive Car Wash dibagi menjadi **5 komponen** agar perubahan pada satu modul tidak merusak modul lain:

1. **Antarmuka CleanDrive:** Menyediakan tampilan web bagi Kasir / Admin, Pelanggan, dan Owner, serta meneruskan permintaan pengguna ke komponen logika di belakangnya.
2. **Pengelola Autentikasi:** Menangani verifikasi kredensial masuk, manajemen sesi pengguna, dan pembatasan hak akses sesuai peran.
3. **Pengelola Operasional:** Menangani pendaftaran antrean, pencatatan transaksi pembayaran, pencetakan struk nota, pembaruan status cucian, serta pencarian status lewat Kode Nota.
4. **Pengelola Paket & Member:** Mengelola data master paket cuci, data pelanggan member, serta menyediakan layanan pengecekan diskon member bagi Pengelola Operasional.
5. **Pengelola Laporan:** Menghitung rekapitulasi transaksi dan omzet per periode serta menjalankan proses pembuatan berkas laporan PDF dan Excel.

Keterhubungan antar komponen dimodelkan menggunakan **5 assembly connector (ball-and-socket)** lengkap dengan **Port** pada batas komponen penyedia, yang menunjukkan operasi antarmuka (*provided* dan *required interface*) dengan penamaan konsisten terhadap metode pada Class Diagram. Selain itu, **5 panah `«dependency»`** menegaskan arah ketergantungan dari komponen pemakai ke komponen penyedia layanan.

## 8. Penjelasan Deployment Diagram

**Deployment Diagram** menggambarkan pemetaan fisik perangkat keras (*device*), lingkungan eksekusi (*execution environment*), dan berkas artefak (*artifact*) saat sistem dijalankan di lingkungan operasional nyata. Topologi sistem dirancang terdiri atas **6 node `<<device>>`**, **7 `<<executionEnvironment>>`**, **11 artifact**, dan **5 jalur komunikasi** beserta protokol serta *multiplicity*-nya.

Di sisi klien, terdapat tiga jenis perangkat pengguna sesuai aktornya: **`:PC Kasir / Admin`** untuk menjalankan browser kasir, **`:Perangkat Pelanggan`** (ponsel dengan mobile browser) yang dapat mengakses server secara bersamaan oleh banyak pelanggan (`1..*` ke `1`), dan **`:Perangkat Owner`** untuk akses laporan. Khusus di meja kasir, `:PC Kasir / Admin` terhubung langsung ke **`:Printer Struk Thermal`** dengan hubungan `1` ke `1` melalui protokol `«USB / ESC-POS»` untuk mencetak nota fisik 58mm.

Di sisi server, seluruh permintaan klien masuk ke **`:Web & Application Server`** lewat protokol `«HTTPS / REST»`. Pada perancangan ini, layanan ekspor laporan PDF dan Excel (`:ReportExportService.js`) beserta `:Reporting & Export Engine` ditempatkan di dalam `:Web & Application Server` bersama `:Node.js / Web Runtime`, bukan dipisah ke server dokumen fisik tersendiri. Keputusan arsitektur ini dipilih agar infrastruktur tetap realistis dan hemat biaya untuk skala usaha car wash, sekaligus menjaga pemetaan 1-ke-1 dengan seluruh 5 komponen pada Component Diagram. Terakhir, `:Web & Application Server` terhubung ke **`:Database Server`** melalui protokol `«TCP/IP :3306»` untuk menyimpan dan membaca seluruh data operasional secara terpusat di RDBMS MySQL.

## 9. Penjelasan Prototype UI/UX (WF-01 sampai WF-07)

Tahap **Prototype** menerjemahkan seluruh rancangan fungsional dan arsitektur ke dalam **7 layar wireframe mid-fidelity (`WF-01` sampai `WF-07`)**. Gaya visual menggunakan skema dasar abu-abu slate dengan satu warna aksen biru laut untuk membedakan aksi utama, menu aktif, dan indikator tahap pengerjaan tanpa membebani layar dengan hiasan berlebih.

Pemilihan ukuran bingkai perangkat disesuaikan dengan Deployment Diagram: enam layar untuk operasional dan pengawasan (`WF-01` sampai `WF-05` dan `WF-07`) menggunakan bingkai **Desktop Browser**, sedangkan satu layar pelacakan untuk pelanggan (`WF-06`) menggunakan bingkai **Mobile Browser (390px)** agar nyaman diakses lewat ponsel saat menunggu kendaraan dicuci.

Berikut uraian fungsi tiap layar pada prototype:

1. **`WF-01` Login Sistem:** Menampilkan formulir autentikasi untuk ketiga aktor beserta umpan balik validasi saat input kosong atau kredensial salah.
2. **`WF-02` Pendaftaran Antrean & Update Status:** Menggabungkan formulir pendaftaran antrean di tempat dengan tabel daftar antrean aktif agar Kasir / Admin dapat mendaftarkan kendaraan baru sekaligus memperbarui status Menunggu, Diproses, dan Selesai pada satu ruang kerja.
3. **`WF-03` Catat Transaksi & Pratinjau Cetak Nota:** Menyediakan pencarian Kode Nota, perhitungan otomatis tarif dan diskon member aktif, pencatatan pembayaran, serta panel pratinjau struk thermal 58mm (tanpa QR Code) yang siap dicetak atau dicetak ulang.
4. **`WF-04` Kelola Paket Layanan:** Menampilkan daftar paket cuci beserta kontrol aksi untuk menambah, mengubah, dan menghapus paket.
5. **`WF-05` Kelola Data Member:** Menampilkan daftar pelanggan member beserta status keaktifan, hak diskon, dan kontrol aksi Tambah, Edit, dan Hapus.
6. **`WF-06` Pantau Status Cucian (Mobile):** Menyediakan kolom input Kode Nota dan indikator progres 3 tahap (Menunggu, Diproses, Selesai) yang menampilkan posisi pengerjaan kendaraan secara jelas di layar ponsel.
7. **`WF-07` Laporan Transaksi & Omzet:** Menampilkan filter rentang tanggal, ringkasan total transaksi dan omzet, tabel rincian transaksi, serta tombol ekspor ke format PDF dan Excel bagi Owner.

Agar rancangan antarmuka mencerminkan penggunaan nyata dan tidak hanya menampilkan kondisi ideal, setiap layar wireframe juga mendokumentasikan empat kondisi antarmuka (**Normal**, **Kosong**, **Memuat**, dan **Galat**). State Kosong menjelaskan penyebab data belum muncul beserta tindakan berikutnya, state Memuat memberi penanda proses pengambilan data, dan state Galat menampilkan informasi kendala beserta langkah pemulihan.