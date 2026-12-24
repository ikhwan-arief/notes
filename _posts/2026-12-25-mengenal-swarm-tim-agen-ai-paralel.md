---
layout: post
title: "Mengenal Swarm: Cara Kerja Tim Agen AI Paralel di Google Antigravity"
description: "Mengulas tuntas fitur Swarm (/swarm) di Google Antigravity yang membagi tugas besar ke beberapa agen pekerja paralel di satu papan pesan bersama, lengkap dengan perbandingan mendalam terhadap Orchestrator, diagram, dan studi kasus nyata."
date: 2026-12-25 00:05:00 +0700
image: /assets/og-default.jpg
tags:
  - AI
  - Google Antigravity
  - Swarm
  - Multi-Agent
  - Productivity
---

*Orchestrator bekerja seperti satu asisten yang bergantian menjadi perencana dan pelaksana. Swarm berbeda: satu tugas besar dipecah ke beberapa agen sekaligus agar selesai bersamaan lewat satu papan koordinasi.*

---

Pada artikel sebelumnya tentang [Orchestrator](/notes/2026/12/24/mengenal-orchestrator-dua-model-ai-satu-giliran/), kita melihat cara menggabungkan dua model AI (Planner dan Executor) di dalam satu agen dan satu percakapan. Cara ini cocok untuk pekerjaan berurutan yang setiap langkahnya saling bergantung.

Namun, banyak pekerjaan yang sifatnya bukan rumit di satu titik, melainkan lebar dan terpecah ke banyak bagian. Contohnya memeriksa sepuluh modul proyek yang terpisah, menulis pengujian untuk beberapa berkas sekaligus, atau menelusuri satu masalah dari tiga sudut pandang berbeda. Jika semua itu dikerjakan satu per satu oleh satu agen, waktunya habis untuk mengantre dan riwayat obrolan cepat penuh oleh detail dari berbagai arah.

Untuk situasi seperti itu, Google Antigravity menyediakan perintah **`/swarm`**. Tulisan ini membahas cara kerja Swarm, peran anggotanya, papan pesan bersama, perbandingannya dengan Orchestrator, serta contoh pemakaian sehari-hari.

---

## Masalah yang Ingin Diselesaikan oleh Swarm

Saat satu agen mengerjakan tugas besar yang menyentuh banyak berkas atau banyak pertanyaan riset sekaligus, ada dua kendala yang sering muncul:

1. **Kerja menumpuk di antrean**: Bagian kedua harus menunggu bagian pertama selesai, padahal keduanya sebenarnya tidak saling bergantung.
2. **Percakapan cepat sesak (*context crowding*)**: Makin banyak berkas yang dibaca dalam satu obrolan, makin padat isi memorinya. Fokus agen pun lebih mudah melenceng ke detail dari bagian sebelumnya.

Swarm mengatasi keduanya dengan memecah tugas menjadi bagian-bagian yang tidak saling tumpang tindih. Setiap bagian diserahkan ke satu **pekerja (*worker*)** di percakapan baru yang masih kosong, lalu semuanya berkoordinasi di satu **papan pesan bersama (*shared message board*)**.

---

## Empat Peran Utama di Dalam Swarm

Begitu pengguna mengetik `/swarm <deskripsi tugas>`, percakapan utama langsung berubah menjadi pusat kendali tim. Ada empat peran yang bekerja di balik layar:

