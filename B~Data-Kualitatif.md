# Definisi

Data kualitatif adalah data naratif atau deskriptif yang menjelaskan tentang kualitas suatu fenomena. Kualitas suatu fenomena tersebut biasanya tidak mudah atau tidak bisa diukur secara numerik. Sebagaimana sudah disinggung di awal, data kualitatif digunakan untuk riset kualitatif dimana objek yang diteliti tidak bisa diukur dengan mudah. 

**Contoh Data Kulitatif**

* “Sarjana kesulitan buka usaha karena tidak punya modal”. Kalimat tersebut bisa digunakan sebagai contoh data kualitatif. Jika kita mencermati kalimat tersebut, kita mengetahui siapa yang kesulitan, kesulitan apa, dan kenapa kesulitan. Dari kalimat itu, kita juga tidak bisa mengetahui informasi mengenai kuantitas tertentu, misalnya berapa sarjana yang kesulitan, berapa modal yang dibutuhkan, dan sebagainya.

* ”Orang Indonesia lebih tinggi dari pada orang Jepang”. Informasi yang diberikan dari kalimat tersebut adalah informasi kualitatif karena menunjukkan kualitas sesuatu, yaitu tinggi badan. Namun kita tidak mengetahui berapa tinggi badan orang Indonesia dan berapa tinggi badan orang Jepang. Dengan kata lain, data tersebut tidak mememberikan informasi mengenai kuantitas tertentu.

* ”Kemacetan di Jakarta dipengaruhi oleh buruknya pelayanan transportasi umum”. Contoh data kualitatif tersebut menunjukkan kualitas suatu fenomena, yaitu kemacetan dan buruknya pelayanan transportasi publik. Lagi-lagi, kita tidak bisa mengetahui, misalnya berapa km panjang kemacetan yang terjadi, dan sebagainya.

* ”Beijing lebih macet dan udaranya lebih kotor dari pada Jakarta. Kalimat tersebut berisi perbandingan dua kota yang menunjukkan kota mana yang lebih macet dan kotor udaranya. Informasi mengenai kualitas fenomena dari kalimat tersebut jelas, yaitu macet dan udara kotor.


Langkah-langkah yang harus dilakukan untuk mengolah data kualitatif dengan menggunakan R:

