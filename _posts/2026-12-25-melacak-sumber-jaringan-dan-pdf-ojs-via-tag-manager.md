---
layout: post
title: "Melacak Sumber Jaringan dan PDF OJS via Tag Manager (Bagian 2 dari 2)"
description: "Langkah teknis menghubungkan OJS dengan Google Tag Manager untuk memblokir bot headless, mencatat penyedia jaringan (ASN/ISP), memantau unduhan PDF galley, dan memilah trafik kampus serta publik."
date: 2026-12-25 08:15:00 +0700
image: /assets/images/panduan-ga4-ojs/03_gtm_tags_overview.png
tags:
  - Google Tag Manager
  - Google Analytics 4
  - OJS
  - Jurnal Ilmiah
---

Merapikan pengaturan di halaman Admin Google Analytics 4 (seperti dibahas pada artikel pertama, *Membersihkan Data Trafik Jurnal di GA4*) baru menyelesaikan separuh persoalan. Di luar masalah login redaksi, pengelola jurnal dan tim IT OJS masih menghadapi tiga kendala teknis di lapangan:

1. **Bot perayap tetap lolos:** Bot modern menjalankan browser sungguhan secara tersembunyi (*headless*) sehingga skrip GA4 tetap aktif.
2. **Nama penyedia jaringan tidak tercatat:** GA4 membuang alamat IP, padahal informasi penyedia jaringan (*Autonomous System Number* atau ASN dan nama ISP/cloud) sangat membantu untuk membedakan akses dari server cloud asing, jaringan seluler pembaca, atau jaringan internal kampus.
3. **Unduhan PDF OJS luput dari pelacakan:** Fitur bawaan *File downloads* di GA4 hanya mendeteksi tautan berakhiran `.pdf`, sedangkan tautan galeri artikel di OJS berbentuk `/article/view/123/45` atau `/article/download/123/45`.

Kendala lain yang kerap ditemui pada server perguruan tinggi adalah adanya *Web Application Firewall* (WAF) yang menolak penyimpanan tag `<script>` mentah melalui *Custom Header Plugin* di dashboard OJS. Solusi yang paling bersih dan aman adalah memindahkan seluruh logika penyaringan ke dalam **Google Tag Manager (GTM)**, lalu cukup memasukkan ID kontainer `GTM-` ke dalam plugin bawaan **Google Analytics** milik OJS.

## Alur kerja OJS, Tag Manager, dan GA4

Pada arsitektur ini, OJS hanya bertugas memuat satu kode kontainer `GTM-XXXXXXX` melalui plugin resminya. Ketika sebuah halaman dibuka, Tag Manager akan memeriksa lebih dulu apakah pengakses adalah halaman backend OJS atau bot terotomasi. Jika lolos, barulah Tag Manager mengirim *pageview*, membaca DOI artikel, menanyakan nama ASN/ISP ke layanan publik sekali per sesi (tanpa menyimpan alamat IP mentah), dan mendengarkan klik pada tombol PDF *galley*.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#f9f9f9', 'primaryTextColor': '#222222', 'primaryBorderColor': '#1b365d', 'lineColor': '#1b365d', 'secondaryColor': '#eef2f7'}}}%%
flowchart LR
    A["Halaman OJS (ID GTM-)"] --> B{"Bot / Halaman Login?"}
    B -- Ya --> C["Kill Switch aktif (0 data ke GA4)"]
    B -- Tidak --> D["Kirim Pageview + DOI + Viewport"]
    D --> E["Cek ASN/ISP via API Publik (1x per sesi)"]
    E --> F["Klasifikasi Internal Kampus vs Publik"]
    F --> G["Kirim event network_info & file_download ke GA4"]