| Peran | Penamaan Umum | Tanggung Jawab Utama |
| :--- | :--- | :--- |
| **Coordinator** | Percakapan utama pengguna | Memberi nama *swarm*, memecah tugas agar tidak saling bertabrakan, membuat pekerja, membagikan *brief* publik, menilai laporan akhir, dan tetap siap merespons pengguna kapan saja. |
| **Workers** | `@parser`, `@docs`, `@ui`, atau grup bernomor seperti `@fix-1` s.d. `@fix-4` | Mengerjakan bagian masing-masing di percakapan terpisah dengan konteks baru yang bersih. |
| **Verifier** | `@verifier` *(biasanya 1 untuk setiap 2–4 pekerja)* | Memeriksa perubahan (*diff*), menjalankan pengujian nyata, lalu memberi tahu pekerja terkait jika ada masalah yang perlu diperbaiki sebelum hasil dikirim ke Coordinator. |
| **Monitor** | `@monitor` | Tidur tanpa memakan token selama tim masih bergerak. Ia baru bangun dan mengirim pesan jika semua anggota terdiam sebelum tugas beres, lalu memanggil anggota yang bisa melanjutkan pekerjaan. |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'clusterBkg': '#ffffff', 'clusterBorder': '#94a3b8', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TB
    U["Instruksi Pengguna (/swarm ...)"] --> CO["Coordinator\n(Percakapan Utama)"]
    CO -- "Brief publik & pembagian tugas" --> BOARD["Papan Pesan Bersama\n(Shared Message Board)"]

    BOARD <--> W1["Worker 1 (@bagian-a)\nKonteks Bersih"]
    BOARD <--> W2["Worker 2 (@bagian-b)\nKonteks Bersih"]
    BOARD <--> W3["Worker 3 (@bagian-c)\nKonteks Bersih"]

    BOARD <--> VF["@verifier\nTinjau Diff & Uji Hasil"]
    BOARD -. "Bangun hanya jika\nsmua anggota macet" .-> MN["@monitor\nPenjaga Kelancaran"]

    CO -- "Ringkasan hasil terverifikasi" --> R["Hasil Akhir untuk Pengguna"]

    style BOARD fill:#ffffff,stroke:#1b365d,stroke-width:2px,color:#0f172a
```

Coordinator sengaja tidak ikut menyunting kode atau berkas. Tugasnya membagi pekerjaan, memastikan tidak ada dua pekerja yang mengedit berkas yang sama, menilai laporan masuk, lalu merangkum hasilnya untuk pengguna. Karena tidak sibuk mengerjakan detail teknis sendiri, Coordinator tetap responsif saat pengguna bertanya atau mengubah arahan di tengah jalan.

---

## Cara Kerja Papan Pesan Bersama dan Status Anggota

Semua percakapan di dalam Swarm terjadi terbuka di satu papan pesan bersama (*board*). Pekerja tidak berkirim pesan pribadi di belakang layar. Penugasan, pertanyaan antar-pekerja, ringkasan perubahan, hingga hasil pengujian semuanya ditulis di papan memakai penyebutan **`@nama`**, **`@grup`**, atau **`@all`**.

Berikut alur kerja satu sesi `/swarm`:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'actorBkg': '#ffffff', 'actorBorder': '#64748b', 'actorTextColor': '#0f172a', 'actorLineColor': '#94a3b8', 'signalColor': '#334155', 'signalTextColor': '#0f172a', 'labelBoxBkgColor': '#ffffff', 'labelBoxBorderColor': '#94a3b8', 'labelTextColor': '#0f172a', 'loopTextColor': '#0f172a', 'noteBkgColor': '#ffffff', 'noteBorderColor': '#94a3b8'}}}%%
sequenceDiagram
    actor U as Pengguna
    participant C as Coordinator
    participant B as Shared Board
    participant W as Workers (@a, @b)
    participant V as @verifier

    U->>C: 1. Kirim perintah /swarm + deskripsi tugas
    C->>C: 2. Pecah tugas menjadi bagian independen
    C->>B: 3. Terbitkan brief publik untuk @a, @b, @verifier, @monitor
    B-->>W: 4. Bangunkan pekerja (konteks baru yang bersih)

    par Eksekusi Paralel
        W->>W: Kerjakan bagian masing-masing secara bersamaan
    end

    W->>B: 5. Laporkan ringkasan hasil & sebut @verifier
    B-->>V: 6. @verifier bangun saat disebut
    V->>V: 7. Tinjau perubahan & jalankan pengujian

    alt Ada temuan atau pengujian gagal
        V->>B: 8a. Sebut pekerja terkait (@a / @b) untuk perbaikan
        B-->>W: Pekerja bangun & perbaiki temuan
        W->>B: Lapor ulang ke @verifier
    else Semua pemeriksaan lulus
        V->>B: 8b. Laporkan verifikasi tuntas ke Coordinator
        B-->>C: Coordinator membaca laporan akhir
        C-->>U: 9. Sampaikan ringkasan hasil kepada pengguna
    end
```

### Tiga Status Anggota dan Efisiensi Token

Setiap anggota di dalam Swarm selalu berada dalam salah satu dari tiga status ini:

