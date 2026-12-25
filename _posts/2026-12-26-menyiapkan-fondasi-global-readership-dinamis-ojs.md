---
layout: post
title: "Membangun Peta Global Readership Dinamis di OJS: Fondasi GA4, GTM, dan Halaman Fallback (Bagian 1 dari 2)"
description: "Panduan langkah demi langkah dari nol bagi jurnal OJS yang belum memiliki Google Analytics untuk menyiapkan fondasi halaman Global Readership dinamis berbasis Google Tag Manager, lolos filter TinyMCE dan WAF kampus, serta tahan terhadap pemblokir iklan browser."
date: 2026-12-26 00:05:00 +0700
image: /assets/images/global-readership-ojs/03_global_readership_dynamic_live.png
tags:
  - OJS
  - Google Analytics 4
  - Google Tag Manager
  - Global Readership
  - Jurnal Ilmiah
---

Menyediakan halaman sebaran pembaca internasional (*Global Readership*) yang hidup dan selalu terbarui secara otomatis pada situs jurnal berbasis **Open Journal Systems (OJS)** memberikan gambaran nyata mengenai dampak dan jangkauan geografis sebuah terbitan ilmiah. Berbeda dari gambar tangkapan layar statis yang cepat usang atau widget penghitung pihak ketiga (seperti *Flag Counter* maupun *ClustrMaps*) yang mulai menghitung dari nol dan memuat pelacak komersial tambahan, kartu peta dinamis berbasis **Google Analytics 4 (GA4)** memungkinkan pengunjung memilih langsung rentang waktu (*Last 7 days*, *Last 28 days*, *Last 90 days*, *This year*, hingga *All time*), mengarahkan kursor ke tiap negara di peta, serta membuka daftar lengkap seluruh negara pembaca.

Karena cakupan sistem ini membentang dari penyiapan akun telemetri pertama kali hingga penarikan data API lintas rentang waktu, panduan lengkapnya disusun menjadi **dua bagian yang saling terhubung**:

- **Bagian 1 dari 2 *(artikel ini)*** — Ditujukan bagi jurnal yang **berangkat dari nol (belum memiliki akun Google Analytics 4 maupun Google Tag Manager)**. Bagian pertama ini membahas alasan teknis mengapa skrip peta dinamis tidak bisa langsung ditempel ke editor OJS, cara membuat dan menautkan GA4 serta GTM ke OJS secara resmi, hingga cara membangun halaman *Custom Page* `Global Readership` di menu *About / General Information* lengkap dengan kerangka *fallback* agar halaman tidak rusak pada browser ber-*ad-blocker*.
- **Bagian 2 dari 2** ([*Menghubungkan API GA4 Multi-Rentang dan Widget Peta Dinamis via Tag Manager (Bagian 2 dari 2)*]({{ '/2026/12/26/menghubungkan-api-ga4-dan-peta-dinamis-gtm-ojs/' | relative_url }})) — Membahas pembuatan *endpoint* JSON multi-rentang waktu menggunakan Google Apps Script + proyek GCP standar (termasuk solusi mengatasi blokir OAuth *"This app is blocked"*), pemasangan *Custom HTML Tag* peta interaktif di Google Tag Manager, serta panduan mengatasi jebakan pemblokir `googletagmanager.com` pada ekstensi browser saat pengujian.

![Tampilan live halaman Global Readership dinamis pada portal OJS AIJITL]({{ '/assets/images/global-readership-ojs/03_global_readership_dynamic_live.png' | relative_url }})

*Gambar 1. Hasil akhir halaman Global Readership dinamis pada portal OJS AIJITL (`aijitl.lppm.unand.ac.id/index.php/aijitl/global-readership`): peta interaktif Google GeoChart memetakan 20 negara secara live dari GA4, dilengkapi tombol zoom, pemilih rentang waktu di kiri bawah, serta tombol ekspansi daftar negara.*

---

## Mengapa Skrip Peta Dinamis Tidak Bisa Ditempel Langsung di OJS?

