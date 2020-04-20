Sebelum kita mempelajari Analisis Variansi (ANOVA), ada baiknya kita review terlebih dahulu Uji-F dan Uji-T. Kedua pengujian ini biasa digunakan dalam model **ANOVA** untuk melihat bagaimanakah pengaruh semua variabel bebasnya secara bersama-sama terhadap variabel terikatnya. Atau untuk menguji apakah model regresi yang kita buat baik/signifikan atau tidak baik/non signifikan. Dalam artikel ini dijelaskan menerapkan [Uji-F dan Uji-T](https://github.com/Bakti-Siregar/Statistik-Bisnis/raw/master/dataset/Uji-F%20dan%20Uji-T.xlsx) dalam penelitian. Jika suatu model dinyatakan signifikan maka model bisa digunakan untuk prediksi/peramalan, sebaliknya jika non/tidak signifikan maka **Model Regresi** tidak bisa digunakan untuk peramalan.

## Uji F

Pengujian ini dapat dilakukan dengan membandingkan F-hitung dengan F-tabel dalam Excel, jika F-hitung > dari F-tabel, (Ho di tolak Ha diterima).Dan sebaliknya jika F-hitung < F-tabel.

## Uji-T

Juga dikenal sebagai uji parsial, yaitu untuk menguji bagaimana pengaruh masing-masing variabel bebasnya secara sendiri-sendiri terhadap variabel terikatnya. Uji ini dapat dilakukan dengan mambandingkan T-hitung dengan T-tabel atau bisa diganti dengan Uji metode Stepwise.

Pertanyaannya, sebenarnya apakah yang dimaksud dengan Uji-F dan Uji-T tersebut? Di atas kita telah pelajari sebagian dari yang dimaksud untuk menjawab pertanyaan ini. Namun perlu saya jelaskan lagi bahwa sebenarnya Uji-F dan Uji-T itu tidak hanya sebatas dari apa yang telah dibahas di atas, dimana di atas membahas tentang Uji-F dan Uji-T dalam konteks analisis regresi linear. Namun dalam konteks yang lain, bisa jadi ada dalam berbagai jenis analisis, misalnya Uji ANOVA, ANCOVA, MANOVA juga terdapat nilai F. Dan pada uji beda 2 sampel berpasangan, yaitu paired t-test dan uji beda 2 sampel bebas, yaitu independen T-test, juga ada nilai T.

## Perbedaan Uji-F dan Uji-T

Jadi kesimpulannya: bahwa Uji-F adalah uji yang mengukur besarnya perbedaan variance antara kedua atau beberapa kelompok. Sedangkan Uji-T adalah uji yang mengukur perbedaan dua atau beberapa Mean antar kelompok.

Dalam Uji-F dikenal istilah F-hitung dan F-tabel dalam file Excel seperti yang telah dibahas di atas. F-hitung adalah nilai F hasil perhitungan analisis, yang kemudian nilainya akan dibandingkan dengan F-tabel pada Numerator dan Denumerator tertentu. Numerator disebut juga dengan Degree of Freedom 1, sedangkan Denumerator adalah Degree of Freedom 2. Misalnya pada Regresi Linear, Nilai Denumerator adalah jumlah sampel dikurangi jumlah variabel bebas dikurangi 1. Sedangkan nilai Numerator adalah jumlah variabel bebas. Untuk lebih jelasnya, silahkan pelajari tentang F-tabel dalam Excel.

Sama halnya dengan F-hitung, T-Tabel juga digunakan untuk mengukur tingkat signifikansi sebuah analisis. Namun bedanya, T-tabel tidak mengenal istilah Numerator dan Denumerator, yang ada hanyalah nilai T pada Degree Of Freedom tertentu. Misalnya pada Uji Paired T-test, Degree of Freedom sebesar jumlah observasi pada kedua kelompok. Sedangkan pada Independen T-test, degree of freedom adalah sebesar jumlah sampel.

## Analisis Variansi (ANOVA)

Membeli produk baru atau menguji teknik baru tetapi tidak yakin bagaimana itu bertentangan dengan alternatifnya? Ini adalah situasi yang terlalu akrab bagi kebanyakan dari kita. Sebagian besar opsi terdengar mirip satu sama lain sehingga memilih yang terbaik dari banyak kemungkinan merupakan tantangan yang tidak boleh dianggap sepele.

**Contoh:** Pertimbangkan seandainya kita memiliki tiga kemungkinan perawatan medis untuk diterapkan pada pasien dengan penyakit serupa. Setelah mendapatkan hasil tes, satu pendekatan adalah mengasumsikan bahwa perawatan yang membutuhkan waktu paling sedikit untuk menyembuhkan pasien adalah yang terbaik dibanding perawatan medis lainya. Bagaimana jika beberapa dari pasien ini sudah sembuh, atau jika ada obat lain yang ternyata mempengaruhi penyembuhan pasien? Untuk membuat keputusan yang percaya diri dan andal, tentu dibutuhkan bukti untuk mendukung pendekatan asumsi-asumsi yang ada. Di sinilah konsep ANOVA berperan.

Perlu saya tekankan bahwa Analisis Variansi dibagi menjadi dua bagian yakni One-Way Anova dan Two-Way Anova, untuk memahami lebih lanjut silahkan klik topik berikut: 

* [One-Way Anova]()
* [Two-Way Anova]()

## Multi-variate ANOVA (MANOVA) 

Sampai sekarang, kita membuat kesimpulan tentang kinerja siswa berdasarkan hanya satu tes. Mungkinkah ada kemungkinan bahwa perlakuan musik membantu meningkatkan hasil mata pelajaran seperti matematika tetapi akan mempengaruhi hasil yang merugikan untuk mata pelajaran teoritis seperti sejarah?

Bagaimana kita bisa yakin bahwa perawatan tidak akan bias dalam kasus seperti itu? Jadi sekali lagi, kita mengambil dua kelompok siswa yang dipilih secara acak dari kelas dan subjek masing-masing kelompok ke satu jenis lingkungan musik, yaitu, musik konstan dan tidak ada musik. Tetapi sekarang, coba kita berpikir untuk melakukan dua tes (matematika dan sejarah), bukan hanya satu. Dengan cara ini kita dapat yakin tentang bagaimana pengobatan akan bekerja untuk berbagai jenis mata pelajaran.

Kita dapat mengatakan bahwa satu IDV / faktor (musik) akan memengaruhi dua variabel dependen (skor matematika dan skor sejarah) sekarang. Masalah seperti ini muncul di bawah kasus multivarian dan teknik yang akan kita gunakan untuk menyelesaikannya dikenal sebagai MANOVA. Di sini, kami akan mengerjakan kasus spesifik yang disebut satu faktor MANOVA. Sekarang mari kita lihat bagaimana data kami terlihat:


[**Goodness of Fit**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/G~Goodness-of-Fit) **<<~>>** [**Metode Non-parametrik**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/I~Metode-Non-parametrik)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544