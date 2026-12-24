---
layout: post
title: "Mengenal Orchestrator: Cara Kerja Dua Model AI dalam Satu Giliran"
description: "Mengulas cara kerja fitur Orchestrator di Google Antigravity yang menggabungkan model perencana (Planner) dan model pelaksana (Executor) dalam satu giliran kerja, lengkap dengan diagram dan studi kasus nyata."
date: 2026-12-24 20:30:00 +0700
image: /assets/og-default.jpg
tags:
  - AI
  - Google Antigravity
  - Orchestrator
  - Productivity
---

*Ketika satu asisten AI terasa terlalu lambat untuk pekerjaan teknis berulang, atau justru kurang teliti saat merancang tugas besar, konsep "Orchestrator" hadir untuk menjembatani keduanya.*

---

Banyak orang yang baru mulai menggunakan kecerdasan buatan (AI) untuk membantu pekerjaan sehari-hari sering menemukan satu pola yang sama: ada model AI yang sangat pintar menyusun strategi, tetapi terasa lambat dan boros kuota; sebaliknya, ada model AI yang sangat gesit dan hemat, tetapi sesekali kurang cermat jika langsung dilempar ke masalah yang kompleks dan melibatkan banyak berkas sekaligus.

Di **Google Antigravity**, persoalan klasik tersebut dijawab melalui fitur bernama **Orchestrator**. Alih-alih memaksa satu model AI mengerjakan segalanya sendirian, Orchestrator menggabungkan **dua model AI dengan karakter berbeda di dalam satu giliran kerja (*single turn*)**.

Artikel ini mengulas cara kerja Orchestrator dari nol—mulai dari konsep dasarnya, pembagian peran di balik layar, contoh penggunaan sehari-hari, hingga cara membedakannya dari sistem multi-agen paralel.

---

## Masalah yang Ingin Diselesaikan

Untuk memahami alasan hadirnya Orchestrator, bayangkan sebuah proyek pembuatan buku atau aplikasi sederhana. Pekerjaan tersebut sebenarnya terdiri dari dua jenis aktivitas yang sangat berbeda:

1. **Aktivitas Strategis**: Membaca keseluruhan bahan, memahami struktur yang sudah ada, memetakan masalah, dan menyusun langkah kerja yang aman.
2. **Aktivitas Eksekusi Lapangan**: Mencari bagian spesifik di dalam dokumen atau kode, menyunting baris demi baris, menjalankan skrip, serta menguji apakah hasilnya benar-benar berjalan.

Jika seluruh aktivitas lapangan dikerjakan oleh model AI berukuran besar seperti **Gemini Neon** atau **Gemini Carbon**, hasilnya memang tajam, tetapi waktu tunggu dan konsumsi kuotanya menjadi kurang efisien untuk langkah-langkah rutin. Sebaliknya, jika seluruh pekerjaan diserahkan kepada model cepat seperti **Gemini Helium** atau **Gemini Hydrogen** tanpa rencana matang, risiko salah arah pada tugas lintas banyak berkas akan lebih tinggi.

**Orchestrator** memisahkan dua jenis pekerjaan itu secara otomatis: satu model berperan sebagai **Perencana (*Planner*)**, dan satu model lainnya berperan sebagai **Pelaksana (*Executor*)**.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart LR
    subgraph S["1. Model Tunggal (Single Model)"]
        direction LR
        U1["Instruksi Pengguna"] --> M1["1 Model yang Sama\n(Berpikir + Menyunting + Menguji)"] --> R1["Hasil Akhir"]
    end

    subgraph PR["2. Prompt Router Biasa"]
        direction LR
        U2["Instruksi Pengguna"] --> RT{"Router\nPilih 1 Model"}
        RT -- "Tugas Ringan" --> MF["Model Cepat saja\n(Awal hingga akhir)"]
        RT -- "Tugas Berat" --> MB["Model Besar saja\n(Awal hingga akhir)"]
    end

    subgraph OR["3. Orchestrator (Antigravity)"]
        direction LR
        U3["Instruksi Pengguna"] --> PL["Planner (Model Besar)\nRiset & Susun Rencana"]
        PL -- "Serahkan langkah\n(Hand-off)" --> EX["Executor (Model Cepat)\nSunting Berkas, Build & Test"]
        EX -- "Laporkan hasil /\nMinta koreksi" --> PL
        PL --> R3["Hasil Terverifikasi"]
    end

    style S fill:#ffffff,stroke:#94a3b8,color:#0f172a
    style PR fill:#ffffff,stroke:#94a3b8,color:#0f172a
    style OR fill:#ffffff,stroke:#94a3b8,color:#0f172a
