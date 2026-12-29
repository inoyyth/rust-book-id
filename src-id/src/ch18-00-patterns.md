# Pola dan Pencocokan

*Pola* adalah sintaks khusus di Rust untuk mencocokkan struktur suatu tipe, baik
yang kompleks maupun sederhana. Menggunakan pola bersama dengan ekspresi
`match` dan konstruk lainnya memberi Anda kendali lebih besar atas aliran
kontrol program. Sebuah pola terdiri dari beberapa kombinasi berikut:

* Literal
* Array, enum, struct, atau tuple yang didestrukturisasi
* Variabel
* Wildcard
* Placeholder

Beberapa contoh pola meliputi `x`, `(a, 3)`, dan `Some(Color::Red)`. Dalam
konteks tempat pola valid digunakan, komponen-komponen ini menggambarkan bentuk
data. Program kita kemudian mencocokkan nilai dengan pola tersebut untuk
menentukan apakah nilainya memiliki bentuk data yang tepat guna melanjutkan
eksekusi bagian kode tertentu.

Untuk menggunakan sebuah pola, kita membandingkannya dengan suatu nilai. Jika
pola tersebut cocok dengan nilainya, kita menggunakan bagian-bagian nilai
tersebut dalam kode kita. Ingat kembali ekspresi `match` di Bab 6 yang
menggunakan pola, seperti contoh mesin penyortir koin. Jika nilainya sesuai
dengan bentuk pola, kita dapat menggunakan bagian-bagian yang diberi nama. Jika
tidak, kode yang terkait dengan pola tersebut tidak akan dijalankan.

Bab ini merupakan referensi untuk segala hal yang berkaitan dengan pola. Kita
akan membahas tempat-tempat yang valid untuk menggunakan pola, perbedaan antara
pola *refutable* (dapat disanggah) dan *irrefutable* (tidak dapat disanggah),
serta berbagai jenis sintaks pola yang mungkin Anda temui. Di akhir bab ini,
Anda akan mengetahui cara menggunakan pola untuk mengekspresikan banyak konsep
dengan cara yang jelas.
