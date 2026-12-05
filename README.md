# Portofolio Arif Jaksana Telaumbanua

Situs portofolio statis (HTML, CSS, JavaScript) tanpa build tool, siap dipublikasikan lewat GitHub Pages.

## Struktur

```
index.html                 Seluruh konten halaman
assets/css/style.css       Gaya, termasuk mode gelap otomatis
assets/js/main.js          Menu mobile dan tahun footer
assets/img/favicon.svg     Ikon situs
.github/workflows/pages.yml  Deploy otomatis ke GitHub Pages
profile-README.md          Isi untuk README profil GitHub
```

## Menjalankan lokal

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Publikasi (GitHub Pages)

1. Buat repo baru di GitHub, lalu unggah seluruh isi folder ini ke branch `main`:
   ```bash
   git init && git add . && git commit -m "Portofolio awal"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
2. Buka **Settings > Pages**, pada **Source** pilih **GitHub Actions**.
3. Setiap `git push` ke `main` akan men-deploy ulang. Alamat situs: `https://USERNAME.github.io/NAMA-REPO/`.

## README profil GitHub

Buat repo publik bernama persis sama dengan username (`USERNAME/USERNAME`), lalu salin isi `profile-README.md` ke `README.md` repo tersebut.

## Menambah proyek

Di `index.html`, ganti blok `<div class="empty">` pada section `#proyek` dengan:

```html
<article class="project">
  <h3>Nama proyek</h3>
  <p class="meta">Alat yang dipakai, misalnya FortiGate, Packet Tracer</p>
  <p>Satu atau dua kalimat tentang tujuan dan hasilnya.</p>
  <p><a href="https://github.com/USERNAME/REPO-PROYEK">Lihat di GitHub</a></p>
</article>
```

Tambahkan juga gaya `.project` di `style.css` bila ingin tampilan kartu. Contoh proyek yang cocok untuk pemula keamanan jaringan: dokumentasi lab firewall, diagram topologi jaringan, atau catatan konfigurasi (tanpa data sensitif perusahaan).

## Catatan privasi

Tanggal lahir, nomor HP, dan alamat dari CV sengaja tidak dimuat karena repo ini publik. Hanya email yang ditampilkan. Hapus bagian email di `index.html` dan `profile-README.md` bila tidak ingin dipublikasikan.

## Perbaikan dari CV

- Poin pengalaman Tundreheni Hill yang tertulis ganda digabung menjadi satu.
- Alamat yang tercantum adalah alamat kantor, jadi tidak ditampilkan.
- Ditambahkan meta SEO, mode gelap, navigasi keyboard, dan dukungan `prefers-reduced-motion`.

## Lisensi

Konten pribadi, seluruh hak dilindungi. Silakan gunakan struktur kodenya sebagai referensi.