```

Perbedaan pentingnya terletak pada koordinasi. *Prompt router* biasa hanya menebak tingkat kesulitan permintaan, lalu melempar seluruh giliran ke **satu** model saja. Sementara itu, **Orchestrator** benar-benar mengoordinasikan **dua** model berbeda yang saling berkolaborasi dalam **satu giliran percakapan yang sama**.

---

## Dua Peran Utama: *Planner* dan *Executor*

Cara paling mudah membayangkan Orchestrator adalah hubungan antara **koki kepala** dan **asisten koki** di sebuah dapur:

- **Koki Kepala (*Planner*)** memeriksa bahan yang tersedia, membaca pesanan, lalu menyusun resep dan urutan kerja yang jelas. Ia tidak langsung memotong bawang atau menggoreng satu per satu.
- **Asisten Koki (*Executor*)** mengeksekusi resep tersebut dengan kecepatan tinggi: memotong bahan, memasak, menata piring, dan mencicipi rasanya.
- Apabila di tengah jalan ada bahan yang habis atau rasa masakan meleset, asisten koki melapor kembali ke koki kepala untuk menyesuaikan resep.

Di Google Antigravity, pembagian peran tersebut dipetakan sebagai berikut:

| Peran | Tanggung Jawab Utama | Model yang Didukung | Bawaan (*Default*) |
| :--- | :--- | :--- | :--- |
| **Planner** *(Orchestrator Model)* | Menjelajahi proyek atau folder dalam mode *read-only* (hanya baca), menyusun rencana konkret, menetapkan batas evaluasi ulang, meninjau progres, serta menjawab langsung jika tidak ada berkas yang perlu diubah. | **Gemini Neon**, **Gemini Carbon**, **Gemini Argon** *(Enterprise)*, **Claude Opus 5.5** | **Gemini Neon** (`High`) |
| **Executor** *(Executor Model)* | Mencari berkas spesifik, menyunting kode atau teks, menjalankan perintah terminal (*build* / *test* / skrip), dan memverifikasi hasil terhadap rencana Planner. | **Gemini Helium**, **Gemini Hydrogen** *(fallback)*, **Gemini Neon**, **Claude Sonnet 5.5** | **Gemini Helium** (`High`) |

---

## Bagaimana Satu Giliran Kerja Berjalan?

Setiap kali pengguna mengirim pesan atau instruksi, satu giliran (*turn*) dimulai. Alur di balik layar berjalan secara berurutan dan terstruktur:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'actorBkg': '#ffffff', 'actorBorder': '#64748b', 'actorTextColor': '#0f172a', 'actorLineColor': '#94a3b8', 'signalColor': '#334155', 'signalTextColor': '#0f172a', 'labelBoxBkgColor': '#ffffff', 'labelBoxBorderColor': '#94a3b8', 'labelTextColor': '#0f172a', 'loopTextColor': '#0f172a', 'noteBkgColor': '#ffffff', 'noteBorderColor': '#94a3b8'}}}%%
sequenceDiagram
    actor U as Pengguna
    participant P as Planner (mis. Gemini Neon)
    participant E as Executor (mis. Gemini Helium)

    U->>P: 1. Kirim instruksi atau pertanyaan
    P->>P: 2. Eksplorasi folder/berkas (Mode Read-Only)

    alt Hanya berupa pertanyaan atau tinjauan singkat
        P-->>U: Jawab langsung tanpa melibatkan Executor
    else Membutuhkan aksi (sunting berkas, coding, jalankan tes)
        P->>P: 3. Susun rencana konkret & syarat evaluasi ulang
        P->>E: 4. Hand-off: Serahkan langkah implementasi

        loop Eksekusi & Verifikasi
            E->>E: 5. Cari berkas, sunting isi, jalankan build/test
        end

        alt Semua langkah berhasil & terverifikasi
            E-->>P: 6a. Laporkan hasil & bukti verifikasi
            P->>P: 7. Tinjau kesesuaian dengan rencana awal
            P-->>U: 8. Sampaikan ringkasan hasil akhir
        else Muncul hambatan (gagal 2x / error tak terduga / desain rancu)
            E-->>P: 6b. Kembalikan kendali (Escalate) ke Planner
            P->>P: Perbaiki rencana (Re-planning)
            P->>E: Kirim rencana perbaikan ke Executor
        end
    end
```

