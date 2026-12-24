---
layout: post
title: "Panduan Pemilihan Model di Google Antigravity"
description: "Mengenal lima pilihan model di Google Antigravity—Gemini Neon, Carbon, Helium, Hydrogen, dan Orchestrator—lengkap dengan pohon keputusan, level berpikir (thinking level), dan skenario penggunaan sehari-hari."
date: 2026-12-25 00:20:00 +0700
image: /assets/og-default.jpg
tags:
  - AI
  - Google Antigravity
  - Gemini
  - Productivity
---
*Memilih model AI yang tepat bukan soal selalu memakai model terbesar, melainkan menyesuaikan kedalaman penalaran, kecepatan respons, dan efisiensi kuota dengan jenis pekerjaan yang sedang dihadapi.*

---

Pada **Google Antigravity**, tersedia **lima pilihan utama** di menu pemilih model: **Gemini Neon**, **Gemini Carbon**, **Gemini Helium**, **Gemini Hydrogen**, dan **Orchestrator**. Masing-masing memiliki karakter, kecepatan, serta tingkat penalaran (*thinking level*) yang berbeda.

Artikel ini merangkum cara memilih model yang paling sesuai melalui pohon keputusan sederhana, penjelasan tiap model, fungsi *thinking level*, hingga tabel acuan cepat untuk aktivitas sehari-hari.

---

## 1. Pohon Keputusan: Model Mana yang Sebaiknya Dipilih?

Sebelum memulai sebuah tugas, lima pertanyaan berurutan pada diagram berikut dapat membantu menentukan pilihan model yang paling tepat:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'secondaryColor': '#ffffff', 'tertiaryColor': '#ffffff', 'lineColor': '#475569', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart TD
    Q1["1. Tugas rutin, sangat cepat, berulang,\natau tidak butuh perencanaan rumit?"]
    Q2["2. Tugas coding atau eksekusi harian yang fokus,\nbutuh lebih tajam & efisien (termasuk subagent)?"]
    Q3["3. Tugas multi-berkas (fitur baru, bug fix, refactor)\nyang butuh perencanaan matang + eksekusi cepat?"]
    Q4["4. Setiap langkah tengahnya butuh penalaran sangat dalam\n& konsisten di satu model tanpa hand-off?"]
    Q5["5. Butuh ketelitian ekstrem / alternatif frontier\nuntuk desain sistem rumit atau migrasi besar?"]

    M1["GEMINI HYDROGEN\nLow / Medium / High / Extra\nPaling cepat, ringan, hemat kuota"]
    M2["GEMINI HELIUM (New)\nLow / Medium / High / Extra\nCepat + tajam untuk eksekusi & subagent"]
    M3["ORCHESTRATOR (New)\nPlanner: Neon/Carbon + Executor: Helium\nRekomendasi default kerja harian"]
    M4["GEMINI NEON (New)\nLow / Medium / High / Extra\nFlagship utama, penalaran terdalam"]
    M5["GEMINI CARBON\nLow / Medium / High\nFrontier stabil untuk tugas panjang & teliti"]

    Q1 -- "YA" --> M1
    Q1 -- "TIDAK" --> Q2
    Q2 -- "YA" --> M2
    Q2 -- "TIDAK" --> Q3
    Q3 -- "YA" --> M3
    Q3 -- "TIDAK" --> Q4
    Q4 -- "YA" --> M4
    Q4 -- "TIDAK" --> Q5
    Q5 -- "YA" --> M5
```

> **Aturan praktis jika masih ragu:**
>
> - **Pekerjaan proyek harian (banyak berkas/langkah):** Mulai dari **Orchestrator (`Gemini Neon High`)**.
> - **Tanya jawab cepat, ringkasan, atau sunting ringan:** Mulai dari **Gemini Helium** atau **Gemini Hydrogen**.
> - **Masalah sangat pelik yang butuh satu otak penuh dari awal sampai akhir:** Naik ke **Gemini Neon (`High` / `Extra`)** atau **Gemini Carbon (`High`)**.

---

## 2. Cara Kerja Orchestrator (2 Model dalam 1 Giliran)

Berbeda dengan pemilihan satu model tunggal, **Orchestrator** menggabungkan peran *Planner* dan *Executor* secara otomatis dalam satu giliran kerja (*turn*). Penjelasan lebih mendalam mengenai fitur ini tersedia pada tulisan [Mengenal Orchestrator: Cara Kerja Dua Model AI dalam Satu Giliran]({{ '/2026/12/24/mengenal-orchestrator-dua-model-ai-satu-giliran/' | relative_url }}).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'primaryColor': '#ffffff', 'primaryBorderColor': '#64748b', 'primaryTextColor': '#0f172a', 'actorBkg': '#ffffff', 'actorBorder': '#64748b', 'actorTextColor': '#0f172a', 'actorLineColor': '#94a3b8', 'signalColor': '#334155', 'signalTextColor': '#0f172a', 'labelBoxBkgColor': '#ffffff', 'labelBoxBorderColor': '#94a3b8', 'labelTextColor': '#0f172a', 'loopTextColor': '#0f172a', 'noteBkgColor': '#ffffff', 'noteBorderColor': '#94a3b8'}}}%%
sequenceDiagram
    actor U as Pengguna
    participant P as Planner (Gemini Neon / Carbon)
    participant E as Executor (Gemini Helium / Hydrogen)

    U->>P: Kirim instruksi tugas
    P->>P: Eksplorasi proyek (read-only) & susun rencana
    P->>E: Serahkan langkah implementasi sesuai rencana
    E->>E: Cari berkas, sunting isi, jalankan build & test

    alt Verifikasi berhasil
        E-->>P: Laporkan hasil & progres
        P-->>U: Ringkas hasil akhir yang sudah terverifikasi
    else Gagal 2x / ada keputusan desain belum jelas
        E-->>P: Kembalikan kendali untuk re-planning
        P->>P: Perbaiki rencana
        P->>E: Jalankan langkah perbaikan
    end
```

