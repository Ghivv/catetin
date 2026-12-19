# Catetin v1 — Spesifikasi Final (MVP)

> Dokumen ini adalah acuan tunggal pengerjaan v1. Rujuk file ini (dan bagian spesifiknya) setiap kali meminta AI mengerjakan fitur.

## 1. Ringkasan

**Catetin** adalah aplikasi web pencatat pengeluaran untuk mahasiswa.

**Tujuan utama:** mencatat satu pengeluaran dalam **kurang dari 5 detik**.

**Masalah yang diselesaikan**
- Uang masuk mahasiswa tidak teratur (kiriman ortu, beasiswa, gaji part-time).
- Pengeluaran kecil tapi sering (makan, kopi, parkir, fotokopi, paket data).
- Aplikasi keuangan biasa terlalu ribet sehingga ditinggalkan.

## 2. Keputusan Umum

| Aspek | Keputusan |
|---|---|
| Target | Dipublikasikan untuk mahasiswa umum |
| Bahasa | Indonesia saja (UI, label, pesan validasi, copy); nama kode/tabel/kolom/variabel Bahasa Inggris |
| Mata uang | Rupiah (IDR) saja |
| Zona waktu | `Asia/Jakarta` (WIB) |
| Gaya tampilan | Ceria tapi minimalis, mobile-first (uji di lebar ~390px) |
| Stack | Laravel 13 (PHP 8.3–8.6) + Livewire Starter Kit resmi (Fortify: `registration`, `email-verification`) + Livewire 4 (bundel Alpine.js) + Tailwind CSS v4 + Flux UI + `laravel/socialite` |
| Testing | Pest |
| Database | MySQL atau PostgreSQL (produksi); SQLite (lokal) |
| Mode offline | Ditunda ke v2 |

## 3. Fitur v1 (MVP)

### 3.1 Autentikasi
- Registrasi dan login dengan email + password (Fortify built-in).
- Login dengan Google (`laravel/socialite`).
- Reset password dan rate limiting pada login.
- **Verifikasi email bersifat non-blocking:**
  - Email verifikasi tetap dikirim saat daftar manual, tetapi user **tidak** diblokir dari onboarding dan pencatatan agar target `< 1 menit` tercapai.
  - Tampilkan banner pengingat tipis + tombol *Kirim ulang* (ber-rate-limit) di Dashboard dan tab Akun selama `email_verified_at` masih kosong.
  - Middleware `verified` hanya dipasang untuk aksi sensitif (ubah email/password atau hapus akun).
- **Aturan akun Google:**
  - Kolom `users.password` dan `users.google_id` bersifat `nullable`.
  - Login Google otomatis mengisi `email_verified_at`.
  - Jika email Google yang terverifikasi cocok dengan akun manual yang sudah ada, tautkan `google_id` otomatis ke akun tersebut.
- Jangan tampilkan UI 2FA, passkeys, konfirmasi password, atau WorkOS.

### 3.2 Onboarding (2 langkah)
1. Isi **"Uang yang tersedia untuk bulan ini"** (boleh `0`).
   - Jika nominal `> 0`, simpan sebagai satu transaksi `income` bertanggal hari ini WIB (`source: lainnya`, `note: Saldo awal bulan ini`).
   - Jika nominal `0`, tidak membuat baris transaksi (menjaga validasi `min:1`).
   - Tandai selesai dengan mengisi `user_settings.onboarded_at`.
2. Langsung arahkan ke halaman input cepat pengeluaran (`/`).

Target: pengeluaran pertama tercatat dalam kurang dari 1 menit setelah daftar.

### 3.3 Input Cepat (halaman utama `/`)
- Kolom nominal (`inputmode="numeric"`, format Rupiah otomatis di client-side memakai Alpine.js tanpa library tambahan).
- Tombol kategori satu klik; urutan kategori dihitung **per user** berdasarkan frekuensi pemakaian 30 hari terakhir pada tabel `transactions` (fallback ke `categories.sort_order`).
- Tanggal otomatis hari ini WIB (`DATE`, bisa diubah tapi tidak wajib).
- Catatan opsional (`nullable`, maks. 255 karakter).
- Tombol Simpan; setelah simpan, form langsung reset dan siap untuk input berikutnya dalam `< 5 detik`.

