---
layout: post
title: "Menghubungkan API GA4 Multi-Rentang dan Widget Peta Dinamis via Tag Manager (Bagian 2 dari 2)"
description: "Panduan teknis membangun endpoint JSON multi-rentang dari Google Analytics Data API menggunakan Google Apps Script dan proyek GCP standar, memasang widget peta interaktif ber-dropdown tanggal via Google Tag Manager di OJS, serta mengatasi pemblokiran googletagmanager.com oleh ekstensi ad-blocker."
date: 2026-12-26 00:15:00 +0700
image: /assets/images/global-readership-ojs/04_global_readership_dropdown_28d.png
tags:
  - Google Analytics 4
  - Google Tag Manager
  - Google Apps Script
  - OJS
  - Global Readership
---

Artikel ini merupakan kelanjutan langsung dari [**Membangun Peta Global Readership Dinamis di OJS: Fondasi GA4, GTM, dan Halaman Fallback (Bagian 1 dari 2)**]({{ '/2026/12/26/menyiapkan-fondasi-global-readership-dinamis-ojs/' | relative_url }}). Pada **Bagian 1**, jurnal yang berangkat dari nol telah memiliki properti Google Analytics 4 (beserta 9 digit **Property ID**-nya), kontainer **Google Tag Manager (`GTM-XXXXXXX`)** yang tertaut ke plugin resmi OJS, serta halaman *Custom Page* `/global-readership` dengan tabel jangkar `table.aijitl-ga4-card`.

Pada **Bagian 2 dari 2** ini, fondasi tersebut dihidupkan menjadi dasbor **Global Readership** yang sepenuhnya dinamis seperti kartu asli di dalam Google Analytics 4:
- Pengunjung dapat mengganti rentang waktu secara langsung melalui *dropdown* (**Last 7 days**, **Last 28 days**, **Last 90 days**, **This year (Jan – Today)**, dan **All time**) tanpa memuat ulang halaman.
- Peta dunia interaktif (**Google Charts GeoChart**) mewarnai seluruh negara pembaca secara otomatis dengan skala kontras logaritmik, mendukung *hover tooltip* angka pembaca per negara, serta dilengkapi tombol zoom `+` dan `−`.
- Apabila jumlah negara pembaca melampaui 7 baris teratas, tombol **`View countries (N) →`** otomatis muncul untuk membuka daftar lengkap seluruh negara.

---

## Arsitektur Penarikan Data Multi-Rentang Tanpa Biaya Server

Browser pengunjung tidak boleh memanggil *Google Analytics Data API* secara langsung karena kunci rahasia akun Google akan terekspos ke publik dan kuota API cepat habis jika ratusan pembaca membuka halaman secara bersamaan.

Solusi gratis yang berjalan seluruhnya di infrastruktur resmi Google adalah menempatkan **Google Apps Script** sebagai perantara (*serverless proxy*) yang dilengkapi penyimpanan sementara (**`CacheService` selama 6 jam**):

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#f9f9f9', 'primaryTextColor': '#222222', 'primaryBorderColor': '#1b365d', 'lineColor': '#1b365d', 'secondaryColor': '#eef2f7'}}}%%
sequenceDiagram
    participant V as Browser Pengunjung
    participant GTM as Tag Manager (DOM Ready)
    participant GAS as Google Apps Script (Cache 6 Jam)
    participant GA4 as Google Analytics Data API

    V->>GTM: Buka halaman /global-readership
    GTM->>V: Ganti table.aijitl-ga4-card menjadi Widget Interaktif
    GTM->>GAS: GET JSON Multi-Rentang (7d, 28d, 90d, ytd, all)
    alt Cache 6 Jam Masih Berlaku
        GAS-->>GTM: Kembalikan JSON instan (< 100 ms)
    else Cache Kedaluwarsa
        GAS->>GA4: runReport (5 rentang waktu untuk Property ID)
        GA4-->>GAS: Daftar negara & activeUsers per rentang
        GAS-->>GTM: Simpan ke Cache 6 jam & kirim JSON
    end
    GTM->>V: Render GeoChart SVG + Tabel + Dropdown 5 Rentang
    V->>V: Pengunjung ganti dropdown (0 ms, langsung dari memori)