| Status | Arti dan Perilaku |
| :--- | :--- |
| **Active (*working*)** | Sedang menjalankan giliran kerja: berpikir, memakai alat, menyunting berkas, atau menunggu balasan model. |
| **Waiting** | Tidur di papan pesan tanpa memakai token sama sekali. Anggota otomatis bangun lagi begitu ada pesan baru yang menyebut namanya (`@nama`). |
| **Killed** | Sudah dikeluarkan permanen dari *swarm*. Anggota yang dihentikan tidak bisa dihidupkan lagi; jika butuh pengganti, Coordinator harus menambah pekerja baru. |

Kalau ada anggota yang kehabisan kuota di tengah jalan, ia tidak akan mengulang-ulang permintaan secara percuma. Sistem menampilkan galat kuota sekali, lalu menjeda anggota itu sampai ada pesan baru di papan, modelnya dipindahkan, atau kuotanya pulih.

### Pengaturan Model dan Isolasi Workspace

Secara bawaan, semua pekerja memakai model yang sama dengan percakapan utama. Jika ingin model berbeda, tuliskan saja langsung di *prompt*. Misalnya, minta `@verifier` memakai model lain supaya ada sudut pandang pembanding saat mengaudit hasil. Pekerja yang sedang berstatus *waiting* juga bisa dipindahkan ke model lain tanpa kehilangan riwayat percakapannya.

Untuk urusan berkas (*workspace*), para pekerja berbagi direktori kerja utama secara bawaan. Jika beberapa pekerja harus menyunting area yang berdekatan secara bersamaan, Coordinator bisa memberi salinan kerja (*working copy*) terpisah untuk tiap pekerja. Karena menghapus pekerja akan ikut menghapus salinan kerja pribadinya, Coordinator selalu memastikan perubahan sudah digabungkan (*landed*) lebih dulu sebelum pekerja diberhentikan.

---

## Perbandingan Mendalam: Orchestrator vs. Swarm

Meski sama-sama dipakai untuk tugas yang lebih rumit dari obrolan biasa, [Orchestrator](/notes/2026/12/24/mengenal-orchestrator-dua-model-ai-satu-giliran/) dan **Swarm** bekerja dengan cara yang berlainan. Perbedaan utamanya ada pada tabel berikut:

| Aspek | Orchestrator | Swarm (`/swarm`) |
| :--- | :--- | :--- |
| **Jumlah Agen** | 1 agen di dalam satu utas percakapan. | Banyak agen (Coordinator, beberapa Worker, Verifier, dan Monitor). |
| **Pola Kerja** | Bergantian secara berurutan: Planner merancang, Executor mengerjakan, lalu Planner meninjau. | Paralel (bersamaan): semua pekerja menggarap bagian terpisah di waktu yang sama. |
| **Komposisi Model** | Memadukan 2 model berbeda (Planner yang kuat dan Executor yang cepat). | Tiap pekerja adalah agen penuh dengan model percakapan (bisa dibedakan per pekerja bila diminta). |
| **Memori / Konteks** | Berbagi satu konteks percakapan yang sama. | Tiap pekerja mulai dengan konteks bersih tersendiri agar tetap fokus. |
| **Cara Komunikasi** | *Hand-off* internal dan *re-planning* otomatis jika gagal dua kali. | Papan pesan bersama memakai `@mention` yang bisa dipantau langsung oleh pengguna. |
| **Verifikasi** | Executor menguji hasil lalu Planner memeriksa kesesuaiannya. | Ada `@verifier` khusus yang meninjau *diff* dan menguji hasil semua pekerja. |
| **Risiko Sunting Berkas Sama** | Aman karena hanya satu eksekutor yang berjalan pada satu waktu. | Perlu pembagian berkas yang jelas atau salinan kerja terpisah agar tidak bertabrakan. |
| **Konsumsi Kuota** | Lebih hemat karena langkah rutin ditangani model cepat. | Lebih boros kuota karena tiap pekerja menjalankan percakapannya sendiri. |
| **Kapan Paling Tepat** | Perubahan saling terkait di beberapa berkas dalam satu alur kerja. | Pekerjaan lebar yang terbagi rapi ke berkas, paket, atau jalur riset yang berdiri sendiri. |

### Bagaimana dengan Pola Agen Lainnya?

