# 1. Apa itu Statistik Deskriptif?

Seperti yang kita tahu, Statistik adalah sekumpulan prosedur untuk mengumpulkan, mengukur, mengklasifikasi, menghitung, menjelaskan, mensintesis, menganalisis, dan menafsirkan data kuantitatif yang diperoleh secara sistematis. Secara garis besar, statistik dibagi menjadi dua komponen utama, yaitu Statistik Deskriptif dan Statistik inferensial. 

* Statistik deskriptif menggunakan prosedur numerik dan grafis dalam meringkas gugus data dengan cara yang jelas dan dapat dimengerti. 
* Statistik inferensial menyediakan prosedur untuk menarik kesimpulan tentang populasi berdasarkan sampel yang kita amati. 

Statistik Deskriptif membantu kita untuk menyederhanakan data dalam jumlah besar dengan cara yang logis. Data yang banyak direduksi dan diringkas sehingga lebih sederhana dan lebih mudah diinterpretasi. Berikut adalah poin-poin yang biasanya diamati dalam Statistik Deskriptif:

| Rerata             |     Variansi         | 
|:------------------:|:--------------------:|
|  Median            | Standar deviasi      |
| Kuartil            |  Kovariansi          |
| Persentil          |Koefisien Korelasi    |  
| Interval           |  Momen sentral       |
| Interkuartil       |Kecondongan           |
| Box Plot           | Kurtosis             |

## 1.1 Rerata

Rerata dari variabel observasi adalah ukuran numerik dari lokasi pusat dari nilai data. Ini adalah jumlah nilai datanya dibagi dengan jumlah data. Oleh karena itu, untuk sampel data ukuran n, mean sampelnya didefinisikan sebagai berikut:

```
faithful                                  # Contoh dataset yang ada dalam R
durasi = faithful$eruptions               # durasi erupsi gunung berapi (faithful)
tunggu = faithful$waiting                 # masa tunggu 
mean(durasi)                              # menerapkan fungsi rata-rata 
```

## 1.2 Median

Median dari variabel observasi adalah nilai di tengah ketika data diurutkan dalam urutan menaik. Ini adalah ukuran ordinal dari lokasi pusat dari nilai data.

```
median(durasi)                            # menerapkan fungsi median
```

## 1.3 Kuartil

Ada beberapa kuartil dari variabel observasi. Kuartil pertama, atau kuartil bawah, adalah nilai yang memotong 25% pertama dari data ketika diurutkan dalam urutan menaik. Kuartil kedua, atau median, adalah nilai yang memotong 50% pertama. Kuartil ketiga atau kuartil atas, adalah nilai yang memotong 75% pertama.

```
quantile(durasi)                          # terapkan fungsi kuantil 
help(quantile)                            # untuk info lebih lanjut
summary(durasi)                           # cara lain untuk melihat Kuartil
```

## 1.4 Percentile

Persentil ke-n dari variabel observasi adalah nilai yang memotong n persen pertama dari nilai data ketika diurutkan dalam urutan menaik.

```
quantile(durasi, c(.32, .57, .98))        # terapkan fungsi kuantil dan persentasinya
```

## 1.5 Rentang (Interval)

Rentang variabel pengamatan adalah perbedaan nilai data terbesar dan terkecilnya. Ini adalah ukuran seberapa jauh seluruh data menyebar nilainya.

```
max(durasi) − min(durasi)                 # terapkan fungsi maks dan min
diff(range(durasi))                       # cara lain untuk mendapatakan Rentang
```

## 1.6 Interkuartil

Kisaran interkuartil dari variabel pengamatan adalah perbedaan kuartil atas dan bawahnya. Ini adalah ukuran seberapa jauh bagian tengah dari data menyebar nilainya.

```
IQR(durasi)                               # menerapkan fungsi IQR
```

## 1.7 Box Plot

Plot kotak dari variabel observasi adalah representasi grafis berdasarkan kuartilnya, serta nilai terkecil dan terbesarnya. Informasi ini diperlihatkan dalam bentuk visualisasi dari distribusi data.

```
boxplot(durasi, horizontal=TRUE)          # plot kotak horisontal
boxplot(faithful, horizontal=TRUE)        # plot kotak horisontal untuk data faithful
```

## 1.8 Variansi

Varians adalah ukuran numerik tentang bagaimana nilai data tersebar di sekitar rata-rata. Secara khusus, varians sampel didefinisikan sebagai:

```
var(durasi)                               # menerapkan fungsi var
```

## 1.9 Standar deviasi (Simpangan Baku)

Simpangan baku dari suatu variabel pengamatan adalah akar kuadrat dari variansnya.

```
sd(durasi)                                # menerapkan fungsi sd
```