### 3.4 Kategori Bawaan

Kategori bersifat global (tanpa `user_id`); kategori kustom tidak masuk v1. Semua ikon menggunakan Heroicons *outline* bawaan Flux UI.

| `sort_order` | Nama | Ikon (Heroicons) | Warna (Hex) |
|---|---|---|---|
| 1 | Makan | `cake` | `#EA580C` |
| 2 | Transport | `truck` | `#0284C7` |
| 3 | Kuliah/Tugas | `academic-cap` | `#4F46E5` |
| 4 | Kos | `home` | `#0F766E` |
| 5 | Pulsa/Data | `device-phone-mobile` | `#7C3AED` |
| 6 | Hiburan | `ticket` | `#DB2777` |
| 7 | Nongkrong | `chat-bubble-left-right` | `#D97706` |
| 8 | Lain-lain | `ellipsis-horizontal-circle` | `#64748B` |

*(Catatan: jika nanti ingin ikon berbeda seperti `utensils` untuk Makan, bisa diimpor opsional lewat `php artisan flux:icon`.)*

### 3.5 Pemasukan
- Dapat diakses lewat tab/toggle ringan di halaman `Catat` atau tombol `+ Tambah Pemasukan` dari Dashboard.
- Input: nominal (format Rupiah, min `1`), sumber (`kiriman`, `beasiswa`, `gaji_part_time`, `lainnya`), tanggal (default hari ini WIB, bisa diubah — termasuk ke tanggal 1 bulan depan jika kiriman akhir bulan diperuntukkan bagi bulan berikutnya), dan catatan opsional (maks. 255 karakter).
- Kolom `category_id` wajib bernilai `null`.

### 3.6 Dashboard
- **Rumus arus kas bulan berjalan murni** (tanggal 1 s.d. akhir bulan berjalan WIB):
  `Sisa uang bulan ini = SUM(pemasukan bulan ini) - SUM(pengeluaran bulan ini)`
- Reset otomatis setiap tanggal 1 (mulai dari Rp0 sampai ada pemasukan yang dicatat untuk bulan baru). Jika sisa bulan lalu masih ada, user cukup mencatatnya sebagai pemasukan di bulan baru.
- Jika bernilai minus, tampilkan `-Rp...` berwarna `#E11D48`.
- Sertakan tombol kecil **`+ Tambah Pemasukan`** di dekat angka *Sisa uang bulan ini*.
- Metrik lain yang ditampilkan:
  - Total pengeluaran hari ini (WIB).
  - Total pemasukan dan total pengeluaran bulan ini.
  - Grafik pengeluaran per kategori bulan berjalan: **donut SVG murni atau CSS `conic-gradient`** ditambah daftar legenda (nama kategori, nominal, persentase) di bawahnya — tanpa Chart.js.

### 3.7 Riwayat Transaksi
- Daftar pemasukan dan pengeluaran gabungan, urut dari terbaru (`transaction_date` desc, `created_at` desc).
- Edit dan hapus transaksi (soft delete).
- Filter berdasarkan rentang tanggal dan kategori.
- Pagination (atau infinite scroll).

### 3.8 PWA Dasar
- File statis `manifest.webmanifest`, meta tag mobile (`theme-color: #0F766E`), dan service worker minimal agar bisa di-install ke home screen.
- Ikon aplikasi PNG (`192x192` dan `512x512`) diletakkan di `public/icons/`.
- Tanpa cache sinkronisasi offline dan tanpa package PWA pihak ketiga.

