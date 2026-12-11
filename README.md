# Proyek Pertama: Menyelesaikan Permasalahan Departemen Human Resources (HR)

## Business Understanding

Jaya Jaya Maju merupakan perusahaan multinasional yang telah berdiri sejak tahun 2000 dan memiliki lebih dari 1.000 karyawan yang tersebar di berbagai wilayah. Seiring perkembangan perusahaan, pengelolaan sumber daya manusia menjadi salah satu tantangan yang dihadapi, khususnya terkait tingginya tingkat _attrition_ atau keluarnya karyawan dari perusahaan.

Tingginya _attrition_ dapat berdampak pada keberlangsungan operasional perusahaan, kebutuhan rekrutmen, serta biaya pelatihan karyawan baru. Oleh karena itu, diperlukan analisis data untuk memahami pola _attrition_ dan mengidentifikasi faktor-faktor yang berkaitan dengan keputusan karyawan untuk meninggalkan perusahaan.

### Permasalahan Bisnis

1. Perusahaan mengalami tingkat _attrition_ karyawan yang tinggi (mencapai **16,92%** pada data karyawan berlabel).
2. Perusahaan belum memiliki pemahaman yang memadai mengenai karakteristik dan segmen karyawan yang meninggalkan perusahaan.
3. Perusahaan perlu mengidentifikasi faktor-faktor utama yang berkaitan dengan _attrition_ agar dapat menyusun strategi retensi karyawan yang lebih tepat.

### Cakupan Proyek

**Tahapan yang dikerjakan**

1. _Data understanding_: pemeriksaan struktur dan kualitas data (tipe data, nilai kosong, duplikat, kolom konstan), karakteristik target `Attrition`, dan kamus kode ordinal.
2. _Data preparation_: pemisahan data berlabel, penghapusan kolom konstan, pemetaan kode ordinal menjadi label, serta pembuatan kelompok usia, masa kerja, dan jarak rumah.
3. _Exploratory Data Analysis_ (EDA): perbandingan _attrition rate_ per kategori, perbandingan median numerik, dan uji statistik (chi-square, Mann-Whitney U).
4. _Business dashboard_ di Looker Studio untuk memantau kondisi _attrition_.
5. _Conclusion_ yang menjawab permasalahan bisnis.

**Tools**: Python (pandas, numpy, matplotlib, seaborn, scipy), Jupyter Notebook, dan Looker Studio.

**Deliverable**: `notebook.ipynb`, `data/employee_data_cleaned.csv` (sumber data dashboard), business dashboard Looker Studio beserta screenshot, `requirements.txt`, dan `README.md`.

**Batasan**

- Proyek ini **tidak membuat model _machine learning_**; tahap _modeling_ dan _evaluation_ model tidak dilakukan (alasannya dijelaskan pada notebook).
- **412 dari 1.470 karyawan tidak memiliki nilai `Attrition`**. Karyawan tersebut tidak dipakai dalam perhitungan _attrition rate_ maupun analisis faktor, sehingga seluruh hasil berlaku untuk **1.058 karyawan berlabel**. Rincian ada pada bagian _Data Understanding_ notebook.
- Hubungan yang ditemukan bersifat **asosiasi**, bukan bukti sebab-akibat.

### Persiapan

#### Sumber Data

