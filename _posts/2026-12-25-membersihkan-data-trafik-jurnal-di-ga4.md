---
layout: post
title: "Membersihkan Data Trafik Jurnal di GA4 (Bagian 1 dari 2)"
description: "Panduan teknis bagi pengelola jurnal OJS untuk mendeteksi lonjakan bot, memisahkan aktivitas login redaksi, dan merapikan konfigurasi dasar Google Analytics 4."
date: 2026-12-25 08:05:00 +0700
image: /assets/images/panduan-ga4-ojs/01_ga4_bot_fingerprint.png
tags:
  - Google Analytics 4
  - OJS
  - Jurnal Ilmiah
  - Pengelolaan Jurnal
---

Pengelola jurnal ilmiah membutuhkan Google Analytics 4 (GA4) untuk mengetahui dari mana saja datangnya pembaca ke situs jurnal. Data ini menjadi dasar penting saat menyusun laporan kinerja tahunan, mengevaluasi sebaran pembaca internasional untuk akreditasi, serta melihat apakah artikel yang diterbitkan mudah ditemukan lewat Google Search, Google Scholar, atau rujukan lainnya.

Masalahnya, angka kunjungan yang tampil di halaman depan GA4 sering kali tidak mencerminkan pembaca manusia yang sesungguhnya. Lonjakan trafik yang tiba-tiba naik ribuan sesi dalam semalam bisa saja berasal dari skrip perayap otomatis (*bot scraper*) yang memanen halaman jurnal. Di sisi lain, aktivitas rutin tim redaksi, editor, dan pengulas yang setiap hari membuka halaman login OJS juga ikut tercatat sebagai kunjungan pembaca apabila tidak dipisahkan sejak awal.

Artikel pertama ini membahas cara memeriksa keaslian lonjakan trafik di GA4 serta langkah manual untuk membersihkan konfigurasi dasarnya tanpa perlu menyentuh kode server. Untuk langkah lanjutan mengenai pemasangan pelacak penyedia jaringan (ASN/ISP), pemblokiran bot otomatis, dan pencatatan unduhan PDF OJS, pembahasannya dilanjutkan pada artikel kedua, [*Melacak Sumber Jaringan dan PDF OJS via Tag Manager (Bagian 2 dari 2)*]({{ '/2026/12/25/melacak-sumber-jaringan-dan-pdf-ojs-via-tag-manager/' | relative_url }}).

## Mengenali pola bot dan trafik internal di GA4

Lonjakan trafik pada situs jurnal berbasis Open Journal Systems (OJS) umumnya terbagi menjadi dua jenis gangguan utama: perayap otomatis dari pusat data cloud dan trafik administratif dari halaman belakang OJS.

### 1. Memeriksa anomali sumber dan resolusi layar

Ketika grafik pengunjung harian melonjak tajam secara mendadak, pengelola jurnal dapat memeriksanya melalui langkah berikut di GA4:

1. Buka menu **Reports → Acquisition → Traffic acquisition**.
2. Atur rentang tanggal pada kanan atas agar mencakup hari sebelum, saat, dan sesudah lonjakan terjadi.
3. Pada tabel laporan, ubah dimensi utama menjadi **Session source / medium**, lalu klik ikon tambah (`+`) di sebelahnya untuk menambahkan dimensi sekunder **Country**.
4. Perhatikan baris dengan porsi sesi terbesar. Apabila lonjakan didominasi `(direct) / (none)` dari satu negara pusat data seperti Singapura atau Tiongkok dengan *Average engagement time* hanya `0s` hingga `3s`, besar kemungkinan itu bukan pembaca manusia.

Untuk memastikan dugaan tersebut, buka menu **Reports → Tech → Tech details**:

1. Ubah dimensi utama menjadi **Browser** dan dimensi sekunder menjadi **Screen resolution**.
2. Gunakan tombol **Add filter** di kiri atas layar untuk menyaring **Country** ke negara yang mencurigakan (misalnya `Singapore`).

