# SIMITNU Absen (QR + sinkron real-time Firebase)

Repo ini siap dipakai: upload semua isi folder ke GitHub, aktifkan Pages, lalu isi konfigurasi Firebase (langkah 1 sampai 4 di bawah).
Tanpa konfigurasi, aplikasi tetap jalan dalam mode lokal (hanya antar tab di satu browser).

## 1. Buat proyek Firebase (gratis, paket Spark)
1. Buka https://console.firebase.google.com → **Add project**.
2. **Build → Realtime Database → Create Database** (pilih lokasi Singapore, mode *locked*).
3. **Build → Authentication → Get started**, lalu aktifkan dua provider:
   - **Anonymous** (dipakai mahasiswa, otomatis)
   - **Email/Password** (dipakai dosen)

## 2. Pasang aturan keamanan
Realtime Database → tab **Rules** → hapus isinya → tempel isi `database.rules.json` → **Publish**.

## 3. Buat akun dosen dan jadikan admin
1. Authentication → **Users → Add user**: isi email dan kata sandi dosen.
2. Salin **User UID** akun itu.
3. Realtime Database → tab **Data** → tambahkan node:
   `admins` → `UID_DOSEN` = `true` (tipe boolean).
   Tambahkan satu entri per dosen.

## 4. Isi konfigurasi di index.html
Di bagian paling atas file, ubah baris ini:

    <script type="application/json" id="cfg">{"DB_URL":"","API_KEY":""}</script>

- `DB_URL`: salin dari Realtime Database (contoh `https://nama-proyek-default-rtdb.asia-southeast1.firebasedatabase.app`).
- `API_KEY`: Project settings → General → Web API Key.

Disarankan: di Google Cloud Console → APIs & Services → Credentials, batasi API key ke
`https://USERNAME.github.io/*` (HTTP referrers).

## 5. Upload ke GitHub Pages
Upload `index.html` ke repo, lalu Settings → Pages → branch `main`, folder `/root`.

- Mahasiswa: `https://USERNAME.github.io/NAMA-REPO/`
- Dosen: `https://USERNAME.github.io/NAMA-REPO/?dosen` (login email dan sandi dosen)
- Kelas terpisah: tambahkan `?ruang=tf101` di kedua tautan (dosen: `?dosen&ruang=tf101`).

## Yang dilindungi aturan keamanan
- Hanya admin (dosen) yang bisa membuka sesi dan membaca daftar hadir.
- Mahasiswa hanya bisa menulis absen untuk sesi yang sedang dibuka dan dalam 15 menit (+2 menit toleransi jam).
- Satu NIM hanya bisa tercatat sekali per sesi dan tidak bisa ditimpa.
- Mahasiswa hanya bisa membaca catatan miliknya sendiri, bukan milik orang lain.
- Format data divalidasi (NIM angka, jam, panjang nama) dan waktu tercatat memakai jam server.

## Batasan
- NIM dan nama diambil dari data KTM di aplikasi prototipe, belum diverifikasi lewat login mahasiswa.
  Untuk pemakaian resmi, hubungkan ke login SIMITNU asli (misalnya Firebase Auth dengan akun per mahasiswa).
- Kuota gratis Spark (1 GB data, 100 koneksi bersamaan) cukup untuk kelas biasa, tetapi 100 koneksi
  bersamaan bisa terlampaui bila banyak kelas berjalan serentak. Naikkan ke paket Blaze bila perlu.


simitnu.mobile.github.io
