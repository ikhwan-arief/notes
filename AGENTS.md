# Panduan Kerja Repositori `notes` (Marginalia)

Repositori ini adalah blog catatan publik **Marginalia** (*Notes on AI, Code & Everyday Workflows*) yang dipublikasikan melalui GitHub Pages di `https://ikhwan-arief.github.io/notes/`.

## Prinsip & Aturan Penulisan Artikel

1. **Format & Sasaran Pembaca**:
   - Gunakan format artikel blog yang informatif, edukatif, dan mudah dipahami pembaca publik umum lintas usia.
   - Hindari fokus yang terlalu sempit; gunakan contoh kasus sehari-hari yang relevan bagi pembaca umum (pengelolaan berkas, catatan belajar/kerja, proyek web sederhana, dan otomasi harian).
   - Sertakan studi kasus nyata, langkah pemakaian konkret, dan contoh *prompt* bila membahas alur kerja AI.
2. **Gaya Bahasa**:
   - **Dilarang menggunakan sapaan "Kamu" atau "Anda"** (termasuk akhiran "-mu"). Gunakan sudut pandang netral/orang ketiga (*pengguna*, *pembaca*, *seseorang*) atau kalimat pasif/impersonal.
3. **Diagram Mermaid**:
   - Semua diagram Mermaid wajib memakai latar belakang **putih bersih (`#ffffff`)** dengan blok `%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', ...}}}%%`.
   - Pada `sequenceDiagram`, hindari penggunaan `activate`/`deactivate` di dalam blok percabangan `alt`/`else` agar tidak memicu error render Mermaid.
4. **Estetika & Tema**:
   - Pertahankan desain **Researcher / Akademik sederhana** tanpa ornamen berlebihan: latar putih (`#ffffff`), permukaan halus (`#f9f9f9`), teks `#222222`, aksen biru navy (`#1b365d`), serta font **Newsreader** (judul), **Inter** (isi), dan **JetBrains Mono** (kode).
5. **Domain**:
   - Jangan mengubah atau memakai *root domain* `ikhwan-arief.github.io`; blog ini berjalan sebagai *project site* di `/notes/`.

## Alur Penerbitan Catatan Baru

1. Buat berkas Markdown baru di `_posts/YYYY-MM-DD-judul-singkat.md`.
2. Sertakan *front matter* YAML di bagian atas:
   ```yaml
   ---
   layout: post
   title: "Judul Artikel"
   description: "Ringkasan singkat untuk beranda, SEO, dan pratinjau media sosial."
   date: YYYY-MM-DD HH:MM:SS +0700
   tags:
     - Topik1
     - Topik2
   ---
   ```
3. **Aturan Wajib Waktu Publikasi (`date`)**:
   - **Dilarang menulis `date` di masa depan** (meski hanya selisih beberapa menit dari waktu lokal saat *push*). Secara bawaan, Jekyll di GitHub Pages menggunakan `future: false` dan akan **melewati (tidak menerbitkan) artikel** jika nilai `date` lebih besar daripada waktu *build* server.
   - Selalu gunakan waktu lokal saat ini atau **mundurkan 5–10 menit** dari waktu lokal `+0700` saat menyusun/memperbarui naskah (contoh: jika waktu lokal `08:40 +0700`, tulis `08:30:00 +0700`).
   - Pastikan tanggal pada nama berkas (`YYYY-MM-DD-...`) konsisten dengan tanggal pada kolom `date`.
4. Commit dan `git push origin main` agar GitHub Pages otomatis membangun dan menerbitkan halaman terbaru, lalu pastikan URL artikel mengembalikan `HTTP 200` (bukan `404`).
