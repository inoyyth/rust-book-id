# Fitur Pemrograman Berorientasi Objek dari Rust

Pemrograman berorientasi objek (*object-oriented programming*, OOP) adalah cara
untuk memodelkan program. Objek sebagai konsep pemrograman diperkenalkan dalam
bahasa pemrograman Simula pada tahun 1960-an. Objek-objek tersebut memengaruhi
arsitektur pemrograman Alan Kay di mana objek saling mengirimkan pesan satu sama
lain. Untuk menggambarkan arsitektur ini, ia menciptakan istilah *pemrograman
berorientasi objek* pada tahun 1967. Banyak definisi yang saling bersaing
menjelaskan apa itu OOP, dan berdasarkan beberapa definisi tersebut Rust
bersifat berorientasi objek, tetapi berdasarkan definisi lainnya tidak. Dalam
bab ini, kita akan menjelajahi karakteristik tertentu yang umumnya dianggap
berorientasi objek dan bagaimana karakteristik tersebut diterjemahkan ke dalam
Rust yang idiomatik. Kami kemudian akan menunjukkan kepada Anda cara
mengimplementasikan pola desain berorientasi objek di Rust dan mendiskusikan
pertukaran (*trade-off*) dari melakukannya dibandingkan mengimplementasikan
solusi menggunakan beberapa keunggulan Rust sebagai gantinya.
