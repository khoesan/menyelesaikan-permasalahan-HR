# Proyek Pertama: Menyelesaikan Permasalahan Departemen Human Resources (HR)

## Business Understanding

Jaya Jaya Maju merupakan perusahaan multinasional yang telah berdiri sejak tahun 2000 dan memiliki lebih dari 1.000 karyawan yang tersebar di berbagai wilayah. Seiring perkembangan perusahaan, pengelolaan sumber daya manusia menjadi salah satu tantangan yang dihadapi, khususnya terkait tingginya tingkat attrition atau keluarnya karyawan dari perusahaan.

Tingginya attrition dapat berdampak pada keberlangsungan operasional perusahaan, kebutuhan rekrutmen, serta biaya pelatihan karyawan baru. Oleh karena itu, diperlukan analisis data untuk memahami pola attrition dan mengidentifikasi faktor-faktor yang berkaitan dengan keputusan karyawan untuk meninggalkan perusahaan.

### Permasalahan Bisnis

1. Perusahaan mengalami tingkat attrition karyawan yang tinggi.
2. Perusahaan belum memiliki pemahaman yang memadai mengenai karakteristik karyawan yang meninggalkan perusahaan.
3. Perusahaan perlu mengidentifikasi faktor-faktor yang berkaitan dengan attrition agar dapat menyusun strategi retensi karyawan yang lebih tepat.

### Cakupan Proyek

1. Melakukan pemeriksaan dan pemahaman terhadap dataset karyawan.
2. Melakukan data cleaning dan data preparation.
3. Melakukan Exploratory Data Analysis (EDA) untuk menganalisis pola attrition berdasarkan berbagai karakteristik karyawan.
4. Mengidentifikasi faktor-faktor yang memiliki keterkaitan dengan attrition.
5. Membuat business dashboard untuk menyajikan hasil analisis secara visual dan membantu perusahaan memantau kondisi attrition karyawan.

### Persiapan

Sumber data: ....

Setup environment:

```
pip install -r requirements.txt
```

## Business Dashboard

Business dashboard dibuat menggunakan [Metabase / Looker Studio / Tableau] untuk memudahkan tim HR memantau rasio attrition secara interaktif berdasarkan segmen karyawan. Dashboard ini menampilkan:

- Ringkasan Metrik Utama (KPI): Total karyawan aktif, total karyawan attrition, dan persentase attrition rate keseluruhan (16,92%).
- Analisis Beban Kerja & Jabatan: Perbandingan tingkat attrition antara karyawan lembur (OverTime) vs non-lembur, serta distribusi berdasarkan departemen dan jabatan (JobRole).
- Demografi & Masa Kerja: Sebaran attrition berdasarkan kelompok usia (AgeGroup), status pernikahan (MaritalStatus), jarak rumah ke kantor (DistanceFromHome), dan lama bekerja (TenureGroup).
- Faktor Kompensasi & Kepuasan: Distribusi pendapatan bulanan (MonthlyIncome), tingkat kepuasan kerja (JobSatisfaction), keseimbangan kerja-hidup (WorkLifeBalance), dan kepuasan lingkungan kerja (EnvironmentSatisfaction).

## Conclusion

Berdasarkan hasil eksplorasi dan analisis data terhadap 1.058 data karyawan yang memiliki status attrition, diperoleh beberapa kesimpulan utama:

1. Tingkat Attrition Secara Keseluruhan: Sebanyak 179 dari 1.058 karyawan (16,92%) tercatat meninggalkan perusahaan.
2. Beban Kerja & Lembur (OverTime): Karyawan yang bekerja lembur (OverTime = Yes) memiliki kecenderungan keluar jauh lebih tinggi dibandingkan karyawan yang tidak lembur, menjadikannya salah satu indikator risiko attrition paling menonjol.
3. Departemen & Jabatan (Department & JobRole): Departemen Sales mencatatkan tingkat attrition tertinggi sebesar 20,69% (melampaui rata-rata perusahaan 16,92%), disusul oleh Human Resources (15,79%) dan Research & Development (15,26%). Pada level jabatan, posisi seperti Sales Representative dan Laboratory Technician menunjukkan kerentanan keluar yang lebih tinggi.
4. Kompensasi & Masa Kerja: Karyawan yang meninggalkan perusahaan cenderung memiliki pendapatan bulanan (MonthlyIncome) yang lebih rendah, berada pada kelompok usia muda (Early Career), serta memiliki masa kerja (YearsAtCompany) yang relatif singkat dibandingkan karyawan yang bertahan.
5. Kepuasan & Mobilitas: Tingkat kepuasan lingkungan kerja (EnvironmentSatisfaction), kepuasan kerja (JobSatisfaction), Work-Life Balance, serta jarak tempat tinggal yang lebih jauh dari kantor turut berkontribusi terhadap meningkatnya kecenderungan karyawan untuk resign.