Ada dua detail penting dari diagram di atas:

1. **Planner bekerja *read-only* terlebih dahulu**: Sebelum ada satu huruf pun yang diubah, Planner membaca struktur proyek atau dokumen untuk memahami konteks secara utuh.
2. **Jalur pintas untuk pertanyaan biasa**: Jika permintaan pengguna ternyata hanya berupa tanya jawab konsep atau tinjauan singkat tanpa pengubahan berkas, Planner langsung menjawab sendiri. Tidak ada waktu yang terbuang untuk menyerahkan tugas ke Executor.

---

## Mekanisme Evaluasi Ulang (*Re-planning*)

Keunggulan utama Orchestrator bukan hanya membagi kerja, melainkan tahu kapan harus **berhenti dan berpikir ulang**. Executor tidak dibiarkan mencoba-coba tanpa arah saat menemui jalan buntu.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TD
    E["Executor sedang bekerja"] --> C1{"Verifikasi / tes\ngagal 2x berturut-turut?"}
    C1 -- "YA" --> RP["Kembalikan kendali ke Planner\n(Automatic Re-planning)"]
    C1 -- "TIDAK" --> C2{"Hasil / antarmuka\nberperilaku tak terduga?"}
    C2 -- "YA" --> RP
    C2 -- "TIDAK" --> C3{"Ada keputusan desain\nyang belum jelas?"}
    C3 -- "YA" --> RP
    C3 -- "TIDAK" --> C4{"Tugas panjang / ada pesan\nbaru di tengah giliran?"}
    C4 -- "YA" --> PR["Progress Review:\nExecutor lapor ke Planner\n(lanjut / ubah rencana / akhiri)"]
    C4 -- "TIDAK" --> OK["Lanjut eksekusi\nhingga tuntas"]
    RP --> E
    PR --> E