```

*Gambar 1. Alur kerja penarikan satu paket JSON berisi 5 rentang waktu sekaligus: menghemat kuota API GA4 dan membuat pergantian dropdown di sisi pembaca berlangsung instan tanpa jeda jaringan.*

Kunci efisiensi desain ini terletak pada pengemasan **lima rentang waktu sekaligus** (`7d`, `28d`, `90d`, `ytd`, dan `all`) ke dalam satu respons JSON berukuran ringan (~10–15 KB). Begitu halaman terbuka, perpindahan dari *This year* ke *Last 28 days* atau *Last 7 days* terjadi seketika (`0 ms`) di memori browser pembaca tanpa memanggil server lagi.

---

## Langkah 1: Membuat Skrip Konektor Multi-Rentang di Google Apps Script

1. Pastikan sudah login ke browser menggunakan akun Google yang memiliki akses baca ke properti GA4 jurnal.
2. Buka [script.google.com](https://script.google.com/) dan klik **New project**.
3. Ubah judul proyek di kiri atas menjadi `Journal GA4 Readership API`.
4. Hapus seluruh kode bawaan di `Code.gs`, lalu tempelkan kode lengkap berikut (ganti `GA4_PROPERTY_ID` dengan **9 digit angka Property ID** GA4 jurnal yang telah dicatat pada Bagian 1, misalnya `'546171169'`):

```javascript
var GA4_PROPERTY_ID = 'GANTI_DENGAN_9_DIGIT_PROPERTY_ID_GA4';
var CACHE_TTL_SECONDS = 21600; // Cache 6 jam (21.600 detik)

function fetchRange_(startDate, endDate) {
  var request = AnalyticsData.newRunReportRequest();

  var dateRange = AnalyticsData.newDateRange();
  dateRange.startDate = startDate;
  dateRange.endDate = endDate;
  request.dateRanges = [dateRange];

  var dimCode = AnalyticsData.newDimension();
  dimCode.name = 'countryId';
  var dimName = AnalyticsData.newDimension();
  dimName.name = 'country';
  request.dimensions = [dimCode, dimName];

  var metric = AnalyticsData.newMetric();
  metric.name = 'activeUsers';
  request.metrics = [metric];

  var orderBy = AnalyticsData.newOrderBy();
  var metricOrder = AnalyticsData.newMetricOrderBy();
  metricOrder.metricName = 'activeUsers';
  orderBy.metric = metricOrder;
  orderBy.desc = true;
  request.orderBys = [orderBy];
  request.limit = 250;

  var report = AnalyticsData.Properties.runReport(request, 'properties/' + GA4_PROPERTY_ID);
  var countries = [];

  if (report.rows) {
    for (var i = 0; i < report.rows.length; i++) {
      var row = report.rows[i];
      var code = (row.dimensionValues[0] && row.dimensionValues[0].value) || '';
      var name = (row.dimensionValues[1] && row.dimensionValues[1].value) || '';
      var users = parseInt(row.metricValues[0].value, 10) || 0;

      if (!name || name === '(not set)' || users <= 0) continue;
      if (code === '(not set)') code = '';

      countries.push({
        code: code,
        country: name,
        users: users
      });
    }
  }
  return countries;
}