---

## 3. Penjelasan Lengkap Setiap Model

### 1. Gemini Neon (`New`) — *Flagship Reasoning Model Utama*

- **Thinking Level:** `Low`, `Medium`, `High` *(bawaan)*, dan `Extra` (`xhigh`).
- **Context Window:** Hingga **512K token**.
- **Karakteristik:** Model penalaran (*reasoning*) unggulan terbaru Google DeepMind di Antigravity. Paling kuat dalam memahami konteks luas, menyusun arsitektur, menganalisis dokumen atau kode kompleks, serta menjaga konsistensi logika lintas banyak langkah.
- **Kapan tepat dipakai:**
  - Merancang arsitektur sistem atau proyek besar dari nol.
  - Melacak bug yang sangat rumit (*race condition*, bug lintas modul, atau galat yang akar masalahnya tersembunyi).
  - Audit dan analisis mendalam atas dokumen panjang atau kebijakan yang menuntut ketelitian tinggi.
  - Pekerjaan yang **setiap langkah pertengahannya** membutuhkan penalaran tinggi sehingga tidak cocok didelegasikan ke model yang lebih kecil.
- **Kapan tidak perlu dipakai:** Untuk sunting teks kecil, mengganti nama berkas, atau membuat skrip sederhana—lebih boros kuota dan lebih lambat dibandingkan Helium atau Hydrogen.

---

### 2. Gemini Carbon — *Frontier Model Stabil untuk Tugas Panjang & Teliti*

- **Thinking Level:** `Low`, `Medium` *(bawaan)*, dan `High`.
- **Karakteristik:** Model *frontier* kelas berat yang sangat kuat untuk alur kerja multi-langkah yang panjang dan menuntut ketelitian tinggi. Cenderung lebih lambat dibandingkan Helium atau Hydrogen, tetapi sangat solid ketika kesalahan di tengah jalan dapat memakan banyak waktu perbaikan.
- **Kapan tepat dipakai:**
  - Migrasi besar lintas repositori atau perubahan struktural yang berisiko tinggi.
  - Sebagai pembanding atau alternatif ketika membutuhkan "pendapat kedua" dari model *frontier* selain Neon pada keputusan arsitektur atau logika yang krusial.
  - Dapat dipilih sebagai **Planner** di dalam **Orchestrator** apabila gaya perencanaannya lebih sesuai dengan kebutuhan proyek.
- **Kapan tidak perlu dipakai:** Tugas cepat sehari-hari atau iterasi antarmuka/teks yang membutuhkan respons instan.

---

### 3. Gemini Helium (`New`) — *Eksekutor Cepat & Efisien Generasi Baru*

- **Thinking Level:** `Low`, `Medium`, `High` *(bawaan)*, dan `Extra` (`xhigh`).
- **Context Window:** Hingga **512K token**.
- **Karakteristik:** Model cepat berefisiensi tinggi dari Google yang dirancang khusus untuk **eksekusi terfokus**, alur kerja pemrograman berfrekuensi tinggi, dan tugas **subagent paralel**. Helium juga menjadi **Executor bawaan** di dalam *Orchestrator*.
- **Kapan tepat dipakai:**
  - Pemrograman harian yang spesifik dan sudah jelas tujuannya (menulis *unit test*, *refactoring* ringan, membuat kerangka awal, atau memperbaiki bug kecil).
  - Menjalankan banyak tugas paralel (*subagent* maupun tim agen di mode [Swarm]({{ '/2026/12/25/mengenal-swarm-tim-agen-ai-paralel/' | relative_url }})) atau pemrosesan banyak berkas dengan pola yang sudah jelas.
  - Memperbarui dokumentasi, merapikan HTML/CSS, atau membuat skrip utilitas cepat.
  - Saat membutuhkan kecepatan tinggi namun tetap menginginkan kualitas penalaran lebih tajam dibanding Hydrogen (dengan opsi `Extra` bila sesekali perlu berpikir lebih dalam).
- **Kapan tidak perlu dipakai:** Ketika desain atau solusinya belum jelas dan masih membutuhkan perencanaan strategis terlebih dahulu.

---

### 4. Gemini Hydrogen — *Model Ringan, Paling Cepat & Hemat Kuota*

