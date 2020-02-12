Pada bab ini kita akan mencoba memahami konsep dasar penggunaan R. Materi yang akan dibahas adalah sebagai berikut: 

![Pendahuluan R](https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/Images/Pendahuluan-R.svg)

# 1. Operasi Aljabar

Setelah anda membuka R di PC anda, ada konsol yang menunggu input dengan simbol (>), Anda dapat memasukkan angka dan melakukan perhitungan seperti terlihat berikut ini:

![Konsol R](https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/Images/Konsol-R.svg)

Operasi hitung bilangan pada dasarnya dibedakan menjadi 4 jenis operasi hitung dasar. Keempat operasi hitung dasar bilangan tersebut disebut operasi aritmatika. Terdapat juga 3 operasi hitung lain yang sering digunakan yaitu perpangkatan, akar, dan tanda kurung. Berikut digunakan bilangan bulat sebagai contoh dari operasi hitung tersebut didalam **R**,

| Operasi Aljabar|  Koding R   |      Contoh          |  Hasil   |
|:--------------:|:-----------:|:--------------------:| :-------:|
| Penjumlahan    |     +       |        3+2           |    5     |
| Pengurangan    |     -       |        3-2           |    1     |
| Perkalian      |     *       |        3*2           |    6     |
| Pembagian      |     /       |        3/2           |    1.5   |
| Tanda Kurung   |    ()       |      (7+8)×(4-2)      |   15×2  |
| Perpangkatan   |     ^       |          3^2         |   3x3    |
| Operasi Akar   |   sqrt()    |sqrt(9) atau (9)^(1/2)|     3    |  

Operasi hitung bentuk aljabar dapat berupa perkalian satu suku dengan dua suku, perkalian dua suku dengan dua suku dua, pembagian bentuk aljabar, dan perpangkatan bentuk aljabar. Sebelum memahami lebih jauh tentang operasi hitung bentuk aljabar, perlu dipahami tiga sifat berikut:

| Hukum          |     Koding R     | 
|:--------------:|:----------------:|
| Asosiatif      |    a+b = b+a     | 
| Komutatif      | (a+b)+c = a+(b+c)|
| Distributif    | a(b+c) = ab+ac   |    

# 2. Tipe Data

Ada beberapa tipe data dalam R yang sering terjadi dalam perhitungan R. Meskipun tampaknya sepele, tipe data terkadang dapat membuat kita kesulitan dalam mengolah data. Oleh karena itu, kita akan mencoba memahaminya lebih baik dengan eksperimen langsung dengan kode R.

## 2.1 Numerik (numeric)

Nilai desimal disebut angka dalam R. Ini adalah tipe data komputasi secara default. Jika kita menetapkan nilai desimal ke variabel x sebagai berikut, x akan bertipe numerik.

```
x = 12.5               # definisikan nilai x 
x                      # print nilai dari x , bisa juga dengan menggunakan "print(x)"
class(x)               # check jenis kelas x
```
Selain itu, bahkan jika kita menetapkan bilangan bulat ke variabel y, itu masih disimpan sebagai nilai numerik.

```
y = 5                  # definisikan nilai y 
y                      # print nilai dari y 
class(y)               # check jenis kelas y
is.integer(y)          # apakah y integer (bilangan bulat)?
```
Fakta bahwa y bukan bilangan bulat dapat dikonfirmasi dengan fungsi "is.integer". Kita akan membahas cara membuat bilangan bulat di bagian berikutnya tentang jenis [bilangan bulat]().

## 2.2 Bilangan bulat (integer)

Untuk membuat variabel integer di R, kami memanggil fungsi integer. Kita dapat yakin bahwa y memang bilangan bulat dengan menerapkan fungsi is.integer.

```
y = as.integer(3)      # definisikan nilai y sebagai integer
y                      # print nilai dari y 
class(y)               # check jenis kelas y
is.integer(y)          # apakah y bilangan integer?
y = 3L                 # kita juga dapat mendeklarasikan integer dengan menambahkan akhiran L
is.integer(y)          # apakah y bilangan integer? 
as.integer(3.14)       # memaksa nilai numerik menjadi integer
as.integer("5.27")     # memaksa string desimal menjadi integer
as.integer("Joe")      # memaksa string non-desimal 
```

