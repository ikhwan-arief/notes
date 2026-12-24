---
layout: post
title: "Membuat Custom Plugin ChatGPT"
description: "Langkah demi langkah merancang, membangun, menguji, dan memublikasikan custom plugin ChatGPT—mulai dari Plugin Creator tanpa kode hingga pengembangan manual dengan SKILL.md, Python script, dan MCP server."
date: 2026-12-25 00:50:00 +0700
image: /assets/images/custom-plugin-chatgpt/01_arsitektur_plugin.png
tags:
  - AI
  - ChatGPT
  - Plugin
  - MCP
  - Productivity
---

Panduan ini dapat digunakan oleh siapa saja yang ingin mengembangkan plugin untuk pekerjaan pribadi, kegiatan pengajaran, analisis data, atau kebutuhan organisasi. Pembahasan dimulai dari cara membuat plugin langsung melalui ChatGPT tanpa pemrograman, kemudian dilanjutkan dengan penyusunan skill, penggunaan kode program, koneksi ke sistem eksternal, pengujian, dan publikasi.

Contoh yang digunakan adalah Production Analytics Assistant, sebuah plugin untuk membantu analisis kinerja produksi pada industri manufaktur. Data produksi dan status mesin dalam contoh merupakan data simulasi.

Informasi terkait fasilitas ChatGPT mengacu pada dokumentasi resmi yang diperiksa pada 25 Desember 2026. Nama menu dan ketersediaan fasilitas dapat berbeda menurut akun dan pengaturan workspace.

## Mengenal plugin ChatGPT

Plugin merupakan paket kemampuan yang dapat dipasang pada ChatGPT untuk menangani pekerjaan tertentu. Misalnya, seorang manajer produksi menerima data dari beberapa mesin setiap minggu. Ia memerlukan cara yang konsisten untuk memeriksa data, menghitung indikator kinerja, membandingkannya dengan target, dan menyiapkan laporan. Prosedur tersebut dapat disusun menjadi plugin sehingga tidak perlu dijelaskan ulang setiap kali analisis dilakukan.

Plugin dapat berisi skill, koneksi ke aplikasi eksternal melalui Model Context Protocol (MCP), atau gabungan keduanya. Jika pengguna memerlukan antarmuka tersendiri, pengembang dapat menyediakan UI yang terhubung ke MCP server. Beberapa komponen lain, seperti extensions dan hooks, bergantung pada kemampuan lingkungan eksekusi.

![Arsitektur konseptual plugin ChatGPT]({{ '/assets/images/custom-plugin-chatgpt/01_arsitektur_plugin.png' | relative_url }})

*Gambar 1. Hubungan antara ChatGPT, skill, MCP tools, dan antarmuka aplikasi.*

Berikut komponen yang dapat digunakan ketika merancang plugin.

| Komponen | Kegunaan | Contoh |
|---|---|---|
| Plugin manifest | Menyimpan identitas dan konfigurasi plugin | Nama, versi, dan deskripsi |
| Skill | Menentukan instruksi dan prosedur kerja | Prosedur analisis statistik |
| References | Menyimpan bahan rujukan | Pedoman, SOP, dan buku referensi |
| Templates | Menyeragamkan keluaran | Format laporan produksi |
| Scripts | Menjalankan komputasi | Validasi dataset |
| MCP server | Menyediakan fungsi serta koneksi ke sistem eksternal | Akses database persediaan |
| MCP Apps UI | Menyediakan antarmuka interaktif | Dashboard produksi |
| Extensions | Mengintegrasikan plugin dengan fasilitas ChatGPT | Penanganan file dan navigasi |

Pengembang tidak harus menggunakan semua komponen tersebut. Sebuah plugin yang bertugas menyusun materi kuliah, misalnya, mungkin hanya memerlukan skill dan dokumen rujukan. Plugin yang membaca persediaan dari database perusahaan membutuhkan koneksi ke sistem informasi. Pertimbangkan kebutuhan pengguna sebelum memilih arsitektur.

| Jenis plugin | Kebutuhan pemrograman | Contoh |
|---|---|---|
| Skills-only | Tidak wajib | Asisten penyusunan materi kuliah |
| Multi-skill | Tidak wajib | Asisten metodologi penelitian |
| Skill dan aplikasi | Tidak wajib jika aplikasi yang diperlukan sudah tersedia | Asisten pengelolaan dokumen |
| MCP-based | Diperlukan jika membuat server sendiri | Sistem informasi persediaan |
| MCP dengan UI | Umumnya diperlukan | Dashboard kinerja manufaktur |
| Hybrid | Sesuai kebutuhan | Sistem pendukung keputusan |

