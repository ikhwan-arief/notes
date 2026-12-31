---
layout: post
title: "Dari Parser Lama Crossref ke Crossref XML Check di Browser"
description: "Catatan teknis membedah perilaku parser XML Crossref, menutup celah validasi pra-deposit di luar skema XSD, dan mengintegrasikan validator statis Crossref XML Check ke Journals Toolkit."
date: 2027-01-01 03:05:00 +0700
lang: id
tags:
  - Crossref
  - XML
  - OJS
  - Journals Toolkit
  - Web Statis
---

Pengelola jurnal yang memakai Open Journal Systems (OJS) hampir pasti pernah berhadapan dengan pesan galat saat mengirim berkas XML ke Crossref. Ketika ekspor XML dari OJS gagal didepositkan, langkah pertama yang biasa ditempuh adalah memeriksanya lewat halaman resmi [Crossref Metadata Quality Check](https://www.crossref.org/02publishers/parser.html).

Halaman tersebut memang membantu, tetapi cara kerjanya masih mewarisi pola formulir web lama. Ketika berkas XML dipilih lalu tombol `upload` ditekan, formulir mengirim permintaan `POST` ke `/XSDParse` di `www.crossref.org`. Server membalas dengan pengalihan `HTTP 302 Found` ke `https://apps.crossref.org/XSDParse`. Karena statusnya `302` (bukan `307` atau `308`), browser mengubah permintaan `POST` menjadi `GET` dan membuang berkas yang baru saja dipilih. Pengguna pun harus memilih ulang berkas yang sama untuk kedua kalinya di halaman tujuan agar validasi benar-benar berjalan.

Di luar soal formulir, ada jebakan kecil di halaman panduan tersebut. Contoh deklarasi `xsi:schemaLocation` di dalam blok kode halaman Crossref mengandung entitas spasi non-putus (`&nbsp;` / `U+00A0`) di antara URI namespace dan alamat berkas `.xsd`. Jika contoh itu disalin mentah ke dalam berkas XML, parser akan menolaknya karena spasi pemisah di XML harus berupa spasi ASCII biasa (`U+0020`).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#edf2f7', 'primaryTextColor': '#1b365d', 'primaryBorderColor': '#1b365d', 'lineColor': '#4a5568', 'secondaryColor': '#f7fafc', 'tertiaryColor': '#ffffff'}}}%%
flowchart LR
    A["parser.html<br/>(www.crossref.org)"] -->|"1. Klik upload (POST)"| B["/XSDParse<br/>(HTTP 302 Found)"]
    B -->|"2. Redirect jadi GET<br/>(berkas pertama terbuang)"| C["apps.crossref.org/XSDParse"]
    C -->|"3. Pilih & upload ulang"| D["Hasil Validasi HTML<br/>(Pesan mentah XSD)"]
```

Melihat celah itu, sebuah aplikasi web statis bernama [Crossref XML Check](https://ikhwan-arief.github.io/Journals_ToolKit/crossref-xml-check/) dibangun sebagai bagian dari [Journals Toolkit](https://ikhwan-arief.github.io/Journals_ToolKit/). Seluruh proses pemeriksaan berjalan di browser pengguna tanpa backend, tanpa login, dan tanpa mengirim berkas ke antrean deposit Crossref.

## Mengapa validasi XSD saja belum cukup

Parser bawaan Crossref memeriksa struktur dokumen terhadap skema XML Schema Definition (XSD). Pemeriksaan ini penting untuk memastikan urutan tag, atribut wajib, dan tipe data dasar sudah tepat. Namun di lapangan, berkas XML yang lolos 100 persen dari parser XSD masih sering ditolak saat masuk ke antrean deposit Crossref, atau menghasilkan kualitas metadata yang rendah di laporan partisipasi (*Participation Report*).

Alasannya sederhana: di mata XSD, banyak elemen penting seperti `<issn>`, `<ORCID>`, `<doi>`, atau `<resource>` hanya didefinisikan sebagai teks atau pola regex umum. XSD tidak menghitung apakah digit terakhir ISSN sudah benar secara matematis, tidak memeriksa apakah tanggal `2026-02-30` benar-benar ada di kalender, dan tidak tahu jika domain di `<resource>` ternyata masih mengarah ke `localhost`.

Untuk menutup celah tersebut, pemeriksaan di Crossref XML Check dibagi menjadi empat lapisan berurutan.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#edf2f7', 'primaryTextColor': '#1b365d', 'primaryBorderColor': '#1b365d', 'lineColor': '#4a5568', 'secondaryColor': '#f7fafc', 'tertiaryColor': '#ffffff'}}}%%
flowchart TD
    IN["Berkas .xml / Teks XML di Browser"] --> L1["1. XML Locator & Hygiene<br/>(BOM, control char, entitas HTML, baris/kolom)"]
    L1 --> L2["2. Validator XSD Lokal<br/>(Skema Crossref 4.3.6 sampai 5.5.0)"]
    L2 --> L3["3. Pemeriksaan Semantik Pra-Deposit<br/>(Checksum ISSN/ORCID/ROR, DOI ganda, URL, tanggal)"]
    L3 --> L4["4. Skor Kualitas & Sanitasi Aman<br/>(8 dimensi Participation Report + Auto-Fix diff)"]
```

## Hal yang diperbaiki dari parser lama

Beberapa kendala teknis pada alur kerja `parser.html` ditangani langsung di sisi klien:

* **Validasi sekali klik tanpa unggah ulang**: Berkas `.xml` (baik satu file maupun beberapa file sekaligus) langsung diproses di memori browser. Pengguna juga bisa menempelkan potongan teks XML ke editor tanpa perlu menyimpan berkas terlebih dahulu.
* **Katalog skema Crossref terbundel lokal**: Enam versi utama skema resmi Crossref (`4.3.6`, `4.4.2`, `5.3.0`, `5.3.1`, `5.4.0`, dan `5.5.0`) beserta modul pendampingnya (`JATS1`, `FundRef`, `AccessIndicators`, `Relations`, `ClinicalTrials`) dikompilasi menjadi berkas JSON ringan. Aplikasi dapat mendeteksi versi skema dari `xmlns` atau atribut `version` secara otomatis, bahkan jika atribut `xsi:schemaLocation` tertinggal.
* **Pelacakan baris dan petunjuk menu OJS**: Alih-alih hanya menampilkan kode teknis seperti `cvc-complex-type`, setiap temuan dilengkapi nomor baris dan kolom yang bisa diklik untuk melompat ke penampil kode XML, disertai petunjuk menu OJS tempat data tersebut harus diperbaiki (misalnya lokasi pengisian ISSN, ORCID, atau tanggal terbit isu).
* **Dukungan aturan CRediT pada Crossref 5.5.0**: Selain aturan XSD 1.0, validator ikut memeriksa aturan XSD 1.1 pada skema `5.5.0` terkait atribut `contributor_role` dan elemen `<role>` dengan kosakata `credit` atau `crossref`.

## Pemeriksaan semantik di luar jangkauan XSD

Agar berkas tidak tertahan di antrean deposit, validator menjalankan serangkaian pemeriksaan logika data setelah pembacaan struktur selesai:

1. **Validasi matematis pengenal (*checksum*)**: Menguji ISSN dengan algoritma Mod-11, ORCID dengan ISO 7064 Mod 11-2, dan ROR ID dengan ISO 7064 Mod 97-10. Aplikasi juga memberi peringatan jika P-ISSN dan E-ISSN diisi angka yang sama persis, atau jika ORCID masih memakai skema `http://` alih-alih `https://`.
2. **Kebersihan teks dan karakter tersembunyi**: Mendeteksi *Byte Order Mark* (UTF-8 BOM), karakter kontrol ilegal (sering terbawa saat menyalin abstrak dari PDF ke OJS), tanda `&` yang belum di-escape (`R&D`), serta entitas bernama HTML seperti `&eacute;` atau `&ndash;` yang sah di HTML tetapi menyebabkan galat fatal pada XML 1.0.
3. **Konsistensi internal *batch***: Memeriksa duplikasi DOI di dalam satu `<doi_batch>` (tanpa membedakan huruf besar/kecil), URL `<resource>` yang masih menunjuk ke `localhost` atau domain contoh, perbedaan domain antarartikel dalam satu berkas, tanggal kalender yang mustahil, dan rentang halaman terbalik (`first_page` lebih besar dari `last_page`).
4. **Verifikasi opsional ke API publik Crossref**: Karena bersifat sensitif terhadap privasi, berkas XML tidak pernah dikirim keluar secara otomatis. Namun bila pengguna menekan tombol *Run Live Crossref Registry Check*, aplikasi dapat menanyakan endpoint publik `api.crossref.org` (hanya baca) untuk mencocokkan judul jurnal yang terdaftar pada ISSN tersebut serta mengecek apakah `<timestamp>` di XML lebih baru dari deposit terakhir DOI yang sudah terdaftar.

## Skor kualitas metadata dan sanitasi otomatis

Lolos deposit saja belum tentu membuat metadata artikel mudah ditemukan oleh pengindeks. Karena itu, setiap artikel dalam berkas turut dinilai berdasarkan delapan dimensi yang dipantau pada Crossref Participation Report: ketersediaan abstrak JATS, ORCID penulis, URL lisensi (`AccessIndicators`), daftar pustaka (`<citation_list>`), afiliasi, ROR ID, URL PDF untuk Similarity Check, dan data pendanaan (`FundRef`).

Untuk kesalahan teknis yang aman diperbaiki mesin, tersedia tab **Auto-Fix & Export**. Fitur ini dapat menghapus BOM dan karakter kontrol ilegal, mengubah entitas HTML yang umum menjadi karakter UTF-8 (tanpa menyentuh isi blok `CDATA`), merapikan spasi liar di dalam tag pengenal, menyuntikkan atau membersihkan `xsi:schemaLocation` dari `&nbsp;`, serta memperbarui `<timestamp>` ke waktu UTC saat ini. Perubahan ditampilkan dalam bentuk *diff* baris demi baris sebelum diunduh sebagai XML bersih maupun laporan audit (Markdown, CSV, atau JSON).

## Cara menjalankan versi tunggal dan integrasinya

Aplikasi ini dibangun dalam dua tahap agar mudah dirawat. Versi tunggalnya dapat dijalankan langsung dari folder proyek menggunakan server statis sederhana tanpa instalasi paket runtime:

```bash
python3 -m http.server 8765
```

Setelah diuji di desktop maupun layar ponsel serta diverifikasi kesesuaian aturan XSD-nya terhadap `xmllint`, seluruh aset dan berkas skema diekspor ke direktori `docs/crossref-xml-check/` di repositori `Journals_ToolKit` menggunakan skrip ekspor otomatis. Dengan begitu, halaman portal dan bilah navigasi seluruh aplikasi di [Journals Toolkit](https://ikhwan-arief.github.io/Journals_ToolKit/) tetap seragam dan dapat langsung diakses secara publik melalui GitHub Pages.
