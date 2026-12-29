## Membawa Jalur ke Cakupan dengan Kata Kunci `use`

Harus menuliskan jalur lengkap untuk memanggil fungsi dapat terasa merepotkan
dan berulang. Pada Daftar 7-7, baik kita memilih jalur absolut maupun jalur
relatif ke fungsi `add_to_waitlist`, setiap kali kita ingin memanggil
`add_to_waitlist`, kita juga harus menuliskan `front_of_house` dan `hosting`.
Untungnya, ada cara untuk menyederhanakan proses ini: kita dapat membuat jalan
pintas ke suatu jalur dengan kata kunci `use` sekali saja, lalu menggunakan
nama yang lebih pendek di mana saja di dalam cakupan tersebut.

Pada Daftar 7-11, kita membawa modul `crate::front_of_house::hosting` ke dalam
cakupan fungsi `eat_at_restaurant` sehingga kita hanya perlu menuliskan
`hosting::add_to_waitlist` untuk memanggil fungsi `add_to_waitlist` di dalam
`eat_at_restaurant`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

<span class="caption">Daftar 7-11: Membawa modul ke dalam cakupan dengan
`use`</span>

Menambahkan `use` dan sebuah jalur dalam suatu cakupan mirip dengan membuat
tautan simbolik (*symbolic link*) di sistem file. Dengan menambahkan
`use crate::front_of_house::hosting` di crate root, `hosting` sekarang menjadi
nama yang valid di cakupan tersebut, seolah-olah modul `hosting` telah
didefinisikan di crate root. Jalur yang dibawa ke dalam cakupan dengan `use`
juga memeriksa privasi, sama seperti jalur lainnya.

Perhatikan bahwa `use` hanya membuat jalan pintas untuk cakupan tertentu tempat
`use` tersebut berada. Daftar 7-12 memindahkan fungsi `eat_at_restaurant` ke
dalam modul anak baru bernama `customer`, yang merupakan cakupan yang berbeda
dari pernyataan `use`, sehingga tubuh fungsi tersebut tidak akan terkompilasi:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

<span class="caption">Daftar 7-12: Pernyataan `use` hanya berlaku di cakupan
tempat ia berada</span>

Kesalahan kompiler menunjukkan bahwa jalan pintas tersebut tidak lagi berlaku
di dalam modul `customer`:

