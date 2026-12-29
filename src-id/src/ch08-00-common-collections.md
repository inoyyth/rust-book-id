# Koleksi Umum

Pustaka standar Rust menyertakan sejumlah struktur data yang sangat berguna yang
disebut *koleksi* (_collections_). Sebagian besar tipe data lainnya merepresentasikan
satu nilai spesifik, tetapi koleksi dapat menampung banyak nilai. Tidak seperti
tipe array dan tuple bawaan, data yang ditunjuk oleh koleksi ini disimpan di
heap, yang berarti jumlah datanya tidak perlu diketahui pada waktu kompilasi dan
dapat bertambah atau berkurang saat program berjalan. Setiap jenis koleksi
memiliki kemampuan dan biaya yang berbeda, dan memilih koleksi yang tepat untuk
situasi Anda saat ini adalah keterampilan yang akan Anda kembangkan seiring
waktu. Dalam bab ini, kita akan membahas tiga koleksi yang sangat sering
digunakan dalam program Rust:

* *Vector* memungkinkan Anda menyimpan sejumlah nilai dengan jumlah yang dapat
  berubah secara berdekatan satu sama lain.
* *String* adalah kumpulan karakter. Kita telah menyinggung tipe `String`
  sebelumnya, tetapi di bab ini kita akan membahasnya secara mendalam.
* *Hash map* memungkinkan Anda mengaitkan sebuah nilai dengan kunci tertentu.
  Ini adalah implementasi khusus dari struktur data yang lebih umum yang disebut
  *map*.

Untuk mempelajari jenis koleksi lain yang disediakan oleh pustaka standar,
lihat [dokumentasi][collections].

Kita akan membahas cara membuat dan memperbarui vector, string, dan hash map,
serta apa yang membuat masing-masing istimewa.

[collections]: ../std/collections/index.html
