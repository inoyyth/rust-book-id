## Packages dan Crates

Bagian pertama dari sistem modul yang akan kita bahas adalah packages dan
crates.

Sebuah *crate* adalah jumlah kode terkecil yang dipertimbangkan oleh kompiler
Rust pada satu waktu. Bahkan jika Anda menjalankan `rustc` alih-alih `cargo` dan
meneruskan satu file kode sumber saja (seperti yang kita lakukan di bagian
“Menulis dan Menjalankan Program Rust” di Bab 1), kompiler menganggap file
tersebut sebagai sebuah crate. Crates dapat berisi modul, dan modul-modul
tersebut dapat didefinisikan dalam file lain yang ikut dikompilasi bersama
crate, seperti yang akan kita lihat di bagian selanjutnya.

Sebuah crate dapat hadir dalam salah satu dari dua bentuk: binary crate atau
library crate. *Binary crates* adalah program yang dapat Anda kompilasi menjadi
executable yang dapat Anda jalankan, seperti program baris perintah atau server.
Masing-masing harus memiliki fungsi bernama `main` yang menentukan apa yang
terjadi saat executable dijalankan. Semua crate yang telah kita buat sejauh ini
adalah binary crates.

*Library crates* tidak memiliki fungsi `main`, dan tidak dikompilasi menjadi
executable. Sebaliknya, mereka mendefinisikan fungsionalitas yang dimaksudkan
untuk dibagikan ke beberapa proyek. Sebagai contoh, crate `rand` yang kita
gunakan di [Bab 2][rand]<!-- ignore --> menyediakan fungsionalitas untuk
menghasilkan angka acak. Sebagian besar waktu ketika Rustacean menyebut “crate”,
yang mereka maksud adalah library crate, dan mereka menggunakan istilah “crate”
secara bergantian dengan konsep pemrograman umum “library”.

*Crate root* adalah file sumber tempat kompiler Rust memulai dan membentuk
modul akar (*root module*) dari crate Anda (kami akan menjelaskan modul secara
mendalam di bagian [“Mendefinisikan Modul untuk Mengontrol Ruang Lingkup dan
Privasi”][modules]<!-- ignore -->).

Sebuah *package* adalah bundel dari satu atau lebih crates yang menyediakan
serangkaian fungsionalitas. Sebuah package berisi file *Cargo.toml* yang
menjelaskan cara membangun crates tersebut. Cargo sebenarnya adalah sebuah
package yang berisi binary crate untuk alat baris perintah yang selama ini Anda
gunakan untuk membangun kode Anda. Package Cargo juga berisi library crate yang
menjadi dependensi binary crate tersebut. Proyek lain dapat bergantung pada
library crate Cargo untuk menggunakan logika yang sama dengan yang digunakan
oleh alat baris perintah Cargo.

Sebuah package dapat berisi sebanyak mungkin binary crate yang Anda inginkan,
tetapi paling banyak hanya satu library crate. Sebuah package harus berisi
setidaknya satu crate, baik itu library crate maupun binary crate.

Mari kita telusuri apa yang terjadi saat kita membuat sebuah package. Pertama,
kita masukkan perintah `cargo new`:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Setelah kita menjalankan `cargo new`, kita menggunakan `ls` untuk melihat apa
yang dibuat oleh Cargo. Di direktori proyek, terdapat file *Cargo.toml*, yang
memberi kita sebuah package. Ada juga direktori *src* yang berisi *main.rs*.
Buka *Cargo.toml* di editor teks Anda, dan perhatikan bahwa tidak ada penyebutan
*src/main.rs*. Cargo mengikuti konvensi bahwa *src/main.rs* adalah crate root
dari binary crate dengan nama yang sama dengan package. Demikian pula, Cargo
mengetahui bahwa jika direktori package berisi *src/lib.rs*, maka package
tersebut berisi library crate dengan nama yang sama dengan package, dan
*src/lib.rs* adalah crate root-nya. Cargo meneruskan file crate root ke `rustc`
untuk membangun library atau binary.

Di sini, kita memiliki sebuah package yang hanya berisi *src/main.rs*, yang
berarti package ini hanya berisi satu binary crate bernama `my-project`. Jika
sebuah package berisi *src/main.rs* dan *src/lib.rs*, package tersebut memiliki
dua crates: sebuah binary dan sebuah library, keduanya dengan nama yang sama
dengan package. Sebuah package dapat memiliki beberapa binary crate dengan
menempatkan file di dalam direktori *src/bin*: setiap file akan menjadi binary
crate terpisah.

[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#menghasilkan-nomor-acak
