Data kualitatif adalah data naratif atau deskriptif yang menjelaskan tentang kualitas suatu fenomena. Kualitas suatu fenomena tersebut biasanya tidak mudah atau tidak bisa diukur secara numerik. Sebagaimana sudah disinggung di awal, data kualitatif digunakan untuk riset kualitatif dimana objek yang diteliti tidak bisa diukur dengan mudah. Langkah-langkah yang harus dilakukan dengan menggunakan R:

```yaml
getwd()                                                                                           # periksa direktori project anda saat ini
setwd("C:/Users/Bakti/Google Drive/2020-1-Statistika-Bisnis-I/2-Data-Kualitatif-dan-Kuantitatif") # setting direktori penyimpanan data yang akan diolah
```
Untuk setting direktori penyimpanan data dapat juga dilakukan manual (Setelah buka Rstudio, klik Session, Klik Set Working Directory, Klik Choose Directory, dan kemudian arahkan ke folder dataset yang akan diolah. Perhatikan gambar berikut:

![Setting Direktori](https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/Images/Setwd.svg)

Setelah pengaturan direktori penyimpanan, kemudian anda dapat terkoneksi dengan data 

```
data <- read.csv("Survey-Bisnis.csv")          # baca data dari file csv
head(data)                                     # print data data teratas
names(data)                                    # memeriksa nama variabel observasi
dim(data)                                      # memerikas dimensi data
```





[**Pendahuluan R**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/A~Pendahuluan-R) **<<~>>** [**Data Kuantitatif**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/C~Data-Kuantitatif)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544
