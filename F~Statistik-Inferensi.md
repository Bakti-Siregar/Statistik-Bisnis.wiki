Setelah dilakukan uji terhadap suatu distribusi data, dan terbuktu bahwa data yang diuji berdistribusi normal atau mendekati suatu distribusi normal, maka selanjutnya dengan data tersebut bisa dilakukan berbagai inferensi dengan metode statistik parametrik. Jika distribusi data tidak berdistribusi normal, atau jauh dari kriteria distribusi normal, maka untuk inferensi digunakan metode statistik non parametrik. 

# Uji Hipotesis 

Dalam melakukan uji hipotesis, ada banyak faktor yang menentukan seperti apa sampel yang diambil, berjumlah banyak atau hanya sedikit, apakah standar deviasi diketahui, apakah varians populasi diketahui, apa metode parametrik yang dipakai dan sebagainya. 
 
Prosedur Uji Hipotesis:  

## 1. Menentukan H0 dan H1:
* H0 adalah null hypothesis, 
* H1 adalah alternative hypothesis. 

Perlu dicatat bahwa: Antara H0 dan H1 selalu berlawanan. 

## 2. Menentukan nilai statistik tabel:

Nilai statistik tabel atau nilai kritis biasanya dipengaruhi oleh:
* Tingkat kepercayaan 
* Derajat kebebasan 
* Jumlah sampel yang diperoleh

## 3. Menentukan nilai statistik 

Hitung Nilai statistic hitung bergantung pada metode parametric yang digunakan. Dalam praktek, justru nilai statistic hitung inilah yang didapat dengan bantuan Excel. 
 
## 4. Mengambil Keputusan 

Keputusan terhadap hipotesis di atas ditentukan dengan membandingkan nilai statistik  hitung dengan nilai kritis atau statistik tabel. 

# Berbagai Metode Parametrik 

Sistematika penggunaan metode-metode statistic parametric untuk diterapkan pada berbagai kasus yaitu: 

## 1. Inferensi terhadap Sebuah Rata-Rata Populasi

* Sampel Besar <br>
Dalam kasus dimana jumlah sampel yang diambil cukup besar atau varians populasi diketahui, maka bisa dipakai rumus z. Yang dimaksud dengan sampel besar, sebenarnya tidak ada ketentuan yang tepat batas besar kecilnya suatu sampel, namun sebagai pedoman, jumlah lebih dari 30 sudah bisa dianggap sampel yang besar. 

* Sampel Kecil <br> 
Jika sampel kecil dan varians populasi tidak diketahui, maka bisa digunakan rumus t. 
 
## 2. Inferensi Terhadap Dua Rata-Rata Populasi 

* Sampel Besar <br> 
Metode yang digunakan adalah z test yang dimodifikasi.

* Sampel Kecil <br> 
Metode yang digunakan adalah: t-test yang dimodifikasi, sampel bisa saling berhubungan (dependen) maupun tidak ada hubungannya (independen).

# F test
Inferensi Terhadap Lebih Dari Dua Rata-Rata Populasi Untuk lebih dari dua rata-rata, misalnya tiga jenis sampel,dipakai analisi ANOVA yang bisa terdiri atas: 

* Anova satu faktor 
* Anova dua faktor dengan replacement 
* Anova dua faktor tanpa replacement 
 
Inferensi Untuk  Mengetahui Hubungan Antarvariabel Hubungan antar dua variabel menggunakan metode korelasi dan regresi sederhana. Hubungan antar lebih dari dua variabel menggunakan metode korelasi dan regresi berganda.

#  Z-Test Untuk Dua Sampel 

## Contoh Kasus 

Sebuah perusahaan yang memproduksi dua buah produk, masing-masing merk AMOR dan CHERRI, melakukan promosi besar-besaran untuk memperkenalkan produk-produk tersebut di berbagai daerah. Setiap daerah mendapat promosi kedua merk tersebut lewat media cetak atau media elektronik. Manajer perusahaan ingin mengetahui apakah biaya promosi yang telah dikeluarkan untuk kedua produk tersebut sama atau ada perbedaan yang cukup besar. Untuk itu, dikumpulkan data (berupa sampel) biaya promosi kedua merek yang diambil dari 35 daerah yang berbeda, 

| No |     AMOR      |  CHERRI       |
| ---| ------------- | ------------- |
|  1 |      25.8     |   28.9        |
|  2 |      26.3     |   26.5        |
|  3 |      26.5     |   27.8        |
|... |      ...      |   ...         |
| 35 |      21.5     |   31.5        |
 

## [Data disini](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/dataset/Amor-Cherri.xlsx?raw=true)

## Langkah-Langkah Perhitungan: 