Pengelola jurnal yang mencoba menyematkan peta interaktif atau *dropdown* pemilih tanggal langsung di dasbor OJS 3.3 hampir selalu terbentur oleh dua lapis keamanan standar pada server perguruan tinggi:

1. **Sanitasi HTML di Editor OJS (`allowed_html`)**: Pada konfigurasi keamanan `config.inc.php`, editor TinyMCE OJS menggunakan *HTMLPurifier* yang secara otomatis menghapus tag `<script>`, `<iframe>`, `<select>`, `<button>`, bahkan memodifikasi elemen `<div>` tertentu setiap kali halaman disimpan.
2. **Pemblokiran oleh *Web Application Firewall* (WAF) Kampus**: Banyak instalasi OJS universitas dilindungi perangkat WAF (seperti FortiWeb) yang memindai setiap pengiriman formulir `POST`. Ketika pengelola menempelkan tag `<script>` JavaScript ke dalam **Custom Header Plugin**, WAF mendeteksinya sebagai potensi serangan *Cross-Site Scripting (XSS)* dan langsung memutus permintaan dengan galat HTTP 500 (*Web Page Blocked*).

Solusi arsitektur yang paling bersih, resmi, dan tidak memerlukan perubahan konfigurasi server oleh tim IT kampus adalah memisahkan **kerangka halaman di OJS** dari **mesin perender dinamis di Google Tag Manager (GTM)**:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#f9f9f9', 'primaryTextColor': '#222222', 'primaryBorderColor': '#1b365d', 'lineColor': '#1b365d', 'secondaryColor': '#eef2f7'}}}%%
flowchart LR
    A["1. Buat GA4 & GTM\n(Dari Nol)"] --> B["2. Pasang ID GTM-XXXXXXX\ndi Plugin Resmi OJS"]
    B --> C["3. Buat Custom Page OJS\n(Jangkar HTML + Fallback)"]
    C --> D["4. Apps Script + GCP\n(JSON 5 Rentang Waktu GA4)"]
    D --> E["5. Tag Custom HTML GTM\n(Render Peta & Dropdown Live)"]
```

*Gambar 2. Lima tahap arsitektur Global Readership dinamis: Tahap 1–3 disiapkan pada Bagian 1 ini, sedangkan Tahap 4–5 diselesaikan pada Bagian 2.*

Pada arsitektur ini, OJS hanya menyimpan satu kode kontainer `GTM-XXXXXXX` pada plugin bawaan **Google Analytics** (yang merupakan teks ID biasa, bukan tag `<script>`, sehingga 100% lolos WAF) serta satu halaman *Custom Page* bersih yang berfungsi sebagai titik tumpu (*mount target*).

---

## Langkah 1: Membuat Properti GA4 dari Nol (Bagi Jurnal yang Belum Punya)

Apabila jurnal sama sekali belum pernah dipasangi Google Analytics, pembuatan properti GA4 dapat diselesaikan dalam beberapa menit secara gratis menggunakan akun Google resmi pengelola jurnal atau institusi:

1. Buka [analytics.google.com](https://analytics.google.com/) dan klik **Start measuring**.
2. Isi **Account name** (misalnya nama penerbit atau fakultas/LPPM), lalu klik **Next**.
3. Isi **Property name** dengan nama jurnal (misalnya `AIJITL - OJS`), pilih zona waktu (`Indonesia / GMT+7`), lalu lanjutkan hingga memilih kategori **Science / Academic** dan klik **Create**.
4. Pada layar pengumpulan data (*Choose a platform*), pilih **Web**:
   - Masukkan alamat domain situs jurnal (misalnya `https://namajurnal.kampus.ac.id`) dan nama *Stream* (`Portal OJS`).
   - Klik **Create & continue**.
5. Setelah *Web stream* terbentuk, catat **dua identitas penting** berikut karena keduanya memiliki fungsi berbeda:
   - **Measurement ID (`G-XXXXXXXXXX`)**: Terlihat di kanan atas halaman *Web stream details*. ID ini dipakai oleh Google Tag Manager untuk mengirim data kunjungan pembaca ke GA4.
   - **Property ID (9 digit angka, contoh: `546171169`)**: Buka menu **Admin (ikon roda gigi kiri bawah) → Property → Property details**, lalu salin angka **Property ID** di kanan atas. Angka 9 digit inilah yang nanti dipakai oleh API pada **Bagian 2** untuk menarik statistik negara pembaca.

