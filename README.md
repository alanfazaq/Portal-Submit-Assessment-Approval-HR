# Portal Assessment Pelatihan & Approval HR

Aplikasi web satu halaman (*Single-Page Workflow*) berbasis **HTML5, CSS3, dan jQuery 2.x** yang mensimulasikan alur pengajuan bukti penyelesaian pelatihan (*course assessment*) oleh karyawan hingga proses verifikasi dan persetujuan (*Approve / Reject*) oleh tim HR Learning & Development (L&D).

Proyek ini dibangun sebagai **bukti praktik (*course evidence*)** untuk penyelesaian kursus **jQuery 2.x & AJAX Interactive Web Development** (ZENVA — *Pablo Farias Navarro*).

---

## Fitur Utama

### 1. Autentikasi & Pemisahan Peran (*Role-Based Access*)
* **Gerbang Login Terpisah:** Mendukung akses sebagai **Karyawan** maupun **HR Reviewer** dengan validasi kredensial dan manajemen sesi menggunakan `sessionStorage`.
* **1-Click Demo Credentials:** Tersedia tombol pengisian otomatis pada halaman login untuk memudahkan pengujian alur *end-to-end* antarperan.

### 2. Portal Karyawan (*Employee Workspace*)
* **Formulir Pengajuan Kondisional:** Kolom input menyesuaikan secara otomatis berdasarkan kategori bukti yang dipilih (*Sertifikat + Mini-Project*, *Implementasi Sistem Internal*, atau *Ujian Sertifikasi*) serta opsi tambahan (*Klaim Reimbursement* dan *Knowledge Sharing Session*).
* **Upload & Live Preview Sertifikat:** Mendukung unggahan gambar bukti sertifikat (`PNG`, `JPG`, `WebP` maks. 3 MB) menggunakan `FileReader API` lengkap dengan pratinjau langsung dan tautan ukuran penuh.
* **Manajemen Poin Kompetensi Dinamis:** Karyawan dapat menambah atau menghapus daftar fitur/kompetensi yang dipraktikkan secara dinamis tanpa *reload* halaman.
* **Riwayat Status Pribadi:** Menampilkan daftar pengajuan milik karyawan yang sedang login beserta status terkini (*Pending*, *Approved*, atau *Rejected*) dan catatan dari HR.

### 3. Dashboard Verifikasi & Approval HR (*HR Reviewer Workspace*)
* **Ringkasan KPI Real-Time:** Menghitung otomatis jumlah pengajuan *Total*, *Menunggu Review*, *Disetujui*, dan *Ditolak / Revisi*.
* **Inspeksi Bukti Lengkap:** Menampilkan tautan verifikasi sertifikat, tautan repository GitHub/demo, serta pratinjau gambar sertifikat yang diunggah karyawan.
* **Alur Keputusan (Approve / Reject):** HR dapat menyetujui atau menolak pengajuan (dengan validasi catatan wajib untuk penolakan) melalui permintaan AJAX `PUT`.
* **Sinkronisasi Data JSON Anti-Cache:** Mengambil data eksternal dari REST API menggunakan `$.ajax()` dengan opsi `cache: false`.

---

## Pemetaan Silabus Kursus ke Implementasi Kode

| Topik Silabus (ZENVA jQuery 2.x) | Implementasi di dalam `index.html` |
| :--- | :--- |
| **100% jQuery 2.x Compliant** | Menggunakan pustaka resmi `jquery-2.2.4.min.js` dengan standar *event binding* modern (`.on()`). |
| **CSS Selectors & DOM Traversing** | Menggunakan `.closest()`, `.find()`, dan selektor atribut untuk menargetkan baris item spesifik saat menghapus poin atau memproses keputusan kartu HR. |
| **DOM Manipulation** | Penambahan dan penghapusan elemen HTML secara dinamis menggunakan `.append()`, `.remove()`, `.empty()`, dan `.replaceWith()`. |
| **Events (Dropdown & Checkbox)** | *Listener* `.on('change', ...)` pada `<select id="jenis-evidence">`, `<select id="filter-status-hr">`, serta *checkbox* reimbursement dan *sharing session*. |
| **Animations & Effects** | Penerapan `.slideDown()`, `.slideUp()`, `.slideToggle()`, `.fadeIn()`, dan `.fadeOut()` pada panel kondisional, kartu pengajuan, dan notifikasi status. |
| **AJAX & JSON Processing** | Menggunakan `$.ajax()` metode `GET` untuk memuat data JSON dari server dan mem-parsing objek respons ke dalam kartu DOM. |
| **AJAX Form Submission** | Menggunakan `$form.serialize()` dan `$.ajax()` metode `POST` untuk mengirim data formulir tanpa *page reload*. |
| **Dealing with Cache Issues** | Mengaktifkan parameter `cache: false` pada konfigurasi `$.ajax()` (menambahkan *query string* timestamp unik `&_=...`) untuk mencegah browser menggunakan respons cache lama. |

---

## Akun Simulasi untuk Pengujian

Gunakan akun berikut (atau klik tombol isi otomatis di halaman login) untuk menguji perpindahan data dari sisi **Karyawan** ke sisi **HR Reviewer**:

| Peran | Nama | Email | Kata Sandi |
| :--- | :--- | :--- | :--- |
| **Karyawan** | Raka Pratama | `raka.pratama@corp.id` | `emp2026` |
| **Karyawan** | Siti Rahmawati | `siti.rahmawati@corp.id` | `emp2026` |
| **HR Reviewer** | Nadia Kusuma | `nadia.kusuma@corp.id` | `hr2026` |

---

## Cara Menjalankan Proyek

### Menjalankan Secara Lokal
1. Clone atau unduh repository ini:
   ```bash
   git clone https://github.com/username-anda/nama-repository-anda.git
   ```
2. Buka file `index.html` langsung menggunakan browser modern (Chrome, Firefox, Edge, atau Safari). Pastikan koneksi internet aktif untuk memuat CDN jQuery 2.2.4 dan simulasi endpoint JSONPlaceholder.

### Hosting Live Demo dengan GitHub Pages
1. Unggah `index.html` dan `README.md` ke branch `main` repository GitHub Anda.
2. Buka menu **Settings** > **Pages** pada repository tersebut.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**, lalu atur branch ke `main` dan folder `/ (root)`.
4. Klik **Save** dan tunggu beberapa saat hingga tautan *live demo* aktif untuk dilampirkan sebagai bukti penyelesaian kursus.

---

## Struktur File

```text
.
├── index.html    # Aplikasi utama (HTML5, CSS3, dan jQuery 2.2.4)
└── README.md     # Dokumentasi proyek & pemetaan silabus kursus
```