```

Kendali akan otomatis kembali ke Planner apabila:
- **Verifikasi gagal dua kali berturut-turut**: Alih-alih menebak perbaikan ketiga secara acak, Executor meminta Planner meninjau akar masalahnya.
- **Perilaku sistem di luar dugaan**: Misalnya format data ternyata berbeda dari perkiraan awal atau muncul pesan galat baru.
- **Keputusan desain belum pasti**: Saat ada dua pilihan arsitektur yang berdampak luas, Planner mengambil alih keputusan.
- **Tugas berdurasi panjang atau ada pesan susulan**: Pada tugas panjang, atau ketika pengguna mengirim pesan tambahan di tengah proses (*mid-turn message*), Executor melapor ke Planner agar arah kerja tetap selaras.

---

## Studi Kasus Nyata: Langkah Pemakaian dan Contoh Prompt

Agar gambaran cara kerjanya benar-benar konkret, berikut dua contoh kasus nyata dari aktivitas sehari-hari—lengkap dengan langkah pemakaian di Antigravity serta contoh *prompt* yang langsung dapat ditiru.

### Kasus 1: Merapikan Folder Berkas yang Berantakan Secara Aman

**Situasi:** Sebuah folder `Downloads` berisi ratusan berkas campur aduk—PDF materi belajar, foto bukti pembayaran, arsip `.zip`, dan catatan teks. Tujuannya adalah mengelompokkan seluruh berkas ke dalam subfolder yang rapi tanpa risiko ada berkas yang terhapus atau tertimpa.

**Langkah Pemakaian:**
1. Buka folder `Downloads` di **Antigravity App** (atau masuk ke folder tersebut lewat terminal menggunakan **Antigravity CLI** dengan perintah `agy`).
2. Pada pemilih model di bawah kotak pesan, pilih **Orchestrator** (bawaan: *Planner* **Gemini Neon** + *Executor* **Gemini Helium**).
3. Masukkan *prompt* yang menjelaskan tujuan sekaligus batasan keamanannya:

```text
Periksa isi folder ini terlebih dahulu tanpa mengubah apa pun.
Setelah itu, buatkan skrip Python untuk mengelompokkan berkas ke subfolder
berdasarkan kategori (Dokumen, Gambar, Arsip, Lainnya) dan tahun berkas.
Wajib ada mode simulasi (dry-run) terlebih dahulu, dan jika ada nama berkas
yang sama, ubah namanya secara otomatis agar tidak saling menimpa.
Jalankan mode simulasi dulu dan laporkan hasilnya sebelum memindahkan berkas.
```

**Proses yang Terjadi di Balik Layar:**
- **Planner (Gemini Neon)** membaca daftar berkas dalam mode *read-only*, mengenali ekstensi apa saja yang ada di folder tersebut, lalu merancang aturan penamaan berkas kembar serta mewajibkan uji simulasi (*dry-run*).
- **Executor (Gemini Helium)** menulis skrip Python sesuai rancangan, menjalankan simulasi di terminal, memverifikasi bahwa tidak ada galat, lalu melaporkan ringkasan jumlah berkas yang siap dipindahkan kepada pengguna.

---

### Kasus 2: Membuat Aplikasi Web Pencatat Kegiatan (*To-Do List*)

**Situasi:** Seseorang ingin membuat halaman web sederhana untuk mencatat daftar kegiatan harian yang datanya tetap tersimpan meskipun peramban (*browser*) ditutup, lengkap dengan tombol tambah, tandai selesai, dan hapus.

**Langkah Pemakaian:**
1. Buat satu folder kosong (misalnya `catatan-harian`) dan buka folder tersebut di **Antigravity**.
2. Pastikan mode model aktif pada **Orchestrator**.
3. Kirim *prompt* berikut:

```text
Buatkan aplikasi web pencatat kegiatan sederhana yang terdiri dari tiga berkas
terpisah: index.html, style.css, dan app.js.
Fitur yang dibutuhkan:
1. Menambah kegiatan baru
2. Menandai kegiatan sebagai selesai (coret teks)
3. Menghapus kegiatan
4. Menyimpan daftar ke localStorage agar tidak hilang saat halaman dimuat ulang

Gunakan tampilan bersih dengan latar putih. Setelah semua berkas dibuat,
periksa keterkaitan antar-berkas dan uji logika tambah, centang, serta hapus
untuk memastikan tidak ada error.
```

**Proses yang Terjadi di Balik Layar:**
- **Planner (Gemini Neon)** menyusun arsitektur tiga berkas agar ID elemen HTML, kelas CSS, dan fungsi JavaScript saling cocok sejak awal, sekaligus menetapkan daftar pengujian yang harus dijalankan.
- **Executor (Gemini Helium)** membuat `index.html`, `style.css`, dan `app.js` dengan cepat, lalu menjalankan pengecekan. Apabila di tengah pengujian ditemukan bug yang gagal diperbaiki dua kali, kendali otomatis dikembalikan ke Planner untuk mengevaluasi ulang logika kodenya sebelum Executor menerapkan perbaikan akhir.

---

## Orchestrator vs. Subagents dan Swarm

Sebagian pengguna baru sering mengira Orchestrator sama dengan fitur *Subagents* atau *Swarm*. Keduanya berbeda cara kerja:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TB
    subgraph O["Orchestrator (1 Agen, 2 Peran Bergantian)"]
        direction LR
        P1["Planner"] --> E1["Executor"] --> P2["Planner Review"]
    end

    subgraph S["Subagents / Swarm (Banyak Agen Paralel)"]
        direction TB
        Lead["Agen Utama"] --> A1["Subagent 1\n(Bagian A)"]
        Lead --> A2["Subagent 2\n(Bagian B)"]
        Lead --> A3["Subagent 3\n(Pengujian)"]
    end

    style O fill:#ffffff,stroke:#94a3b8,color:#0f172a
    style S fill:#ffffff,stroke:#94a3b8,color:#0f172a
```

- **Orchestrator** tetap menjalankan **satu agen dalam satu percakapan**, di mana Planner dan Executor bekerja **bergantian secara berurutan** dalam satu giliran.
- **Subagents / Swarm** memunculkan **beberapa agen sekaligus** untuk mengerjakan bagian-bagian terpisah secara **paralel (bersamaan)**.

