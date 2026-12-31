---
layout: post
title: "Audit Indeksasi Massal, Migrasi URL Aman, dan Analisis Kueri GSC untuk Meningkatkan Visibilitas Jurnal OJS"
description: "Panduan lanjutan bagi pengelola jurnal OJS untuk membedah status Not Indexed di Google Search Console, menangani migrasi domain dan clean URL tanpa kehilangan sitasi Google Scholar, serta membaca data kueri pencarian untuk strategi editorial."
date: 2026-12-31 08:30:00 +0700
lang: id
image: /assets/images/audit-gsc-ojs-lanjutan/01_gsc_performance_overview.png
tags:
  - OJS
  - Google Search Console
  - Google Scholar
  - Audit SEO
  - Pengelolaan Jurnal
  - Jurnal Ilmiah
---

Setelah jurnal berbasis **Open Journal Systems (OJS)** berhasil diverifikasi di **Google Search Console (GSC)** dan seluruh fondasi metadata `citation_*` beserta sitemap telah berjalan normal, muncul fase pekerjaan berikutnya yang sering membuat pengelola jurnal ragu mengambil keputusan: **apa yang harus dilakukan ketika angka halaman tidak terindeks (*Not indexed*) di GSC terlihat besar, ketika jurnal berencana berpindah domain atau mengaktifkan *clean URL*, serta bagaimana membaca laporan performa pencarian untuk meningkatkan visibilitas artikel?**

Menanggapi angka *Not indexed* secara membabi buta sama kelirunya dengan mengabaikannya sama sekali. Di satu sisi, OJS memang memproduksi puluhan hingga ratusan URL sistem yang secara alami **tidak perlu** masuk indeks Google. Di sisi lain, di antara tumpukan URL sistem tersebut sering terselip halaman artikel lama yang berubah alamat menjadi `404`, halaman galeri PDF yang kehilangan kanonikal, atau tautan lintas-jurnal yang memecah otoritas domain.

Catatan ini merupakan **Seri 3** dari rangkaian panduan GSC untuk pengelola jurnal OJS—melanjutkan [Seri 1: Verifikasi GSC Tanpa Akses Server]({{ '/2026/12/27/verifikasi-ojs-di-google-search-console-tanpa-akses-server/' | relative_url }}) dan [Seri 2: Optimasi Metadata OJS untuk GSC, Google Search, dan Google Scholar]({{ '/2026/12/31/optimasi-metadata-ojs-google-search-console-dan-google-scholar/' | relative_url }}). Seluruh contoh kasus dan tangkapan layar diambil langsung dari audit aktual properti `https://aijitl.lppm.unand.ac.id/` pada akhir Desember 2026.

### Daftar Isi

