# Fitur Bahasa Fungsional: Iterator dan Closure

Desain Rust mengambil inspirasi dari banyak bahasa dan teknik yang sudah ada,
dan salah satu pengaruh yang signifikan adalah *pemrograman fungsional*
(*functional programming*). Pemrograman bergaya fungsional sering kali mencakup
penggunaan fungsi sebagai nilai dengan meneruskannya dalam argumen,
mengembalikannya dari fungsi lain, menetapkannya ke variabel untuk dieksekusi
nanti, dan sebagainya.

Pada bab ini, kita tidak akan memperdebatkan apa yang termasuk dan tidak
termasuk pemrograman fungsional, melainkan akan membahas beberapa fitur Rust
yang mirip dengan fitur di banyak bahasa yang sering disebut sebagai bahasa
fungsional.

Lebih spesifik lagi, kita akan membahas:

* *Closure*, konstruk mirip fungsi yang dapat Anda simpan dalam sebuah variabel
* *Iterator*, cara untuk memproses serangkaian elemen
* Cara menggunakan closure dan iterator untuk meningkatkan proyek I/O di Bab 12
* Performa closure dan iterator (Peringatan bocoran: keduanya lebih cepat dari
  yang mungkin Anda kira!)

Kita telah membahas beberapa fitur Rust lainnya, seperti pencocokan pola dan
enum, yang juga dipengaruhi oleh gaya fungsional. Karena menguasai closure dan
iterator adalah bagian penting dalam menulis kode Rust yang idiomatis dan
cepat, kita akan mendedikasikan seluruh bab ini untuk keduanya.