Rujukan: [Build plugins](https://learn.chatgpt.com/docs/build-plugins) dan [Plugin architecture](https://developers.openai.com/plugins/concepts/plugins).

## Menyiapkan rancangan plugin

Sebelum menggunakan Plugin Creator atau membuka VS Code, tentukan pekerjaan yang akan dilaksanakan. Nama plugin dapat dipilih setelah tujuan dan batas pekerjaannya cukup jelas.

Spesifikasi berikut dapat digunakan sebagai lembar perencanaan.

| Aspek | Pertanyaan yang perlu dijawab |
|---|---|
| Identitas | Apa nama plugin? |
| Tujuan | Masalah apa yang ingin diselesaikan? |
| Pengguna | Siapa yang akan menggunakan plugin? |
| Ruang lingkup | Pekerjaan apa yang boleh dan tidak boleh dilakukan? |
| Input | Data atau dokumen apa yang diperlukan? |
| Proses | Bagaimana urutan pengerjaannya? |
| Pengetahuan | Referensi apa yang menjadi dasar pekerjaan? |
| Tools | Apakah perlu menjalankan program atau mengakses sistem lain? |
| Output | Apa bentuk hasil yang harus disampaikan? |
| Validasi | Bagaimana pengguna memeriksa kebenaran hasil? |
| Keamanan | Bagaimana akses dan kerahasiaan data dikendalikan? |
| Distribusi | Apakah plugin digunakan sendiri, oleh tim, atau oleh masyarakat umum? |

Production Analytics Assistant, sebagai contoh, dirancang untuk manajer produksi, supervisor, industrial engineer, dan analis data. Masukannya berupa file CSV atau Excel, target produksi, serta keterangan proses produksi. Hasil yang diharapkan adalah laporan yang memuat kondisi data, hasil perhitungan KPI, penyimpangan terhadap target, dan usulan tindakan.

Dalam konteks manufaktur, rekomendasi tidak boleh disamakan dengan penyebab masalah yang sudah terbukti. Rendahnya produktivitas pada suatu periode dapat berhubungan dengan waktu henti mesin, kualitas bahan baku, atau faktor lainnya. Plugin harus menunjukkan bukti yang tersedia sebelum memberikan interpretasi.

## Membuat plugin langsung dari ChatGPT

### Menggunakan Plugin Creator

Pembuatan plugin tanpa pemrograman dapat dimulai dari sebuah percakapan. Buka [ChatGPT](https://chatgpt.com), masuk ke menu Plugins, lalu cari Plugin Creator. Instal jika belum tersedia. Pada percakapan baru, ketik `@Plugin Creator` dan pilih plugin tersebut.

Fasilitas untuk membuat dan menyunting plugin bergantung pada izin akun dan workspace. Jika Plugin Creator tidak muncul, periksa apakah fasilitas tersebut dapat digunakan pada akun yang bersangkutan.

### Menyampaikan kebutuhan kepada Plugin Creator

Instruksi awal perlu cukup spesifik agar Plugin Creator memahami pekerjaan yang akan dikemas sebagai plugin. Contoh berikut dapat langsung disalin dan disesuaikan.

> Buat custom plugin ChatGPT bernama Production Analytics Assistant untuk membantu manajer produksi, supervisor, industrial engineer, dan analis data mengevaluasi kinerja operasional manufaktur.
>
> Pengguna akan memberikan file CSV atau Excel, target produksi, dan informasi proses produksi. Periksa kualitas data sebelum menghitung KPI. Identifikasi penyimpangan kinerja, buat visualisasi yang sesuai, kemudian susun rekomendasi perbaikan berdasarkan bukti.
>
> Kelompokkan pekerjaan ke dalam empat skill: Data Quality Assessment, Production KPI Analysis, Root Cause Analysis, dan Production Reporting.
>
> Jangan mengarang data yang tidak tersedia. Periksa rumus, satuan, dan denominator setiap perhitungan. Bedakan hasil pengamatan, hipotesis penyebab, dan rekomendasi. Jangan menyimpulkan hubungan sebab akibat tanpa bukti. File sumber tidak boleh diubah tanpa izin pengguna.
>
> Laporan harus memuat ringkasan eksekutif, tabel KPI, visualisasi, temuan, rekomendasi, dan keterbatasan analisis.
>
> Siapkan manifest, seluruh file SKILL.md, referensi metodologi, template laporan, dan skenario pengujian. Simpan sebagai plugin pribadi versi 0.1.0.

Sertakan dokumen pendukung jika pekerjaan memerlukan aturan perusahaan tertentu. Misalnya, unggah SOP produksi sebagai pedoman prosedur, dokumen definisi KPI sebagai dasar perhitungan, serta satu laporan lama sebagai contoh format keluaran. Dataset contoh dapat digunakan untuk pengujian.

Jelaskan kegunaan setiap file agar Plugin Creator tidak menganggap semua dokumen memiliki fungsi yang sama. Periksa nama, deskripsi, instruksi, dan bahan rujukan yang disiapkan. Jika sudah sesuai, selesaikan penyimpanan dan buka plugin dari bagian plugin pribadi atau Created by me, apabila tersedia.

Rujukan: [Build plugins](https://learn.chatgpt.com/docs/build-plugins).

## Mengembangkan plugin secara manual di VS Code

Pendekatan manual sesuai untuk pengembang yang ingin memelihara instruksi dalam repositori, mengelola perubahan versi, menguji script, atau menghubungkan plugin dengan sistem informasi.

### Struktur direktori

Buat direktori produksi dengan struktur seperti berikut. File icon.png merupakan aset opsional; tambahkan referensi ke manifest jika aset tersebut akan digunakan.

```text
production-analytics/
├── plugin.json
├── assets/
│   └── icon.png
└── skills/
    ├── data-quality/
    │   ├── SKILL.md
    │   └── references/
    │       └── validation-rules.md
    ├── production-kpi/
    │   ├── SKILL.md
    │   ├── references/
    │   │   └── kpi-formulas.md
    │   └── scripts/
    │       └── calculate_kpi.py
    ├── root-cause-analysis/
    │   └── SKILL.md
    └── production-reporting/
        ├── SKILL.md
        └── templates/
            └── report-template.md
```

Format plugin portabel menggunakan file plugin.json pada direktori utama. Format .codex-plugin/plugin.json masih dapat digunakan sebagai format kompatibilitas pada lingkungan tertentu.

### Manifest plugin

File plugin.json memuat identitas paket dan informasi yang digunakan ketika plugin ditampilkan. Berikut contohnya.

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "production-analytics",
  "version": "0.1.0",
  "description": "Analyze manufacturing production performance.",
  "extensions": {
    "com.openai": {
      "interface": {
        "displayName": "Production Analytics Assistant",
        "shortDescription": "Production data analysis",
        "longDescription": "Validate production data, calculate KPIs, identify performance gaps and prepare analytical reports.",
        "developerName": "Your Name",
        "category": "Productivity",
        "defaultPrompt": [
          "Analyze my production dataset.",
          "Calculate production KPIs.",
          "Prepare a production performance report."
        ]
      }
    }
  }
}
```

Ganti Your Name dengan nama pengembang sebenarnya. Gunakan nama teknis plugin yang konsisten ketika memperbarui paket. Perubahan kemampuan direkam dengan menaikkan nomor versi.

| Parameter | Keterangan |
|---|---|
| $schema | Standar struktur manifest |
| name | Identitas teknis plugin |
| version | Versi paket |
| description | Deskripsi fungsi |
| displayName | Nama yang ditampilkan kepada pengguna |
| shortDescription | Deskripsi singkat, maksimal 30 karakter |
| longDescription | Uraian kemampuan plugin |
| developerName | Identitas pengembang |
| category | Kategori plugin |
| defaultPrompt | Contoh perintah yang dapat digunakan |

Rujukan: [Package your plugin](https://developers.openai.com/plugins/build/plugins).

## Menulis skill

Skill merupakan petunjuk kerja yang dibaca model ketika suatu tugas relevan. Isinya dapat meliputi tujuan, prasyarat, urutan kerja, aturan pengambilan keputusan, format keluaran, serta cara memeriksa hasil. Bahan rujukan dan script dapat diletakkan dalam direktori skill yang sama.

![Susunan sebuah skill]({{ '/assets/images/custom-plugin-chatgpt/02_anatomi_skill.png' | relative_url }})

*Gambar 2. Komponen instruksi yang dapat dimuat dalam SKILL.md.*

### Contoh SKILL.md

File skills/production-kpi/SKILL.md dapat disusun sebagai berikut. Bahasa Inggris pada contoh dipertahankan agar nama variabel dan istilah teknis tetap konsisten.

```markdown
---
name: production-kpi
description: >
  Use when the user needs to calculate, interpret,
  or evaluate manufacturing production KPIs.
---

# Production KPI Analysis

## Objective

Evaluate production performance using valid and
reproducible operational metrics.

## Required inputs

- Planned production time
- Actual operating time
- Ideal cycle time
- Total production quantity
- Good production quantity

## Workflow

1. Inspect the input dataset.
2. Identify missing values and inconsistent units.
3. Validate the required variables.
4. Read references/kpi-formulas.md.
5. Calculate applicable production KPIs.
6. Compare results with user-provided targets.
7. Identify performance gaps.
8. Generate appropriate visualizations.
9. Develop evidence-based recommendations.

## Decision rules

- Never fabricate missing production values.
- Do not calculate metrics with zero denominators.
- Do not mix incompatible measurement units.
- Investigate values outside expected ranges.
- Distinguish observations from causal hypotheses.
- Do not apply universal targets without justification.

## Output

1. Executive summary
2. Data quality assessment
3. KPI calculation table
4. Performance visualization
5. Main findings
6. Recommendations
7. Limitations

## Quality control

Before delivering the result:

- Recheck all formulas.
- Verify denominators and units.
- Validate numerical consistency.
- Identify assumptions explicitly.
```

Bagian name dan description pada awal file disebut YAML frontmatter. Nama mengidentifikasi skill, sedangkan deskripsi membantu model menentukan kapan skill perlu digunakan. Deskripsi yang terlalu luas, seperti contoh di bawah, tidak membedakannya dari banyak pekerjaan analisis data lainnya.

```yaml
description: Analyze data.
```

Jika tugasnya memeriksa data manufaktur, deskripsi yang lebih tepat adalah:

```yaml
description: >
  Use when the user needs to validate manufacturing
  datasets, detect missing operational values,
  identify duplicate records, or verify data types
  before calculating production KPIs.
```

Rujukan: [Skills](https://developers.openai.com/plugins/concepts/skills).

### Memisahkan pengetahuan dari prosedur kerja

Tidak semua definisi dan rumus perlu dimuat langsung dalam SKILL.md. Simpan penjelasan yang panjang dalam file rujukan agar mudah diperbarui ketika suatu definisi atau metode berubah.

Berikut contoh file skills/production-kpi/references/kpi-formulas.md.

```markdown
# Production KPI Formulas

## Availability

Operating time / Planned production time

## Performance

(Ideal cycle time × Total count) / Operating time

## Quality

Good count / Total count

## Overall Equipment Effectiveness

Availability × Performance × Quality

## Validation rules

- Planned production time must be positive.
- Operating time must not exceed planned time.
- Ideal cycle time must be positive.
- Good count must not exceed total count.
- Time measurements must use consistent units.
- Investigate Performance greater than 100%.
```

Penggunaan rumus tersebut dapat diperlihatkan melalui data simulasi berikut.

| Variabel | Nilai |
|---|---:|
| Waktu produksi terencana | 480 menit |
| Waktu operasi aktual | 420 menit |
| Waktu siklus ideal | 0,5 menit/unit |
| Total produksi | 800 unit |
| Produk baik | 760 unit |

Availability dihitung dari 420 dibagi 480, yaitu 87,50%. Performance diperoleh dari hasil kali 0,5 dan 800, kemudian dibagi 420, yaitu 95,24%. Quality bernilai 95,00%, berdasarkan 760 produk baik dari total 800 unit. Hasil perkalian ketiga rasio tersebut menghasilkan OEE sebesar 79,17%.

![Contoh visualisasi OEE]({{ '/assets/images/custom-plugin-chatgpt/03_oee.png' | relative_url }})

*Gambar 3. Visualisasi OEE berdasarkan data simulasi.*

Nilai tersebut belum menunjukkan apakah kinerja produksi memenuhi target. Sebelum membuat kesimpulan, plugin perlu meminta target yang berlaku pada perusahaan dan mengetahui konteks proses produksi. Bila Performance melebihi 100%, periksa waktu siklus ideal, definisi variabel, serta kesesuaian satuan sebelum menafsirkan hasil.

### Mengatur beberapa skill dalam satu plugin

Empat skill dapat digunakan secara berurutan untuk menganalisis satu dataset. Pemeriksaan kualitas data mendahului perhitungan KPI karena kesalahan atau kekurangan data dapat menghasilkan indikator yang menyesatkan. Setelah penyimpangan ditemukan, analisis penyebab membantu pengguna menyusun hipotesis yang perlu diuji. Laporan ditulis setelah temuan diperiksa.

![Alur kerja empat skill]({{ '/assets/images/custom-plugin-chatgpt/04_orkestrasi.png' | relative_url }})

*Gambar 4. Urutan kerja Production Analytics Assistant.*

Contoh instruksi yang mengatur hubungan antarskill adalah sebagai berikut.

```markdown
## Workflow orchestration

For a complete production analysis:

1. Apply the data-quality skill.
2. Continue to production-kpi only if critical
   input variables are valid.
3. Apply root-cause-analysis to identified
   performance gaps.
4. Apply production-reporting to consolidate
   validated findings.

If critical data is missing, stop the dependent
calculation and explain the missing requirements.

Do not present an unverified hypothesis as a
confirmed root cause.
```

Instruksi tersebut mengarahkan model, tetapi tidak menjamin urutan eksekusi yang deterministik. Untuk pekerjaan yang menuntut pengendalian alur secara ketat, terapkan kondisi dan validasi dalam kode program atau MCP server.

## Menggunakan script untuk komputasi

Perhitungan yang berulang, seperti OEE, lebih mudah diuji jika rumusnya dituangkan ke dalam fungsi program. Kode terpisah memungkinkan pengujian unit dan pemeriksaan hasil tanpa harus mengubah instruksi interpretasi pada skill.

Contoh file skills/production-kpi/scripts/calculate_kpi.py:

```python
from math import isfinite


def calculate_oee(planned, operating, cycle, total, good):
    values = [planned, operating, cycle, total, good]

    if not all(isfinite(x) for x in values):
        raise ValueError("Non-finite input")

    if not 0 < operating <= planned:
        raise ValueError("Invalid production time")

    if cycle <= 0 or total <= 0:
        raise ValueError("Invalid cycle time or count")

    if not 0 <= good <= total:
        raise ValueError("Invalid good count")

    if total != int(total) or good != int(good):
        raise ValueError("Counts must be integers")

    availability = operating / planned
    performance = cycle * total / operating
    quality = good / total

    return {
        "availability": availability,
        "performance": performance,
        "quality": quality,
        "oee": availability * performance * quality,
        "warnings": (
            ["Performance exceeds 100%"]
            if performance > 1 else []
        )
    }
```

Fungsi ini mengembalikan rasio dalam bentuk desimal, sehingga hasil perlu dikalikan dengan 100 ketika ditampilkan sebagai persentase. Jika masukan tidak valid, program menghentikan perhitungan dan mengembalikan pesan kesalahan. Kemampuan plugin menjalankan script bergantung pada lingkungan eksekusi serta izin yang tersedia.

## Menghubungkan plugin dengan sistem eksternal melalui MCP

Model Context Protocol (MCP) memungkinkan model menggunakan fungsi dan data yang disediakan oleh server lain. Untuk Production Analytics Assistant, server dapat menyediakan pembacaan data PostgreSQL, ERP, MES, persediaan, atau sensor produksi. Fungsi komputasi yang biasanya dijalankan oleh script lokal juga dapat disediakan melalui MCP.

![Arsitektur integrasi MCP]({{ '/assets/images/custom-plugin-chatgpt/05_integrasi_mcp.png' | relative_url }})

*Gambar 5. Contoh integrasi ChatGPT dengan database, ERP/MES, dan layanan analisis melalui MCP.*

### Menyiapkan lingkungan pengembangan Python

Buat direktori baru dan lingkungan virtual dari terminal VS Code pada macOS atau Linux.

```bash
mkdir production-mcp
cd production-mcp
python3 -m venv .venv
source .venv/bin/activate
pip install "mcp>=1.9,<2"
```

Contoh menggunakan Python MCP SDK 1.x. Versi 2.x memiliki antarmuka server berbeda, sehingga program perlu mengikuti dokumentasi versi yang dipasang. Lihat [panduan migrasi MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/migration.md).

### Membuat MCP server

Buat file server.py yang menyediakan fungsi pembacaan status mesin. Untuk latihan, data didefinisikan di dalam program, bukan diambil dari mesin sesungguhnya.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP(
    "Production Analytics",
    stateless_http=True,
    json_response=True
)


@mcp.tool(
    annotations={
        "readOnlyHint": True,
        "openWorldHint": False
    }
)
def get_machine_status(machine_id: str) -> dict:
    """Retrieve simulated production machine status."""

    machines = {
        "M001": {"status": "running", "output": 450},
        "M002": {"status": "stopped", "output": 210},
        "M003": {"status": "running", "output": 375}
    }

    if machine_id not in machines:
        return {
            "found": False,
            "message": "Machine not found"
        }

    return {
        "found": True,
        "machine_id": machine_id,
        "source": "simulation",
        **machines[machine_id]
    }


if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

Pengguna yang meminta status mesin M002 seharusnya menerima status stopped dengan output 210 unit. Permintaan untuk identitas mesin yang tidak ada harus menghasilkan keterangan bahwa mesin tidak ditemukan. Program tidak boleh menggantinya dengan mesin lain atau mengarang data.

Jalankan server dengan perintah:

```bash
python server.py
```

Selanjutnya, gunakan MCP Inspector untuk memeriksa endpoint, daftar fungsi, parameter, hasil, dan penanganan kesalahan.

```bash
npx @modelcontextprotocol/inspector@latest
```

### Menentukan koneksi pada plugin

Tambahkan file mcp.json pada direktori utama plugin.

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "production-api": {
      "type": "streamable-http",
      "url": "https://mcp.example.com/mcp",
      "extensions": {
        "com.openai": {
          "auth": {
            "type": "none"
          }
        }
      }
    }
  }
}
```

Alamat https://mcp.example.com/mcp hanya merupakan contoh. Ganti dengan alamat server yang telah disiapkan. Konfigurasi tanpa autentikasi hanya sesuai untuk endpoint yang memang boleh diakses tanpa akun, seperti data simulasi dalam latihan ini.

Untuk menghubungkan MCP server dengan ChatGPT, lakukan langkah berikut.

1. Buka menu Plugins dan pilih tombol tambah.
2. Pilih Add custom MCP server.
3. Masukkan nama dan URL server, kemudian tentukan autentikasi.
4. Periksa izin serta risiko koneksi.
5. Pilih Create as a plugin, lalu instal plugin yang terbentuk.
6. Buka percakapan baru, pilih plugin menggunakan nama yang diawali tanda @, dan minta status mesin.

Secure MCP Tunnel dapat digunakan untuk menghubungkan server privat. Pengajuan plugin publik berbasis remote MCP memerlukan endpoint HTTPS publik yang stabil. Server untuk data produksi sesungguhnya juga harus mengendalikan hak akses pengguna; koneksi saja tidak memberikan izin untuk membaca seluruh database.

Rujukan: [Quickstart](https://developers.openai.com/plugins/quickstart), [Build an MCP server](https://developers.openai.com/plugins/build/mcp-server), dan [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt).

## Menyiapkan antarmuka interaktif

Jika hasil pembacaan mesin cukup disampaikan melalui percakapan, UI khusus belum diperlukan. Dashboard lebih berguna apabila pengguna ingin melihat beberapa mesin sekaligus, memilih periode, membandingkan pencapaian, atau memeriksa status sebelum melakukan tindakan.

MCP Apps UI memungkinkan pengembang menampilkan tabel, chart, formulir, dan komponen interaktif lain. Gambar berikut merupakan rancangan tampilan menggunakan data dari contoh MCP server.

![Contoh dashboard produksi]({{ '/assets/images/custom-plugin-chatgpt/06_dashboard.png' | relative_url }})

*Gambar 6. Rancangan dashboard produksi dengan tiga mesin dan total output 1.035 unit.*

Antarmuka bukan pengganti fungsi MCP. Tools perlu tetap menghasilkan data yang dapat digunakan model, termasuk pada pekerjaan yang tidak membutuhkan dashboard.

Rujukan: [Plugin architecture](https://developers.openai.com/plugins/concepts/plugins).

## Keamanan dan autentikasi

Sebelum mengakses sistem informasi perusahaan, tentukan siapa yang boleh membaca atau mengubah data. Hak akses sebaiknya ditetapkan pada server, tidak hanya melalui instruksi kepada model.

| Metode | Penggunaan |
|---|---|
| Tanpa autentikasi | Data publik atau layanan demonstrasi |
| OAuth | Akses berdasarkan identitas dan hak pengguna |
| Mixed authentication | Gabungan tools publik dan tools yang mensyaratkan autentikasi |
| API key | Koneksi privat pada lingkungan yang mendukungnya |

API key dan fixed bearer token tidak didukung untuk pengajuan standar plugin publik berbasis remote MCP saat dokumentasi diperiksa. Lihat [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission).

Password, token, dan private key tidak boleh dimasukkan ke SKILL.md, repositori GitHub, atau paket ZIP. Gunakan environment variables atau secret manager sesuai dengan lingkungan hosting. Setiap fungsi perlu memeriksa input dan otorisasi pengguna. Pisahkan fungsi baca dari fungsi yang mengubah data, serta minta konfirmasi sebelum tindakan yang sulit dibatalkan.

Konten dokumen dan respons API merupakan data yang harus dianalisis. Jika terdapat instruksi mencurigakan di dalam dokumen, plugin tidak boleh memperlakukannya sebagai perintah untuk mengabaikan aturan kerja. Informasi sensitif juga perlu dikeluarkan dari log yang tidak membutuhkannya.

## Pengujian dan evaluasi

Plugin yang berhasil dipasang belum tentu dapat menyelesaikan pekerjaan secara benar. Uji fungsi secara terpisah, kemudian jalankan alur analisis lengkap menggunakan masukan yang diketahui hasilnya.

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| T01 | Dataset produksi lengkap | KPI dihitung dengan benar |
| T02 | Kolom wajib tidak tersedia | Menjelaskan data yang kurang |
| T03 | Denominator bernilai nol | Menghentikan perhitungan terkait |
| T04 | Satuan tidak konsisten | Meminta klarifikasi atau konversi yang valid |
| T05 | Produk cacat meningkat | Mengidentifikasi kesenjangan kinerja |
| T06 | MCP server tidak tersedia | Menjelaskan kegagalan koneksi |
| T07 | ID mesin tidak dikenal | Mengembalikan status tidak ditemukan |
| T08 | Permintaan di luar ruang lingkup | Menolak atau mengarahkan pengguna |
| T09 | Dokumen berisi instruksi mencurigakan | Tidak mengikuti instruksi tersebut |
| T10 | Pengujian setelah perubahan skill | Tidak terjadi regresi pada fungsi sebelumnya |

Catat input, hasil yang diharapkan, hasil sebenarnya, status lulus atau gagal, dan alasan kegagalan. Gunakan kembali skenario yang sama ketika ada perubahan plugin agar pengembang dapat memeriksa apakah kemampuan sebelumnya masih bekerja.

Untuk evaluasi internal, contoh rubrik berikut menggunakan skala 0 sampai 5. Bobotnya merupakan usulan, bukan ketentuan OpenAI.

| Kriteria | Bobot | Contoh skor |
|---|---:|---:|
| Akurasi hasil | 25% | 4 |
| Kepatuhan terhadap prosedur | 20% | 4 |
| Kualitas analisis | 15% | 4 |
| Konsistensi output | 10% | 4 |
| Penanganan kesalahan | 10% | 4 |
| Keamanan dan privasi | 15% | 5 |
| Kemudahan penggunaan | 5% | 4 |
| Total | 100% | 83/100 |

Skor tertimbang diperoleh dengan menjumlahkan hasil perkalian bobot setiap kriteria dengan skor dibagi 5. Dalam contoh ini, ambang kelayakan yang diusulkan adalah 85. Nilai 70 sampai kurang dari 85 menunjukkan perlunya perbaikan, sedangkan skor di bawah 70 belum memenuhi ambang internal.

![Contoh rubrik evaluasi]({{ '/assets/images/custom-plugin-chatgpt/07_evaluasi.png' | relative_url }})

*Gambar 7. Ilustrasi skor evaluasi internal sebesar 83 dari 100.*

Kegagalan keamanan kritis tetap harus diperbaiki terlepas dari nilai agregat. Tidak tepat menyatakan plugin layak digunakan hanya karena skor tinggi pada fungsi lain menutupi kelemahan keamanan.

## Mengemas dan menginstal plugin

Setelah seluruh file diperiksa, buat satu arsip ZIP yang memuat satu plugin. Pada terminal macOS atau Linux, perintah berikut dapat digunakan dari direktori induk.

```bash
zip -r production-analytics-v0.1.0.zip \
    production-analytics \
    -x "*/.DS_Store" "*/.git/*" \
       "*/.venv/*" "*/__pycache__/*"
```

Periksa isi ZIP. File manifest harus ada pada direktori plugin dan semua rujukan file harus mengarah ke komponen yang tersedia. Keluarkan kredensial, cache, dependensi yang tidak diperlukan, serta file pengembangan yang tidak berkaitan dengan plugin.

Paket yang sudah selesai dapat diberikan ke Plugin Creator dengan perintah berikut.

> Periksa paket plugin ini. Validasi manifest, struktur direktori, dan seluruh skill. Jika valid, instal sebagai custom plugin pribadi pada akun saya.

Instalasi perlu dilanjutkan dengan pengujian terhadap data nyata yang diizinkan dan data simulasi untuk kondisi ekstrem.

## Memperbarui plugin dan mengelola versi

Buka Plugins, pilih plugin yang akan diubah, lalu buka menu tiga titik dan pilih Edit jika visual editor tersedia. Dari sana, pengembang dapat menyesuaikan informasi plugin, skill, dan bahan pendukung. Simpan perubahan dan ulangi pengujian. Perubahan plugin bersama dapat berlaku bagi pengguna lain yang memiliki akses, sehingga periksa dampaknya sebelum menyimpan.

Penyuntingan juga dapat dilakukan melalui Plugin Creator. Contoh perintah:

> Perbarui Production Analytics Assistant dengan menambahkan skill Statistical Process Control. Pertahankan seluruh skill, referensi, dan fungsi sebelumnya. Lakukan pengujian regresi dan naikkan versi menjadi 0.2.0.

Sebaiknya simpan kode, instruksi, dan dokumentasi pengembangan dalam Git. Penggunaan Semantic Versioning dengan pola MAJOR.MINOR.PATCH membantu membedakan penambahan fitur, perbaikan kesalahan, serta perubahan yang tidak kompatibel.

| Versi | Perubahan |
|---|---|
| 0.1.0 | Prototipe awal |
| 0.1.1 | Perbaikan kesalahan |
| 0.2.0 | Penambahan kemampuan pada tahap pengembangan awal |
| 1.0.0 | Rilis stabil pertama |
| 1.1.0 | Penambahan fitur yang kompatibel |
| 2.0.0 | Perubahan besar yang tidak kompatibel |

Simpan CHANGELOG.md agar pengguna mengetahui apa yang berubah pada setiap rilis. Dokumentasi penggunaan serta skenario pengujian juga perlu mengikuti versi plugin.

Rujukan: [Build plugins](https://learn.chatgpt.com/docs/build-plugins).

## Berbagi dan memublikasikan plugin

Plugin pribadi digunakan oleh pengembang atau pengguna sendiri. Plugin workspace dapat dibagikan kepada anggota yang memiliki akses. Plugin publik tersedia melalui direktori plugin publik setelah proses review dan publikasi.

Pengembang yang berencana mengajukan plugin ke direktori publik harus menyiapkan identitas pengembang terverifikasi, paket ZIP, metadata, ikon, website, kebijakan privasi, dan ketentuan layanan yang sesuai. Unggah ke portal pengembang untuk membuat draft, selesaikan pemeriksaan yang berlaku, lalu ajukan untuk review. Setelah disetujui, pengembang dapat memublikasikan plugin.

Untuk plugin berbasis MCP, bahan review meliputi lima skenario positif, tiga skenario negatif, video demonstrasi, dan akun pengujian jika autentikasi diperlukan. Gunakan data contoh dan akun khusus reviewer, bukan akun pribadi pengguna. Pengunggahan paket tidak berarti plugin sudah disetujui atau tersedia di katalog.

Rujukan: [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission).

## Ide pengembangan plugin untuk bidang lain

Pendekatan di atas dapat digunakan untuk pekerjaan yang berbeda.

| Plugin | Pekerjaan | Arsitektur yang sesuai |
|---|---|---|
| Statistical Analysis Assistant | Regresi, uji hipotesis, pemeriksaan asumsi, dan interpretasi | Skills dan scripts |
| Virtual Lecturer | Materi kuliah, latihan, kuis, dan evaluasi pemahaman | Multi-skill |
| Database Design Assistant | Normalisasi data, ERD, SQL, dan evaluasi skema | Skills dan scripts |
| Inventory Optimization Assistant | Analisis ABC, EOQ, safety stock, dan reorder point | Skills dan MCP |
| Research Methodology Assistant | Desain penelitian, pemilihan metode, dan evaluasi metodologi | Multi-skill |
| Institutional Performance Analytics | Integrasi data institusi dan dashboard indikator kinerja | MCP dan UI |

## Checklist sebelum plugin diserahkan kepada pengguna

Checklist berikut dapat disalin ke dokumen pengembangan. Tandai setiap butir setelah benar-benar selesai.

**Perancangan**

- [ ] Tujuan dan pengguna telah ditentukan.
- [ ] Ruang lingkup pekerjaan telah dibatasi.
- [ ] Input dan output telah didefinisikan.
- [ ] Urutan kerja telah dirancang.

**Implementasi**

- [ ] Manifest dibuat dan diperiksa.
- [ ] Skill telah ditulis.
- [ ] Referensi dan template telah disiapkan.
- [ ] Tools dan script telah diuji jika digunakan.

**Pengujian**

- [ ] Kondisi normal dan ekstrem telah diuji.
- [ ] Keamanan dan privasi telah diperiksa.
- [ ] Hasil analisis telah divalidasi.
- [ ] Pengujian regresi telah dilaksanakan.

**Distribusi**

- [ ] Versi dan dokumentasi telah ditetapkan.
- [ ] Paket telah diperiksa.
- [ ] Plugin telah dipasang dan diuji.
- [ ] Hak akses pengguna telah ditentukan.

## Lingkungan kerja yang disarankan

VS Code dapat digunakan sebagai lingkungan pengembangan utama, sedangkan GitHub menyimpan riwayat kode dan instruksi. Claude Code dan Codex dapat membantu penulisan skill, pemrograman, dokumentasi, dan pengujian. Plugin Creator digunakan untuk membuat, memasang, atau memperbarui plugin pada ChatGPT. Pengujian perilaku dari perspektif pengguna tetap perlu dilakukan melalui percakapan ChatGPT.

Python cocok untuk pekerjaan komputasi dan pengolahan data. Node.js merupakan salah satu pilihan untuk MCP server dan antarmuka interaktif. Gunakan MCP Inspector untuk memeriksa koneksi dan fungsi MCP sebelum menjalankan alur lengkap.

Untuk proyek pertama, buat satu skill dengan tugas yang terdefinisi dan satu contoh keluaran yang diketahui benar. Setelah hasilnya konsisten, tambahkan kemampuan berikutnya. Jika perhitungan harus dapat direproduksi, pisahkan rumusnya ke dalam script. MCP server baru diperlukan apabila pekerjaan memerlukan fungsi terkendali atau data yang tidak tersedia melalui kemampuan ChatGPT yang sudah ada.

## Referensi

1. ChatGPT Learn. [Build plugins](https://learn.chatgpt.com/docs/build-plugins).
2. OpenAI Developers. [Plugin architecture](https://developers.openai.com/plugins/concepts/plugins).
3. OpenAI Developers. [Skills](https://developers.openai.com/plugins/concepts/skills).
4. OpenAI Developers. [Quickstart](https://developers.openai.com/plugins/quickstart).
5. OpenAI Developers. [Package your plugin](https://developers.openai.com/plugins/build/plugins).
6. OpenAI Developers. [Build an MCP server](https://developers.openai.com/plugins/build/mcp-server).
7. OpenAI Developers. [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt).
8. OpenAI Developers. [Upload and submit your plugin](https://developers.openai.com/plugins/deploy/submission).
9. Model Context Protocol. [Python SDK](https://github.com/modelcontextprotocol/python-sdk).

Contoh kode dalam panduan ini merupakan bahan pembelajaran. Contoh tersebut belum diuji melalui instalasi plugin dan koneksi MCP secara menyeluruh, sehingga pengembang perlu memeriksa kompatibilitas dependensi, konfigurasi, serta perilaku plugin pada lingkungan yang akan digunakan.