```console
{{#include ../../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

Perhatikan bahwa ada juga peringatan bahwa `use` tersebut tidak lagi digunakan
dalam cakupannya! Untuk memperbaiki masalah ini, pindahkan `use` ke dalam modul
`customer` juga, atau rujuk jalan pintas di modul induk dengan `super::hosting`
di dalam modul anak `customer`.

### Membuat Jalur `use` yang Idiomatik

Pada Daftar 7-11, Anda mungkin bertanya-tanya mengapa kita menuliskan
`use crate::front_of_house::hosting` lalu memanggil `hosting::add_to_waitlist`
di dalam `eat_at_restaurant` alih-alih menuliskan jalur `use` hingga ke fungsi
`add_to_waitlist` untuk mencapai hasil yang sama, seperti pada Daftar 7-13.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

<span class="caption">Daftar 7-13: Membawa fungsi `add_to_waitlist` ke dalam
cakupan dengan `use`, yang tidak idiomatik</span>

Meskipun Daftar 7-11 dan Daftar 7-13 sama-sama menyelesaikan tugas yang sama,
Daftar 7-11 adalah cara yang idiomatik untuk membawa fungsi ke dalam cakupan
dengan `use`. Membawa modul induk fungsi ke dalam cakupan dengan `use` berarti
kita harus menyebutkan modul induk saat memanggil fungsi tersebut. Menyebutkan
modul induk saat memanggil fungsi membuat jelas bahwa fungsi tersebut tidak
didefinisikan secara lokal sambil tetap meminimalkan pengulangan jalur lengkap.
Kode pada Daftar 7-13 tidak jelas mengenai di mana `add_to_waitlist`
didefinisikan.

Di sisi lain, saat membawa struct, enum, dan item lain ke dalam cakupan dengan
`use`, menentukan jalur lengkap adalah cara yang idiomatik. Daftar 7-14
menunjukkan cara idiomatik untuk membawa struct `HashMap` dari pustaka standar
ke dalam cakupan sebuah binary crate.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

<span class="caption">Daftar 7-14: Membawa `HashMap` ke dalam cakupan dengan
cara yang idiomatik</span>

Tidak ada alasan kuat di balik idiom ini: ini hanyalah konvensi yang telah
berkembang, dan orang-orang sudah terbiasa membaca dan menulis kode Rust
dengan cara ini.

Pengecualian untuk idiom ini adalah jika kita membawa dua item dengan nama yang
sama ke dalam cakupan dengan pernyataan `use`, karena Rust tidak mengizinkan
hal itu. Daftar 7-15 menunjukkan cara membawa dua tipe `Result` ke dalam cakupan
yang memiliki nama sama tetapi modul induk yang berbeda, serta cara merujuknya.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

<span class="caption">Daftar 7-15: Membawa dua tipe dengan nama yang sama ke
dalam cakupan yang sama mengharuskan penggunaan modul induknya.</span>

Seperti yang dapat Anda lihat, menggunakan modul induk membedakan kedua tipe
`Result` tersebut. Jika sebaliknya kita menuliskan `use std::fmt::Result` dan
`use std::io::Result`, kita akan memiliki dua tipe `Result` di cakupan yang
sama dan Rust tidak akan tahu mana yang kita maksud saat kita menggunakan
`Result`.

### Memberikan Nama Baru dengan Kata Kunci `as`

Ada solusi lain untuk masalah membawa dua tipe dengan nama yang sama ke dalam
cakupan yang sama dengan `use`: setelah jalur, kita dapat menentukan `as` dan
nama lokal baru, atau _alias_, untuk tipe tersebut. Daftar 7-16 menunjukkan cara
lain untuk menulis kode pada Daftar 7-15 dengan mengganti nama salah satu dari
dua tipe `Result` menggunakan `as`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

<span class="caption">Daftar 7-16: Mengganti nama tipe saat dibawa ke dalam
cakupan dengan kata kunci `as`</span>

Pada pernyataan `use` kedua, kita memilih nama baru `IoResult` untuk tipe
`std::io::Result`, yang tidak akan berkonflik dengan `Result` dari `std::fmt`
yang juga telah kita bawa ke dalam cakupan. Daftar 7-15 dan Daftar 7-16
sama-sama dianggap idiomatik, jadi pilihannya terserah Anda!

### Mengekspor Ulang Nama dengan `pub use`

Ketika kita membawa sebuah nama ke dalam cakupan dengan kata kunci `use`, nama
yang tersedia di cakupan baru tersebut bersifat privat. Agar kode yang memanggil
kode kita dapat merujuk ke nama tersebut seolah-olah nama itu telah didefinisikan
di cakupan kode tersebut, kita dapat menggabungkan `pub` dan `use`. Teknik ini
disebut _pengeksporan ulang_ (*re-exporting*) karena kita membawa suatu item ke
dalam cakupan sekaligus membuat item tersebut tersedia bagi pihak lain untuk
dibawa ke dalam cakupan mereka.

Daftar 7-17 menunjukkan kode pada Daftar 7-11 dengan `use` di modul akar diubah
menjadi `pub use`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

<span class="caption">Daftar 7-17: Membuat nama tersedia untuk digunakan oleh
kode mana pun dari cakupan baru dengan `pub use`</span>

Sebelum perubahan ini, kode eksternal harus memanggil fungsi `add_to_waitlist`
menggunakan jalur `restaurant::front_of_house::hosting::add_to_waitlist()`.
Sekarang setelah `pub use` ini mengekspor ulang modul `hosting` dari modul akar,
kode eksternal dapat menggunakan jalur `restaurant::hosting::add_to_waitlist()`
sebagai gantinya.

Pengeksporan ulang berguna ketika struktur internal kode Anda berbeda dari cara
pemrogram yang memanggil kode Anda memikirkan domain tersebut. Sebagai contoh,
dalam metafora restoran ini, orang-orang yang menjalankan restoran berpikir
tentang “front of house” dan “back of house.” Namun, pelanggan yang mengunjungi
restoran mungkin tidak akan memikirkan bagian-bagian restoran dalam istilah
tersebut. Dengan `pub use`, kita dapat menulis kode kita dengan satu struktur
tetapi mengekspos struktur yang berbeda. Melakukan hal tersebut membuat library
kita terorganisasi dengan baik bagi pemrogram yang mengerjakan library maupun
pemrogram yang memanggil library. Kita akan melihat contoh lain dari `pub use`
dan bagaimana pengaruhnya terhadap dokumentasi crate Anda di bagian
[“Mengekspor API Publik yang Nyaman dengan `pub use`”][ch14-pub-use]<!-- ignore -->
di Bab 14.

### Menggunakan Package Eksternal

Di Bab 2, kita memprogram proyek game tebak-tebakan yang menggunakan package
eksternal bernama `rand` untuk mendapatkan angka acak. Untuk menggunakan `rand`
di proyek kita, kita menambahkan baris ini ke _Cargo.toml_:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Nama file: Cargo.toml</span>

```toml
{{#include ../../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

Menambahkan `rand` sebagai dependensi di _Cargo.toml_ memberi tahu Cargo untuk
mengunduh package `rand` beserta dependensinya dari
[crates.io](https://crates.io/) dan membuat `rand` tersedia bagi proyek kita.

Kemudian, untuk membawa definisi `rand` ke dalam cakupan package kita, kita
menambahkan baris `use` yang dimulai dengan nama crate, `rand`, dan
mencantumkan item yang ingin kita bawa ke dalam cakupan. Ingat kembali bahwa di
bagian [“Menghasilkan Angka Acak”][rand]<!-- ignore --> di Bab 2, kita membawa
trait `Rng` ke dalam cakupan dan memanggil fungsi `rand::thread_rng`:

```rust,ignore
{{#rustdoc_include ../../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

Anggota komunitas Rust telah menyediakan banyak package di
[crates.io](https://crates.io/), dan mengambil salah satu dari mereka ke dalam
package Anda melibatkan langkah-langkah yang sama: mencantumkannya di file
_Cargo.toml_ package Anda dan menggunakan `use` untuk membawa item dari
crate-nya ke dalam cakupan.

Perhatikan bahwa pustaka standar `std` juga merupakan crate yang bersifat
eksternal terhadap package kita. Karena pustaka standar disertakan bersama
bahasa Rust, kita tidak perlu mengubah _Cargo.toml_ untuk menyertakan `std`.
Namun, kita tetap perlu merujuknya dengan `use` untuk membawa item dari sana ke
dalam cakupan package kita. Misalnya, dengan `HashMap` kita akan menggunakan
baris ini:

```rust
use std::collections::HashMap;
```

Ini adalah jalur absolut yang dimulai dengan `std`, nama crate pustaka standar.

### Menggunakan Jalur Bersarang untuk Membersihkan Daftar `use` yang Panjang

Jika kita menggunakan beberapa item yang didefinisikan dalam crate atau modul
yang sama, mencantumkan setiap item di barisnya sendiri dapat memakan banyak
ruang vertikal di file kita. Misalnya, dua pernyataan `use` yang kita miliki di
Game Tebak-tebakan pada Daftar 2-4 membawa item dari `std` ke dalam cakupan:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

Sebagai gantinya, kita dapat menggunakan jalur bersarang (*nested paths*) untuk
membawa item yang sama ke dalam cakupan dalam satu baris. Kita melakukannya
dengan menentukan bagian jalur yang sama, diikuti oleh dua titik dua, dan
kemudian kurung kurawal di sekitar daftar bagian jalur yang berbeda, seperti
yang ditunjukkan pada Daftar 7-18.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

<span class="caption">Daftar 7-18: Menentukan jalur bersarang untuk membawa
beberapa item dengan awalan yang sama ke dalam cakupan</span>

Dalam program yang lebih besar, membawa banyak item ke dalam cakupan dari crate
atau modul yang sama menggunakan jalur bersarang dapat mengurangi jumlah
pernyataan `use` terpisah yang diperlukan secara signifikan!

Kita dapat menggunakan jalur bersarang di tingkat mana pun dalam suatu jalur,
yang berguna saat menggabungkan dua pernyataan `use` yang berbagi subjalur.
Sebagai contoh, Daftar 7-19 menunjukkan dua pernyataan `use`: satu yang membawa
`std::io` ke dalam cakupan dan satu lagi yang membawa `std::io::Write` ke dalam
cakupan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

<span class="caption">Daftar 7-19: Dua pernyataan `use` di mana salah satunya
merupakan subjalur dari yang lain</span>

Bagian yang sama dari kedua jalur ini adalah `std::io`, dan itu adalah jalur
pertama yang lengkap. Untuk menggabungkan kedua jalur ini menjadi satu
pernyataan `use`, kita dapat menggunakan `self` dalam jalur bersarang, seperti
yang ditunjukkan pada Daftar 7-20.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

<span class="caption">Daftar 7-20: Menggabungkan jalur pada Daftar 7-19 menjadi
satu pernyataan `use`</span>

Baris ini membawa `std::io` dan `std::io::Write` ke dalam cakupan.

### Operator Glob

Jika kita ingin membawa _semua_ item publik yang didefinisikan dalam suatu jalur
ke dalam cakupan, kita dapat menentukan jalur tersebut diikuti dengan operator
glob `*`:

```rust
use std::collections::*;
```

Pernyataan `use` ini membawa semua item publik yang didefinisikan dalam
`std::collections` ke dalam cakupan saat ini. Berhati-hatilah saat menggunakan
operator glob! Glob dapat membuat lebih sulit untuk mengetahui nama apa saja
yang berada di dalam cakupan dan di mana suatu nama yang digunakan dalam program
Anda didefinisikan.

Operator glob sering digunakan saat melakukan pengujian untuk membawa segala
sesuatu yang sedang diuji ke dalam modul `tests`; kita akan membahas hal itu di
bagian [“Cara Menulis Tes”][writing-tests]<!-- ignore --> di Bab 11. Operator
glob juga terkadang digunakan sebagai bagian dari pola prelude: lihat
[dokumentasi pustaka standar](../std/prelude/index.html#other-preludes)<!-- ignore -->
untuk informasi lebih lanjut mengenai pola tersebut.

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#mengekspor-api-publik-yang-nyaman-dengan-pub-use
[rand]: ch02-00-guessing-game-tutorial.html#menghasilkan-nomor-acak
[writing-tests]: ch11-01-writing-tests.html#cara-menulis-tes
