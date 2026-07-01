# Panduan Jadikan "Tools Pembuatan Kontrak" Aplikasi di HP & PC (GitHub Pages — GRATIS)

Tujuan: menaruh aplikasi di sebuah alamat web gratis (GitHub Pages), lalu **Install** ke HP/PC.
Semua dilakukan lewat **website saja** — tidak perlu instal program atau mengetik perintah.
Estimasi waktu: ± 10 menit. Biaya: **Rp0 (gratis selamanya).**

Siapkan dulu: ekstrak file **Tools_Kontrak_PWA.zip** sehingga kamu punya file-file ini
(harus jadi file lepas, BUKAN di dalam zip):

- index.html
- manifest.webmanifest
- service-worker.js
- icon-192.png, icon-512.png, icon-512-maskable.png, icon-180.png
- .nojekyll
- CARA-INSTALL.txt (boleh ikut, boleh tidak)

---

## BAGIAN 1 — Buat Akun GitHub (sekali saja)

1. Buka **https://github.com**
2. Klik **Sign up** (Daftar).
3. Isi email, buat password, dan username (misal: `harzdigital`).
   - Username ini nanti jadi bagian alamat aplikasimu.
4. Selesaikan verifikasi, lalu masuk (Sign in).

> Sudah punya akun GitHub? Lewati bagian ini.

---

## BAGIAN 2 — Buat "Repository" (tempat menaruh file)

1. Setelah login, klik tanda **+** di kanan atas → **New repository**.
2. **Repository name:** ketik `tools-kontrak` (boleh nama lain, huruf kecil & tanpa spasi).
3. Pilih **Public** (wajib, supaya bisa dibuka di HP).
4. Biarkan opsi lain kosong. Klik **Create repository**.

---

## BAGIAN 3 — Upload File Aplikasi

1. Di halaman repository yang baru dibuat, cari tulisan
   **"uploading an existing file"** lalu klik.
   (Atau klik tombol **Add file** → **Upload files**.)
2. **Seret SEMUA file** dari folder hasil ekstrak tadi ke area upload
   (index.html, manifest.webmanifest, service-worker.js, semua icon-*.png, dan .nojekyll).
   - Pastikan **index.html ikut ter-upload** dan berada di tingkat paling atas.
   - Kalau file `.nojekyll` tidak terlihat di komputer, abaikan saja — tidak wajib.
3. Tunggu sampai semua file selesai naik (ada tanda centang).
4. Scroll ke bawah, klik tombol hijau **Commit changes**.

---

## BAGIAN 4 — Nyalakan GitHub Pages

1. Di repository, klik menu **Settings** (ikon gerigi, di kanan atas daftar menu).
2. Di kolom kiri, klik **Pages**.
3. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Di **Branch**, pilih **main** dan folder **/ (root)**. Klik **Save**.
5. Tunggu **1–3 menit** (GitHub sedang menyiapkan). Refresh halaman ini.
6. Akan muncul tulisan:
   **"Your site is live at https://USERNAME.github.io/tools-kontrak/"**
   - Itulah **alamat aplikasimu**. Klik **Visit site** untuk mencoba.

> Kalau belum muncul, tunggu 1–2 menit lagi lalu refresh. Wajar agak lambat saat pertama.

---

## BAGIAN 5 — Install ke HP

### Android (Chrome)
1. Buka alamat `https://USERNAME.github.io/tools-kontrak/` di **Chrome**.
2. Ketuk menu **⋮** (tiga titik kanan atas).
3. Pilih **Install app** atau **Tambahkan ke Layar Utama** → **Install**.
4. Ikon "Tools Pembuatan Kontrak" muncul di layar HP. Buka dari ikon itu — jalan seperti aplikasi biasa & bisa offline.

### iPhone / iPad (Safari)
1. Buka alamatnya di **Safari**.
2. Ketuk tombol **Share** (kotak dengan panah ke atas).
3. Pilih **Add to Home Screen** → **Add**.
4. Ikon "Tools Pembuatan Kontrak" muncul di layar.

---

## BAGIAN 6 — Install ke PC (opsional)

1. Buka alamatnya di **Chrome** atau **Edge**.
2. Lihat ujung kanan address bar → klik ikon **Install** (layar dengan panah ke bawah),
   atau menu **⋮** → **Install Tools Pembuatan Kontrak**.
3. Aplikasi terpasang dengan jendela & ikon sendiri (ada di Start Menu).

---

## (BONUS) Mau jadi file .APK untuk Android?

Setelah alamat di Bagian 4 aktif:
1. Buka **https://www.pwabuilder.com**
2. Tempel alamat `https://USERNAME.github.io/tools-kontrak/` → klik **Start**.
3. Pilih **Android** → **Generate Package** → unduh paketnya (berisi file **.apk**).
4. Pindahkan .apk ke HP, buka, lalu **Install** (aktifkan "Install dari sumber tidak dikenal" bila diminta).

Gratis, dan hasilnya aplikasi Android sungguhan.

---

## Cara Update Aplikasi Nanti

Kalau ada versi baru dari HARZCORP:
1. Buka repository → klik file lama (mis. index.html) → ikon **pensil (Edit)** → atau **Add file → Upload files** untuk menimpa.
2. **Commit changes.**
3. Tunggu ±1 menit, aplikasi di HP/PC otomatis ikut ter-update saat dibuka.

---

## Kalau Ada Masalah

- **Halaman kosong / 404:** pastikan **index.html** ada di tingkat paling atas repository (bukan di dalam subfolder), dan repository **Public**.
- **Tombol Install tidak muncul:** tunggu beberapa menit, lalu **refresh**. Pastikan alamat memakai **https://** (GitHub Pages otomatis https).
- **Ikon belum muncul/aneh:** tutup browser dan buka alamatnya sekali lagi (browser perlu memuat ikon).

Butuh bantuan? Hubungi HARZCORP:
**harzdigitalsolution@gmail.com** · Instagram **@harz.digital**