- **Sumber & Tautan Data:** [employee_data.csv] [https://github.com/dicodingacademy/dicoding_dataset/tree/main/employee].
- **Jumlah Observasi Awal:** **1.470 baris** dan **35 kolom**, terdiri dari **1.058 baris** dengan nilai `Attrition` berlabel (179 karyawan keluar dan 879 bertahan) serta **412 baris** dengan nilai `Attrition` kosong.
- **Deskripsi Target (`Attrition`):** nilai `1` menandakan karyawan keluar dan `0` menandakan karyawan bertahan.
- **Data Sumber Dashboard:** `data/employee_data_cleaned.csv` (1.058 baris, 39 kolom), hasil _data preparation_ pada notebook: hanya karyawan berlabel, kolom konstan dibuang, kode ordinal dipetakan menjadi label, dan ditambah kolom `AgeGroup`, `TenureGroup`, `DistanceGroup` beserta kolom urutannya (`*Order`).

#### Setup Environment

Proyek ini diuji menggunakan **Python 3.10**.

1. Buat _virtual environment_ baru:

   ```bash
   python -m venv env
   ```

2. Aktifkan _virtual environment_:

   - **Windows (Command Prompt):**

     ```cmd
     env\Scripts\activate.bat
     ```

   - **Windows (PowerShell):**

     ```powershell
     env\Scripts\Activate.ps1
     ```

   - **Linux / macOS:**

     ```bash
     source env/bin/activate
     ```

3. Instal seluruh _library_ yang diperlukan:

   ```bash
   pip install -r requirements.txt
   ```

4. Jalankan notebook (`Restart & Run All`):

   ```bash
   jupyter notebook notebook.ipynb
   ```

#### Cara Mengakses Dashboard

Dashboard dibuat menggunakan **Looker Studio** dan dapat diakses secara daring tanpa login:

- **Tautan Dashboard:** [https://datastudio.google.com/reporting/d9f7608f-ffc6-4ad9-86d1-7f303f3103be]
- **Pengaturan Akses:** _Anyone with the link can view_, tanpa permintaan akses tambahan.
- **Sumber data:** `data/employee_data_cleaned.csv`.

## Business Dashboard

![Business Dashboard]

Dashboard bertujuan membantu HR memantau _attrition_ dan mengenali kelompok karyawan yang paling berisiko. Semua angka dihitung dari **1.058 karyawan berlabel** dan sama dengan notebook. Seluruh grafik faktor menampilkan _attrition rate_ (persentase karyawan keluar per kategori), bukan jumlah, karena ukuran kelompok sangat berbeda.

**Cara membaca:** bandingkan batang setiap kategori dengan angka keseluruhan **16,92%**. Kategori di atas angka tersebut berisiko lebih tinggi. Perhatikan juga jumlah karyawan (n) pada kategori kecil, karena _rate_-nya kurang stabil. Filter Department dan JobRole dapat dipakai untuk menelusuri kelompok tertentu.

| Komponen | Isi | Insight utama |
|---|---|---|
| **KPI** | Total karyawan berlabel, karyawan keluar, _attrition rate_ | **1.058** karyawan, **179** keluar, **16,92%** |
| **Lembur (`OverTime`)** | _Attrition rate_ lembur vs tidak lembur | **31,92%** vs **10,79%** |
| **Perjalanan dinas (`BusinessTravel`)** | _Rate_ per frekuensi perjalanan | _Travel_Frequently_ **24,88%**, _Travel_Rarely_ 15,68%, _Non-Travel_ 10,28% |
| **Departemen & Jabatan** | _Rate_ per `Department` dan seluruh `JobRole` | Sales **20,69%**; _Sales Representative_ **43,10%** (n=58), _Laboratory Technician_ 26,06% |
| **Level jabatan (`JobLevel`)** | _Rate_ per level | Level 1 **27,41%**, Level 2 10,16% |
| **Status pernikahan** | _Rate_ per status | Single **26,70%**, Married 13,36%, Divorced 9,50% |
| **Kelompok usia & masa kerja** | _Rate_ per `AgeGroup` dan `TenureGroup` (berurutan) | Usia 18–25: **38,04%**; masa kerja 0–1 tahun: **34,59%** |
| **Jarak rumah (`DistanceGroup`)** | _Rate_ per kelompok jarak | 1–5 km 15,42%; 6–10 km 13,33%; 11–20 km 21,95%; 21–29 km 23,24% |
| **Kompensasi (`MonthlyIncome`)** | Median pendapatan bulanan karyawan keluar vs bertahan | **3.388** vs **5.210** |
| **Kepuasan** | _Rate_ per tingkat `EnvironmentSatisfaction`, `JobSatisfaction`, `WorkLifeBalance` (berurutan, berlabel) | Kepuasan lingkungan Low **27,27%** vs Very High 12,74%; kepuasan kerja Low 22,44% vs Very High 11,47% |

## Conclusion

Berdasarkan 1.058 karyawan dengan status _attrition_ yang tercatat, berikut jawaban atas permasalahan bisnis. Seluruh temuan bersifat **asosiasi**, bukan bukti sebab-akibat.

**1. Tingkat _attrition_.** **179 dari 1.058 karyawan (16,92%)** meninggalkan perusahaan. 412 karyawan tanpa status tidak dihitung.

**2. Karakteristik dan segmen yang paling berisiko.**

- **Lembur:** **31,92%** (lembur) vs **10,79%** (tidak lembur).
- **Jabatan dan level:** _Sales Representative_ **43,10%** (n=58), _Laboratory Technician_ 26,06% (n=188), dan Level 1 **27,41%** (n=394).
- **Status pernikahan:** Single **26,70%** vs Married 13,36% dan Divorced 9,50%.
- **Perjalanan dinas:** _Travel_Frequently_ **24,88%** vs _Non-Travel_ 10,28%.
- **Usia dan masa kerja:** usia 18–25 tahun **38,04%**; masa kerja 0–1 tahun **34,59%**.
- **Departemen:** Sales 20,69% tertinggi, tetapi perbedaan antar-departemen **tidak signifikan** secara statistik (chi-square, p ≈ 0,10).

**3. Faktor yang paling berasosiasi dengan _attrition_.**

- **Beban kerja, posisi, dan opsi saham:** lembur, jabatan, level jabatan, dan opsi saham (tanpa opsi saham 25,69% vs Level 1 9,95%) memiliki asosiasi terkuat pada uji chi-square.
- **Kompensasi dan masa kerja:** median pendapatan bulanan karyawan yang keluar **3.388** vs **5.210** pada yang bertahan; median masa kerja **3 vs 6 tahun**.
- **Kepuasan:** kepuasan lingkungan kerja terendah **27,27%** vs tertinggi 12,74%; kepuasan kerja terendah 22,44% vs tertinggi 11,47%. Pola kepuasan kerja dan _work-life balance_ **tidak monoton** (misalnya _WorkLifeBalance_ "Bad" 32,14% dengan n=56 saja), sehingga tidak dapat disimpulkan bahwa makin puas selalu berarti makin kecil risiko keluar.
- **Jarak rumah:** jarak 11–20 km (21,95%) dan 21–29 km (23,24%) lebih tinggi daripada 1–10 km (13,33–15,42%); asosiasinya moderat.
- Jenis kelamin, pendidikan, dan _performance rating_ tidak berasosiasi signifikan.

**Profil risiko tertinggi:** karyawan muda (18–25 tahun) yang baru bekerja (0–1 tahun), berstatus Single, berada di Level 1 pada jabatan operasional/penjualan, berpendapatan rendah, tanpa opsi saham, dan lembur. Kombinasi **Single + lembur** mencapai **51,5%** (n=99).

### Rekomendasi Action Items

1. Pantau lembur dan perjalanan dinas per departemen, dan tetapkan batas beban kerja bagi karyawan berisiko.
2. Perkuat _onboarding_, _mentoring_, dan evaluasi dini pada 1–2 tahun pertama, terutama untuk karyawan muda dan Level 1.
3. Tinjau kompensasi dan insentif retensi (termasuk opsi saham) pada jabatan dengan _rate_ tinggi.
4. Lengkapi status _attrition_ 412 karyawan yang kosong dan pertimbangkan model prediksi bila data berlabel sudah bertambah.