- **Thinking Level:** `Low`, `Medium` *(bawaan)*, `High`, dan `Extra` (`xhigh`).
- **Karakteristik:** Model paling ringan dan ekonomis di jajaran Gemini 4. Sangat responsif dan hemat kuota, cocok untuk pekerjaan berulang atau tugas sederhana yang tidak memerlukan fase perencanaan terpisah.
- **Kapan tepat dipakai:**
  - Pertanyaan cepat, ringkasan teks pendek, terjemahan, atau format ulang data sederhana (CSV, JSON, Markdown, HTML).
  - Pemeliharaan ringan: pembaruan dependensi sederhana, pembersihan duplikasi kode, pembuatan kerangka dasar, atau memindahkan dan merapikan berkas.
  - Eksplorasi awal atau *brainstorming* cepat sebelum memutuskan apakah perlu beralih ke Helium atau Neon.
  - Menjaga kuota tetap awet ketika pekerjaan tidak menuntut penalaran berat.
- **Kapan tidak perlu dipakai:** Tugas multi-berkas yang rumit, analisis mendalam, atau keputusan arsitektur penting.

---

### 5. Orchestrator (`New`, bawaan: `Gemini Neon High` + `Gemini Helium`) — *Mode Kerja Harian Terbaik*

- **Pengaturan:** Bawaan *Planner* dan *Executor* dapat diatur di **Settings > Models** (*Models & Usage*) **> Orchestrator Settings**, atau diubah sementara per percakapan dengan mengarahkan kursor ke **Orchestrator** di pemilih model.
- **Kapan tepat dipakai (Rekomendasi Default):**
  - Sebagian besar pekerjaan pengembangan dan operasional sehari-hari: menambah fitur baru, memperbaiki bug lintas beberapa berkas, *refactoring* menengah–besar, maupun otomasi alur kerja.
  - Saat menginginkan **kualitas rencana setingkat Neon/Carbon**, tetapi **kecepatan eksekusi dan efisiensi kuota setingkat Helium**.
- **Kapan tidak perlu dipakai:**
  - Untuk obrolan singkat atau pertanyaan satu langkah (lebih cepat langsung memakai Hydrogen, Helium, atau Neon `Low`).
  - Saat menginginkan satu model *frontier* menangani setiap detail tanpa perpindahan peran (*hand-off*)—pilih langsung **Gemini Neon** atau **Gemini Carbon**.

---

## 4. Panduan Memilih *Thinking Level* (`Low`, `Medium`, `High`, `Extra`)

| Thinking Level                                               | Kapan Dipakai                                                                                                                                                                 |
| :----------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Low`**                                            | Respons paling cepat dan paling hemat kuota. Cocok untuk sunting langsung, tanya jawab singkat, atau tugas dengan instruksi yang sudah sangat spesifik.                       |
| **`Medium`**                                         | Keseimbangan terbaik antara kecepatan dan ketelitian untuk tugas harian normal.                                                                                               |
| **`High`**                                           | Untuk tugas kompleks, analisis multi-langkah, *debugging*, atau saat akurasi jauh lebih penting daripada kecepatan.                                                         |
| **`Extra` (`xhigh`)** *(Neon, Helium, Hydrogen)* | Hanya untuk masalah tersulit yang membutuhkan kedalaman penalaran maksimal (arsitektur rumit, pembuktian logika/algoritma, atau bug yang gagal dipecahkan di level `High`). |

---

## 5. Tabel Ringkas: Keperluan → Rekomendasi Model

| Keperluan                                                                        | Rekomendasi Model                          | Thinking Level        |
| :------------------------------------------------------------------------------- | :----------------------------------------- | :-------------------- |
| Tanya jawab cepat, format teks/HTML, perintah berkas sederhana                   | **Gemini Hydrogen**                  | `Low` / `Medium`  |
| Sunting kode terarah, tulis *unit test*, skrip cepat, perbarui dokumentasi     | **Gemini Helium**                    | `Medium` / `High` |
| Pekerjaan proyek harian multi-berkas (fitur, *bug fix*, *refactor*, otomasi) | **Orchestrator** *(Neon + Helium)* | Bawaan (`High`)     |
| Desain arsitektur dari nol, audit dokumen panjang, analisis kompleks             | **Gemini Neon**                      | `High` / `Extra`  |
| Migrasi besar berisiko tinggi / pembanding *frontier* kedua                    | **Gemini Carbon**                    | `High`              |

---

## Bacaan Terkait

- [Mengenal Orchestrator: Cara Kerja Dua Model AI dalam Satu Giliran]({{ '/2026/12/24/mengenal-orchestrator-dua-model-ai-satu-giliran/' | relative_url }}) — ulasan mendalam mengenai pembagian peran *Planner* dan *Executor* dalam satu giliran kerja.
- [Mengenal Swarm: Cara Kerja Tim Agen AI Paralel di Google Antigravity]({{ '/2026/12/25/mengenal-swarm-tim-agen-ai-paralel/' | relative_url }}) — panduan memecah tugas besar ke beberapa agen pekerja paralel lewat perintah `/swarm` dan papan pesan bersama.