---

## Kapan Sebaiknya Memilih Orchestrator?

Pemilihan mode kerja dapat disesuaikan dengan jenis tugas yang dihadapi:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TD
    Start["Ada tugas baru untuk AI"] --> Q1{"Sekadar tanya jawab singkat\natau sunting teks 1 berkas?"}
    Q1 -- "YA" --> A1["Gunakan Gemini Hydrogen\natau Gemini Helium langsung"]
    Q1 -- "TIDAK" --> Q2{"Setiap langkah tengahnya\nbutuh penalaran super rumit\ntanpa turun ke model cepat?"}
    Q2 -- "YA" --> A2["Gunakan Gemini Neon (High/Extra)\natau Gemini Carbon langsung"]
    Q2 -- "TIDAK" --> Q3{"Melibatkan banyak berkas,\nbutuh rencana matang +\neksekusi cepat?"}
    Q3 -- "YA" --> A3["Gunakan ORCHESTRATOR\n(Rekomendasi Default)"]
    Q3 -- "TIDAK" --> A1
```

- **Orchestrator** cocok menjadi pilihan utama untuk pekerjaan proyek harian: menambah fitur baru, memperbaiki bug lintas berkas, merapikan proyek, atau membuat skrip otomasi.
- **Gemini Neon atau Gemini Carbon langsung** lebih tepat ketika setiap langkah pertengahan menuntut kedalaman penalaran penuh pada satu model, seperti merancang arsitektur sistem besar dari nol atau melacak bug konkurensi yang sangat tersembunyi.
- **Gemini Helium atau Gemini Hydrogen langsung** paling pas untuk tugas cepat yang arahnya sudah jelas tanpa fase perencanaan terpisah.

---

## Pengaturan dan Ketersediaan

Fitur Orchestrator tersedia pada paket **Google AI Pro** (berbayar atau masa coba pada perangkat premium tertentu), **Google AI Ultra**, **Gemini Team plans**, **Google Workspace pay-as-you-go**, serta **Gemini Enterprise** (termasuk Google Cloud project pay-as-you-go dan ADC). Pada akun **Free** atau **Google AI Plus**, pengguna langsung memakai **Gemini Helium** atau **Gemini Hydrogen**.

Untuk mengaturnya:
- **Antigravity App**: Pilih **Orchestrator** pada menu pemilih model di bawah kotak prompt. Arahkan kursor ke **Orchestrator** untuk mengganti Planner khusus percakapan tersebut, atau buka **Settings > Models** (*Models & Usage* pada `v2.42`) **> Orchestrator Settings** untuk mengatur Planner dan Executor bawaan.
- **Antigravity CLI (`agy`)**: Jalankan `/model` dan sorot baris **Orchestrator** untuk mengatur Planner, Executor, dan tingkat berpikirnya (*effort*), atau jalankan langsung dengan `agy --model gemini-pro-orchestrator`. Perintah `/effort` dan `--effort` tidak digunakan pada mode ini karena pengaturan tingkat berpikir sudah melekat pada masing-masing peran di dalam `/model`.
- **Antigravity Mobile**: Tersedia sebagai varian preset (**Orchestrator (Neon)** atau **Orchestrator (Carbon)**) pada sesi *Remote*, serta dapat disesuaikan pada sesi *Remote Control* yang terhubung ke desktop atau CLI.

> **Catatan menarik:** Jika Planner dan Executor diisi dengan model yang sama tetapi **tingkat berpikirnya berbeda** (misalnya `Gemini Neon High` dan `Gemini Neon Low`), proses *hand-off* tetap berjalan normal. Namun, jika model **dan** tingkat berpikir keduanya disetel sama persis (pada App `v2.36.0+` / CLI `v1.5.17+`), sistem langsung menjalankan model tersebut tanpa *hand-off*.

---

## Penutup

Orchestrator mengubah cara berinteraksi dengan AI dari sekadar "bertanya ke satu model" menjadi **kolaborasi terstruktur antara perencana dan pelaksana dalam satu giliran**. Dengan pembagian peran yang jelas, eksplorasi *read-only* sebelum bertindak, serta mekanisme *re-planning* otomatis saat menemui kendala, pekerjaan kompleks lintas berkas dapat selesai lebih cepat, rapi, dan tetap hemat kuota.