Di luar Orchestrator dan Swarm, Google Antigravity juga punya **Single Thread** (satu agen, satu model), **`/boost`** (putaran uji dan perbaiki untuk satu masalah pelik seperti *race condition*), serta **`/run-workflow`** (skrip Python otomatis untuk pemeriksaan berulang dengan daftar periksa seragam). Diagram berikut membantu memilih pola yang pas sejak awal:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TD
    Start["Ada tugas baru untuk AI"] --> Q1{"Tugas kecil atau cukup\n1 berkas saja?"}
    Q1 -- "YA" --> A1["Single Thread\n(1 agen, 1 model)"]
    Q1 -- "TIDAK" --> Q2{"Saling terhubung erat\ndalam 1 alur berurutan?"}
    Q2 -- "YA" --> Q3{"Satu masalah sangat pelik\n(bug tersembunyi / algoritma)?"}
    Q3 -- "YA" --> A2["/boost\n(Pendalaman berulang pada 1 masalah)"]
    Q3 -- "TIDAK" --> A3["Orchestrator\n(Planner + Executor bergantian)"]
    Q2 -- "TIDAK" --> Q4{"Terpecah ke bagian terpisah\ndan pekerja perlu berkoordinasi?"}
    Q4 -- "YA" --> A4["/swarm\n(Tim pekerja paralel + papan bersama)"]
    Q4 -- "TIDAK" --> A5["/run-workflow\n(Skrip berulang dengan hasil seragam)"]
