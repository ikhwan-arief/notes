# Marginalia

*Notes on AI, Code & Everyday Workflows* — dipublikasikan melalui GitHub Pages di https://ikhwan-arief.github.io/notes/.

## Struktur Repositori

- `_config.yml` — Konfigurasi Jekyll, metadata situs, serta plugin SEO (`jekyll-seo-tag`), RSS (`jekyll-feed`), dan `jekyll-sitemap`.
- `_layouts/default.html` — Kerangka utama dengan tema akademik sederhana berlatar putih bersih dan render otomatis diagram Mermaid.
- `_layouts/post.html` — Tata letak halaman artikel (judul, tanggal, estimasi waktu baca, tag, dan navigasi kembali).
- `_posts/` — Tempat menyimpan seluruh catatan/artikel dalam format Markdown.
- `index.html` — Halaman beranda yang menampilkan pengantar ringkas dan daftar catatan terbaru.
- `AGENTS.md` — Panduan konteks otomatis untuk asisten AI ketika membuka repositori ini di sesi baru.

## Menambah Artikel Baru

1. Buat berkas baru di folder `_posts/` dengan format nama:
   ```text
   _posts/YYYY-MM-DD-judul-singkat.md
   ```
2. Tambahkan *front matter* di bagian paling atas:
   ```yaml
   ---
   layout: post
   title: "Judul Artikel"
   description: "Ringkasan singkat untuk beranda, SEO, dan kartu pratinjau Facebook/LinkedIn."
   date: 2026-12-24 20:30:00 +0700
   tags:
     - AI
     - Notes
   ---
   ```
3. Tulis isi artikel dalam Markdown biasa. Blok kode ` ```mermaid ` otomatis dirender menjadi diagram berlatar putih bersih (`#ffffff`).
4. Simpan, lalu publikasikan ke GitHub:
   ```bash
   git add .
   git commit -m "Add note: Judul Artikel"
   git push origin main
   ```