### 3.9 Halaman Legal
- Route publik **Kebijakan Privasi** dan **Syarat Penggunaan** berbahasa Indonesia yang memperhatikan UU PDP.
- Wajib mencantumkan penggunaan Google OAuth, jenis data transaksi yang disimpan, serta hak hapus akun/data.
- Ditautkan dari halaman login/register dan tab Akun.
- *Sebelum menjalankan Langkah 10, cantumkan data pengelola resmi (nama pengelola/merek, email kontak resmi, dan domain produksi) di bagian ini agar AI tidak menulis teks tiruan.*

## 4. Di Luar Cakupan v1

Hal-hal berikut sengaja **tidak** dikerjakan di v1:
- Mode offline, IndexedDB, dan sinkronisasi
- Budget bulanan, kolom `monthly_allowance` terpisah, rollover saldo otomatis, dan "sisa uang per hari"
- Quick input teks natural (contoh: `kopi 15000`)
- Template pengeluaran berulang
- Export Excel/PDF
- Utang/patungan, target tabungan, pengingat, kartu ringkasan ekstra
- Kategori kustom, multi-bahasa, multi-mata-uang
- UI 2FA, passkeys, konfirmasi password, dan fitur Teams/Organisasi
- Chart.js / library grafik eksternal dan package PWA pihak ketiga

## 5. Panduan Desain & Navigasi

| Token | Nilai | Penggunaan |
|---|---|---|
| Primary | `#0F766E` (Teal-700) | Tombol utama, tab aktif, `theme-color` PWA (teks putih) |
| Primary Accent | `#14B8A6` (Teal-500) | Aksen interaktif ringan / hover / focus ring |
| Primary Tint | `#F0FDFA` (Teal-50) | Latar badge aktif / highlight lembut |
| Background | `#F8FAFC` (Slate-50) | Latar halaman |
| Surface / Card | `#FFFFFF` | Kartu, form, bottom navigation |
| Border | `#E2E8F0` (Slate-200) | Garis tepi kartu dan pemisah |
| Text Primary | `#0F172A` (Slate-900) | Judul, angka utama, teks isi |
| Text Secondary | `#475569` (Slate-600) | Label, tanggal, teks bantuan |
| Income | `#047857` (Emerald-700) | Angka dan penanda pemasukan |
| Expense | `#E11D48` (Rose-600) | Angka pengeluaran dan saldo minus |

- **Font:** `Plus Jakarta Sans`.
- **Navigasi bawah mobile (4 tab):** `Catat`, `Dashboard`, `Riwayat`, `Akun`.
- Setelah login dan onboarding, halaman `/` langsung membuka tab `Catat`.
- Tab `Akun` memuat profil, status/kirim ulang verifikasi email, ubah password (wajib `verified`), hapus akun (wajib `verified`), tautan halaman Legal, dan logout.

## 6. Prinsip Teknis

**Keamanan dan data**
- Setiap user hanya bisa mengakses dan memodifikasi datanya sendiri (Laravel Policy + query scoping per `user_id`).
- Nominal disimpan sebagai **`unsignedBigInteger`** (rupiah utuh, min `1`), bukan float atau decimal.
- Set `APP_TIMEZONE=Asia/Jakarta` dan simpan `transaction_date` sebagai `DATE` agar transaksi 00:00–07:00 WIB tidak bergeser hari.
- HTTPS wajib di produksi.
- Backup database terjadwal di produksi.

**Kesiapan untuk v2**
- Primary key `transactions` menggunakan **UUID**.
- Setiap transaksi memiliki `created_at`, `updated_at`, dan `deleted_at` (soft delete) agar sinkronisasi offline mudah ditambahkan di v2.

**Kualitas kode**
- Mobile-first: desain dan uji di layar lebar ~390px tanpa overflow horizontal.
- Validasi di sisi server untuk semua input.
- Test otomatis (Pest) minimal untuk: otorisasi data antar-user, perhitungan saldo bulan berjalan, validasi nominal/kategori, alur onboarding, dan input/filter/edit/hapus transaksi.

## 7. Rancangan Data