```

*Gambar 1. Alur pemrosesan kunjungan di Google Tag Manager sebelum data dikirim ke Google Analytics 4.*

## Langkah 1: Daftarkan Custom Dimensions di GA4

Agar parameter tambahan yang dikirim oleh Tag Manager muncul sebagai kolom laporan yang bisa dibaca dan difilter, daftarkan terlebih dahulu dimensi kustomnya di GA4.

1. Masuk ke **Admin → Data display → Custom definitions**.
2. Klik **Create custom dimension** dan buat tujuh dimensi berikut satu per satu:

| Dimension name | Scope | User property / Event parameter | Kegunaan |
|---|---|---|---|
| `Network Provider User` | User | `net_provider` | Nama ASN dan ISP/Cloud pada tingkat pengguna |
| `Network ASN User` | User | `net_asn` | Nomor ASN jaringan pengguna |
| `Network Scope` | User | `net_scope` | Pemilah jaringan internal institusi vs publik |
| `Network Provider` | Event | `network_provider` | Nama lengkap ASN dan ISP pada tiap peristiwa |
| `Network Scope Event` | Event | `network_scope` | Label jaringan internal vs publik pada peristiwa |
| `Viewport Size` | Event | `viewport_size` | Ukuran jendela browser pembaca |
| `Article DOI` | Event | `article_doi` | DOI artikel dari metadata `citation_doi` OJS |

![Daftar Custom dimensions di GA4 untuk pelacakan jaringan dan artikel OJS]({{ '/assets/images/panduan-ga4-ojs/04_ga4_custom_definitions.png' | relative_url }})

*Gambar 2. Tujuh Custom dimensions yang terdaftar di GA4 untuk menerima data penyedia jaringan, klasifikasi internal/publik, ukuran viewport, dan DOI artikel.*

## Langkah 2: Buat Saved Comparisons di GA4 untuk memilah jaringan

Sebagian pengelola jurnal mempertanyakan apakah trafik dari jaringan internal kampus perlu dipisah ke properti GA4 tersendiri atau disatukan saja. Untuk jurnal akademik, **menyatukan dalam satu properti GA4** jauh lebih disarankan. Jaringan kampus juga dipakai oleh dosen, peneliti, dan mahasiswa sebagai pembaca sah. Dengan satu properti yang dilengkapi tombol *Saved Comparisons*, pengelola dapat melihat trafik gabungan sekaligus memilah pembaca luar kampus (*External Public*) dan akses jaringan kampus (*Internal Campus*) dalam satu klik tanpa menggandakan perawatan.

Apabila ada IP khusus server datacenter (bukan Wi-Fi dosen atau mahasiswa) yang ingin dibuang permanen, tim IT cukup memasukkan rentang CIDR IP server tersebut ke menu **Admin → Data streams → Configure tag settings → Define internal traffic**.

Untuk membuat tombol pemilah 1-klik:

1. Buka **Admin → Data display → Comparisons → Create**.
2. Buat perbandingan pertama bernama **`External Public Only`** dengan kondisi: **Include** → dimensi **`Network Scope`** → **`contains`** → **`External Public`**, lalu simpan.
3. Buat perbandingan kedua bernama **`Internal Campus Network`** dengan kondisi: **Include** → dimensi **`Network Scope`** → **`contains`** → **`Internal Campus`**, lalu simpan.

## Langkah 3: Siapkan Google Tag Manager (GTM)

Buka [tagmanager.google.com](https://tagmanager.google.com/), buat kontainer tipe **Web** baru (atau gunakan kontainer yang sudah terhubung dengan properti GA4 jurnal), lalu catat ID kontainernya yang berawalan `GTM-` (contoh format: `GTM-XXXXXXX`).

### A. Aktifkan Built-In Variables

Masuk ke **Variables → Built-In Variables → Configure**, lalu centang seluruh variabel berikut:
- `Page URL`, `Page Hostname`, `Page Path`
- `Click Element`, `Click Classes`, `Click ID`, `Click Target`, `Click URL`, `Click Text`

### B. Buat User-Defined Variables

Masuk ke **Variables → User-Defined Variables → New** dan buat variabel berikut:

1. **`CJS - Is Bot or Editorial Path`** (Tipe: **Custom JavaScript**):

```javascript
function() {
  var path = (window.location && window.location.pathname) || '';
  if (/\/(login|management|submissions|workflow|authorDashboard|reviewer)(\/|$)/i.test(path) || path.indexOf('$$$call$$$') !== -1) {
    return 'true';
  }
  var sw = (window.screen && window.screen.width) || 0;
  var sh = (window.screen && window.screen.height) || 0;
  var res = sw + 'x' + sh;
  var badRes = {'1366x1366':1, '1280x1200':1, '1600x1600':1, '800x600':1, '0x0':1};
  var ua = (navigator && navigator.userAgent) || '';
  var botUa = /HeadlessChrome|PhantomJS|SlimerJS|Playwright|Puppeteer|Selenium|Bytespider|GPTBot|ClaudeBot|CCBot|PetalBot|AhrefsBot|SemrushBot|MJ12bot|DotBot|DataForSeoBot|Baiduspider|YandexBot|Scrapy/i;
  if (
    (navigator && navigator.webdriver === true) ||
    window._phantom || window.__nightmare || window.callPhantom ||
    window.domAutomation || window.domAutomationController ||
    badRes[res] ||
    (sw === sh && sw >= 1000) ||
    botUa.test(ua)
  ) {
    return 'true';
  }
  return 'false';
}
```

2. **`CJS - Viewport Size`** (Tipe: **Custom JavaScript**):

```javascript
function() {
  var vw = window.innerWidth || (document.documentElement && document.documentElement.clientWidth) || 0;
  var vh = window.innerHeight || (document.documentElement && document.documentElement.clientHeight) || 0;
  return vw + 'x' + vh;
}
```

3. **`CJS - Article DOI`** (Tipe: **Custom JavaScript**):

```javascript
function() {
  var el = document.querySelector('meta[name="citation_doi"]') || document.querySelector('meta[name="DC.Identifier.DOI"]');
  var val = el ? (el.getAttribute('content') || '').trim() : '';
  return val || undefined;
}
```

4. **`CJS - Traffic Type`** (Tipe: **Custom JavaScript**, agar browser pribadi pengelola bisa ditandai dengan membuka `?ga_internal=1` sekali saja):

```javascript
function() {
  try {
    var s = (window.location && window.location.search) || '';
    if (s.indexOf('ga_internal=1') !== -1) localStorage.setItem('ojs_ga_internal', '1');
    else if (s.indexOf('ga_internal=0') !== -1) localStorage.removeItem('ojs_ga_internal');
    if (localStorage.getItem('ojs_ga_internal') === '1') return 'internal';
  } catch (e) {}
  return undefined;
}
```

5. Buat empat variabel bertipe **Data Layer Variable** dengan nama variabel data layer yang persis sama:
   - `DLV - network_provider` → Data Layer Variable Name: `network_provider`
   - `DLV - net_provider_short` → Data Layer Variable Name: `net_provider_short`
   - `DLV - network_asn` → Data Layer Variable Name: `network_asn`
   - `DLV - network_scope` → Data Layer Variable Name: `network_scope`

### C. Buat 5 Triggers

Masuk ke **Triggers → New** dan buat pemicu berikut:

1. **`Block - Bots and OJS Editorial Paths`**: Tipe **Custom Event**, Event name `.*` (centang **Use regex matching**), pilih **Some Custom Events** → `CJS - Is Bot or Editorial Path` `equals` `true`.
2. **`Init - Block GA Kill Switch`**: Tipe **Initialization**, pilih **Some Initialization Events** → `CJS - Is Bot or Editorial Path` `equals` `true`.
3. **`DOM Ready - Public Pages`**: Tipe **Page View - DOM Ready**, pilih **All DOM Ready Events**.
4. **`CE - network_info_ready`**: Tipe **Custom Event**, Event name `network_info_ready`, pilih **All Custom Events**.
5. **`Click - OJS Galley PDF`**: Tipe **Click - Just Links**, pilih **Some Link Clicks** → `Click URL` `matches RegEx (ignore case)` `/article/(download|view)/[0-9]+/[0-9]+`.

### D. Buat dan susun Tags

Masuk ke **Tags → New** dan buat tag berikut (ganti `G-XXXXXXXXXX` dengan Measurement ID GA4 jurnal, serta sesuaikan ASN dan blok IP kampus pada skrip resolver):

1. **`HTML - GA4 Bot Kill Switch`** (Tipe: **Custom HTML**, set Tag firing priority ke `100` pada *Advanced Settings*):
   - Firing Trigger: `Init - Block GA Kill Switch`

```html
<script>
  window['ga-disable-G-XXXXXXXXXX'] = true;