1. [Bagian 1: Membedah Daftar *Not Indexed* pada Situs OJS (Studi Kasus AIJITL)](#bagian-1-membedah-daftar-not-indexed-pada-situs-ojs-studi-kasus-aijitl)
2. [Bagian 2: Triage Tiga Kategori *Not Indexed* Terbesar di OJS](#bagian-2-triage-tiga-kategori-not-indexed-terbesar-di-ojs)
3. [Bagian 3: Prosedur Migrasi Domain, HTTPS, dan *Clean URL* OJS Tanpa Kehilangan Indeks & Sitasi](#bagian-3-prosedur-migrasi-domain-https-dan-clean-url-ojs-tanpa-kehilangan-indeks--sitasi)
4. [Bagian 4: Membaca Laporan *Search Performance* GSC untuk Strategi Editorial](#bagian-4-membaca-laporan-search-performance-gsc-untuk-strategi-editorial)
5. [Bagian 5: Menghubungkan Data GSC dengan Google Analytics 4 (GA4)](#bagian-5-menghubungkan-data-gsc-dengan-google-analytics-4-ga4)
6. [Bagian 6: Protokol Pemeliharaan Triwulanan Pengelola Jurnal (15 Menit per Terbitan)](#bagian-6-protokol-pemeliharaan-triwulanan-pengelola-jurnal-15-menit-per-terbitan)

---

## Bagian 1: Membedah Daftar *Not Indexed* pada Situs OJS (Studi Kasus AIJITL)

Pada laporan **Indexing → Pages** AIJITL per 28 Desember 2026, tercatat **158 halaman terindeks** dan **116 halaman tidak terindeks** (*Not indexed*). Sekilas, rasio 116 halaman tidak terindeks tampak mengkhawatirkan. Namun, ketika setiap baris alasan (*Reason*) diklik untuk melihat daftar URL aktualnya, pola teknis OJS langsung terlihat jelas.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#edf2f7', 'primaryTextColor': '#1b365d', 'primaryBorderColor': '#1b365d', 'lineColor': '#4a5568', 'secondaryColor': '#f7fafc', 'tertiaryColor': '#ffffff'}}}%%
flowchart LR
    A["Daftar URL Not Indexed<br/>di GSC"] --> B{"Apakah URL berupa<br/>/article/view/<slug>?"}
    B -- "Tidak" --> C["Cek Pola Sistem OJS:<br/>/search/search, /citationstylelanguage,<br/>/user/register, /issue/download"]
    C --> D["Aman Diabaikan<br/>(Atau batasi via robots.txt jika perlu)"]
    B -- "Ya" --> E{"Apa Statusnya?"}
    E -- "404 / Redirect" --> F["Pasang 301 Redirect ke URL Resmi<br/>& Perbaiki Tautan Internal"]
    E -- "Crawled - Not Indexed /<br/>Duplicate Canonical" --> G["Cek Tag citation_*, Canonical,<br/>& Kelengkapan Abstrak"]
```

Dengan alur triase di atas, pengelola jurnal tidak perlu membuang waktu memperbaiki URL yang memang seharusnya tidak diindeks, melainkan langsung fokus pada URL artikel (`/article/view/...`) yang benar-benar menentukan visibilitas ilmiah jurnal.

---

## Bagian 2: Triage Tiga Kategori *Not Indexed* Terbesar di OJS

Berikut hasil bedah langsung tiga kategori penyumbang *Not indexed* terbanyak pada properti GSC AIJITL:

### 1. *Duplicate without user-selected canonical* (39 Halaman)

![Daftar contoh URL pada kategori Duplicate without user-selected canonical di GSC AIJITL]({{ '/assets/images/audit-gsc-ojs-lanjutan/03_gsc_duplicate_canonical_examples.png' | relative_url }})

Ketika baris *Duplicate without user-selected canonical* dibuka, mayoritas URL yang tercatat justru berasal dari dua pola bawaan OJS:

1. **Tautan kata kunci artikel (`/search/search?query=...`)**:
   * `.../index.php/aijitl/search/search?query=perceived benefit`
   * `.../index.php/aijitl/search/search?query=fintech funding intention`
   * `.../index.php/aijitl/search/search?query=physics-informed learning`
   Mengapa ini muncul? Pada tema standar OJS, setiap kata kunci (*keyword*) di halaman artikel dicetak sebagai tautan aktif menuju fitur pencarian internal (`/search/search?query=...`). Googlebot mengikuti tautan tersebut dan menemukan puluhan halaman hasil pencarian tanpa tag `<link rel="canonical">`.
2. **Parameter pendaftaran lintas-jurnal (`/index/user/register?source=...`)**:
   * `.../index.php/index/user/register?source=/index.php/aijans/article/view/48`
   Pola ini muncul pada instalasi OJS multi-jurnal atau portal yang berbagi basis kode, ketika tautan pendaftaran menyertakan parameter `source=`.

**Keputusan pengelola jurnal:**
* **Aman diabaikan** untuk halaman `/search/search?query=` dan `/user/register?source=` karena halaman tersebut memang bukan halaman artikel yang ditargetkan tampil di Google Search maupun Google Scholar.
* Jika suatu hari pengelola server ingin merapikan *crawl budget* pada jurnal yang sudah memiliki ribuan artikel, jalur `/index.php/*/search/` dan `/index.php/*/user/` dapat ditambahkan ke `robots.txt` (`Disallow`), namun **tidak mendesak** bagi jurnal berukuran kecil hingga menengah.

### 2. *Crawled - currently not indexed* (60 Halaman)

![Daftar contoh URL pada kategori Crawled - currently not indexed di GSC AIJITL]({{ '/assets/images/audit-gsc-ojs-lanjutan/04_gsc_crawled_not_indexed_examples.png' | relative_url }})

Kategori terbesar kedua (60 halaman) memperlihatkan dua temuan yang sangat khas pada OJS:

1. **Titik unduh sitasi RIS dan BibTeX (`/citationstylelanguage/download/ris?...` dan `/bibtex?...`)**:
   * `.../citationstylelanguage/download/ris?submissionId=2&publicationId=2`
   * `.../citationstylelanguage/download/bibtex?submissionId=23&publicationId=23`
   Plugin *Citation Style Language* di OJS menyediakan tombol unduh sitasi otomatis (RIS, BibTeX, EndNote) pada setiap halaman artikel. Googlebot merayapi tautan tersebut, melihat isinya berupa teks bibliografi singkat non-HTML, lalu memutuskan tidak memasukkannya ke indeks pencarian web. **Status ini sepenuhnya normal.**
2. **URL penampil galley (`/article/view/<slug>/<galleyId>`)**:
   * `.../article/view/delay-tolerant-edge-iot-crdt-smallholder-agriculture/2`
   Perhatikan akhiran `/2` pada URL di atas. Itu adalah halaman pembungkus (*wrapper*) penampil PDF, bukan halaman utama artikel (`/article/view/delay-tolerant-edge-iot-crdt-smallholder-agriculture`). Selama halaman utama artikelnya (tanpa `/2`) sudah terindeks dan berkas PDF langsung (`/article/download/.../2`) dapat diakses `200 OK`, maka tidak terindeksnya halaman pembungkus `/2` **tidak merugikan Google Scholar**.

### 3. *Not found (404)* (5 Halaman)

![Daftar lengkap 5 URL pada kategori Not found (404) di GSC AIJITL]({{ '/assets/images/audit-gsc-ojs-lanjutan/05_gsc_not_found_404_examples.png' | relative_url }})

Berbeda dengan dua kategori sebelumnya, daftar **Not found (404)** wajib diperiksa satu per satu karena berpotensi memutus pembaca atau mengindikasikan perubahan URL. Pada AIJITL, seluruh 5 URL 404 yang tercatat adalah:

1. `.../index.php/aijtl/about/privacy` *(salah ketik `aijtl` bukan `aijitl`)*
2. `.../index.php/aijtl/repository-policy` *(salah ketik `aijtl`)*
3. `.../index.php/aijtl/copyright-and-licensing` *(salah ketik `aijtl`)*
4. `.../index.php/tj1/about/privacy` *(sisa jalur jurnal uji coba/template `tj1`)*
5. `.../index.php/aijitl/article/view/5` *(URL ID numerik lama)*

Empat URL pertama murni berasal dari salah ketik eksternal (`aijtl`) dan sisa jalur lama (`tj1`), sehingga aman dibiarkan 404. Namun, **URL ke-5 (`.../article/view/5`) merupakan pelajaran teknis penting**: sebelum pengelola menetapkan *URL Path* semantik (`/article/view/speech-first-multimodal-interface-rural-microfinance`), ID numerik `/5` sempat terpublikasi atau tertaut, lalu berubah menjadi `404` ketika *URL Path* diubah.

---

## Bagian 3: Prosedur Migrasi Domain, HTTPS, dan *Clean URL* OJS Tanpa Kehilangan Indeks & Sitasi

Kasus `/article/view/5` di atas mengingatkan satu aturan emas pengelolaan jurnal ilmiah: **perubahan struktur URL setelah artikel terbit tidak boleh dilakukan tanpa pengalihan permanen (`HTTP 301`)**. Baik ketika jurnal berpindah domain (misalnya dari `jurnal.kampus.ac.id/aijitl` ke `aijitl.lppm.unand.ac.id`), beralih ke `https://`, mengaktifkan *clean URL* (menghapus `index.php`), maupun mengganti ID artikel menjadi *slug* semantik, langkah berikut wajib dijalankan bersama tim TI/pusat data:

### 1. Terapkan `301 Moved Permanently` Satu-ke-Satu (*One-to-One*)
Setiap URL lama harus dialihkan langsung ke URL barunya dengan kode status **301** (bukan `302` sementara, dan bukan dialihkan massal ke halaman beranda).
* Halaman artikel lama → halaman artikel baru yang sama.
* URL unduhan PDF lama → URL `citation_pdf_url` baru yang sama.

Contoh aturan pengalihan di Nginx untuk menghilangkan `index.php` atau mengalihkan domain lama ke domain baru:

```nginx
# Contoh pengalihan domain lama ke domain baru dengan mempertahankan jalur URL
server {
    listen 443 ssl;
    server_name domain-lama.ac.id;
    return 301 https://aijitl.lppm.unand.ac.id$request_uri;
}
```

### 2. Perbarui Base URL di `config.inc.php` dan Periksa `citation_*`
Setelah pengalihan aktif, pastikan nilai `base_url` di konfigurasi OJS sudah mengarah ke alamat baru sehingga seluruh tag `<link rel="canonical">`, `citation_abstract_html_url`, `citation_pdf_url`, dan Sitemap XML otomatis mencetak domain/format URL terbaru.

### 3. Gunakan Alat *Change of Address* di GSC (Khusus Perpindahan Domain)
Jika perpindahan melibatkan perubahan domain atau subdomain penuh:
1. Verifikasi kedua properti (domain lama dan domain baru) di akun GSC yang sama.
2. Buka properti **domain lama** → **Settings → Change of address**.
3. Pilih domain baru lalu jalankan validasi. Fitur ini memberi sinyal resmi kepada Google untuk memindahkan seluruh otoritas indeks dari domain lama ke domain baru selama 180 hari.

### 4. Pertahankan Domain Lama Minimal 12 Bulan
Jangan mematikan DNS atau server pengalih domain lama terlalu cepat. Google Scholar melakukan pembaruan ulang (*re-crawl*) bertahap; menjaga `301 Redirect` aktif minimal 1 tahun memastikan tidak ada rekam jejak sitasi artikel yang terputus di tengah jalan.

---

## Bagian 4: Membaca Laporan *Search Performance* GSC untuk Strategi Editorial

Menu **Performance → Search results** adalah jembatan antara aspek teknis dan strategi editorial jurnal. Meskipun properti GSC AIJITL baru ditambahkan pada 27 Desember 2026, dalam tiga hari pertama GSC sudah merekam data awal yang sangat informatif: **10 klik organik**, **111 impresi**, **CTR rata-rata 9%**, dan **posisi rata-rata 15,4**.

![Grafik Performance Search results di GSC AIJITL yang menampilkan 10 klik, 111 impresi, CTR 9 persen, dan posisi rata-rata 15,4]({{ '/assets/images/audit-gsc-ojs-lanjutan/01_gsc_performance_overview.png' | relative_url }})

### Cara Membaca Empat Metrik Utama untuk Jurnal Ilmiah

| Metrik GSC | Nilai Awal AIJITL | Arti bagi Pengelola Jurnal | Langkah Tindak Lanjut |
| :--- | :---: | :--- | :--- |
| **Total impressions** | `111` | Seberapa sering halaman jurnal muncul di hasil pencarian Google (meski belum diklik). | Mengukur jangkauan topik jurnal terhadap pencarian nyata di internet. |
| **Total clicks** | `10` | Jumlah kunjungan pembaca yang mengklik tautan jurnal dari Google Search. | Menunjukkan daya tarik judul artikel dan cuplikan abstrak (*snippet*). |
| **Average CTR** | `9%` | Persentase impresi yang berujung klik (`Clicks / Impressions`). | CTR tinggi pada halaman tertentu menandakan judul artikel relevan dengan kebutuhan pencari. |
| **Average position** | `15,4` | Peringkat rata-rata di halaman hasil pencarian (posisi 1–10 = halaman pertama Google). | Kueri dengan impresi tinggi tetapi posisi 11–20 adalah peluang cepat untuk naik ke halaman pertama. |

### Menganalisis Tab *Pages* dan *Queries*

Pada tab **Pages** di laporan *Performance*, pengelola jurnal dapat melihat halaman artikel mana yang paling cepat menarik impresi dan klik.

![Daftar Top Pages di laporan Performance GSC AIJITL]({{ '/assets/images/audit-gsc-ojs-lanjutan/02_gsc_performance_pages.png' | relative_url }})

Dari daftar *Top Pages* AIJITL di atas, terlihat bahwa dua artikel baru (`/article/view/computational-intelligence-physical-laws-thermal-engineering` dan `/article/view/mobile-postnatal-care-mothers-midwife-support`) langsung memperoleh klik organik, sementara halaman unduhan PDF (`/article/download/risk-integrated-maintenance-legacy-machine-tools/6`) juga mulai memperoleh impresi langsung di Google Search.

Sementara itu, tab **Queries** memperlihatkan kata kunci aktual yang diketik pengguna sebelum melihat tautan jurnal—mulai dari istilah teknis spesifik seperti `rural competition`, `adjoining midwife`, hingga nama penulis (`imil hamda imran`). Pola seperti ini membantu dewan editor menilai:
1. **Apakah artikel ditemukan lewat nama penulis saja, atau lewat topik keilmuannya?** Jurnal yang sehat memiliki pertumbuhan kueri berbasis **topik/masalah riset**, bukan semata pencarian nama jurnal.
2. **Apakah judul dan abstrak memakai istilah yang dicari peneliti?** Apabila sebuah topik berimpresi tinggi tetapi CTR rendah, abstrak paragraf pertama pada naskah-naskah terbitan berikutnya perlu dirumuskan lebih lugas dan memuat terminologi standar bidang ilmu tersebut.

---

## Bagian 5: Menghubungkan Data GSC dengan Google Analytics 4 (GA4)

GSC mencatat apa yang terjadi **sebelum** pembaca masuk ke situs jurnal (kueri pencarian, impresi, peringkat, dan klik Google Search), sedangkan **Google Analytics 4 (GA4)** mencatat apa yang terjadi **setelah** pembaca tiba di situs OJS (negara asal pembaca, halaman yang dikunjungi, serta peristiwa unduhan PDF).

Pada portal AIJITL, akun GSC sudah terhubung melalui menu **Settings → Associations → Google Analytics**, melengkapi arsitektur pelacakan yang telah dibahas pada seri GA4/GTM sebelumnya:
* [Membersihkan Data Trafik Jurnal di GA4]({{ '/2026/12/25/membersihkan-data-trafik-jurnal-di-ga4/' | relative_url }})
* [Melacak Sumber Jaringan dan PDF OJS via Google Tag Manager]({{ '/2026/12/25/melacak-sumber-jaringan-dan-pdf-ojs-via-tag-manager/' | relative_url }})

Dengan menggabungkan keduanya, pengelola jurnal dapat melacak rantai lengkap: **kueri pencarian di GSC → halaman artikel yang diklik → jumlah unduhan PDF aktual di GA4**.

---

## Bagian 6: Protokol Pemeliharaan Triwulanan Pengelola Jurnal (15 Menit per Terbitan)

Agar pemantauan GSC tidak membebani rutinitas editorial, cukup jalankan protokol audit ringan berdurasi 15 menit setiap kali satu nomor (*issue*) terbit atau setiap tiga bulan sekali:

- [ ] **Cek *Overview* & *Sitemaps***: Pastikan status sitemap tetap `Success` dan angka *Discovered pages* bertambah sesuai jumlah artikel baru yang diterbitkan.
- [ ] **Cek *Indexing → Pages***: Pastikan tidak ada lonjakan pada kategori `Server error (5xx)` atau `Not found (404)`. Untuk kategori `Crawled - currently not indexed` dan `Duplicate without user-selected canonical`, pastikan tidak ada URL baru bertipe `/article/view/<slug>` yang tersesat di dalamnya.
- [ ] **Uji *URL Inspection* pada sampel artikel baru**: Pilih 1–2 artikel terbaru, pastikan status `URL is on Google`, `Google-selected canonical` sama dengan `Inspected URL`, dan periksa kode HTML via *View Crawled Page* untuk memastikan tag `citation_*` utuh.
- [ ] **Cek *Settings → Crawl stats***: Pastikan `Host status` berwarna hijau dan persentase respons `OK (200)` berada di atas 95%.
- [ ] **Tinjau *Performance → Queries & Pages* (rentang 3 bulan)**: Catat 5 artikel dengan impresi tertinggi serta kueri topik baru yang mulai mendatangkan pembaca organik.
- [ ] **Verifikasi silang di Google Scholar**: Cek artikel terbaru dengan pencarian judul lengkap di Google Scholar untuk memastikan nama penulis, afiliasi, volume/nomor, tahun terbit, dan tautan `[PDF]` tampil akurat.

---

Dengan menutup celah pada halaman *Not indexed*, menjaga disiplin `301 Redirect` saat melakukan perubahan URL, dan membaca sinyal kueri di laporan *Performance*, pengelola jurnal OJS memiliki kendali penuh atas bagaimana karya ilmiah di jurnalnya ditemukan, dibaca, dan disitasi secara global.