function doGet(e) {
  var cache = CacheService.getScriptCache();
  var cacheKey = 'journal_ga4_countries_multirange_v1';

  if (!(e && e.parameter && e.parameter.nocache === '1')) {
    var cached = cache.get(cacheKey);
    if (cached) {
      return ContentService.createTextOutput(cached)
        .setMimeType(ContentService.MimeType.JSON);
    }
  }

  var currentYear = new Date().getFullYear();
  var defs = [
    { key: '7d',  label: 'Last 7 days',               start: '7daysAgo',              end: 'today' },
    { key: '28d', label: 'Last 28 days',              start: '28daysAgo',             end: 'today' },
    { key: '90d', label: 'Last 90 days',              start: '90daysAgo',             end: 'today' },
    { key: 'ytd', label: 'This year (Jan \u2013 Today)', start: currentYear + '-01-01', end: 'today' },
    { key: 'all', label: 'All time (since 2024)',     start: '2024-01-01',            end: 'today' }
  ];

  var ranges = {};
  for (var i = 0; i < defs.length; i++) {
    var d = defs[i];
    ranges[d.key] = {
      label: d.label,
      countries: fetchRange_(d.start, d.end)
    };
  }

  var payload = JSON.stringify({
    defaultRange: 'ytd',
    updatedAt: new Date().toISOString(),
    ranges: ranges
  });

  if (payload.length < 95000) {
    cache.put(cacheKey, payload, CACHE_TTL_SECONDS);
  }

  return ContentService.createTextOutput(payload)
    .setMimeType(ContentService.MimeType.JSON);
}
```

5. Tekan `Ctrl+S` (atau `Cmd+S`) untuk menyimpan.
6. Pada bilah sisi kiri di sebelah tulisan **Services**, klik tanda **`+`**, pilih **Google Analytics Data API** (pastikan *Identifier* tetap bernama `AnalyticsData`), lalu klik **Add**.

---

## Langkah 2: Mengatasi Blokir OAuth *"This app is blocked"* via Proyek GCP Standar

Apabila pengelola langsung menekan *Deploy → New deployment* pada titik ini menggunakan akun Gmail biasa, jendela izin Google akan menolak akses dengan pesan peringatan:

> **This app is blocked**
> *This app tried to access some sensitive info in your Google Account. To keep your account safe, Google blocked this access.*

Hal ini terjadi karena izin baca Google Analytics (`analytics.readonly`) tergolong *sensitive scope*, dan Google memblokir izin sensitif pada proyek *default* tersembunyi bawaan Apps Script. Solusi resminya sangat singkat dan **100% gratis (tanpa perlu mengaktifkan kartu kredit atau akun *billing*)** dengan menautkan proyek **Google Cloud Platform (GCP)** standar milik sendiri:

1. Buka [console.cloud.google.com](https://console.cloud.google.com/) menggunakan akun Google yang sama.
2. Klik pemilih proyek di kiri atas → **New Project**, beri nama misalnya `journal-ga4-api`, lalu klik **Create** dan pastikan proyek tersebut terpilih.
3. Pada halaman **Dashboard** proyek baru tersebut, salin deretan angka **Project number** (contoh format: `261161228647` — gunakan *Project number* berupa angka, bukan *Project ID*).
4. Aktifkan API GA4 pada proyek GCP tersebut:
   - Buka menu **APIs & Services → Library**.
   - Cari **Google Analytics Data API**, klik namanya, lalu tekan tombol **Enable**.
5. Atur layar izin OAuth ke mode *Testing* untuk akun sendiri:
   - Buka menu **APIs & Services → OAuth consent screen** (atau **Google Auth Platform → Overview / Audience**).
   - Pilih **Get started**, isi *App name* (`Journal GA4 Readership API`), pilih email pengelola sebagai *User support email* dan *Developer contact*, pilih tipe **External**, lalu simpan.
   - Masuk ke tab **Audience**, pastikan *Publishing status* berada pada **Testing**, lalu pada bagian **Test users** klik **+ Add users** dan masukkan alamat email Google pengelola tersebut, kemudian simpan.
6. Tautkan *Project number* GCP ke Google Apps Script:
   - Kembali ke tab **Google Apps Script**, klik ikon roda gigi **Project Settings** di bilah kiri.
   - Gulir ke bagian **Google Cloud Platform (GCP) Project**, klik **Change project**, tempelkan angka **Project number** dari langkah ke-3, lalu klik **Set project**.
7. Terbitkan sebagai Web App publik:
   - Klik **Deploy (kanan atas) → New deployment**.
   - Klik ikon roda gigi di samping *Select type* → pilih **Web app**.
   - Isi *Description* (`Multi-range GA4 JSON`), atur **Execute as** ke **`Me`**, dan atur **Who has access** ke **`Anyone`**.
   - Klik **Deploy** → **Authorise access**. Pilih akun Google tadi; ketika muncul layar *"Google hasn't verified this app"*, klik **Advanced → Go to Journal GA4 Readership API (unsafe) → Continue / Allow**.
8. Salin **Web app URL** yang berakhiran `/exec` (`https://script.google.com/macros/s/.../exec`). Buka URL tersebut sekali di tab browser untuk memastikan teks JSON berisi objek `"ranges":{"7d":...,"28d":...,"ytd":...}` tampil dengan benar.