![Laporan Tech details GA4 yang menampilkan anomali resolusi layar bot]({{ '/assets/images/panduan-ga4-ojs/01_ga4_bot_fingerprint.png' | relative_url }})

*Gambar 1. Contoh pola perayap otomatis di GA4: ribuan kunjungan terkonsentrasi pada resolusi layar persegi tidak wajar seperti `1366x1366` dan `1280x1200` dengan durasi keterlibatan mendekati nol.*

Perangkat laptop, ponsel, maupun monitor biasa memiliki rasio layar persegi panjang seperti `1920x1080`, `1366x768`, atau `1440x900`. Ketika ribuan kunjungan datang dari browser Chrome dengan ukuran layar persegi seperti `1366x1366` atau `1280x1200` dan hampir semuanya tercatat sebagai pengguna baru (*New users* mendekati 100%), trafik tersebut hampir pasti berasal dari browser tanpa antarmuka (*headless browser*) yang dijalankan secara otomatis dari server cloud.

### 2. Mengapa GA4 tidak bisa menampilkan alamat IP

Pertanyaan yang sering muncul dari pengelola jurnal adalah apakah GA4 bisa langsung menampilkan alamat IP atau nama penyedia layanan internet (ISP) dari bot tersebut untuk data yang sudah lewat. Jawabannya tidak bisa.

Secara bawaan, Google Analytics 4 hanya membaca alamat IP pengunjung sesaat di server Google untuk memperkirakan negara dan kota, lalu langsung membuang alamat IP tersebut sebelum data disimpan ke laporan. Dimensi *Service Provider* dan *Network Domain* yang dulu tersedia di Universal Analytics juga telah dihapus oleh Google. Untuk data masa lalu, pelacakan IP hanya bisa dilihat dari catatan log server hosting (*access log*) atau panel keamanan seperti Cloudflare. Untuk data mendatang, nama penyedia jaringan tetap bisa direkam ke GA4 dengan metode khusus yang dibahas pada bagian kedua panduan ini.

### 3. Halaman login OJS yang mendominasi statistik

Gangguan kedua yang sering luput diperhatikan berasal dari internal pengelola sendiri. Pada OJS versi standar, plugin Google Analytics memuat pelacak di hampir seluruh halaman publik, termasuk halaman masuk (`/login`).

Jika tim redaksi, penulis, dan reviewer rutin mengakses portal setiap hari, halaman **Login** dapat menduduki peringkat teratas di laporan **Pages and screens**. Pada jurnal yang trafiknya masih berkembang, aktivitas login internal ini bisa menyumbang separuh lebih dari total tayangan halaman, sehingga mengaburkan minat baca terhadap artikel yang sebenarnya.

## Langkah manual merapikan konfigurasi dasar GA4

Sebelum memasang pelacak tambahan, ada empat pengaturan bawaan di halaman **Admin** GA4 yang sebaiknya segera diperbaiki oleh pengelola jurnal agar data dasar lebih sehat.

### 1. Menaikkan retensi data menjadi 14 bulan

Secara bawaan, GA4 hanya menyimpan data detail tingkat peristiwa (*event*) selama 2 bulan untuk keperluan menu **Explore**. Jika pengelola ingin menelusuri anomali trafik beberapa bulan ke belakang pada akhir tahun, data tersebut tidak akan muncul.

1. Masuk ke **Admin** (ikon roda gigi di kiri bawah).
2. Di kolom **Data collection and modification**, klik **Data retention**.
3. Ubah pilihan **Event data retention** dari `2 months` menjadi **`14 months`**.
4. Pastikan opsi **Reset user data on new activity** tetap aktif (`ON`), lalu klik **Save**.

### 2. Mengaktifkan filter trafik internal

GA4 menyediakan filter bawaan bernama `Internal Traffic`, tetapi status awalnya adalah `Testing` sehingga trafik yang ditandai sebagai internal tetap masuk ke semua laporan.