Seringkali, berguna untuk melakukan aritmatika pada nilai-nilai logis. Sama seperti bahasa C, TRUE memiliki nilai 1, sedangkan FALSE memiliki nilai 0.

```
as.integer(TRUE)        # nilai numerik dari TRUE
as.integer(FALSE)       # nilai numerik dari FALSE 
```

## 2.3 Kompleks (complex)

Nilai kompleks dalam R didefinisikan melalui nilai imajiner murni i.

```
z = 1 + 2i              # membuat bilangan kompleks
z                       # print nilai dari z 
class(z)                # check jenis kelas z 
sqrt(−1)                # Ini memberikan kesalahan karena −1 bukan nilai kompleks
sqrt(−1+0i)             # akar kuadrat dari −1 + 0i
sqrt(as.complex(−1))    # memaksa menjadi nilai komplex
```

## 2.4 Logis (logical)

Nilai logis sering digunakan untuk melihat perbandingan antar variabel.

```
x = 1; y = 2            # nilai sampel
z = x > y               # is x larger than y? 
z                       # print the logical value 
class(z)                # print the class name of z 

# Operasi logis standar adalah "&" (and), "|" (or), and "!" (negation).

u = TRUE; v = FALSE 
u & v                   # u AND v 
u | v                   # u OR v 
!u                      # negasi dari u 
```

## 2.5 Karakter (character)

Objek karakter digunakan untuk merepresentasikan nilai string dalam R. Kita dapat mengonversi objek menjadi nilai karakter dengan fungsi as.character ():

```
x = as.character(3.14)  # definisikan bilangan bilat menjadi string
x                       # cetak string karakter
class(x)                # check jenis kelas x
fname = "Joe";         
lname = "Smith" 
paste(fname, lname)     # Dua nilai karakter dapat digabungkan dengan fungsi tempel
```
Namun, seringkali lebih mudah untuk membuat string yang dapat dibaca dengan fungsi sprintf, yang memiliki sintaks bahasa C.

```
sprintf("%s has %d dollars", "Sam", 100)         # penerapan fungsi sprintf
sub("little", "big", "Mary has a little lamb.")  # penerapan fungsi sub 
help("sub")                                      # melihat bantuan dokumentasi
```

# 3. Vektor (vector)

Vektor adalah urutan elemen data dengan tipe dasar yang sama. Anggota dalam vektor secara resmi disebut komponen. Namun demikian, kita hanya akan menyebut vector sebagai anggota dalam tulisan ini. Berikut ini adalah koding yang sangat penting untuk dipelajari.

```
x= c(2,3,5)                                      # vektor yang berisi tiga nilai numerik 2, 3 dan 5.
y= c(TRUE,FALSE,TRUE,FALSE,FALSE)                # vektor yang berisi nilai-nilai logis
kombinasi = c(x,y)                               # kombinasi vector (mengabungkan)
z= c ("aa", "bb", "cc", "dd", "ee")              # vektor dapat berisi string karakter.
z[4]                                             # mengambil (index) data pada posisi ke 4
z[-4]                                            # menghapus data pada posisi ke 4
z[c(2, 3)]                                       # mengambil data pada posisi 2 dan 3
z[2:4]                                           # mengambil data pada interval 2 hingga 4
z[c(2, 3, 3)]                                    # duplikat data 
length(z)                                        # untuk menghitung berapa banyak data
```

## 3.1 Aritmatika Vektor 

Operasi aritmatika vektor dilakukan anggota-demi-anggota, mis., Sesuai arah anggota. Sebagai contoh, misalkan kita memiliki dua vektor a dan b.

```
a = c(1, 3, 5, 7)                                # definisikan vektor a
b = c(1, 2, 4, 8)                                # definisikan vektor b
5 * a                                            # perkalian skalar vektor
a + b                                            # penjumlahan 
a - b                                            # pengurangan 
a * b                                            # perkalian   
a / b                                            # pembagian     
```
## 3.2 Daur Ulang Vector

