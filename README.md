# Proyek Pertama: Menyelesaikan Permasalahan Departemen Human Resources (HR)

## Business Understanding

Jaya Jaya Maju merupakan perusahaan multinasional yang telah berdiri sejak tahun 2000 dan memiliki lebih dari 1.000 karyawan yang tersebar di berbagai wilayah. Seiring perkembangan perusahaan, pengelolaan sumber daya manusia menjadi salah satu tantangan yang dihadapi, khususnya terkait tingginya tingkat *attrition* atau keluarnya karyawan dari perusahaan.

Tingginya *attrition* dapat berdampak pada keberlangsungan operasional perusahaan, kebutuhan rekrutmen, serta biaya pelatihan karyawan baru. Oleh karena itu, diperlukan analisis data untuk memahami pola *attrition* dan mengidentifikasi faktor-faktor yang berkaitan dengan keputusan karyawan untuk meninggalkan perusahaan.

### Permasalahan Bisnis

1. Perusahaan mengalami tingkat *attrition* karyawan yang tinggi (mencapai **16,92%** pada data karyawan berlabel).
2. Perusahaan belum memiliki pemahaman yang memadai mengenai karakteristik dan segmen karyawan yang meninggalkan perusahaan.
3. Perusahaan perlu mengidentifikasi faktor-faktor utama yang berkaitan dengan *attrition* agar dapat menyusun strategi retensi karyawan yang lebih tepat.

### Cakupan Proyek

1. Melakukan pemeriksaan dan pemahaman terhadap dataset karyawan `employee_data.csv`.
2. Melakukan *data cleaning* dan *data preparation* (penanganan *missing value* pada target `Attrition`, penghapusan kolom konstan, serta *feature engineering* pengelompokan usia dan masa kerja).
3. Melakukan *Exploratory Data Analysis* (EDA) untuk menganalisis pola *attrition* berdasarkan berbagai karakteristik karyawan.
4. Mengidentifikasi faktor-faktor kunci yang memiliki keterkaitan kuat dengan *attrition*.
5. Membuat *business dashboard* menggunakan **Looker Studio** untuk menyajikan hasil analisis secara visual dan membantu departemen HR memantau kondisi *attrition* karyawan.

### Persiapan

#### Sumber Data
* **Sumber & Tautan Data:** Berkas dataset `employee_data.csv` yang dilampirkan langsung di dalam direktori proyek / paket *submission* (sesuai path `DATA_PATH` pada notebook), dengan tautan sumber data: `[https://github.com/dicodingacademy/dicoding_dataset/tree/main/employee]`.
* **Jumlah Observasi Awal:** Dataset awal terdiri dari **1.470 baris** dan **35 kolom**, yang mencakup **1.058 baris** dengan nilai target `Attrition` berlabel (179 karyawan keluar dan 879 karyawan bertahan) serta **412 baris** dengan nilai `Attrition` kosong (`NaN`).
* **Deskripsi Target (`Attrition`):** Variabel target yang merepresentasikan status keluarnya karyawan dari perusahaan, di mana nilai `1` (`Yes`) menandakan karyawan keluar (*attrition*) dan nilai `0` (`No`) menandakan karyawan tetap bertahan.

#### Setup Environment
Proyek ini dijalankan menggunakan **Python 3.10.12`**.

1. Buat *virtual environment* baru:
   ```bash
   python -m venv env

```

2. Aktifkan *virtual environment*:
* **Windows (Command Prompt):**
```cmd
env\Scripts\activate.bat

```


* **Windows (PowerShell):**
```powershell
env\Scripts\Activate.ps1

```


* **Linux / macOS:**
```bash
source env/bin/activate

```




3. Instal seluruh *library* yang diperlukan:
```bash
pip install -r requirements.txt

```



#### Cara Mengakses Dashboard

Dashboard dibuat menggunakan **Looker Studio** dan dapat diakses secara daring melalui tautan berikut:

* **Tautan Dashboard Looker Studio:** `[https://datastudio.google.com/reporting/d9f7608f-ffc6-4ad9-86d1-7f303f3103be]`
* **Pengaturan Akses:** Akses tautan sudah diatur agar dapat dibuka oleh pemeriksa (*Anyone with the link can view*) tanpa memerlukan permintaan akses tambahan.

## Business Dashboard

*Business dashboard* di Looker Studio disusun menggunakan berbagai visualisasi data untuk memetakan faktor-faktor yang berkaitan dengan *attrition* pada **1.058 karyawan berlabel** (*baseline attrition rate* **16,92%**):

* **Ringkasan Metrik Utama (KPI):** Menampilkan total karyawan berlabel (**1.058**), total karyawan *attrition* (**179**), dan persentase *attrition rate* keseluruhan (**16,92%**).
* **Faktor Beban Kerja & Struktur Pekerjaan:** Memvisualisasikan perbandingan tingkat *attrition* antara karyawan lembur (`OverTime`) dan tidak lembur, antar-departemen (dengan *Sales* tertinggi di **20,69%**), serta antar-jabatan (`JobRole`).
* **Faktor Demografi, Masa Kerja, Kompensasi & Kepuasan:** Memvisualisasikan pola *attrition* berdasarkan kelompok usia (`AgeGroup`), lama bekerja (`TenureGroup`), status pernikahan (`MaritalStatus`), jarak rumah ke kantor (`DistanceFromHome`), pendapatan bulanan (`MonthlyIncome`), tingkat kepuasan kerja (`JobSatisfaction`), dan keseimbangan kerja-hidup (`WorkLifeBalance`).

## Conclusion

Berdasarkan hasil eksplorasi dan analisis data terhadap 1.058 data karyawan yang memiliki status *attrition*, diperoleh beberapa kesimpulan utama:

1. **Tingkat Attrition Secara Keseluruhan:** Sebanyak **179 dari 1.058 karyawan (16,92%)** tercatat meninggalkan perusahaan.
2. **Beban Kerja & Lembur (*OverTime*):** Karyawan yang bekerja lembur (*OverTime = Yes*) memiliki kecenderungan keluar jauh lebih tinggi dibandingkan karyawan yang tidak lembur, menjadikannya salah satu indikator risiko *attrition* paling menonjol.
3. **Departemen & Jabatan (*Department & JobRole*):** Departemen **Sales** mencatatkan tingkat *attrition* tertinggi sebesar **20,69%** (melampaui rata-rata perusahaan 16,92%), disusul oleh *Human Resources* (15,79%) dan *Research & Development* (15,26%). Pada level jabatan, posisi seperti *Sales Representative* dan *Laboratory Technician* menunjukkan kerentanan keluar yang lebih tinggi.
4. **Kompensasi & Masa Kerja:** Karyawan yang meninggalkan perusahaan cenderung memiliki pendapatan bulanan (*MonthlyIncome*) yang lebih rendah, berada pada kelompok usia muda, serta memiliki masa kerja (*YearsAtCompany*) yang relatif singkat dibandingkan karyawan yang bertahan.
5. **Kepuasan & Mobilitas:** Tingkat kepuasan lingkungan kerja, kepuasan kerja, *work-life balance*, serta jarak tempat tinggal yang lebih jauh dari kantor turut berkontribusi terhadap meningkatnya kecenderungan karyawan untuk *resign*.

