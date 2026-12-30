---
layout: post
title: "Menyiapkan OJS dan Metadata Artikel Agar Ramah Google Search Console, Google Search, dan Google Scholar"
description: "Panduan teknis bagi pengelola jurnal OJS untuk menyiapkan plugin, metadata bibliografi citation_*, sitemap, dan pemantauan Google Search Console agar artikel baru cepat terindeks di Google Search dan Google Scholar—disertai studi kasus nyata AIJITL Universitas Andalas."
date: 2026-12-31 06:00:00 +0700
lang: id
image: /assets/images/metadata-ojs-gsc-scholar/05_gsc_url_inspection.png
tags:
  - OJS
  - Google Search Console
  - Google Scholar
  - Metadata Jurnal
  - Jurnal Ilmiah
  - SEO
---

Bagi pengelola jurnal ilmiah berbasis **Open Journal Systems (OJS)**, pekerjaan editorial tidak berhenti ketika sebuah nomor (*issue*) berhasil diterbitkan di web. Tantangan nyata berikutnya adalah memastikan setiap artikel yang baru terbit benar-benar **terlihat di Google Search** dan **terindeks utuh beserta metadatanya di Google Scholar**—karena dari kedua gerbang inilah mayoritas pembaca, peneliti, dan potensi sitasi datang.

Di lapangan, tidak sedikit pengelola jurnal mengeluhkan artikel baru yang butuh waktu berbulan-bulan untuk muncul di Google Scholar, atau bahkan gagal terindeks sama sekali dengan nama penulis terpotong, tahun terbit salah, atau tautan PDF yang tidak terbaca. Padahal, ketika fondasi teknis OJS ditata dengan benar dan kesehatan situsnya dipantau secara berkala melalui **Google Search Console (GSC)**, proses penemuan artikel oleh mesin pencari dapat berlangsung jauh lebih cepat dan terprediksi.

Sebagai bukti nyata, pada portal jurnal **Andalasian International Journal of Information Technology for Livelihood (AIJITL)** Universitas Andalas (`https://aijitl.lppm.unand.ac.id/`), artikel yang baru diterbitkan pada nomor terbitan terbaru sudah dirayapi dan masuk indeks Google Search hanya dalam hitungan **dua hari**, serta dapat ditemukan di **Google Scholar dalam waktu sekitar satu minggu** sejak tanggal terbit. Pemantauan di GSC membantu tim redaksi memastikan bahwa:

1. **Halaman artikel dan berkas PDF dapat diakses tanpa hambatan** oleh bot perayap Google (tidak terblokir `robots.txt`, firewall, atau error server 5xx/403).
2. **Sitemap OJS terbaca rutin** sehingga setiap terbitan baru segera masuk antrean perayapan tanpa menunggu tautan eksternal.
3. **URL kanonikal (*canonical*) bersih dan konsisten**, sehingga tidak terjadi pemecahan sinyal antara versi `http`/`https`, `www`/non-`www`, atau duplikasi parameter URL.
4. **Metadata bibliografi (`citation_*` dan Dublin Core) benar-benar hadir di HTML** yang diterima perayap, sehingga Google Scholar dapat mengekstrak judul, penulis, afiliasi, tanggal terbit, DOI, daftar pustaka, dan berkas PDF secara presisi.

Catatan ini merupakan kelanjutan langsung dari panduan sebelumnya mengenai [Mendaftarkan dan Memverifikasi Jurnal OJS di Google Search Console Tanpa Akses Server]({{ '/2026/12/27/verifikasi-ojs-di-google-search-console-tanpa-akses-server/' | relative_url }}). Setelah situs jurnal terverifikasi di GSC, dokumen teknis berikut memaparkan langkah demi langkah mempersiapkan OJS, menata metadata artikel, serta membaca laporan GSC menggunakan tangkapan layar aktual dari properti `https://aijitl.lppm.unand.ac.id/`.

### Daftar Isi