Jika dua vektor memiliki panjang yang tidak sama, yang lebih pendek akan didaur ulang agar sesuai dengan vektor yang lebih panjang. Misalnya, vektor berikut u dan v memiliki panjang yang berbeda, dan **jumlah, kurang, kali, bagi dan perpangkatannya** akan dihitung dengan nilai daur ulang dari vektor pendek u.

```
u = c(10, 20, 30)                                # definisikan vektor u
v = c(1, 2, 3, 4, 5, 6, 7, 8, 9)                 # definisikan vektor v
u + v                                            # penjumalah u dan v akan didaur ulang
```
# 4. Matriks (Matrix) 

Matriks adalah kumpulan elemen data yang disusun dalam tata letak persegi dua dimensi. Untuk membentuk matriks dengan menggunakan R perhatikan koding berikut:

```
A = matrix( c(1, 2, 3, 4, 5, 6),                 # semua elemen yang akan dibentuk menjadi matriks
               nrow=2,                           # tentukan jumlah barisnya 
               ncol=3,                           # tentukan jumlah kolomnya
               byrow = TRUE)                     # isi matriks tersebut berdasarkan baris
A                                                # print matriks yang dibentuk
A[2, 3]                                          # ambil data matriks A pada baris 2 dan kolom 3
A[ ,c(1,3)]                                      # ambil data kolom 1 dan 3
```

Jika anda menetapkan/mengganti nama ke baris dan kolom suatu matriks, maka dengan mudah anda dapat mengakses elemen tersebut dengan nama saja.

```
dimnames(A) = list( 
              c("baris1", "baris2"),             # ganti nama baris matriks A
              c("kolom1", "kolom2", "kolom3"))   # ganti nama kolom matriks A
A                                                # print A 
A["baris2", "kolom3"]                            # elemen di baris ke-2, kolom ke-3
t(A)                                             # transpose A (baris menjadi kolom)
cbind(A, A)                                      # kombinasikan matriks berdasarkan kolom    
rbind(A, A)                                      # kombinasikan matriks berdasarkan baris     
c(A)                                             # mendekonstruksi matriks dengan menerapkan fungsi c
```

# 5. List (Vector Data)

List adalah vektor generik yang berisi objek lain. Misalnya, variabel x berikut adalah daftar yang berisi salinan tiga vektor a, b, dan c.

```
a = c(2, 3, 5) 
b = c("aa", "bb", "cc", "dd", "ee") 
c = c(TRUE, FALSE, TRUE, FALSE, FALSE) 
x = list(n, s, b)                                # x berisi salinan a, b, dan c
x[2]                                             # slice berisi anggota kedua x
x[[2]][1] = "zz"                                 # kita dapat mengubah kontennya secara langsung
b                                                # check elemen pada b tidak berubah
```

# 6. Data Frame (Dataset)

Data Frame digunakan untuk menyimpan tabel data. Ini adalah daftar vektor dengan panjang yang sama. Sebagai contoh, variabel df berikut adalah bingkai data yang berisi tiga vektor a, b, c.

```
a = c(2, 3, 5) 
b = c("aa", "bb", "cc") 
c = c(TRUE, FALSE, TRUE) 
df = data.frame(a, b, c)                         # df adalah sebuah dataframe
df[3,2]                                          # ambil df pada baris 3 dan kolom 3 
```
Berbicara tentang data frame lebih dalam akan dibahas pada pebahasan Statistik Bisnis Lanjut. Untuk mengintip materinya silahkan klik [disini](https://github.com/Bakti-Siregar/Metodologi_Penelitian/wiki/B.-Interface-Data).


[**Home**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki) **<<~>>** [**Data Kualitatif**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/B~Data-Kualitatif)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544


```{r quiz6, echo=FALSE}
quiz(caption = "Soal No.6",
  question("Bagaimana cara menuliskan **10000 tambah 4321 dibagi 2** di dalam R?",
  answer("10000+4321/2"),
  answer("(10000+4321);2"),
  answer("10000+4321:2"),
  answer("(10000+4321)/2",correct = TRUE),
  correct = "Waooo, luar bias.",
  type = "multiple",
  incorrect = "OMG, ampunilah Hambamu salah lagi",
  submit_button = "Simpan Jawaban",
  random_answer_order = TRUE
  )
)
```