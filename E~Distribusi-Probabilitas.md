# Uji Distribusi Normal 

Salah satu bentuk distribusi probabilitas yang penting peranannya dalam statistik inferensi adalah distribusi normal. Karena itu, setelah satu kelompok data mendapat perlakuan statistik deskriptif, dalam arti diketahui berapa rata-rata datanya, varians datanya dan sebagainya, maka sebelum dilakukan statistik inferensi, data tersebut sebaiknya dilakukan pengujian apakah data tersebut berdistribusi normal ataukah tidak. 

Hal ini sangat penting, karena jika ternyata data tersebut jauh dari asumsi sebuah distribusi data yang normal atau mendekati normal, maka pada kelompok data tersebut tidak bisa dilakukan uji hipotesis untuk data berdistribusi normal (statistic parametrik). Untuk kelompok data yang tidak berdistribusi normal, akan dilakukan pengujian statistik non parametrik. 

## Contoh Kasus 

PT Maju Jaya, sebuah perusahaan retail, melakukan pendataan terhadap 70 toko “Maju Terus” [klik disini](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/dataset/Maju-Terus.xlsx?raw=true) yang tersebar di berbagai daerah. Berikut adalah data omset (dalam juta rupiah/bulan) seluruh toko dalam jaringan retailnya: 

| No Toko       |     Omset     | 
| ------------- | ------------- |
|       1	|      63.2     |
|       2	|      66.5     |
|       3	|      62.4     |
|      ...      |       ...     |
|       70	|      77.7     |

Untuk bisa mengambil berbagai keputusan berdasarkan pada data di atas, manajer PT Maju Terus bermaksud menguji apakah data di atas berdistribusi normal atau tidak (dalam statistik wajib hukumnya).

Langkah-Langkah Perhitungan Langkah pertama adalah data OMSET tersebut harus diurutkan dari omset terkecil hingga omset terbesar. Langkah-langkahnya adalah sebagai berikut: 

1. Letakkan pointer pada sel B2, lalu sambil tetap menahan mouse, geser mouse hingga ke sel B71. Lalu lepaskan. 
2. Pilih menu Data, lalu pilih pilihan Sort 
3. Pilih pengurutan secara menaik (Ascending).
4. Tekan OK. 

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/Distribusi-Probabilitas1.svg)

Untuk melakukan uji normalitas, data tersebut perlu dilengkapi dengan membuat data Z secara teoritis dengan langkah-langkah sebagai berikut: 

1. Membuat kolom pada C pada Excel dengan "Order Value".
2. Mengisi Order Value: Pindahkan pointer pada sel C2, lalu ketik: = A2/71 Maka sel A2 menjadi: 1/71 atau 0,014 
3. Mengisi sel C3 sampai C71 dengan mengkopi rumus sel C2. 

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/Distribusi-Probabilitas2.svg)

4. Membuat kolom berisi nilai Z: Letakkan pointer pada sel D1, lalu ketik nilai Z untuk memberi judul sel D1. 
5. Nilai Z dihitung dari kolom Order Value dengan rumus: NORMSINV(probability) Dimana: Probability adalah nilai pada kolom order (lihat kolom C) 
6. Mengisi kolom nilai Z: Letakkan pointer pada sel D2, lalu ketik: =NORMSINV(C2) Yang berarti akan dihitung nilai Z untuk nilai probabilitas pada sel C2. 
7. Jika ditekan Enter, hasil yang diperoleh adalah -2,1949 yang berarti nilai standarisasi (z) adalah -2,1949. 
8. Mengisi sel D3 sampai D71 dengan mengkopi rumus sel D2. 

![](https://github.com/Bakti-Siregar/Statistik-Bisnis/blob/master/Images/Distribusi-Probabilitas3.svg)

Setelah data (omset toko pada kolom B) dan nilai Z teoritis untuk distribusi normal didapat, maka diuji normalitas dari data Omset dengan menggambar hubungan antara Omset (kolom B) dengan Z (kolom D) lewat menu Chart dari Excel. Langkah-langkahnya sebagai berikut: 

1. Pilih menu Insert, lalu pilih Chart, pilih As New Sheet. 
2. Tampak tampilan pengisian Chart Wizard, 
3. Pengisian Chart Wizard ada lima step. <br>
Step 1 meminta pengisian Range input, karena input ada pada kolom E (data Omset) dan kolom D (data nilai Z), maka ketik: D2:E71 Perhatikan tanda data OMSET yang digunakan pada kolom E. 
4. Tekan Next untuk melanjutkan ke step 2. 
5. Step 2 memilih tipe gambar (chart tipe). Pilih tipe XY(Scatter) lalu tekan next untuk melanjutkan step 3. 
6. Step selanjutnya meminta detail grafik XY. 
7. Step selanjutnya mengisi: Data Series: Isi dengan pilihan Column. Use First: isi dengan 1 untuk column karena dimulai dari kolom pertama. Use First: Isi dengan 1 Rows, karena data dimulai dari baris pertama. 
8. Tekan next. 
9. Step 5 berisi kelengkapan gambar, yaitu: Add a legend?, Chart title, Axis Tittle, Cateegory (X) Value (Y). 
10. Tekan finish. 
 
## Analisis Hasil 

Untuk langkah ini, perlu diperhatikan bentuk kurva yang dihasilkan, apabila kurva mendekati garis lurus. Maka, data bisa dikatakan berdistribusi normal. 

## Catatan:

Jika data sudah berdistribusi normal, maka kemudian dapat dilakukan analisa Statistik Inferensi. 


[**Proses Numerik**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/D~Proses-Numerik) **<<~>>** [**Estimasi Interval**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/F~Estimasi-Interval)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544