```yaml
getwd()                                # periksa direktori project anda saat ini
setwd("C:/Users/")                     # setting direktori penyimpanan data
```
Untuk setting direktori penyimpanan data dapat juga dilakukan manual (Setelah buka Rstudio, klik Session, Klik Set Working Directory, Klik Choose Directory, dan kemudian arahkan ke folder dataset yang akan diolah. Perhatikan gambar berikut:

![Setting Direktori](https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/Images/Setwd.svg)

Setelah pengaturan direktori penyimpanan, kemudian anda dapat terkoneksi dengan data 

```yaml
data = read.csv("Survey-Bisnis.csv")   # baca file csv lokal (PC kamu)
head(data)                             # print data data teratas
names(data)                            # memeriksa nama variabel observasi
dim(data)                              # memeriksa dimensi data
str(data)                              # memerikasa struktur data
```
**Catatan**, baca file csv online: 

```yaml
data <- read.csv("https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/dataset/Survey-Bisnis.csv")
```

# 1. Distribusi Frekuensi Data Kualitatif

Distribusi frekuensi variabel data adalah ringkasan dari kemunculan data dalam kumpulan kategori yang tidak tumpang tindih.

**Contoh 1**

Dalam kumpulan data [survey bisnis](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/dataset/Survey-Bisnis.csv), distribusi frekuensi variabel **Kota** adalah ringkasan banyaknya frekuensi survey pada setiap kota.

```yaml
data = read.csv("Survey-Bisnis.csv")   # baca file csv lokal (PC kamu)
kota = data$Kota                       # filter data kota saja
frek_kota = table(kota)                # gunakan "table" untuk menghitung frekuensi survey
frek_kota                              # melihat hasil
frek_kota = cbind(frek_kota)           # digunakan untuk mengurutkan data berdasarkan kolom
table(data$Kota, data$Jenis.Bisnis)    # membuat table berdasarakan Kota dan Jenis Bisnis nya
```

**Latihan:**
1. Hitunglah frekuensi jenis bisnis yang dilakukan pada data [survey bisnis](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/dataset/Survey-Bisnis.csv).
2. Temukan jenis bisnis yang paling banyak dan ada dikota mana?

# 2. Distribusi Frekuensi Relatif dari Data Kualitatif

Distribusi frekuensi relatif dari variabel data adalah ringkasan proporsi frekuensi dalam koleksi kategori yang tidak tumpang tindih. Hubungan frekuensi dan frekuensi relatif adalah: 

```yaml
Frekuensi_relatif = Frekuensi / Banyak Sampel 
```
**Contoh 2**

Bagaimana cara menghitung frekuensi relatif dari setiap kota yang dilakukan survey? 

```yaml
data = read.csv("Survey-Bisnis.csv")   # baca file csv lokal (PC kamu)
kota = data$Kota                       # filter data kota saja
frek_kota = table(kota)                # gunakan "table" untuk menghitung frekuensi
frekuensi_relatif=frek_kota/nrow(data) # menghitung frekuensi relatif
frekuensi_relatif                      # print hasil
```

**Latihan:**
1. Temukan frekuensi relatif untuk setiap jenis bisnis!
2. Temukan frekuensi relatif untuk setiap jenis bisnis per-kotanya!

# 3. Grafik batang

Grafik batang dari sampel data kualitatif terdiri dari batang paralel vertikal yang menunjukkan distribusi frekuensi secara grafis.

**Contoh 3** 

Buatlah grafik batang yang memperlihatkan frekuensi survey pada setiap kota!

```yaml
data = read.csv("Survey-Bisnis.csv")   # baca file csv lokal (PC kamu)
kota = data$Kota                       # filter data kota saja
frek_kota = table(kota)                # gunakan "table" untuk menghitung frekuensi
barplot(frek_kota)                     # terapkan fungsi "barplot"
barplot(frek_kota,col=1:6)             # terapkan fungsi "barplot" dengan warna
?barplot                               # untuk informasi lebih lanjut
```

**Latihan:**
Buatlah grafik batang yang memperlihatkan frekuensi survey pada setiap kota dan perlihatkan nilainya!

# 4. Pie chart
Diagram lingkaran dari sampel data kualitatif terdiri dari irisan pizza yang menunjukkan distribusi frekuensi secara grafis. 

**Contoh 4**

Bagaimana mevisualisasikan persentasi frekuensi relatif dari setiap kota yang dilakukan survey dengan Pie chart? 

```yaml
data = read.csv("Survey-Bisnis.csv")   # baca file csv lokal (PC kamu)
kota = data$Kota                       # filter data kota saja
frek_kota = table(kota)                # gunakan "table" untuk menghitung frekuensi
frekuensi_relatif=frek_kota/nrow(data) # menghitung frekuensi relatif
pie(frekuensi_relatif)                 # terapkan fungsi "pie" 
pie(frekuensi_relatif,col = 1:6)       # terapkan fungsi "pie" dengan warna
?pie                                   # untuk info lebih lanjut
```
**Latihan:**
Buatlah grafik pie yang memperlihatkan frekuensi survey pada setiap kota dan perlihatkan nilainya!

# 5. Kategori Statistik

Dalam data survey bisnis tersebut, setiap unit bisnis diklfikasikan menurut kota dimana bisnis itu berada. Setiap unit bisnis dapat ditandai dengan berbagai deskriptive statistiknya, seperti rata-rata pendapatan mingguan, rata-rata jumlah karyawan, dll.

**Contoh 5**

Misalkan kita ingin tahu dikota mana yang memiliki rata-rata pendapatan mingguan tertinggi. Perhatikan dan cobalah menggunakan koding dibawah ini:

```yaml
data = read.csv("Survey-Bisnis.csv")         # baca file csv lokal (PC kamu)
kota = data$Kota                             # filter data kota saja
index_jakarta = kota == "Jakarta"            # vektor indeks logis untuk data Jakarta
kota_jakarta = data[index_jakarta, ]         # mengambil data survey di kota Jakarta
mean(kota_jakarta$Pendapatan.Mingguan.Kotor) # rata-rata pendapatan mingguan di kota Jakarta
tapply(data$Pendapatan.Mingguan.Kotor,
       data$Kota,mean)                       # rata-rata pendapatan mingguan setiap kota
```

**Latihan:**
1. Carilah unit bisnis yang memiliki pendapatan mingguan diatas rata-rata!
2. Kota manakah yang memiliki rata pendapatan mingguan yang paling tinggi?
3. Hitunglah banyaknya frekuensi jumlah karyawan di setiap kota!
4. Buatlah grafik batang untuk memperlihatkan pendapatan mingguan rata-rata dan jumlah karyawan disetiap kota!


[**Pendahuluan R**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/A~Pendahuluan-R) **<< Sebelumnya ~ Selanjutnya >>** [**Data Kuantitatif**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/C~Data-Kuantitatif)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544