</script>
```

2. **`Google Tag - GA4 Pageview`** (Tipe: **Google Analytics → Google Tag**):
   - Tag ID: `G-XXXXXXXXXX`
   - Configuration settings: `send_page_view` = `true`
   - Shared event settings: `viewport_size` = `{{CJS - Viewport Size}}`, `article_doi` = `{{CJS - Article DOI}}`, `traffic_type` = `{{CJS - Traffic Type}}`
   - Firing Trigger: `DOM Ready - Public Pages` | Exception: `Block - Bots and OJS Editorial Paths`

3. **`HTML - Resolve Visitor ASN and ISP`** (Tipe: **Custom HTML**):
   - Firing Trigger: `DOM Ready - Public Pages` | Exception: `Block - Bots and OJS Editorial Paths`
   - Sesuaikan nilai `ASXXXXX`, nama institusi, dan prefiks IP kampus pada fungsi `classifyScope`. Skrip ini memanggil `ipwho.is` dengan cadangan otomatis ke `ipapi.co`, menyimpan hasilnya di `sessionStorage` selama sesi berlangsung, dan membuang alamat IP mentah agar tetap mematuhi kebijakan privasi Google.

```html
<script>
(function() {
  var CACHE_KEY = 'ojs_net_v1';
  var dataLayer = window.dataLayer = window.dataLayer || [];

  function classifyScope(asn, org, ip) {
    var a = String(asn || '').toUpperCase();
    var o = String(org || '').toLowerCase();
    var addr = String(ip || '').trim();
    if (
      a === 'ASXXXXX' ||
      o.indexOf('nama universitas') !== -1 ||
      addr.indexOf('103.xxx.xxx.') === 0
    ) {
      return 'Internal Campus';
    }
    return 'External Public';
  }

  function pushNet(asn, provider, scope) {
    dataLayer.push({
      event: 'network_info_ready',
      network_asn: asn,
      network_provider: provider,
      net_provider_short: provider.slice(0, 36),
      network_scope: scope || 'External Public'
    });
  }

  try {
    var raw = sessionStorage.getItem(CACHE_KEY);
    if (raw) {
      var cached = JSON.parse(raw);
      if (cached && cached.provider && cached.scope) {
        pushNet(cached.asn || 'unknown', cached.provider, cached.scope);
        return;
      }
    }
  } catch (e) {}

  function saveAndPush(asn, org, ip) {
    var cleanAsn = String(asn || '').replace(/^\s+|\s+$/g, '');
    if (cleanAsn && cleanAsn.toUpperCase().indexOf('AS') !== 0) {
      cleanAsn = 'AS' + cleanAsn;
    }
    var cleanOrg = String(org || '').replace(/^\s+|\s+$/g, '');
    if (!cleanAsn && !cleanOrg) return false;
    var provider = (cleanAsn && cleanOrg && cleanOrg.indexOf(cleanAsn) === -1)
      ? (cleanAsn + ' ' + cleanOrg)
      : (cleanOrg || cleanAsn);
    provider = provider.slice(0, 100);
    var finalAsn = (cleanAsn || 'unknown').slice(0, 36);
    var scope = classifyScope(finalAsn, cleanOrg, ip);
    try {
      sessionStorage.setItem(CACHE_KEY, JSON.stringify({ asn: finalAsn, provider: provider, scope: scope }));
    } catch (e) {}
    pushNet(finalAsn, provider, scope);
    return true;
  }

  function getJson(url, onOk, onErr) {
    try {
      var xhr = new XMLHttpRequest();
      xhr.open('GET', url, true);
      xhr.timeout = 3500;
      xhr.onreadystatechange = function() {
        if (xhr.readyState === 4) {
          if (xhr.status >= 200 && xhr.status < 300) {
            try { onOk(JSON.parse(xhr.responseText)); } catch (e) { onErr(); }
          } else { onErr(); }
        }
      };
      xhr.ontimeout = onErr;
      xhr.onerror = onErr;
      xhr.send();
    } catch (e) { onErr(); }
  }

  getJson('https://ipwho.is/', function(d) {
    var conn = (d && d.success !== false && d.connection) ? d.connection : null;
    if (!conn || !saveAndPush(conn.asn, conn.org || conn.isp, d.ip)) {
      getJson('https://ipapi.co/json/', function(d2) {
        if (d2 && (d2.org || d2.asn)) saveAndPush(d2.asn, d2.org, d2.ip);
      }, function() {});
    }
  }, function() {
    getJson('https://ipapi.co/json/', function(d2) {
      if (d2 && (d2.org || d2.asn)) saveAndPush(d2.asn, d2.org, d2.ip);
    }, function() {});
  });
})();
</script>
```

4. **`GA4 Event - network_info`** (Tipe: **Google Analytics: GA4 Event**):
   - Measurement ID: `G-XXXXXXXXXX` | Event Name: `network_info`
   - Event Parameters: `network_provider` = `{{DLV - network_provider}}`, `network_asn` = `{{DLV - network_asn}}`, `network_scope` = `{{DLV - network_scope}}`, `viewport_size` = `{{CJS - Viewport Size}}`, `article_doi` = `{{CJS - Article DOI}}`, `traffic_type` = `{{CJS - Traffic Type}}`
   - User Properties: `net_provider` = `{{DLV - net_provider_short}}`, `net_asn` = `{{DLV - network_asn}}`, `net_scope` = `{{DLV - network_scope}}`
   - Firing Trigger: `CE - network_info_ready` | Exception: `Block - Bots and OJS Editorial Paths`

5. **`GA4 Event - OJS PDF Galley Download`** (Tipe: **Google Analytics: GA4 Event**):
   - Measurement ID: `G-XXXXXXXXXX` | Event Name: `file_download`
   - Event Parameters: `file_extension` = `pdf`, `link_url` = `{{Click URL}}`, `link_text` = `{{Click Text}}`, `article_doi` = `{{CJS - Article DOI}}`, `network_provider` = `{{DLV - network_provider}}`, `network_scope` = `{{DLV - network_scope}}`, `traffic_type` = `{{DLV - Traffic Type}}`
   - Firing Trigger: `Click - OJS Galley PDF` | Exception: `Block - Bots and OJS Editorial Paths`

Jika sebelumnya sudah ada tag GA4 bawaan di dalam kontainer yang sama, tambahkan juga pengecualian `Block - Bots and OJS Editorial Paths` pada tag tersebut agar tidak menembakkan hit ganda saat bot berkunjung. Setelah semua selesai, klik **Submit → Publish** di kanan atas.

![Susunan Tags di Google Tag Manager beserta pemicu dan pengecualian bot]({{ '/assets/images/panduan-ga4-ojs/03_gtm_tags_overview.png' | relative_url }})

*Gambar 3. Susunan lengkap Tags di Google Tag Manager dengan aturan Exceptions untuk menahan bot serta halaman backend OJS.*

## Langkah 4: Pasang ID kontainer GTM di OJS

Langkah terakhir dilakukan langsung dari antarmuka admin OJS tanpa perlu mengubah berkas tema ataupun memasang skrip di *Custom Header Plugin*:

1. Masuk ke dashboard OJS sebagai **Journal Manager**.
2. Buka **Settings → Website → Plugins**.
3. Cari **Google Analytics Plugin** di bagian *Generic Plugins*, pastikan kotak centangnya aktif, lalu klik panah kecil di sebelah kiri nama plugin dan pilih **Settings**.
4. Ganti nilai kolom **Account number** dari `G-XXXXXXXXXX` menjadi ID kontainer GTM jurnal (`GTM-XXXXXXX`), lalu klik **OK**.

![Pengaturan Google Analytics Plugin di OJS 3.3 menggunakan ID kontainer GTM]({{ '/assets/images/panduan-ga4-ojs/05_ojs_ga_plugin_gtm.png' | relative_url }})

*Gambar 4. Pengisian ID kontainer GTM pada Google Analytics Plugin bawaan OJS 3.3 untuk menghindari pemblokiran skrip oleh firewall server.*

## Memanfaatkan data di laporan harian

Setelah terpasang, dimensi baru membutuhkan waktu sekitar 24 hingga 48 jam untuk terisi pada tabel laporan standar GA4. Pengelola jurnal dan tim IT selanjutnya dapat memantau data secara lebih jernih:

- **Menelusuri asal jaringan pengunjung:** Buka **Reports → Engagement → Events → `network_info`** atau gunakan **Explore** dengan dimensi **`Network Provider`**. Jika suatu saat terjadi lonjakan tidak wajar yang lolos dari filter resolusi layar, nama ASN atau penyedia cloud-nya akan langsung terlihat untuk ditindaklanjuti pada aturan firewall server.
- **Memilah pembaca luar kampus dan internal:** Klik **Add comparison** di bagian atas laporan GA4 dan pilih **`External Public Only`** atau **`Internal Campus Network`**.
- **Memantau artikel paling diminati:** Pada laporan **Events → `file_download`**, tambahkan dimensi **`Article DOI`** untuk melihat artikel mana yang berkas PDF-nya paling sering diunduh oleh pembaca.
