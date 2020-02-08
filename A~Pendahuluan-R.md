Pada bab ini kita akan mencoba memahami konsep dasar penggunaan R. Materi yang akan dibahas adalah sebagai Berikut: 

* [Operasi Aljabar](https://www.advernesia.com/blog/matematika/operasi-hitung/)
* [Hukum Asosiatif, Komutatif dan Distributif](https://idschool.net/smp/operasi-hitung-bentuk-aljabar/)
* [Tipe Data]()
* [Vektor]()
* [Matriks]()
* [List (Vector yang berisi Data)]()
* [Data Frame (Kumpulan List atau Dataset)]()

# Operasi Aljabar

Setelah anda membuka R di PC anda, ada konsol yang menunggu input dengan simbol (>), Anda dapat memasukkan angka dan melakukan perhitungan seperti terlihat berikut ini:

![Konsol R](https://raw.githubusercontent.com/Bakti-Siregar/Statistik-Bisnis/master/Images/Konsol-R.svg)

Operasi hitung bilangan pada dasarnya dibedakan menjadi 4 jenis operasi hitung dasar. Keempat operasi hitung dasar bilangan tersebut disebut operasi aritmatika. Terdapat juga 3 operasi hitung lain yang sering digunakan yaitu perpangkatan, akar, dan tanda kurung. Berikut digunakan bilangan bulat sebagai contoh dari operasi hitung tersebut didalam **R**,

| Operasi Aljabar|  Koding R   |      Contoh          |  Hasil   |
|:--------------:|:-----------:|:--------------------:| :-------:|
| Penjumlahan    |     +       |        3+2           |    5     |
| Pengurangan    |     -       |        3-2           |    1     |
| Perkalian      |     *       |        3*2           |    6     |
| Pembagian      |     /       |        3/2           |    1.5   |
| Tanda Kurung   |    ()       |  (7 + 8) × (4 - 2)   |   15 × 2 |
| Perpangkatan   |     ^       |          3^2         |   3x3x3  |
| Operasi Akar   |   sqrt()    |sqrt(9) atau (9)^(1/2)|     3    |  

# Hukum Asosiatif, Komutatif dan Distributif

Operasi hitung bentuk aljabar dapat berupa perkalian satu suku dengan dua suku, perkalian dua suku dengan dua suku dua, pembagian bentuk aljabar, dan perpangkatan bentuk aljabar. Sebelum memahami lebih jauh tentang operasi hitung bentuk aljabar, perlu dipahami tiga sifat berikut:

| Hukum          |     Koding R     | 
|:--------------:|:----------------:|
| Asosiatif      |    a+b = b+a     | 
| Komutatif      | (a+b)+c = a+(b+c)|
| Distributif    | a(b+c) = ab+ac   |    

# Tipe Data

Ada beberapa tipe data dalam R yang sering terjadi dalam perhitungan R. Meskipun tampaknya sepele, tipe data terkadang dapat membuat kita kesulitan dalam mengolah data. Oleh karena itu, kita akan mencoba memahaminya lebih baik dengan eksperimen langsung dengan kode R.

## Numerik

Nilai desimal disebut angka dalam R. Ini adalah tipe data komputasi secara default. Jika kita menetapkan nilai desimal ke variabel x sebagai berikut, x akan bertipe numerik.

```
x = 10.5           # definisikan nilai x 
x                  # print nilai dari x , bisa juga dengan menggunakan "print(x)"
class(x)           # check jenis kelas x
```
Selain itu, bahkan jika kita menetapkan bilangan bulat ke variabel y, itu masih disimpan sebagai nilai numerik.

```
k = 1              # definisikan nilai y 
k                  # print nilai dari y 
class(k)           # check jenis kelas y
```



[**Home**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki) **<<~>>** [**Data Kualitatif**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/B~Data-Kualitatif)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544