1. Buka **Admin → Data collection and modification → Data filters**.
2. Klik baris **Internal Traffic** (`Operation: Exclude`).
3. Pada bagian **Filter state**, ubah dari `Testing` menjadi **`Active`**.
4. Klik **Save**, lalu pilih **Activate filter** pada jendela konfirmasi.

Setelah aktif, setiap kunjungan yang membawa parameter `traffic_type = internal` akan otomatis dikeluarkan dari laporan standar GA4.

### 3. Mengecualikan domain sendiri dari daftar referral

Pada portal OJS, pembaca kerap berpindah dari halaman abstrak ke halaman penampil PDF atau kembali setelah proses login. Kadang kala perpindahan ini tercatat sebagai rujukan (*referral*) dari domain jurnal itu sendiri (*self-referral*), yang memutus sesi asli pembaca dari Google Search atau Google Scholar.

1. Buka **Admin → Data collection and modification → Data streams**.
2. Klik aliran data web jurnal yang aktif.
3. Gulir ke bawah dan klik **Configure tag settings**.
4. Pada bagian **Settings**, klik **Show more**, lalu pilih **List unwanted referrals**.
5. Pilih tipe kecocokan **Referral domain contains**, masukkan domain portal OJS (misalnya `namajurnal.kampus.ac.id`), lalu klik **Save**.

Apabila layar Google Tag Manager meminta publikasi perubahan setelah menyimpan pengaturan ini, klik **Submit** lalu **Publish** di pojok kanan atas.

### 4. Memisahkan tayangan halaman login dan editorial OJS

Sambil menunggu pemasangan penyaring di sisi situs, GA4 menyediakan fitur **Event modification** di sisi server analitik untuk mencegah halaman login dan alur kerja editorial terhitung sebagai `page_view` pembaca.

1. Buka **Admin → Data display → Events**.
2. Pada tab **Custom configurations** atau tombol **Modify event**, klik **Create**.
3. Isi kolom konfigurasi sebagai berikut:
   - **Modification name:** `exclude_ojs_login_and_editorial`
   - **Matching conditions** (tambahkan dua kondisi):
     1. `event_name` | `equals` | `page_view`
     2. `page_location` | `matches regular expression (ignore case)` | `.*/(login|management|submissions|workflow|authorDashboard|reviewer)(/.*|\?.*|$)`
   - **Modify parameters** (tambahkan dua perubahan):
     1. `event_name` → nilai baru: `ojs_internal_view`
     2. `traffic_type` → nilai baru: `internal`
4. Klik **Create** atau **Save**.

![Pengaturan Event modification di GA4 untuk menyaring halaman login dan editorial OJS]({{ '/assets/images/panduan-ga4-ojs/02_ga4_event_modification.png' | relative_url }})

*Gambar 2. Aturan Event modification di GA4 untuk memindahkan tayangan halaman login dan editorial OJS ke parameter internal agar tidak terhitung sebagai pembaca artikel.*

Dengan kombinasi empat langkah di atas, riwayat data ke depan menjadi lebih panjang (14 bulan), perpindahan antarpengaman domain OJS tidak memutus atribusi sumber pembaca, dan kunjungan ke halaman login maupun panel redaksi langsung tersaring oleh filter `Internal Traffic`.

---

Pengaturan dasar di sisi GA4 sudah cukup untuk membersihkan kontaminasi internal, tetapi belum cukup untuk memblokir *bot scraper* yang mengeksekusi JavaScript, belum merekam nama penyedia jaringan (ASN/ISP), serta belum menangkap klik pembaca pada tombol PDF OJS. Langkah teknis pemasangannya menggunakan Google Tag Manager dan plugin bawaan OJS dibahas lengkap pada bagian kedua: [*Melacak Sumber Jaringan dan PDF OJS via Tag Manager (Bagian 2 dari 2)*]({{ '/2026/12/25/melacak-sumber-jaringan-dan-pdf-ojs-via-tag-manager/' | relative_url }}).
