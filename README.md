# Eksplorasi dan Visualisasi Data Ekspresi Gen untuk Mengidentifikasi Perbedaan Pola Ekspresi antara Kelompok STAT1Het dan STAT1KO

## Deskripsi Proyek

Proyek ini bertujuan untuk mengeksplorasi dan memvisualisasikan data ekspresi gen hasil RNA-Seq dari jaringan liver tikus (*Mus musculus*) yang terinfeksi Murine Norovirus (MNV) CR6. Analisis difokuskan pada perbandingan dua kelompok genotipe, yaitu:

* **STAT1Het (Heterozygous)**
* **STAT1KO (Knockout)**

Protein STAT1 merupakan komponen penting dalam jalur pensinyalan interferon yang berperan dalam respons imun terhadap infeksi virus. Dengan membandingkan pola ekspresi gen antara kedua kelompok, diharapkan dapat diperoleh gambaran mengenai dampak kehilangan fungsi STAT1 terhadap regulasi gen selama infeksi.

---

## Tujuan Analisis

1. Mengeksplorasi profil ekspresi gen global pada jaringan liver tikus Mus musculus yang terinfeksi MNV CR6 pada kelompok STAT1Het dan STAT1KO.
2. Mengidentifikasi pola pengelompokan dan perbedaan karakteristik ekspresi gen antara kelompok STAT1Het dan STAT1KO menggunakan analisis korelasi, PCA, hierarchical clustering, dan heatmap.
3. Mengevaluasi pengaruh status genotipe STAT1 terhadap variasi pola ekspresi gen melalui pendekatan eksplorasi dan visualisasi data.

---

## Dataset

Dataset berasal dari eksperimen RNA-Seq jaringan liver tikus yang terinfeksi MNV CR6.

### Struktur Data

* **Rows** : Gen
* **Columns** : Sampel
* **Value** : Tingkat ekspresi gen

Kelompok sampel:

| Kelompok | Sampel                                       |
| -------- | ---------------------------------------------|
| STAT1Het | liver_1, liver_2, liver_6, liver_7, liver_11 |
| STAT1KO  | liver_3, liver_4, liver_5, liver_10, liver_9 |

---

## Metodologi Analisis

### 1. Data Preprocessing

Tahapan preprocessing meliputi:

* Pemeriksaan struktur data
* Penanganan nilai hilang (jika ada)
* Transformasi log2
* Standardisasi data untuk visualisasi

---

### 2. Principal Component Analysis (PCA)

PCA digunakan untuk:

* Mengurangi dimensi data ekspresi gen
* Mengidentifikasi sumber variasi terbesar
* Mengevaluasi pemisahan kelompok STAT1Het dan STAT1KO

#### Hasil PCA

Visualisasi PCA menunjukkan bahwa sampel cenderung mengelompok berdasarkan genotipe, mengindikasikan adanya perbedaan pola ekspresi gen antara kedua kelompok.

---

### 3. Hierarchical Clustering

Metode clustering menggunakan:

* Jarak Euclidean
* Linkage Method: **Ward.D2**

Alasan penggunaan Ward.D2:

* Meminimalkan variansi dalam setiap cluster
* Menghasilkan cluster yang lebih kompak
* Cocok untuk data ekspresi gen berdimensi tinggi

#### Hasil Clustering

Dendrogram menunjukkan pengelompokan sampel yang sesuai dengan kelompok biologis masing-masing.

---

### 4. Heatmap Top 20 Gen Paling Variatif

Untuk memperjelas pola ekspresi gen, dipilih 20 gen dengan variansi tertinggi.

#### Tujuan

* Menyoroti gen yang paling berkontribusi terhadap perbedaan antar sampel
* Mengidentifikasi pola ekspresi yang khas pada masing-masing kelompok

#### Interpretasi

* Warna merah menunjukkan ekspresi relatif tinggi
* Warna biru menunjukkan ekspresi relatif rendah
* Pengelompokan gen dan sampel membantu mengidentifikasi pola biologis yang serupa

---

## Visualisasi

### PCA Plot

Menampilkan distribusi sampel berdasarkan dua komponen utama.

**Insight:**

* Sampel dengan genotipe yang sama cenderung berdekatan.
* Variasi biologis utama dapat diamati melalui pemisahan kelompok.

---

### Hierarchical Clustering Dendrogram

Menunjukkan hubungan kemiripan antar sampel.

**Insight:**

* Sampel STAT1Het dan STAT1KO membentuk cluster yang berbeda.
* Menunjukkan adanya perubahan profil ekspresi gen akibat kehilangan fungsi STAT1.

---

### Heatmap Top 20 Genes

Menampilkan pola ekspresi dari 20 gen dengan variabilitas tertinggi.

**Insight:**

* Terdapat kelompok gen yang menunjukkan ekspresi berbeda antara STAT1Het dan STAT1KO.
* Gen-gen tersebut berpotensi terkait dengan mekanisme respons imun terhadap infeksi virus.

---

## Tools dan Library

Analisis dilakukan menggunakan bahasa pemrograman **R** dengan library:

```r
tidyverse
pheatmap
ggplot2
RColorBrewer
stats
```

---

---

## Kesimpulan

Analisis eksploratif menunjukkan adanya perbedaan pola ekspresi gen antara kelompok STAT1Het dan STAT1KO pada liver tikus yang terinfeksi MNV CR6.

Hasil PCA, hierarchical clustering, dan heatmap konsisten menunjukkan bahwa genotipe STAT1 memengaruhi profil ekspresi gen secara global. Temuan ini mendukung peran penting STAT1 dalam regulasi respons imun terhadap infeksi virus.

---

## Author

Team :
- Mario Ilham Ramadhan
- M. Haedar Rafli
- Tri Seyto Agus Wibowo
- Rakazaki Putra Hendrawan

Mata Kuliah: Eksplorasi dan Visualisasi Data

Tahun: 2026
