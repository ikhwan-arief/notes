---
layout: post
title: "Mendaftarkan dan Memverifikasi Jurnal OJS di Google Search Console Tanpa Akses Server"
description: "Panduan lengkap dan terstruktur bagi pengelola jurnal OJS untuk mendaftarkan properti, memasang verifikasi kepemilikan yang persisten tanpa akses root server atau datacenter, hingga memvalidasi dan mengaktifkan data trafik pencarian di Google Search Console."
date: 2026-12-27 17:35:00 +0700
lang: id
tags:
  - OJS
  - Google Search Console
  - Jurnal Ilmiah
  - Pengelolaan Jurnal
  - SEO
---

Bagi pengelola jurnal ilmiah berbasis **Open Journal Systems (OJS)**, **Google Search Console (GSC)** merupakan alat gratis paling mendasar untuk mengetahui bagaimana Google membaca situs jurnal, halaman artikel mana saja yang sudah terindeks, kata kunci apa yang digunakan pembaca saat menemukan artikel, serta dari negara mana saja klik pencarian organik berasal.

Kendalanya, mayoritas pengelola jurnal di perguruan tinggi, lembaga penelitian, maupun asosiasi profesi **tidak memiliki akses ke server**. Akses SSH, panel hosting (cPanel/Plesk), direktori root web server, maupun pengaturan DNS domain institusi (seperti `.ac.id`, `.go.id`, atau `.or.id`) umumnya dipegang secara terpusat oleh unit teknologi informasi atau pengelola pusat data (*datacenter*). Pengelola jurnal biasanya hanya memiliki akun dengan peran **Journal Manager** pada antarmuka web OJS.

Kabar baiknya, **pendaftaran, validasi, verifikasi kepemilikan, hingga pengumpulan data trafik di Google Search Console dapat diselesaikan 100% tanpa akses server**—cukup melalui browser dan dasbor OJS. Lebih jauh lagi, pendekatan berbasis pengaturan database OJS justru **lebih aman dan persisten** dibandingkan menaruh file verifikasi secara manual di server, terutama pada infrastruktur kampus modern berbasis container Docker.

Panduan ini disusun langkah demi langkah khusus untuk proses **dari pendaftaran properti OJS hingga situs tervalidasi, terverifikasi, dan mulai mencatat data trafik pencarian di Google Search Console**.

### Daftar Isi

