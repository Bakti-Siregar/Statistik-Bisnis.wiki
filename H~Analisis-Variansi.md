Sebelum kita mempelajari Analisis Variansi (ANOVA), ada baiknya kita review terlebih dahulu Uji-F dan Uji-T. Kedua pengujian ini biasa digunakan dalam model **ANOVA** untuk melihat bagaimanakah pengaruh semua variabel bebasnya secara bersama-sama terhadap variabel terikatnya. Atau untuk menguji apakah model regresi yang kita buat baik/signifikan atau tidak baik/non signifikan. Dalam artikel ini dijelaskan menerapkan Uji-F dan Uji-T dalam penelitian. Jika suatu model dinyatakan signifikan maka model bisa digunakan untuk prediksi/peramalan, sebaliknya jika non/tidak signifikan maka **Model Regresi** tidak bisa digunakan untuk peramalan.

## Uji F

Pengujian ini dapat dilakukan dengan membandingkan F-hitung dengan F-tabel dalam Excel, jika F-hitung > dari F-tabel, (Ho di tolak Ha diterima).Dan sebaliknya jika F-hitung < F-tabel.

## Uji-T

Juga dikenal sebagai uji parsial, yaitu untuk menguji bagaimana pengaruh masing-masing variabel bebasnya secara sendiri-sendiri terhadap variabel terikatnya. Uji ini dapat dilakukan dengan mambandingkan T-hitung dengan T-tabel atau bisa diganti dengan Uji metode Stepwise.

Pertanyaannya, sebenarnya apakah yang dimaksud dengan Uji-F dan Uji-T tersebut? Di atas kita telah pelajari sebagian dari yang dimaksud untuk menjawab pertanyaan ini. Namun perlu saya jelaskan lagi bahwa sebenarnya Uji-F dan Uji-T itu tidak hanya sebatas dari apa yang telah dibahas di atas, dimana di atas membahas tentang Uji-F dan Uji-T dalam konteks analisis regresi linear. Namun dalam konteks yang lain, bisa jadi ada dalam berbagai jenis analisis, misalnya Uji ANOVA, ANCOVA, MANOVA juga terdapat nilai F. Dan pada uji beda 2 sampel berpasangan, yaitu paired t-test dan uji beda 2 sampel bebas, yaitu independen T-test, juga ada nilai T.

## [Perbedaan Uji-F dan Uji-T](https://github.com/Bakti-Siregar/Statistik-Bisnis/raw/master/dataset/Uji-F%20dan%20Uji-T.xlsx)

Jadi kesimpulannya: bahwa Uji-F adalah uji yang mengukur besarnya perbedaan variance antara kedua atau beberapa kelompok. Sedangkan Uji-T adalah uji yang mengukur perbedaan dua atau beberapa Mean antar kelompok.

Dalam Uji-F dikenal istilah F-hitung dan F-tabel dalam file Excel seperti yang telah dibahas di atas. F-hitung adalah nilai F hasil perhitungan analisis, yang kemudian nilainya akan dibandingkan dengan F-tabel pada Numerator dan Denumerator tertentu. Numerator disebut juga dengan Degree of Freedom 1, sedangkan Denumerator adalah Degree of Freedom 2. Misalnya pada Regresi Linear, Nilai Denumerator adalah jumlah sampel dikurangi jumlah variabel bebas dikurangi 1. Sedangkan nilai Numerator adalah jumlah variabel bebas. Untuk lebih jelasnya, silahkan pelajari tentang F-tabel dalam Excel.

Sama halnya dengan F-hitung, T-Tabel juga digunakan untuk mengukur tingkat signifikansi sebuah analisis. Namun bedanya, T-tabel tidak mengenal istilah Numerator dan Denumerator, yang ada hanyalah nilai T pada Degree Of Freedom tertentu. Misalnya pada Uji Paired T-test, Degree of Freedom sebesar jumlah observasi pada kedua kelompok. Sedangkan pada Independen T-test, degree of freedom adalah sebesar jumlah sampel.

## [Analisis Variansi (ANOVA)](https://github.com/Bakti-Siregar/Statistik-Bisnis/raw/master/dataset/ANOVA.xlsx)

Anova adalah sebuah analisis statistik yang menguji perbedaan rerata antar grup. Grup disini bisa berarti kelompok atau jenis perlakuan. Anova ditemukan dan diperkenalkan oleh seorang ahli statistik bernama Ronald Fisher.

Anova merupakan singkatan dari Analysis of variance. Merupakan prosedur uji statistik yang mirip dengan t-test. Namun kelebihan dari Anova adalah dapat menguji perbedaan lebih dari dua kelompok. Berbeda dengan independent sample t-test yang hanya bisa menguji perbedaan rerata dari dua kelompok saja.

Kegunaan Anova
Anova digunakan sebagai alat analisis untuk menguji hipotesis penelitian yang mana menilai adakah perbedaan rerata antara kelompok. Hasil akhir dari analisis ANOVA adalah nilai F-test atau F-hitung. Nilai F Hitung ini yang nantinya akan dibandingkan dengan nilai pada tabel-f. Jika nilai f hitung lebih dari f-tabel, maka dapat disimpulkan bahwa menerima H1 dan menolak H0 atau yang berarti ada perbedaan bermakna rerata pada semua kelompok.

Analisis ANOVA sering digunakan pada penelitian eksperimen dimana terdapat beberapa perlakuan. Peneliti ingin menguji, apakah ada perbedaan bermakna antar perlakuan tersebut.

**Contoh:** Pertimbangkan seandainya kita memiliki tiga kemungkinan perawatan medis untuk diterapkan pada pasien dengan penyakit serupa. Setelah mendapatkan hasil tes, satu pendekatan adalah mengasumsikan bahwa perawatan yang membutuhkan waktu paling sedikit untuk menyembuhkan pasien adalah yang terbaik dibanding perawatan medis lainya. Bagaimana jika beberapa dari pasien ini sudah sembuh, atau jika ada obat lain yang ternyata mempengaruhi penyembuhan pasien? Untuk membuat keputusan yang percaya diri dan andal, tentu dibutuhkan bukti untuk mendukung pendekatan asumsi-asumsi yang ada. Di sinilah konsep ANOVA berperan.

Perlu saya tekankan bahwa Analisis Variansi dibagi menjadi dua bagian yakni One-Way Anova dan Two-Way Anova. 

<br>

[**Goodness of Fit**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/G~Goodness-of-Fit) **<< Sebelumnya ~ Selanjutnya >>** [**Multivariat ANOVA**](https://github.com/Bakti-Siregar/Statistik-Bisnis/wiki/I~Multivariat-ANOVA)

# Penulis:
Bakti Siregar, M.Sc <br>
Email : siregarbakti@gmail.com / siregar.bakti@matanauniversity.ac.id <br>
No.Whatsapp: 081369552544