### Mencari Varians Populasi (σ2) 
Untuk menyelesaikan persoalan ini, dibuat terkebih dahulu perhitungan tersendiri untuk mencari varians populasi (σ2) untuk biaya promosi AMOR dan CHERRI dengan langkah-langkah sebagai berikut: 

1. Tempatkan pointer di sel C1 dan ketik VARIANS POPULASI 
2. Tempatkan Pointer C2 dan ketik AMOR  
3. Tempatkan Pointer D2 dan ketik CHERRI 
4. Menghitung varians populasi merk AMOR: <br>
Tempatkan pointer di sel C3 lalu keik rumus untuk menghitung varians populasi merk AMOR yang data sampelnya ada di sel A2 sampai dengan sel A36: =VARP(A2:A36) Hasil varians tersebut adalah 6,6814 dan terdapat di sel C3. 
5. Menghitung varians populasi merk CHERRI: <br> 
Tempatkan pointer di sel D3 lalu keik rumus untuk menghitung varians populasi merk AMOR yang data sampelnya ada di sel B2 sampai dengan sel B36: =VARP(B2:B36) Hasil varians tersebut adalah 9,5917 dan terdapat di sel D3. 

### Mencari Z-hitung dan pengambilan keputusan 

1. Pilih menu Tools, lalu buka pilihan Data Analysis. 
2. Pilih z-Test Two Saple For Mean, lalu tekan OK, tampak gambar berikut: 

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/Statistik-Inferensi1.svg)

3. Langkah pengisian: 

* Untu inpur range, gerakkan pointer ke sel yang akan dituju, tahan tombol mouse dan gerakkan sampai ke sel akhir data. 
* Ulangi prosedur tersebut untuk range data yang kedua. 
* Untuk pengisian kolom Hypothesized Mean Diference, ketik angka 0, yang artinya kita menduga tidak ada perbedaan biaya promosi antara AMOR dan CHERRI. 
* Untuk kolom labels, bisa dilewati atau diabaikan saja. 
* Untuk kolom Alpha, ketik 0,05. 
* Untuk pengisian variabel 1, ketik 6,6814. 
* Untuk pengisian variabel 2, ketik 9,5917. 
* Pengisian pilihan output (output options) Pilih output range dengan mengklik sisi kiri pilihan tersebut. Kemudian terlihat kotak panjang di sebelahnya. Letakkan pointer mouse pada kotak tersebut, lalu ketik E1 yang berarti output akan diletakkan mulai sel E1. 
* Setelah seluruh pengisian dianggap benar, tekan OK untuk melihat output dari z test. 

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/Statistik-Inferensi2.svg)

# Analisis Hasil 

Langkah analisis: 

## 1. Membuat hipotesis: Hipotesis untuk kasus z-TEST di atas adalah: 
* H0:µ1=µ2 atau µ1-µ2=0 Artinya: tidak ada perbedaan antara biaya promosi merk AMOR dengan biaya promosi merk CHERRI. 
* H1: µ1≠µ2 atau µ1-µ2≠0 Artinya: ada perbedaan antara biaya promosi merk AMOR dengan biaya promosi merk 

## 2. Menentukan Z tabel dan Z hitung: 
* Z tabel: Tingkat signifikansi adalah 5%, atau menjadi 5%/2 = 2,5 % (α = 0,025) untuk uji dua sisi. Luas kurva adalah 0,5-0,025=0,475 Dari tabel z untuk luas kurva 0,475 didapat angka z tabel atau z kritis sebesar ±1,96.
* Z hitung: Dari hasil output computer, pada baris keterangan "z", didapat hasil z hitung sebesar -0,5573. 

## 3. Pengambilan keputusan: 

* Dasar pengambilan keputusan: <br>
 Dengan membandingkan z tabel dan z hitung: - Jika z hitung > z tabel, maka H0 ditolak - Jika z hitung < z tabel, maka H0 diterima <br>
 Dengan melihat nilai probabilitas (P-value): - Jika P-value < 0,05 maka H0 ditolak - Jika P-value > 0,05 maka H0 diterima 

* Pengambilan keputusan: <br> 
Dengan membandingkan z tabel dan z hitung: Karena z hitung kurang dari z tabel, maka H0 diterima, artinya tidak ada perbedaan yang nyata antara biaya promosi merk AMOR dengan biaya promosi merk CHERRI. <br>
Dengan melihat nilai probabilitas (P-value): Karena P-value hasil perhitungan dari computer lebih dari 0,05, maka H0 diterima, artinya tidak ada perbedaan yang nyata antara rata-rata biaya promosi merk AMOR dengan rata-rata biaya promosi merk CHERRI.

[**Distribusi Probabilitas**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/E~Distribusi-Probabilitas) **<< Sebelumnya ~ Selanjutnya >>** [**Goodness of Fit**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/G~Goodness-of-Fit)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544