```

Patokan sederhananya begini: pakai **Orchestrator** saat satu alur butuh perencana dan pelaksana yang bergantian di satu tempat; pakai **`/swarm`** saat tugas bisa dipecah ke beberapa jalur paralel dan perlu diperiksa oleh verifikator terpisah.

---

## Studi Kasus Nyata: Langkah Pemakaian dan Contoh Prompt

Dua contoh berikut menunjukkan kapan Swarm terasa paling membantu, baik untuk merapikan catatan maupun membangun proyek web sederhana.

### Kasus 1: Mengaudit Banyak Catatan Belajar Sekaligus

**Situasi:** Sebuah folder catatan berisi puluhan berkas Markdown di tiga subfolder berbeda: `kuliah/`, `proyek/`, dan `referensi/`. Tujuannya mengecek tautan yang rusak, mencari catatan yang belum punya ringkasan, lalu menyusun daftar perbaikan prioritas tanpa mengubah berkas apa pun lebih dulu.

**Langkah Pemakaian:**
1. Buka folder catatan tersebut di **Antigravity App** atau **Antigravity CLI (`agy`)**.
2. Ketik `/swarm` lalu jelaskan pembagian tugas *read-only*:

```text
/swarm Lakukan audit read-only pada seluruh catatan Markdown di folder ini.
Tugaskan tiga pekerja terpisah untuk memeriksa masing-masing subfolder:
kuliah/, proyek/, dan referensi/. Catat tautan internal yang rusak serta
berkas yang belum memiliki ringkasan di bagian atas.
Setelah ketiganya selesai, gabungkan temuan di papan dan tugaskan @verifier
untuk mengecek ulang daftar temuan sebelum menyusun ringkasan prioritas.
```

3. Buka panel **Swarm** (klik **Open the Swarm UI** di App, atau jalankan `/swarm board` di CLI) untuk melihat laporan ketiga pekerja masuk bersamaan ke papan pesan.

Dengan cara ini, ketiga subfolder diperiksa berbarengan dalam konteks yang tetap ringan, alih-alih menjejalkan puluhan berkas ke dalam satu obrolan.

---

### Kasus 2: Membangun Situs Profil Tiga Halaman Secara Paralel

**Situasi:** Seseorang ingin membuat situs profil statis berisi tiga halaman terpisah: beranda (`index.html`), daftar proyek (`projects.html`), dan kontak (`contact.html`), lengkap dengan pengecekan tautan serta tampilannya.

**Langkah Pemakaian:**
1. Buat folder proyek kosong (misalnya `web-profil`) dan buka di Antigravity.
2. Kirim *prompt* berikut:

```text
/swarm Buatkan situs profil statis tiga halaman: index.html, projects.html,
dan contact.html dengan gaya bersih dan responsif.
Berikan satu pekerja untuk masing-masing halaman agar tidak ada dua pekerja
yang menyunting berkas yang sama. Sertakan @verifier untuk memeriksa
konsistensi navigasi antar-halaman, memastikan semua tautan aktif,
dan menguji tampilannya setelah seluruh pekerja selesai.
```

3. Selama tim bekerja, pengguna tetap bebas berbicara dengan Coordinator di obrolan utama. Jika di tengah jalan ingin mengganti palet warna, Coordinator tinggal meneruskan arahan baru itu ke papan pesan.

---

## Cara Memantau dan Mengarahkan Swarm

Aktivitas Swarm bisa diikuti dan diarahkan lewat desktop, terminal, maupun ponsel.

### 1. Di Antigravity App
Klik tautan **Open the Swarm UI** di balasan Coordinator (atau buka panel **Overview** → **Plugins** → **Swarm**). Di sisi kanan akan muncul tiga tab:
- **Board**: Aliran pesan antar-anggota lengkap dengan nomor pesan, pengirim, penerima, filter, pencarian, serta garis pemisah **New** untuk pesan yang belum terbaca.
- **Members**: Daftar Coordinator dan para pekerja dalam kelompok **Active**, **Standing by**, dan **Retired**. Klik nama pekerja jika ingin membuka obrolannya langsung dan menjawab pertanyaan spesifik.
- **Graph**: Peta jaringan yang memperlihatkan siapa menyebut siapa, lengkap dengan kontrol *replay* untuk memutar ulang alur koordinasi dari awal hingga kondisi *Live*.

### 2. Di Antigravity CLI (`agy`)
- **Baris Status Langsung**: Di bawah kotak *prompt*, tampil baris status *swarm* berisi jumlah pesan, pesan terbaru, dan status tiap pekerja yang sedang aktif.
- **Papan Layar Penuh**: Jalankan `/swarm board` atau tekan `Alt+S` untuk membuka papan tiga panel (**Roster**, **Posts**, dan **Message**). Navigasi memakai `j`/`k` atau tombol panah, `f` untuk mode *follow*, `p` untuk menyaring pesan per anggota, `o` untuk membuka obrolan pekerja, dan `q` untuk menutup papan.
- **Persetujuan Cepat & Pesan Langsung**: Ketik `/agents` untuk melihat daftar pekerja, tekan `Alt+J` untuk melompat ke pekerja yang menunggu izin alat, `Ctrl+K` untuk menyetujui permintaan langsung dari obrolan utama, atau awali pesan dengan `@nama_pekerja` untuk menegur satu pekerja saja.

### 3. Di Antigravity Mobile
Pada sesi *Cloud* atau *Remote Control* yang terhubung ke komputer, lembar **Swarm** bisa dibuka langsung dari pesan Coordinator untuk membaca papan pesan dan menengok percakapan tiap pekerja.

---

## Ketersediaan dan Catatan Kuota

Perintah **`/swarm`** saat ini berstatus *preview* dan tersedia di **semua paket (*all plans*)** pada Google Antigravity App, Antigravity CLI, Remote Agents, dan Antigravity Mobile (untuk akun bisnis dan *enterprise*, ketersediaannya mengikuti aturan administrator organisasi).

Ada satu hal praktis yang perlu dijaga: kuota. Karena tiap pekerja di dalam Swarm adalah agen tersendiri, konsumsi kuotanya berjalan lebih cepat dibanding satu percakapan tunggal atau mode Orchestrator. Beberapa kebiasaan ini membantu menghemat kuota:
- Batasi jumlah pekerja seperlunya saja (misalnya 2 sampai 4 pekerja untuk tugas harian).
- Pakai `/swarm` hanya saat tugas memang terpecah ke berkas atau jalur berbeda; jangan arahkan beberapa pekerja ke berkas yang sama.
- Beri tugas verifikasi yang konkret untuk `@verifier`, seperti skrip pengujian atau daftar periksa yang jelas, supaya pekerja tidak mengulang langkah tanpa tujuan.

---

## Penutup

Jika [Orchestrator](/notes/2026/12/24/mengenal-orchestrator-dua-model-ai-satu-giliran/) memadukan perencana dan pelaksana di dalam satu agen, maka **Swarm** membagi pekerjaan besar ke satu tim agen yang berjalan bersamaan. Konteks tiap pekerja tetap bersih, koordinasinya terbuka di satu papan pesan, dan ada `@verifier` serta `@monitor` yang menjaga hasil akhirnya tetap rapi.
