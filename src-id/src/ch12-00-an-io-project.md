# Projek I/O: Membangun Program Baris Perintah

Bab ini merupakan rangkuman dari berbagai keterampilan yang telah Anda pelajari
sejauh ini sekaligus eksplorasi beberapa fitur pustaka standar lainnya. Kita
akan membangun alat baris perintah (_command line tool_) yang berinteraksi
dengan file serta input/output baris perintah untuk mempraktikkan beberapa
konsep Rust yang kini sudah Anda kuasai.

Kecepatan, keamanan, keluaran biner tunggal (_single binary output_), dan
dukungan lintas platform menjadikan Rust bahasa yang ideal untuk membuat alat
baris perintah. Oleh karena itu, untuk proyek kita, kita akan membuat versi
kita sendiri dari alat pencarian baris perintah klasik `grep` (**g**lobally
search a **r**egular **e**xpression and **p**rint). Dalam kasus penggunaan yang
paling sederhana, `grep` mencari suatu string tertentu di dalam file tertentu.
Untuk melakukannya, `grep` menerima jalur file (_file path_) dan sebuah string
sebagai argumennya. Kemudian `grep` membaca file tersebut, menemukan
baris-baris di dalamnya yang berisi argumen string tersebut, dan mencetak
baris-baris itu.

Sepanjang pembahasan, kita juga akan menunjukkan cara membuat alat baris
perintah kita memanfaatkan fitur terminal yang digunakan oleh banyak alat baris
perintah lainnya. Kita akan membaca nilai _environment variable_ agar pengguna
dapat mengonfigurasi perilaku alat kita. Kita juga akan mencetak pesan
kesalahan ke aliran konsol _standard error_ (`stderr`) alih-alih _standard
output_ (`stdout`), sehingga, misalnya, pengguna dapat mengarahkan output yang
berhasil ke sebuah file sambil tetap melihat pesan kesalahan di layar.

Salah satu anggota komunitas Rust, Andrew Gallant, telah menciptakan versi
`grep` yang berfitur lengkap dan sangat cepat bernama `ripgrep`. Sebagai
perbandingan, versi kita akan cukup sederhana, namun bab ini akan memberi Anda
pengetahuan dasar yang dibutuhkan untuk memahami proyek dunia nyata seperti
`ripgrep`.

Proyek `grep` kita akan menggabungkan sejumlah konsep yang telah Anda pelajari
sejauh ini:

* Mengorganisasi kode (menggunakan apa yang Anda pelajari tentang modul di [Bab
  7][ch7]<!-- ignore -->)
* Menggunakan vector dan string (koleksi, [Bab 8][ch8]<!-- ignore -->)
* Menangani kesalahan ([Bab 9][ch9]<!-- ignore -->)
* Menggunakan trait dan lifetime jika diperlukan ([Bab 10][ch10]<!-- ignore
  -->)
* Menulis tes ([Bab 11][ch11]<!-- ignore -->)

Kita juga akan memperkenalkan closure, iterator, dan objek trait secara
singkat, yang akan dibahas secara mendetail di Bab [13][ch13]<!-- ignore --> dan
[17][ch17]<!-- ignore -->.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch17]: ch17-00-oop.html
