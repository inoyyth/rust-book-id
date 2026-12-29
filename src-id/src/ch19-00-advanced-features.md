# Fitur Lanjutan

Sekarang Anda sudah mempelajari bagian-bagian yang paling sering digunakan dari
bahasa pemrograman Rust. Sebelum kita mengerjakan satu proyek lagi di Bab 20,
kita akan melihat beberapa aspek bahasa yang mungkin sesekali Anda temui,
tetapi mungkin tidak digunakan setiap hari. Anda dapat menggunakan bab ini
sebagai referensi ketika menemukan hal-hal yang belum dikenal. Fitur-fitur yang
dibahas di sini berguna dalam situasi yang sangat spesifik. Meskipun Anda
mungkin tidak sering menggunakannya, kami ingin memastikan Anda memahami
semua fitur yang ditawarkan oleh Rust.

Dalam bab ini, kita akan membahas:

* Unsafe Rust: cara memilih keluar dari beberapa jaminan Rust dan mengambil
  tanggung jawab untuk menjaga jaminan tersebut secara manual
* Trait lanjutan: associated type, parameter tipe default, sintaks terkualifikasi
  penuh (_fully qualified syntax_), supertrait, dan pola newtype dalam kaitannya
  dengan trait
* Tipe lanjutan: lebih lanjut tentang pola newtype, alias tipe (_type alias_),
  never type, dan tipe berukuran dinamis (_dynamically sized types_)
* Fungsi lanjutan dan closure: pointer fungsi (_function pointer_) dan
  mengembalikan closure
* Makro: cara mendefinisikan kode yang mendefinisikan lebih banyak kode pada
  waktu kompilasi

Ini adalah beragam fitur Rust dengan sesuatu yang berguna bagi semua orang! Mari
kita mulai!