| Tabel | Kolom utama |
|---|---|
| `users` | `id`, `name`, `email`, `password` (nullable), `google_id` (nullable, unique), `email_verified_at` (nullable), `remember_token`, timestamps |
| `categories` | `id`, `name`, `icon`, `color`, `sort_order`, timestamps *(global, tanpa `user_id`)* |
| `transactions` | `id` (UUID, PK), `user_id` (FK), `type` (`income`/`expense`), `amount` (`unsignedBigInteger`), `category_id` (nullable FK; wajib `null` untuk `income`), `source` (nullable: `kiriman`, `beasiswa`, `gaji_part_time`, `lainnya`; wajib `null` untuk `expense`), `note` (nullable string, max 255), `transaction_date` (`DATE`), timestamps, `deleted_at` (soft delete) |
| `user_settings` | `id`, `user_id` (unique FK), `onboarded_at` (nullable timestamp), timestamps *(tanpa `starting_balance` dan `monthly_allowance`)* |

**Index tambahan wajib pada `transactions`:**
- `(user_id, transaction_date)`
- `(user_id, type, category_id)`

## 8. Urutan Pengerjaan (1 langkah = 1 sesi chat baru)

1. ✅ Setup environment manual: Laravel 13, Livewire Starter Kit (Fortify: `registration`, `email-verification`), `laravel/socialite`, Pest, SQLite, Laravel Boost (Antigravity: `guidelines`, `skills`, `mcp`).
2. Autentikasi (UI Bahasa Indonesia, rate limit login, login Google Socialite, verifikasi email non-blocking, reset password, tanpa UI 2FA/passkeys).
3. Migrasi database, model, factory, Policy, `APP_TIMEZONE=Asia/Jakarta`, dan `CategorySeeder` (8 kategori).
4. Halaman input cepat pengeluaran (`/`) + layout bottom nav 4 tab.
5. Pencatatan pemasukan.
6. Dashboard (arus kas bulan berjalan + donut SVG/CSS + tombol `+ Tambah Pemasukan`).
7. Riwayat transaksi (edit, soft delete, filter tanggal & kategori, pagination).
8. Onboarding (simpan nominal `> 0` sebagai transaksi `income` + set `onboarded_at`, redirect ke `/`).
9. PWA dasar (`manifest.webmanifest`, service worker minimal, meta `theme-color`).
10. Halaman legal (Kebijakan Privasi & Syarat Penggunaan sesuai UU PDP).
11. Pengujian penuh, polesan tampilan 390px, audit isolasi `user_id`, dan checklist deploy.

## 9. Kriteria Selesai v1

- [ ] User baru bisa daftar (manual atau Google) dan mencatat pengeluaran pertama dalam `< 1 menit` tanpa terblokir verifikasi email.
- [ ] Mencatat satu pengeluaran bisa dilakukan dalam `< 5 detik`.
- [ ] Arus kas bulan berjalan akurat (`Pemasukan bulan ini − Pengeluaran bulan ini = Sisa uang bulan ini`) dan reset tiap tanggal 1 WIB.
- [ ] User tidak bisa melihat, mengedit, atau menghapus data user lain (terbukti lewat test Pest).
- [ ] Tampilan nyaman di layar HP (~390px) dan bisa di-install sebagai PWA.
- [ ] Verifikasi email (banner + kirim ulang + middleware pada aksi sensitif), reset password, dan login Google berjalan.
- [ ] Halaman Kebijakan Privasi dan Syarat Penggunaan tersedia tanpa teks tiruan.
- [ ] Sudah berjalan di server produksi dengan HTTPS dan backup terjadwal.

## 10. Pekerjaan Non-Kode

- Cek ketersediaan domain (`catetin.id` / `catetin.com`).
- Amankan username Instagram dan TikTok.
- Cek nama di Google dan Play Store agar tidak bentrok dengan merek lain.
- Siapkan file ikon PNG `192x192` dan `512x512` di `public/icons/`.
- Siapkan kredensial Google Cloud OAuth (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`) dan layanan email (`MAIL_MAILER=log`/Mailtrap di lokal).
- Tentukan nama pengelola/merek, email kontak resmi, dan domain final untuk halaman legal UU PDP sebelum Langkah 10.