> **Catatan Pembersihan Data GA4:** Agar data pembaca yang mulai terkumpul di GA4 baru tersebut bebas dari keramaian login internal editor dan bot perayap, terapkan juga pengaturan retensi 14 bulan dan penyaringan trafik sesuai panduan pendamping [*Membersihkan Data Trafik Jurnal di GA4*]({{ '/2026/12/25/membersihkan-data-trafik-jurnal-di-ga4/' | relative_url }}).

---

## Langkah 2: Menyiapkan Google Tag Manager & Menghubungkannya ke OJS

Langkah berikutnya adalah membuat kontainer **Google Tag Manager (GTM)** sebagai jembatan resmi yang menghubungkan OJS dengan GA4 sekaligus menjadi tempat menaruh widget peta interaktif tanpa memicu pemblokiran WAF kampus:

1. Buka [tagmanager.google.com](https://tagmanager.google.com/) dan klik **Create Account**.
2. Isi **Account Name** (nama unit/penerbit), pilih negara, isi **Container Name** dengan domain jurnal, pilih target platform **Web**, lalu klik **Create** dan setujui ketentuan layanan.
3. Catat ID kontainer yang muncul di bilah atas dengan format **`GTM-XXXXXXX`**.
4. Hubungkan kontainer GTM tersebut ke properti GA4 baru agar mulai merekam kunjungan pembaca:
   - Masuk ke menu **Tags → New**.
   - Beri nama `Google Tag - GA4 Pageview`.
   - Klik **Tag Configuration → Google Analytics → Google Tag**, lalu masukkan **Measurement ID (`G-XXXXXXXXXX`)** dari Langkah 1 pada kolom *Tag ID*.
   - Pada bagian **Triggering**, pilih **Initialization - All Pages** (atau *All Pages*), lalu klik **Save**.
   - Klik tombol biru **Submit** di kanan atas, beri nama versi `Initial GA4 Setup`, lalu klik **Publish**.
5. Pasang ID `GTM-XXXXXXX` ke portal OJS jurnal:
   - Login ke dasbor OJS sebagai **Journal Manager**.
   - Buka **Settings → Website → Plugins → Installed Plugins**.
   - Cari **Google Analytics Plugin**, centang kotak di sebelah kanannya untuk mengaktifkan, lalu klik panah kecil di samping namanya dan pilih **Settings**.
   - Masukkan kode **`GTM-XXXXXXX`** pada kolom *Account number* dan klik **OK**.

Mulai titik ini, situs OJS jurnal sudah resmi merekam pembaca per negara ke GA4 sekaligus siap menerima widget dinamis dari Tag Manager.

---

## Langkah 3: Mengapa Halaman OJS Perlu Kerangka *Fallback* (*Progressive Enhancement*)?

Kesalahan paling umum saat membangun halaman berbasis Google Tag Manager adalah membiarkan halaman OJS hanya berisi satu baris teks kosong seperti `<p>Loading map...</p>`.

Di dunia nyata, sebagian pembaca akademik menggunakan browser dengan ekstensi pemblokir pelacak—seperti **uBlock Origin**, **uBlock Origin Lite**, **AdGuard**, atau peramban **Brave**—yang secara bawaan memblokir seluruh skrip dari domain `googletagmanager.com`. Apabila `googletagmanager.com` dicegat oleh ekstensi browser pembaca:
- Halaman yang hanya berisi `<p>Loading map...</p>` akan tampak rusak dan berhenti selamanya pada tulisan *"Loading..."*.
- Sebaliknya, dengan prinsip **peningkatan progresif (*progressive enhancement*)**, halaman *Custom Page* di OJS diisi terlebih dahulu dengan sebuah kartu tabel HTML berkelas `table.aijitl-ga4-card` yang bersih dan lolos filter TinyMCE.

Cara kerjanya terbagi mulus untuk dua kelompok pengunjung:
1. **Pengunjung normal (mayoritas pembaca):** Begitu halaman selesai dimuat (`DOM Ready`), skrip dari Google Tag Manager otomatis mendeteksi elemen `table.aijitl-ga4-card` dan langsung menggantinya dengan **kartu peta dunia interaktif *live* beserta *dropdown* pemilih 5 rentang waktu** dari API GA4.
2. **Pengunjung dengan *ad-blocker* ketat:** Karena GTM diblokir oleh ekstensi mereka, kartu `table.aijitl-ga4-card` bawaan OJS tetap tampil utuh dan rapi tanpa pesan galat ataupun ruang kosong.

![Tampilan fallback kartu Global Readership pada OJS ketika skrip Tag Manager diblokir ekstensi browser]({{ '/assets/images/global-readership-ojs/01_global_readership_live.png' | relative_url }})

*Gambar 3. Tampilan kartu fallback HTML + gambar Retina pada OJS: memastikan halaman tetap rapi dan informatif bagi pembaca yang memblokir `googletagmanager.com`, sekaligus menjadi jangkar DOM bagi widget dinamis.*

---

## Langkah 4: Membuat *Custom Page* `Global Readership` di OJS

Untuk menyiapkan halaman beserta jangkar `table.aijitl-ga4-card` tersebut di OJS 3.3:

### A. Tambahkan CSS Murni di *Custom Header Plugin*

Berbeda dari tag `<script>` yang ditolak WAF kampus, tag **`<style>` (CSS murni tanpa JavaScript)** diizinkan sepenuhnya oleh WAF maupun OJS. CSS ini merapikan bingkai kartu *fallback* agar bersudut membulat dan responsif di ponsel:

1. Buka **Settings → Website → Plugins → Installed Plugins → Custom Header Plugin → Settings**.
2. Pada kotak **Header Content**, tempelkan blok CSS murni berikut lalu klik **OK**:

```html
<style>
  table.aijitl-ga4-card {
    border-collapse: separate !important;
    border-spacing: 0 !important;
    border: 1px solid #dadce0 !important;
    border-radius: 12px !important;
    box-shadow: 0 1px 3px rgba(60, 64, 67, 0.08) !important;
    background: #ffffff !important;
    max-width: 840px !important;
    width: 100% !important;
    overflow: hidden !important;
  }
  span.aijitl-ga4-check-pill {
    display: inline-block;
    border: 1px solid #dadce0;
    border-radius: 999px;
    padding: 3px 10px;
    font-size: 12px;
    color: #1e8e3e;
    font-weight: 700;
  }
  @media (max-width: 720px) {
    table.aijitl-ga4-layout,
    table.aijitl-ga4-layout > tbody,
    table.aijitl-ga4-layout > tbody > tr,
    table.aijitl-ga4-layout > tbody > tr > td {
      display: block !important;
      width: 100% !important;
      padding-left: 0 !important;
      padding-right: 0 !important;
    }
  }
</style>
```

### B. Buat Halaman `Global Readership` pada *Navigation Menu Items*

1. Masuk ke **Settings → Website → Setup → Navigation**.
2. Pada bagian **Navigation Menu Items**, klik **Add Item** dan isi:
   - **Title**: `Global Readership`
   - **Navigation Menu Type**: `Custom Page`
   - **Path**: `global-readership`
3. Pada kolom **Content**, klik ikon **Source code (`<>`)** di toolbar TinyMCE, lalu masukkan kerangka HTML jangkar berikut (sesuaikan nama jurnal, tautan *Privacy Statement*, serta gambar peta awal jika sudah mengunggah gambar PNG *fallback* melalui tombol *Insert/Edit Image*):

```html
<p style="margin:0 0 18px 0; line-height:1.65; color:#334155;">
  The dashboard below summarizes the international readership distribution of the
  <strong>Nama Jurnal Ilmiah</strong>
  based on active reader telemetry recorded via Google Analytics.
</p>

<table class="aijitl-ga4-card" width="100%" cellspacing="0" cellpadding="0" border="0" style="width:100%; border:1px solid #dadce0; background-color:#ffffff; margin:12px 0 22px 0;">
  <tbody>
    <tr>
      <td style="padding:20px 24px 16px 24px; border:0;">
        <table width="100%" cellspacing="0" cellpadding="0" border="0" style="width:100%; border-collapse:collapse; margin-bottom:14px;">
          <tbody>
            <tr>
              <td style="padding:0; border:0; font-size:16px; font-weight:bold; color:#202124;">
                Active users <span style="font-size:11px; color:#5f6368; font-weight:normal;">&#9662;</span>
                <span style="font-weight:normal; color:#5f6368;">by</span>
                Country <span style="font-size:11px; color:#5f6368; font-weight:normal;">&#9662;</span>
              </td>
              <td style="padding:0; border:0; text-align:right;">
                <span class="aijitl-ga4-check-pill" style="border:1px solid #dadce0; padding:3px 9px; font-size:12px; color:#1e8e3e;">&#10003; <span style="color:#5f6368; font-size:10px;">&#9662;</span></span>
              </td>
            </tr>
          </tbody>
        </table>

        <p style="margin:12px 0; font-size:13.5px; color:#5f6368;">
          Initializing readership telemetry dashboard... (If a browser content blocker is active, disable it on this domain to load interactive date-range filters.)
        </p>
      </td>
    </tr>
  </tbody>
</table>

<p style="margin:10px 0 0 0; font-size:13px; color:#5f6368; line-height:1.55;">
  <em>Note: Geographic readership metrics are aggregated anonymously at the country level in accordance with our
  <a href="https://domain-jurnal.ac.id/index.php/jurnal/about/privacy">Privacy Statement</a>.</em>
</p>
```

> **Tip:** Apabila jurnal ingin melengkapi bagian dalam `table.aijitl-ga4-card` dengan gambar peta PNG statis dan daftar angka awal (seperti pada *Gambar 3*) sehingga pembaca ber-*ad-blocker* pun tetap melihat grafik penuh tanpa teks pemberitahuan, cukup sisipkan elemen `<img>` peta dan baris `<tr>` negara di dalam `<td>` kartu tersebut. Kelas `table.aijitl-ga4-card` pada tabel terluar adalah penanda utama yang akan dikenali dan digantikan secara otomatis oleh widget dinamis GTM.

4. Klik **Save**.

### C. Tempatkan di Dalam Menu *About* / *General Information*

1. Masih pada halaman **Settings → Website → Setup → Navigation**, klik panah kecil pada **Primary Navigation Menu → Edit**.
2. Tarik (*drag-and-drop*) item **Global Readership** dari kolom kanan (**Unassigned Menu Items**) ke kolom kiri (**Assigned Menu Items**) sebagai *sub-menu* menjorok di bawah menu induk **About** (atau **General Information**), lalu klik **Save**.

---

## Langkah Selanjutnya (Bagian 2 dari 2)

Setelah properti GA4 aktif, kontainer `GTM-XXXXXXX` terpasang di OJS, dan halaman `/global-readership` memiliki elemen jangkar `table.aijitl-ga4-card` di menu navigasi jurnal, seluruh fondasi sisi OJS telah siap.

Pada bagian kedua panduan ini, pembahasan dilanjutkan ke inti sistem dinamisnya: membuat *endpoint* API multi-rentang waktu gratis di **Google Apps Script**, mengatasi pemblokiran OAuth *"This app is blocked"* lewat penautan proyek **Google Cloud Platform (GCP)** standar, menyuntikkan peta interaktif **Google GeoChart** beserta *dropdown* 5 rentang waktu lewat **Google Tag Manager**, serta cara menguji halaman tanpa terjebak pemblokiran ekstensi browser.

Lanjutkan membaca ke: [**Menghubungkan API GA4 Multi-Rentang dan Widget Peta Dinamis via Tag Manager (Bagian 2 dari 2)** &rarr;]({{ '/2026/12/26/menghubungkan-api-ga4-dan-peta-dinamis-gtm-ojs/' | relative_url }})