## 1.10 Kovariansi

Kovarian dua variabel x dan y dalam satu set data mengukur bagaimana keduanya terkait secara linear. Kovarians positif akan menunjukkan hubungan linier positif antara variabel, dan kovarians negatif akan menunjukkan sebaliknya.

Sampel kovarians didefinisikan dalam arti sampel berarti sebagai:

```
cov(durasi, tunggu)                       # menerapkan fungsi cov
```

## 1.11 Koefisien Korelasi 

Koefisien korelasi dua variabel dalam satu set data sama dengan kovariansnya dibagi dengan produk dari deviasi standar individu mereka. Ini adalah pengukuran yang dinormalisasi tentang bagaimana keduanya terkait secara linear. Secara formal, koefisien korelasi sampel ditentukan oleh rumus berikut, 

```
cor(durasi, tunggu)                       # menerapkan fungsi cor
```

Koefisien korelasi durasi letusan dan waktu tunggu adalah 0,90081. Karena sudah sangat dekat dengan 1, kita dapat menyimpulkan bahwa variabel terkait positif linear.

## 1.12 Momen sentral

Momen sentral k (atau momen tentang rata-rata) populasi data adalah momen sentral kedua dari suatu populasi (variansnya).

```
library(e1071)                            # memanggil packages e1071 
moment(durasi, order=3, center=TRUE)      # menerapkan fungsi moment
```

## 1.13 Kecondongan (Skewness)

Kecenderungan populasi data ditentukan oleh rumus berikut, di mana μ2 dan μ3 adalah momen pusat kedua dan ketiga.
Secara intuitif, kemiringan adalah ukuran simetri. Sebagai aturan, kemiringan negatif menunjukkan bahwa nilai rata-rata data kurang dari median, dan distribusi data miring ke kiri. Kecenderungan positif akan menunjukkan bahwa nilai rata-rata data lebih besar dari median, dan distribusi data miring kanan.

```
library(e1071)                            # memanggil packages e1071 
skewness(durasi)                          # menerapkan fungsi skewness
```

## 1.14 Kurtosis

Kelebihan kurtosis dari populasi univariat didefinisikan oleh rumus berikut, di mana μ2 dan μ4 masing-masing adalah momen sentral kedua dan keempat. Secara intuitif, kelebihan kurtosis menggambarkan bentuk sebaran dari distribusi data. Distribusi normal tidak memiliki kelebihan kurtosis dan dengan demikian bentuk sebaran standar. Dikatakan sebagai mesokurtik. Kurtosis berlebih negatif akan menunjukkan distribusi data sebaran tipis, dan dikatakan sebagai platykurtic. Kurtosis berlebih positif akan menunjukkan distribusi sebaran luas, dan dikatakan leptokurtik.

```
library(e1071)                            # memanggil packages e1071 
kurtosis(durasi)                          # menerapkan fungsi kurtosis
```

# 2. Statistik Deskriptif dengan Excel 

Ms. Excel juga memiliki fungsi untuk statistik deskriptif, alat bawaan ini terletak di tab "DATA" dan kemudian dalam "Data Analysis" dan kemudian pilih metode  "Descriptive Statistics" untuk statistik deskriptif dari data anda.


## 2.1 Aktifasi Statistik Deskriptif di Excel

* Langkah 1: Buka Ms. Exel > File > Options.

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step1.png)

* Langkah 2: Klik Add-ins

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step2.png)

* Langkah 3: Di bawah Add-in di sebelah kanan Anda akan melihat semua Aplikasi tidak aktif. Pilih Analysis Toolpak dan klik GO.

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step3.png)

* Langkah 4: Sekarang Anda akan memiliki semua peralatan tambahan yang tersedia untuk excel Anda. Pilih Analysis Toolpak dan klik OK.

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step4.png)

Sekarang Anda harus melihat opsi "Data Analysis" di bawah tab "DATA".

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step5.png)

Klik "Data Analysis", Anda akan melihat semua teknik analisis yang tersedia seperti Anova, T-Test, F-test, Korelasi, Histogram, Regresi, Statistik Deskriptif dan banyak lagi didalam tools ini.

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/step6.png)

## 2.2 Cara menggunakan Statistik Deskriptif di Excel

Untuk contoh penggunaan Statistik Deskriptif di Excel ini dapat di download [disini](https://github.com/Bakti-Siregar/Statistik-Bisnis/raw/master/dataset/Statistik-Deskriptif.xlsx). Penjelasan lebih lanjut akan dipraktekan dalam kelas.



[**Data Kuantitatif**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/C~Data-Kuantitatif) **<< Sebelumnya ~ Selanjutnya >>** [**Distribusi Probabilitas**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/E~Distribusi-Probabilitas)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544