1. [Bagian 1: Hubungan OJS, Google Search Console, Google Search, dan Google Scholar](#bagian-1-hubungan-ojs-google-search-console-google-search-dan-google-scholar)
2. [Bagian 2: Persiapan Fondasi Teknis di Dasbor OJS](#bagian-2-persiapan-fondasi-teknis-di-dasbor-ojs)
3. [Bagian 3: Anatomi Metadata Artikel OJS untuk Google Scholar (`citation_*`)](#bagian-3-anatomi-metadata-artikel-ojs-untuk-google-scholar-citation_)
4. [Bagian 4: Mengirim dan Memvalidasi Sitemap OJS di Google Search Console](#bagian-4-mengirim-dan-memvalidasi-sitemap-ojs-di-google-search-console)
5. [Bagian 5: Membaca Laporan Pengindeksan Halaman (*Indexing → Pages*)](#bagian-5-membaca-laporan-pengindeksan-halaman-indexing--pages)
6. [Bagian 6: Menguji Artikel Secara Langsung dengan *URL Inspection*](#bagian-6-menguji-artikel-secara-langsung-dengan-url-inspection)
7. [Bagian 7: Memantau *Crawl Stats* dan Keterbacaan PDF untuk Google Scholar](#bagian-7-memantau-crawl-stats-dan-keterbacaan-pdf-untuk-google-scholar)
8. [Bagian 8: Checklist Rutin Pengelola Jurnal dan Pemecahan Masalah](#bagian-8-checklist-rutin-pengelola-jurnal-dan-pemecahan-masalah)

---

## Bagian 1: Hubungan OJS, Google Search Console, Google Search, dan Google Scholar

Satu miskonsepsi yang sering ditemui di kalangan pengelola jurnal adalah menganggap Google Search Console sebagai dasbor langsung milik Google Scholar. Secara arsitektur, **Google Search Console memantau pengindeksan Google Search (pencarian web umum)**—Google Scholar tidak menyediakan panel Search Console tersendiri.

Meskipun demikian, kedua layanan tersebut bergantung pada fondasi teknis situs yang sama. Ketika sebuah situs OJS mengalami masalah perayapan di GSC—seperti error server 5xx, pemblokiran firewall, `robots.txt` yang keliru, *redirect* berlapis, atau URL duplikat—perayap Google Scholar pun akan mengalami hambatan yang sama.

Dengan kata lain, **sehat dan terindeks di GSC adalah syarat perlu (*necessary condition*), sedangkan kelengkapan metadata bibliografi dan keterbacaan PDF di OJS adalah syarat cukup (*sufficient condition*) agar artikel masuk dan tampil rapi di Google Scholar.**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#edf2f7', 'primaryTextColor': '#1b365d', 'primaryBorderColor': '#1b365d', 'lineColor': '#4a5568', 'secondaryColor': '#f7fafc', 'tertiaryColor': '#ffffff'}}}%%
flowchart TD
    A["1. Redaksi Mengisi Metadata & Mengunggah PDF di OJS"] --> B["2. OJS Merender Halaman Artikel (/article/view/...)<br/>+ Meta Tag citation_* & DC.* + Sitemap XML"]
    B --> C["3. Googlebot Merayapi Sitemap, Halaman Artikel, & PDF"]
    C --> D["4. Terpantau di Google Search Console<br/>(Sitemaps, Pages, URL Inspection, Crawl Stats)"]
    D --> E["5a. Indeks Google Search<br/>(Penemuan Organik Web Umum)"]
    D --> F["5b. Verifikasi Bibliografi Google Scholar<br/>(Tag citation_*, Kesesuaian Teks PDF, Referensi)"]
    F --> G["6. Artikel & Sitasi Muncul di Google Scholar<br/>(Kasus AIJITL: ~1 Minggu Sejak Terbit)"]
```

Pada halaman **Overview** di Google Search Console, pengelola jurnal dapat langsung melihat ringkasan kesehatan awal situs: performa klik pencarian organik (*Performance*), rasio halaman terindeks terhadap halaman belum terindeks (*Indexing*), serta kesiapan protokol keamanan **HTTPS** pada bagian *Experience*.

![Tampilan Overview Google Search Console untuk properti AIJITL Universitas Andalas]({{ '/assets/images/metadata-ojs-gsc-scholar/01_gsc_overview.png' | relative_url }})

Pada tangkapan layar *Overview* AIJITL di atas (per 28 Desember 2026, sehari setelah properti diverifikasi), GSC langsung merekam **158 halaman terindeks** (*indexed pages*), **116 halaman belum terindeks** (*not indexed pages*), serta status **HTTPS aktif penuh (33 halaman HTTPS, 0 non-HTTPS)**. Data awal seperti ini menjadi garis dasar (*baseline*) yang sangat penting sebelum tim redaksi melakukan evaluasi lebih rinci.

---

## Bagian 2: Persiapan Fondasi Teknis di Dasbor OJS

Sebelum mengharapkan hasil optimal di GSC dan Google Scholar, pengelola jurnal dengan peran **Journal Manager** perlu memastikan enam pengaturan fondasi berikut di OJS (contoh mengacu pada OJS 3.3.x):

### 1. Aktifkan Plugin Indeksasi Bawaan
Masuk ke menu **Website Settings → Plugins → Installed Plugins**, lalu pastikan dua plugin *Generic Plugins* berikut dalam keadaan **aktif (dicentang)**:
* **Google Scholar Indexing Plugin**: Plugin terpenting untuk Google Scholar. Plugin inilah yang otomatis menyuntikkan serangkaian tag `<meta name="citation_..." />` (standar *Highwire Press*) ke bagian `<head>` setiap halaman artikel.
* **Dublin Core Indexing Plugin**: Menyuntikkan metadata standar `<meta name="DC...." />` sebagai pelengkap dan *fallback* bagi berbagai pengindeks repositori dan perpustakaan digital.

### 2. Pastikan Tema OJS Tidak Menghapus `{$additionalHeadData}`
Banyak jurnal memasang tema kustom (*custom theme*) atau memodifikasi berkas `header.tpl` demi tampilan visual. Kesalahan yang sering tidak disadari adalah terhapusnya baris variabel `{$additionalHeadData}` di dalam tag `<head>` template tema. Jika variabel ini hilang, **plugin Google Scholar tetap terlihat aktif di dasbor OJS, tetapi tag `citation_*` tidak pernah tercetak di HTML halaman artikel.** Cara memverifikasinya dibahas pada Bagian 3.

### 3. Gunakan URL Semantik (*Custom URL Path*) yang Konsisten
Pada OJS 3.3+, pengelola jurnal dapat mengisi kolom **URL Path** pada tab **Publication → Identifiers / Issue** agar URL artikel tidak hanya berupa angka ID mentah (`/article/view/42`), melainkan berbentuk *slug* deskriptif, misalnya:

```text
https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/view/computational-intelligence-physical-laws-thermal-engineering
```

Keuntungan penggunaan *URL Path* semantik yang konsisten sejak awal terbit:
* Membantu Google Search memahami konteks topik artikel langsung dari struktur URL.
* Menghindari perubahan URL di kemudian hari (perubahan URL pasca-terbit tanpa *redirect 301* akan memecah indeks Google Search dan menghapus rekam jejak sitasi Google Scholar).

### 4. Pastikan `robots.txt` Tidak Memblokir Halaman Artikel maupun Unduhan PDF
Periksa berkas `https://<domain-jurnal>/robots.txt`. Konfigurasi yang sehat cukup membatasi direktori internal seperti `/cache/`, sebagaimana diterapkan pada AIJITL:

```text
User-agent: *
Disallow: /cache/
```

Hindari menambahkan aturan `Disallow: /index.php/*/article/download/` atau memblokir ekstensi `.pdf`, karena Google Scholar **wajib** dapat mengunduh dan membaca berkas PDF artikel untuk verifikasi isi dan ekstraksi daftar pustaka.

### 5. Pastikan Protokol HTTPS Tunggal dan Tag *Canonical* Aktif
Pastikan seluruh situs jurnal berjalan di atas `https://` tanpa konten campuran (*mixed content*) dan halaman artikel mencetak tag `<link rel="canonical" ...>` yang menunjuk pada alamat utama halaman artikel tersebut.

### 6. Pastikan PDF Dapat Diunduh Langsung Tanpa *Login Wall* atau Tantangan Bot
Google Scholar mensyaratkan tautan pada `citation_pdf_url` mengembalikan berkas PDF secara langsung dengan kode status `HTTP 200 OK` dan header `Content-Type: application/pdf`—bukan dialihkan ke halaman login, halaman *iframe* penampil PDF semata, atau dihadang tantangan JavaScript/CAPTCHA dari firewall/WAF.

---

## Bagian 3: Anatomi Metadata Artikel OJS untuk Google Scholar (`citation_*`)

Ketika **Google Scholar Indexing Plugin** dan **Dublin Core Indexing Plugin** aktif serta entri metadata di OJS diisi secara disiplin, halaman artikel akan menghasilkan struktur `<head>` yang sangat kaya bagi mesin pencari.

Berikut adalah cuplikan **keluaran HTML aktual** dari salah satu artikel yang baru terbit pada portal OJS 3.3.0.23 AIJITL (`https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/view/computational-intelligence-physical-laws-thermal-engineering`):

```html
<meta name="generator" content="Open Journal Systems 3.3.0.23" />
<meta name="gs_meta_revision" content="1.1"/>
<meta name="citation_journal_title" content="Andalasian International Journal of Information Technology for Livelihood"/>
<meta name="citation_journal_abbrev" content="Andalasian Int. J. Inf. Technol. Livelihood"/>
<meta name="citation_issn" content="2797-9660"/>
<meta name="citation_author" content="Azridjal Aziz"/>
<meta name="citation_author_institution" content="Department of Mechanical Engineering, Universitas Riau, Pekanbaru, Riau, Indonesia"/>
<meta name="citation_author" content="Rahmat Iman Mainil"/>
<meta name="citation_author_institution" content="Department of Mechanical Engineering, Universitas Riau, Pekanbaru, Riau, Indonesia"/>
<meta name="citation_title" content="Reconciling Computational Intelligence with Physical Laws in Thermal Engineering"/>
<meta name="citation_language" content="en"/>
<meta name="citation_date" content="2026/12/26"/>
<meta name="citation_volume" content="3"/>
<meta name="citation_issue" content="2"/>
<meta name="citation_firstpage" content="181"/>
<meta name="citation_lastpage" content="195"/>
<meta name="citation_doi" content="10.25077/aijitl.v3.n2.p181-195.2026"/>
<meta name="citation_abstract_html_url" content="https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/view/computational-intelligence-physical-laws-thermal-engineering"/>
<meta name="citation_keywords" xml:lang="en" content="computational intelligence"/>
<meta name="citation_keywords" xml:lang="en" content="thermal engineering"/>
<meta name="citation_pdf_url" content="https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/download/computational-intelligence-physical-laws-thermal-engineering/14"/>
<meta name="citation_reference" content="F. Succetti, M. Panella, ... https://doi.org/10.1109/ACCESS.2025.3615454."/>
<link rel="canonical" href="https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/view/computational-intelligence-physical-laws-thermal-engineering">
```

### Pemetaan Kolom Input OJS ke Tag Metadata Google Scholar

Agar tim editor dan *copyeditor* memiliki acuan baku sebelum menekan tombol **Publish**, tabel berikut merangkum pemetaan setiap tag utama, sumber isiannya di OJS, serta kesalahan umum yang wajib dihindari:

| Tag Meta HTML | Sumber Isian di Dasbor OJS | Standar Penulisan yang Benar | Kesalahan Umum yang Merusak Indeks |
| :--- | :--- | :--- | :--- |
| `citation_title` | *Publication → Title & Abstract* | *Title Case* atau *Sentence case* yang persis sama dengan judul di PDF | Ditulis **HURUF KAPITAL SEMUA** (*ALL CAPS*) atau berbeda kata dengan judul di halaman 1 PDF |
| `citation_author` | *Publication → Contributors* | Satu entri per penulis; pisahkan *Given Name* dan *Family Name* dengan benar | Menyisipkan gelar (`Dr.`, `Prof.`, `S.T.`, `M.Kom.`), menaruh semua penulis dalam 1 kolom, atau menukar urutan nama |
| `citation_author_institution` | *Contributors → Affiliation* | Nama departemen/institusi resmi yang ringkas dan konsisten | Kosong, berisi alamat email, atau berisi nomor HP |
| `citation_date` | *Publication → Issue / Publication Date* | Format standar `YYYY/MM/DD` (dihasilkan otomatis dari tanggal terbit valid) | Tanggal kosong, tanggal masa depan yang terlalu jauh, atau berbeda tahun dengan nomor *issue* |
| `citation_journal_title` & `citation_issn` | *Journal Settings → Masthead* | Nama resmi jurnal dan e-ISSN/p-ISSN valid (`XXXX-XXXX`) | ISSN kosong atau salah format sehingga artikel gagal dikelompokkan ke profil jurnal |
| `citation_volume`, `citation_issue`, `citation_firstpage`, `citation_lastpage` | *Issue Data* & kolom *Pages* pada artikel | Angka volume/nomor bersih; kolom *Pages* diisi format `181-195` | Kolom *Pages* kosong, diisi `pp. 181-195`, atau tumpang tindih dengan artikel lain |
| `citation_doi` | *Publication → Identifiers* (Plugin DOI) | Prefix/suffix valid (`10.xxxx/...`) tanpa awalan `https://doi.org/` pada nilai tag | DOI belum di-assign atau tidak aktif saat artikel sudah dipublikasikan |
| `citation_pdf_url` | *Publication → Galleys* (PDF) | URL unduhan langsung (`/article/download/...`) yang mengembalikan `200 OK` | Galley tidak berlabel `PDF`, berupa file Word/ZIP, atau rusak/terkunci login |
| `citation_reference` | *Publication → References* | Daftar pustaka disalin baris per baris (1 referensi per baris) ke kolom *References* | Kolom *References* dibiarkan kosong sehingga Google Scholar kehilangan sinyal penautan sitasi (*citation graph*) |

> **Catatan penting tentang `citation_reference`**: Mengisi kolom **References** pada OJS (diaktifkan lewat *Workflow Settings → Submission → Metadata → References*) sering dianggap opsional oleh pengelola jurnal. Padahal, sebagaimana terlihat pada HTML artikel AIJITL di atas, OJS akan mengekspor setiap baris daftar pustaka menjadi tag `<meta name="citation_reference" .../>`. Kelengkapan ini mempercepat Google Scholar memetakan jejaring sitasi artikel sekaligus meningkatkan akurasi pengenalan artikel sebagai publikasi ilmiah sah.

---

## Bagian 4: Mengirim dan Memvalidasi Sitemap OJS di Google Search Console

OJS secara bawaan telah menyediakan generator **Sitemap XML** otomatis yang selalu diperbarui setiap kali ada artikel, nomor terbitan, atau halaman statis baru. Pengelola jurnal tidak perlu membuat berkas `sitemap.xml` secara manual.

### Menemukan Alamat Sitemap OJS
Pada instalasi OJS standar (termasuk yang masih memakai `index.php` di URL), alamat sitemap jurnal mengikuti pola:

```text
https://<domain-jurnal>/index.php/<kode-jurnal>/sitemap
```

Pada kasus AIJITL, alamat sitemap-nya adalah:

```text
https://aijitl.lppm.unand.ac.id/index.php/aijitl/sitemap
```

*(Jika instalasi OJS sudah mengaktifkan RESTful URL tanpa `index.php`, alamatnya menjadi `https://<domain-jurnal>/<kode-jurnal>/sitemap` atau `https://<domain-jurnal>/sitemap`.)*

### Langkah Pengiriman di GSC
1. Buka properti jurnal di Google Search Console.
2. Pada panel kiri, pilih **Indexing → Sitemaps**.
3. Pada kotak **Add a new sitemap**, masukkan bagian akhiran URL sitemap (pada contoh AIJITL: `index.php/aijitl/sitemap`), lalu klik **Submit**.

![Laporan Sitemaps pada Google Search Console properti AIJITL dengan status Success dan 68 halaman ditemukan]({{ '/assets/images/metadata-ojs-gsc-scholar/02_gsc_sitemaps.png' | relative_url }})

Pada tangkapan layar **Sitemaps** AIJITL di atas, terlihat indikator sehat yang perlu menjadi acuan pengelola jurnal:
* **Status**: `Success` (berwarna hijau), menandakan berkas XML valid dan dapat diakses tanpa *timeout* atau error server.
* **Submitted & Last read**: Dikirim pada `27 Dec 2026` dan dibaca ulang otomatis oleh Google pada `30 Dec 2026`. Artinya, Googlebot aktif memeriksa pembaruan sitemap setiap beberapa hari.
* **Discovered pages**: `68` halaman terdeteksi dari sitemap (mencakup halaman beranda, kebijakan editorial, arsip terbitan, halaman landing artikel, dan halaman galley artikel).

Jika status menampilkan **Couldn't fetch**, penyebab paling umum di OJS adalah: (a) URL sitemap salah ketik (lupa menyertakan `index.php/<kode-jurnal>`), (b) server terlalu lambat atau *PHP memory limit* habis saat membentuk sitemap pada jurnal berarsip ribuan artikel, atau (c) firewall server memblokir permintaan Googlebot.

---

## Bagian 5: Membaca Laporan Pengindeksan Halaman (*Indexing → Pages*)

Menu **Indexing → Pages** merupakan pusat kendali utama untuk memantau halaman mana saja yang sudah masuk indeks Google dan mengapa sebagian halaman lainnya tidak diindeks.

![Ringkasan grafik Page indexing pada Google Search Console properti AIJITL]({{ '/assets/images/metadata-ojs-gsc-scholar/03_gsc_pages_summary.png' | relative_url }})

Grafik ringkasan AIJITL menunjukkan **158 halaman terindeks** (*Indexed*) dan **116 halaman tidak terindeks** (*Not indexed*). Satu prinsip penting yang wajib dipahami pengelola jurnal: **angka "Not indexed" tidak otomatis berarti situs bermasalah.**

Situs OJS secara alami memiliki banyak URL non-konten (seperti halaman login, pendaftaran akun, variasi *redirect* URL lama, tautan cetak/parameter, atau halaman galley yang mengarah ke canonical artikel). Yang perlu diperiksa adalah **rincian alasannya** pada tabel **Why pages aren't indexed**.

![Tabel rincian alasan halaman tidak terindeks (Why pages aren't indexed) pada properti AIJITL]({{ '/assets/images/metadata-ojs-gsc-scholar/04_gsc_pages_reasons.png' | relative_url }})

Dari 8 alasan yang muncul pada laporan aktual AIJITL (total 116 halaman), berikut cara membacanya dalam konteks OJS:

| Alasan (*Reason*) di GSC | Jumlah di AIJITL | Arti dalam Konteks OJS | Perlu Tindakan Mendesak? |
| :--- | :---: | :--- | :--- |
| **Crawled - currently not indexed** | 60 | Halaman sudah dirayapi Googlebot, tetapi Google memutuskan belum memasukkannya ke indeks (sering terjadi pada halaman login, pencarian, tag, atau halaman baru yang masih antre). | **Periksa daftarnya**: abaikan jika berisi halaman sistem (`/login`, `/search`, `/user/register`). Jika ada URL `/article/view/...`, periksa kualitas abstrak/metadata dan lakukan *URL Inspection*. |
| **Duplicate without user-selected canonical** | 39 | Terdapat beberapa versi URL untuk konten serupa (misalnya variasi parameter bahasa, versi `http` vs `https`, atau arsip lama) tanpa tag *canonical* eksplisit. | **Pantau**: pastikan setiap halaman `/article/view/...` memiliki `<link rel="canonical">` yang tunggal (seperti pada artikel baru AIJITL). |
| **Alternative page with proper canonical tag** | 6 | Halaman variasi (misalnya halaman penampil galley atau parameter URL) yang **secara benar** menunjuk ke URL kanonikal utamanya. | **Tidak (Normal)**: ini justru tanda tag *canonical* bekerja dengan baik. |
| **Not found (404)** | 5 | URL lama atau tautan rusak yang mengembalikan status 404. | **Cek cepat**: pastikan tidak ada artikel terbit yang terhapus/berubah *slug* tanpa *redirect 301*. |
| **Page with redirect** | 3 | URL dialihkan (301/302) ke alamat resmi yang baru (misalnya dari root domain ke `/index.php/aijitl`). | **Tidak (Normal)** selama tujuan *redirect* adalah halaman valid `200 OK`. |
| **Server error (5xx)** | 1 | Server sempat gagal merespons (500/502/503) saat dirayapi Googlebot. | **Periksa jika jumlahnya naik**: 1 halaman bisa jadi gangguan sesaat, tetapi lonjakan 5xx perlu segera dilaporkan ke pengelola server/hosting. |
| **Excluded by 'noindex' tag** | 1 | Halaman memang diberi meta `noindex` (biasanya halaman pencarian atau halaman internal tertentu). | **Verifikasi**: pastikan halaman tersebut bukan halaman artikel atau beranda jurnal. |
| **Duplicate, Google chose different canonical than user** | 1 | Google memilih versi URL lain sebagai alamat utama dibandingkan yang dideklarasikan situs. | **Cek tautan internal**: pastikan tautan internal dan sitemap selalu memakai satu format URL yang konsisten. |

Kunci dari laporan **Pages** bukanlah memaksa angka *Not indexed* menjadi nol, melainkan **memastikan 100% URL artikel terbit (`/article/view/...`) masuk kategori *Indexed*** dan tidak tersesat ke kategori *404*, *5xx*, *noindex*, atau *Crawled - currently not indexed*.

---

## Bagian 6: Menguji Artikel Secara Langsung dengan *URL Inspection*

Setiap kali nomor terbitan (*issue*) baru dipublikasikan, alat paling cepat dan akurat di GSC untuk memastikan artikel siap diindeks adalah **URL Inspection** (kotak pencarian di bagian paling atas GSC).

Sebagai studi kasus, berikut hasil **URL Inspection** pada artikel AIJITL yang terbit pada **26 Desember 2026**:
`https://aijitl.lppm.unand.ac.id/index.php/aijitl/article/view/computational-intelligence-physical-laws-thermal-engineering`

![Hasil URL Inspection pada artikel AIJITL yang sudah terindeks Google dalam dua hari sejak terbit]({{ '/assets/images/metadata-ojs-gsc-scholar/05_gsc_url_inspection.png' | relative_url }})

Perhatikan sinyal teknis penting yang ditunjukkan pada layar *URL Inspection* tersebut:

1. **Status Utama**: `URL is on Google` dan `Page is indexed` (centang hijau).
2. **Discovery (Penemuan)**:
   * *Referring page*: `https://aijitl.lppm.unand.ac.id/index.php/aijitl/issue/view/7`. Ini membuktikan bahwa struktur tautan internal OJS dari halaman daftar isi terbitan (*Table of Contents*) langsung menuntun Googlebot menemukan artikel baru, bahkan saat pemrosesan sitemap masih berlangsung.
3. **Crawl (Perayapan)**:
   * *Last crawl*: `28 Dec 2026, 13:59:40` — **hanya 2 hari setelah tanggal publikasi (26 Desember 2026)**.
   * *Crawl allowed?*: `Yes`, *Page fetch*: `Successful`, *Indexing allowed?*: `Yes`.
4. **Indexing (Kanonikal)**:
   * *User-declared canonical* dan *Google-selected canonical* **identik** (`Inspected URL`). Tidak ada konflik URL duplikat.
5. **HTTPS**: `Page is served over HTTPS`.

### Kapan Memakai *View Crawled Page* dan *Request Indexing*?
* **View Crawled Page → HTML**: Klik tombol ini lalu cari kata `citation_title` dan `citation_pdf_url` di kode HTML hasil perayapan. Jika keduanya muncul, berarti Googlebot benar-benar menerima seluruh metadata OJS tanpa terpotong skrip atau firewall.
* **Request Indexing**: Gunakan secara selektif untuk **artikel baru yang baru saja terbit** atau **artikel yang metadatanya baru diperbaiki** (misalnya perbaikan judul, nama penulis, atau penggantian PDF rusak), agar Googlebot memprioritaskan perayapan ulang pada URL tersebut.

---

## Bagian 7: Memantau *Crawl Stats* dan Keterbacaan PDF untuk Google Scholar

Menu terakhir yang sangat berharga namun jarang dibuka oleh pengelola jurnal berada di **Settings → Crawl stats → Open report**. Laporan ini memperlihatkan bagaimana server OJS merespons ratusan permintaan perayapan dari berbagai bot Google selama 90 hari terakhir.

![Laporan Crawl stats di Google Search Console menunjukkan 98 persen respons OK 200 dan Host status sehat]({{ '/assets/images/metadata-ojs-gsc-scholar/06_gsc_crawl_stats.png' | relative_url }})

Pada laporan *Crawl stats* aktual AIJITL (671 total permintaan perayapan dengan waktu respons rata-rata 1,13 detik):
* **Host status**: `Host had no problems in the last 90 days` (centang hijau). Tidak ada kegagalan DNS, konektivitas server, maupun `robots.txt`.
* **By response**: **98% berstatus `OK (200)`**, sementara 404, 5xx, dan *Page could not be reached* masing-masing berada di bawah `1%`. Ini merupakan indikator infrastruktur server yang sangat ramah perayap.
* **By purpose**: `Refresh (57%)` dan `Discovery (43%)`, menandakan Googlebot aktif memperbarui halaman lama sekaligus menemukan halaman baru.
* **By file type**: Selain `HTML (46%)`, `Image (23%)`, `JavaScript (11%)`, dan `CSS (7%)`, terdapat kategori `Other file type (7%)` yang di situs OJS mencakup berkas **PDF** dan XML.

Jika suatu saat di jurnal OJS terjadi lonjakan `Server error (5XX)` atau `403 Forbidden` pada laporan ini, biasanya penyebabnya adalah aturan *Web Application Firewall* (WAF/ModSecurity), *rate limiting* server, atau fitur *Bot Fight Mode* pada Cloudflare yang keliru memblokir Googlebot.

### Verifikasi Tambahan Khusus Berkas PDF agar Cepat Masuk Google Scholar
Selain sehat di GSC, berkas PDF yang ditunjuk oleh tag `citation_pdf_url` harus memenuhi empat syarat teknis Google Scholar:

1. **Teks dapat diseleksi (*searchable text*), bukan hasil *scan* gambar**: Google Scholar mengekstrak judul, penulis, dan daftar pustaka langsung dari lapisan teks PDF. Jika PDF berupa gambar tanpa OCR, artikel sering gagal dicocokkan dan tertolak dari indeks Google Scholar.
2. **Judul dan nama penulis di halaman 1 PDF cocok dengan metadata OJS**: Perbedaan besar antara teks di PDF (misalnya memakai huruf kapital aneh, kesalahan ejaan, atau urutan penulis berbeda) dan tag `citation_title`/`citation_author` dapat membuat perayap mengabaikan artikel.
3. **Header HTTP PDF bersih**: Saat URL pada `citation_pdf_url` diakses, server wajib mengembalikan status `200 OK` dan `Content-Type: application/pdf` (sebagaimana pada artikel AIJITL: `HTTP/1.1 200 OK`, `Content-Type: application/pdf`, ukuran 463 KB).
4. **Ukuran berkas wajar**: Usahakan ukuran berkas PDF berada di bawah 5 MB (ideal 300 KB – 2 MB) dengan mengompresi gambar beresolusi terlalu besar tanpa menurunkan keterbacaan teks.

---

## Bagian 8: Checklist Rutin Pengelola Jurnal dan Pemecahan Masalah

### Checklist Setiap Kali Menerbitkan Nomor (*Issue*) Baru

**Sebelum Menekan Tombol *Publish* di OJS:**
- [ ] **Google Scholar Indexing Plugin** dan **Dublin Core Indexing Plugin** berstatus aktif.
- [ ] Judul artikel tidak memakai *ALL CAPS* dan sama persis dengan judul pada halaman pertama PDF.
- [ ] Nama seluruh penulis sudah terpisah rapi antara *Given Name* dan *Family Name*, bebas dari gelar akademik (`Dr.`, `Prof.`, dll.).
- [ ] Afiliasi, abstrak, kata kunci, nomor halaman (`firstpage-lastpage`), tanggal terbit valid, dan DOI sudah terisi lengkap.
- [ ] Daftar pustaka sudah disalin ke kolom **References** (satu referensi per baris).
- [ ] *URL Path* semantik sudah ditetapkan sebelum terbit agar tidak diubah-ubah kemudian.
- [ ] Berkas PDF sudah diuji: teks dapat di-blok/salin, ukuran wajar, dan dapat diunduh langsung tanpa login.

**Setelah Terbit (Hari ke-1 hingga Hari ke-7):**
- [ ] Buka satu halaman artikel di browser → klik kanan *View Page Source* → pastikan tag `citation_title`, `citation_author`, `citation_date`, `citation_doi`, `citation_pdf_url`, dan `<link rel="canonical">` muncul lengkap.
- [ ] Cek menu **Indexing → Sitemaps** di GSC untuk memastikan sitemap terbaca normal (`Success`) dan jumlah *Discovered pages* bertambah.
- [ ] Lakukan **URL Inspection** pada halaman daftar isi terbitan (`/issue/view/...`) dan beberapa artikel baru (gunakan *Request Indexing* bila perlu).
- [ ] Dalam 7–14 hari setelah terbit, lakukan pencarian dengan tanda kutip `"Judul Persis Artikel"` di [Google Scholar](https://scholar.google.com/) untuk memastikan artikel dan metadatanya sudah masuk dengan benar.

### Tabel Pemecahan Masalah Cepat: "Terindeks di GSC, tetapi Belum Muncul di Google Scholar"

| Gejala yang Ditemukan | Penyebab Paling Sering | Langkah Perbaikan |
| :--- | :--- | :--- |
| Halaman `/article/view/...` berstatus `URL is on Google` di GSC, tetapi tidak kunjung muncul di Google Scholar setelah > 4 minggu | Tag `citation_*` tidak tampil di HTML (plugin nonaktif atau tema menghapus `{$additionalHeadData}`). | Aktifkan *Google Scholar Indexing Plugin*; cek *View Page Source*; pulihkan `{$additionalHeadData}` di template header tema. |
| Artikel muncul di Google Scholar, tetapi tanpa tautan `[PDF]` di sisi kanan | `citation_pdf_url` mengembalikan 403/500, meminta login, atau diblokir `robots.txt`. | Uji URL pada `citation_pdf_url` lewat jendela samaran (*Incognito*) tanpa login; pastikan mengunduh PDF langsung (`200 OK`) dan hapus blokir di `robots.txt`/WAF. |
| Nama penulis di Google Scholar terbalik, terpotong, atau mencantumkan gelar | Pengisian *Given Name* / *Family Name* di OJS tertukar atau berisi gelar akademik. | Perbaiki data *Contributors* di OJS → simpan perubahan → ajukan *Request Indexing* di GSC agar metadata segera diperbarui saat perayapan berikutnya. |
| Artikel terindeks di Google Scholar dengan tahun terbit salah atau kosong | Kolom *Date Published* pada artikel/issue tidak valid atau tidak konsisten dengan tahun di PDF. | Lengkapi tanggal terbit resmi di OJS (`YYYY-MM-DD`) dan pastikan konsisten dengan informasi terbitan di halaman 1 PDF. |
| Lonjakan *Server error (5xx)* atau *Crawled - currently not indexed* di GSC | Server kelebihan beban, *timeout* saat merender halaman OJS, atau WAF/Cloudflare memblokir bot Google. | Cek menu **Settings → Crawl stats**; koordinasikan dengan pengelola pusat data/TI untuk melonggarkan *rate limit* atau *whitelist* Googlebot resmi. |

---

Dengan memadukan **disiplin pengisian metadata di OJS** dan **pemantauan berkala di Google Search Console**, pengelola jurnal tidak lagi bekerja dalam gelap menunggu kabar dari mesin pencari. Setiap kendala teknis—baik pada sitemap, tag *canonical*, respons server, maupun struktur `citation_*`—dapat dideteksi sejak hari pertama terbit sehingga artikel ilmiah lebih cepat ditemukan oleh pembaca di Google Search dan terindeks rapi di Google Scholar.