---

## Langkah 3: Memasang Trigger & Widget Dinamis di Google Tag Manager

Setelah URL Web App `/exec` siap, langkah terakhir adalah menyuntikkan antarmuka peta interaktif dan *dropdown* rentang waktu melalui kontainer **Google Tag Manager (`GTM-XXXXXXX`)** yang sudah terpasang di OJS:

### A. Buat Trigger `DOM Ready` Khusus Halaman `Global Readership`

1. Buka [tagmanager.google.com](https://tagmanager.google.com/) dan pilih kontainer **`GTM-XXXXXXX`** milik jurnal.
2. Masuk ke menu **Triggers → New**:
   - Nama Trigger: `DOM Ready - Global Readership Page`
   - Klik **Trigger Configuration** → pilih **Page View - DOM Ready** *(penting: gunakan DOM Ready, bukan Page View biasa, agar elemen tabel jangkar `table.aijitl-ga4-card` di halaman OJS dipastikan sudah selesai terbentuk sebelum skrip berjalan)*.
   - Pilih **Some DOM Ready Events**.
   - Atur syarat kondisi: **`Page Path`** → **`contains`** → **`global-readership`**.
   - Klik **Save**.

### B. Buat *Custom HTML Tag* Peta Interaktif

1. Masuk ke menu **Tags → New**:
   - Nama Tag: `HTML - Global Readership Dynamic Map`
   - Klik **Tag Configuration** → pilih **Custom HTML**.
2. Tempelkan kode berikut pada kotak HTML, lalu ganti nilai `GA4_WEBAPP_URL` dengan **Web app URL (`/exec`)** dari Langkah 2 *(seluruh kode ditulis dalam sintaks ES5 murni `var` dan `function` agar lolos validator kompiler Google Tag Manager)*:

```html
<style>
  .aijitl-ga4-dyn-widget {
    background: #ffffff; border: 1px solid #dadce0; border-radius: 12px;
    padding: 20px 24px 16px 24px; max-width: 840px; margin: 12px 0 22px 0;
    box-shadow: 0 1px 3px rgba(60, 64, 67, 0.08);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: #202124; box-sizing: border-box;
  }
  .aijitl-ga4-dyn-widget * { box-sizing: border-box; }
  .aijitl-ga4-dyn-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 18px; }
  .aijitl-ga4-dyn-title { font-size: 16px; font-weight: 500; color: #202124; display: flex; align-items: center; flex-wrap: wrap; gap: 5px; }
  .aijitl-ga4-dyn-caret { font-size: 11px; color: #5f6368; margin-right: 2px; }
  .aijitl-ga4-dyn-badge { display: inline-flex; align-items: center; gap: 6px; border: 1px solid #dadce0; border-radius: 999px; padding: 4px 10px; background: #ffffff; color: #5f6368; font-size: 11px; flex-shrink: 0; }
  .aijitl-ga4-dyn-grid { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr); gap: 24px; align-items: start; }
  @media (max-width: 720px) { .aijitl-ga4-dyn-grid { grid-template-columns: 1fr; } .aijitl-ga4-dyn-widget { padding: 16px; } }
  .aijitl-ga4-dyn-map-wrap { position: relative; width: 100%; min-height: 255px; background: #ffffff; overflow: hidden; border-radius: 6px; }
  .aijitl-ga4-dyn-stage { width: 100%; min-height: 245px; transform-origin: center center; transition: transform 0.2s ease-out; }
  .aijitl-ga4-dyn-zoom { position: absolute; right: 8px; bottom: 24px; display: flex; flex-direction: column; background: #ffffff; border: 1px solid #dadce0; border-radius: 4px; box-shadow: 0 1px 4px rgba(60, 64, 67, 0.16); overflow: hidden; z-index: 5; }
  .aijitl-ga4-dyn-zoom button { width: 32px; height: 32px; border: 0; background: #ffffff; color: #5f6368; font-size: 18px; line-height: 1; cursor: pointer; padding: 0; display: flex; align-items: center; justify-content: center; }
  .aijitl-ga4-dyn-zoom button:first-child { border-bottom: 1px solid #eceff1; }
  .aijitl-ga4-dyn-zoom button:hover { background: #f8f9fa; color: #202124; }
  .aijitl-ga4-dyn-note { font-size: 10px; color: #5f6368; text-align: right; margin-top: 4px; padding-right: 4px; }
  .aijitl-ga4-dyn-thead { display: flex; justify-content: space-between; align-items: center; font-size: 11px; font-weight: 600; letter-spacing: 0.7px; color: #5f6368; text-transform: uppercase; padding-bottom: 6px; border-bottom: 1px dashed #bdc1c6; margin-bottom: 4px; }
  .aijitl-ga4-dyn-rows { list-style: none; margin: 0; padding: 0; }
  .aijitl-ga4-dyn-row { padding: 7px 0 0 0; }
  .aijitl-ga4-dyn-row-top { display: flex; justify-content: space-between; align-items: baseline; font-size: 13.5px; color: #202124; margin-bottom: 6px; gap: 12px; }
  .aijitl-ga4-dyn-country { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .aijitl-ga4-dyn-metrics { display: inline-flex; align-items: baseline; gap: 18px; flex-shrink: 0; font-variant-numeric: tabular-nums; }
  .aijitl-ga4-dyn-count { font-weight: 500; color: #202124; }
  .aijitl-ga4-dyn-dash { color: #80868b; font-size: 12px; }
  .aijitl-ga4-dyn-track { width: 100%; height: 2.5px; background: #f1f3f4; overflow: hidden; }
  .aijitl-ga4-dyn-fill { height: 100%; background: #1a73e8; min-width: 3px; border-radius: 1px; }
  .aijitl-ga4-dyn-foot { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; margin-top: 18px; padding-top: 6px; font-size: 13px; color: #5f6368; }
  .aijitl-ga4-dyn-select { appearance: auto; border: 1px solid #dadce0; border-radius: 6px; background: #ffffff; color: #3c4043; font-size: 13px; font-weight: 500; padding: 5px 10px; cursor: pointer; font-family: inherit; }
  .aijitl-ga4-dyn-select:hover, .aijitl-ga4-dyn-select:focus { border-color: #1a73e8; outline: none; }
  .aijitl-ga4-dyn-toggle { border: 0; background: transparent; color: #1a73e8; font-size: 13px; font-weight: 600; cursor: pointer; padding: 4px 6px; border-radius: 4px; display: inline-flex; align-items: center; gap: 4px; }
  .aijitl-ga4-dyn-toggle:hover { background: #eef4fe; }
</style>
<script>
(function () {
  var GA4_WEBAPP_URL = "https://script.google.com/macros/s/GANTI_DENGAN_ID_DEPLOYMENT_APPS_SCRIPT/exec";

  var FALLBACK_PAYLOAD = {
    defaultRange: "ytd",
    ranges: {
      ytd: {
        label: "This year (Jan \u2013 Today)",
        countries: []
      }
    }
  };

  function mountDynamicCard() {
    var staticCard = document.querySelector("table.aijitl-ga4-card");
    if (!staticCard || document.getElementById("aijitl-ga4-dyn-root")) return;

    var container = document.createElement("div");
    container.id = "aijitl-ga4-dyn-root";
    container.className = "aijitl-ga4-dyn-widget";
    container.innerHTML =
      '<div class="aijitl-ga4-dyn-head">' +
        '<div class="aijitl-ga4-dyn-title"><span>Active users</span><span class="aijitl-ga4-dyn-caret">\u25BE</span><span style="color:#5f6368;font-weight:400;">by</span><span>Country</span><span class="aijitl-ga4-dyn-caret">\u25BE</span></div>' +
        '<div class="aijitl-ga4-dyn-badge" title="Live Google Analytics 4 Telemetry"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#1e8e3e" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"></circle><polyline points="8.5 12.5 11 15 15.8 9.8"></polyline></svg><span class="aijitl-ga4-dyn-caret" style="margin:0;">\u25BE</span></div>' +
      '</div>' +
      '<div class="aijitl-ga4-dyn-grid">' +
        '<div class="aijitl-ga4-dyn-map-wrap"><div class="aijitl-ga4-dyn-stage" id="aijitl-dyn-geochart"></div><div class="aijitl-ga4-dyn-zoom"><button type="button" id="aijitl-dyn-zoom-in" aria-label="Zoom in">+</button><button type="button" id="aijitl-dyn-zoom-out" aria-label="Zoom out">\u2212</button></div><div class="aijitl-ga4-dyn-note">Map Data \u00A9 Google</div></div>' +
        '<div><div class="aijitl-ga4-dyn-thead"><span>Country</span><span>Active Users</span></div><ul class="aijitl-ga4-dyn-rows" id="aijitl-dyn-rows"></ul></div>' +
      '</div>' +
      '<div class="aijitl-ga4-dyn-foot"><select id="aijitl-dyn-range" class="aijitl-ga4-dyn-select" aria-label="Select date range"></select><button type="button" id="aijitl-dyn-toggle" class="aijitl-ga4-dyn-toggle" style="display:none;"></button></div>';

    staticCard.parentNode.replaceChild(container, staticCard);

    var state = { payload: FALLBACK_PAYLOAD, activeKey: "ytd", showAll: false, zoom: 1, chartReady: false };
    var stageEl = document.getElementById("aijitl-dyn-geochart");
    var rowsEl = document.getElementById("aijitl-dyn-rows");
    var selectEl = document.getElementById("aijitl-dyn-range");
    var toggleEl = document.getElementById("aijitl-dyn-toggle");

    function populateRangeDropdown() {
      var ranges = state.payload.ranges || {};
      var order = ["7d", "28d", "90d", "ytd", "all"];
      selectEl.innerHTML = "";
      for (var i = 0; i < order.length; i++) {
        var k = order[i];
        if (!ranges[k]) continue;
        var opt = document.createElement("option");
        opt.value = k;
        opt.textContent = ranges[k].label;
        if (k === state.activeKey) opt.selected = true;
        selectEl.appendChild(opt);
      }
    }

    function getActiveCountries() {
      var r = (state.payload.ranges && state.payload.ranges[state.activeKey]) || { countries: [] };
      return r.countries || [];
    }

    function renderTable() {
      var list = getActiveCountries();
      rowsEl.innerHTML = "";
      if (!list.length) {
        var emptyLi = document.createElement("li");
        emptyLi.className = "aijitl-ga4-dyn-row";
        emptyLi.textContent = "Loading readership data...";
        rowsEl.appendChild(emptyLi);
        toggleEl.style.display = "none";
        return;
      }
      var maxUsers = list[0].users || 1;
      for (var m = 0; m < list.length; m++) if (list[m].users > maxUsers) maxUsers = list[m].users;
      var visible = state.showAll ? list : list.slice(0, 7);
      for (var i = 0; i < visible.length; i++) {
        var item = visible[i];
        var pct = Math.max(1.5, Math.min(100, (item.users / maxUsers) * 100));
        var li = document.createElement("li");
        li.className = "aijitl-ga4-dyn-row";
        var top = document.createElement("div");
        top.className = "aijitl-ga4-dyn-row-top";
        var nameSpan = document.createElement("span");
        nameSpan.className = "aijitl-ga4-dyn-country";
        nameSpan.textContent = item.country;
        var metricsSpan = document.createElement("span");
        metricsSpan.className = "aijitl-ga4-dyn-metrics";
        var countSpan = document.createElement("span");
        countSpan.className = "aijitl-ga4-dyn-count";
        countSpan.textContent = Number(item.users).toLocaleString();
        var dashSpan = document.createElement("span");
        dashSpan.className = "aijitl-ga4-dyn-dash";
        dashSpan.textContent = "-";
        metricsSpan.appendChild(countSpan);
        metricsSpan.appendChild(dashSpan);
        top.appendChild(nameSpan);
        top.appendChild(metricsSpan);
        var track = document.createElement("div");
        track.className = "aijitl-ga4-dyn-track";
        var fill = document.createElement("div");
        fill.className = "aijitl-ga4-dyn-fill";
        fill.style.width = pct.toFixed(1) + "%";
        track.appendChild(fill);
        li.appendChild(top);
        li.appendChild(track);
        rowsEl.appendChild(li);
      }
      if (list.length > 7) {
        toggleEl.style.display = "inline-flex";
        toggleEl.textContent = state.showAll ? "Show top 7 \u2191" : "View countries (" + list.length + ") \u2192";
      } else {
        toggleEl.style.display = "none";
      }
    }

    function drawMap() {
      if (!state.chartReady || !window.google || !window.google.visualization) return;
      var list = getActiveCountries();
      var dt = new google.visualization.DataTable();
      dt.addColumn("string", "Country");
      dt.addColumn("number", "Active users");
      for (var i = 0; i < list.length; i++) {
        var c = list[i];
        dt.addRow([{ v: c.country, f: c.country }, { v: Math.log1p(c.users), f: Number(c.users).toLocaleString() }]);
      }
      var chart = new google.visualization.GeoChart(stageEl);
      chart.draw(dt, {
        colorAxis: { minValue: 0.4, colors: ["#9ec3ff", "#4285f4", "#1967d2"] },
        backgroundColor: "#ffffff", datalessRegionColor: "#eceff1", defaultColor: "#eceff1",
        legend: "none", keepAspectRatio: true, tooltip: { textStyle: { color: "#202124", fontSize: 12 } }
      });
    }

    selectEl.addEventListener("change", function () { state.activeKey = selectEl.value; state.showAll = false; renderTable(); drawMap(); });
    toggleEl.addEventListener("click", function () { state.showAll = !state.showAll; renderTable(); });
    document.getElementById("aijitl-dyn-zoom-in").addEventListener("click", function () { state.zoom = Math.min(2.4, +(state.zoom + 0.35).toFixed(2)); stageEl.style.transform = "scale(" + state.zoom + ")"; });
    document.getElementById("aijitl-dyn-zoom-out").addEventListener("click", function () { state.zoom = Math.max(1, +(state.zoom - 0.35).toFixed(2)); stageEl.style.transform = "scale(" + state.zoom + ")"; });

    populateRangeDropdown();
    renderTable();

    var s = document.createElement("script");
    s.src = "https://www.gstatic.com/charts/loader.js";
    s.async = true;
    s.onload = function () {
      window.google.charts.load("current", { packages: ["geochart"] });
      window.google.charts.setOnLoadCallback(function () { state.chartReady = true; drawMap(); });
    };
    document.head.appendChild(s);

    var rt = null;
    window.addEventListener("resize", function () { clearTimeout(rt); rt = setTimeout(drawMap, 220); });

    if (GA4_WEBAPP_URL && GA4_WEBAPP_URL.indexOf("https://") === 0) {
      fetch(GA4_WEBAPP_URL).then(function (r) { return r.json(); }).then(function (json) {
        if (json && json.ranges && json.ranges.ytd) {
          state.payload = json;
          if (!json.ranges[state.activeKey]) state.activeKey = json.defaultRange || "ytd";
          populateRangeDropdown();
          renderTable();
          drawMap();
        }
      }).catch(function () {});
    }
  }

  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", mountDynamicCard);
  else mountDynamicCard();
})();
</script>
```

3. Pada bagian **Triggering**, pilih **`DOM Ready - Global Readership Page`**, lalu klik **Save**.
4. Klik tombol **Submit** di kanan atas halaman Google Tag Manager, isi *Version Name* (misalnya `Add Global Readership Dynamic GA4 Map`), lalu tekan **Publish**.

---

## Peringatan Penting: Pemblokiran `googletagmanager.com` oleh Ekstensi Browser (*Ad-Blocker*)

Satu fenomena teknis yang paling sering membingungkan pengelola jurnal sesaat setelah menekan tombol **Publish** di GTM adalah: ketika halaman `/global-readership` dibuka kembali di browser yang sama, **tampilan halaman seolah-olah tidak berubah sama sekali**—*dropdown* rentang waktu tidak muncul dan yang terlihat masih kartu *fallback* statis dari Bagian 1.

> **Penyebab Utamanya Bukan Kegagalan GTM, Melainkan Ekstensi *Ad-Blocker* di Browser:**
> Ekstensi pemblokir iklan dan pelacak privasi pada peramban—seperti **uBlock Origin**, **uBlock Origin Lite**, **AdGuard**, **AdBlock Plus**, **Ghostery**, maupun fitur bawaan **Brave Shields** dan *Strict Tracking Prevention*—secara otomatis mencegat setiap pemanggilan skrip ke domain `https://www.googletagmanager.com/gtag/js` atau `gtm.js`.
>
> Apabila diperiksa melalui panel *Developer Tools → Network*, permintaan ke `googletagmanager.com` pada browser ber-*ad-blocker* akan tampak dialihkan melalui kode status `307 Internal Redirect` menuju berkas tiruan kosong (`chrome-extension://.../web_accessible_resources/google-analytics_analytics.js`). Akibatnya, kontainer Tag Manager beserta *Custom HTML Tag* peta dinamis tidak pernah dieksekusi di jendela browser tersebut.

Agar tidak menimbulkan kebingungan baik bagi tim redaksi maupun pembaca situs jurnal, perhatikan dua hal berikut:

1. **Saat Pengelola Jurnal Menguji Hasil Publikasi:**
   Matikan sementara (*pause*) atau masukkan domain jurnal (misalnya `aijitl.lppm.unand.ac.id`) ke daftar putih (*whitelist*) pada ekstensi *ad-blocker* di browser kerja, atau buka halaman melalui peramban bersih tanpa ekstensi pemblokir (seperti Safari standar atau profil Chrome terpisah), lalu lakukan pemuatan ulang penuh (*hard reload*).
2. **Perlindungan Otomatis bagi Pembaca Ber-*Ad-Blocker*:**
   Berkat arsitektur *fallback* (`table.aijitl-ga4-card`) yang telah dipasang pada **Bagian 1**, pengunjung publik yang tetap menyalakan *ad-blocker* ketat **tidak akan menjumpai halaman kosong atau rusak**. Mereka tetap melihat kartu *fallback* bawaan OJS, sedangkan pengunjung tanpa pemblokir `googletagmanager.com` otomatis menikmati widget peta interaktif *live* beserta pemilih rentang waktu penuh.

---

## Hasil Verifikasi Live: Pergantian Rentang Waktu Instan

Pada pengujian langsung di portal **AIJITL** (`https://aijitl.lppm.unand.ac.id/index.php/aijitl/global-readership`) setelah kontainer GTM dipublikasikan, halaman otomatis memuat ke-20 negara pembaca aktif dari properti GA4 jurnal pada tampilan awal **`This year (Jan – Today)`** (seperti ditampilkan pada gambar pembuka [Bagian 1]({{ '/2026/12/26/menyiapkan-fondasi-global-readership-dinamis-ojs/' | relative_url }})).

Ketika pemilih tanggal di kiri bawah kartu diganti ke **`Last 28 days`**, tabel peringkat negara, panjang *progress bar* biru, jumlah total negara pada tombol **`View countries`**, serta gradasi warna biru pada peta dunia langsung diperbarui seketika di layar tanpa memuat ulang halaman:

![Kartu Global Readership dinamis saat dropdown diganti ke Last 28 days]({{ '/assets/images/global-readership-ojs/04_global_readership_dropdown_28d.png' | relative_url }})

*Gambar 2. Tampilan kartu Global Readership live sesaat setelah pengunjung memilih rentang waktu `Last 28 days`: angka Indonesia (165), Singapore (15), Malaysia (11), United States (4), Germany (2), Australia (1), dan Brazil (1) beserta arsiran peta GeoChart langsung menyesuaikan data GA4 28 hari terakhir.*

Seluruh pembaruan angka selanjutnya berlangsung sepenuhnya otomatis mengikuti telemetri harian Google Analytics 4 dengan penyegaran *cache* setiap 6 jam di Google Apps Script—tanpa perlu lagi menyunting HTML, mengambil tangkapan layar manual, ataupun mengunggah ulang gambar peta ke dasbor OJS.

---

*Artikel ini adalah penutup dari seri dua bagian. Untuk melihat kembali penyiapan properti GA4 dari nol, pemasangan kontainer Tag Manager di OJS, serta pembuatan halaman Custom Page tahan-ad-blocker, baca kembali [**Bagian 1 dari 2: Membangun Peta Global Readership Dinamis di OJS — Fondasi GA4, GTM, dan Halaman Fallback**]({{ '/2026/12/26/menyiapkan-fondasi-global-readership-dinamis-ojs/' | relative_url }}).*