1. [Bagian 1: Mengapa Verifikasi Standar Sering Gagal di OJS Kampus](#bagian-1-mengapa-verifikasi-standar-sering-gagal-di-ojs-kampus)
2. [Bagian 2: Persiapan Awal dan Penentuan Tipe Properti GSC](#bagian-2-persiapan-awal-dan-penentuan-tipe-properti-gsc)
3. [Bagian 3: Mendaftarkan Properti di GSC dan Mengambil Meta Tag Verifikasi](#bagian-3-mendaftarkan-properti-di-gsc-dan-mengambil-meta-tag-verifikasi)
4. [Bagian 4: Memasang Meta Tag Verifikasi di OJS secara Persisten](#bagian-4-memasang-meta-tag-verifikasi-di-ojs-secara-persisten)
5. [Bagian 5: Pemeriksaan Pra-Verifikasi Sebelum Menekan Tombol Verify](#bagian-5-pemeriksaan-pra-verifikasi-sebelum-menekan-tombol-verify)
6. [Bagian 6: Menjalankan Validasi dan Verifikasi Kepemilikan di GSC](#bagian-6-menjalankan-validasi-dan-verifikasi-kepemilikan-di-gsc)
7. [Bagian 7: Memastikan GSC Membaca Situs dan Mulai Mengumpulkan Data Trafik](#bagian-7-memastikan-gsc-membaca-situs-dan-mulai-mengumpulkan-data-trafik)
8. [Bagian 8: Aturan Pemeliharaan dan Pemecahan Masalah](#bagian-8-aturan-pemeliharaan-dan-pemecahan-masalah)
9. [Bagian 9: Checklist Ringkas Pengelola Jurnal](#bagian-9-checklist-ringkas-pengelola-jurnal)

---

## Bagian 1: Mengapa Verifikasi Standar Sering Gagal di OJS Kampus

Google Search Console menyediakan lima metode verifikasi kepemilikan situs. Namun, pada instalasi OJS yang dikelola di bawah infrastruktur universitas atau pusat data terpusat, empat metode pertama hampir selalu menemui hambatan teknis maupun struktural.

### Jebakan File di Root Server pada Container Docker (*Volatile Filesystem*)

Selain terhalang kebijakan organisasi, meminta tim TI menaruh file verifikasi seperti `googleXXXXXXXXXXXX.html` langsung di direktori root server kini sering menimbulkan masalah baru. Banyak pusat data universitas menjalankan OJS di dalam **container Docker** yang sistem berkasnya bersifat *ephemeral* (*volatile*). Artinya, berkas tambahan yang ditempel secara manual di dalam container—di luar *volume* persisten—**akan terhapus otomatis setiap kali container di-*restart*, di-*rebuild*, atau diperbarui**. Ketika file tersebut lenyap, pemeriksaan ulang berkala dari Google akan gagal dan status verifikasi GSC mendadak tercabut.

### Mengapa Verifikasi via Google Tag Manager dan Google Analytics Juga Sering Ditolak di OJS

Banyak pengelola jurnal sudah memasang ID `GTM-XXXXXXX` atau `G-XXXXXXXXXX` melalui plugin bawaan **Google Analytics Plugin** di OJS, lalu mencoba memverifikasi GSC dengan metode *Google Tag Manager* atau *Google Analytics*. Dalam praktiknya (seperti yang ditemukan saat audit langsung pada portal OJS **AIJITL Universitas Andalas**), kedua metode ini kerap gagal dengan pesan:

- *Google Tag Manager:* `"We could not find a Google Tag Manager container ID on the home page of your site."`
- *Google Analytics:* `"We could not find any Google Analytics tracking codes on the index page of your site."`

Penyebab teknisnya sangat jelas jika memeriksa kode HTML mentah halaman beranda OJS:
1. Plugin bawaan OJS menyisipkan skrip pelacak di **bagian paling akhir `<body>` (tepat sebelum `</body>`)**, bukan di dalam tag `<head>`.
2. Verifikator otomatis GSC untuk **Google Analytics** mensyaratkan skrip `gtag.js` berada di dalam **`<head>`**, sedangkan verifikator **Google Tag Manager** mensyaratkan tag `<noscript>` GTM tepat setelah tag pembuka **`<body>`**—dua syarat yang tidak dipenuhi oleh keluaran bawaan plugin OJS.

### Perbandingan 5 Metode Verifikasi GSC untuk Situs OJS

| Metode Verifikasi GSC | Butuh Akses Server / DNS? | Ketahanan Saat Reboot Docker | Kendala Umum di OJS | Rekomendasi Tanpa Akses Server |
| :--- | :---: | :---: | :--- | :---: |
| **DNS TXT Record (Domain Property)** | Ya (Panel DNS) | Tinggi | Pengelola jurnal tidak punya akses DNS institusi | Tidak bisa mandiri |
| **HTML File Upload** (`googleXXXX.html`) | Ya (SSH / FTP / cPanel) | **Rendah** (hilang jika container *volatile*) | Tidak ada akses root; rawan terhapus saat redeploy | Tidak disarankan |
| **Google Tag Manager** | Tidak | Tinggi | Gagal di OJS karena plugin menaruh skrip sebelum `</body>` tanpa `<noscript>` pasca-`<body>` | Sering gagal |
| **Google Analytics** | Tidak | Tinggi | Gagal di OJS karena plugin menaruh skrip sebelum `</body>`, bukan di `<head>` | Sering gagal |
| **HTML Tag (`<meta name="google-site-verification">`)** | **Tidak** | **100% Persisten** (tersimpan di database OJS) | Hampir nol kendala jika dipasang lewat *Search Indexing → Custom Tags* | **Pilihan Utama** |

Metode **HTML Tag** yang disimpan melalui pengaturan bawaan OJS (**Search Indexing → Custom Tags**) mencetak tag `<meta>` langsung di sisi server (*server-side HTML*) di dalam blok `<head>`, tersimpan permanen di tabel database OJS (`journal_settings`), tidak bergantung pada JavaScript, serta tidak memerlukan campur tangan pengelola pusat data.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#f9f9f9', 'primaryTextColor': '#222222', 'primaryBorderColor': '#1b365d', 'lineColor': '#1b365d', 'secondaryColor': '#eef2f7', 'tertiaryColor': '#ffffff'}}}%%
flowchart TD
    A["Pengelola Jurnal OJS\n(Hanya Punya Akses Journal Manager)"] --> B["Pilih Tipe Properti GSC:\nURL Prefix (Bukan Domain)"]
    B --> C["Pilih Metode Verifikasi:\nHTML Tag"]
    C --> D["Salin Meta Tag\ngoogle-site-verification"]
    D --> E{"Pasang di Dasbor OJS\n(Persisten di Database)"}
    E -->|"Jalur Utama\n(Paling Bersih & Tahan WAF)"| F["Settings -> Distribution ->\nSearch Indexing -> Custom Tags"]
    E -->|"Jalur Cadangan\n(Jika Custom Tags Tidak Ada)"| G["Settings -> Website -> Plugins ->\nCustom Header Plugin"]
    F --> H["Cek Pre-Flight:\nView Page Source di blok head"]
    G --> H
    H --> I["Klik Verify di GSC ->\nOwnership Verified"]
    I --> J["Cek robots.txt & Submit Sitemap OJS\n-> Data Trafik Masuk (24-48 Jam)"]
```

*Gambar 1. Alur ringkas pendaftaran, pemasangan verifikasi persisten di database OJS, validasi, hingga aktivasi pengumpulan data trafik di Google Search Console.*

---

## Bagian 2: Persiapan Awal dan Penentuan Tipe Properti GSC

Sebelum membuka Google Search Console, siapkan tiga hal berikut agar proses berjalan satu kali jadi tanpa perlu mengulang:

1. **Akun Google pengelola jurnal** (lebih baik memakai akun Gmail resmi jurnal atau akun institusi yang tetap aktif dalam jangka panjang, bukan akun pribadi sementara).
2. **Akses login ke OJS dengan peran `Journal Manager`** (peran *Section Editor* atau *Reviewer* tidak memiliki akses ke menu *Settings → Distribution*).
3. **Alamat URL kanonik situs jurnal yang tepat**—periksa langsung pada bilah alamat (*address bar*) browser ketika membuka halaman depan jurnal:
   - Apakah memakai **`https://`** atau `http://`?
   - Apakah memakai **`www.`** atau tanpa `www.`?
   - Apakah alamat jurnal mengandung **`/index.php/`** atau sudah menggunakan URL bersih tanpa `index.php` (`restful_urls = On`)?

### Wajib Memilih Tipe Properti **URL Prefix** (Bukan **Domain**)

Pada layar pendaftaran GSC, tersedia dua kotak pilihan tipe properti:

- **Domain** (panel kiri): hanya bisa diverifikasi lewat **DNS TXT Record**. Karena pengelola jurnal tidak memiliki akses ke panel DNS institusi, **lewati pilihan ini**.
- **URL prefix** (panel kanan): mendukung verifikasi **HTML tag** tanpa akses server maupun DNS. **Gunakan panel kanan ini.**

### Menentukan Alamat URL Prefix yang Tepat Sesuai Arsitektur OJS

Bagian ini sangat krusial karena kesalahan memilih prefix merupakan penyebab tersering gagal verifikasi sekaligus penyebab data trafik tidak terbaca utuh. Periksa arsitektur portal OJS yang dikelola:

| Arsitektur Portal OJS | Contoh Kondisi Situs | URL Prefix yang Didaftarkan di GSC | Penjelasan Teknis |
| :--- | :--- | :--- | :--- |
| **A. Subdomain Khusus Satu Jurnal** *(Single-Journal Subdomain)* | `https://aijitl.lppm.unand.ac.id/` otomatis mengarah (*redirect* `302`) ke `https://aijitl.lppm.unand.ac.id/index.php/aijitl` | **`https://namajurnal.kampus.ac.id/`** *(root subdomain dengan garis miring di akhir)* | Verifikator GSC mengikuti pengalihan (`302`) menuju beranda jurnal dan membaca meta tag di `<head>`. Satu properti root ini langsung mencakup seluruh halaman jurnal, termasuk `/index.php/slug/` dan file publik `/public/`. |
| **B. Portal Bersama Banyak Jurnal** *(Multi-Journal Portal)* | `https://ejournal.kampus.ac.id/` menampilkan daftar puluhan jurnal; jurnal berada di `https://ejournal.kampus.ac.id/index.php/jurnal-a/` | **`https://ejournal.kampus.ac.id/index.php/jurnal-a/`** *(tepat sampai folder slug jurnal)* | Halaman root `ejournal.kampus.ac.id/` adalah halaman katalog milik universitas, sehingga *Custom Tags* milik Jurnal A tidak dicetak di sana. Mendaftarkan prefix sampai slug jurnal memastikan verifikasi cocok dan data trafik hanya merekam Jurnal A. |
| **C. Portal Tanpa `index.php`** *(`restful_urls = On`)* | Alamat beranda jurnal langsung `https://ejournal.kampus.ac.id/jurnal-a/` | **`https://ejournal.kampus.ac.id/jurnal-a/`** *(atau root subdomain jika subdomain tunggal)* | Ikuti persis pola URL yang muncul pada bilah alamat browser saat membuka beranda jurnal dan halaman artikel. |

> **Perhatian Protokol & `www`:** Properti *URL prefix* di GSC bersifat ketat terhadap protokol (`https://` vs `http://`) dan subdomain (`www.` vs non-`www.`). Jika situs jurnal menggunakan HTTPS tanpa `www`, pastikan mendaftarkan persis `https://...` sesuai alamat aktif yang dilihat pengunjung.

---

## Bagian 3: Mendaftarkan Properti di GSC dan Mengambil Meta Tag Verifikasi

Setelah menentukan alamat *URL prefix* yang tepat, lakukan langkah pendaftaran berikut:

1. Buka [search.google.com/search-console](https://search.google.com/search-console) dan login menggunakan akun Google resmi pengelola jurnal.
2. Jika baru pertama kali menggunakan GSC, layar pemilihan tipe properti akan langsung tampil. Jika akun sudah pernah mengelola situs lain, klik pemilih properti (*Property selector*) di pojok kiri atas, lalu pilih **+ Add property**.
3. Pada panel sebelah kanan (**URL prefix**), masukkan alamat URL prefix jurnal sesuai tabel pada Bagian 2:
   - Contoh untuk subdomain khusus satu jurnal: `https://namajurnal.kampus.ac.id/`
   - Contoh untuk portal multi-jurnal: `https://ejournal.kampus.ac.id/index.php/namajurnal/`
4. Klik tombol **Continue**.
5. Akan muncul jendela modal **Verify ownership**. Abaikan bagian *Recommended verification method* (yang biasanya meminta unggah file HTML).
6. Gulir ke bagian **Other verification methods**, lalu klik baris **HTML tag** (*Add a meta tag to your site's homepage*) untuk membukanya.
7. Google Search Console akan menampilkan satu baris meta tag unik khusus untuk akun dan properti tersebut, dengan format seperti contoh berikut:

```html
<meta name="google-site-verification" content="CONTOH_TOKEN_VERIFIKASI_DARI_GSC" />
```

8. Klik tombol **COPY** di sebelah kanan kode tersebut agar tidak ada satu karakter pun yang terpotong.
9. **Jangan tutup tab Google Search Console ini** (atau klik **Verify later** jika ingin menutupnya sementara—properti akan tersimpan dalam daftar dengan status *Not verified* dan token meta tag-nya tetap sama selama masih memakai akun Google yang sama).

---

## Bagian 4: Memasang Meta Tag Verifikasi di OJS secara Persisten

Sekarang buka tab browser baru, login ke portal OJS jurnal menggunakan akun **Journal Manager**, lalu pasang meta tag yang baru saja disalin. Tersedia **dua jalur** yang sama-sama tidak membutuhkan akses server. Gunakan **Jalur Utama** terlebih dahulu.

### Jalur Utama (Direkomendasikan): *Distribution → Search Indexing → Custom Tags*

Fitur ini adalah fitur inti bawaan OJS 3.3 dan OJS 3.4 yang memang dirancang khusus oleh PKP (*Public Knowledge Project*) untuk menyisipkan tag `<meta>` mesin pencari ke dalam bagian `<head>` HTML.

**Keunggulannya dibanding plugin tambahan:**
- Tidak perlu menginstal atau mengaktifkan plugin pihak ketiga.
- Disimpan melalui REST API OJS langsung ke kolom `customHeaders` pada tabel database jurnal (*100% persisten* meski container Docker di-reboot).
- Lebih jarang memicu pemblokiran *Web Application Firewall* (WAF) kampus seperti FortiWeb atau ModSecurity.

**Langkah pemasangan di dasbor OJS:**

1. Pada menu navigasi kiri dasbor OJS, klik **Settings → Distribution**.
2. Pilih tab **Search Indexing**.
3. Gulir ke kolom **Custom Tags** (berketerangan: *"Custom HTML header tags to be inserted in the header of every page that can be used to help your site get indexed by search engines"*).
4. Tempelkan (*paste*) satu baris meta tag verifikasi dari GSC ke dalam kotak **Custom Tags**:

```html
<meta name="google-site-verification" content="CONTOH_TOKEN_VERIFIKASI_DARI_GSC">
```

   *(Baik berakhiran `/>` maupun `>` sama-sama valid pada HTML5 dan diterima oleh Google Search Console. Jika di kolom tersebut sudah ada tag lain sebelumnya, cukup tambahkan pada baris baru tanpa menghapus isi lama yang masih dipakai.)*

5. **Wajib diperiksa untuk jurnal multibahasa (*Multi-locale*):**
   - Jika jurnal mengaktifkan lebih dari satu bahasa (misalnya *English* dan *Bahasa Indonesia*), kolom **Custom Tags** di OJS biasanya menampilkan tab bahasa atau kolom terpisah untuk setiap bahasa.
   - Pastikan meta tag verifikasi ditempel **minimal pada bahasa utama (*Primary Locale*)**, dan sangat disarankan ditempel pada **semua tab bahasa aktif** agar halaman beranda selalu mencetak tag verifikasi apa pun bahasa yang diakses oleh Googlebot.
6. Klik tombol **Save** di kanan bawah halaman. Pastikan muncul notifikasi sukses (bukan pesan galat atau halaman terblokir).

### Jalur Alternatif (Cadangan): *Custom Header Plugin*

Apabila instalasi OJS menggunakan versi lama atau kustomisasi tertentu sehingga kolom **Custom Tags** tidak tersedia, pengelola dapat memakai **Custom Header Plugin**:

1. Buka **Settings → Website → Plugins → tab Installed Plugins**.
2. Cari **Custom Header Plugin** pada bagian *Generic Plugins*, lalu centang kotak di sebelah kanannya untuk mengaktifkannya.
3. Klik panah biru kecil di samping nama **Custom Header Plugin**, lalu pilih **Settings**.
4. Pada kotak **Header Content** (jangan ditaruh di *Footer Content* maupun *Backend Content*), tempelkan **hanya** baris meta tag verifikasi:

```html
<meta name="google-site-verification" content="CONTOH_TOKEN_VERIFIKASI_DARI_GSC">
```

5. Klik **OK** untuk menyimpan.

> **Peringatan Penting soal WAF Kampus (FortiWeb / ModSecurity):**
> Saat menyimpan formulir **Custom Header Plugin** di beberapa server universitas, perangkat WAF dapat memutus pengiriman dengan galat **HTTP 500 (*Web Page Blocked*)** apabila isi kotak mengandung tag `<script>` atau atribut `<meta http-equiv="...">`. Karena itu, **jangan mencampurkan skrip JavaScript ataupun tag `http-equiv` bersama meta tag verifikasi GSC**. Cukup simpan tag `<meta name="google-site-verification" ...>` murni, atau kembali gunakan **Jalur Utama (*Search Indexing → Custom Tags*)**.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#f9f9f9', 'primaryTextColor': '#222222', 'primaryBorderColor': '#1b365d', 'lineColor': '#1b365d', 'secondaryColor': '#eef2f7', 'tertiaryColor': '#ffffff'}}}%%
sequenceDiagram
    participant JM as Pengelola Jurnal (OJS)
    participant DB as Database OJS (Persisten)
    participant OJS as Server Web OJS
    participant GSC as Verifikator Google Search Console

    JM->>DB: Simpan meta tag di Search Indexing (Custom Tags)
    JM->>GSC: Klik tombol "Verify" (metode HTML tag)
    GSC->>OJS: GET URL Prefix (mengikuti redirect jika ada)
    OJS->>DB: Baca pengaturan customHeaders
    DB-->>OJS: Kembalikan meta tag google-site-verification
    OJS-->>GSC: Kirim HTML mentah dengan meta tag di blok head
    GSC-->>JM: Status: Ownership verified (HTML tag)
```

*Gambar 2. Mekanisme validasi di balik layar: tag verifikasi disimpan permanen di database OJS dan disajikan langsung pada HTML server-side `<head>`, sehingga terbaca oleh verifikator GSC tanpa bergantung pada file server maupun JavaScript.*

---

## Bagian 5: Pemeriksaan Pra-Verifikasi Sebelum Menekan Tombol Verify

Sebelum kembali ke Google Search Console, luangkan 30 detik untuk memastikan meta tag benar-benar sudah muncul di kode HTML mentah (*raw HTML*) halaman beranda jurnal. Langkah ini menghindarkan kebingungan bila verifikasi gagal karena cache atau salah *locale*.

### Cara 1: Pemeriksaan Lewat Browser (Tanpa Aplikasi Tambahan)

1. Buka jendela penyamaran (**Incognito / Private Window**) agar tidak terpengaruh sesi login admin maupun cache browser.
2. Kunjungi alamat URL prefix yang didaftarkan di GSC (misalnya `https://namajurnal.kampus.ac.id/` atau `https://ejournal.kampus.ac.id/index.php/namajurnal/`).
3. Setelah halaman beranda terbuka normal, buka kode sumber HTML mentah dengan menekan:
   - **Windows / Linux:** `Ctrl + U`
   - **macOS:** `Cmd + Option + U`
   *(Jangan hanya memeriksa lewat tab "Elements" di Inspect/DevTools jika ragu, karena "View Page Source" menunjukkan persis HTML mentah yang dibaca Googlebot tanpa JavaScript.)*
4. Tekan `Ctrl + F` (atau `Cmd + F`), lalu ketik: `google-site-verification`.
5. Pastikan **empat syarat ini terpenuhi**:
   - Baris `<meta name="google-site-verification" content="...">` **ditemukan**.
   - Posisinya berada **di antara tag `<head>` dan `</head>`** (bukan di bawah `<body>`).
   - Nilai `content="..."` **100% identik** karakter demi karakter dengan token di GSC (tidak ada spasi berlebih atau kutip ganda yang rusak).
   - Tag tercetak sebagai HTML normal (`<meta ...>`), **bukan** teks yang ter-escape (`&lt;meta ...&gt;`).

### Cara 2: Pemeriksaan Cepat Lewat Terminal (Opsional)

Bagi pengelola yang terbiasa menggunakan terminal (macOS/Linux/PowerShell), pemeriksaan sekaligus uji rantai *redirect* (`-L`) dapat dilakukan dengan satu perintah:

```bash
curl -sSL https://namajurnal.kampus.ac.id/ | grep -i "google-site-verification"
```

Jika pemasangan berhasil, terminal langsung mencetak satu baris:

```html
<meta name="google-site-verification" content="CONTOH_TOKEN_VERIFIKASI_DARI_GSC">
```

> **Jika tag belum muncul padahal sudah klik Save di OJS:**
> 1. Periksa kembali apakah meta tag sudah diisi pada tab **Primary Locale** (bahasa utama jurnal).
> 2. Apabila server kampus memakai lapisan *caching* (seperti Nginx cache, Varnish, atau Cloudflare), tunggu 2–5 menit lalu muat ulang *View Page Source* dengan `Ctrl + Shift + R` / `Cmd + Shift + R`.

---

## Bagian 6: Menjalankan Validasi dan Verifikasi Kepemilikan di GSC

Setelah pemeriksaan pra-verifikasi memastikan meta tag sudah tampil rapi di dalam `<head>`, selesaikan proses verifikasi di Google Search Console:

1. Kembali ke tab **Google Search Console**.
   - Jika jendela verifikasi sempat ditutup, pilih properti yang berstatus *Not verified* dari daftar properti di pojok kiri atas, lalu buka kembali bagian **Other verification methods → HTML tag**.
2. Klik tombol **VERIFY**.
3. Google akan langsung mengunjungi URL prefix situs jurnal, membaca blok `<head>`, dan mencocokkan tokennya dalam beberapa detik.
4. Jika seluruh langkah sebelumnya tepat, akan tampil kotak konfirmasi hijau bertuliskan:
   - **Ownership verified**
   - *Verification method: HTML tag*
5. Klik tombol **GO TO PROPERTY** untuk masuk ke dasbor properti jurnal.

### Perilaku Otomatis pada *Child URL Prefix* (Studi Kasus Subdomain Tunggal)

Pada arsitektur subdomain khusus satu jurnal—seperti studi kasus **AIJITL** (`https://aijitl.lppm.unand.ac.id/` yang mengarah ke `/index.php/aijitl`)—terdapat perilaku penting yang menguntungkan pengelola:

- Begitu properti induk **`https://aijitl.lppm.unand.ac.id/`** berhasil diverifikasi lewat **HTML tag**, apabila pengelola juga menambahkan (atau sebelumnya sudah terlanjur menambahkan) properti subpath **`https://aijitl.lppm.unand.ac.id/index.php/aijitl/`** pada akun Google yang sama, properti turunan tersebut akan **otomatis terverifikasi** (*Ownership auto verified*).
- Meski keduanya dapat aktif bersamaan, jadikan **properti induk (`https://subdomain-jurnal.ac.id/`)** sebagai dasbor utama untuk memantau trafik dan mendaftarkan sitemap agar tidak ada URL di bawah subdomain tersebut yang terlewat.

---

## Bagian 7: Memastikan GSC Membaca Situs dan Mulai Mengumpulkan Data Trafik

Berhasil melewati tahap **Ownership verified** berarti Google telah mengakui kepemilikan situs. Agar properti tersebut benar-benar **membaca seluruh halaman jurnal secara optimal dan segera mengumpulkan data trafik pencarian**, lakukan dua pemeriksaan singkat di dalam dasbor GSC berikut ini (masih 100% di dalam GSC, tanpa alat eksternal dan tanpa akses server).

### Langkah 7.1: Pastikan `robots.txt` Berstatus Valid

Status terverifikasi tidak otomatis berarti Googlebot diizinkan merayapi halaman. Jika server kampus secara tidak sengaja menaruh aturan blokir pada `robots.txt`, data trafik pencarian tidak akan pernah muncul.

1. Di bilah navigasi kiri GSC, buka **Settings**.
2. Pada bagian **Crawling**, klik **robots.txt** (klik *Open report* jika tersedia).
3. Pastikan file `robots.txt` terbaca dengan status **Valid** (HTTP `200 OK`) dan **tidak** memuat baris `Disallow: /` atau `Disallow: /index.php/`.
   - Contoh `robots.txt` OJS yang sehat hanya membatasi direktori internal seperti `Disallow: /cache/`, sehingga seluruh halaman beranda, edisi, dan artikel terbuka bagi Googlebot.

### Langkah 7.2: Daftarkan Sitemap XML Bawaan OJS

OJS secara otomatis menyediakan **Sitemap XML dinamis yang selalu diperbarui dari database** setiap kali ada artikel atau edisi baru terbit—sehingga pengelola tidak perlu membuat maupun mengunggah file `sitemap.xml` ke server.

1. Pastikan terlebih dahulu alamat sitemap OJS aktif dengan membukanya di tab browser baru:
   - Pola standar OJS: `https://namajurnal.kampus.ac.id/index.php/<slug-jurnal>/sitemap`
   - Pola jika `restful_urls = On`: `https://namajurnal.kampus.ac.id/<slug-jurnal>/sitemap`
   - Jika aktif, browser akan menampilkan dokumen XML berawalan `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">` berisi daftar seluruh halaman dan artikel jurnal.
2. Di bilah navigasi kiri GSC, klik menu **Sitemaps**.
3. Pada kotak **Add a new sitemap**, masukkan bagian akhiran alamat sitemap menyesuaikan tipe *URL prefix* properti yang didaftarkan:

| URL Prefix Properti di GSC | Teks yang Diketik di Kotak *Add a new sitemap* | Alamat Lengkap yang Terbentuk |
| :--- | :--- | :--- |
| `https://namajurnal.kampus.ac.id/` | `index.php/<slug-jurnal>/sitemap` | `https://namajurnal.kampus.ac.id/index.php/<slug-jurnal>/sitemap` |
| `https://ejournal.kampus.ac.id/index.php/<slug-jurnal>/` | `sitemap` | `https://ejournal.kampus.ac.id/index.php/<slug-jurnal>/sitemap` |
| `https://ejournal.kampus.ac.id/<slug-jurnal>/` *(tanpa `index.php`)* | `sitemap` | `https://ejournal.kampus.ac.id/<slug-jurnal>/sitemap` |

4. Klik tombol **Submit**, lalu klik **Got it** pada jendela konfirmasi.
5. Muat ulang (*refresh*) halaman **Sitemaps** setelah 10–30 detik. Pastikan pada tabel *Submitted sitemaps* kolom **Status** menunjukkan hijau **`Success`** dan kolom **Discovered pages** menampilkan jumlah halaman yang terdeteksi (pada studi kasus AIJITL, sitemap `index.php/aijitl/sitemap` langsung berstatus **`Success`** dengan **`66` discovered pages**).

### Langkah 7.3: Memahami Tampilan Awal dan Jadwal Munculnya Data Trafik

Tepat setelah verifikasi berhasil untuk pertama kali, jangan panik apabila membuka tab **Overview**, **Performance**, atau **Pages (Indexing)** lalu melihat pesan berikut:

> *"Processing data, please check again in a day or so"*

Pesan tersebut **sepenuhnya normal** untuk properti GSC yang baru diverifikasi. Itu menandakan verifikasi aktif dan Google sedang memproses agregasi data pencarian untuk URL prefix tersebut.

**Yang akan muncul dalam 24–48 jam ke depan di menu `Performance → Search results`:**
- **Total clicks:** jumlah klik pembaca dari hasil pencarian Google yang masuk ke situs jurnal.
- **Total impressions:** berapa kali tautan halaman atau artikel jurnal muncul di halaman hasil pencarian Google.
- **Average CTR & Average position:** rasio klik dan posisi rata-rata artikel di hasil pencarian.
- **Rincian tab bawah:**
  - **Queries** (kata kunci yang diketik peneliti/pembaca di Google),
  - **Pages** (halaman beranda atau artikel mana yang paling banyak memperoleh trafik pencarian),
  - **Countries** (negara asal pencari secara global),
  - **Devices** (desktop, ponsel, tablet).

> **Catatan Kemandirian GSC:** Google Search Console bekerja dan mengumpulkan data trafik pencarian Google secara **mandiri**. Situs OJS **tidak wajib** terhubung ke Google Analytics terlebih dahulu agar grafik *Performance* (klik, tayangan, kata kunci, dan negara) tampil di GSC.

---

## Bagian 8: Aturan Pemeliharaan dan Pemecahan Masalah

### Dua Aturan Emas Setelah Terverifikasi

1. **Jangan pernah menghapus meta tag `google-site-verification` di OJS.**
   Google Search Console tidak hanya memeriksa kepemilikan satu kali; Google melakukan pengecekan ulang secara berkala. Apabila suatu saat pengelola mengosongkan kolom **Search Indexing → Custom Tags** (atau menonaktifkan *Custom Header Plugin* jika memakai jalur cadangan), status verifikasi akan otomatis dicabut dan akses data trafik di GSC akan terkunci hingga meta tag dipasang kembali.
2. **Bagikan akses ke sesama editor melalui fitur *Users and permissions* GSC.**
   Pengelola tidak perlu membagikan kata sandi akun Gmail untuk memberi akses data GSC kepada Editor-in-Chief, pengelola LPPM, atau tim akreditasi. Cukup buka **Settings → Users and permissions → Add user** di GSC, masukkan alamat Gmail rekan redaksi, lalu pilih tingkat izin **Full** atau **Restricted**.

### Tabel Pemecahan Masalah (*Troubleshooting*)

| Pesan Galat / Gejala | Penyebab Paling Umum di OJS | Solusi Konkret |
| :--- | :--- | :--- |
| **`We couldn't find your verification meta tag`** saat klik *Verify* | (1) Meta tag belum diisi pada *Primary Locale*; (2) Situs portal multi-jurnal didaftarkan sebagai root domain alih-alih path jurnal; (3) Halaman masih tersimpan di cache server/CDN; (4) Salah akun Google sehingga token tidak cocok. | Periksa lewat *View Page Source* (`Ctrl+U` / `Cmd+Option+U`) di URL prefix persis yang didaftarkan. Pastikan tag ada di dalam `<head>` dan tokennya persis sama dengan yang tertera di jendela GSC. |
| **HTTP 500 / `Web Page Blocked`** saat klik *Save* di OJS | WAF kampus (FortiWeb / ModSecurity) mendeteksi pola yang dianggap berisiko pada *Custom Header Plugin* (biasanya karena ikut menempel `<script>` atau atribut `http-equiv`). | Pindahkan pemasangan ke fitur inti **Settings → Distribution → Search Indexing → Custom Tags**, dan pastikan isinya hanya `<meta name="google-site-verification" content="...">` murni. |
| **Gagal saat memilih metode *Google Tag Manager* atau *Google Analytics*** | Plugin bawaan OJS mencetak kode GTM/GA sebelum `</body>` (bukan di `<head>`) dan tidak mencetak `<noscript>` setelah `<body>`. | Tidak perlu mengubah kode server atau plugin. Langsung beralih ke metode **HTML tag** sesuai Bagian 3–4. |
| **Status Sitemap `Couldn't fetch`** di menu *Sitemaps* | (1) Salah memasukkan path (misalnya double `index.php/slug/` karena prefix properti sudah menyertakan `/index.php/slug/`); (2) Sitemap butuh beberapa menit pada pengambilan pertama; (3) Firewall kampus membatasi permintaan sementara. | Buka URL lengkap sitemap di browser dan pastikan tampil XML `<urlset>` dengan status `200 OK`. Sesuaikan isian kolom *Add a new sitemap* dengan tabel di Langkah 7.2, tunggu beberapa menit, lalu *refresh* atau *resubmit*. |
| **Data *Performance* tetap `0` atau kosong berhari-hari setelah lewat 48 jam** | (1) Properti yang diverifikasi salah protokol (`http://` padahal situs aktif di `https://`) atau salah `www.`; (2) `robots.txt` memblokir perayap; (3) Jurnal masih sangat baru sehingga belum ada halaman yang masuk indeks Google. | Periksa protokol `https://` pada pojok kiri atas GSC, periksa laporan `robots.txt` di *Settings*, dan pastikan sitemap berstatus `Success` dengan *Discovered pages* lebih dari `0`. |
| **Verifikasi mendadak hilang (*Not verified*) beberapa bulan kemudian** | Meta tag terhapus saat pembersihan pengaturan OJS, atau sebelumnya memakai metode *HTML file* pada container Docker *volatile* yang mengalami *restart*. | Pasang ulang meta tag verifikasi di **Search Indexing → Custom Tags** (persisten di database OJS), pastikan tampil di *View Page Source*, lalu klik **Verify** kembali di GSC. |

---

## Bagian 9: Checklist Ringkas Pengelola Jurnal

Gunakan daftar periksa sepuluh langkah berikut sebagai panduan cepat setiap kali mendaftarkan jurnal OJS baru ke Google Search Console tanpa akses server:

- [ ] **1. Tentukan URL kanonik jurnal** dari bilah alamat browser (cek `https://`, `www.`, dan apakah memakai `/index.php/`).
- [ ] **2. Tentukan cakupan prefix**: root subdomain (`https://jurnal.kampus.ac.id/`) untuk subdomain khusus satu jurnal, atau path lengkap (`https://ejournal.kampus.ac.id/index.php/slug/`) untuk portal multi-jurnal.
- [ ] **3. Buka Google Search Console**, klik **Add property**, lalu pilih panel kanan **URL prefix** (bukan *Domain*).
- [ ] **4. Pilih metode verifikasi `HTML tag`** di bawah *Other verification methods* dan salin penuh baris `<meta name="google-site-verification" ...>`.
- [ ] **5. Login ke OJS sebagai Journal Manager**, buka **Settings → Distribution → Search Indexing → Custom Tags**.
- [ ] **6. Tempelkan meta tag verifikasi** (murni tanpa `<script>` / `http-equiv`) pada bahasa utama (*Primary Locale*) dan seluruh bahasa aktif lain, lalu klik **Save**.
- [ ] **7. Lakukan *Pre-Flight Check***: buka beranda jurnal di jendela *Incognito*, tekan `Ctrl+U` / `Cmd+Option+U`, pastikan `<meta name="google-site-verification" ...>` tampil utuh di dalam `<head>`.
- [ ] **8. Kembali ke GSC dan klik `Verify`** hingga tampil konfirmasi hijau **Ownership verified**, lalu klik **Go to property**.
- [ ] **9. Aktifkan pembacaan halaman**: periksa `robots.txt` berstatus **Valid** di **Settings**, lalu daftarkan sitemap bawaan OJS di menu **Sitemaps** hingga berstatus **`Success`** dengan angka **Discovered pages** muncul.
- [ ] **10. Pertahankan meta tag secara permanen** di *Custom Tags* OJS, lalu periksa kembali menu **Performance** dalam **24–48 jam** saat data trafik pencarian Google mulai tampil.
