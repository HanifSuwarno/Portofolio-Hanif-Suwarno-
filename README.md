# Portofolio Ahmad Hanif Suwarno — Siap GitHub Pages

Website portofolio satu halaman (*single-page scroll*) dengan navigasi lengkap: **About Me**, **Education**, **Work Experience**, **Projects**, **Certification**, dan **Contact** (plus bagian **Organization Experience**).

## Struktur File

- `index.html` — Halaman utama portofolio sesuai desain referensi (HTML + Tailwind CSS CDN + JavaScript interaktif tanpa perlu proses *build*).
- `assets/CV-Ahmad-Hanif-Suwarno.pdf` — File CV terlampir yang terhubung langsung dengan tombol **Unduh CV** pada bagian *About Me* dan *Contact*.
- `assets/avatar-fallback.svg` — Gambar cadangan lokal jika URL foto profil eksternal gagal dimuat.
- `.nojekyll` — Menandakan ke GitHub Pages agar menyajikan file statis apa adanya.
- `README.md` — Panduan publikasi ke GitHub Pages.

## Fitur Utama

1. **Header Sticky & Scroll Otomatis**: Header tetap berada di atas saat halaman di-scroll, otomatis menggulir ke bagian yang diklik (*About Me*, *Education*, *Work Experience*, *Projects*, *Certification*, *Contact*), dan menyorot menu aktif.
2. **About Me & 6 Sorotan Utama**: Ringkasan pencapaian dari *Work Experience*, *Projects*, dan *Certification* dengan filter kategori (*Semua*, *Work Experience*, *Projects*, *Certification*).
3. **Work Experience & Projects Interaktif**: Mengklik kartu pada *Work Experience* atau *Projects* akan otomatis berpindah ke kartu sorotan terkait pada bagian *About Me* dan menyorotnya.
4. **Certification Statis**: Ditampilkan sebagai kartu arsip statis (tidak dapat diklik menuju sorotan).
5. **Contact & CV Terhubung Langsung**:
   - WhatsApp: `https://wa.me/6281259359143` (`081259359143`)
   - Instagram: `https://www.instagram.com/ahmad.hanifff/` (`@ahmad.hanifff`)
   - Email: `mailto:ahmadhanifswrn3@gmail.com`
   - LinkedIn: `https://www.linkedin.com/in/ahmad-hanif-suwarno-hc/`
   - CV: `assets/CV-Ahmad-Hanif-Suwarno.pdf`

## Cara Deploy ke GitHub Pages

### Opsi 1: Unggah Langsung lewat Website GitHub (Tanpa Git CLI)
1. Buat repositori baru di GitHub (misalnya `username.github.io` atau `portofolio`).
2. Klik **Add file** → **Upload files**, lalu seret seluruh isi folder ini (`index.html`, `.nojekyll`, `README.md`, dan folder `assets/` beserta `CV-Ahmad-Hanif-Suwarno.pdf`).
3. Klik **Commit changes**.
4. Buka **Settings** → **Pages**, pilih **Deploy from a branch**, branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Website portofolio siap diakses di tautan GitHub Pages Anda.

### Opsi 2: Menggunakan Git CLI
```bash
git init
git add .
git commit -m "Deploy portofolio Ahmad Hanif Suwarno"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```
Lalu aktifkan GitHub Pages pada **Settings → Pages** di repositori GitHub Anda.
